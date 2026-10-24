# Erros, pool e cache

A biblioteca separa erros de configuração de falhas reportadas pelo driver e não produz logs automaticamente. Na API principal, `DatabaseError` possui uma mensagem genérica e não acrescenta SQL, parâmetros ou credenciais. O erro original permanece em `cause`; no Cypress, sua descrição é incluída na mensagem da tarefa e pode conter detalhes fornecidos pelo driver.

## Erros de configuração

`DatabaseConfigurationError` indica que a biblioteca não conseguiu selecionar ou validar a configuração.

```typescript
import {
  DatabaseConfigurationError,
  DatabaseService,
} from '@mindqa/db-commons';

try {
  await DatabaseService.select('SELECT 1');
} catch (error) {
  if (error instanceof DatabaseConfigurationError) {
    console.error(error.message);
  }
  throw error;
}
```

Mensagens comuns:

| Mensagem                                                                   | Causa provável                                                                 |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `Defina DB_HOST nas variáveis de ambiente ou no arquivo .env selecionado.` | O host da conexão padrão não foi configurado                                   |
| `Conexão 'principal' não configurada.`                                     | O nome passado para `connection()` não possui campos correspondentes           |
| `Há várias conexões configuradas...`                                       | Existem vários destinos e nenhum padrão foi selecionado                        |
| `Não foi possível ler o arquivo .env selecionado...`                       | O caminho indicado por `DB_CONFIG` ou `DB_ENV` não existe ou não pode ser lido |
| `DB_TYPE deve ser...`                                                      | O tipo informado não é suportado                                               |

O prefixo exibido na mensagem acompanha a configuração selecionada. Em uma conexão nomeada, por exemplo, a ausência da base pode pedir `POSTGRESQL_PRINCIPAL_NAME` ou `DB_CONNECTIONS_PRINCIPAL_NAME`.

## Erros do driver

`DatabaseError` representa falhas ao conectar, executar ou liberar recursos. Sua mensagem pública é simples:

```text
Falha na operação de banco de dados.
```

O erro original permanece em `cause`:

```typescript
import { DatabaseError, DatabaseService } from '@mindqa/db-commons';

try {
  await DatabaseService.select('SELECT * FROM tabela_inexistente');
} catch (error) {
  if (error instanceof DatabaseError) {
    console.error(error.message);
    console.error(error.cause);
  }
  throw error;
}
```

Uma saída completa pode ter esta estrutura:

```text
DatabaseError: Falha na operação de banco de dados.
  cause: error: relation "tabela_inexistente" does not exist
  code: 42P01
```

O texto e o código da causa dependem do banco e do driver. No Cypress, o adaptador transforma a cadeia de causas em texto serializável; consulte [[Cypress]].

## Certificado do SQL Server

Uma conexão criptografada pode falhar quando o SQL Server apresenta um certificado autoassinado, emitido por uma autoridade interna não reconhecida pelo Node.js ou com um nome diferente do host configurado. O erro original costuma conter mensagens como `self-signed certificate` ou `unable to verify the first certificate`.

A solução preferencial é instalar ou informar corretamente a cadeia da autoridade certificadora no ambiente que executa os testes. Em um ambiente controlado de desenvolvimento ou QA, também é possível permitir que o driver aceite o certificado apresentado:

```dotenv
SQLSERVER_TRUST_SERVER_CERTIFICATE=true
```

Use o mesmo prefixo da conexão. Para uma conexão nomeada `principal`, por exemplo:

```dotenv
SQLSERVER_PRINCIPAL_TRUST_SERVER_CERTIFICATE=true
```

Na configuração genérica, os equivalentes são:

```dotenv
DB_TRUST_SERVER_CERTIFICATE=true
DB_CONNECTIONS_PRINCIPAL_TRUST_SERVER_CERTIFICATE=true
```

Defina somente a variável correspondente ao prefixo utilizado pela conexão. `TRUST_SERVER_CERTIFICATE=true` mantém a criptografia, mas desabilita a validação do certificado do servidor; por isso, use essa opção apenas quando o servidor e a rede forem confiáveis.

