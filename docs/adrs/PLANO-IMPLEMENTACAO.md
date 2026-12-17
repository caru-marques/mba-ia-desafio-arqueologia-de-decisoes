# Plano de Implementação — Arqueologia de Decisões (Horalis)

> **Atenção:** este arquivo **NÃO é uma ADR** nem parte da entrega avaliada. É um artefato intermediário de trabalho (permitido pelo enunciado: *"Artefatos intermediários, como mapeamentos e rascunhos, podem ficar dentro de `docs/adrs/`"*). Só os arquivos `docs/adrs/ADR-*.md` são avaliados como ADR, e este não segue esse padrão. Use como checklist de acompanhamento e apague/mova antes da entrega final se preferir.

---

## 0. Visão geral

**Missão:** reconstruir, a partir do código, do histórico do git e dos rastros incompletos, as decisões arquiteturais da Horalis (2019–2025) e o retrato da arquitetura de **hoje** (HEAD), sem inventar nada.

**Entregáveis (todos obrigatórios):**

| # | Artefato | Local | Conteúdo |
|---|----------|-------|----------|
| 1 | ADRs (8–16) | `docs/adrs/ADR-NNN-*.md` | decisões arquiteturais em MADR, com status, data, evidências e relações |
| 2 | Índice | `docs/adrs/README.md` | lista de ADRs, linha do tempo, grafo Mermaid, candidatos descartados (3 Es) |
| 3 | HLD | `docs/HLD.md` | retrato do sistema no HEAD, nas seções do curso |
| 4 | C4 (níveis 1–3) | `docs/c4/horalis-cN.puml` | diagramas PlantUML com a lib C4 |
| 5 | README do processo | `README.md` (raiz) | como a IA foi conduzida |

**Regras de ouro (valem para todo o trabalho):**

- Fonte ≠ verdade absoluta. Código, git e rastros são as **únicas** fontes. O que não tem prova, não conta.
- Toda afirmação de "porquê" precisa de origem (commit, arquivo ou rastro). Palpite = **Needs Input**.
- Separar o que está **provado** do que só **parece plausível**.
- As ADRs registram o que foi decidido e por quê — **não** registram decisões novas nem opinião sobre as antigas.
- Riscos e problemas que você enxergar vão para a seção **riscos** do HLD, nunca para as ADRs.
- Se uma fonte parecer errada/incompleta, **registre** isso na ADR/HLD, não "corrija" a fonte.

---

## 1. Fase 0 — Preparação e restrições

- [x] Fazer **fork público** do repositório base e **clonar o fork completo** (sem `--depth`). Confirmar que o histórico está presente: `git rev-list --count HEAD` deve dar ~163 commits e `git log` deve começar em 2019.
- [x] Confirmar que o último commit do base é ancestral da `main`: `git merge-base --is-ancestor <commit-do-base> main` retorna 0.
- [ ] Não rebase, não squash, não force push sobre o histórico do base. Commits entram **por cima**.
- [ ] (Opcional, mas ajuda a conferir o código) Subir o ambiente: `cp .env.example .env && docker compose up -d --build`. Painel em http://localhost:8080, login `recepcao@bem-estar.test` / `password`.
- [x] Anotar o **hash do último commit do base** antes de começar a editar (para o `git diff --stat` do fim).

### Resultado da validação (Fase 0) — 2026-12-17

| Verificação | Resultado | Detalhe |
|-------------|-----------|---------|
| Fork | ✅ **público** | `caru-marques/mba-ia-desafio-arqueologia-de-decisoes` (`visibility: PUBLIC`) |
| Clone completo | ✅ | sem `.git/shallow` (não é raso) |
| Nº de commits | ✅ | 163 |
| Primeiro commit | ✅ | `c5c258b` "projeto inicial (laravel 5.8)" (abr/2019) |
| Branch | ✅ | `main` == `HEAD` |
| Base é ancestral | ✅ | `git merge-base --is-ancestor 683762ff17c93179b597bb06c703a80d82d82d06 main` → código 0 |
| **Hash do último commit do base** | 📌 | `683762ff17c93179b597bb06c703a80d82d82d06` ("docs: enunciado do desafio") |
| Restrição de arquivos | ✅ | `git diff --stat 683762ff17c93179b597bb06c703a80d82d82d06 main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'` → vazio |

