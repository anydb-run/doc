# anydb_pg_err

PostgreSQL 19-diagnostiko, la SQLSTATE-dosieraro, kaj la kundivideblaj metadatumoj pri tipoj kaj enkonstruitaj funkcioj sub `db/pg/*`.

## Strukturo de la modulo

- `pg_err`: `PgDiag` estas la diagnostika enhavo por PostgreSQL-konektoj, kun pseŭdonimo al la kundividebla `anydb_base::SqlDiag`.
- `pg_err_gen`: Generitaj SQLSTATE-konstantoj, nomoj de kondiĉoj kaj mesaĝaj ŝablonoj; eldonas `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` kaj `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` prizorgas la OID-ojn kaj la vica OID-ojn el `pg_type`, servante kiel la unika fonto de PostgreSQL-tipaj numeroj en la tuta laborspaco.
- `pg_type`: `PgTypeMeta` unuece liveras por ĉiu tipo la `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` kaj `typelem`, kaj ankaŭ ofertas mapojn de nomoj de etendaj tipoj kaj solvadon de tipaj nomoj.
- `builtin`: Kompleta registro de nomoj de enkonstruitaj funkcioj, kundividebla de la ligilo, la maldigilo kaj la vortaro `pg_proc`.

## Trajtoj

Neniu trajto estas aktivigita defaŭlte. `errmsg-lookup` estas aktivigita nur kiam ilo aŭ testo bezonas invers-serĉi PostgreSQL-mesaĝajn ŝablonojn laŭ SQLSTATE; produktaj bildoj ne enhavas ĉi tiun tabelon defaŭlte:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tipaj metadatumoj

`OidMap` kaj `PgTypeMeta` estas kundivideblaj de `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` kaj `db/pg/sysview`. La `typlen`-valoroj en la vicoj kaj vica priskriboj de la dosieraro `pg_type`, same kiel anoncoj de etendaj tipoj por logika rekopio, ĉiuj devenas de ĉi tie por eviti ke ĉiu tavolo prizorgu sian propran numeran tabelon.

Etendaj tipoj kovras `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` kaj `clob`. La OID-oj, kaj por skalaroj kaj por unudimensiaj vicoj, troviĝas en la rezervita intervalo post `OidMap::EXT_BASE`.
