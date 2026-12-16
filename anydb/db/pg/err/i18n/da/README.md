# anydb_pg_err

PostgreSQL 19-diagnostik, SQLSTATE-kataloget samt metadata om delte typer og indbyggede funktioner under `db/pg/*`.

## Modulstruktur

- `pg_err`: `PgDiag` er den diagnostiske nyttelast for PostgreSQL-forbindelser, alias for den delte `anydb_base::SqlDiag`.
- `pg_err_gen`: Genererede SQLSTATE-konstanter, betingelsesnavne og meddelelsesskabeloner; eksponerer `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` og `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` opretholder OID'erne og array-OID'erne fra `pg_type` og fungerer som den eneste kilde til PostgreSQL-typenumre i hele arbejdsområdet.
- `pg_type`: `PgTypeMeta` tilvejebringer ensartet hver types `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` og `typelem` samt kortlægning af udvidelsestypenavne og løsning af typenavne.
- `builtin`: Et komplet register over navne på indbyggede funktioner, som deles af binderen, afparseren og `pg_proc`-ordbogen.

## Funktioner

Ingen funktioner er aktiveret som standard. `errmsg-lookup` aktiveres kun, når et værktøj eller en test skal slå PostgreSQL-meddelelsesskabeloner ud fra SQLSTATE; produktionsversioner indeholder ikke denne tabel som standard:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Typemetadata

`OidMap` og `PgTypeMeta` deles af `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` og `db/pg/sysview`. `typlen`-værdierne i rækkerne i `pg_type`-kataloget og rækkebeskrivelserne samt meddelelser om udvidelsestyper til logisk replikering stammer alle herfra, så hvert lag ikke behøver at opretholde sin egen numeriske tabel.

Udvidelsestyper omfatter `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob`. OID'erne for både skalarer og endimensionale arrays ligger inden for det reserverede interval efter `OidMap::EXT_BASE`.
