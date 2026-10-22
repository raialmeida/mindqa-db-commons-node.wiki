# Configuração por ambiente

A biblioteca lê configuração do ambiente do processo e de um único arquivo
`.env`. Ela não modifica `process.env` e não mistura vários arquivos.

## Seleção do arquivo

A ordem é:

1. `DB_CONFIG`: caminho explícito;
2. `DB_ENV`: seleciona `.env.<perfil>`;
3. `.env`: arquivo padrão, quando não há seletor;
4. somente variáveis de ambiente, se o `.env` padrão não existir.

`DB_CONFIG` tem prioridade quando os dois seletores estão definidos.

```bash
# Usa .env
npm test

# Usa .env.hml
DB_ENV=hml npm test

# Usa config/qa.env
DB_CONFIG=config/qa.env npm test
```

Um arquivo selecionado por `DB_CONFIG` ou `DB_ENV` precisa existir. Caminhos
relativos em `DB_CONFIG` são resolvidos a partir do diretório atual do processo. A
ausência do `.env` padrão é aceita para permitir configuração apenas pelo CI,
terminal ou serviço de segredos.

## Arquivos independentes

Os arquivos não são mesclados. Se `DB_ENV=hml` estiver definido, somente
`.env.hml` será lido; `.env` não será usado como fallback.

```text
.env
.env.hml
.env.qa
config/integration.env
```

Defina `DB_CONFIG` e `DB_ENV` no processo antes de iniciar os testes. Essas
chaves não devem ficar dentro do arquivo que pretendem selecionar.

## Prioridade das variáveis

Uma variável do processo substitui a chave equivalente do arquivo, inclusive
quando seu valor é uma string vazia.

```dotenv
# .env
POSTGRESQL_HOST=localhost
POSTGRESQL_PORT=5432
```

```bash
POSTGRESQL_PORT=55432 npm test
```

Nesse exemplo, o host vem do arquivo e a porta vem do processo.

## Sintaxe do `.env`

A leitura usa a sintaxe `.env` do Node.js. Aspas e comentários são aceitos:

```dotenv
POSTGRESQL_USER=qa_user
POSTGRESQL_PASS="senha com # e espaços"
# Comentário
```

Não há expansão automática de `${VAR}`. Nunca versione arquivos com credenciais
reais; mantenha apenas arquivos de exemplo no repositório.

## Uma conexão

```dotenv
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=qa_user
MYSQL_PASS="sua_senha"
MYSQL_NAME=qa_database
```

Com apenas um destino configurado, `DB_DEFAULT_CONNECTION` pode ser omitido.

## Várias conexões

```dotenv
DB_DEFAULT_CONNECTION=postgresql

POSTGRESQL_HOST=localhost
POSTGRESQL_USER=qa_user
POSTGRESQL_PASS="senha_postgresql"
POSTGRESQL_NAME=qa_clientes

SQLSERVER_HOST=localhost
SQLSERVER_USER=sa
SQLSERVER_PASS="senha_sqlserver"
SQLSERVER_NAME=qa_auditoria
```

Chamadas estáticas usam PostgreSQL. Para escolher SQL Server explicitamente:

```javascript
const auditoria = DatabaseService.connection('sqlserver');
```

Para aliases e mais de um destino do mesmo banco, consulte
[[Múltiplas conexões e bases]].

## Cache de configuração

Por padrão, o arquivo é relido a cada operação. Para reutilizar o snapshot:

```dotenv
DB_CONFIG_CACHE_ENABLED=true
```

Depois de alterar um arquivo com cache habilitado:

```javascript
DatabaseService.clearConfigurationCache();
```

A limpeza do cache não fecha pools. Consulte [[Erros, pool e cache|Erros-pool-e-cache]].
