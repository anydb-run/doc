# anydb_pg_err

Diagnostîkên PostgreSQL 19, peldanka SQLSTATE, û metadaya cureyên hevpar û fonksiyonên avakirî li bin `db/pg/*` de.

## Avahiya modulê

- `pg_err`: `PgDiag` barê diagnostîkê yê girêdanên PostgreSQL e û wekî `anydb_base::SqlDiag` a hevpar tê naskirin.
- `pg_err_gen`: Sabîtên SQLSTATE, navên şertan û şablonên peyaman ên hilberandî; `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` û `lookup_errmsg_sqlstate` pêşkêş dike.
- `oid`: `OidMap` OID û OIDên rêziknameyan ji `pg_type` diparêze û di tevahiya cihê kar de wekî çavkaniya yekane ya hejmarên cureyên PostgreSQL xizmet dike.
- `pg_type`: `PgTypeMeta` bi awayekî yekgirtî `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` û `typelem` ên her cureyekê pêşkêş dike; herwiha nexşandina navên cureyên berfirehkirî û çareserkirina navên cureyan jî peyda dike.
- `builtin`: Tomarnameyeke temam a navên fonksiyonên avakirî ye ku ji aliyê girêker, belavker û ferhenga `pg_proc` ve tê parvekirin.

## Taybetmendî

Di rewşa bingehîn de tu taybetmendî nayên çalak kirin. `errmsg-lookup` tenê dema ku amûr an ceribandin hewce be ku şablonên peyaman ên PostgreSQL li gorî SQLSTATE vegerîne tê çalak kirin; wêneyên hilberê bi awayekî bingehîn vê tabloyê bi xwe re naxin:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadaya cureyan

`OidMap` û `PgTypeMeta` ji aliyê `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` û `db/pg/sysview` ve tên parvekirin. Nirxên `typlen` di rêzên peldanka `pg_type` û danasînên rêzan de, herwiha ragihandinên cureyên berfirehkirî ji bo replîkasyona mentiqî, hemû ji vir tên standin da ku her qat neçar nebe tabloyeke xwe ya hejmaran biparêze.

Cureyên berfirehkirî `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` û `clob` dihewînin. OIDên hem skaleran û hem jî rêziknameyên yek-ralî di navbera veqetandî ya piştî `OidMap::EXT_BASE` de ne.
