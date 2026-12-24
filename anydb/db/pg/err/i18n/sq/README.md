# anydb_pg_err

Informacionet diagnostike të PostgreSQL 19, katalogu SQLSTATE, si dhe metadatat e llojeve të përbashkëta dhe funksioneve të integruara nën `db/pg/*`.

## Struktura e modulit

- `pg_err`: `PgDiag` është ngarkesa diagnostike e lidhjes së PostgreSQL-it, e njohur me pseudonimin e përbashkët `anydb_base::SqlDiag`.
- `pg_err_gen`: Konstantet e gjeneruara SQLSTATE, emrat e kushteve dhe modelet e mesazheve; ofron `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` dhe `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` ruan OID-të dhe OID-të e vektorëve që vijnë nga `pg_type`, duke shërbyer si burimi unik i numrave të llojeve PostgreSQL në të gjithë hapësirën e punës.
- `pg_type`: `PgTypeMeta` ofron në mënyrë të unifikuar `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` dhe `typelem` për çdo lloj, si dhe hartimin e emrave të llojeve të zgjeruara dhe analizimin e emrave të llojeve.
- `builtin`: Regjistri i plotë i emrave të funksioneve të integruara, i përbashkët për lidhësin, analizuesin e kundërt dhe fjalorin `pg_proc`.

## Funksionet

Në mënyrë parazgjedhore, asnjë funksion nuk aktivizohet. `errmsg-lookup` aktivizohet vetëm kur një mjet ose test ka nevojë të kërkojë në mënyrë të kundërt modelet e mesazheve të PostgreSQL përmes SQLSTATE; imazhet e prodhimit nuk e përfshijnë këtë tabelë në mënyrë parazgjedhore:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadatat e llojeve

`OidMap` dhe `PgTypeMeta` përdoren nga `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` dhe `db/pg/sysview`. Vlerat e `typlen` në rreshtat e katalogut `pg_type` dhe në përshkrimet e rreshtave, si dhe deklaratat e llojeve të zgjeruara të kopjes logjike, i kanë burimin këtu, për të shmangur ruajtjen e tabelave numerike veçmas në çdo shtresë.

Llojet e zgjeruara përfshijnë `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` dhe `clob`. OID-të e skalarëve dhe të vektorëve njëdimensional ndodhen të gjitha brenda intervalit të rezervuar pas `OidMap::EXT_BASE`.
