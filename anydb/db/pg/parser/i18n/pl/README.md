# anydb_parser

Interfejs SQL dla PostgreSQL 19: jednoprzebiegowy leksykalizator DFA, płaski `AstArena` i parser rekurencyjny z opadaniem.

Zakres obejmuje zapytania, DML, DDL, uprawnienia, transakcje, instrukcje diagnostyczne, rozszerzenia multi-tenant oraz polecenia replikacji logicznej; udostępnia również rozszerzone typy całkowite `i8`..`u128` oraz parametry `$n` i `:name`.

Identyfikatory i literale są bezpośrednio zapożyczane z kodu źródłowego, a słowa kluczowe klasyfikowane za pomocą tabeli `phf` w czasie kompilacji; węzły instrukcji, wyrażeń i klauzul przechowywane są w ciągłej puli węzłów, adresowane przez `StmtId`, `ExprAstId` i `NodeList`; pojedynczy węzeł nie generuje `Box` ani zagnieżdżonego `Vec`.

## Użycie

Analiza zapytania i sprawdzanie CTE oraz operacji na zbiorach:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analiza rekurencyjnego CTE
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

Analiza DML i sprawdzanie obsługi konfliktów oraz `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Wielowierszowe VALUES, ON CONFLICT i RETURNING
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

Do analizy wyłącznie wyrażeń użyj `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Typy rozszerzone i parametry nazwane
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Zakres instrukcji

Zapytania i operacje na danych:

- `SELECT`: `WITH [RECURSIVE]`, operacje na zbiorach, zestawy grupujące, okna, `ORDER BY`/`LIMIT`/`FETCH`, blokada wierszy, funkcje w `FROM`, `WITH ORDINALITY` oraz `ROWS FROM`.
- Operatory wektorowe `<->`, `<=>`, `<#>` i `<+>` są analizowane z priorytetem operatorów ogólnych i mogą być używane w kolumnach docelowych, `WHERE` oraz `ORDER BY`.
- `INSERT`: wielowierszowe `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Ograniczenia składniowe `DO SELECT` w PG 19: brak `RETURNING`, brak celu arbitrażu lub konflikt aliasów w `RETURNING WITH` powodują zwrócenie `42601` na etapie parsowania; przy modyfikacji tylko jednej strony, jawny alias zbieżny z domyślnym `old`/`new` po drugiej stronie również generuje błąd.
- `UPDATE`: przypisywanie `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, łączenie źródeł, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ścieżka/`PROGRAM`, źródło zapytania i wszystkie formy opcji.

DDL i uprawnienia:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` oraz parametry sesji, np. `tenant` w `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ograniczenia kolumn, ograniczenia tabel, klucze podstawowe i obce, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` w `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, kolumny identyfikacyjne.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` w `INDEX`, indeksy częściowe i metody dostępu, w tym klasy operatorów `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` dla `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (lista kolumn i `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: ciąg połącz, lista publikacji, `REFRESH`, `ENABLE`/`DISABLE` i opcje.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Bezpieczeństwo na poziomie wierszy: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrola i diagnostyka:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Opcje `EXPLAIN`: `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` i `FORMAT`, a także `DO $$ ... $$`.
- Instrukcje narzędzi strukturalnych: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Instrukcje PostgreSQL, które nie są modelowane pojedynczo (np. `REINDEX`), po pomyślnym sprawdzeniu parowania nawiasów są zachowywane jako `Stmt::Generic` wraz ze słowem kluczowym i zakresem; nieprawidłowe instrukcje zaczynające się od nieznanych słów lub cyfr powodują bezpośredni błąd.

Protokół replikacji tekstowej walsender jest analizowany przez oddzielny punkt wejścia, pomijając leksykalizator SQL, i obejmuje `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` oraz `START_REPLICATION`.

## Interfejsy

### Punkty wejścia

- `parse`: analizuje wiele instrukcji rozdzielonych znakiem `;` i zwraca `Parsed` (`AstArena` oraz lista `StmtId` na najwyższym poziomie).
- `parse_with`: analizuje wiele instrukcji zgodnie z `ParseOpt`, z możliwością zmniejszenia maksymalnej głębokości rekursji.
- `parse_expression`: analizuje pojedyncze wyrażenie i zwraca arenę oraz `ExprAstId`.
- `parse_expression_with`: analizuje pojedyncze wyrażenie zgodnie z `ParseOpt`.
- `parse_replication_cmd`: analizuje pojedynczą komendę replikacji walsender i zwraca `ReplicationCmd`.
- `Lexer`: generuje `Token` po kolei.
- `lookup`: odpytuje tabelę słów kluczowych znaną w czasie kompilacji.

### Pule węzłów

- `AstArena`: pojedyncza pula węzłów oraz pula połączeń węzłów podrzędnych; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: uchwyty w postaci indeksów `u32`; `Span` zapisuje zakres bajtów.
- `NodeList`: ciągły zakres węzłów podrzędnych; `list_slice` i `list_iter` nie wymagają alokacji.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` oraz `Generic`.

### Wyrażenia

- `Expr`: odwołania do kolumn, literały, parametry, operatory unarne/binarne, predykaty z serii `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, rzutowania wymuszone, indeksy, selekcje pól, wywołania funkcji, `CASE`, tablice, konstrukcje wierszy, zapytania podrzędne, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: nazwa kwalifikowana, modyfikatory typu, wymiary tablicy oraz przeanalizowany `SqlType`.

### Diagnostyka

- `Error`: kategoria, komunikat, wiersz, kolumna i przesunięcie bajtowe; `sqlstate` zwraca `42601`, `54001` lub `22025`, a `to_pg_diag` dołącza lokalizację w kodzie źródłowym.
- Gdy głębokość zagnieżdżenia przekroczy `ParseOpt::max_depth` (domyślnie 192; wartość zerowa przywraca wartość domyślną), zwracany jest błąd `stack depth limit exceeded`.

## Kontrola regresji

Testy integracyjne odczytują wszystkie zestawy Tier-1 z pliku `tool/pg_manifest.json` i analizują pojedynczo instrukcje z `pg/src/test/regress/sql`.

Pomijane są jedynie przypadki negatywne oznaczone w `expected` jako błędy oraz fragmenty testowe niewysyłane do serwera, takie jak rozwijanie zmiennych psql (`:name`) i bufor zapytań `\p`/`\r`; wszystkie pozostałe instrukcje Tier-1 przechodzą analizę bez błędów.
