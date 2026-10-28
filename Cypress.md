# Cypress

O adaptador Cypress executa as consultas no processo Node do Cypress. Assim, credenciais e drivers de banco não são enviados para o navegador que executa os testes.

## Configuração

Registre as tarefas em `cypress.config.js`:

```javascript
const { defineConfig } = require('cypress');
const { createDatabaseTasks } = require('@mindqa/db-commons/cypress');

module.exports = defineConfig({
  e2e: {
    setupNodeEvents(on) {
      on('task', createDatabaseTasks());
    },
  },
});
```

A configuração do banco usa o mesmo `.env` e as mesmas variáveis de ambiente da API principal. O tipo pode ser inferido pelo prefixo do banco:

```dotenv
POSTGRESQL_HOST=localhost
POSTGRESQL_PORT=5432
POSTGRESQL_USER=qa_user
POSTGRESQL_PASS="sua_senha"
POSTGRESQL_NAME=qa_database
```

Também é possível usar a configuração genérica `DB_` e informar o tipo explicitamente:

```dotenv
DB_TYPE=oracle
DB_HOST=localhost
DB_PORT=1521
DB_USER=qa_user
DB_PASS="sua_senha"
DB_NAME=FREEPDB1
```

Os prefixos `POSTGRESQL_`, `SQLSERVER_`, `MYSQL_` e `ORACLE_` definem o tipo do banco. Na configuração genérica, `DB_TYPE` aceita `postgresql`, `sqlserver`, `mysql` ou `oracle`. No Oracle, `NAME` representa o service name.

O mesmo `.env` pode configurar vários bancos, conexões e bases. Em uma conexão nomeada, o alias fica entre o tipo e o campo, como em `POSTGRESQL_PRINCIPAL_HOST` ou `ORACLE_LEGADO_HOST`. Quando houver mais de uma conexão, defina `DB_DEFAULT_CONNECTION` ou informe `connection` na tarefa. Consulte [[Múltiplas conexões e bases]] para a configuração completa.

O arquivo é lido no processo Node quando a primeira tarefa precisa da configuração. Valores de `Cypress.env()` e da propriedade `env` do Cypress não são convertidos automaticamente em configurações `DB_*`. Para configurar o banco, use `.env` ou variáveis disponíveis em `process.env`.

Com o cache de configuração desabilitado, que é o padrão, a biblioteca relê o `.env` em cada operação. Se `DB_CONFIG_CACHE_ENABLED=true`, reinicie o Cypress ou chame `DatabaseService.clearConfigurationCache()` no processo Node depois da alteração. Variáveis herdadas do terminal em `process.env` exigem a reinicialização do processo para receber novos valores.

## Tarefas disponíveis

| Tarefa          | Finalidade                             | Retorno                   |
| --------------- | -------------------------------------- | ------------------------- |
| `db:select`     | Executa uma consulta                   | Lista de registros        |
| `db:execute`    | Executa `INSERT`, `UPDATE` ou `DELETE` | Número de linhas afetadas |
| `db:closePools` | Fecha todos os pools                   | `null`                    |

## Estrutura dos argumentos

`db:select` e `db:execute` recebem um objeto com estes campos:

| Campo        | Obrigatório | Descrição                                   |
| ------------ | ----------: | ------------------------------------------- |
| `sql`        |         Sim | Instrução SQL com marcadores `?`            |
| `params`     |         Não | Lista de parâmetros na ordem dos marcadores |
| `connection` |         Não | Nome de uma conexão configurada             |
| `database`   |         Não | Base que substituirá a base configurada     |

Quando `connection` é omitido, a biblioteca usa a conexão padrão. Quando `database` é omitido, usa o campo `DB_NAME` ou o `NAME` da conexão selecionada.

## Exemplo de teste

```javascript
describe('clientes', () => {
  after(() => {
    cy.task('db:closePools');
  });

  it('consulta os dados de um cliente', () => {
    cy.task('db:select', {
      sql: 'SELECT nome, email FROM clientes WHERE id = ?',
      params: ['cliente-1'],
      connection: 'principal',
      database: 'qa_database',
    }).then((clientes) => {
      expect(clientes).to.have.length(1);
      expect(clientes[0].nome).to.equal('Maria Silva');
      expect(clientes[0].email).to.equal('maria@example.com');
    });
  });
});
```

Os campos `connection` e `database` são opcionais. Quando omitidos, a biblioteca usa a conexão e a base definidas como padrão na configuração em `.env`.

## Autocomplete e documentação no TypeScript

O entrypoint `@mindqa/db-commons/cypress` amplia os tipos nativos do Cypress. Assim, o editor reconhece os argumentos e os retornos de `db:select`, `db:execute` e `db:closePools` e mostra a documentação de `sql`, `params`, `connection` e `database` diretamente no `cy.task()`.

