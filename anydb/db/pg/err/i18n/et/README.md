# anydb_pg_err

PostgreSQL 19 diagnostika, SQLSTATE kataloog ning `db/pg/*` jagatud tüüpide ja sisseehitatud funktsioonide metaandmed.

## Moodulite struktuur

- `pg_err`: `PgDiag` on PostgreSQL'i diagnostikapakk, mis on jagatud `anydb_base::SqlDiag` alias.
- `pg_err_gen`: genereerib SQLSTATE konstandid, tingimuste nimetused ja sõnumimallid ning avaldab `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ja `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` haldab `pg_type` OID-sid ja massiivide OID-sid ning on kogu tööruumi ainus PostgreSQL'i tüübinumbrite allikas.
- `pg_type`: `PgTypeMeta` esitab ühtselt iga tüübi `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ja `typelem`, samuti pakub laiendustüüpide nimede kaardistamist ja tüübinimede lahendamist.
- `builtin`: sisseehitatud funktsioonide täielik nimistu, mida siduja, taganalüüsija ja `pg_proc` sõnastik ühiselt päringuteks kasutavad.

## Omadused

Vaikimisi omadused on tühjad. `errmsg-lookup` aktiveeritakse ainult siis, kui tööriist või test vajab PostgreSQL'i sõnumimallide tagasipäringut SQLSTATE järgi; tootmisversioonid ei sisalda seda tabelit vaikimisi:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tüüpide metaandmed

`OidMap` ja `PgTypeMeta` on jagatud `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ja `db/pg/sysview` vahel. `pg_type` kataloogi read, readeskriptsioonide `typlen` ning loogilise kopeerimise laiendustüüpide deklaratsioonid võtavad kõik väärtused sealt, vältimaks iga kihi eraldi numbrilise tabeli haldamist.

Laiendustüübid hõlmavad `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ja `clob`; nii skalarite kui ka ühemõõtmeliste massiivide OID-d paiknevad `OidMap::EXT_BASE` järgses reservatsioonivahemikus.
