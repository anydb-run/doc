# anydb_pg_err

Diagnostyka PostgreSQL 19, katalog SQLSTATE oraz metadane współdzielonych typów i wbudowanych funkcji pod `db/pg/*`.

## Struktura modułu

- `pg_err`: `PgDiag` to obciążenie diagnostyczne połączenia PostgreSQL, będące aliasem współdzielonego `anydb_base::SqlDiag`.
- `pg_err_gen`: wygenerowane stałe SQLSTATE, nazwy warunków i szablony komunikatów; udostępnia `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` i `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` utrzymuje OID-y i OID-y tablicowe z `pg_type`, pełniąc rolę jedynego źródła numeracji typów PostgreSQL w całym obszarze roboczym.
- `pg_type`: `PgTypeMeta` jednolicie dostarcza `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` i `typelem` każdego typu, a także mapowanie nazw typów rozszerzonych i rozpoznawanie nazw typów.
- `builtin`: pełny rejestr nazw funkcji wbudowanych, współdzielony przez binder, deparser i słownik `pg_proc`.

## Funkcje

Domyślnie żadna funkcja nie jest włączona. `errmsg-lookup` jest aktywne wyłącznie gdy narzędzia lub testy wymagają odwróconego przeszukiwania szablonów komunikatów PostgreSQL przez SQLSTATE; obraz produkcyjny domyślnie nie zawiera tej tabeli:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadane typów

`OidMap` i `PgTypeMeta` są współdzielone przez `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` i `db/pg/sysview`. Wartości `typlen` w wierszach katalogu `pg_type` i opisach wierszy oraz deklaracje typów rozszerzonych dla replikacji logicznej pochodzą stąd, aby zapobiec utrzymywaniu odrębnych tabel numerycznych na każdej warstwie.

Typy rozszerzone obejmują `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` i `clob`. OID-y wartości skalarnych i tablic jednowymiarowych znajdują się w zarezerwowanym zakresie po `OidMap::EXT_BASE`.
