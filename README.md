# Arqueologia de Decisões da Horalis — como conduzi a IA

Este repositório é o fork público do desafio **Arqueologia de Decisões**. Ele entrega a reconstrução das decisões arquiteturais da **Horalis** (2019–2023) e o retrato da arquitetura **como ela está hoje** (HEAD do repositório), a partir de três fontes apenas: o **código**, o **histórico do git** e os **rastros incompletos** em `contexto/`.

Esta página substitui o enunciado original (o link está no fim) e conta **como o trabalho foi conduzido**: quais ferramentas de IA usei, em que ordem investiguei as fontes, que prompts escrevi, onde a IA errou e como eu percebi, e como navegar a entrega.

> **Regra que governou tudo:** fonte não é verdade absoluta. Toda afirmação de "porquê" precisava de origem (um commit, um arquivo ou um rastro). O que não tinha prova virou **Needs Input**, não resposta. O que só *parecia* plausível foi separado do que estava *provado*.

---

## O que foi entregue e onde está

| Artefato | Onde | O que contém |
|----------|------|--------------|
| **14 ADRs** | [`docs/adrs/ADR-*.md`](docs/adrs/) | cada decisão arquitetural em MADR, com status, data, evidências (hash de commit + caminho) e relações |
| **Índice das ADRs** | [`docs/adrs/README.md`](docs/adrs/README.md) | lista completa, linha do tempo, grafo Mermaid e os candidatos descartados pela regra dos 3 Es |
| **HLD do estado atual** | [`docs/HLD.md`](docs/HLD.md) | retrato do sistema no HEAD, nas dez seções do curso |
| **C4 (níveis 1–3)** | [`docs/c4/`](docs/c4/) | `horalis-c1.puml`, `horalis-c2.puml`, `horalis-c3.puml` na biblioteca C4 do PlantUML |
| **Plano de implementação** | [`docs/adrs/PLANO-IMPLEMENTACAO.md`](docs/adrs/PLANO-IMPLEMENTACAO.md) | artefato intermediário (não avaliado) com o mapa de decisões e os checklists por fase |

O único arquivo fora de `docs/` que mudou em relação ao base é este `README.md`. O código, a configuração, os testes e os rastros ficaram exatamente como vieram.

---

## Ferramentas de IA — e o papel de cada uma

**Claude Code (CLI, modo agente)** foi a única ferramenta de IA que usei para produzir a entrega. O papel dela não foi "gerar a documentação" e pronto: foi o de um **investigador com acesso ao terminal**, que eu conduzia passo a passo. Na prática ela executou quatro papéis distintos ao longo do trabalho:

1. **Arqueóloga do histórico** — rodava os comandos do `git log`/`git show`/`git diff` que eu pedia, varria `contexto/`, `docs/` e `app/`, e me trazia commits e trechos de fonte para eu decidir o que era decisão, bug ou plano.
2. **Redatora dos artefatos** — escrevia os rascunhos das ADRs, do HLD e dos diagramas C4 a partir das evidências que já tínhamos separado. O rascunho dela era sempre **ponto de partida**, nunca texto final.
3. **Verificadora de evidências** — conferia, antes de eu aceitar qualquer texto, se cada hash citado existia (`git cat-file -e <hash>`) e se cada caminho existia no HEAD ou em algum commit (`git log main --oneline -- <caminho>`).
4. **Compiladora dos diagramas** — rodava o `plantuml.jar` com `-checkonly` sobre `docs/c4/*.puml` assim que o primeiro nível ficava pronto, e não no fim.

**Ferramentas de apoio (não são IA):** o `plantuml.jar` (validar/compilar os `.puml`) e o próprio `git` (a fonte primária de tudo). **Não usei os plugins de ADR e C4 do curso** (fullcycle-claude-marketplace): o enunciado já alerta que a saída deles não segue o formato pedido aqui — traduz os status e a marcação Needs Input, usa outro formato de data e não cita commits —, então escrevi e conferi todo o texto diretamente via Claude Code, evidência por evidência.

---

## Como organizei o trabalho

Segui uma ordem que vai do **provar a base** para o **retratar o hoje**, sempre separando "investigar" de "escrever" — eu só escrevia uma ADR depois de ter o commit e o rastro na mão.

**Fase 0 — Preparação.** Fork público e clone completo (sem `--depth`); confirmei 163 commits a partir de abril/2019 e que o último commit do base (`683762f`) é ancestral da `main`.

