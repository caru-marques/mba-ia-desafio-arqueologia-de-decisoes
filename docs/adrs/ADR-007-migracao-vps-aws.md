# ADR-007: Migração de infraestrutura VPS → AWS

* Status: Accepted
* Data: 2021-06-07

## Contexto

Em 2021-06-07, o Rafael anunciou no #arquitetura que "a migração da VPS pra AWS terminou na sexta [2021-06-04]: RDS, ElastiCache, aplicação e worker rodando lá; a VPS desliga dia 30". O Thiago havia entrado naquele mesmo dia para cuidar de infra. Antes disso, em 2021-05-11, havia entrado um commit de "configuração para rodar atrás do load balancer" (a 2ª instância), indicando preparação para escala.

## Opções consideradas

O rastro não registra as alternativas consideradas nem o motivo da saída da VPS — apenas o anúncio da conclusão (**Needs Input**). Há sinais indiretos de escala: a 2ª instância atrás do load balancer (commit `69b2887`, 2021-05-11) e "o disco da VPS tá em 85%" (Slack 2020-05-06), mas nenhum registro explícito do "porquê".

## Decisão

Migrar a produção da VPS para a **AWS**: Postgres gerenciado (RDS), Redis gerenciado (ElastiCache), aplicação e worker rodando na AWS, com o scheduler em contêiner próprio. A VPS é desligada após a migração.

## Consequências

### Positivas

- Infraestrutura gerenciada (RDS/ElastiCache).
- Viabiliza múltiplas instâncias atrás do load balancer, o que em 2021-08 motivou as ADR-008 (anexos no S3) e ADR-009 (sessões no Redis).

### Negativas

- **Needs Input**: as fontes não registram os custos/trade-offs da migração nem por que a VPS deixou de atender.

## Evidências

- Commit `69b2887b6af87ae28086a233c1d35914f7a477fa` (2021-05-11) — "chore: configuração para rodar atrás do load balancer".
- Commit `cad4e262aea79e3908d6ed40c086e6c8707fd116` (2021-06-08) — "chore: remove script de deploy da vps".
- Commit `d93c79ba68e899bda630e253308c6f2448b2a726` (2021-06-15) — "feat(infra): scheduler em contêiner próprio".
- Arquivo `docker-compose.yml` (serviços `nginx`, `app`, `worker`, `scheduler`, `postgres`, `redis`, `s3`).
- Rastro: Slack #arquitetura — `contexto/slack/arquitetura.md`, mensagem de 2021-06-07.

## Relações

- **relates to** [ADR-008](ADR-008-anexos-s3-url-preassinada.md)
- **relates to** [ADR-009](ADR-009-sessoes-redis.md)
