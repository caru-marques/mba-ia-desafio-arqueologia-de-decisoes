# ADR-009: Sessões no Redis (saem de arquivo)

* Status: Accepted
* Data: 2021-08-10

## Contexto

No mesmo 2021-08-10 da ADR-008, com a 2ª instância atrás do balanceador, havia também "gente sendo deslogada do nada". O diagnóstico: a sessão estava em arquivo (`storage/framework/sessions`) — ao trocar de instância, a sessão se perdia. Rafael decidiu resolver no mesmo movimento da ADR-008.

## Opções consideradas

### Opção 1: Manter a sessão em arquivo

- Inviável com múltiplas instâncias (o problema em questão: sessão gravada numa instância não existe na outra).

### Opção 2: Sessão no Redis (escolhida)

- "A sessão vai pro Redis, que a gente já tem no ElastiCache" (da ADR-007); "é só `SESSION_DRIVER=redis`, usa a conexão que já existe".

## Decisão

Mover as sessões de arquivo para o **Redis**, via `SESSION_DRIVER=redis`, reaproveitando a conexão Redis já existente (ElastiCache).

## Consequências

### Positivas

- Sessão compartilhada entre instâncias: o usuário não perde o login ao ser atendido por outra instância.
- Reaproveita o ElastiCache já em uso, sem serviço novo.

### Negativas

- As sessões passam a depender do Redis (se o Redis cair, derruba sessões — o mesmo serviço que já sustenta a fila da ADR-004).

## Evidências

- Commit `4e96d46f731cf5273a2774d0e6f9f52b987d6af6` (2021-08-17) — "feat: sessões no redis".
- Arquivo `config/session.php` (`'driver' => env('SESSION_DRIVER', 'redis')`).
- Rastro: Slack #arquitetura — `contexto/slack/arquitetura.md`, mensagens de 2021-08-10.

## Relações

- **relates to** [ADR-007](ADR-007-migracao-vps-aws.md)
