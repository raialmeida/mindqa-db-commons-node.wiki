# Instalação e início rápido

O `@mindqa/db-commons` centraliza a configuração e a execução de SQL em testes
automatizados. Ele oferece `select()` para consultas e `execute()` para
`INSERT`, `UPDATE` e `DELETE`.

## Requisitos

- Node.js 22 ou superior;
- acesso de rede ao banco usado pelos testes;
- usuário com as permissões necessárias para o SQL executado.

## Instalação

```bash
npm install --save-dev @mindqa/db-commons
```

Os drivers de PostgreSQL, SQL Server, MySQL e Oracle são dependências do pacote.
O Oracle usa o modo Thin e não exige Oracle Instant Client.

## Configuração

Crie `.env` no diretório em que o comando de testes é executado. As chaves podem
usar o prefixo genérico `DB_`, com o tipo definido em `DB_TYPE`, ou um prefixo
que identifique diretamente o banco: `POSTGRESQL_`, `SQLSERVER_`, `MYSQL_` ou
`ORACLE_`. Com o prefixo específico, o tipo é inferido e `TYPE` pode ser
omitido. Use no arquivo o conjunto correspondente ao banco que será acessado:

```dotenv
# PostgreSQL
POSTGRESQL_HOST=localhost
POSTGRESQL_PORT=5432
POSTGRESQL_USER=qa_user
POSTGRESQL_PASS="sua_senha"
POSTGRESQL_NAME=qa_database

# SQL Server
SQLSERVER_HOST=localhost
SQLSERVER_PORT=1433
SQLSERVER_USER=qa_user
SQLSERVER_PASS="sua_senha"
SQLSERVER_NAME=qa_database

# MySQL
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=qa_user
MYSQL_PASS="sua_senha"
MYSQL_NAME=qa_database

# Oracle
ORACLE_HOST=localhost
ORACLE_PORT=1521
ORACLE_USER=qa_user
ORACLE_PASS="sua_senha"
ORACLE_NAME=FREEPDB1
```

No Oracle, `NAME` representa o service name. O `.env` pode configurar um único
banco ou várias conexões. Para esses casos, consulte
[[Múltiplas conexões e bases]]. Consulte também a
[[Referência de configuração]] para todos os campos disponíveis.

Com apenas uma conexão configurada, ela é selecionada automaticamente. Quando
houver mais de uma, defina a conexão padrão:

```dotenv
DB_DEFAULT_CONNECTION=postgresql
```

Variáveis do processo têm prioridade sobre valores do arquivo `.env`.

## Primeira consulta

```javascript
import { DatabaseService } from '@mindqa/db-commons';

const clientes = await DatabaseService.select(
  'SELECT nome, email FROM clientes WHERE id = ?',
  1,
);

console.log(clientes);
```

`select()` devolve uma lista. Quando não encontra registros, devolve `[]`.

## Primeira alteração

```javascript
const atualizados = await DatabaseService.execute(
  'UPDATE clientes SET nome = ? WHERE id = ?',
  'Cliente QA',
  1,
);

console.log(atualizados);
```

`execute()` devolve a quantidade de linhas afetadas, não o ID gerado.

## CommonJS

```javascript
const { DatabaseService } = require('@mindqa/db-commons');
```

As operações continuam assíncronas e devem ser aguardadas dentro de uma função
`async`.

## TypeScript

A mesma API funciona em TypeScript e inclui declarações de tipos:

```typescript
import { DatabaseService } from '@mindqa/db-commons';

const clientes = await DatabaseService.select(
  'SELECT nome, email FROM clientes WHERE id = ?',
  'cliente-1',
);
```

Sem tipo explícito, o retorno é `DatabaseRow[]`. O genérico `select<T>()` é
opcional e auxilia somente o compilador; ele não valida os dados em execução.

## Próximos passos

- Para ambientes diferentes, consulte [[Configuração por ambiente]].
- Para todas as variáveis, consulte [[Referência de configuração]].
- Para destinos nomeados, consulte [[Múltiplas conexões e bases]].
- Para frameworks, consulte [[Cypress]] ou [[Playwright]].