### Checklist de restrições (conferir de novo no final)

- [ ] Todo o trabalho ficou em `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e `README.md`.
- [ ] Nenhum arquivo fora desses caminhos mudou: `git diff --stat <commit-do-base> main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'` **não lista nada**.
- [ ] Todo hash citado nas ADRs existe no fork (`git cat-file -e <hash>` sai sem erro).
- [ ] Todo caminho citado nas ADRs existe no HEAD ou em algum commit da `main` (`git log main --oneline -- <caminho>` não volta vazio).

---

## 2. Fase 1 — Investigação e inventário de decisões

### 2.1 Ordem de leitura das fontes

- [x] Ler `contexto/LEIA-ME.md` (avisa que o material é incompleto, parcial e falado de memória).
- [x] Ler `docs/ARQUITETURA.md` (retrato de **jul/2019** — atenção: desatualizado em vários pontos).
- [x] Ler `docs/postmortems/2022-04-12-deploy-travado.md` (incidente e ações; contexto de infra de 2022).
- [x] Ler os rastros de `contexto/`: atas (kickoff 2019, reunião tenancy 2022), e-mail da DPO (2022-05-03), Slack `#arquitetura` e `#geral`.
- [x] Ler o código no **HEAD**: `app/`, `config/`, `routes/`, `database/migrations/`, `docker-compose.yml`, `composer.json`.
- [x] Varrer o histórico: `git log --oneline --reverse`, `git log --all --stat`, e `git log -- <arquivo>` para rastrear quando cada peça nasceu/morreu.

### 2.2 Construir o mapa de decisões

- [x] Cruzar cada decisão candidata com **dois eixos**: o que o histórico prova (commit + data) e o que os rastros explicam (motivo/alternativas).
- [x] Para cada candidata, registrar: o que mudou, quando (commit), por que (rastro), e se a fonte responde o "porquê" ou não.
- [x] Separar os candidatos em: (a) vira ADR; (b) não pedia ADR (regra dos 3 Es); (c) é bug/feature, não decisão.
- [x] Anotar divergências entre fontes (ex.: `ARQUITETURA.md` previa GraphQL em 2019, mas em 2021 foi REST — registrar a divergência, não "corrigir").

> A **Seção 9** abaixo traz o mapa preliminar de decisões candidatas já levantado dos rastros. Cada item ainda precisa ser validado contra o `git log` e o código antes de virar ADR.

---

## 3. Fase 2 — Redigir as ADRs (`docs/adrs/ADR-NNN-*.md`)

### 3.1 Padrão e formato (vale para cada ADR)

- [x] Formato **MADR** (seções com os nomes do MADR ou títulos equivalentes em português).
- [x] Nome `ADR-NNN-titulo-em-kebab-case.md`, numeração a partir de `001`, **sem buracos**, em **ordem cronológica** das datas (decisões do mesmo dia podem vir em qualquer ordem).
- [x] Cada ADR trata de **uma única decisão** (uma ADR que junta duas decisões conta como uma só na cobertura).
- [x] Metadados com **status** (Proposed, Accepted, Rejected, Deprecated ou Superseded) e **data** no formato `AAAA-MM-DD`.
- [x] A **data é a da decisão**, sustentada por um commit ou rastro citado na própria ADR, e cai na janela da decisão (do primeiro registro nas fontes até o último commit que a implementa).
- [x] Quando há relação com outra ADR, usar os termos **supersedes / superseded by / amends / amended by / depends on / relates to**, **com link** para a outra ADR.
- [x] Corpo com: **contexto**, **opções consideradas**, **decisão**, **consequências** (positivas e negativas).
- [x] **Evidências**: pelo menos **um hash de commit** + **um caminho de arquivo** e, quando houver, o(s) rastro(s) de onde saiu o "porquê".
- [x] Motivos, alternativas e consequências vêm **das fontes**.
- [x] O que as fontes não respondem → marcar **Needs Input**, dizendo o que falta saber.
- [x] Quando as fontes divergem sobre o motivo → registrar a **divergência** e dizer qual fonte foi adotada **e por quê**.

#### Resultado (sessão 3.1) — 2026-12-17

