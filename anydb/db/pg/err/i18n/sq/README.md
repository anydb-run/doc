# anydb_pg_err

Dijagnostikat e PostgreSQL 19, direktorin SQLSTATE dhe metadatat e përbashkëta të llojeve dhe funksioneve të ndërthurura nën `db/pg/*`.

## Struktura e modulit

- `pg_err`: `PgDiag` është ngarkesa diagnostikuese për lidhjet me PostgreSQL, e aliuar me `anydb_base::SqlDiag` të përbashkët.
- `pg_err_gen`: Konstantet e gjeneruara SQLSTATE, emrat e kushteve dhe modelet e mesazheve; zbulojnë `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` dhe `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` mban OID-et dhe OID-et e matricave nga `pg_type`, duke shërbyer si burimi i vetëm i numrave të llojeve të PostgreSQL-së në të gjithë hapësirën e punës.
- `pg_type`: `PgTypeMeta` ofron në mënyrë të unifikuar `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` dhe `typelem` për çdo lloj, si dhe hartime të emrave të llojeve të zgjerimit dhe zgjidhje të emrave të llojeve.
- `builtin`: Një regjistër i plotë i emrave të funksioneve të ndërthurura, i përbashkët për lidhësin, deparserin dhe fjalorin `pg_proc`.

## Veçoritë

Asnjë veçori nuk aktivizohet në mënyrë parazgjedhëse. `errmsg-lookup` aktivizohet vetëm kur një mjet ose test ka nevojë të kërkojë mbrapsht modelet e mesazheve të PostgreSQL-së sipas SQLSTATE; imazhet e prodhimit nuk e përfshijnë këtë tabelë në mënyrë parazgjedhëse:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadatat e llojeve

`OidMap` dhe `PgTypeMeta` përdoren nga `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` dhe `db/pg/sysview`. Vlerat e `typlen` në rreshtat e direktorit `pg_type` dhe në përshkrimet e rreshtave, si dhe njoftimet e llojeve të zgjerimit për replikimin logjik, marrin të gjitha burimin nga këtu, për të shmangur që çdo shtresë të ruajë tabelën e saj numerike.

Llojet e zgjerimit përfshijnë `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` dhe `clob`. OID-et si për skalarët, ashtu edhe për matricat njëdimensionale, ndodhen brenda intervalit të rezervuar pas `OidMap::EXT_BASE`.
