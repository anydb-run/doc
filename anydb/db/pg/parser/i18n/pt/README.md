# anydb_parser

Frontend SQL do PostgreSQL 19: analisador léxico DFA de varredura única, `AstArena` achatado e parser recursivo descendente.

Cobre consultas, DML, DDL, permissões, transações, instruções de diagnóstico, extensões multilocatárias e comandos de replicação lógica, além de fornecer os tipos inteiros estendidos `i8`..`u128` e os parâmetros `$n` e `:name`.

Identificadores e literais são emprestados diretamente do código-fonte; as palavras-chave são classificadas por meio de uma tabela `phf` em tempo de compilação. Os nós de instruções, expressões e cláusulas são armazenados em um pool contíguo de nós e endereçados por `StmtId`, `ExprAstId` e `NodeList`; nenhum nó individual gera `Box` ou `Vec` aninhado.

## Uso

Analise a consulta e verifique CTEs e operações de conjuntos:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analise CTEs recursivas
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

Analise DML e verifique o tratamento de conflitos e `RETURNING`:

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

## Cobertura de instruções

Consultas e manipulação de dados:

- `SELECT`: `WITH [RECURSIVE]`, operações de conjuntos, conjuntos agrupados, janelas, `ORDER BY`/`LIMIT`/`FETCH`, bloqueio de linhas, funções em `FROM`, `WITH ORDINALITY` e `ROWS FROM`.
- Os operadores vetoriais `<->`, `<=>`, `<#>` e `<+>` são analisados de acordo com a prioridade dos operadores genéricos e podem ser usados em colunas de destino, `WHERE` e `ORDER BY`.
- `INSERT`: `VALUES` com várias linhas, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]` e `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Validação da sintaxe `DO SELECT` do PG 19: a ausência de `RETURNING`, a ausência de um alvo de arbitragem ou um conflito de alias em `RETURNING WITH` retornam `42601` durante a análise. Quando apenas um lado é reescrito, um alias explícito que entre em conflito com os aliases padrão `old`/`new` do outro lado também gera erro.
- `UPDATE`: atribuições em `SET`, `FROM`, `WHERE CURRENT OF` e `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF` e `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, origem de junção e `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/caminho/`PROGRAM`, origem por consulta e todas as formas de opções.

DDL e permissões:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` e parâmetros de sessão como `tenant` em `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE` e `USER`.
- Restrições de coluna, restrições de tabela, chaves primárias e estrangeiras, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` com `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` e colunas de identidade.
- Recursos de `INDEX` como `UNIQUE`, `CONCURRENTLY`, `INCLUDE` e índices parciais, além de métodos de acesso, incluindo as classes de operadores `vector_l2_ops`, `vector_cosine_ops` e `vector_ip_ops` de `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (com lista de colunas e `WHERE`) e `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: string de conexão, lista de publicações, `REFRESH`, `ENABLE`/`DISABLE` e opções.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Segurança em nível de linha: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY` e `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER` e `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Controle e diagnóstico:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE` e `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE` e `SET`/`SHOW`/`RESET`.
- Opções de `EXPLAIN` como `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` e `FORMAT`, além de `DO $$ ... $$`.
- Instruções estruturais de utilidade: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` e `DISCARD`.

Instruções PostgreSQL que não são modeladas individualmente (como `REINDEX`) mantêm a palavra-chave e o escopo como `Stmt::Generic` após a validação de correspondência de parênteses; instruções inválidas que começam com palavras desconhecidas ou números geram erro diretamente.

O protocolo de replicação de texto do walsender é analisado por um ponto de entrada independente, sem passar pelo léxico SQL, e cobre `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` e `START_REPLICATION`.

## Interfaces

### Pontos de entrada

- `parse`: analisa múltiplas instruções separadas por `;` e retorna `Parsed` (uma `AstArena` e uma lista de `StmtId` de nível superior).
- `parse_with`: analisa múltiplas instruções de acordo com `ParseOpt`, permitindo reduzir o limite máximo de profundidade de recursão.
- `parse_expression`: analisa uma única expressão e retorna a arena e um `ExprAstId`.
- `parse_expression_with`: analisa uma única expressão de acordo com `ParseOpt`.
- `parse_replication_cmd`: analisa um comando de replicação walsender e retorna um `ReplicationCmd`.
- `Lexer`: produz `Token` um a um.
- `lookup`: consulta a tabela de palavras-chave em tempo de compilação.

### Pool de nós

- `AstArena`: um único pool de nós e um pool de links de nós filhos; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: handles de índice do tipo `u32`; `Span` registra o intervalo de bytes.
- `NodeList`: intervalo contínuo de nós filhos; `list_slice` e `list_iter` não exigem alocação.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` e `Generic`.

### Expressões

- `Expr`: referências a colunas, literais, parâmetros, operações unárias/binárias, predicados da série `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversões forçadas, índices, seleção de campos, chamadas de função, `CASE`, arrays, construção de linhas, subconsultas, `EXISTS`, `COLLATE`, `AT TIME ZONE` e `DEFAULT`.
- `TypeName`: nomes qualificados, modificadores de tipo, dimensões de array e o `SqlType` já analisado.

### Diagnósticos

- `Error`: categoria, mensagem, linha, coluna e deslocamento em bytes; `sqlstate` retorna `42601`, `54001` ou `22025`, e `to_pg_diag` inclui a posição na linha de origem.
- Se a profundidade de aninhamento exceder `ParseOpt::max_depth` (padrão 192; valor zero restaura o padrão), retorna `stack depth limit exceeded`.

## Portão de regressão

Os testes de integração leem todos os conjuntos Tier-1 em `tool/pg_manifest.json` e analisam, instrução por instrução, as instruções de `pg/src/test/regress/sql`.

Apenas os casos negativos marcados como erro em `expected` são ignorados, assim como trechos de fixture que não são enviados ao servidor, como a expansão de variáveis psql (`:name`) e os buffers de consulta `\p`/`\r`; todas as demais instruções Tier-1 devem ser analisadas sem nenhuma falha.
