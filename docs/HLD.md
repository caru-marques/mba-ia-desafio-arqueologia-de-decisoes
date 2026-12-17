# HLD — Horalis (retrato do HEAD)

> **Escopo:** este documento descreve a arquitetura **atual** do Horalis, como ela está no código do repositório (HEAD), conferido contra `docker-compose.yml`, `config/`, `routes/`, `database/migrations/` e `app/`. Não é uma ADR e não registra decisões novas: registra o que existe hoje e, quando um componente/decisão merece contexto, aponta para a ADR que a registrou. Problemas e riscos detectados ficam na seção **Riscos** (nunca nas ADRs).

---

## 1. Objetivo técnico

O Horalis é uma aplicação web de **agendamento de consultas para clínicas pequenas e médias** (monolito Laravel). Dois públicos usam o sistema hoje:

- a **recepção e os profissionais** de cada clínica, por um **painel web** renderizado no servidor em Blade (login por sessão);
- os **pacientes**, por uma **API REST `/api/v1`** autenticada com tokens Sanctum, usada pelo app do paciente para listar horários livres e agendar/cancelar consultas.

O sistema atende **múltiplas clínicas (multi-tenant)** num único banco PostgreSQL, envia **lembretes de consulta por WhatsApp/SMS**, guarda **anexos em S3** e protege dados sensíveis com **criptografia de campo**.

## 2. Arquitetura geral

Permanece um **monólito Laravel** (hoje **Laravel 10 + PHP 8.2** — [ADR-013](adrs/ADR-013-upgrade-laravel-10-php-82.md)), com as telas do painel em **Blade** e **sem build de JavaScript** ([ADR-001](adrs/ADR-001-monolito-laravel-blade.md)). A "separação" de fronteiras é por responsabilidade dentro do próprio monólito (controllers web vs. API, jobs, comandos, domínios `app/Agenda`, `app/Lembretes`, `app/Anexos`, `app/Criptografia`, `app/Tenancy`).

A infraestrutura de execução é containerizada (`docker-compose.yml`) com **sete contêineres**: `nginx`, `app` (PHP-FPM), `worker`, `scheduler`, `postgres`, `redis` e `s3` (S3 local para dev). Em produção a mesma forma roda sobre AWS (RDS, ElastiCache, S3) — [ADR-007](adrs/ADR-007-migracao-vps-aws.md).

```mermaid
flowchart LR
    subgraph Externo
        NAV[Navegador<br/>recepção/profissionais]
        APP[App do paciente]
        META[Meta WhatsApp Cloud API]
        TWILIO[Twilio SMS]
    end

    subgraph Horalis
        NGINX[nginx] --> APPCT[app<br/>PHP-FPM + Laravel]
        APPCT --> PG[(postgres)]
        APPCT --> RD[(redis)]
        APPCT --> S3[(s3 / AWS S3)]
        SCHED[scheduler<br/>schedule:work] --> RD
        WORK[worker<br/>queue:work] --> RD
        WORK --> META
        WORK --> TWILIO
    end

    NAV --> NGINX
    APP --> NGINX
    APPCT --> META
    APPCT --> TWILIO
```

**Stack técnica hoje** (conferido em `composer.json`, `docker/Dockerfile`, `docker-compose.yml`):

| Camada | Tecnologia | Fonte |
|--------|-----------|-------|
| Linguagem/runtime | PHP 8.2 (`php:8.2.34-fpm-bookworm`) | `docker/Dockerfile` |
| Framework | Laravel 10 (`^10.10`) | `composer.json` |
| Web server / proxy | nginx 1.27.5 → PHP-FPM (`fastcgi_pass app:9000`) | `docker/nginx/default.conf`, `docker-compose.yml` |
| Banco | PostgreSQL 16.15 | `docker-compose.yml`, `config/database.php` (`pgsql`) |
| Cache / sessão / fila | Redis 7.2 (`predis`) | `config/cache.php`, `config/session.php`, `config/queue.php` |
| Fila assíncrona | Laravel Queue (driver `redis`, fila `notificacoes`) | `config/queue.php`, `docker-compose.yml` (worker) |
| Agendador | `php artisan schedule:work` (contêiner próprio) | `docker-compose.yml`, `app/Console/Kernel.php` |
| Armazenamento de anexos | S3 (dev: `adobe/s3mock`) | `config/filesystems.php`, `app/Anexos/ArmazenamentoAnexos.php` |
| Lembretes | Meta WhatsApp Cloud API + Twilio SMS | `app/Lembretes/Canais/*`, `config/lembretes.php` |
| Observabilidade | Sentry (`sentry/sentry-laravel`) | `composer.json`, `config/sentry.php` |

