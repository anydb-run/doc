# anydb_pg_err

Diagnosis PostgreSQL 19, catalog SQLSTATE, a metaddata cyffredin ar gyfer teip a ffwythiadau mewn-gorffenedig o dan `db/pg/*`.

## Strwythur y modiwlau

- `pg_err`: mae `PgDiag` yn llwyth diagnosis g-wydd PostgreSQL, wedi'i aliesio i `anydb_base::SqlDiag` cyffredin.
- `pg_err_gen`: cysonion SQLSTATE, enwau amod a phathelloedd neges wedi'u cynhyrchu; datganiad allanol o `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` a `lookup_errmsg_sqlstate`.
- `oid`: mae `OidMap` yn cadw OIDs a OIDs arae `pg_type`, ac yn ffynhonnell unig ar gyfer rhifau teip PostgreSQL ar draws y gweithle gyfan.
- `pg_type`: mae `PgTypeMeta` yn darparu'n unffurfol `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` a `typelem` ar gyfer pob teip, gan gynnwys fapio enwau teip ehangiad a dadansoddi enw teip.
- `builtin`: tabl cyflawn o enwau ffwythiadau mewn-gorffenedig, i'w ymchwilio gan y bender, y daddegydd a'r geiriadur `pg_proc`.

## Nodweddion

Mae nodweddion diofyn yn wag. Dim ond pan fo angen i offer neu brogion adolygu pathelloedd neges PostgreSQL yn ôl SQLSTATE y mae `errmsg-lookup` yn cael ei alluogoli; nid yw ddelweddau cynhyrchu'n cynnwys y tabl hwn yn natrys:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metaddata teip

Caiff `OidMap` a `PgTypeMeta` eu rhannu gan `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` a `db/pg/sysview`. Mae rhesi catalog `pg_type`, `typlen` disgrifiadau rhes, a hysbysiadau teip ehangiad ar gyfer copiogi rhyngweithiol yn cael eu cymryd o'r fan hyn, gan atal pob haen gynnal ei tabl rhifau ei hun.

Mae teipiau ehangiad yn amgylchynu `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` a `clob`; mae OIDs sglwr a araeau un-dimensiwn yn gorwedd yn y ystod gadwedig ar ôl `OidMap::EXT_BASE`.
