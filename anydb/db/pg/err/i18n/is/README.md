# anydb_pg_err

PostgreSQL 19-greiningar, SQLSTATE-skráin og sameiginlegar upplýsingar um gerðir og innbyggð föll undir `db/pg/*`.

## Gerð eininga

- `pg_err`: `PgDiag` er greiningargögnin fyrir PostgreSQL-tengingar, hliðsett við sameiginlega `anydb_base::SqlDiag`.
- `pg_err_gen`: Myndaðir SQLSTATE-fastar, skilyrðisheiti og skilaboðasniðmát; veitir aðgang að `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` og `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` heldur utan um OID-nummerin og fylkja-OID-nummerin úr `pg_type` og er eini heimildin fyrir PostgreSQL-gerðarnúmer í öllu vinnslusvæðinu.
- `pg_type`: `PgTypeMeta` veitir samræmt upplýsingar um `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` og `typelem` fyrir hverja gerð, auk þess að bjóða upp á vörpun heita viðbótargerða og leysingu gerðarheita.
- `builtin`: Fullkomin skrá yfir nöfn innbyggðra falla, sameiginleg bindara, útpakka og `pg_proc`-orðabókinni.

## Eiginleikar

Ekkert eiginleiki er virkt sjálfgefið. `errmsg-lookup` er aðeins virkt þegar verkfæri eða próf þarf að leita PostgreSQL-skilaboðasniðmátum aftur á bak út frá SQLSTATE; framleiðsluútgáfur innihalda þessa töflu ekki sjálfgefið:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Gerðarupplýsingar

`OidMap` og `PgTypeMeta` eru sameiginleg `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` og `db/pg/sysview`. Gildin fyrir `typlen` í möppuröðum og lýsingum raða í `pg_type`, sem og tilkynningar um viðbótargerðir fyrir rökfræðilega endursögn, eru öll sótt hingað til að koma í veg fyrir að hvert lag haldi sínu eigin töluflýti.

Viðbótargerðirnar ná yfir `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob`. OID-nummerin fyrir bæði einföld gildi og einda-fylki falla innan þess varðgefa bils sem er eftir `OidMap::EXT_BASE`.
