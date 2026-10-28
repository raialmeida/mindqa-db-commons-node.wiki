# Playwright

O Playwright executa o código de teste no Node.js, por isso usa a API principal da biblioteca diretamente. Não é necessário registrar tarefas ou instalar um adaptador específico.

## Configuração

Instale a biblioteca no projeto de testes:

```bash
npm install --save-dev @mindqa/db-commons
```

Configure o banco em `.env`. O tipo pode ser inferido pelo prefixo do banco:

```dotenv
POSTGRESQL_HOST=localhost
POSTGRESQL_PORT=5432
POSTGRESQL_USER=qa_user
POSTGRESQL_PASS="sua_senha"
POSTGRESQL_NAME=qa_database
```

Também é possível usar a configuração genérica `DB_` e informar o tipo
explicitamente:

```dotenv
DB_TYPE=oracle
DB_HOST=localhost
DB_PORT=1521
DB_USER=qa_user
DB_PASS="sua_senha"
DB_NAME=FREEPDB1
```

Os prefixos `POSTGRESQL_`, `SQLSERVER_`, `MYSQL_` e `ORACLE_` definem o tipo do
banco. Na configuração genérica, `DB_TYPE` aceita `postgresql`, `sqlserver`,
`mysql` ou `oracle`. No Oracle, `NAME` representa o service name.

O arquivo será selecionado conforme as regras descritas em
[[Configuração por ambiente]]. Para várias conexões e bases, consulte
[[Múltiplas conexões e bases]].

## Consultar após uma ação na interface

```typescript
import { test, expect } from '@playwright/test';
import { DatabaseService } from '@mindqa/db-commons';

test('salva o nome alterado do cliente', async ({ page }) => {
  await page.goto('/clientes/cliente-1');
  await page.getByLabel('Nome').fill('Maria Silva');
  await page.getByRole('button', { name: 'Salvar' }).click();

  const clientes = await DatabaseService.select(
    'SELECT nome FROM clientes WHERE id = ?',
    'cliente-1',
  );

  expect(clientes).toHaveLength(1);
  expect(clientes[0]?.nome).toBe('Maria Silva');
});
```

## Usar uma conexão nomeada

```typescript
import { test, expect } from '@playwright/test';
import { DatabaseService } from '@mindqa/db-commons';

test('registra o pagamento no sistema financeiro', async ({ page }) => {
  await page.goto('/pagamentos/pagamento-1');
  await page.getByRole('button', { name: 'Confirmar pagamento' }).click();

  const pagamentos = await DatabaseService.connection('financeiro').select(
    'SELECT status, valor FROM pagamentos WHERE id = ?',
    'pagamento-1',
  );

  expect(pagamentos[0]?.status).toBe('CONFIRMADO');
  expect(Number(pagamentos[0]?.valor)).toBeGreaterThan(0);
});
```

## Usar outra base

```typescript
import { test, expect } from '@playwright/test';
import { DatabaseService } from '@mindqa/db-commons';

test('registra o evento de auditoria', async ({ page }) => {
  await page.goto('/clientes/cliente-1');
  await page.getByRole('button', { name: 'Desativar' }).click();

  const eventos = await DatabaseService.connection('principal')
    .database('qa_auditoria')
    .select(
      'SELECT tipo, entidade_id FROM eventos WHERE entidade_id = ?',
      'cliente-1',
    );

  expect(eventos).toContainEqual({
    tipo: 'CLIENTE_DESATIVADO',
    entidade_id: 'cliente-1',
  });
});
```

## JavaScript

A mesma chamada pode ser usada em JavaScript:

```javascript
import { test, expect } from '@playwright/test';
import { DatabaseService } from '@mindqa/db-commons';

test('consulta um cliente', async () => {
  const clientes = await DatabaseService.select(
    'SELECT nome FROM clientes WHERE id = ?',
    'cliente-1',
  );

  expect(clientes[0].nome).toBe('Maria Silva');
});
```

## Preparar e limpar dados

Use hooks quando vários testes compartilham a mesma preparação. Para dados exclusivos de cada cenário, `try/finally` garante a limpeza mesmo após uma falha:

```typescript
test('consulta um cliente criado pelo teste', async () => {
  const clienteId = `cliente-${Date.now()}`;

  try {
    await DatabaseService.execute(
      'INSERT INTO clientes (id, nome) VALUES (?, ?)',
      clienteId,
      'Cliente Playwright',
    );

    const clientes = await DatabaseService.select(
      'SELECT nome FROM clientes WHERE id = ?',
      clienteId,
    );

    expect(clientes[0]?.nome).toBe('Cliente Playwright');
  } finally {
    await DatabaseService.execute(
      'DELETE FROM clientes WHERE id = ?',
      clienteId,
    );
  }
});
```

## Execução paralela e pools

Cada worker do Playwright é um processo separado. Configurações em cache e pools pertencem ao worker que os criou.

Se o pool estiver habilitado, feche-o no mesmo processo:

```typescript
test.afterAll(async () => {
  await DatabaseService.closePools();
});
```

Evite fechar o pool enquanto outros testes do mesmo worker ainda o utilizam. Também use identificadores de dados exclusivos quando a suíte executar em paralelo.

## Erros

Quando uma operação de banco falha, a Promise rejeita com `DatabaseError` e o Playwright marca o teste como falho automaticamente. Não é necessário usar `try/catch` apenas para relançar o erro.

O erro original do driver permanece disponível em `cause`. Diferentemente do Cypress, o Playwright recebe o objeto de erro diretamente no processo Node, sem atravessar a serialização de `cy.task()`.

A causa pode conter detalhes fornecidos pelo driver. Consulte-a somente quando precisar diagnosticar a falha e revise as informações antes de enviá-las para logs ou relatórios compartilhados.
