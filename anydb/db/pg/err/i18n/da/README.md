# anydb_pg_err

PostgreSQL 19s diagnostiske oplysninger, SQLSTATE-kataloget samt delte typer og metadata for indbyggede funktioner under `db/pg/*`.

## Modulstruktur

- `pg_err`: `PgDiag` er den diagnostiske payload til PostgreSQL-forbindelser og er et alias for den delte `anydb_base::SqlDiag`.
- `pg_err_gen`: Genererede SQLSTATE-konstanter, vilkårsnavne og meddelelsestyper; leverer `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` og `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` vedligeholder OID'er og array-OID'er fra `pg_type` og fungerer som den eneste kilde til PostgreSQL-typenumre i hele workspace'et.
- `pg_type`: `PgTypeMeta` leverer uniformt `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` og `typelem` for hver type, samt kortlægning af udvidede typenavne og typenavnsløsning.
- `builtin`: Fuldstændigt register over indbyggede funktionsnavne, delt mellem binderen, deparsers og `pg_proc`-ordbogen.

## Funktioner

Ingen funktioner er aktiveret som standard. `errmsg-lookup` aktiveres kun, når værktøjer eller tests skal slå PostgreSQL-meddelelsestyper op via SQLSTATE i omvendt retning; produktionsimages indeholder ikke denne tabel som standard:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Typemetadata

`OidMap` og `PgTypeMeta` deles af `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` og `db/pg/sysview`. Værdierne for `typlen` i `pg_type`-katalogrækker og rækkerbeskrivelser samt udvidede typedeklarationer til logisk replikation stammer alle herfra, så hvert lag undgår at vedligeholde hver sin numeriske tabel.

Udvidede typer omfatter `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob`. OID'er for skalærer og én-dimensionelle arrays ligger alle i det reserverede område efter `OidMap::EXT_BASE`.
