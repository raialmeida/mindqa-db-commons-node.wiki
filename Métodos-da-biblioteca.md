# Métodos da biblioteca

A biblioteca oferece uma API estática, por meio de `DatabaseService`, e uma API encadeada, por meio de `DatabaseClient`. As duas executam as mesmas operações.

## `DatabaseService.select`

Executa uma consulta e retorna todas as linhas encontradas.

```typescript
const clientes = await DatabaseService.select(
  'SELECT nome, email FROM clientes WHERE ativo = ?',
  true,
);
```

Quando nenhuma linha é encontrada, o retorno é uma lista vazia.

Em TypeScript, um tipo pode descrever as colunas esperadas:

```typescript
const clientes = await DatabaseService.select<{
  nome: string;
  email: string;
}>('SELECT nome, email FROM clientes WHERE ativo = ?', true);
```

O tipo genérico auxilia o compilador e o editor. Ele não valida os dados recebidos do banco em tempo de execução.

## `DatabaseService.execute`

Executa comandos como `INSERT`, `UPDATE` e `DELETE` e retorna a quantidade de linhas afetadas.

```typescript
const linhasAfetadas = await DatabaseService.execute(
  'UPDATE clientes SET ativo = ? WHERE id = ?',
  false,
  'cliente-1',
);
```

## `DatabaseService.connection`

Seleciona uma conexão configurada por nome.

```typescript
const financeiro = DatabaseService.connection('financeiro');

const pagamentos = await financeiro.select(
  'SELECT id, valor FROM pagamentos WHERE status = ?',
  'PENDENTE',
);
```

A criação do cliente não abre uma conexão imediatamente. A conexão é estabelecida quando uma consulta é executada.

## `DatabaseService.database`

Seleciona outra base usando a conexão padrão.

```typescript
const auditoria = DatabaseService.database('qa_auditoria');

const eventos = await auditoria.select(
  'SELECT tipo, criado_em FROM eventos WHERE entidade_id = ?',
  'cliente-1',
);
```

Para Oracle, o valor representa o serviço usado pela conexão.

## Conexão e base juntas

Os métodos podem ser encadeados:

```typescript
const pedidos = await DatabaseService.connection('principal')
  .database('qa_pedidos')
  .select('SELECT id, status FROM pedidos WHERE cliente_id = ?', 1);
```

Cada chamada a `connection` ou `database` devolve um novo cliente. O cliente anterior não é alterado.

## `DatabaseClient.select` e `DatabaseClient.execute`

O cliente retornado por `connection` ou `database` possui os mesmos métodos de consulta e execução:

```typescript
const db = DatabaseService.connection('principal').database('qa_database');

const clientes = await db.select(
  'SELECT nome FROM clientes WHERE ativo = ?',
  true,
);

const linhasAfetadas = await db.execute(
  'DELETE FROM sessoes WHERE expira_em < ?',
  new Date(),
);
```

## `DatabaseService.closePools`

Um pool mantém um conjunto de conexões abertas para reutilização, evitando criar uma nova conexão a cada operação. Quando o pool está habilitado, este método fecha todos os pools criados pela biblioteca e libera essas conexões.

```typescript
await DatabaseService.closePools();
```

Use no encerramento da suíte ou da aplicação quando o pool estiver habilitado. Se nenhum pool tiver sido criado, o método termina normalmente.

## `DatabaseService.clearConfigurationCache`

Remove os snapshots carregados quando `DB_CONFIG_CACHE_ENABLED=true`:

```typescript
DatabaseService.clearConfigurationCache();
```

Esse método força a próxima operação a carregar novamente a configuração. Ele é útil principalmente depois de editar o conteúdo do arquivo selecionado enquanto o cache está habilitado. Alterações em `process.env` também fazem parte da identidade do cache. O método não fecha pools existentes; para isso, chame também `closePools`.

## Parâmetros SQL aceitos

Na API principal, cada parâmetro pode ser:

- `string`;
- número finito; se for inteiro, deve estar no intervalo seguro do JavaScript;
- `boolean`;
- `bigint`;
- `Date`;
- `Buffer`;
- `null`.

Passe os parâmetros depois do SQL, na mesma ordem dos marcadores `?`:

```typescript
await DatabaseService.execute(
  'INSERT INTO eventos (id, criado_em, payload) VALUES (?, ?, ?)',
  'evento-1',
  new Date(),
  Buffer.from('conteúdo'),
);
```

`undefined`, objetos comuns e listas não são parâmetros SQL válidos. A integração com Cypress possui uma restrição adicional porque os argumentos atravessam `cy.task()`; consulte [[Cypress]].

## Marcadores de parâmetros

Use `?` em todos os bancos suportados. A biblioteca converte os marcadores para o formato do driver quando necessário.

```typescript
await DatabaseService.select(
  'SELECT id FROM clientes WHERE nome = ? AND ativo = ?',
  'Maria',
  true,
);
```

No PostgreSQL, escape operadores JSON que começam com `?` duplicando o caractere:

```typescript
await DatabaseService.select(
  "SELECT dados ?? 'email' AS possui_email FROM clientes WHERE id = ?",
  'cliente-1',
);
```

A biblioteca também reconhece `??|` e `??&`. Não misture marcadores nativos do driver, como `$1` ou `:1`, com `?` na mesma instrução.

## Erros

Falhas de configuração lançam `DatabaseConfigurationError`. Falhas de conexão ou execução lançam `DatabaseError`, com o erro original do driver disponível em `cause`.

Consulte [[Erros, pool e cache|Erros-pool-e-cache]] para exemplos e diagnóstico.