14 ADRs escritas em `docs/adrs/ADR-*.md`, todas no padrão MADR, em ordem cronológica:

| # | Arquivo | Status | Data |
|---|---------|--------|------|
| 001 | [ADR-001-monolito-laravel-blade.md](ADR-001-monolito-laravel-blade.md) | Accepted | 2019-04-02 |
| 002 | [ADR-002-tenancy-schema-por-clinica.md](ADR-002-tenancy-schema-por-clinica.md) | Superseded | 2019-04-02 |
| 003 | [ADR-003-lembretes-email-sincrono-cron.md](ADR-003-lembretes-email-sincrono-cron.md) | Superseded | 2019-06-03 |
| 004 | [ADR-004-fila-notificacoes-redis-worker.md](ADR-004-fila-notificacoes-redis-worker.md) | Accepted | 2020-02-12 |
| 005 | [ADR-005-canal-lembrete-sms-twilio.md](ADR-005-canal-lembrete-sms-twilio.md) | Accepted | 2020-03-10 |
| 006 | [ADR-006-api-rest-v1-sanctum.md](ADR-006-api-rest-v1-sanctum.md) | Accepted | 2021-02-17 |
| 007 | [ADR-007-migracao-vps-aws.md](ADR-007-migracao-vps-aws.md) | Accepted | 2021-06-07 |
| 008 | [ADR-008-anexos-s3-url-preassinada.md](ADR-008-anexos-s3-url-preassinada.md) | Accepted | 2021-08-10 |
| 009 | [ADR-009-sessoes-redis.md](ADR-009-sessoes-redis.md) | Accepted | 2021-08-10 |
| 010 | [ADR-010-criptografia-campo-cpf-hash.md](ADR-010-criptografia-campo-cpf-hash.md) | Accepted | 2022-05-04 |
| 011 | [ADR-011-tenancy-schema-unico-tenant-id.md](ADR-011-tenancy-schema-unico-tenant-id.md) | Accepted | 2022-05-20 |
| 012 | [ADR-012-busca-scout-meilisearch.md](ADR-012-busca-scout-meilisearch.md) | Rejected | 2023-06-06 |
| 013 | [ADR-013-upgrade-laravel-10-php-82.md](ADR-013-upgrade-laravel-10-php-82.md) | Accepted | 2023-07-05 |
| 014 | [ADR-014-whatsapp-canal-principal.md](ADR-014-whatsapp-canal-principal.md) | Accepted | 2023-09-12 |

> **Ajuste de numeração em relação à hipótese da seção 9.4:** a candidata "busca Scout/Meilisearch" (seção 9.2, que vira ADR `Rejected`) entrou como ADR-012, e a ordem WhatsApp/Laravel foi corrigida para respeitar a regra de **ordem cronológica** da seção 3.1 (Laravel 10 = 2023-07 antes de WhatsApp = 2023-09). A seção 9.4 ainda usa a numeração antiga (WhatsApp=012, Laravel=013); reconciliar ao montar o índice na Fase 3.

### 3.2 Checklist de cobertura do conjunto

- [x] Total de ADRs entre **8 e 16** (arquivos `ADR-*.md` diretamente em `docs/adrs/`).
- [x] Cobrir **pelo menos 8** das decisões arquiteturais da lista do avaliador (a lista é oculta — a cobertura vem de ter investigado todas as decisões detectáveis nas fontes).
- [x] Nenhuma ADR, em nenhum status, registra um caso que os critérios do curso apontam como **não-matéria de ADR** (esses vão para a lista de descartados do índice).
- [x] Relações de **substituição/emenda/dependência** sustentadas pelas fontes estão registradas com link, nas **duas** ADRs de cada par, e a ADR substituída tem status **Superseded**.
- [x] Onde as fontes não respondem o porquê/as alternativas, há **Needs Input** em vez de resposta inventada.
- [x] Onde as fontes divergem sobre o motivo, a **divergência** está registrada com justificativa da fonte adotada.

#### Resultado (sessão 3.2) — 2026-12-17

Conferência do conjunto (todas as 6 verificações passam):

