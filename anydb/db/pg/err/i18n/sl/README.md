# anydb_pg_err

Podatki o diagnostiki PostgreSQL 19, katalog SQLSTATE ter metapodatki o vrstah in vgrajenih funkcijah iz `db/pg/*`.

## Struktura modulov

- `pg_err`: `PgDiag` predstavlja podatkovno telo diagnostike povezave PostgreSQL in je sinonim za skupno rabljeno `anydb_base::SqlDiag`.
- `pg_err_gen`: Izdeluje konstante SQLSTATE, imena pogojev in predloge sporočil ter javno izpostavlja `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` in `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` vzdržuje OID-je iz `pg_type` in nizovne OID-je ter je edini vir številk vrst PostgreSQL za celotno delovno okolje.
- `pg_type`: `PgTypeMeta` enotno zagotavlja `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` in `typelem` za vsako vrsto, poleg tega pa omogoča preslikavo razširjenih imen vrst in razčlenjevanje imen vrst.
- `builtin`: Celoten seznam imen vgrajenih funkcij, ki ga skupaj uporabljajo vezalec, razčlenjevalec in slovar `pg_proc`.

## Značilnosti

Privzete značilnosti so prazne. `errmsg-lookup` se omogoči le, če orodje ali test potrebuje iskanje predlog PostgreSQLovih sporočil po SQLSTATE; produkcijske slike te tabele privzeto ne vsebujejo:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metapodatki o vrstah

`OidMap` in `PgTypeMeta` skupno uporabljajo `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` in `db/pg/sysview`. Vrednosti za vrstice kataloga `pg_type`, `typlen` v opisih vrstic ter objave razširjenih vrst pri logičnem kopiranju se prav tako črpajo od tod, da vsaka plast ne bi morala vzdrževati lastne tabele številk.

Razširjene vrste zajemajo `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` in `clob`; OID-ji skalarjev in enorazsežnih nizov so v rezerviranem območju za `OidMap::EXT_BASE`.