No Cypress, quando o driver do SQL Server identificar esse tipo de falha, a mensagem da tarefa sugere a variável adequada. Uma conexão nomeada pode produzir uma saída semelhante a esta:

```text
CypressError: cy.task('db:select') failed with the following error:
Falha na tarefa db:select (conexão: principal): ConnectionError [ESOCKET]: Failed to connect to db.internal:1433 - self-signed certificate. Para aceitar o certificado em um ambiente controlado, defina SQLSERVER_PRINCIPAL_TRUST_SERVER_CERTIFICATE=true (ou DB_CONNECTIONS_PRINCIPAL_TRUST_SERVER_CERTIFICATE=true, conforme o prefixo da conexão).
```

No Playwright, Selenium e demais consumidores da API principal, a biblioteca lança `DatabaseError` e preserva a falha do driver em `cause`. Nesses casos, consulte `error.cause` para identificar a mensagem do certificado e aplique a mesma configuração.

Depois de alterar o arquivo `.env`, reinicie o processo do executor de testes para que ele carregue a nova configuração. No modo interativo do Cypress, feche e abra novamente o Cypress.

## Erros de argumentos

SQL vazio, número incorreto de marcadores e parâmetros incompatíveis geram `TypeError` antes da execução:

```text
O SQL não pode estar vazio.
O SQL contém 2 placeholders, mas recebeu 1 parâmetros.
Parâmetro SQL inválido. Use string, número finito seguro, boolean, bigint, Date, Buffer ou null.
```

Use sempre parâmetros separados do SQL:

```typescript
await DatabaseService.select('SELECT id FROM clientes WHERE email = ?', email);
```

## Pool de conexões

O pool fica desabilitado por padrão. Para habilitá-lo:

```dotenv
DB_POOL_ENABLED=true
DB_POOL_MAX_SIZE=5
DB_POOL_CONNECTION_TIMEOUT_MS=30000
```

Em uma conexão nomeada, use o mesmo prefixo dos outros campos:

```dotenv
POSTGRESQL_PRINCIPAL_POOL_ENABLED=true
POSTGRESQL_PRINCIPAL_POOL_MAX_SIZE=5
```

O pool é criado automaticamente, sob demanda, na primeira operação que usa uma configuração com `POOL_ENABLED=true`. Cada destino possui um pool separado. A identidade do destino considera a configuração, a conexão e a base selecionadas.

O registro interno mantém até 32 pools. Quando esse limite já foi atingido, novos destinos continuam funcionando com conexões diretas; a biblioteca não encerra pools ainda em uso para abrir espaço.

## Fechar pools

Feche os pools depois que todas as operações em andamento terminarem:

```typescript
await DatabaseService.closePools();
```

O método tenta fechar todos os pools mesmo quando um deles falha. Nesse caso, rejeita com `DatabaseError` e preserva as falhas em uma causa agregada. Uma operação posterior pode criar novos pools.

A biblioteca não instala tratadores de sinais nem fecha pools automaticamente ao encerrar o processo. O executor de testes ou a aplicação deve chamar o método no ponto apropriado.

## Cache de configuração

O cache fica desabilitado por padrão, e o arquivo selecionado é relido a cada operação:

```dotenv
DB_CONFIG_CACHE_ENABLED=true
```

Com o cache habilitado, limpe-o depois de editar o conteúdo do arquivo selecionado durante o mesmo processo:

```typescript
DatabaseService.clearConfigurationCache();
```

As variáveis de `process.env` fazem parte da identidade do cache; mudar uma delas faz a próxima operação usar outro snapshot. A limpeza força uma nova leitura, afeta somente operações futuras e não fecha pools. O cache interno mantém até 32 snapshots.

## Checklist de diagnóstico

1. Confirme qual arquivo foi selecionado por `DB_CONFIG` ou `DB_ENV`.
2. Verifique se uma variável do processo está substituindo o valor do arquivo.
3. Confira host e porta sem protocolo, barra ou porta duplicada no campo `HOST`.
4. Confirme o nome da conexão usado em `connection()`.
5. Verifique se o banco ou service name existe e se o usuário possui acesso.
6. Inspecione `cause` para obter a mensagem e o código originais do driver.