| Verificação | Resultado |
|-------------|-----------|
| Quantidade | ✅ **14 ADRs** (11 Accepted, 1 Rejected, 2 Superseded) — dentro de 8–16 |
| Cobertura mínima | ✅ 14 decisões cobertas (13 da tabela 9.1 + Scout/Meilisearch da 9.2) — acima do mínimo de 8 |
| Sem "não-matéria" nas ADRs | ✅ nenhuma ADR corresponde a um candidato da lista 9.3 (Pint, microsserviço, GraphQL, composer.lock, bug de fuso, status do agendamento, push notification) |
| Relações bidirecionais | ✅ 7 pares, todos com link nas **duas** pontas e a substituída **Superseded** (ver matriz abaixo) |
| Needs Input | ✅ aplicado onde a fonte não responde: ADR-003 (alternativas), ADR-007 (porquê/alternativas), ADR-013 (porquê/alternativas) |
| Divergências | ✅ registradas com fonte adotada e justificativa: ADR-001 (datas ata×commit), ADR-006 (GraphQL×REST), ADR-011 (motivo da unificação: ata×CEO) |

**Matriz de relações (as duas pontas conferidas):**

| Par | Sentido A | Sentido B | Status da substituída |
|-----|-----------|-----------|----------------------|
| 002 ↔ 011 | ADR-002 *superseded by* 011 | ADR-011 *supersedes* 002 | ADR-002 = Superseded ✅ |
| 003 ↔ 004 | ADR-003 *superseded by* 004 | ADR-004 *supersedes* 003 | ADR-003 = Superseded ✅ |
| 004 ↔ 005 | *relates to* 005 | *relates to* 004 | — |
| 005 ↔ 014 | ADR-005 *amended by* 014 | ADR-014 *amends* 005 | — |
| 002 ↔ 006 | ADR-006 *depends on* 002 | ADR-002 declara a dependência | — |
| 010 ↔ 011 | ADR-011 *depends on* 010 | ADR-010 declara a dependência | — |
| 007 ↔ 008/009 | *relates to* 008 e 009 | 008 e 009 *relate to* 007 | — |

---

## 4. Fase 3 — Índice e linha do tempo (`docs/adrs/README.md`)

- [x] Lista **todas** as ADRs em ordem, cada uma com: número, título, status, data e link.
- [x] Diagrama **Mermaid** das relações que **renderiza no GitHub**.
- [x] Toda relação declarada nos metadados aparece no diagrama (uma seta por par basta) — e **nenhuma seta** do diagrama deixa de existir nos metadados (sem seta inventada).
- [x] Lista de **pelo menos 4 candidatos avaliados que não viraram ADR**, cada um com **evidência** (hash ou rastro) e justificativa pela **regra dos 3 Es** (Estrutural, Evidente, Estável).

---

## 5. Fase 4 — HLD do estado atual (`docs/HLD.md`)

- [x] Cobrir as seções do curso: **objetivo técnico**, **arquitetura geral**, **componentes**, **fluxo de requisição**, **modelo de dados**, **interfaces públicas**, **escalabilidade**, **segurança**, **observabilidade** e **riscos**.
- [x] Retratar **o HEAD** conferido no código: nenhum mecanismo/componente/tecnologia que deixou de existir aparece como atual, e **nenhum container que existe hoje fica de fora**.
- [x] Linkar as **ADRs vigentes** das escolhas que descreve.
- [x] Riscos e problemas detectados vão para a **seção de riscos** (não para as ADRs).
- [x] Conferir contra `docker-compose.yml` (nginx, app, worker, scheduler, postgres, redis, s3), `config/` (cache/queue/session/filesystems/sentry/lembretes), `routes/` (web + api), `database/migrations/` e `app/` (Agenda, Lembretes, Anexos, Criptografia, Tenancy, Models).

---

## 6. Fase 5 — C4 do estado atual (`docs/c4/`)

