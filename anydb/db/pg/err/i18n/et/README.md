# anydb_pg_err

PostgreSQL 19 diagnostika, SQLSTATE kataloog ning jagatud tüüpide ja sisseehitatud funktsioonide metaandmed asukohas `db/pg/*`.

## Mooduli struktuur

- `pg_err`: `PgDiag` on PostgreSQLi ühenduste diagnostikapakk, millele on määratud alias jagatud `anydb_base::SqlDiag`.
- `pg_err_gen`: genereeritud SQLSTATE konstandid, tingimuste nimed ja sõnumimallid; pakub väljundina `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ja `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` haldab `pg_type` andmest pärit OID-e ja massiivi OID-e, olles PostgreSQLi tüübinumbrite ainsaks allikaks kogu tööruumis.
- `pg_type`: `PgTypeMeta` pakub ühtselt iga tüübi `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ja `typelem` ning lisaks laiendustüüpide nimede vastavusi ja tüübinimede lahendamist.
- `builtin`: sisseehitatud funktsioonide nimede täielik registratuur, mida jagavad siduja, deparser ja `pg_proc` sõnastik.

## Omadused

Standardseadistusega pole ükski omadus lubatud. `errmsg-lookup` aktiveeritakse ainult siis, kui tööriist või test peab PostgreSQLi sõnumimalle SQLSTATE järgi tagasi otsima; tootmisversioonid ei sisalda seda tabelit standardseadistusega:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tüüpide metaandmed

`OidMap` ja `PgTypeMeta` on ühised moodulitele `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ja `db/pg/sysview`. `pg_type` kataloogi ridade ja ridade kirjelduste `typlen` väärtused, samuti loogilise replikatsiooni laiendustüüpide teadaanded, pärinevad kõik siit, et iga kiht ei peaks haldama oma arvulist tabelit.

Laiendustüübid hõlmavad `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ja `clob`. Nii skalarite kui ka ühemõõtmeliste massiivide OID-id asuvad broneeritud vahemikus, mis järgneb `OidMap::EXT_BASE`-le.
