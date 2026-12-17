# ADRs — Índice e linha do tempo (Horalis)

Este índice reúne as decisões arquiteturais reconstruídas da **Horalis** (2019–2023) a partir do código, do histórico do git e dos rastros incompletos em `contexto/`. Cada ADR segue o formato MADR e registra **uma única decisão**, com status, data, evidências (hash de commit + caminho de arquivo) e as relações com as demais.

**Status possíveis:** `Accepted` (vigente), `Superseded` (substituída por outra ADR), `Rejected` (avaliada e rejeitada), `Proposed` e `Deprecated`.

---

## Lista de ADRs

| # | Título | Status | Data | Link |
|---|--------|--------|------|------|
| 001 | Monólito PHP/Laravel com telas Blade (sem front-end separado) | Accepted | 2019-04-02 | [ADR-001-monolito-laravel-blade.md](ADR-001-monolito-laravel-blade.md) |
| 002 | Multi-tenancy por schema por clínica (LGPD) | Superseded | 2019-04-02 | [ADR-002-tenancy-schema-por-clinica.md](ADR-002-tenancy-schema-por-clinica.md) |
| 003 | Lembretes por e-mail síncronos via cron (`lembretes:enviar`) | Superseded | 2019-06-03 | [ADR-003-lembretes-email-sincrono-cron.md](ADR-003-lembretes-email-sincrono-cron.md) |
| 004 | Fila de notificações com Redis + worker dedicado | Accepted | 2020-02-12 | [ADR-004-fila-notificacoes-redis-worker.md](ADR-004-fila-notificacoes-redis-worker.md) |
| 005 | Abstração `CanalLembrete` + SMS via Twilio | Accepted | 2020-03-10 | [ADR-005-canal-lembrete-sms-twilio.md](ADR-005-canal-lembrete-sms-twilio.md) |
| 006 | API REST versionada `/api/v1` + Sanctum (token opaco por dispositivo) | Accepted | 2021-02-17 | [ADR-006-api-rest-v1-sanctum.md](ADR-006-api-rest-v1-sanctum.md) |
| 007 | Migração de infraestrutura VPS → AWS | Accepted | 2021-06-07 | [ADR-007-migracao-vps-aws.md](ADR-007-migracao-vps-aws.md) |
| 008 | Anexos em S3 com URL pré-assinada | Accepted | 2021-08-10 | [ADR-008-anexos-s3-url-preassinada.md](ADR-008-anexos-s3-url-preassinada.md) |
| 009 | Sessões no Redis (saem de arquivo) | Accepted | 2021-08-10 | [ADR-009-sessoes-redis.md](ADR-009-sessoes-redis.md) |
| 010 | Criptografia de campo (`cpf`, `notas_clinicas`) + `cpf_hash` (HMAC) | Accepted | 2022-05-04 | [ADR-010-criptografia-campo-cpf-hash.md](ADR-010-criptografia-campo-cpf-hash.md) |
| 011 | Tenancy em schema único + `tenant_id` + escopo global (`BelongsToTenant`) | Accepted | 2022-05-20 | [ADR-011-tenancy-schema-unico-tenant-id.md](ADR-011-tenancy-schema-unico-tenant-id.md) |
| 012 | Busca com Laravel Scout + Meilisearch (testada e revertida) | Rejected | 2023-06-06 | [ADR-012-busca-scout-meilisearch.md](ADR-012-busca-scout-meilisearch.md) |
| 013 | Upgrade Laravel 10 + PHP 8.2 (+ versionar `composer.lock`) | Accepted | 2023-07-05 | [ADR-013-upgrade-laravel-10-php-82.md](ADR-013-upgrade-laravel-10-php-82.md) |
| 014 | WhatsApp como canal principal (Meta Cloud API) com SMS de fallback | Accepted | 2023-09-12 | [ADR-014-whatsapp-canal-principal.md](ADR-014-whatsapp-canal-principal.md) |

**Total:** 14 ADRs (11 Accepted, 1 Rejected, 2 Superseded), numeradas de `001` a `014` sem buracos e em ordem cronológica da data da decisão.

---

## Linha do tempo