- [x] Um arquivo PlantUML por nível, com o nível no nome: `horalis-c1.puml`, `horalis-c2.puml`, `horalis-c3.puml`.
- [x] Usar a **biblioteca C4 do PlantUML** (`!include <C4/...>` ou inclusão equivalente do C4-PlantUML).
- [x] **C1 (contexto):** pessoas e sistemas externos com que a Horalis se relaciona **hoje** (ex.: recepção/profissionais, pacientes via app, provedor de e-mail, Twilio/SMS, Meta/WhatsApp, AWS).
- [x] **C2 (containers):** todos os containers que existem **hoje**, com a **tecnologia/protocolo** de cada relação (ex.: nginx → PHP-FPM/Laravel, Postgres, Redis, worker, scheduler, S3). Nenhum container que existe fica de fora.
- [x] **C3 (componentes do container da aplicação):** componentes do Laravel (Controllers, Middleware, Models, Jobs, Commands, Canais, Tenancy, Criptografia).
- [x] Nenhum dos três mostra o que **deixou de existir** (ex.: mailhog do compose antigo, minio, VPS, schema-per-tenant como atual).
- [x] **Compilar cedo e sempre:** baixar o `plantuml.jar` das releases oficiais e rodar `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` assim que o primeiro nível estiver pronto (e não deixar para o fim).
- [x] No final, o `-checkonly` termina com **código 0**.

---

## 7. Fase 6 — README do processo (raiz)

- [ ] Substituir o enunciado pela **história do trabalho** (pode manter link para o enunciado original).
- [ ] Listar as **ferramentas de IA usadas e o papel de cada uma**.
- [ ] Descrever **como organizou o trabalho**: em que ordem investigou as fontes e produziu cada parte da entrega.
- [ ] Mostrar **pelo menos 2 prompts** que escreveu/adaptou, **em blocos de código**.
- [ ] Descrever **pelo menos 2 erros concretos da IA** que você pegou, com a **evidência** que denunciou cada erro e a **correção** feita.
- [ ] Explicar **onde está cada parte da entrega** e a **ordem sugerida de leitura**.

---

## 8. Fase 7 — Verificação final (fluxo do avaliador)

Reproduzir exatamente o fluxo do avaliador antes de entregar:

- [ ] **1.** Clone limpo do fork (sem `--depth`) e conferir os dois critérios de restrições (merge-base e `git diff --stat`).
- [ ] **2.** `ls docs/adrs/ADR-*.md`: quantidade entre 8 e 16, numeração contínua a partir de 001, em ordem de data.
- [ ] **3.** Em cada ADR: metadados (status/data), seções, data correta; extrair hashes e caminhos e verificar com `git cat-file -e <hash>` e `git log main --oneline -- <caminho>`.
- [ ] **4.** Cruzar com a lista interna: cobertura mínima (≥8), casos que não pedem ADR ausentes das ADRs, relações entre decisões, Needs Input onde fontes não respondem, divergência registrada onde fontes discordam.
- [ ] **5.** Abrir `docs/adrs/README.md` no GitHub: lista completa, diagrama renderizado e coerente com metadados, descartados justificados pela regra dos 3 Es.
- [ ] **6.** Ler `docs/HLD.md`: seções cobertas, retrato fiel ao HEAD, links para ADRs vigentes.
- [ ] **7.** Baixar `plantuml.jar` e rodar `-checkonly` em `docs/c4/*.puml` (código 0) e ler os três níveis.
- [ ] **8.** Ler o `README.md` da raiz (processo).

### Checklist final de entrega

- [ ] Tudo na branch `main` do fork público.
- [ ] Estrutura final:
  ```
  .
  ├── README.md
  └── docs/
      ├── adrs/
      │   ├── README.md
      │   ├── ADR-001-....md  …  ADR-NNN-....md
      │   └── (artefatos intermediários, se mantidos)
      ├── HLD.md
      └── c4/
          ├── horalis-c1.puml
          ├── horalis-c2.puml
          └── horalis-c3.puml
  ```
- [ ] Nenhum arquivo fora de `docs/adrs/`, `docs/HLD.md`, `docs/c4/`, `README.md` foi alterado.

---

## 9. Mapa de decisões candidatas (validado no git/código — Fase 1 / seção 2.2)

> Levantado a partir dos rastros e **validado** na seção 2.2 contra o `git log` e o código no HEAD. Cada candidata das tabelas 9.1–9.3 agora tem hash + data de commit e arquivo/rastro de apoio. Divergências entre fontes em **9.5**. A conferência final (todo hash/caminho existe) ainda roda na Fase 7.

### 9.1 Candidatas a ADR (validadas no git/código — Fase 1 / seção 2.2)

