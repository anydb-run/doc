# anydb_pg_err

Sgrùdadh PostgreSQL 19, clàr SQLSTATE, agus meata-dàta nan seòrsaichean agus nan gnìomhan togte a tha air an roinn ann an `db/pg/*`.

## Structar nam modalan

- `pg_err`: Is e `PgDiag` a' phàighead-dhàta sgrùdaidh loidhne PostgreSQL, ainm-eile do `anydb_base::SqlDiag` a tha air a roinn.
- `pg_err_gen`: Na seasmhachan SQLSTATE, ainmean cumhaichean agus teamplaidean teachdaireachd a chaidh a ghineadh; a' nochdadh `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` agus `lookup_errmsg_sqlstate` don taobh a-muigh.
- `oid`: Cumaidh `OidMap` suas OIDean `pg_type` agus OIDean nam buidhnean, agus 's e an t-aon thùs airson àireamhan seòrsa PostgreSQL anns an raon-obrach gu lèir a th' ann.
- `pg_type`: Bheir `PgTypeMeta` seachad `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` agus `typelem` airson gach seòrsa ann an dòigh aonaichte, cuideachd le mapadh ainmean seòrsaichean leudachaidh agus mìneachadh ainmean seòrsa.
- `builtin`: Liosta iomlan ainmean nan gnìomhan togte, airson co-chomhairle a dhèanamh le chèile leis a' bhuidhneadair, an dì-mhìneadair agus clàr `pg_proc`.

## Feartan

Chan eil feartan àbhaisteach ann an-dràsta. Chan eilear a' comasachadh `errmsg-lookup` ach nuair a bhios feum aig inneal no deuchainn air teamplaidean teachdaireachd PostgreSQL a lorg a rèir SQLSTATE; chan eil an clàr seo ann am mìrean cinneasachaidh gu àbhaisteach:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Meata-dàta seòrsa

Tha `OidMap` agus `PgTypeMeta` air an roinn le `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` agus `db/pg/sysview`. Tha loidhnichean clàir `pg_type`, `typlen` ann am mìneachaidhean loidhne, agus foillseachaidhean seòrsaichean leudachaidh airson lethbhreacadh loidsigeach uile a' faighinn an dàta bho seo, gus nach cum gach leasachadh suas aon liosta àireamhan air leth.

Còmhdaichidh seòrsaichean leudachaidh `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` agus `clob`; tha OIDean nan scalar agus nam buidhnean aon-mheudach uile taobh a-staigh na raoin glèidhte às dèidh `OidMap::EXT_BASE`.