## 3. Componentes

### 3.1 Contêineres (`docker-compose.yml`)

| Contêiner | Imagem | Papel |
|-----------|--------|-------|
| `nginx` | `nginx:1.27.5-alpine` | serve `public/`, roteia PHP para o `app` (`fastcgi_pass`), `client_max_body_size 20M`, gzip |
| `app` | build local (`docker/Dockerfile`) | PHP-FPM + Laravel; roda `migrate` e `db:seed` no entrypoint antes de subir |
| `worker` | mesma imagem do `app` | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` |
| `scheduler` | mesma imagem do `app` | `php artisan schedule:work` |
| `postgres` | `postgres:16.15-alpine` | banco relacional |
| `redis` | `redis:7.2.16-alpine` | cache, sessão e fila |
| `s3` | `adobe/s3mock:4.7.0` | S3 local de dev; cria o bucket `horalis-anexos` na subida |

### 3.2 Componentes de aplicação (`app/`)

- **Tenancy** (`app/Tenancy/`): `TenantContext` (tenant corrente, singleton), `BelongsToTenant` (trait com escopo global + auto-preenchimento de `tenant_id`), `TenantScope` (filtro `where tenant_id = …`). Ver **Modelo de dados**.
- **Agenda** (`app/Agenda/Disponibilidade.php`): cálculo de horários livres, detecção de conflito e bloqueios (feriados + bloqueios). Extraído do controller em commit `e3b2252` ("extrai disponibilidade da agenda para um serviço").
- **Lembretes** (`app/Lembretes/`): `CanalLembrete` (interface), `FabricaDeCanais`, `CanalComFallback` (tenta canais em ordem) e os canais `WhatsAppCloud`, `SmsTwilio` e `LogCanal` (wrapper de "driver log").
- **Anexos** (`app/Anexos/ArmazenamentoAnexos.php`): gravação e URL pré-assinada.
- **Criptografia** (`app/Criptografia/HashCpf.php`): hash HMAC do CPF para busca exata.
- **Jobs/Commands** (`app/Jobs/`, `app/Console/Commands/`): `EnviarLembreteAgendamento` (job), `EnfileirarLembretes`, `CriptografarDadosPacientes`, `RelatorioFaltas`.
- **Events/Listeners** (`app/Events/`, `app/Listeners/`): `AgendamentoStatusAlterado` → `RegistrarMudancaDeStatus` (log) e `AvisarListaEspera` (log).
- **Models** (`app/Models/`): `Tenant`, `User`, `Paciente`, `Profissional`, `Servico`, `Disponibilidade`, `Bloqueio`, `Agendamento`, `Anexo`, `ListaEspera`.

## 4. Fluxo de requisição

### 4.1 Painel web (Blade, sessão)

1. `navegador → nginx` (`docker/nginx/default.conf`: `try_files … /index.php`).
2. `nginx → app:9000` (PHP-FPM) → `public/index.php` → Laravel.
3. Middleware global (`app/Http/Kernel.php`): `TrustProxies`, `HandleCors`, manutenção, limites de payload, `TrimStrings`, `ConvertEmptyStringsToNull`.
4. Grupo `web` (`routes/web.php`): `EncryptCookies`, `AddQueuedCookiesToResponse`, `StartSession` (sessão em Redis — [ADR-009](adrs/ADR-009-sessoes-redis.md)), `ShareErrorsFromSession`, `VerifyCsrfToken`, `SubstituteBindings`.
5. Rotas autenticadas usam `auth` (sessão) + `tenant` (`IdentificarTenant`): o middleware lê `user.tenant_id`, carrega o `Tenant` e define o `TenantContext`; daí em diante os models com `BelongsToTenant` filtram por `tenant_id`.
6. Controller retorna uma view Blade (`resources/views/`).

### 4.2 API do paciente (REST v1, Sanctum)

1. `POST /api/v1/auth/token` (`routes/api.php`) troca `email`+`senha`+`clinica` (slug) por um token Sanctum opaco, por dispositivo ([ADR-006](adrs/ADR-006-api-rest-v1-sanctum.md)).
2. Grupo `api` (`app/Http/Kernel.php`): `ThrottleRequests:api` (60 req/min — `app/Providers/RouteServiceProvider.php`) + `SubstituteBindings`.
3. Rotas protegidas usam `auth:sanctum` + `tenant`. O usuário autenticado é o próprio `Paciente` (`Paciente extends Authenticatable` com `HasApiTokens`).
4. `GET /api/v1/horarios` retorna os horários livres do profissional; `GET/POST/DELETE /api/v1/agendamentos` lista/cria/cancela (cancelar = `alterarStatus(CANCELADO)`). O agendamento na API usa transação + `lockForUpdate` no profissional para evitar corrida (commit `8cd4f7d`).

### 4.3 Lembretes (fila assíncrona)

1. `scheduler` (`php artisan schedule:work`) executa `lembretes:enfileirar` a cada 10 minutos, `withoutOverlapping` (`app/Console/Kernel.php`).
2. `EnfileirarLembretes` percorre todos os `Tenant`s, calcula `agora` no timezone da clínica, seleciona agendamentos `agendado`/`confirmado` das próximas 24h sem `lembrete_enviado_em`, deduplica com `Cache::add(...)` e despacha `EnviarLembreteAgendamento` na fila `notificacoes`.
3. O `worker` consome `notificacoes` (`queue:work redis`). `EnviarLembreteAgendamento` resolve `CanalLembrete` (via `FabricaDeCanais` → `CanalComFallback` de `[whatsapp, sms]`), envia e marca `lembrete_enviado_em`. Falha total vira `FalhaNoEnvioDoLembrete`; o job tem `tries=3` e `backoff [30, 120, 300]`.

### 4.4 Anexos

1. `POST /agendamentos/{id}/anexos` (painel) valida (`max:10240`, `mimes:pdf,jpg,jpeg,png,txt`) e grava em S3 em `tenants/{tenant_id}/agendamentos/{agendamento_id}/{uuid}.{ext}` (`ArmazenamentoAnexos::guardar`).
2. `GET /anexos/{id}` devolve um `redirect` para a **URL pré-assinada** (validade 10 min) — [ADR-008](adrs/ADR-008-anexos-s3-url-preassinada.md). Quando `AWS_PUBLIC_ENDPOINT` está definido, a URL é gerada com esse endpoint público (`endpoint_publico` em `config/filesystems.php`).

## 5. Modelo de dados

Um único schema **`public`** (`search_path => 'public'` fixo em `config/database.php`). A tenancy é **schema único + coluna `tenant_id`** ([ADR-011](adrs/ADR-011-tenancy-schema-unico-tenant-id.md), que **supersede** [ADR-002](adrs/ADR-002-tenancy-schema-por-clinica.md)).

Todas as tabelas de clínica têm `tenant_id` (migration `2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`); a coluna `tenants.schema` foi removida em `2022_06_28_113000_remove_schema_from_tenants_table.php`. O isolamento é feito por **escopo global Eloquent** (`TenantScope`), não por `search_path`.

| Tabela | Colunas relevantes | Observações |
|--------|--------------------|-------------|
| `tenants` | `id`, `nome`, `slug` (único), `timezone` | a coluna `schema` **não existe mais** no HEAD |
| `users` | `id`, `tenant_id`, `name`, `email` (único), `password`, `papel` | `tenant_id` sem FK (ver **Riscos**) |
| `profissionais` | `tenant_id`, `nome`, `especialidade`, `registro`, `email`, `ativo` | |
| `servicos` | `tenant_id`, `nome`, `duracao_minutos` | duração define o fim do agendamento |
| `disponibilidades` | `tenant_id`, `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` | |
| `bloqueios` | `tenant_id`, `profissional_id` (nulo = clínica inteira), `data`, `data_fim`, `motivo` | |
| `pacientes` | `tenant_id`, `nome`, `cpf`, `cpf_hash`, `telefone`, `email`, `data_nascimento`, `senha`, `aceita_whatsapp` | `cpf` criptografado; `(tenant_id, email)` único |
| `agendamentos` | `tenant_id`, `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status`, `link_teleconsulta`, `convenio`, `notas_clinicas`, `lembrete_enviado_em` | `notas_clinicas` criptografado; `status` ∈ {agendado, confirmado, cancelado, faltou, realizado} |
| `anexos` | `tenant_id`, `agendamento_id`, `caminho`, `nome_original`, `tipo`, `tamanho` | `caminho` aponta para a chave S3 |
| `lista_espera` | `tenant_id`, `paciente_id`, `profissional_id`, `servico_id`, `data_desejada`, `observacao`, `avisado_em` | |
| `personal_access_tokens` | (Sanctum) + `expires_at` | tokens da API |
| `failed_jobs` | (Laravel, com `uuid`) | jobs que falharam |

**Campos sensíveis:**

- `pacientes.cpf` e `agendamentos.notas_clinicas` usam o cast `encrypted` (AES-256-CBC, `APP_KEY`) — [ADR-010](adrs/ADR-010-criptografia-campo-cpf-hash.md).
- `pacientes.cpf_hash` é HMAC-SHA256 (`CPF_HASH_KEY`, via `app/Criptografia/HashCpf.php`) e é a única forma de **buscar por CPF** (ex.: `PacienteController::busca`, `PacienteController::store`).
- O comando `php artisan pacientes:criptografar` (`app/Console/Commands/CriptografarDadosPacientes.php`) serve para criptografar registros legados ainda em texto plano.

## 6. Interfaces públicas

| Interface | Público | Autenticação | Descrição |
|-----------|---------|--------------|-----------|
| Painel web (Blade) | recepção/profissionais | sessão (login por e-mail/senha) | agenda, agendamentos, pacientes, profissionais, lista de espera, anexos |
| `GET /health` | ops/load balancer | nenhuma | probe de saúde (`{"status":"ok"}`) |
| `POST /api/v1/auth/token` | app do paciente | e-mail+senha+`clinica` | emite token Sanctum Bearer |
| `GET /api/v1/horarios` | app do paciente | `auth:sanctum` | horários livres |
| `GET/POST/DELETE /api/v1/agendamentos` | app do paciente | `auth:sanctum` | lista / agenda / cancela |
| `GET /anexos/{id}` | painel | sessão | redireciona para URL pré-assinada S3 |
| **Saída** Meta WhatsApp Cloud API | — | token (`WHATSAPP_TOKEN`) | lembrete (template `lembrete_consulta`, API `v18.0`) |
| **Saída** Twilio | — | SID/token | lembrete SMS (fallback) |
| **Saída** SMTP (config genérica) | — | `MAIL_*` | transporte de e-mail ainda configurado, mas **não** usado como canal de lembrete hoje |

> **Observação sobre e-mail:** o canal de lembrete por e-mail síncrono ([ADR-003](adrs/ADR-003-lembretes-email-sincrono-cron.md)) foi **supersedido** pela fila Redis ([ADR-004](adrs/ADR-004-fila-notificacoes-redis-worker.md)) e, no HEAD, `config/lembretes.php` define `canais = ['whatsapp', 'sms']` — **e-mail não é mais um canal de lembrete**. O transport SMTP continua configurado em `config/mail.php` (uso genérico do framework, ex. redefinição de senha), mas não há canal de lembrete por e-mail no código.

## 7. Escalabilidade

- **Processamento assíncrono separado do request:** fila Redis consumida por um `worker` dedicado (`docker-compose.yml`), com fila própria `notificacoes` e `tries=3`/`backoff` para envio de lembretes ([ADR-004](adrs/ADR-004-fila-notificacoes-redis-worker.md)).
- **Agendador em contêiner próprio** (`scheduler`), desacoplado do `app` — o cron não depende de um request.
- **Sessão e cache no Redis** ([ADR-009](adrs/ADR-009-sessoes-redis.md)), o que permite horizontalizar o `app` sem estado local de sessão.
- **Estado de arquivos fora do disco local:** anexos em S3 ([ADR-008](adrs/ADR-008-anexos-s3-url-preassinada.md)), então o `app` não guarda uploads localmente.
- **`TrustProxies`** no middleware global (`app/Http/Kernel.php`) — compatível com rodar atrás de load balancer/proxy (contexto AWS de [ADR-007](adrs/ADR-007-migracao-vps-aws.md)).
- **Limites de entrada:** `client_max_body_size 20M` no nginx e `ValidatePostSize` no Laravel.

Não há evidência no HEAD de escalonamento horizontal automático (autoscaling), replicação de banco ou particionamento — o `docker-compose.yml` é a topologia de desenvolvimento, com um único `postgres` e um único `redis`.

## 8. Segurança

- **Autenticação:** sessão no painel (com `regenerate` no login e `invalidate` no logout) e tokens **Sanctum opacos por dispositivo** na API ([ADR-006](adrs/ADR-006-api-rest-v1-sanctum.md)).
- **Autorização/tenancy:** `IdentificarTenant` exige usuário logado e resolve o tenant; models com `BelongsToTenant` filtram por `tenant_id` (escopo global) — [ADR-011](adrs/ADR-011-tenancy-schema-unico-tenant-id.md).
- **CSRF** no painel (`VerifyCsrfToken`); **rate limit** na API (60/min por usuário/IP).
- **Dados sensíveis criptografados em repouso** (`cpf`, `notas_clinicas`) e **busca por hash** (`cpf_hash`) — [ADR-010](adrs/ADR-010-criptografia-campo-cpf-hash.md). Senhas com hash (cast `hashed`).
- **Anexos:** URL pré-assinada S3 de curta validade (10 min) em vez de servir o arquivo pelo app ([ADR-008](adrs/ADR-008-anexos-s3-url-preassinada.md)).
- **nginx:** `deny all` para arquivos ocultos (`.well-known` excetuado).
- **Papéis** (`users.papel`): `admin`, `recepcao`, `profissional` (constantes em `app/Models/User.php`).

## 9. Observabilidade

- **Sentry** (`sentry/sentry-laravel`, `config/sentry.php`): captura de erros e tracing (transações, SQL, cache, redis, HTTP client, queue jobs), com DSN via `SENTRY_LARAVEL_DSN`/`SENTRY_DSN`.
- **Logs de aplicação:** `config/logging.php` → `stack` → `single` (`storage/logs/laravel.log`).
- **Logs de domínio:** mudança de status de agendamento (`RegistrarMudancaDeStatus`) e aviso de lista de espera (`AvisarListaEspera`) registram em log.
- **Health check:** `GET /health`.

Não há evidência de métricas próprias de negócio, dashboards ou alertas configurados no código — a observabilidade se apoia em Sentry + logs.

## 10. Riscos

> Riscos e problemas detectados durante a leitura do código — **não** são decisões e **não** pertencem às ADRs.

1. **Feriados móveis só até 2020.** `config/feriados.php` lista feriados móveis (`moveis`) apenas para 2019–2020. A partir de 2021, feriados móveis (Carnaval, Sexta-feira Santa, Corpus Christi) **não** bloqueiam a agenda, e `Disponibilidade::diaBloqueado` pode oferecer horário em feriado. Risco de agendamento incorreto.

2. **Isolamento multi-tenant depende do escopo global estar ativo.** `TenantScope` só filtra quando o `TenantContext` está definido (via middleware `tenant`). Em contextos **fora do HTTP** — jobs e comandos — o contexto não está ativo e o filtro não ocorre; a corretude depende de cada query filtrar `tenant_id` manualmente (é o que `EnfileirarLembretes` e `RelatorioFaltas` fazem). Uma query nova nesses contextos que esqueça `tenant_id` vaza dados entre clínicas.

3. **`cpf_hash` é HMAC determinístico sobre um valor de baixa entropia.** O CPF tem 11 dígitos; um hash HMAC sem salt por registro é suscetível a ataque de dicionário/força bruta se `CPF_HASH_KEY` vazar. Além disso, trocar `CPF_HASH_KEY` invalida todas as buscas por CPF existentes.

4. **`users.tenant_id` sem foreign key.** A tabela `users` declara `tenant_id` como `unsignedBigInteger` **sem** `constrained('tenants')` (diferente das demais tabelas, que têm FK). Permite usuários órfãos apontando para tenant inexistente (o `IdentificarTenant` então responde `403`).

5. **Aviso de lista de espera só escreve log.** `AvisarListaEspera` marca `avisado_em` e grava um `Log::info`; **nenhum canal real** (e-mail/SMS/WhatsApp) é disparado para o paciente da lista de espera. A funcionalidade "avisa" apenas no log.

6. **Redis é ponto único de três responsabilidades.** cache, sessão e fila compartilham o mesmo Redis (`docker-compose.yml` tem uma instância). Queda do Redis derruba sessões, cache e processamento de lembretes de uma vez.

7. **Lembretes dependem do contêiner `scheduler`.** Se o `scheduler` (ou o `worker`) cair, `lembretes:enfileirar` deixa de rodar e os lembretes param, sem alerta configurado no código (depende de Sentry/logs externos).

8. **Canais de lembrete caem para `log` por padrão.** Em `config/lembretes.php`, `whatsapp.driver` e `sms.driver` default são `'log'`; em `FabricaDeCanais`, driver `log` troca o canal real por `LogCanal` (só registra, não envia). Sem as variáveis `WHATSAPP_*`/`TWILIO_*` configuradas, os lembretes **não são enviados de fato**, apenas logados — comportamento correto para dev, mas um risco operacional se a configuração de produção estiver ausente.

9. **Anexos exigem S3 configurado.** `ArmazenamentoAnexos` aponta para o disco `s3` de forma fixa; sem as variáveis `AWS_*`, upload e geração de URL pré-assinada falham (não há fallback para disco local no fluxo de anexos).

10. **Observabilidade limitada.** Não há métricas de negócio, dashboards ou alertas configurados no código; a detecção de problemas depende de Sentry e de logs em arquivo.
