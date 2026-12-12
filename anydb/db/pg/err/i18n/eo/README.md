# anydb_pg_err

Diagnostiko de PostgreSQL 19, katalogo de SQLSTATE, kaj komume dividataj metadatumoj pri tipoj kaj enkonstruitaj funkcioj en `db/pg/*`.

## Strukturo de moduloj

- `pg_err`: `PgDiag` estas la diagnostika ŝarĝo de la PostgreSQL-linio; ĝi estas la alinomo por la komuna `anydb_base::SqlDiag`.
- `pg_err_gen`: ĝenerataj konstantoj de SQLSTATE, nomoj de kondiĉoj kaj ŝablonoj de mesaĝoj; eksteren eksponas `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` kaj `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` prizorgas la OID-ojn de `pg_type` kaj la OID-ojn de vektoroj; ĝi estas la sola fonto de tipaj numeroj de PostgreSQL en la tuta laborspaco.
- `pg_type`: `PgTypeMeta` unue donas por ĉiu tipo la `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` kaj `typelem`, kaj samtempe provizas mapadon de vastigitaj tipnomoj kaj ilian analizadon.
- `builtin`: kompleta listo de nomoj de enkonstruitaj funkcioj, komune konsultata de la ligilo, la malkodilo kaj la vortaro `pg_proc`.

## Trajtoj

La defaŭltaj trajtoj estas malplenaj. `errmsg-lookup` estas aktivigata nur kiam ilo aŭ testo bezonas serĉi la mesaĝ-ŝablonon de PostgreSQL laŭ SQLSTATE; produktaj bildoj defaŭlte ne enhavas tiun tabelon:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadatumoj pri tipoj

`OidMap` kaj `PgTypeMeta` estas komune uzataj de `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` kaj `db/pg/sysview`. La katalogaj linioj de `pg_type`, la `typlen` en liniaj priskriboj kaj la anoncoj de vastigitaj tipoj por logika kopiado prenas valorojn ĉiuj de tie, por eviti ke ĉiu nivelo memstare prizorgu sian propran numeran tablon.

Vastigitaj tipoj kovras `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` kaj `clob`; la OID-oj de skalaroj kaj unudimensiaj vektoroj troviĝas ĉiuj en la rezervita intervalo post `OidMap::EXT_BASE`.
