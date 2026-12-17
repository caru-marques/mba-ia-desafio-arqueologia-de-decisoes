# ADR-008: Anexos em S3 com URL pré-assinada

* Status: Accepted
* Data: 2021-08-10

## Contexto

Em 2021-08-10, com a 2ª instância da aplicação atrás do balanceador, a Clínica Movimento reportou "o anexo sumiu" (404 intermitente no download de um exame). O diagnóstico: o anexo ia para `storage/app/anexos` (disco local do servidor) — o upload caía numa instância e o download na outra. A sessão tinha o mesmo problema (ver ADR-009). A 2ª instância foi desligada temporariamente até resolver.

## Opções consideradas

### Opção 1: Manter os anexos no disco local

- Inviável com múltiplas instâncias (o problema em questão: arquivo gravado numa instância não existe na outra).

### Opção 2: Anexos no S3 com download por URL pré-assinada (escolhida)

- Download por URL pré-assinada (`temporaryUrl`) que expira em poucos minutos; "o arquivo nunca fica público". Bucket com bloqueio de acesso público e criptografia; role da aplicação restrita a `put`/`get` no bucket. Comando `anexos:migrar-para-s3` para copiar os arquivos existentes.

## Decisão

Mover os anexos do disco local para o **S3**, com download por **URL pré-assinada com expiração curta** (o arquivo nunca fica público), bucket com bloqueio de acesso público + criptografia e role de acesso mínimo (`put`/`get`).

## Consequências

### Positivas

- Funciona com múltiplas instâncias (o arquivo fica num lugar compartilhado).
- O arquivo não fica público; o acesso passa pelo Laravel (que confere o login) e pela URL temporária.

### Negativas

- Dependência do S3.
- A URL pré-assinada expira: downloads antigos precisam ser regenerados.

## Evidências

- Commit `72295a38d27795c98bbb8ef6b4d4945ca217c90e` (2021-08-10) — "feat: disco s3 e serviço s3 local no compose".
- Commit `1eec607b7224b31120340e53d9a06d750b6213fa` (2021-08-11) — "feat: anexos no s3 com url temporária".
- Arquivo `config/filesystems.php` (disco `s3`); `app/Anexos/ArmazenamentoAnexos.php`.
- Rastro: Slack #arquitetura — `contexto/slack/arquitetura.md`, mensagens de 2021-08-10 a 18.

## Relações

- **relates to** [ADR-007](ADR-007-migracao-vps-aws.md)
