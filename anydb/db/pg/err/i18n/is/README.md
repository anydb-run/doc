# anydb_pg_err

PostgreSQL 19 greiningarupplýsingar, SQLSTATE-skrá, ásamt deildum tegundategundagögnum og innbyggðum fallagögnum í `db/pg/*`.

## Gerð eininga

- `pg_err`: `PgDiag` er greiningarhlaða PostgreSQL-tengingar, einnig tilkallað deildri `anydb_base::SqlDiag`.
- `pg_err_gen`: myndaðir SQLSTATE-fastar, skilyrðisheiti og skilaboðamynstur; veitir `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` og `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` heldur utan um OID og fylki-OID frá `pg_type` og er eini heimildin fyrir PostgreSQL-teganúmer í öllu vinnusvæðinu.
- `pg_type`: `PgTypeMeta` veitir samræmdar upplýsingar um `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` og `typelem` fyrir hverja tegund, auk vörpunar á útvíkluð tegundarnöfn og greiningar á tegundarnöfnum.
- `builtin`: fullskrá yfir nöfn innbyggðra falla, sem bindill, andgreinir og `pg_proc`-orðabók deila.

## Virkni

Sjálfgefið er engin virkni virkjuð. `errmsg-lookup` er aðeins virkjuð þegar verkfæri eða prófanir þurfa að finna PostgreSQL-skilaboðamynstur aftur á bak út frá SQLSTATE; framleiðsluútgáfur innihalda þessa töflu ekki sjálfgefið:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Gerðarupplýsingar

`OidMap` og `PgTypeMeta` eru deild af `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` og `db/pg/sysview`. Gildi `typlen` í `pg_type`-skrá og lýsingum raða, auk lýsinga útvíklaðra tegunda í rógla afritun, koma öll hingað til að koma í veg fyrir að hvert lag haldi eigin töluskrá.

Útvíkluðar tegundir eru `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob`. OID fyrir stakgildi og einföld fylki liggja öll í forvarðaðu sviði eftir `OidMap::EXT_BASE`.
