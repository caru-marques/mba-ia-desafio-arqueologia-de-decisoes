# ADR-005: Abstração `CanalLembrete` + SMS via Twilio

* Status: Accepted
* Data: 2020-03-10

## Contexto

Em 2020-03-10, a Helena relatou que seis clínicas diziam que o paciente não lê e-mail; a Odonto Vila Mariana mediu faltas de 22% em fevereiro. As clínicas pediam SMS (e várias pediam WhatsApp).

## Opções consideradas

### Opção 1: Continuar só no e-mail e melhorar texto/horário

- Descartada: "o paciente não abre o e-mail, não é questão de horário"; ficar só no e-mail não resolve as faltas.

### Opção 2: SMS via Twilio (escolhida)

- "SMS dá pra fazer rápido"; Twilio tem API simples e número brasileiro.

### Opção 3: WhatsApp oficial

- Adiada: "whatsapp oficial hoje é bem burocrático". Helena pediu "um dia vai ter WhatsApp, deixa preparado".

## Decisão

Adicionar **SMS via Twilio** como canal de lembrete. Para não acoplar o job ao provedor — e preparar o WhatsApp futuro — o job não chama o Twilio diretamente: cria-se a interface **`CanalLembrete`** com `enviar($paciente, $mensagem)`, e e-mail e SMS viram implementações dela. O canal é escolhido por configuração (inicialmente um canal para todo mundo, configurado no `.env`).

## Consequências

### Positivas

- Um novo canal vira só mais uma implementação da interface (sem mexer no job). Isso "se pagou" depois, em 2023, na entrada do WhatsApp (ver ADR-014).
- SMS reduziu as faltas em relação ao e-mail.

### Negativas

- Custo por mensagem.
- Dependência de provedor externo (sujeito a instabilidade/timeout — ver Slack 2024-03-12).

## Evidências

- Commit `850b301b9730bc3157ab30506e9cbb5809d42bc2` (2020-03-10) — "interface de canal pros lembretes".
- Commit `8aad430050f5c92105c156df9f0f32b597241d66` (2020-03-12) — "canal de sms (twilio)".
- Arquivo `app/Lembretes/CanalLembrete.php` (interface), `app/Lembretes/Canais/SmsTwilio.php`.
- Rastro: Slack #arquitetura — `contexto/slack/arquitetura.md`, mensagens de 2020-03-10 a 16.

## Relações

- **relates to** [ADR-004](ADR-004-fila-notificacoes-redis-worker.md)
- **amended by** [ADR-014](ADR-014-whatsapp-canal-principal.md)
