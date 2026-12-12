# anydb_pg_err

Diagnostyka PostgreSQL 19, katalog SQLSTATE oraz współdzielone metadane typów i funkcji wbudowanych w `db/pg/*`.

## Struktura modułów

- `pg_err`: `PgDiag` to ładunek diagnostyczny linii PostgreSQL, będący aliasem współdzielonego `anydb_base::SqlDiag`.
- `pg_err_gen`: generuje stałe SQLSTATE, nazwy warunków i szablony komunikatów, udostępniając na zewnątrz `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` oraz `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` zarządza identyfikatorami OID z `pg_type` oraz tablicami OID i stanowi jedyne źródło numeracji typów PostgreSQL w całym obszarze roboczym.
- `pg_type`: `PgTypeMeta` ujednolica informacje o każdym typie, podając jego `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` i `typelem`, a także zapewnia mapowanie nazw typów rozszerzeń oraz ich parsowanie.
- `builtin`: pełna lista nazw funkcji wbudowanych, udostępniana do wspólnego wyszukiwania wiążącemu, deparserowi oraz słownikowi `pg_proc`.

## Funkcjonalności

Domyślnie funkcjonalności są puste. `errmsg-lookup` jest włączane tylko wtedy, gdy narzędzie lub testy potrzebują odpytywania szablonów komunikatów PostgreSQL na podstawie SQLSTATE; domyślne obrazy produkcyjne nie zawierają tej tabeli:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadane typów

`OidMap` i `PgTypeMeta` są współdzielone przez `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` oraz `db/pg/sysview`. Wiersze katalogu `pg_type`, `typlen` w opisach wierszy oraz deklaracje typów rozszerzeń w replikacji logicznej pobierają stąd dane, co pozwala uniknąć utrzymywania przez poszczególne warstwy osobnych tabel numerów.

Typy rozszerzeń obejmują `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` i `clob`; identyfikatory OID zarówno typów skalarnych, jak i jednowymiarowych tablic mieszczą się w zarezerwowanym zakresie po `OidMap::EXT_BASE`.
