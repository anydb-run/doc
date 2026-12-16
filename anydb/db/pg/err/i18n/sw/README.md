# anydb_pg_err

Utambuzi wa PostgreSQL 19, saraka ya SQLSTATE, na metadeta ya pamoja ya aina na vitendaji vilivyojengewa ndani chini ya `db/pg/*`.

## Muundo wa moduli

- `pg_err`: `PgDiag` ni mhimili wa taarifa za utambuzi kwa viungio vya PostgreSQL, unatambulishwa kama `anydb_base::SqlDiag` ya pamoja.
- `pg_err_gen`: Vigezo vya SQLSTATE vilivyozalishwa, majina ya hali, na mifano ya ujumbe; inatoa `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, na `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` hudumisha OIDs na OIDs za mizunguko kutoka `pg_type`, ikiwazi kama chanzo kimoja cha nambari za aina za PostgreSQL katika eneo lote la kazi.
- `pg_type`: `PgTypeMeta` hutoa kwa usawa `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, na `typelem` za kila aina, huku ikitoa pia uhamishaji wa majina ya aina za kiendelezi na kutatua majina ya aina.
- `builtin`: Orodha kamili ya majina ya vitendaji vilivyojengewa ndani, inayoshirikiwa na mtanganyiko, msalishi, na kamusi ya `pg_proc`.

## Sifa

Hakuna sifa zinazowashwa kwa chaguo-msingi. `errmsg-lookup` huwashwa tu ikiwa zana au jaribio linahitaji kutafuta nyuma mifano ya ujumbe wa PostgreSQL kwa SQLSTATE; picha za uzalishaji hazibebii jedwali hili kwa chaguo-msingi:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadeta ya aina

`OidMap` na `PgTypeMeta` zinashirikiwa na `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, na `db/pg/sysview`. Thamani za `typlen` katika safu za saraka ya `pg_type` na maelezo ya safu, pamoja na matangazo ya aina za kiendelezi kwa uhamishaji wa kimantiki, zote hutolewa kutoka hapa ili kuepuka kila tabaka kudumisha jedwali lake la nambari.

Aina za kiendelezi zinahusisha `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, na `clob`. OIDs za aina za msingi na mizunguko ya dimenshi moja zote ziko ndani ya masafa yaliyohifadhiwa baada ya `OidMap::EXT_BASE`.
