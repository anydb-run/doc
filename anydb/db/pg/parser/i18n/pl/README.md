# anydb_parser

Frontend SQL dla PostgreSQL 19: jednoprzebiegowy leksykon DFA, płaska `AstArena` oraz parser rekurencyjnego schodzenia.

Obsługuje zapytania, DML, DDL, przywileje, transakcje, instrukcje diagnostyczne, rozszerzenia wieloodczeniowe oraz komendy logicznej replikacji, z rozszerzonymi typami całkowitymi od `i8`..`u128` i parametrami `$n` / `:name`.

Identyfikatory i wartości dosłowne są pożyczane bezpośrednio ze źródła; słowa kluczowe są klasyfikowane za pomocą tabeli `phf` w czasie kompilacji. Węzły instrukcji, wyrażeń i klauzul znajdują się w ciągłej puli węzłów adresowanej przez `StmtId`, `ExprAstId` i `NodeList`; żaden pojedynczy węzeł nie alokuje `Box` ani zagnieżdżonego `Vec`.

## Użycie

Przeanalizuj zapytanie i sprawdź CTE oraz operacje na zbiorach:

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

Przeanalizuj DML i sprawdź obsługę konfliktów oraz `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Wielo-wierszowe VALUES, ON CONFLICT i RETURNING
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

Użyj `parse_expression`, gdy analizujesz wyłącznie wyrażenia:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Rozszerzone typy i parametry nazwane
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

- `SELECT`: `WITH [RECURSIVE]`, operacje na zbiorach, zestawy grupowania, okna, `ORDER BY`/`LIMIT`/`FETCH`, blokada wierszy, funkcje `FROM`, `WITH ORDINALITY` oraz `ROWS FROM`.
- Operatory wektorowe `<->`, `<=>`, `<#>`, `<+>` są analizowane z generyczną kolejnością wykonywania operatorów i mogą pojawiać się w kolumnach docelowych, `WHERE` oraz `ORDER BY`.
- `INSERT`: wielowierszowe `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 – blokowanie składni `DO SELECT`: brak `RETURNING`, brak obiektu arbitrażu lub konflikt aliasu w `RETURNING WITH` powodują zwrócenie kodu `42601` w etapie parsowania; gdy przepisana jest tylko jedna strona, jawny alias kolizujący z domyślnym `old`/`new` na drugiej stronie również wywołuje błąd.
- `UPDATE`: przypisania `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, łączenie źródła, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ścieżka/`PROGRAM`, źródło zapytania oraz wszystkie warianty opcji.

DDL i przywileje:

- `CREATE/ALTER/DROP ORG`, `USE ORG` oraz parametry sesji, takie jak `org`, za pomocą `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ograniczenia kolumn, ograniczenia tabeli, klucze podstawowe/zewnętrzne, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` z `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` oraz kolumny tożsamościowe.
- `INDEX` z `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indeksy częściowe oraz metody dostępu, w tym klasy operatorów `vector_l2_ops`, `vector_cosine_ops` i `vector_ip_ops` dla `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (lista kolumn i `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: łańcuch połączenia, lista publikacji, `REFRESH`, `ENABLE`/`DISABLE` oraz opcje.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Bezpieczeństwo na poziomie wiersza: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrola i diagnostyka:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` z `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` oraz opcjami `FORMAT`, a także `DO $$ ... $$`.
- Wypowiedzi serwisowe: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Wyrażenia PostgreSQL niewymodelowane indywidualnie (np. `REINDEX`) zachowują swoje słowa kluczowe i zakres jako `Stmt::Generic` po przejściu walidacji dopasowania nawiasów; nieprawidłowe wyrażenia zaczynające się nieznanym słowem lub liczbą są odrzucane jako błędy.

Protokół replikacji tekstu walsender jest analizowany przez dedykowany punkt wejścia, który omija leksykę SQL, obejmując `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` oraz `START_REPLICATION`.

## Interfejsy

### Punkty wejścia

- `parse`: Analizuje wiele wyrażeń rozdzielonych `;` i zwraca `Parsed` (jeden `AstArena` oraz listę `StmtId` na poziomie górnym).
- `parse_with`: Analizuje wiele wyrażeń zgodnie z `ParseOpt`; limit głębokości rekurencji można obniżyć.
- `parse_expression`: Analizuje pojedyncze wyrażenie i zwraca arenę oraz `ExprAstId`.
- `parse_expression_with`: Analizuje pojedyncze wyrażenie zgodnie z `ParseOpt`.
- `parse_replication_cmd`: Analizuje polecenie replikacji walsender i zwraca `ReplicationCmd`.
- `Lexer`: Zwraca `Token`i jeden po drugim.
- `lookup`: Wyszukuje w tablicy słów kluczowych czasu kompilacji.

### Pule węzłów

- `AstArena`: Jedna pula węzłów i pula połączeń podwęzłów; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: rączki indeksów `u32`; `Span` zapisuje zakres bajtowy.
- `NodeList`: Ciągły zakres podwęzłów; `list_slice` i `list_iter` nie wymagają alokacji.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` oraz `Generic`.

### Wyrażenia

- `Expr`: odwołania do kolumn, wartości stałe, parametry, operacje jedno- i dwuargumentowe, predykaty rodziny `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, rzutowania, indeksy, wybór pól, wywołania funkcji, `CASE`, tablice, konstrukcje wierszy, podwyrażenia, `EXISTS`, `COLLATE`, `AT TIME ZONE` oraz `DEFAULT`.
- `TypeName`: nazwy kwalifikowane, modyfikatory typów, wymiary tablic oraz przeanalizowany `SqlType`.

### Diagnostyka

- `Error`: kategoria, komunikat, wiersz, kolumna i przesunięcie bajtowe; `sqlstate` zwraca `42601`, `54001` lub `22025`; `to_pg_diag` zawiera pozycję bieżącą.
- Jeśli głębokość zagnieżdżenia przekroczy `ParseOpt::max_depth` (domyślnie 192; wartość zero przywraca wartość domyślną), zwracany jest komunikat `stack depth limit exceeded`.

## Brama regresji

Testy integracyjne ładują wszystkie zestawy Tier-1 z `tool/pg_manifest.json` i analizują składniowo każde polecenie w `pg/src/test/regress/sql` indywidualnie.

Pomijane są wyłącznie przykłady negatywne oznaczone jako błędy w `expected` oraz fragmenty fixture, które nigdy nie są wysyłane do serwera — takie jak rozwijanie zmiennych psql (`:name`) oraz polecenia bufora zapytań `\p`/`\r`; wszystkie pozostałe polecenia Tier-1 muszą przejść analizę składniową bez żadnego błędu.
