# anydb_pg_err

Diagnostagan PostgreSQL 19, an clàr SQLSTATE, agus an t-meata-dhàta co-roinnte air seòrsaichean agus gnìomhan togte fo `db/pg/*`.

## Structar a' mhodail

- `pg_err`: Is e `PgDiag` am pàigheadh diagnostag airson ceanglaichean PostgreSQL, air a chur an co-ionann ris an `anydb_base::SqlDiag` co-roinnte.
- `pg_err_gen`: Cunbhalachdan SQLSTATE, ainmean cumhaichean, agus teampaidean teachdaireachd air an gin; tha e a' toirt seachad `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, agus `lookup_errmsg_sqlstate`.
- `oid`: Cumaidh `OidMap` Oidichean agus Oidichean sreatha bho `pg_type`, ag obrachadh mar an tùs aon-ghnèitheach airson àireamhan seòrsa PostgreSQL air feadh an àite-obrach gu lèir.
- `pg_type`: Bheir `PgTypeMeta` seachad gu cothromach `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, agus `typelem` gach seòrsa, a bharrachd air mapadh ainmean seòrsaichean leudachaidh agus fuasgladh ainmean seòrsa.
- `builtin`: Clàr-iomlan de ainmean gnìomhan togte, air a cho-roinn leis a' bhinneadair, an depharsair, agus an clàr-ainm `pg_proc`.

## Feartan

Chan eil feart sam bith air a chur an gnìomh mar bhun-stèidh. Chan eil `errmsg-lookup` air a chur an gnìomh ach nuair a dh'fheumas inneal no deuchainn teampaidean teachdaireachd PostgreSQL a lorg air ais a rèir SQLSTATE; chan eil na h-ìomhaighean cinneasachaidh a' giùlan a' chlàir seo mar bhun-stèidh:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Meata-dhàta seòrsa

Tha `OidMap` agus `PgTypeMeta` air an co-roinn le `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, agus `db/pg/sysview`. Tha luachan `typlen` ann an sreathan a' chlàir `pg_type` agus tuairisgeulan sreathan, a bharrachd air foillseachaidhean seòrsa leudachaidh airson ath-riochdachadh loidsigeach, uile air an tighinn bhon tùs seo gus nach bi gach còmhdach a' cumail a chlàr àireamhach fhèin.

Tha seòrsaichean leudachaidh a' còmhdach `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, agus `clob`. Tha OIDean airson scalaran agus àrraichean aon-thomhasail sa raon ris a chur ris a' leantainn `OidMap::EXT_BASE`.
