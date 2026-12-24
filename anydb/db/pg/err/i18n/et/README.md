# anydb_pg_err

PostgreSQL 19 diagnostikateave, SQLSTATE kataloog ning `db/pg/*` all asuvate jagatud tüüpide ja sisseehitatud funktsioonide metaandmed.

## Mooduli struktuur

- `pg_err`: `PgDiag` on PostgreSQL'i ühenduse diagnostikakoormus, mille alias on jagatud `anydb_base::SqlDiag`.
- `pg_err_gen`: genereeritud SQLSTATE konstandid, tingimuste nimetused ja sõnumimallid; pakub `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ja `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` haldab `pg_type`-st pärit OID-e ja massiivide OID-e, olles kogu tööruumi PostgreSQL'i tüübinumbrite ainus allikas.
- `pg_type`: `PgTypeMeta` pakub ühtselt iga tüübi kohta `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ja `typelem`, samuti laiendustüüpide nimede kaardistust ja tüübinimede lahendamist.
- `builtin`: sisseehitatud funktsioonide nimede täielik registerruud, mida jagavad siduja, taganalüüsija ja `pg_proc` sõnastik.

## Funktsioonid

Vaikimisi pole ükski funktsioon lubatud. `errmsg-lookup` aktiveeritakse ainult siis, kui tööriist või test vajab SQLSTATE põhjal PostgreSQL'i sõnumimallide tagasivahendit; tootmiskomplektid ei sisalda seda tabelit vaikimisi:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tüüpide metaandmed

`OidMap` ja `PgTypeMeta` on jagatud moodulite `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ja `db/pg/sysview` vahel. `pg_type` kataloogiridade ja ridade kirjelduste `typlen` väärtused ning loogilise kopeerimise laiendustüüpide deklaratsioonid pärinevad kõik siit, et vältida arvutabelite haldamist igas kihis eraldi.

Laiendustüübid hõlmavad `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ja `clob`. Nii skalaaride kui ka ühemõõtmeliste massiivide OID-d asuvad reservatsioonivahemikus pärast `OidMap::EXT_BASE`.
