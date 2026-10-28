# Referência de configuração

As chaves podem ser usadas no arquivo `.env` ou como variáveis do processo.
Variáveis do processo têm prioridade.

## Prefixos

| Forma             | Exemplo                         | Tipo do banco                            |
| ----------------- | ------------------------------- | ---------------------------------------- |
| Prefixo simples   | `POSTGRESQL_HOST`               | Inferido pelo prefixo                    |
| Alias por banco   | `POSTGRESQL_PRINCIPAL_HOST`     | Inferido pelo prefixo                    |
| Conexão genérica  | `DB_CONNECTIONS_PRINCIPAL_HOST` | Definido em `TYPE`; padrão SQL Server    |
| Configuração raiz | `DB_HOST`                       | Definido em `DB_TYPE`; padrão SQL Server |

Prefixos suportados: `POSTGRESQL_`, `SQLSERVER_`, `MYSQL_` e `ORACLE_`.

## Campos de conexão

| Sufixo                       | Obrigatório | Padrão ou comportamento                                                                                             |
| ---------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------- |
| `TYPE`                       | Não         | Define o banco na configuração genérica; quando omitido, usa `sqlserver`. Nos prefixos por banco, o tipo é inferido |
| `HOST`                       | Sim         | Host ou IP, sem protocolo e sem porta                                                                               |
| `PORT`                       | Não         | PostgreSQL `5432`, SQL Server `1433`, MySQL `3306`, Oracle `1521`                                                   |
| `USER`                       | Sim         | Usuário do banco                                                                                                    |
| `PASS`                       | Sim         | Senha da conexão; use `PASS=` quando o banco não exigir senha                                                       |
| `NAME`                       | Condicional | Base de dados ou service name Oracle; pode ser omitido quando `database(nome)` define o destino                     |
| `LOGIN_TIMEOUT_SECONDS`      | Não         | `0`, sem limite adicional configurado pela biblioteca                                                               |
| `QUERY_TIMEOUT_SECONDS`      | Não         | `0`, sem limite de consulta configurado pela biblioteca                                                             |
| `POOL_ENABLED`               | Não         | `false`                                                                                                             |
| `POOL_MAX_SIZE`              | Não         | `5`                                                                                                                 |
| `POOL_CONNECTION_TIMEOUT_MS` | Não         | `30000`                                                                                                             |
| `ENCRYPT`                    | Não         | SQL Server: criptografia habilitada por padrão (`true`); aceita `true`, `false` ou `strict`                         |
| `TRUST_SERVER_CERTIFICATE`   | Não         | SQL Server: `false`                                                                                                 |
| `DRIVER_OPTIONS`             | Não         | Objeto JSON com opções permitidas pelo banco                                                                        |

`DB_DEFAULT_CONNECTION` e `DB_CONFIG_CACHE_ENABLED` são globais e não recebem o
prefixo de uma conexão.

## Seleção da conexão padrão

Os métodos diretos `select()`, `execute()` e `database()` selecionam o destino nesta ordem:

1. conexão indicada por `DB_DEFAULT_CONNECTION`;
2. configuração raiz `DB_*`, quando não há seletor;
3. única conexão nomeada disponível, quando não há configuração raiz;
4. erro de configuração, quando existem várias conexões nomeadas sem um padrão.

`connection(nome)` faz uma seleção explícita e não depende dessa ordem. Uma configuração raiz incompleta ainda é selecionada na etapa 2 e gera uma mensagem indicando o campo obrigatório ausente.

## Configuração raiz

```dotenv
DB_TYPE=postgresql
DB_HOST=localhost
DB_PORT=5432
DB_USER=qa_user
DB_PASS="sua_senha"
DB_NAME=qa_database
```

A configuração raiz não é herdada por conexões nomeadas.

## Prefixo com tipo inferido

```dotenv
ORACLE_HOST=127.0.0.1
ORACLE_PORT=51521
ORACLE_USER=mindqa
ORACLE_PASS=Mindqa_Test_123!
ORACLE_NAME=FREEPDB1
```

`TYPE` pode ser omitido porque o prefixo `ORACLE_` define o banco. Quando essa é
a única conexão configurada, a biblioteca a seleciona automaticamente. Ela
também pode ser selecionada explicitamente com `connection('oracle')`.

## Conexão nomeada com prefixo genérico

```dotenv
DB_CONNECTIONS_PRINCIPAL_TYPE=oracle
DB_CONNECTIONS_PRINCIPAL_HOST=localhost
DB_CONNECTIONS_PRINCIPAL_PORT=1521
DB_CONNECTIONS_PRINCIPAL_USER=qa_user
DB_CONNECTIONS_PRINCIPAL_PASS="sua_senha"
DB_CONNECTIONS_PRINCIPAL_NAME=FREEPDB1
```

Nomes de conexão começam com uma letra e usam apenas letras ASCII e números. A
seleção ignora espaços nas extremidades e diferenças entre maiúsculas e
minúsculas. Pode ser selecionada explicitamente com `connection('principal')`.

Não configure o mesmo nome com prefixos de bancos diferentes. Por exemplo,
`MYSQL_PRINCIPAL_*` e `ORACLE_PRINCIPAL_*` juntos tornam `principal` ambígua.

## Opções dos drivers

`DRIVER_OPTIONS` recebe um objeto JSON. Destino, credenciais, timeouts e opções
de pool não podem ser substituídos por esse objeto.

```dotenv
POSTGRESQL_DRIVER_OPTIONS='{"application_name":"qa-tests","ssl":{"rejectUnauthorized":true}}'
```

| Banco      | Chaves permitidas                                                                                      |
| ---------- | ------------------------------------------------------------------------------------------------------ |
| PostgreSQL | `application_name`, `ssl`, `keepAlive`                                                                 |
| SQL Server | `appName`, `useUTC`, `enableArithAbort`                                                                |
| MySQL      | `charset`, `timezone`, `supportBigNumbers`, `bigNumberStrings`, `decimalNumbers`, `dateStrings`, `ssl` |
| Oracle     | `stmtCacheSize`                                                                                        |

`ssl` aceita `true`, `false` ou um objeto com `ca`, `cert`, `key` e
`rejectUnauthorized`. Certificados e chaves são conteúdos PEM em string.

Para SQL Server local com certificado autoassinado, habilite a confiança somente
no ambiente correspondente:

```dotenv
SQLSERVER_ENCRYPT=true
SQLSERVER_TRUST_SERVER_CERTIFICATE=true
```

## Timeouts

- PostgreSQL usa `statement_timeout`.
- SQL Server usa `requestTimeout`.
- MySQL aplica timeout ao comando e descarta a conexão quando ele falha.
- Oracle usa `callTimeout` por round trip, não como limite garantido da consulta inteira.

Uma operação pode ter sido confirmada pelo banco antes de uma falha de rede ou
timeout. A biblioteca não repete DML automaticamente.

## Valores e intervalos

| Campo                        | Intervalo          |
| ---------------------------- | ------------------ |
| `PORT`                       | `1` a `65535`      |
| `QUERY_TIMEOUT_SECONDS`      | `0` a `2147483`    |
| `LOGIN_TIMEOUT_SECONDS`      | `0` a `65535`      |
| `POOL_MAX_SIZE`              | `1` a `10000`      |
| `POOL_CONNECTION_TIMEOUT_MS` | `1` a `2147483647` |

Booleanos aceitam somente `true` ou `false`. Números devem ser inteiros escritos
sem unidades.
