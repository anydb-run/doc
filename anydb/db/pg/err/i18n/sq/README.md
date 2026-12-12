# anydb_pg_err

Diagnostikimet e PostgreSQL 19, katalogu SQLSTATE, si dhe metadata e llojeve të ndara dhe e funksioneve të integruara në `db/pg/*`.

## Struktura e moduleve

- `pg_err`: `PgDiag` është ngarkesa diagnostikuese e linjës PostgreSQL, e aliasuar te `anydb_base::SqlDiag` e ndarë.
- `pg_err_gen`: Gjen konstantet SQLSTATE, emrat e kushteve dhe shabllonet e mesazheve; ekspozon jashtë `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` dhe `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` mban OID-et e `pg_type` dhe OID-et e vektorëve; është burimi i vetëm i numërimeve të llojeve PostgreSQL në të gjithë hapësirën e punës.
- `pg_type`: `PgTypeMeta` ofron në mënyrë të unifikuar `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` dhe `typelem` për çdo lloj, si dhe hartimin e emrave të llojeve të zgjeruara dhe analizimin e emrave të llojeve.
- `builtin`: Lista e plotë e emrave të funksioneve të integruara, e përdorur së bashku nga lidhësi, deparseri dhe fjalori `pg_proc`.

## Karakteristikat

Karakteristikat në default janë bosh. `errmsg-lookup` aktivizohet vetëm kur mjetet ose testet kanë nevojë të kërkojnë në mënyrë të kundërt shabllonet e mesazheve PostgreSQL sipas SQLSTATE; imazhet e prodhimit në default nuk e përfshijnë këtë tabelë:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadata-ja e llojeve

`OidMap` dhe `PgTypeMeta` përdoren së bashku nga `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` dhe `db/pg/sysview`. Rreshtat e katalogut `pg_type`, `typlen` në përshkrimet e rreshtave dhe njoftimet e llojeve të zgjeruara të replikimit logjik marrin të gjitha vlerat nga këtu, duke shmangur që çdo shtresë të mbajë një tabelë numerike të vetë.

Llojet e zgjeruara përfshijnë `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` dhe `clob`; OID-et e skalarëve dhe të vektorëve njëdimensionalë biein të gjitha brenda intervalit të rezervuar pas `OidMap::EXT_BASE`.
