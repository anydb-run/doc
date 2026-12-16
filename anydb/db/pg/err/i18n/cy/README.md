# anydb_pg_err

Diagnosis PostgreSQL 19, y cyfeiriadur SQLSTATE, a'r metaddata mathau cyffredin a ffwythiannau mewnol o dan `db/pg/*`.

## Strwythur y modiwl

- `pg_err`: `PgDiag` yw'r llwyth diagnosis ar gyfer cysylltiadau PostgreSQL, a'i alw'n y `anydb_base::SqlDiag` cyffredin.
- `pg_err_gen`: Cysonion SQLSTATE a enoddur enwau amodau a themlâu negeseuon; yn datgelu `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, a `lookup_errmsg_sqlstate`.
- `oid`: Mae `OidMap` yn cadw'r OIDau a'r OIDau tref o `pg_type`, gan wasanaethu fel y ffynhonnell unigol ar gyfer rhifau mathau PostgreSQL drwy'r weithle cyfan.
- `pg_type`: Mae `PgTypeMeta` yn darparu'n unffurf `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, a `typelem` pob math, ac yn cynnig mapio enwau mathau estyniad a datrys enwau mathau hefyd.
- `builtin`: Cofnod llawn o enwau ffwythiannau mewnol, a rannir gan y clymedur, y deparser, a geiriadur `pg_proc`.

## Nodweddion

Nid oes nodweddion wedi'u galluogi yn ddiofyn. Dim ond pan fo angen ar offer neu brofion chwilio'n ôl am themlâu negeseuon PostgreSQL yn ôl SQLSTATE y caiff `errmsg-lookup` ei alluogi; nid yw delweddau cynhyrchu yn cynnwys y tabl hwn yn ddiofyn:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metaddata mathau

Mae `OidMap` a `PgTypeMeta` yn cael eu rhannu gan `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, a `db/pg/sysview`. Mae gwerthoedd `typlen` mewn rhesi cyfeiriadur `pg_type` a disgrifiadau rhesi, yn ogystal â hysbysiadau mathau estyniad ar gyfer ailgynhyrchu rhesymegol, i gyd yn dod o'r fan hon er mwyn osgoi i bob haen gynnal ei thabl rhifol ei hun.

Mae mathau estyniad yn cwmpasu `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, a `clob`. Mae OIDau sgralarau a thefiau un dimensiwn yn cael eu cadw o fewn yr ystod gadw ar ôl `OidMap::EXT_BASE`.
