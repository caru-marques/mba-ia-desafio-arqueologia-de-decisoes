# ADR-001: Monólito PHP/Laravel com telas Blade (sem front-end separado)

* Status: Accepted
* Data: 2019-04-02

## Contexto

No kickoff técnico de 2019-04-02, a Horalis definiu o MVP com prazo inegociável de três meses (três clínicas parceiras em produção no começo de julho). O time inicial eram duas pessoas (Rafael e Juliana), ambas com domínio de PHP/Laravel. O escopo do MVP era agenda por profissional com bloqueio de horários, cadastro de pacientes, marcação/remarcação/cancelamento pela recepção, lembrete por e-mail e relatório mensal — telas de formulário e listagem, sem interface muito dinâmica. Ficaram de fora do MVP o app do paciente, pagamento online, prontuário completo e integração com convênios.

## Opções consideradas

### Opção 1: Monólito em PHP/Laravel com telas renderizadas no servidor em Blade (escolhida)

- Motivo (registrado na ata): o time domina PHP e Laravel e já entregou projetos assim; com três meses de prazo não há espaço para aprender stack nova nem para manter dois projetos (API + front); as telas do MVP são formulários e listagens.

### Opção 2: Back-end em Node com uma SPA em React

- Descartada: ninguém do time tem experiência real com essa combinação e o prazo não comporta a curva de aprendizado. Rafael comentou que pode fazer sentido rever no futuro se houver app ou front mais rico, mas não agora.

## Decisão

Construir a Horalis como um monólito em PHP com Laravel, com as telas renderizadas no servidor em **Blade** e **sem front-end separado** (sem build de JavaScript).

## Consequências

### Positivas

- Entrega rápida dentro do prazo do MVP.
- Um único projeto para construir e manter (sem separar API e front).
- O time já domina a stack.

### Negativas

- Interface acoplada ao back-end; limita interfaces muito dinâmicas (reconhecido no kickoff, com intenção de "rever no futuro").

## Evidências

- Commit `c5c258bd3a316b8e48b29a39dea2534a5dbe3a39` (2019-04-01) — "projeto inicial (laravel 5.8)".
- Commit `92b00f0e34422d1bbdec3530c7f7677bfaa929cc` (2019-04-01) — "remove frontend do skeleton, vamos de blade puro".
- Arquivo `composer.json` (`"laravel/framework"`); views Blade em `resources/views/layouts/painel.blade.php` e `resources/views/agenda/index.blade.php`; CSS simples em `public/css/painel.css`.
- Rastro: ata do kickoff técnico — `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2 "Stack e forma de construir o sistema".

> **Divergência de datas (registrada, não corrigida):** os commits iniciais são de 2019-04-01, um dia antes da ata (2019-04-02) — o repositório já existia antes da reunião. Isso não muda a decisão, apenas desloca a janela de datas.

## Relações

Nenhuma.
