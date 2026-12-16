# anydb_parser

Frontend SQL do PostgreSQL 19: lexer DFA de passagem única, `AstArena` plano e parser de descida recursiva.

Cobre consultas, DML, DDL, privilégios, transações, instruções de diagnóstico, extensões multi-org e comandos de replicação lógica, com tipos inteiros estendidos de `i8`..`u128` e parâmetros `$n` / `:name`.

Identificadores e literais são emprestados diretamente da fonte; palavras-chave são classificadas por meio de uma tabela `phf` em tempo de compilação. Os nós de instrução, expressão e cláusula residem em um pool de nós contíguo, endereçado por `StmtId`, `ExprAstId` e `NodeList`; nenhum nó individual aloca um `Box` ou `Vec` aninhado.

## Uso

Analise uma consulta e inspecione CTEs e operações de conjunto:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analise uma CTE recursiva
  let parsed = parse(
    "WITH RECURSIVE t(n) AS \
     (SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 5) \
     SELECT * FROM t",
  )?;
  let stmt = parsed.stmt(parsed.stmt_li[0]).as_select().unwrap();
  assert!(stmt.with.as_ref().unwrap().recursive);

  let Node::SetExpr(SetExpr::SetOp { all, .. }) = parsed.arena.node(stmt.body) else {
    unreachable!();
  };
  assert!(all);
  Ok(())
}
```

Analise DML e inspecione o tratamento de conflitos e `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES com várias linhas, ON CONFLICT e RETURNING
  let parsed = parse(
    "INSERT INTO t (a, b) VALUES (1, 2), (3, 4) \
     ON CONFLICT (a) DO UPDATE SET b = excluded.b RETURNING *",
  )?;
  let Stmt::Insert(insert) = parsed.stmt(parsed.stmt_li[0]) else {
    unreachable!();
  };
  assert!(insert.on_conflict.is_some());
  assert!(!parsed.arena.list_slice(insert.returning_li).is_empty());
  Ok(())
}
```

Use `parse_expression` ao analisar apenas expressões:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Tipos estendidos e parâmetros nomeados
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Cobertura de Instruções

Consultas e manipulação de dados:

- `SELECT`: `WITH [RECURSIVE]`, operações de conjunto, conjuntos de agrupamento, janelas, `ORDER BY`/`LIMIT`/`FETCH`, bloqueio de linhas, funções em `FROM`, `WITH ORDINALITY` e `ROWS FROM`.
- Os operadores vetoriais `<->`, `<=>`, `<#>`, `<+>` são analisados com precedência de operador genérica e podem aparecer em colunas de destino, `WHERE` e `ORDER BY`.
- `INSERT`: `VALUES` com múltiplas linhas, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 – controle de sintaxe do `DO SELECT`: ausência de `RETURNING`, ausência de alvo de arbitragem ou conflito de alias em `RETURNING WITH` retornam `42601` no momento da análise; quando apenas um lado é reescrito, um alias explícito que colide com o padrão `old`/`new` do outro lado também gera um erro.
- `UPDATE`: atribuição `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, fonte de join, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/caminho/`PROGRAM`, fonte de consulta e todas as formas de opção.

DDL e privilégios:

- `CREATE/ALTER/DROP ORG`, `USE ORG` e parâmetros de sessão, como `org`, via `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Restrições de coluna, restrições de tabela, chaves primárias/estrangeiras, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` com `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` e colunas de identidade.
- `INDEX` com `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, índices parciais e métodos de acesso, incluindo as classes de operadores `vector_l2_ops`, `vector_cosine_ops` e `vector_ip_ops` para `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (lista de colunas e `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: string de conexão, lista de publicações, `REFRESH`, `ENABLE`/`DISABLE` e opções.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Segurança em nível de linha: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Controle e diagnóstico:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` com opções `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` e `FORMAT`, bem como `DO $$ ... $$`.
- Instruções utilitárias: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Instruções do PostgreSQL não modeladas individualmente (por exemplo, `REINDEX`) mantêm suas palavras-chave e escopo como `Stmt::Generic` após passarem pela validação de correspondência de parênteses; instruções inválidas que começam com uma palavra desconhecida ou um número são rejeitadas como erros.

O protocolo de replicação de texto walsender é analisado por meio de um ponto de entrada dedicado que contorna o lexer SQL, abrangendo `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` e `START_REPLICATION`.

## Interfaces

### Pontos de entrada

- `parse`: Analisa múltiplas instruções separadas por `;` e retorna um `Parsed` (uma `AstArena` mais uma lista de `StmtId`s de nível superior).
- `parse_with`: Analisa múltiplas instruções de acordo com `ParseOpt`; o limite de profundidade de recursão pode ser reduzido.
- `parse_expression`: Analisa uma única expressão e retorna a arena e um `ExprAstId`.
- `parse_expression_with`: Analisa uma única expressão de acordo com `ParseOpt`.
- `parse_replication_cmd`: Analisa um comando de replicação walsender e retorna um `ReplicationCmd`.
- `Lexer`: Emite `Token`s um de cada vez.
- `lookup`: Consulta a tabela de palavras-chave em tempo de compilação.

### Pools de nós

- `AstArena`: Um único pool de nós e pool de links de subnós; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: Handles de índice `u32`; `Span` registra um intervalo de bytes.
- `NodeList`: Um intervalo contíguo de subnós; `list_slice` e `list_iter` não exigem alocação.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` e `Generic`.

### Expressões

- `Expr`: Referências a colunas, literais, parâmetros, operações unárias/binárias, predicados da família `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, casts, subscritos, seleção de campos, chamadas de função, `CASE`, arrays, construtores de linha, subconsultas, `EXISTS`, `COLLATE`, `AT TIME ZONE` e `DEFAULT`.
- `TypeName`: Nomes qualificados, modificadores de tipo, dimensões de array e o `SqlType` analisado.

### Diagnósticos

- `Error`: Categoria, mensagem, linha, coluna e deslocamento em bytes; `sqlstate` retorna `42601`, `54001` ou `22025`; `to_pg_diag` inclui a posição online.
- Se a profundidade de aninhamento exceder `ParseOpt::max_depth` (padrão 192; um valor zero restaura o padrão), é retornado `stack depth limit exceeded`.

## Portão de regressão

Os testes de integração carregam todas as suítes Tier-1 de `tool/pg_manifest.json` e analisam cada instrução em `pg/src/test/regress/sql` individualmente.

Apenas exemplos negativos marcados como erros em `expected` e fragmentos de fixture que nunca são enviados ao servidor — como expansões de variáveis do psql (`:name`) e comandos de buffer de consulta `\p`/`\r` — são ignorados; todas as instruções Tier-1 restantes devem ser analisadas sem nenhuma falha.