Normalmente a importação existente em `cypress.config.ts` já carrega essa extensão. Se a configuração e os testes pertencerem a projetos TypeScript separados, carregue os tipos no arquivo de suporte sem gerar uma importação em tempo de execução:

```typescript
// cypress/support/e2e.ts
import type {} from '@mindqa/db-commons/cypress';
```

## Inserir, atualizar ou excluir

```javascript
cy.task('db:execute', {
  sql: 'UPDATE clientes SET ativo = ? WHERE id = ?',
  params: [false, 'cliente-1'],
}).then((linhasAfetadas) => {
  expect(linhasAfetadas).to.equal(1);
});
```

Se a instrução não tiver parâmetros, omita `params`:

```javascript
cy.task('db:select', {
  sql: 'SELECT COUNT(*) AS total FROM clientes',
});
```

## Usar outro banco, conexão ou base

Quando o `.env` usa o prefixo simples `ORACLE_`, o banco também pode ser
selecionado explicitamente com `connection: 'oracle'`:

```javascript
cy.task('db:select', {
  sql: 'SELECT ID, STATUS FROM PEDIDOS WHERE ID = ?',
  params: [1001],
  connection: 'oracle',
}).then((pedidos) => {
  expect(pedidos).to.have.length(1);
  expect(pedidos[0].STATUS).to.equal('APROVADO');
});
```

No Cypress, o campo `connection` da tarefa seleciona a conexão. Ele corresponde
ao uso de `DatabaseService.connection(nome)` na API principal.

Para uma conexão nomeada ou outra base:

```javascript
cy.task('db:select', {
  sql: 'SELECT id, total FROM vendas WHERE data = ?',
  params: ['2026-10-22'],
  connection: 'relatorios',
});

cy.task('db:select', {
  sql: 'SELECT tipo FROM eventos WHERE entidade_id = ?',
  params: ['cliente-1'],
  connection: 'principal',
  database: 'qa_auditoria',
});
```

Consulte [[Múltiplas conexões e bases]] para configurar os nomes usados nesses exemplos.

## Valores aceitos em `params`

Como os argumentos atravessam a fronteira de `cy.task()`, use somente valores serializáveis e aceitos pelo adaptador:

- `string`;
- número finito; se for inteiro, deve estar no intervalo seguro do JavaScript;
- `boolean`;
- `null`.

Converta valores especiais antes de chamar a tarefa:

```javascript
cy.task('db:execute', {
  sql: 'INSERT INTO eventos (criado_em, identificador) VALUES (?, ?)',
  params: [new Date().toISOString(), String(9007199254740993n)],
});
```

Datas, binários e inteiros grandes podem exigir conversão específica no SQL conforme o banco. A API principal aceita `Date`, `Buffer` e `bigint` diretamente; essa diferença existe somente no adaptador Cypress.

## Erros no painel do Cypress

O adaptador converte a cadeia de causas do driver para uma mensagem que atravessa `cy.task()`. Um erro pode aparecer assim:

```text
CypressError: cy.task('db:select') failed with the following error:
Falha na tarefa db:select (conexão: principal, base: qa_database): Error [28P01]: password authentication failed for user "postgres"
```

Em um SQL inválido, a parte final contém a mensagem original do driver:

```text
Falha na tarefa db:select: error [42P01]: relation "clientes_inexistentes" does not exist
```

O prefixo `CypressError` é acrescentado pelo próprio Cypress. A biblioteca fornece a descrição da tarefa, a conexão e a base quando informadas, além da cadeia serializada do erro original. Campos omitidos na task não recebem rótulos genéricos na mensagem.

A biblioteca não acrescenta SQL, parâmetros ou credenciais à mensagem. Entretanto, o texto original do driver pode conter detalhes do banco ou da conexão. Revise esse conteúdo antes de publicá-lo em logs ou relatórios.

Erros de entrada são apresentados antes da tentativa de acesso ao banco. Exemplos:

```text
Os argumentos da tarefa de banco devem ser informados em um objeto.
O campo sql deve conter um comando SQL.
O campo params deve ser uma lista de parâmetros SQL.
```

Um nome de conexão inválido ou uma base com tipo inválido também aparece no painel com o contexto da tarefa. Uma base ausente, nula ou em branco usa a base configurada.

## Pools

Sem `DB_POOL_ENABLED=true`, cada operação abre e fecha sua própria conexão. Com o pool habilitado, encerre os pools ao final da suíte:

```javascript
after(() => {
  cy.task('db:closePools');
});
```

Em uma suíte com vários arquivos, registre a limpeza no ponto que realmente encerra o processo de testes para não fechar pools ainda utilizados por outros testes.
