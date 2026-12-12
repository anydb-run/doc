# anydb_pg_err

PostgreSQL 19-diagnostik, SQLSTATE-katalog samt delte metadata om typer og indbyggede funktioner i `db/pg/*`.

## Modulstruktur

- `pg_err`: `PgDiag` er en diagnostiklast for PostgreSQL-tilslutninger og er et alias for den delte `anydb_base::SqlDiag`.
- `pg_err_gen`: Genererede SQLSTATE-konstanter, betingelsesnavne og meddelelsesskabeloner. Udvendigt eksponeres `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` og `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` opretholder OID'er og array-OID'er for `pg_type` og er den eneste kilde til PostgreSQL-typeidentifikatorer i hele arbejdsområdet.
- `pg_type`: `PgTypeMeta` angiver ensartet `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` og `typelem` for hver type og tilbyder samtidig kortlægning af udvidede typenavne og navneopløsning for typer.
- `builtin`: En samlet liste over indbyggede funktionsnavne, som binderen, afparseren og `pg_proc`-ordbogen alle kan slå op i.

## Funktioner

Standardfunktionerne er tomme. `errmsg-lookup` aktiveres kun, når et værktøj eller en test skal slå PostgreSQL-meddelelsesskabeloner op ud fra SQLSTATE. Produktionsimages indeholder som standard ikke denne tabel:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Type-metadata

`OidMap` og `PgTypeMeta` deles af `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` og `db/pg/sysview`. Rækker i `pg_type`-kataloget, `typlen` i rækkebeskrivelserne og meddelelser om udvidede typer til logisk replikering hentes alle herfra, så hvert lag ikke skal opretholde sin egen tabel med tal.

Udvidede typer omfatter `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob`. OID'er for både skalarer og endimensionale array ligger i det reserverede interval efter `OidMap::EXT_BASE`.
