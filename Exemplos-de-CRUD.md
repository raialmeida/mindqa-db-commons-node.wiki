# Exemplos de CRUD

Os exemplos usam a tabela `clientes` e os métodos públicos de `DatabaseService`. Ajuste nomes de tabelas, colunas e valores conforme o seu banco.

```typescript
import { DatabaseService } from '@mindqa/db-commons';
```

## Inserir

```typescript
const linhasAfetadas = await DatabaseService.execute(
  'INSERT INTO clientes (codigo, nome, email, ativo) VALUES (?, ?, ?, ?)',
  1,
  'Maria Silva',
  'maria@example.com',
  true,
);

expect(linhasAfetadas).toBe(1);
```

## Consultar

```typescript
const clientes = await DatabaseService.select<{
  nome: string;
  email: string;
  ativo: boolean;
}>('SELECT nome, email, ativo FROM clientes WHERE codigo = ?', 1);

expect(clientes).toHaveLength(1);
expect(clientes[0]?.nome).toBe('Maria Silva');
```

Em JavaScript, use o mesmo código sem o tipo genérico:

```javascript
const clientes = await DatabaseService.select(
  'SELECT nome, email, ativo FROM clientes WHERE codigo = ?',
  1,
);
```

## Atualizar

```typescript
const linhasAfetadas = await DatabaseService.execute(
  'UPDATE clientes SET email = ? WHERE codigo = ?',
  'novo-email@example.com',
  1,
);

expect(linhasAfetadas).toBe(1);
```

## Excluir

```typescript
const linhasAfetadas = await DatabaseService.execute(
  'DELETE FROM clientes WHERE codigo = ?',
  1,
);

expect(linhasAfetadas).toBe(1);
```

## Usar outra conexão

```typescript
const clientes = await DatabaseService.connection('relatorios').select(
  'SELECT nome FROM clientes WHERE ativo = ?',
  true,
);
```

## Usar outra base

```typescript
const eventos = await DatabaseService.database('qa_auditoria').select(
  'SELECT tipo FROM eventos WHERE entidade_id = ?',
  'cliente-1',
);
```

## Preparar e limpar dados de teste

Crie dados exclusivos para cada teste e remova-os mesmo quando a validação falhar:

```typescript
const clienteCodigo = Date.now();

try {
  await DatabaseService.execute(
    'INSERT INTO clientes (codigo, nome, ativo) VALUES (?, ?, ?)',
    clienteCodigo,
    'Cliente do teste',
    true,
  );

  const clientes = await DatabaseService.select<{ nome: string }>(
    'SELECT nome FROM clientes WHERE codigo = ?',
    clienteCodigo,
  );

  expect(clientes[0]?.nome).toBe('Cliente do teste');
} finally {
  await DatabaseService.execute(
    'DELETE FROM clientes WHERE codigo = ?',
    clienteCodigo,
  );
}
```

Em suítes paralelas, evite identificadores fixos compartilhados entre testes. Isso reduz colisões e torna a limpeza previsível.
