# anydb_pg_err

PostgreSQL 19 utambuzi, orodha ya SQLSTATE, pamoja na metadeta ya aina na vitendaji vilivyoundwa tayari vinavyoshirikiwa katika `db/pg/*`.

## Muundo wa moduli

- `pg_err`：`PgDiag` ni mzigo wa utambuzi wa mstari wa PostgreSQL, na ni jina jingine la `anydb_base::SqlDiag` inayoshirikiwa.
- `pg_err_gen`：Huzalisha vigezo vya SQLSTATE, majina ya hali na kiolezo cha ujumbe; hufichua `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` na `lookup_errmsg_sqlstate`.
- `oid`：`OidMap` hudumisha OID za `pg_type` na OID za mizunguko, na ndiyo chanzo pekee cha nambari za aina za PostgreSQL katika eneo lote la kazi.
- `pg_type`：`PgTypeMeta` hutoa kwa kila aina `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` na `typelem` kwa namna ya muungano; pia hutoa uunganishaji wa majina ya aina za upanuzi na utatuzi wa majina ya aina.
- `builtin`：Orodha kamili ya majina ya vitendaji vilivyoundwa tayari, inayotumika na kiunganishi, kitendaji cha kutafsiri tena na kamusi ya `pg_proc`.

## Sifa

Chaguo-msingi ni tupu. `errmsg-lookup` huwekwa kweni tu zana au majaribio yanapohitaji kutafuta kiolezo cha ujumbe wa PostgreSQL kwa kutumia SQLSTATE; picha za uzalishaji kwa kawaida hazijazwa na orodha hii：

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadeta ya aina

`OidMap` na `PgTypeMeta` hutumiwa kwa pamoja na `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` na `db/pg/sysview`. Mistari ya orodha ya `pg_type`, `typlen` katika maelezo ya mistari, na matangazo ya aina za upanuzi ya uigaji wa kimantiki yote huchukuliwa kutoka hapa, ili kuepuka kila tabaka kudumisha orodha yake ya nambari.

Aina za upanuzi hujumuisha `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` na `clob`; OID za vigezo na mizunguko ya pande moja zote ziko katika eneo lililotengwa baada ya `OidMap::EXT_BASE`.
