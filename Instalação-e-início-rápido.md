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

Crie `.env` no diretório em que o comando de testes é executado. O tipo pode ser
inferido pelo prefixo do banco:

```dotenv
# Configuração com tipo inferido
POSTGRESQL_HOST=localhost
POSTGRESQL_PORT=5432
POSTGRESQL_USER=qa_user
POSTGRESQL_PASS="sua_senha"
POSTGRESQL_NAME=qa_database
```

Também é possível usar a configuração genérica `DB_` e informar o tipo
explicitamente:

```dotenv
# Configuração raiz genérica
DB_TYPE=oracle
DB_HOST=localhost
DB_PORT=1521
DB_USER=qa_user
DB_PASS="sua_senha"
DB_NAME=FREEPDB1
```

Os prefixos `POSTGRESQL_`, `SQLSERVER_`, `MYSQL_` e `ORACLE_` definem o tipo do
banco. Na configuração genérica, `DB_TYPE` aceita `postgresql`, `sqlserver`,
`mysql` ou `oracle`. No Oracle, `NAME` representa o service name. O `.env` pode
configurar um único banco ou várias conexões. Para esses casos, consulte
[[Múltiplas conexões e bases]]. Consulte também a [[Referência de configuração]]
para todos os campos disponíveis.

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

## Selecionar outra conexão ou base

Quando houver mais de uma conexão configurada, use `connection(nome)` para
selecionar o destino. Uma configuração com prefixo `ORACLE_` pode ser acessada
como `oracle`:

```javascript
await DatabaseService.connection('oracle').select(
  'SELECT ID, STATUS FROM PEDIDOS WHERE ID = ?',
  1001,
);
```

Para selecionar uma base específica, encadeie `database(nome)`. Este exemplo
usa a conexão configurada com o prefixo `SQLSERVER_` e substitui somente a base:

```javascript
await DatabaseService.connection('sqlserver')
  .database('qa_auditoria')
  .execute('UPDATE eventos SET processado = ? WHERE id = ?', true, 10);
```

Em uma conexão nomeada, use o alias. Por exemplo,
`ORACLE_LEGADO_HOST` é selecionada com `connection('legado')`. Consulte
[[Múltiplas conexões e bases]] para mais exemplos.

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
