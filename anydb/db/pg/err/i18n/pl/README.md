# anydb_pg_err

Diagnostyka PostgreSQL 19, katalog SQLSTATE oraz metadane współużytkowanych typów i funkcji wbudowanych w `db/pg/*`.

## Struktura modułu

- `pg_err`: `PgDiag` przechowuje dane diagnostyczne połączeń PostgreSQL i jest aliasem współużytkowanego typu `anydb_base::SqlDiag`.
- `pg_err_gen`: Wygenerowane stałe SQLSTATE, nazwy warunków i szablony komunikatów; udostępnia `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` oraz `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` przechowuje identyfikatory OID typów i tablic z `pg_type`, stanowiąc jedyne źródło numerów typów PostgreSQL w całym obszarze roboczym.
- `pg_type`: `PgTypeMeta` w jednolity sposób udostępnia pola `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` i `typelem` każdego typu, a także oferuje mapowania nazw typów rozszerzeń oraz rozwiązywanie nazw typów.
- `builtin`: Kompletny rejestr nazw funkcji wbudowanych, współużytkowany przez moduł wiążący, deparser i słownik `pg_proc`.

## Funkcjonalności

Żadne funkcjonalności nie są domyślnie włączone. Funkcjonalność `errmsg-lookup` jest włączana tylko wtedy, gdy narzędzie lub test wymaga odwrotnego wyszukiwania szablonów komunikatów PostgreSQL na podstawie kodu SQLSTATE; obrazy produkcyjne domyślnie nie zawierają tej tabeli:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadane typów

`OidMap` i `PgTypeMeta` są współużytkowane przez `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` oraz `db/pg/sysview`. Wartości `typlen` w wierszach katalogu `pg_type`, opisach wierszy oraz ogłoszeniach typów rozszerzeń na potrzeby replikacji logicznej pochodzą z tego samego źródła, dzięki czemu poszczególne warstwy nie muszą utrzymywać własnych tabel numerycznych.

Typy rozszerzeń obejmują `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` i `clob`. Identyfikatory OID zarówno typów skalarnych, jak i tablic jednowymiarowych mieszczą się w zarezerwowanym zakresie powyżej `OidMap::EXT_BASE`.
