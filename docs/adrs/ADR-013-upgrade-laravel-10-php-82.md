# ADR-013: Upgrade Laravel 10 + PHP 8.2 (+ versionar `composer.lock`)

* Status: Accepted
* Data: 2023-07-05

## Contexto

Em 2023-07-05, o Rafael anunciou: "laravel 10 + php 8.2 rodando em staging. testes passando, vou deixar uns dias antes de ir pra produção". Para fora, "a api não mudou nada, só dependência"; e "o composer.lock vai passar a ser versionado".

## Opções consideradas

O rastro não registra as alternativas consideradas nem o porquê do upgrade — apenas o anúncio do estado em staging (**Needs Input**). O histórico mostra uma trajetória de upgrades sucessivos (Laravel 6 em 2019, Laravel 8 em 2021, Laravel 9 em 2022 — commits `5f57d55`, `2069974`, `9cae2ef`), sugerindo um padrão de manter o framework atualizado, mas sem registro explícito de motivação nesta ocasião.

## Decisão

Fazer o **upgrade para Laravel 10 e PHP 8.2** (sem mudança no contrato da API) e passar a **versionar o `composer.lock`**.

## Consequências

### Positivas

- Framework e PHP em versões suportadas (segurança e desempenho).
- Dependências travadas via `composer.lock`.

### Negativas

- Esforço de upgrade e ajustes de código (ex.: commit `9e96e89` "fix: tipos de retorno depois do upgrade").

## Evidências

- Commit `40d1dc920a67d06ba275319ba5a08b52ea31e078` (2023-07-11) — "chore: upgrade para laravel 10 e php 8.2".
- Arquivo `composer.json` (`"php": "^8.2"`, `"laravel/framework": "^10.10"`).
- Rastro: Slack #arquitetura — `contexto/slack/arquitetura.md`, mensagem de 2023-07-05.

## Relações

Nenhuma.
