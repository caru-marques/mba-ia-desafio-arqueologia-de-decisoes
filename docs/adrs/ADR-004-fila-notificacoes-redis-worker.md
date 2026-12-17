# ADR-004: Fila de notificações com Redis + worker dedicado

* Status: Accepted
* Data: 2020-02-12

## Contexto

Em 2020-02-11, a Clínica Movimento reclamou de lembretes duplicados (paciente recebia duas ou três vezes). O diagnóstico: o `lembretes:enviar` levou 14 minutos numa execução; como o cron chama a cada 10 minutos, a execução seguinte começava antes da anterior acabar e ambas pegavam os mesmos agendamentos. O envio era síncrono (uma conexão SMTP por e-mail), com o SMTP da VPS lento à tarde.

## Opções consideradas

### Opção 1: `withoutOverlapping` no schedule (paliativo)

- Descartada: a execução seguinte só pula e os lembretes atrasam; resolve a duplicação, não o tempo.

### Opção 2: Fila com driver `database`

- Descartada: o worker faria polling e lock na tabela de jobs o tempo todo, pesando no Postgres (já apertado na VPS à tarde); e havia a dúvida de em qual schema a tabela ficaria.

### Opção 3: SQS (AWS)

- Descartada: "a gente nem tá na aws"; não abrir conta na AWS só para ter fila. "Se um dia a gente for pra lá a gente revê."

### Opção 4: Redis + worker dedicado (escolhida)

- Sobe um container de Redis na VPS e roda o worker num container separado. O comando vira `lembretes:enfileirar` (só seleciona e despacha um job por lembrete); o job `EnviarLembreteAgendamento` vai para a fila `notificacoes` (separada da `default`); uma trava no cache por agendamento evita despachar o mesmo lembrete duas vezes se o worker atrasar.

## Decisão

Passar o envio de lembretes para uma **fila em Redis com worker dedicado**: o comando `lembretes:enfileirar` seleciona os agendamentos e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes`.

## Consequências

### Positivas

- O enfileiramento caiu para ~3 segundos ("o enfileirar tá rodando em 3 segundos agora", 2020-02-17).
- Fim das duplicações ("nenhuma reclamação de duplicado desde ontem", 2020-02-18).
- Jobs ficam no Redis e podem ser reprocessados em caso de falha (o que foi usado no incidente de 2022-04-12).

### Negativas

- Mais um serviço (Redis) e um container (worker) para operar e monitorar.

## Evidências

- Commit `e4cf1d529e4d30ee85d420fffeab644f8dae13a1` (2020-02-12) — "redis e worker no docker-compose".
- Commit `2fb26b9ebbc342e65fed1f6393d6ac6b0b666f3d` (2020-02-13) — "job de envio do lembrete".
- Commit `d79772dcc23b7b2158cfb6e051cba7285b812311` (2020-02-17) — "lembretes:enviar vira lembretes:enfileirar".
- Arquivo `app/Jobs/EnviarLembreteAgendamento.php` (fila `notificacoes`), `app/Console/Commands/EnfileirarLembretes.php`, `config/queue.php` (conexão `redis`).
- Rastro: Slack #arquitetura — `contexto/slack/arquitetura.md`, mensagens de 2020-02-11 a 17.

## Relações

- **supersedes** [ADR-003](ADR-003-lembretes-email-sincrono-cron.md)
- **relates to** [ADR-005](ADR-005-canal-lembrete-sms-twilio.md)
