# ADR-006: API REST versionada `/api/v1` + Sanctum (token opaco por dispositivo)

* Status: Accepted
* Data: 2021-02-17

## Contexto

Em 2021-02-17, Rafael e Beatriz fecharam o escopo do app do paciente (primeira versão: ver horários livres, marcar, ver agendamentos e cancelar). Até então "tudo é Blade"; o app precisava de uma API. A API passaria a morar no mesmo monólito, em `routes/api.php`.

## Opções consideradas

### Opção 1: REST com a versão na URL (`/api/v1/...`) (escolhida)

- App de loja não dá para forçar atualização — paciente pode ficar meses com a versão velha instalada, então não se pode quebrar contrato. "Se mudar muito, vira /api/v2 e a v1 continua viva até o pessoal atualizar."

### Opção 2: Versão no header

- Descartada: "até seria [mais correto], mas na URL é mais fácil de enxergar no log e de rotear; e no app é só a base url".

### Opção 3: Autenticação por JWT (`tymon/jwt-auth`)

- Descartada: "jwt stateless é chato de revogar — paciente perde o celular, clínica bloqueia o paciente, como derruba o token?" As alternativas (blacklist no cache, ou token curto com refresh) seriam "reinventar sessão em cima de jwt".

### Opção 4: Sanctum (token opaco guardado no banco) (escolhida)

- Revogar é apagar a linha; é oficial do Laravel, "menos uma dependência de terceiro".

## Decisão

Expor uma **API REST versionada na URL (`/api/v1`)** com **Sanctum**, usando **um token opaco por dispositivo** guardado no banco (tabela `personal_access_tokens`). O token é resolvido no schema da clínica: o app manda o slug no login e no header `X-Clinica`, e o middleware ajusta o `search_path` antes do Sanctum.

## Consequências

### Positivas

- Contratos versionáveis sem quebrar apps antigos (a v1 continua viva enquanto houver versões antigas instaladas).
- Revogação de token simples (apagar a linha).
- Menos uma dependência de terceiro (Sanctum é oficial do Laravel).

### Negativas

- Versionar na URL obriga manter a v1 viva por tempo indeterminado (custo de manutenção).
- O token opaco exige persistência em banco (acoplado ao esquema de tenancy da ADR-002).

## Evidências

- Commit `4381c6bdf5612e4cd1f7d14a301e9133456816bc` (2021-03-02) — "feat(api): instala sanctum".
- Commit `e75f6080ff8b83a1ecdb9754a02260f4eaa3c467` (2021-03-04) — "feat(api): login do paciente por token".
- Arquivo `routes/api.php` (`Route::prefix('v1')`, middleware `auth:sanctum`); `app/Models/Paciente.php` (`use HasApiTokens`); `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php` (a data no nome do arquivo vem do stub do Sanctum, não da instalação).
- Rastro: Slack #arquitetura — `contexto/slack/arquitetura.md`, mensagens de 2021-02-17 a 24.

> **Divergência registrada:** o `docs/ARQUITETURA.md` (jul/2019, "Próximos passos") previa *"App do paciente em React Native, consumindo uma API GraphQL"*. O que aconteceu de fato, em 2021, foi API **REST** `/api/v1` + Sanctum. Não há nenhum commit de GraphQL no `git log`. A fonte adotada para esta ADR é o Slack de 2021-02-17 (discussão real da decisão); a divergência do `docs/ARQUITETURA.md` fica registrada, não "corrigida".

## Relações

- **depends on** [ADR-002](ADR-002-tenancy-schema-por-clinica.md)
