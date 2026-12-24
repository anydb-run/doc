# anydb_parser

Interfejs SQL dla PostgreSQL 19: jednoprzebiegowy leksykalizator DFA, płaski `AstArena` oraz parser rekurencyjny z opadaniem.

Zapytania pokryciowe, DML, DDL, uprawnienia, transakcje, instrukcje diagnostyczne, rozszerzenia wieloorganizacyjne oraz polecenia replikacji logicznej; obsługa rozszerzonych typów całkowitych od `i8` do `u128` oraz parametrów `$n` / `:name`.

Identyfikatory i literale są bezpośrednio zapożyczane z kodu źródłowego; słowa kluczowe klasyfikowane są za pomocą tabeli `phf` na etapie kompilacji. Węzły instrukcji, wyrażeń i klauzul rezydują w jednej ciągłej puli węzłów i są adresowane za pomocą `StmtId`, `ExprAstId` oraz `NodeList`; pojedynczy węzeł nie jest alokowany za pomocą `Box` ani zagnieżdżonego `Vec`.

## Użycie

Analiza zapytania i sprawdzanie CTE oraz operacji zbiorowych:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Przeanalizuj rekurencyjne CTE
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
  // Wielowierszowe VALUES, ON CONFLICT oraz RETURNING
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

Zapytania i manipulacja danymi:

- `SELECT`: `WITH [RECURSIVE]`, operacje zbiorowe, zbiory grupujące, okna, `ORDER BY`/`LIMIT`/`FETCH`, blokowanie wierszy, funkcje w `FROM`, `WITH ORDINALITY` oraz `ROWS FROM`.
- Operatory wektorowe `<->`, `<=>`, `<#>`, `<+>` są analizowane zgodnie z ogólnym priorytetem operatorów i mogą występować w liście selekcji, `WHERE` oraz `ORDER BY`.
- `INSERT`: wielowierszowe `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- W PG 19 składnia `DO SELECT` jest warunkowana: brak `RETURNING`, brak celu arbitrażu lub konflikt aliasów w `RETURNING WITH` powodują zwrócenie kodu `42601` na etapie analizy; gdy nadpisana jest tylko jedna strona, jawne aliasy konfliktujące z domyślnymi `old`/`new` drugiej strony również wywołują błąd.
- `UPDATE`: przypisania `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, łączenie źródła, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ścieżka/`PROGRAM`, źródło danych w postaci zapytania oraz wszystkie formy opcji.

DDL i przywileje:

- `CREATE/ALTER/DROP ORG`, `USE ORG` oraz parametry sesji ustawiane za pomocą `SET`/`SHOW`/`RESET` (np. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ograniczenia kolumn, ograniczenia tabel, klucze podstawowe/zewnętrzne, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` z `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` oraz kolumny identyfikatora.
- Indeksy z `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indeksy częściowe oraz metody dostępu (w tym klasy operatorów `vector_l2_ops`, `vector_cosine_ops` i `vector_ip_ops` dla `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (z listą kolumn i `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: ciąg połączenia, lista publikacji, `REFRESH`, `ENABLE`/`DISABLE` oraz opcje.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Bezpieczeństwo na poziomie wiersza: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrola i diagnostyka:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` z opcjami `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` oraz `FORMAT`, a także `DO $$ ... $$`.
- Instrukcje pomocnicze: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Instrukcje PostgreSQL nie modelowane oddzielnie (np. `REINDEX`), po zweryfikowaniu dopasowania nawiasów, są zachowywane jako `Stmt::Generic` wraz ze swoim słowem kluczowym i zakresem; nieprawidłowe instrukcje rozpoczynające się od nieznanych słów lub cyfr są odrzucane jako błędy.

Protokół replikacji tekstowej walsender jest analizowany przez dedykowany punkt wejścia, który omija leksykalizator SQL i obejmuje `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` oraz `START_REPLICATION`.

## Interfejsy

### Punkty wejścia

- `parse`: analizuje wiele instrukcji oddzielonych średnikami i zwraca `Parsed` (zawierający `AstArena` oraz listę `StmtId` na najwyższym poziomie).
- `parse_with`: analizuje wiele instrukcji zgodnie z `ParseOpt`; pozwala obniżyć limit głębokości rekursji.
- `parse_expression`: analizuje pojedyncze wyrażenie i zwraca arenę oraz `ExprAstId`.
- `parse_expression_with`: analizuje pojedyncze wyrażenie zgodnie z `ParseOpt`.
- `parse_replication_cmd`: analizuje polecenia replikacji walsender i zwraca `ReplicationCmd`.
- `Lexer`: kolejno zwraca `Token`.
- `lookup`: Wyszukuje w tablicy słów kluczowych czasu kompilacji.

### Pule węzłów

- `AstArena`: pojedyncza pula węzłów i pula połączeń podwęzłów; udostępnia metody `push`, `push_expr`, `push_stmt` oraz `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: identyfikatory w postaci indeksów `u32`; `Span` rejestruje zakres bajtów.
- `NodeList`: ciągły zakres podwęzłów; `list_slice` i `list_iter` nie wymagają alokacji pamięci.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` oraz `Generic`.

### Wyrażenia

- `Expr`: odwołania do kolumn, wartości dosłowne, parametry, operacje jednowartościowe/dwuwartościowe, predykaty rodziny `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, konwersje typów, indeksy, selekcja pól, wywołania funkcji, `CASE`, tablice, konstruktory wierszy, podzapytania, `EXISTS`, `COLLATE`, `AT TIME ZONE` oraz `DEFAULT`.
- `TypeName`: nazwa kwalifikowana, modyfikatory typu, wymiary tablicy oraz sparsowany `SqlType`.

### Diagnostyka

- `Error`: kategoria, komunikat, numer wiersza, numer kolumny oraz przesunięcie bajtowe; `sqlstate` zwraca `42601`, `54001` lub `22025`; `to_pg_diag` zawiera informacje o pozycji.
- Jeśli głębokość zagnieżdżenia przekracza `ParseOpt::max_depth` (wartość domyślna: 192; wartość zerowa przywraca wartość domyślną), zwracany jest komunikat `stack depth limit exceeded`.

## Kontrola regresyjna

Testy integracyjne wczytują wszystkie zestawy testów pierwszego poziomu z `tool/pg_manifest.json` i parsują kolejno każde zdanie z `pg/src/test/regress/sql`.

Pomijane są wyłącznie ujemne przykłady oznaczone jako błędne w `expected` oraz fragmenty fixture, które nigdy nie są wysyłane do serwera (np. rozwijanie zmiennych psql (`:name`) oraz polecenia bufora zapytań `\p`/`\r`); wszystkie pozostałe zdania pierwszego poziomu muszą zostać sparsowane bez błędów — zero niepowodzeń.
