# anydb_pg_err

PostgreSQL 19 diagnostika, SQLSTATE katalogoa, eta `db/pg/*`-ko mota partekatuen eta funtzio eraikituen metadatuei buruzkoa.

## Moduluen egitura

- `pg_err`: `PgDiag` PostgreSQL-ko diagnostika-kargaren egitura da, eta partekatutako `anydb_base::SqlDiag`-ren aliasa da.
- `pg_err_gen`: SQLSTATE konstanteak, baldintza-izenak eta mezu-ereduak sortzen ditu, eta `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` eta `lookup_errmsg_sqlstate` kanpora eskaintzen ditu.
- `oid`: `OidMap`-ek `pg_type`-ko OIDak eta array-OIDak mantentzen ditu, eta lan-eremu osoan PostgreSQL-ko mota-zenbakiak lortzeko iturri bakarra da.
- `pg_type`: `PgTypeMeta`-k mota bakoitzaren `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` eta `typelem` bateratuz eskaintzen ditu; gainera, mota hedatuen izenen mapaketa eta mota-izenen deskonposizioa eskaintzen ditu.
- `builtin`: funtzio eraikituen izenen zerrenda osoa da, bindatzaileak, deskonposatzaileak eta `pg_proc` hiztegiak elkarrekin kontsultatzeko.

## Ezaugarriak

Lehenetsitako ezaugarriak hutsik daude. `errmsg-lookup` ezaugarria SQLSTATE baten arabera PostgreSQL-ko mezu-ereduak bilatu behar diren tresna edo probetan bakarrik aktibatzen da; ekoizpen-irudiek, lehenetsita, ez dute taula hori barne hartzen:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Mota-metadatuak

`OidMap` eta `PgTypeMeta` `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` eta `db/pg/sysview`-ek partekatzen dituzte. `pg_type` katalogoko errenkaden eta errenkada-deskribapenetako `typlen` balioak, baita erreplikazio logikoaren mota hedatuen adierazpenak ere, hemendik hartzen dira; horrela, geruza bakoitzak zenbakien taula propio bat mantendu behar izatea saihesten da.

Mota hedatuek `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` eta `clob` hartzen dituzte barne; eskalarren eta array unidimensionaleten OID guztiak `OidMap::EXT_BASE`-ren ondorengo erreserbatutako tartean kokatzen dira.
