# ADR-012: Busca com Laravel Scout + Meilisearch (testada e revertida)

* Status: Rejected
* Data: 2023-06-06

## Contexto

Em 2023-05-09, as clínicas grandes reclamaram da busca de pacientes: se a recepção digita o nome com erro ou sem acento, não acha. Marcos e Thiago propuseram testar a busca com Laravel Scout + Meilisearch. Rafael condicionou: "é teste. duas semanas e a gente decide".

## Opções consideradas

### Opção 1: Manter a busca atual no banco (posição que acabou prevalecendo)

- A busca no banco dá conta do volume atual; se precisar, dá para melhorar o filtro por nome.

### Opção 2: Laravel Scout + Meilisearch (motor externo) — testada e rejeitada

- Testada por duas semanas (indexação e busca do painel via Scout). O resultado: "não compensou" — é mais um serviço para manter (índice, reindexação quando falha, backup, alerta) e, para o volume atual (a maior clínica tem ~30 mil pacientes), a diferença foi pequena.

## Decisão

Após o teste, **rejeitar** o motor de busca externo (Scout + Meilisearch) e **reverter** a adoção (três reverts na `main`, removendo o Scout, o Meilisearch do compose e a busca nova). Manter a busca no banco.

## Consequências

### Positivas

- Não adiciona um serviço novo para operar (índice, reindexação, backup, alerta).
- A busca no banco atende ao volume atual.

### Negativas

- A busca continua sem tolerância a erros de digitação/acento (a limitação original permanece).

## Evidências

- Commit `a08461fc0cb50af41cc54b34c174871369376799` (2023-05-16) — "feat: busca de pacientes com scout (poc)".
- Commit `0494bd3dd45e5b63bbc1907479ce7c6f4a39c626` (2023-05-16) — "chore: meilisearch no compose".
- Commit `8629f57bfac93805951caaa655e00a959f5058b8` (2023-05-18) — "feat: indexa pacientes no meilisearch".
- Reverts `a9de541185860b5e164fdb14b2c329185673d6e7`, `307e5646c83b09b9c5473f5ad69b03268945080b` e `c99efbbac1a1724a64b197d73d141070b8cf849b` (2023-06-06).
- Rastro: Slack #geral — `contexto/slack/geral.md`, mensagens de 2023-05-09 a 2023-06-07.

## Relações

Nenhuma.
