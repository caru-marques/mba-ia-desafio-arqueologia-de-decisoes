# ADR-011: Tenancy em schema único + `tenant_id` + escopo global (`BelongsToTenant`)

* Status: Accepted
* Data: 2022-05-20

## Contexto

A reunião de 2022-05-20 cumpriu a ação do postmortem do deploy de 2022-04-12 ("Avaliar o modelo de multi-tenancy"). No incidente, o `tenants:migrate` levou 5h30 para percorrer 380 schemas e as clínicas ficaram com erro 500 enquanto seus schemas não eram migrados. Os dois problemas a resolver: (1) o tempo de migration cresce com o número de clínicas (380 hoje, previsão de 600+ até o fim de 2023); (2) durante o deploy existe um estado misto, com parte das clínicas no schema novo e parte no antigo.

## Opções consideradas

### Opção (a): Manter um schema por clínica, rodando as migrations em paralelo por schema

- Descartada: só reduz o tempo; não muda a natureza do problema. O tempo continua crescendo com o número de clínicas, o estado misto continua (por menos tempo) e o paralelismo é limitado pela carga que o banco aguenta (índices em tabelas grandes em paralelo podem derrubar o desempenho).

### Opção (b): Um banco por clínica

- Descartada: piora a migração (380 bancos, com conexão separada por banco) e complica custo e gestão de conexões (o limite de conexões do RDS já é uma preocupação).

### Opção (c): Schema único com Row Level Security (RLS) do Postgres

- Descartada: conflita com o pool de conexões (variável de sessão por request/transação, com risco de uma requisição herdar a clínica da anterior); e ninguém do time domina RLS.

### Opção (d): Schema único + coluna `tenant_id` + escopo global na aplicação (escolhida)

- Todas as tabelas de clínica passam a ter `tenant_id`; uma trait (`BelongsToTenant`) aplica escopo global filtrando por `tenant_id` e preenche o campo na criação; um middleware identifica a clínica do usuário (ou do token, na API) e guarda o tenant da requisição; os jobs carregam `tenant_id` no payload; o `tenants:migrate` deixa de existir (volta `php artisan migrate`). A migration passa a rodar uma vez só e o deploy deixa de ter estado misto.

## Decisão

Unificar as clínicas em um **schema único**, com **`tenant_id`** em todas as tabelas de clínica e **escopo global na aplicação** (trait `BelongsToTenant` + middleware `IdentificarTenant`), eliminando o `tenants:migrate`. A unificação só começou depois que a criptografia de campos da ADR-010 estava em produção.

## Consequências

### Positivas

- A migration roda uma vez só, independentemente do número de clínicas.
- O deploy deixa de ter estado misto (ou a coluna existe para todos, ou para ninguém).
- Efeito colateral bem-vindo: caem o número de conexões e o volume de metadados, possivelmente permitindo uma instância de RDS menor — **não foi o motivo da escolha**.

### Negativas

- A separação física deixa de existir; uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode ver dados de outra clínica. Mitigação: testes de isolamento entre clínicas e revisão obrigatória de `withoutGlobalScopes`/`DB::table`.
- Os dados sensíveis em texto claro ficam numa base só, mitigado pela ADR-010.

## Evidências

- Commit `396964c118618412a1348f5e32f91c7936a3d59d` (2022-06-07) — "feat: escopo global de tenant nos models".
- Commit `08fab1a32bdad056719035be7f9ff32346cc3092` (2022-06-09) — "feat: tabelas da clínica no schema public com tenant_id".
- Commit `827b1b71a4f067c7df7db0d2d6683b90d9a07422` (2022-06-28) — "refactor: remove schema por clínica".
- Arquivo `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`; `app/Models/Agendamento.php` (`use BelongsToTenant`).
- Rastro: ata da reunião de tenancy — `contexto/atas/2022-05-20-reuniao-tenancy.md`; e-mail da DPO — `contexto/emails/2022-05-03-dpo-criptografia.md`.

> **Divergência sobre o porquê (registrada, não corrigida):** a ata de 2022-05-20 registra que a economia no RDS **não foi o motivo** da escolha ("Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy"). Já a CEO, em 2023-10-17 no #geral, afirma "a unificação do banco foi pra economizar no RDS". A fonte adotada é a **ata** (fonte primária, escrita no dia da decisão); a divergência fica registrada.

## Relações

- **supersedes** [ADR-002](ADR-002-tenancy-schema-por-clinica.md)
- **depends on** [ADR-010](ADR-010-criptografia-campo-cpf-hash.md)
