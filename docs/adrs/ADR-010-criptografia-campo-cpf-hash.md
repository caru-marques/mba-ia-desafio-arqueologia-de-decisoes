# ADR-010: Criptografia de campo (`cpf`, `notas_clinicas`) + `cpf_hash` (HMAC)

* Status: Accepted
* Data: 2022-05-04

## Contexto

Em resposta à consulta sobre unificar a base das clínicas, a DPO (Paula Mendes) escreveu em 2022-05-03 que, se os dados forem unificados, o CPF e as notas clínicas (dado de saúde, sensível) devem ser gravados já criptografados pela aplicação, campo a campo. A criptografia em repouso do banco gerenciado não basta (protege contra roubo de disco/backup, não contra acesso pela aplicação ou consultas). A busca por CPF precisa continuar funcionando via uma "impressão digital" (hash com chave). A unificação só deve acontecer depois disso pronto. Rafael confirmou em 2022-05-04: "vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF".

## Opções consideradas

### Opção 1: Depender apenas da criptografia em repouso do banco

- Descartada (pela DPO): não protege contra acesso pela aplicação nem contra consultas; "qualquer pessoa ou rotina com acesso ao banco, ou uma consulta mal escrita que traga registros de outra clínica, enxerga os dados em texto claro".

### Opção 2: Criptografia em nível de campo + hash do CPF para busca (escolhida)

- `cpf` e `notas_clinicas` com o cast `encrypted` do Laravel; coluna `cpf_hash` (HMAC-SHA256 com chave própria) para a busca por CPF; dados existentes convertidos; chave do cálculo separada do banco, como a chave de criptografia.

## Decisão

Criptografar **`cpf`** e **`notas_clinicas`** em nível de campo (cast `encrypted` do Laravel) e guardar **`cpf_hash`** (HMAC-SHA256 com chave própria, separada da chave de criptografia) para permitir a busca por CPF sem poder reverter ao número. Converter os dados existentes em todos os schemas. Esta é a condição prévia para a unificação da ADR-011.

## Consequências

### Positivas

- Quem olhar diretamente a tabela vê apenas texto embaralhado; só a aplicação, com a chave, consegue ler.
- A busca por CPF continua funcionando (pelo hash), sem expor o número.
- Reduz o risco de exposição ao unificar os dados em uma base só.

### Negativas

- O CPF criptografado não pode ser pesquisado diretamente — exige a coluna de hash ao lado.
- Overhead de criptografia e necessidade de gerir chaves fora do banco.

## Evidências

- Commit `1be1d2263713a962e87f4fadc2d13e584cc94b6c` (2022-05-10) — "feat: criptografia de cpf e notas clínicas".
- Commit `98ff77d5258c648f8b977eb64405bfd9fa09739f` (2022-05-12) — "feat: busca de paciente por cpf com hash".
- Commit `1896d92d18c9b63f4c8b6fec23fa66b33cc26f59` (2022-05-17) — "chore: comando para criptografar dados existentes".
- Arquivo `app/Models/Paciente.php` (cast `cpf` => `encrypted`, preenchimento de `cpf_hash` no `saving`); `app/Models/Agendamento.php` (cast `notas_clinicas` => `encrypted`); `app/Criptografia/HashCpf.php` (`hash_hmac('sha256', ...)`).
- Rastro: e-mail da DPO — `contexto/emails/2022-05-03-dpo-criptografia.md` (mensagem de 2022-05-03 e resposta do Rafael de 2022-05-04).

## Relações

- [ADR-011](ADR-011-tenancy-schema-unico-tenant-id.md) **depends on** esta decisão.
