# Múltiplas conexões e bases

Use conexões nomeadas quando a aplicação ou a suíte precisar acessar servidores, credenciais ou tipos de banco diferentes. Use `database` quando precisar trocar somente a base dentro de uma conexão.

## Conexões com o tipo no prefixo

O tipo pode ser identificado pelo prefixo da conexão:

```dotenv
POSTGRESQL_PRINCIPAL_HOST=localhost
POSTGRESQL_PRINCIPAL_PORT=5432
POSTGRESQL_PRINCIPAL_USER=postgres
POSTGRESQL_PRINCIPAL_PASS=postgres
POSTGRESQL_PRINCIPAL_NAME=qa_clientes

POSTGRESQL_RELATORIOS_HOST=localhost
POSTGRESQL_RELATORIOS_PORT=5432
POSTGRESQL_RELATORIOS_USER=postgres
POSTGRESQL_RELATORIOS_PASS=postgres
POSTGRESQL_RELATORIOS_NAME=qa_relatorios
```

O nome da conexão é o alias entre o tipo do banco e o campo. Em `POSTGRESQL_PRINCIPAL_HOST`, por exemplo, o nome é `principal`. Esse alias deve começar com uma letra ASCII e conter somente letras e números, sem espaços, hífens ou sublinhados.

```typescript
const clientes = await DatabaseService.connection('principal').select(
  'SELECT id, nome FROM clientes WHERE ativo = ?',
  true,
);

const totais = await DatabaseService.connection('relatorios').select(
  'SELECT categoria, total FROM resumo_vendas WHERE data = ?',
  '2026-10-22',
);
```

## Conexões de tipos diferentes

No prefixo genérico, informe `TYPE` explicitamente para deixar o destino claro. Quando omitido, o tipo padrão é SQL Server:

```dotenv
DB_CONNECTIONS_CLIENTES_TYPE=postgresql
DB_CONNECTIONS_CLIENTES_HOST=localhost
DB_CONNECTIONS_CLIENTES_PORT=5432
DB_CONNECTIONS_CLIENTES_USER=postgres
DB_CONNECTIONS_CLIENTES_PASS=postgres
DB_CONNECTIONS_CLIENTES_NAME=qa_clientes

DB_CONNECTIONS_LEGADO_TYPE=oracle
DB_CONNECTIONS_LEGADO_HOST=localhost
DB_CONNECTIONS_LEGADO_PORT=1521
DB_CONNECTIONS_LEGADO_USER=system
DB_CONNECTIONS_LEGADO_PASS=oracle
DB_CONNECTIONS_LEGADO_NAME=FREEPDB1
```

```typescript
const clientes = await DatabaseService.connection('clientes').select(
  'SELECT id, nome FROM clientes WHERE id = ?',
  'cliente-1',
);

const contratos = await DatabaseService.connection('legado').select(
  'SELECT ID, STATUS FROM CONTRATOS WHERE CLIENTE_ID = ?',
  'cliente-1',
);
```

Para Oracle, `NAME` representa o serviço usado pela conexão.

## Definir a conexão padrão

Quando houver várias conexões nomeadas, defina qual será usada pelos métodos diretos:

```dotenv
DB_DEFAULT_CONNECTION=principal
```

```typescript
const clientes = await DatabaseService.select(
  'SELECT id, nome FROM clientes WHERE ativo = ?',
  true,
);
```

A seleção usada por `DatabaseService.select()`, `execute()` e `database()` segue esta ordem:

1. `DB_DEFAULT_CONNECTION`, quando definido;
2. a configuração raiz `DB_*`, quando não existe um seletor padrão;
3. a única conexão nomeada disponível, quando não existe configuração raiz;
4. erro de configuração, quando há várias conexões nomeadas sem um padrão.

`connection(nome)` sempre seleciona a conexão informada, independentemente do padrão. A presença de qualquer campo de conexão na raiz `DB_*` faz a biblioteca escolher essa configuração na etapa 2, mesmo que ela esteja incompleta.

## Trocar somente a base

```typescript
const auditoria =
  DatabaseService.connection('principal').database('qa_auditoria');

const eventos = await auditoria.select(
  'SELECT tipo, criado_em FROM eventos WHERE entidade_id = ?',
  'cliente-1',
);
```

A base informada em `database(nome)` substitui o campo `NAME` apenas naquele cliente. Ela não altera a configuração original nem outros clientes já criados.

## Pools por destino

Quando o pool está habilitado, cada combinação de configuração, conexão e base possui seu próprio pool. Feche todos ao encerrar a suíte:

```typescript
await DatabaseService.closePools();
```

A biblioteca limita o registro interno a 32 pools ativos. Consulte [[Erros, pool e cache|Erros-pool-e-cache]] para os detalhes de ciclo de vida.
