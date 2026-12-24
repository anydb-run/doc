# anydb_pg_err

Diagnostikaj informoj de PostgreSQL 19, katalogo de SQLSTATE, kaj metadatoj pri kundividataj tipoj kaj enkonstruitaj funkcioj sub `db/pg/*`.

## Strukturo de la modulo

- `pg_err`: `PgDiag` estas la diagnostika ŝarĝo de PostgreSQL-konektoj, kun la aliaso la kundividata `anydb_base::SqlDiag`.
- `pg_err_gen`: generataj SQLSTATE-konstantoj, kondiĉonomoj kaj mesaĝŝablonoj; disponigas `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` kaj `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` prizorgas la OID-ojn kaj arrayajn OID-ojn el `pg_type`, kiel la sola fonto de PostgreSQL-tipaj numeroj en la tuta laborspaco.
- `pg_type`: `PgTypeMeta` unuece disponigas por ĉiu tipo `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` kaj `typelem`, kaj ankaŭ mapadon de vastigitaj tipnomoj kaj analizadon de tipnomoj.
- `builtin`: kompleta registro de nomoj de enkonstruitaj funkcioj, kundividata de la ligilo, la malsintaksigilo kaj la vortaro `pg_proc`.

## Funkcioj

Devene neniu funkcio estas aktivigita. `errmsg-lookup` estas aktivigita nur kiam ilo aŭ testo bezonas retrovi PostgreSQL-ajn mesaĝŝablonojn per SQLSTATE; produktaj bildoj devene ne enhavas ĉi tiun tabelon:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tipaj metadatumoj

`OidMap` kaj `PgTypeMeta` estas kundividataj de `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` kaj `db/pg/sysview`. La valoroj `typlen` en la katalogolinioj kaj liniojpriskriboj de `pg_type`, kaj la deklaroj de vastigitaj tipoj en logika kopiado, ĉiuj devenas de ĉi tie, por eviti ke ĉiu tavolo memstare prizorgu sian propran tabelon de nombroj.

Vastigitaj tipoj inkluzivas `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` kaj `clob`. La OID-oj de skalaroj kaj unudimensiaj vicoj troviĝas ĉiuj en la rezervita intervalo post `OidMap::EXT_BASE`.