**Fase 1 — Investigação.** Li as fontes nesta ordem: `contexto/LEIA-ME.md` (o aviso de que o material é incompleto e falado de memória), `docs/ARQUITETURA.md` (o retrato de 2019, já sabendo que estava desatualizado), o postmortem de 2022, e os rastros de `contexto/` (atas, e-mail da DPO, os dois canais do Slack). Só então li o **código no HEAD** (`app/`, `config/`, `routes/`, `database/migrations/`, `docker-compose.yml`, `composer.json`) e varri o histórico com `git log --oneline --reverse` e `git log -- <arquivo>`. Cruzei cada decisão candidata com dois eixos — *o que o histórico prova* e *o que os rastros explicam* — e montei o mapa (seção 9 do plano), classificando cada candidata em **vira ADR / não pedia ADR / é bug ou feature**.

**Fase 2 — ADRs.** Escrevi as 14 ADRs em MADR, em ordem cronológica, cada uma com evidência (pelo menos um hash + um caminho) e com as relações nas duas pontas. Onde a fonte não respondia o porquê, marcou **Needs Input**; onde as fontes divergiam, registrei a **divergência** e a fonte adotada.

**Fase 3 — Índice.** `docs/adrs/README.md` com a lista, a linha do tempo, o grafo Mermaid (uma seta por par, sem seta inventada) e os 7 candidatos descartados justificados pela regra dos 3 Es.

**Fase 4 — HLD.** `docs/HLD.md` retratando **o HEAD** (conferido contra `docker-compose.yml`, `config/`, `routes/`, migrations e `app/`), linkando as ADRs vigentes e colocando os riscos na seção de riscos.

**Fase 5 — C4.** Os três níveis em PlantUML, retratando o mesmo sistema do HLD (o de hoje, não o de 2019), com `-checkonly` rodando desde o primeiro nível.

**Fase 6 — Este README.** A história do processo.

**Fase 7 (a fazer)** — reproduzir exatamente o fluxo do avaliador antes de entregar.

---

## Prompts que escrevi

Abaixo, três dos prompts que escrevi e adaptei ao longo do trabalho, reproduzidos no formato em que os usei. Nenhum deles é um "gere tudo de uma vez": cada um pede à IA um movimento específico e exige a evidência na própria resposta.

**Prompt 1 — mapear decisões a partir das fontes (Fase 1).** O foco era fazer a IA levantar candidatas **com a evidência colada**, para eu conseguir auditar o "porquê" depois:

```text
Varra as fontes da Horalis na ordem: contexto/LEIA-ME.md, docs/ARQUITETURA.md,
docs/postmortems/, contexto/atas/, contexto/emails/ e contexto/slack/. Depois leia o
código no HEAD (app/, config/, routes/, database/migrations/, docker-compose.yml,
composer.json) e o histórico completo (git log --oneline --reverse e git log -- <arquivo>).

Monte uma tabela de "decisões candidatas". Para cada uma, preencha:
- o que mudou;
- quando (hash curto + data do commit que a implementa ou reverte);
- por que (qual rastro explica o motivo, se algum);
- se a fonte responde o "porquê" ou se fica em aberto.

Não escreva a ADR ainda. Separe cada candidata em três grupos: (a) vira ADR;
(b) não pedia ADR (aplique a regra dos 3 Es: estrutural, não evidente, estável);
(c) é bug ou feature, não decisão. Para os itens (b) e (c), anote a evidência que
justifica a exclusão. Onde as fontes divergirem, registre a divergência em vez de
"corrigir". Não invente motivo: se a fonte não diz, escreva "Needs Input".
```

**Prompt 2 — redigir uma ADR no formato certo (Fase 2).** Usei uma variação deste para cada decisão, passando junto o commit e o rastro já levantados:

```text
Escreva docs/adrs/ADR-NNN-titulo-em-kebab-case.md no formato MADR, em português,
para a decisão: <decisão>. Use status e data (AAAA-MM-DD) nos metadados.

Regras:
- uma única decisão por ADR;
- corpo com: contexto, opções consideradas, decisão, consequências positivas e negativas;
- evidências: pelo menos um hash de commit E um caminho de arquivo; se houver rastro
  do "porquê", cite-o;
- motivos, alternativas e consequências vêm das fontes — nada de opinião;
- o que a fonte não responde vira "Needs Input" (diga o que falta saber);
- se houver relação com outra ADR, use supersedes/superseded by/amends/amended by/
  depends on/relates to, com link, e deixe a ADR substituída com status Superseded.

Depois de escrever, confira você mesma: rode git cat-file -e <hash> para cada hash
citado e git log main --oneline -- <caminho> para cada caminho. Só me entregue o
texto se todos passarem.
```

