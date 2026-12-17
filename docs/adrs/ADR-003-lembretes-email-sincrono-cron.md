# ADR-003: Lembretes por e-mail síncronos via cron (`lembretes:enviar`)

* Status: Superseded
* Data: 2019-06-03

## Contexto

O MVP exigia lembrete do atendimento por e-mail (kickoff de 2019-04-02). A implementação foi um comando `lembretes:enviar` agendado no cron a cada 10 minutos, que enviava e-mail — de forma síncrona, pelo SMTP configurado no `.env` — para os agendamentos das próximas 24 horas e gravava `lembrete_enviado_em`.

## Opções consideradas

O rastro não registra alternativas discutidas em 2019. A escolha do envio síncrono foi pragmática, explicitada depois no Slack de 2020-02-11: "por enquanto síncrono mesmo, são 3 clínicas" e, no mesmo thread, "quando eu escrevi isso eram 3 clínicas e rodava em 20 segundos". Não há registro de outra opção avaliada naquele momento (**Needs Input**).

## Decisão

Enviar os lembretes de forma **síncrona** (uma conexão SMTP por e-mail, direto dentro do comando), pelo comando `lembretes:enviar` rodando no cron a cada 10 minutos, usando o SMTP do provedor da VPS.

## Consequências

### Positivas

- Simples de implementar; sem infraestrutura adicional.
- Adequado ao volume inicial (3 clínicas; ~20 segundos por execução).

### Negativas

- O tempo de execução cresce com o número de agendamentos.
- Execuções sobrepostas do cron pegam os mesmos agendamentos e geram lembretes duplicados — o que, em 2020, motivou a substituição desta decisão (ver ADR-004).

## Evidências

- Commit `2187466d07265a1f018c23af82235832e0d99297` (2019-06-04) — "lembrete de consulta por email".
- Arquivo `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`.
- Rastro: Slack #arquitetura — `contexto/slack/arquitetura.md`, mensagens de 2019-06-03 ("lembrete por e-mail pronto. comando `lembretes:enviar` no cron a cada 10 min … por enquanto síncrono mesmo, são 3 clínicas").

## Relações

- **superseded by** [ADR-004](ADR-004-fila-notificacoes-redis-worker.md)
