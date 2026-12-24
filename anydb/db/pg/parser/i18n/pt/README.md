# anydb_parser

Front-end SQL do PostgreSQL 19: analisador léxico DFA de passagem única, `AstArena` achatado e parser recursivo descendente.

Abrange consultas, DML, DDL, permissões, transações, instruções de diagnóstico, extensões multi-organização e comandos de replicação lógica, com suporte a tipos inteiros estendidos de `i8` a `u128` e parâmetros `$n` / `:name`.

Identificadores e literais são emprestados diretamente do código-fonte; as palavras-chave são classificadas por meio de uma tabela `phf` em tempo de compilação. Os nós de instruções, expressões e cláusulas residem em um pool contíguo de nós, endereçados por `StmtId`, `ExprAstId` e `NodeList`; nenhum nó individual aloca um `Box` ou `Vec` aninhado.

## Uso

Analisar consultas e verificar CTEs e operações de conjunto:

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

Analisar DML e verificar tratamento de conflitos e `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES de várias linhas, ON CONFLICT e RETURNING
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

Usar `parse_expression` apenas para analisar expressões:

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
- Os operadores vetoriais `<->`, `<=>`, `<#>` e `<+>` são analisados de acordo com a precedência de operadores genéricos e podem aparecer em colunas de destino, `WHERE` e `ORDER BY`.
- `INSERT`: `VALUES` com múltiplas linhas, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Porte de sintaxe `DO SELECT` do PG 19: ausência de `RETURNING`, ausência de alvo de arbitragem ou conflito de alias em `RETURNING WITH` retornam `42601` na fase de análise; quando apenas um lado é reescrito, aliases explícitos que conflitem com os padrões `old`/`new` do outro lado também geram erro.
- `UPDATE`: atribuição `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, fonte de join, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/caminho/`PROGRAM`, fonte de dados de consulta e todas as formas de opções.

DDL e privilégios:

- `CREATE/ALTER/DROP ORG`, `USE ORG` e parâmetros de sessão definidos por meio de `SET`/`SHOW`/`RESET` (como `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Restrições de coluna, restrições de tabela, chaves primárias/estrangeiras, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` com `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` e colunas de identidade.
- `INDEX` com `UNIQUE`, `CONCURRENTLY` e `INCLUDE`, índices parciais e métodos de acesso (incluindo as classes de operador `vector_l2_ops`, `vector_cosine_ops` e `vector_ip_ops` para `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (lista de colunas e `WHERE`) e `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: string de conexão, lista de publicações, `REFRESH`, `ENABLE`/`DISABLE` e opções.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Segurança em nível de linha: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Controle e diagnóstico:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` com as opções `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` e `FORMAT`, além de `DO $$ ... $$`.
- Comandos utilitários: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` e `DISCARD`.

Comandos do PostgreSQL não modelados individualmente (por exemplo, `REINDEX`) são mantidos como `Stmt::Generic` com a respectiva palavra-chave e escopo após a verificação de correspondência de parênteses; comandos inválidos que comecem com uma palavra desconhecida ou um número serão rejeitados como erro.

O protocolo de replicação de texto walsender é analisado por meio de um ponto de entrada dedicado que contorna o analisador léxico SQL, abrangendo `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` e `START_REPLICATION`.

## Interfaces

### Pontos de entrada

- `parse`: analisa múltiplos comandos separados por `;` e retorna um `Parsed` (contendo um `AstArena` e uma lista de `StmtId` de nível superior).
- `parse_with`: analisa múltiplos comandos com base em `ParseOpt`; permite reduzir o limite de profundidade recursiva.
- `parse_expression`: analisa uma única expressão e retorna a arena e um `ExprAstId`.
- `parse_expression_with`: analisa uma única expressão com base em `ParseOpt`.
- `parse_replication_cmd`: analisa comandos de replicação walsender e retorna um `ReplicationCmd`.
- `Lexer`: emite `Token` um a um.
- `lookup`: Consulta a tabela de palavras-chave em tempo de compilação.

### Pools de nós

- `AstArena`: um único pool de nós e um pool de links de nós filhos; oferece os métodos `push`, `push_expr`, `push_stmt` e `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: handles de índice do tipo `u32`; `Span` registra o intervalo de bytes.
- `NodeList`: intervalo contínuo de nós filhos; `list_slice` e `list_iter` não exigem alocação de memória.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` e `Generic`.

### Expressões

- `Expr`: referência de coluna, literal, parâmetro, operador unário/binário, predicados da família `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversão de tipo, índice, seleção de campo, chamada de função, `CASE`, array, construtor de linha, subconsulta, `EXISTS`, `COLLATE`, `AT TIME ZONE` e `DEFAULT`.
- `TypeName`: nome qualificado, modificadores de tipo, dimensões de array e `SqlType` analisado.

### Diagnósticos

- `Error`: categoria, mensagem, número da linha, número da coluna e deslocamento em bytes; `sqlstate` retorna `42601`, `54001` ou `22025`; `to_pg_diag` inclui informações de posição.
- Se a profundidade de aninhamento exceder `ParseOpt::max_depth` (valor padrão 192; valor zero restaura o padrão), retorna `stack depth limit exceeded`.

## Portão de regressão

O teste de integração carrega todos os conjuntos de teste de primeiro nível a partir de `tool/pg_manifest.json` e analisa, uma a uma, cada instrução em `pg/src/test/regress/sql`.

São ignorados apenas os exemplos negativos marcados como erro em `expected` e os fragmentos de fixture que nunca são enviados ao servidor (como expansão de variáveis do psql (`:name`) e comandos de buffer de consulta `\p`/`\r`); todas as demais instruções de primeiro nível devem passar pela análise, com zero falhas.
