# anydb_pg_err

Agahiyên teşxîskirina PostgreSQL 19, kataloga SQLSTATE, û metadayên cureyên parvekirî û fonksiyonên hundirîn di bin `db/pg/*` de.

## Avahiya modulê

- `pg_err`: `PgDiag` barê diagnostîkî yê girêdana PostgreSQL e, bi navê din jî `anydb_base::SqlDiag` yê parvekirî ye.
- `pg_err_gen`: Konstanteyên SQLSTATE, navên şertan û şablonên peyaman ên hilberandî; `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` û `lookup_errmsg_sqlstate` peyda dike.
- `oid`: `OidMap` OID-ên ji `pg_type` û OID-ên arrayan diparêze û di tevahiya qada kar de wekî çavkaniya yekane ya hejmarên cureyên PostgreSQL xizmet dike.
- `pg_type`: `PgTypeMeta` ji bo her cureyê `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` û `typelem` bi awayekî yekgirtî peyda dike; herwiha nexşandina navên cureyên berfirehkirî û şîrovekirina navên cureyan jî pêşkêş dike.
- `builtin`: Tomarnameya temam a navên fonksiyonên hundirîn, ku ji aliyê girêker, şikeîner û ferhenga `pg_proc` ve tê parvekirin.

## Taybetmendî

Bi xweber tu taybetmendî nayê çalak kirin. `errmsg-lookup` tenê dema ku amûr an ceribandin bi rêya SQLSTATE hewceyê lêgerîna berevajî ya şablonên peyamên PostgreSQL be tê çalak kirin; wêneyên hilberînê bi xweber vê tabloyê nahewînin:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadaya cureyan

`OidMap` û `PgTypeMeta` ji aliyê `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` û `db/pg/sysview` ve tên parvekirin. Nirxên `typlen` di rêz û danasînên rêzên kataloga `pg_type` de, herwiha daxuyaniyên cureyên berfirehkirî yên kopîkirina mentiqî, hemû ji vir tên standin da ku her qat neçar nemîne tabloyeke hejmaran bi serê xwe biparêze.

Cureyên berfirehkirî `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` û `clob` dihewînin. OID-ên skaleran û arrayên yek-rehendî hemû di navbera veqetandî ya piştî `OidMap::EXT_BASE` de ne.
