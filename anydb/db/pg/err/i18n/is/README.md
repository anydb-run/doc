# anydb_pg_err

PostgreSQL 19 greiningar, SQLSTATE-skráar, sem og samnýttar metagögn um gerðir og innbyggð föll í `db/pg/*`.

## Einingaruppbygging

- `pg_err`: `PgDiag` er greiningarhluti PostgreSQL-línunnar og er samheiti fyrir samnýtta `anydb_base::SqlDiag`.
- `pg_err_gen`: Myndar SQLSTATE-fastana, skilyrðisheiti og skilaboðamynstur; veitir aðgang að `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` og `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` heldur utan um OID og fylkja-OID úr `pg_type` og er eina uppspretta PostgreSQL-gerðarnúmera í öllu vinnusvæðinu.
- `pg_type`: `PgTypeMeta` veitir samræmd gögn um `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` og `typelem` fyrir hverja gerð, auk vörpunar á útvíkluð gerðarnöfn og greiningar gerðarnafna.
- `builtin`: Heildarlisti yfir nöfn innbyggðra falla, sem bindillinn, endurgreinarinn og `pg_proc`-orðabókin nota sameiginlega.

## Eiginleikar

Sjálfgefnir eiginleikar eru engir. `errmsg-lookup` er aðeins virkjað þegar verkfæri eða prófanir þurfa að leita PostgreSQL-skilaboðamynstri út frá SQLSTATE; framleiðsluútgáfur innihalda þessa töflu ekki sjálfgefið:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metagögn um gerðir

`OidMap` og `PgTypeMeta` eru samnýtt af `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` og `db/pg/sysview`. Gildi úr `pg_type`-skrárreglum, `typlen` í lýsingum reglna og tilkynningar um útvíklaðar gerðir í rökfræðilegri afritun eru öll tekin þaðan til að koma í veg fyrir að hvert lag haldi eigin töflu yfir töluleg gildi.

Útvíklaðar gerðir ná yfir `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob`. OID fyrir stakgildi og einsvíð fylki falla öll innan varðgefsins á eftir `OidMap::EXT_BASE`.
