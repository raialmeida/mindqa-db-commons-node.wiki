# Validação no banco

A biblioteca pode ser usada para validar dados com Cypress, Playwright e outros frameworks de teste do ecossistema JavaScript e TypeScript. O fluxo consiste em executar uma ação no sistema e consultar o banco para confirmar o resultado.

No Cypress, as consultas são executadas no processo Node por meio das tarefas `db:select` e `db:execute`. No Playwright, Jest, Vitest, Mocha, Cucumber, WebdriverIO e Selenium, a API `DatabaseService` pode ser usada diretamente no código do teste. Consulte [[Cypress]] e [[Playwright]] para as configurações específicas.

## Exemplo com Jest ou Vitest

```typescript
import { afterAll, expect, test } from 'vitest';
import { DatabaseService } from '@mindqa/db-commons';

afterAll(async () => {
  await DatabaseService.closePools();
});

test('mantém o cliente ativo', async () => {
  const clientes = await DatabaseService.select(
    'SELECT nome, ativo FROM clientes WHERE id = ?',
    'cliente-1',
  );

  expect(clientes).toHaveLength(1);
  expect(clientes[0]?.nome).toBe('Maria Silva');
  expect(clientes[0]?.ativo).toBe(true);
});
```

No Jest, importe `test`, `expect` e `afterAll` de `@jest/globals` quando a configuração do projeto exigir imports explícitos.

## Validar uma chamada de API

```typescript
import { expect, test } from 'vitest';
import { DatabaseService } from '@mindqa/db-commons';

test('persiste o pedido criado pela API', async () => {
  const response = await fetch('http://localhost:3000/pedidos', {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify({ clienteId: 'cliente-1', total: 99.9 }),
  });

  expect(response.status).toBe(201);
  const pedido = await response.json();

  const pedidos = await DatabaseService.select(
    'SELECT cliente_id, total FROM pedidos WHERE id = ?',
    pedido.id,
  );

  expect(pedidos[0]?.cliente_id).toBe('cliente-1');
  expect(Number(pedidos[0]?.total)).toBe(99.9);
});
```

## Validar usando outra conexão

Use `connection(nome)` quando a validação precisar consultar outro servidor, outro banco ou credenciais diferentes:

```typescript
import { expect, test } from 'vitest';
import { DatabaseService } from '@mindqa/db-commons';

test('valida um pagamento na conexão financeira', async () => {
  const pagamentos = await DatabaseService.connection('financeiro').select(
    'SELECT status, valor FROM pagamentos WHERE codigo = ?',
    1001,
  );

  expect(pagamentos).toHaveLength(1);
  expect(pagamentos[0]?.status).toBe('CONFIRMADO');
  expect(Number(pagamentos[0]?.valor)).toBeGreaterThan(0);
});
```

O nome `financeiro` deve corresponder a uma conexão configurada no `.env` ou nas variáveis de ambiente.

## Validar usando outra base

Use `database(nome)` para trocar a base sem alterar o host, a porta e as credenciais da conexão selecionada:

```typescript
import { expect, test } from 'vitest';
import { DatabaseService } from '@mindqa/db-commons';

test('valida o evento em uma base de auditoria', async () => {
  const eventos = await DatabaseService.connection('principal')
    .database('qa_auditoria')
    .select(
      'SELECT tipo, entidade_codigo FROM eventos WHERE entidade_codigo = ?',
      1,
    );

  expect(eventos).toHaveLength(1);
  expect(eventos[0]?.tipo).toBe('CLIENTE_ATUALIZADO');
  expect(eventos[0]?.entidade_codigo).toBe(1);
});
```

Nesse exemplo, `principal` define a conexão e `qa_auditoria` substitui somente a base configurada. Para Oracle, o valor informado em `database(nome)` representa o service name. Consulte [[Múltiplas conexões e bases]] para configurar esses destinos.

## Exemplo com Selenium

```typescript
import { strict as assert } from 'node:assert';
import { Builder, By } from 'selenium-webdriver';
import { DatabaseService } from '@mindqa/db-commons';

const driver = await new Builder().forBrowser('chrome').build();

try {
  await driver.get('http://localhost:3000/clientes/cliente-1');
  await driver.findElement(By.css('[data-testid="desativar"]')).click();

  const clientes = await DatabaseService.select(
    'SELECT ativo FROM clientes WHERE id = ?',
    'cliente-1',
  );

  assert.equal(clientes[0]?.ativo, false);
} finally {
  await driver.quit();
  await DatabaseService.closePools();
}
```

## Responsabilidade do teste

A biblioteca executa SQL e gerencia conexões. O teste continua responsável por:

- Esperar a ação assíncrona que grava no banco;
- Lidar com consistência eventual, quando a aplicação usa filas ou processamento assíncrono;
- Criar dados exclusivos para cenários paralelos;
- Remover os dados criados;
- Fechar pools no processo que os abriu.