> Coluna **Evidência (commit)** preenchida na seção 2.2: hash + data do(s) commit(s) que provam cada decisão, conferidos no `git log`. A data da decisão vem do primeiro registro nas fontes (rastro) e a data do commit sustenta a janela.

| # | Decisão | Data (decisão/commit) | Evidência (commit) | Fonte primária (rastro) | Status | Relação |
|---|---------|----------------------|--------------------|--------------------------|---------|---------|
| 1 | Monólito PHP/Laravel com telas em Blade (sem front separado) | 2019-04 | `c5c258b` (2019-04-01, "projeto inicial laravel 5.8"); `92b00f0` (2019-04-01, "remove frontend do skeleton, vamos de blade puro") | Ata kickoff 2019-04-02 | Accepted | — |
| 2 | Multi-tenancy por **schema por clínica** (LGPD) | 2019-04 (decidido) / 2019-05 (implementado) | `3b304c1` (2019-05-06, "wip tenancy"); `7a4da6a` (2019-05-08, "schema por clinica … search_path no middleware"); `797ec44` (2019-05-10, "comando tenants:migrate") | Ata kickoff 2019-04-02; `docs/ARQUITETURA.md` | **Superseded** (pela #11) | superseded by #11 |
| 3 | Lembretes por e-mail **síncronos** via cron (`lembretes:enviar`) | 2019-06 | `2187466` (2019-06-04, "lembrete de consulta por email") | Slack #arquitetura 2019-06-03 | **Superseded** (pela #4) | superseded by #4 |
| 4 | Fila de notificações com **Redis + worker dedicado** | 2020-02 | `e4cf1d5` (2020-02-12, "redis e worker no docker-compose"); `2fb26b9` (2020-02-13, "job de envio do lembrete"); `d79772d` (2020-02-17, "lembretes:enviar vira lembretes:enfileirar") | Slack #arquitetura 2020-02-11 a 17 | Accepted | supersedes #3 |
| 5 | Abstração **`CanalLembrete`** + SMS via **Twilio** | 2020-03 | `850b301` (2020-03-10, "interface de canal pros lembretes"); `8aad430` (2020-03-12, "canal de sms (twilio)") | Slack #arquitetura 2020-03-10 a 16 | Accepted | relates to #4 |
| 6 | **API REST versionada `/api/v1` + Sanctum** (token opaco por dispositivo) | 2021-02 (decidido) / 2021-03 (implementado) | `4381c6b` (2021-03-02, "instala sanctum"); `e75f608` (2021-03-04, "login do paciente por token") | Slack #arquitetura 2021-02-17 a 24; `routes/api.php`; migration `personal_access_tokens` | Accepted | depends on #2 |
| 7 | Migração de infra: **VPS → AWS** (RDS, ElastiCache, app+worker) | 2021-06 | `69b2887` (2021-05-11, "configuração para rodar atrás do load balancer"); `cad4e26` (2021-06-08, "remove script de deploy da vps"); `d93c79b` (2021-06-15, "scheduler em contêiner próprio") | Slack #arquitetura 2021-06-07 | Accepted | — |
| 8 | Anexos em **S3 com URL pré-assinada** | 2021-08 | `72295a3` (2021-08-10, "disco s3 e serviço s3 local no compose"); `1eec607` (2021-08-11, "anexos no s3 com url temporária") | Slack #arquitetura 2021-08-10 a 18; `config/filesystems.php` | Accepted | relates to #7 |
| 9 | **Sessões no Redis** (saem de arquivo) | 2021-08 | `4e96d46` (2021-08-17, "sessões no redis") | Slack #arquitetura 2021-08-10 a 18; `SESSION_DRIVER=redis` | Accepted | relates to #7 |
| 10 | **Criptografia de campo** (`cpf`, `notas_clinicas`) + `cpf_hash` (HMAC) | 2022-05 | `1be1d22` (2022-05-10, "criptografia de cpf e notas clínicas"); `98ff77d` (2022-05-12, "busca de paciente por cpf com hash"); `1896d92` (2022-05-17, "comando para criptografar dados existentes") | E-mail DPO 2022-05-03; migrations `2022_05_10`/`2022_05_12`; `app/Criptografia` | Accepted | — |
| 11 | Tenancy **schema único + `tenant_id` + escopo global** (`BelongsToTenant`) | 2022-05 (decidido) / 2022-06 (implantado) | `396964c` (2022-06-07, "escopo global de tenant"); `08fab1a` (2022-06-09, "tabelas da clínica no schema public com tenant_id"); `827b1b7` (2022-06-28, "remove schema por clínica") | Ata tenancy 2022-05-20; e-mail DPO; migration `2022_06_09` | Accepted | supersedes #2; depends on #10 |
| 12 | **WhatsApp como canal principal** (Meta Cloud API direta), SMS de fallback | 2023-09 | `174d1ba` (2023-09-05, "canal de whatsapp pela cloud api"); `16d93d2` (2023-09-12, "whatsapp como canal principal com fallback para sms") | Slack #geral 2023-09-12 | Accepted | amends #5 |
| 13 | Upgrade **Laravel 10 + PHP 8.2** (+ versionar `composer.lock`) | 2023-07 | `40d1dc9` (2023-07-11, "upgrade para laravel 10 e php 8.2"; mesmo commit versiona o `composer.lock`) | Slack #arquitetura 2023-07-05; `composer.json` (`^8.2`, `^10.10`) | Accepted | — |

### 9.2 Candidatas a avaliar (resolvidas na seção 2.2)

| Candidata | Fonte | Evidência (commit) | Classificação final |
|-----------|-------|--------------------|---------------------|
| Busca com Laravel Scout + Meilisearch (testada e **revertida**) | Slack #geral 2023-05-09 a 2023-06-07 | `a08461f` (2023-05-16, "busca com scout (poc)"); `0494bd3` (2023-05-16, "meilisearch no compose"); `8629f57` (2023-05-18, "indexa pacientes"); reverts `a9de541`/`307e564`/`c99efbb` (2023-06-06) | **Vira ADR `Rejected`** — decisão de adotar (busca com motor externo) e depois reverter; há opções e motivo registrados no rastro |
| Migração de schema → "por que não banco-por-clínica / RLS" | Ata tenancy 2022-05-20 (opções a/b/c/d) | (mesmos commits da #11) | **Conteúdo** da ADR #11 (seção "opções consideradas"), não ADR separada |
| Autenticação por JWT (tymon/jwt-auth) descartada em favor de Sanctum | Slack #arquitetura 2021-02-17 | sem commit de `jwt`/`tymon` no `git log` (grep vazio) | **Alternativa** da ADR #6 (opções consideradas), não ADR separada |

### 9.3 Candidatas a **não pedia ADR** (descartados — ≥4 com evidência + 3 Es)

| Candidata | Fonte | Evidência (commit) | Por que fica de fora (3 Es) |
|-----------|-------|--------------------|------------------------------|
| Troca php-cs-fixer → **Pint** | Slack #geral 2023-01-10; `pint.json` | `d179407` (2023-01-10, "troca php-cs-fixer pelo pint"); `97ab0bf` (2023-01-10, "aplica o pint") | Não estrutural: formatação, não muda arquitetura |
| "Separar agenda num **microsserviço** em 2020" | `docs/ARQUITETURA.md` (Próximos passos) | sem commit (`git log --grep microservi` vazio) | Nunca foi decidido nem implementado — é plano, não decisão |
| **GraphQL** para o app do paciente | `docs/ARQUITETURA.md` (Próximos passos) | sem commit (`git log --grep graphql` vazio) | Nunca aconteceu; o real foi REST (divergência → ADR #6) |
| Versionar o **`composer.lock`** | Slack #arquitetura 2023-07-05 | `40d1dc9` (2023-07-11, mesmo commit do upgrade Laravel 10) | Não estrutural; prática de dependência, não arquitetura |
| Bug de **fuso horário** (UTC × Brasília) nos lembretes | Slack #geral 2022-11-08 | `81c9949` (2022-11-08, "fix: lembretes saindo 3h adiantados") | É **bug**, não decisão |
| Status `faltou`/`realizado` no agendamento | Slack #arquitetura 2020-10-05 | `fc66a73` (2020-10-07, "status faltou e realizado") | Feature pequena, não decisão estrutural |
| Push notification do app | Slack #arquitetura 2021-11-03 | sem commit (`git log --grep push/notificac` vazio) | Feature de produto, não decisão arquitetural |

### 9.4 Grafo de relações (hipótese para o Mermaid do índice)

```
ADR-001 (monólito Blade)
ADR-002 (schema por clínica) ──superseded by──▶ ADR-011 (schema único + tenant_id)
ADR-003 (e-mail síncrono) ──superseded by──▶ ADR-004 (fila Redis + worker)
ADR-004 ──relates to──▶ ADR-005 (CanalLembrete + SMS)
ADR-005 ──amended by / relates to──▶ ADR-012 (WhatsApp)
ADR-002 ◀──depends on── ADR-006 (API /api/v1 + Sanctum)
ADR-010 (criptografia de campo) ◀──depends on── ADR-011 (unificação)
ADR-007 (AWS) ──relates to──▶ ADR-008 (S3) e ADR-009 (sessões Redis)
```

### 9.5 Divergências entre fontes (registrar, não "corrigir")

1. **GraphQL × REST** — `docs/ARQUITETURA.md` (jul/2019, "Próximos passos") previa *"App do paciente em React Native, consumindo uma API GraphQL"*. O que aconteceu de fato, em 2021, foi API **REST** `/api/v1` + Sanctum (Slack #arquitetura 2021-02-17; commits `4381c6b`+). Nenhum commit de GraphQL existe no `git log`. → registrar a divergência na **ADR #6**; GraphQL entra na lista de descartados (9.3).
2. **Microsserviço de agenda × monólito mantido** — o mesmo `ARQUITETURA.md` previa *"separar a agenda num microsserviço em 2020"*. Nunca houve commit (`git log --grep microservi` vazio) e o sistema segue monólito no HEAD. → descartado (9.3).
3. **Motivo da unificação do banco (ata × Slack #geral)** — a ata de 2022-05-20 registra que a economia no RDS **não foi o motivo** da escolha do schema único (*"Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy"*). Já a CEO, em 2023-10-17 no #geral, afirma *"a unificação do banco foi pra economizar no RDS"* (e o Thiago confirma que a conta caiu). → **divergência sobre o porquê**: a ADR #11 deve adotar a ata (fonte primária da decisão) e registrar a divergência.
4. **"Push notification do app" (Slack) × ausência no git** — o #arquitetura cita um "PR de push notification do app" em 2021-11-03, mas `git log` não tem nenhum commit com "push"/"notificac". Não dá para provar se foi mergeado, renomeado ou revertido. Como é feature (não decisão), fica em 9.3; se for citado em outro lugar, marcar **Needs Input**.
5. **Datas ata × commit (kickoff)** — a ata é de 2019-04-02, mas os commits iniciais (`c5c258b`, `92b00f0`) são de 2019-04-01 (o repositório já existia um dia antes da reunião). Não muda a decisão, só a janela de datas da ADR #1.
6. **"minio" (Slack 2021) × `s3mock` (HEAD)** — o #arquitetura de 2021-08-11 diz *"minio no compose de dev"*, mas o compose atual usa `adobe/s3mock` (trocado em `23ac85a`, 2025-07-08). Detalhe de infra para o HLD/C4 — o retrato do HEAD deve dizer `s3mock`, não `minio`.

### 9.6 Lacunas de "porquê" (vão virar Needs Input nas ADRs)

| Decisão | O que a fonte não responde |
|---------|-----------------------------|
| #7 VPS → AWS | Nenhum rastro explica **por que** saíram da VPS para a AWS — o Slack 2021-06-07 só *anuncia* a migração concluída. Há sinais indiretos de escala (2ª instância/load balancer em `69b2887`, 2021-05-11; "disco da VPS tá em 85%" no Slack 2020-05-06), mas o motivo explícito não está registrado → **Needs Input** no "porquê". |
| #13 Laravel 10 + PHP 8.2 | O Slack 2023-07-05 só anuncia o upgrade em staging; não há discussão do porquê nem das alternativas → **Needs Input** no "porquê". |

> **Conferência final (Fase 7):** antes de entregar, verificar no `git log` que todo hash/caminho citado nas ADRs existe (`git cat-file -e <hash>` e `git log main --oneline -- <caminho>`). O que não tiver prova vira **Needs Input** ou sai da lista.
