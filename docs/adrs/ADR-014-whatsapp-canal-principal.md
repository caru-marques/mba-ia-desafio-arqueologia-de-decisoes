# ADR-014: WhatsApp como canal principal (Meta Cloud API) com SMS de fallback

* Status: Accepted
* Data: 2023-09-12

## Contexto

Em 2023-09-12, o Rafael anunciou que o WhatsApp passava a ser o canal principal dos lembretes em todas as clínicas, com SMS de fallback. O piloto (40 clínicas, julho e agosto) havia reduzido as faltas de 18% para 11%. O WhatsApp só vai para paciente com `aceita_whatsapp` marcado; sem aceite, ou se a mensagem falhar, sai SMS como antes.

## Opções consideradas

### Opção 1: Ficar apenas no SMS

- Questionada pelo Thiago ("por que não ficamos só no SMS, já que funcionava?"). Resposta do Rafael: "o SMS é o 18% do piloto; é caro por mensagem e paciente lê muito menos que whatsapp".

### Opção 2: Usar um BSP para o WhatsApp

- Descartada: "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente".

### Opção 3: Meta Cloud API direta (escolhida)

- "A Cloud API direta ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete."

## Decisão

Usar o **WhatsApp pela Meta Cloud API direta** como **canal principal** dos lembretes, com **SMS de fallback** e **opt-in** (`aceita_whatsapp`) no cadastro do paciente. Implementado como mais uma implementação de `CanalLembrete`, com um `CanalComFallback` que tenta o WhatsApp e cai para o SMS.

## Consequências

### Positivas

- Queda de faltas (18% → 11% no piloto).
- Custo por mensagem menor que o SMS e leitura maior.
- A interface `CanalLembrete` de 2020 "se pagou": "quase não mexemos no job".

### Negativas

- Dependência da Meta Cloud API.
- O opt-in reduz o alcance (quem não aceita cai no SMS).

## Evidências

- Commit `174d1ba2171ab50deb1b0486cb7c47b5e2623919` (2023-09-05) — "feat: canal de whatsapp pela cloud api".
- Commit `16d93d2f5ca9cd398f70e06a17c8811a35c29fab` (2023-09-12) — "feat: whatsapp como canal principal com fallback para sms".
- Arquivo `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `config/lembretes.php` (`'canais' => ['whatsapp', 'sms']`).
- Rastro: Slack #geral — `contexto/slack/geral.md`, mensagens de 2023-09-12.

## Relações

- **amends** [ADR-005](ADR-005-canal-lembrete-sms-twilio.md)
