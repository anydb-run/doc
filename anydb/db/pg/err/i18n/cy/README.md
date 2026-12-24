# anydb_pg_err

Gwybodaeth ddiagnosis PostgreSQL 19, catalog SQLSTATE, a metaddata mathau cydweithredol a ffwythiannau mewnol o dan `db/pg/*`.

## Strwythur y modiwl

- `pg_err`: mae `PgDiag` yn llwyth diagnosis cysylltiad PostgreSQL, a elwir hefyd yn `anydb_base::SqlDiag` cydweithredol.
- `pg_err_gen`: cysonion SQLSTATE a gynhyrchir, enwau amodau a themlâu negeseuon; darperir `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` a `lookup_errmsg_sqlstate`.
- `oid`: mae `OidMap` yn cynnal OIDau a hynafiaid OID o `pg_type`, fel y ffynhonnell unigryw o rifau mathau PostgreSQL drwy'r gweithdir cyfan.
- `pg_type`: mae `PgTypeMeta` yn darparu'n gyson `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` a `typelem` ar gyfer pob math, yn ogystal â mapio enwau mathau estynedig a dadansoddi enwau mathau.
- `builtin`: rhestr lawn cofrestredig enwau ffwythiannau mewnol, a rennir gan y binder, y dad-deparser a'r geiriadur `pg_proc`.

## Swyddogaethau

Nid yw unrhyw swyddogaeth wedi'i galluogi yn ddiofyn. Dim ond pan fo angen ar offeryn neu brofion gwrth-gwilio demlau negeseuon PostgreSQL drwy SQLSTATE y gallir galluogáu `errmsg-lookup`; nid yw delwedd gynhyrchiol yn cynnwys y tabl hwn yn ddiofyn:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metaddata mathau

Mae `OidMap` a `PgTypeMeta` yn cael eu rhannu gan `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` a `db/pg/sysview`. Mae gwerthoedd `typlen` mewn rhesi catalog `pg_type` a disgrifiadau rhes, yn ogystal â datganiadau mathau estynedig ar gyfer gopio rhesymegol, i gyd yn tarddu o'r fan hon er mwyn osgoi i pob haen gynnal ei thabl gwerthoedd ei hun.

Mae'r mathau estynedig yn cynnwys `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` a `clob`. Mae OIDau ar gyfer sgalarau a hynafiaid un dimensiwn i gyd yn ystod yr ardal gadwraethol ar ôl `OidMap::EXT_BASE`.
