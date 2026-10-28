# MindQA DB Commons for Node.js

Biblioteca para executar consultas e operações em **PostgreSQL, SQL Server,
MySQL e Oracle** durante testes automatizados com JavaScript e TypeScript.

A configuração pode vir de variáveis de ambiente ou arquivos `.env`. A API
principal funciona em qualquer teste executado no Node.js. Para o Cypress, o
pacote oferece tarefas próprias que mantêm o acesso ao banco no processo Node.
Também é possível configurar várias conexões e bases, inclusive de bancos
diferentes, e utilizá-las no mesmo cenário de teste.

## Conteúdo

- [[Instalação e início rápido]]
- [[Referência de configuração]]
- [[Configuração por ambiente]]
- [[Métodos da biblioteca]]
- [[Exemplos de CRUD]]
- [[Múltiplas conexões e bases]]
- [[Validação no banco]]
- [[Cypress]]
- [[Playwright]]
- [[Erros, pool e cache|Erros-pool-e-cache]]

## Bancos suportados

| Banco      | Driver Node.js                         | Porta padrão |
| ---------- | -------------------------------------- | -----------: |
| PostgreSQL | `pg`                                   |         5432 |
| SQL Server | `mssql`                                |         1433 |
| MySQL      | `mysql2`                               |         3306 |
| Oracle     | `oracledb` (sem Oracle Instant Client) |         1521 |

A biblioteca gerencia a abertura e a liberação das conexões. O pool é opcional
e fica desabilitado por padrão. As operações usam auto-commit e não são repetidas
automaticamente após uma falha.

Para uma visão resumida, consulte o [README do projeto](https://github.com/raialmeida/mindqa-db-commons-node#readme).
