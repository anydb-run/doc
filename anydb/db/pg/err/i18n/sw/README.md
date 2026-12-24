# anydb_pg_err

Taarifa za utambuzi za PostgreSQL 19, orodha ya SQLSTATE, pamoja na metadeta ya aina za pamoja na vitendaji vilivyojengewa ndani chini ya `db/pg/*`.

## Muundo wa moduli

- `pg_err`: `PgDiag` ni mzigo wa utambuzi wa muunganisho wa PostgreSQL, unaojulikana pia kama `anydb_base::SqlDiag` ya pamoja.
- `pg_err_gen`: Huzalisha vigeu vya SQLSTATE, majina ya hali na mifano ya ujumbe; hutoa `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` na `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` hudumisha OID na OID za mfululizo kutoka `pg_type`, na kuwa chanzo pekee cha nambari za aina za PostgreSQL katika eneo lote la kazi.
- `pg_type`: `PgTypeMeta` hutoa kwa namna ya muungano `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` na `typelem` ya kila aina, huku pia hutoa ramani ya majina ya aina za upanuzi na uchambuzi wa majina ya aina.
- `builtin`: Orodha kamili ya majina ya vitendaji vilivyojengewa ndani, inayoshirikiwa na binder, deparser na kamusi ya `pg_proc`.

## Vitendo

Kwa wingi hakuna vitendo vilivyowashwa. `errmsg-lookup` huwashwa tu ikiwa zana au majaribio yanahitaji kutafuta kwa kugeuza mifano ya ujumbe wa PostgreSQL kutoka SQLSTATE; taswira za uzalishaji kwa wingi hazijumuisha orodha hii:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadeta ya aina

`OidMap` na `PgTypeMeta` zinashirikiwa na `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` na `db/pg/sysview`. Thamani za `typlen` katika mistari ya orodha ya `pg_type` na maelezo ya mistari, pamoja na maelezo ya aina za upanuzi ya nakala ya kimantiki, yote hutolewa kutoka hapa ili kuepuka kila tabaka kudumisha orodha yake ya thamani.

Aina za upanuzi zinajumuisha `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` na `clob`. OID za vigeu vya msingi na mfululizo wa dimenshi moja zote ziko katika eneo lililotengwa baada ya `OidMap::EXT_BASE`.
