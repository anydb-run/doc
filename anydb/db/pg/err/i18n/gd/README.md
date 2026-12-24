# anydb_pg_err

Fiosrachadh breithneachaidh PostgreSQL 19, clàr SQLSTATE, agus mheadhanrachd mu sheòrsaichean co-roinnte agus gnìomhan togte fo `db/pg/*`.

## Structar a' mhodail

- `pg_err`：Is e `PgDiag` an luchd-bhreithneachaidh airson ceangal PostgreSQL, ris an canar cuideachd `anydb_base::SqlDiag` co-roinnte.
- `pg_err_gen`：Cunbhalan SQLSTATE a chaidh a ghineadh, ainmean cumhaichean agus teimplidean teachdaireachdan; a' toirt seachad `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` agus `lookup_errmsg_sqlstate`.
- `oid`：Cumaidh `OidMap` suas OID agus OID array bho `pg_type`, mar an t-aon thùs airson àireamhan seòrsa PostgreSQL air feadh an raon-obrach.
- `pg_type`：Tha `PgTypeMeta` a' toirt seachad gu coitcheann `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` agus `typelem` airson gach seòrsa, a bharrachd air mapadh ainmean seòrsaichean leudachaidh agus mìneachadh ainmean seòrsa.
- `builtin`：Clàr-iomlan ainmean gnìomhan togte, air co-roinn eadar an ceanglaiche, an dì-mhìneachadair agus dicteanair `pg_proc`.

## Feartan

Chan eil feart sam bith air a chur air dòigh gu bunaiteach. Chan eil `errmsg-lookup` air a chur air dòigh ach nuair a bhios feum aig inneal no deuchainn air teimplidean teachdaireachdan PostgreSQL a lorg air ais tro SQLSTATE; chan eil an clàr seo ann an dealbhan-taice cinneasachaidh gu bunaiteach:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Meata-dhàta seòrsa

Tha `OidMap` agus `PgTypeMeta` air an co-roinn le `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` agus `db/pg/sysview`. Tha luachan `typlen` ann an loidhnichean clàir `pg_type` agus ann am mìneachaidhean loidhne, a bharrachd air ainmeachaidhean seòrsaichean leudachaidh airson lethbhreacadh loidsigeach, uile a' tighinn bhon t-susbaint seo gus nach fheum gach sreath a clàr àireamhan a chumail suas air leth.

Am measg nan seòrsaichean leudachaidh tha `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` agus `clob`. Tha OIDan airson scalaran agus arrayan aon-thoiseach uile taobh a-staigh an raoin glèidhte às dèidh `OidMap::EXT_BASE`.