**Prompt 3 — compilar os diagramas cedo (Fase 5).** O objetivo era pegar erro de sintaxe no primeiro nível, não no fim:

```text
Baixe o plantuml.jar das releases oficiais e rode:
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
Reporte o código de saída e, se houver erro, o trecho exato do .puml que falhou.
Repita a cada novo nível. O retrato dos três diagramas é o de HOJE (HEAD):
não pode aparecer mailhog, minio, VPS nem schema-por-clínica como atuais.
```

---

## Erros da IA que peguei — e a evidência que denunciou cada um

O enunciado avisa: *"a IA vai ser rápida e convincente. Toda vez que ela afirmar o porquê de uma decisão, pergunte de onde saiu."* Foram três os erros mais concretos que a IA cometeu (ou esteve a um passo de cometer) e que só a conferência contra a fonte impediu de entrar na entrega:

**1. Tratar um rastro antigo como estado atual — "minio" no lugar de `s3mock`.**
Lendo o Slack, a IA propôs descrever o mock de S3 do ambiente de dev como **MinIO**, porque o canal `#arquitetura` de 2021-08-10 diz *"minio no compose de dev"*. **Evidência que denunciou:** o `docker-compose.yml` do HEAD usa `adobe/s3mock:4.7.0` no serviço `s3`, e `git log -- docker-compose.yml` mostra que a troca aconteceu em `23ac85a` (2025-07-08). **Correção:** o HLD e o C2 registram `s3mock`, não `minio` — o rastro de 2021 está desatualizado em relação ao HEAD.

**2. Confiar num documento de arquitetura velho — GraphQL em vez de REST.**
O `docs/ARQUITETURA.md` (jul/2019) previa *"App do paciente em React Native, consumindo uma API GraphQL"*, e a IA chegou a tratar isso como o que aconteceu. **Evidência que denunciou:** `git log --grep graphql` volta **vazio** — não existe nenhum commit de GraphQL no histórico —, enquanto a API real nasce em `4381c6b` (instala Sanctum) e `e75f608` (login do paciente por token). **Correção:** a ADR-006 registra REST `/api/v1` + Sanctum e a **divergência** com o documento de 2019; GraphQL entrou na lista de descartados, não nas ADRs.

**3. Errar a numeração cronológica — WhatsApp antes do upgrade do Laravel.**
Na hipótese inicial, a IA numerou WhatsApp como ADR-012 e o upgrade Laravel 10 como ADR-013. **Evidência que denunciou:** as datas dos commits — o upgrade é `40d1dc9` (2023-07-11) e o WhatsApp é `16d93d2` (2023-09-12). **Correção:** reordenei por data (Laravel = ADR-013, WhatsApp = ADR-014) e a busca Scout/Meilisearch revertida entrou como ADR-012 (`Rejected`).

Além desses, houve duas divergências entre fontes que **não eram erro da IA**, mas que precisavam ficar registradas em vez de "corrigidas": o motivo da unificação do banco (a ata de 2022-05-20 diz que **não** foi economia; a CEO, em 2023-10-17, diz que **foi** — a ADR-011 adotou a ata, fonte primária da decisão) e as datas da ata de kickoff (2019-04-02) versus os commits iniciais (2019-04-01).

---

## Ordem sugerida de leitura

1. **`docs/adrs/README.md`** — o índice: a lista, a linha do tempo e o grafo de relações dão o mapa geral antes de entrar nos detalhes.
2. **`docs/adrs/ADR-*.md`** — em ordem numérica; as que têm status `Superseded` (002 e 003) fazem mais sentido lidas junto com as que as substituem (011 e 004).
3. **`docs/HLD.md`** — o retrato do sistema **hoje**, ligando cada escolha vigente à sua ADR.
4. **`docs/c4/`** — C1 → C2 → C3, o mesmo sistema do HLD visto de fora para dentro.
5. **`docs/adrs/PLANO-IMPLEMENTACAO.md`** — opcional: o mapa de decisões e os checklists por fase, para quem quiser ver o rascunho do raciocínio.

---

## Enunciado original

Este desafio vem do enunciado em <https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes>. O fork público deste trabalho é `caru-marques/mba-ia-desafio-arqueologia-de-decisoes`.
