# ADR-002: Multi-tenancy por schema por clínica (LGPD)

* Status: Superseded
* Data: 2019-04-02

## Contexto

O sistema guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis. O advogado da empresa recomendou isolar os dados de cada clínica "da forma mais forte que for viável", para que um erro de programação não exponha pacientes de uma clínica para outra. A decisão foi tomada no kickoff técnico de 2019-04-02.

## Opções consideradas

### Opção 1: Um schema por clínica no mesmo banco (escolhida)

- Cada clínica ganha seu próprio schema (`clinica_<slug>`) com as mesmas tabelas; a aplicação identifica a clínica pelo usuário logado e aponta para o schema certo em cada requisição.

### Opção 2: Banco único com uma coluna `clinica_id` em cada tabela, filtrando por ela nas consultas

- Descartada pelo risco de vazamento entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica. Com schemas separados, uma consulta esquecida não enxerga outra clínica.

## Decisão

Isolar os dados por **um schema por clínica**. O schema `public` guarda o que é comum (tabelas `tenants` e `users`); cada clínica tem um schema `clinica_<slug>` com as tabelas do dia a dia. Um middleware identifica a clínica do usuário logado e troca o `search_path` da conexão; as migrations das tabelas de clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `php artisan tenants:migrate`.

## Consequências

### Positivas

- Isolamento físico entre clínicas: uma consulta esquecida não enxerga dados de outra clínica (o objetivo da LGPD).
- A separação "vem de graça" pela estrutura do banco, sem depender de filtro em toda consulta.

### Negativas

- O tempo de migration cresce com o número de clínicas, porque o `tenants:migrate` percorre os schemas um a um.
- Durante o deploy existe um estado misto (parte das clínicas migrada, parte não), o que mais tarde motivou o incidente de 2022-04-12 e a substituição desta decisão (ver ADR-011).

## Evidências

- Commit `3b304c1a01f4dba5675b32b48d00447244bb0ad6` (2019-05-06) — "wip tenancy".
- Commit `7a4da6ad5a62eb8a38caf923518d32ca734cfd84` (2019-05-08) — "schema por clinica: migrations da clinica separadas e search_path no middleware".
- Commit `797ec444b306458bb6173a1cbd97143ba98c6a5b` (2019-05-10) — "comando tenants:migrate".
- Arquivo `docs/ARQUITETURA.md` (jul/2019), seção "Banco de dados e clínicas".
- Rastro: ata do kickoff técnico — `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3 "Dados das clínicas e LGPD".

## Relações

- **superseded by** [ADR-011](ADR-011-tenancy-schema-unico-tenant-id.md)
- [ADR-006](ADR-006-api-rest-v1-sanctum.md) **depends on** esta decisão (a API resolve o tenant pelo slug da clínica no login/header).
