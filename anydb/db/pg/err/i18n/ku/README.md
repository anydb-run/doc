# anydb_pg_err

Diagnostîka PostgreSQL 19, kataloga SQLSTATE, û metadaya cureyên parvekirî û fonksiyonên hundirîn ên di `db/pg/*` de.

## Avahiya modulê

- `pg_err`: `PgDiag` barê diagnostîkê yê xeta PostgreSQL e, wekî navgoyî ji `anydb_base::SqlDiag` ya parvekirî tê naskirin.
- `pg_err_gen`: Konstanteyên SQLSTATE, navên şertan û şablonên peyaman ên çêkirî; ji derve re `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` û `lookup_errmsg_sqlstate` pêşkêş dike.
- `oid`: `OidMap` OID-ên `pg_type` û OID-ên rêzikan diparêze; çavkaniya yekane ya hejmarên cureyên PostgreSQL e li tevahiya qada xebatê.
- `pg_type`: `PgTypeMeta` ji bo her cureyê bi awayekî yekgirtî `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` û `typelem` peyda dike; herwiha nexşandina navên cureyên berfirehkirî û şîrovekirina navên cureyan jî pêşkêş dike.
- `builtin`: Lîsteya giştî ya navên fonksiyonên hundirîn e ku girêder, şîrovekarê berevajî û ferhengê `pg_proc` bi hev re jê dipirsin.

## Taybetmendî

Taybetmendiyên standard vala ne. `errmsg-lookup` tenê dema amûr an ceribandin hewce bike ku li gorî SQLSTATE şablonên peyaman ên PostgreSQL li pey hev bibîne tê çalak kirin; wêneyên hilberê bi standard vê tabloyê bi xwe re nînin:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadaya cureyan

`OidMap` û `PgTypeMeta` ji aliyê `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` û `db/pg/sysview` ve bi hevpar tên bikaranîn. Rêzên kataloga `pg_type`, `typlen` di danasîna rêzan de û ragihandinên cureyên berfirehkirî yên kopîkirina lojîkî hemû ji vir hêmanên xwe digirin, da ku her qat neçar nemîne tabloyeke hejmaran bi serê xwe biparêze.

Cureyên berfirehkirî `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` û `clob` digirin nav xwe; OID-ên hem skaleran û hem jî rêzikên yek-ralî di navbera veqetandî ya piştî `OidMap::EXT_BASE` de cih digirin.