| Período | Decisão |
|---------|---------|
| **2019** | **abr** — Monólito Laravel/Blade (ADR-001); multi-tenancy por schema por clínica (ADR-002) · **jun** — lembretes por e-mail síncronos via cron (ADR-003) |
| **2020** | **fev** — fila de notificações Redis + worker (ADR-004) · **mar** — abstração `CanalLembrete` + SMS via Twilio (ADR-005) |
| **2021** | **fev** — API REST `/api/v1` + Sanctum (ADR-006) · **jun** — migração VPS → AWS (ADR-007) · **ago** — anexos no S3 (ADR-008) e sessões no Redis (ADR-009) |
| **2022** | **mai** — criptografia de campo + `cpf_hash` (ADR-010) · **mai** — tenancy em schema único + `tenant_id` (ADR-011) |
| **2023** | **jun** — Scout + Meilisearch testada e rejeitada (ADR-012) · **jul** — upgrade Laravel 10 + PHP 8.2 (ADR-013) · **set** — WhatsApp como canal principal (ADR-014) |

---

## Grafo de relações

O grafo abaixo contém **uma seta por par** de ADRs relacionadas. Toda relação declarada na seção **Relações** de cada ADR aparece aqui (e nenhuma seta existe sem correspondência nos metadados).

```mermaid
flowchart LR
    ADR001["ADR-001<br/>Monólito Laravel/Blade"]
    ADR002["ADR-002<br/>Schema por clínica"]
    ADR003["ADR-003<br/>E-mail síncrono"]
    ADR004["ADR-004<br/>Fila Redis + worker"]
    ADR005["ADR-005<br/>CanalLembrete + SMS"]
    ADR006["ADR-006<br/>API REST /v1 + Sanctum"]
    ADR007["ADR-007<br/>VPS → AWS"]
    ADR008["ADR-008<br/>Anexos S3"]
    ADR009["ADR-009<br/>Sessões Redis"]
    ADR010["ADR-010<br/>Criptografia de campo"]
    ADR011["ADR-011<br/>Schema único + tenant_id"]
    ADR012["ADR-012<br/>Scout/Meilisearch"]
    ADR013["ADR-013<br/>Laravel 10 + PHP 8.2"]
    ADR014["ADR-014<br/>WhatsApp + fallback SMS"]

    ADR002 -- "superseded by" --> ADR011
    ADR003 -- "superseded by" --> ADR004
    ADR005 -- "amended by" --> ADR014
    ADR004 -- "relates to" --> ADR005
    ADR006 -- "depends on" --> ADR002
    ADR011 -- "depends on" --> ADR010
    ADR007 -- "relates to" --> ADR008
    ADR007 -- "relates to" --> ADR009
```

As ADRs **001**, **012** e **013** não declaram nenhuma relação nos metadados e por isso aparecem como nós isolados (sem setas).

---

## Candidatos avaliados que não viraram ADR (regra dos 3 Es)

Nem toda mudança merece uma ADR. Um candidato só vira ADR quando a decisão é **Estrutural** (impacta arquitetura), **não é Evidente** (tem alternativas reais a registrar) e é **Estável** (não é bug/feature passageira). Os candidatos abaixo foram avaliados e ficaram de fora por não passarem nesse filtro:

| Candidata | Evidência | Por que não virou ADR (3 Es) |
|-----------|-----------|------------------------------|
| Troca php-cs-fixer → **Pint** | `d179407` (2023-01-10, "troca php-cs-fixer pelo pint"); `97ab0bf` (aplica o pint); `pint.json` | **Não estrutural** — formatação de código, não muda arquitetura. |
| "Separar a agenda num **microsserviço** (2020)" | sem commit (`git log --grep microservi` vazio); só em `docs/ARQUITETURA.md` | **Não é decisão** — plano nunca implementado; não há escolha estável a registrar. |
| **GraphQL** para o app do paciente | sem commit (`git log --grep graphql` vazio); só em `docs/ARQUITETURA.md` | **Não aconteceu** — o que foi decidido de fato é REST (ver ADR-006); divergência registrada lá. |
| Versionar o **`composer.lock`** | `40d1dc9` (2023-07-11, mesmo commit do upgrade Laravel 10) | **Não estrutural** — prática de gestão de dependência, não arquitetura. |
| Bug de **fuso horário** (UTC × Brasília) nos lembretes | `81c9949` (2022-11-08, "fix: lembretes saindo 3h adiantados") | **Não é decisão** — é bug corrigido, não uma escolha arquitetural. |
| Status `faltou`/`realizado` no agendamento | `fc66a73` (2020-10-07, "status faltou e realizado") | **Não estrutural** — feature pequena, sem impacto arquitetural. |
| **Push notification** do app | sem commit (`git log --grep push` vazio); citação no Slack #arquitetura 2021-11-03 | **Não estrutural** — feature de produto, não decisão de arquitetura. |

> Fonte de validação: seção 9.3 do [PLANO-IMPLEMENTACAO.md](PLANO-IMPLEMENTACAO.md) (levantamento validado contra o `git log` na Fase 1).
