# anydb_pg_err

PostgreSQL 19 ਡਾਇਗਨੋਸਟਿਕਸ, SQLSTATE ਡਾਇਰੈਕਟਰੀ, ਅਤੇ `db/pg/*` ਅਧੀਨ ਸਾਂਝਾ ਟਾਈਪ ਅਤੇ ਬਿਲਟ-ਇਨ ਫੰਕਸ਼ਨ ਮੈਟਾਡਾਟਾ।

## ਮੋਡਿਊਲ ਢਾਂਚਾ

- `pg_err`: `PgDiag` PostgreSQL ਕਨੈਕਸ਼ਨਾਂ ਲਈ ਡਾਇਗਨੋਸਟਿਕ ਪੇਲੋਡ ਹੈ, ਜਿਸਦਾ ਐਲਿਆਸ ਸਾਂਝੇ `anydb_base::SqlDiag` ਨਾਲ ਹੈ।
- `pg_err_gen`: ਜਨਰੇਟ ਕੀਤੇ SQLSTATE ਕਾਨਸਟੈਂਟ, ਕੰਡੀਸ਼ਨ ਨਾਂ, ਅਤੇ ਸੁਨੇਹਾ ਟੈਂਪਲੇਟ; ਇਹ `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, ਅਤੇ `lookup_errmsg_sqlstate` ਨੂੰ ਉਪਲਬਧ ਕਰਵਾਉਂਦਾ ਹੈ।
- `oid`: `OidMap` `pg_type` ਤੋਂ OIDs ਅਤੇ ਐਰੇ OIDs ਕਾਇਮ ਰੱਖਦਾ ਹੈ ਅਤੇ ਪੂਰੇ ਵਰਕਸਪੇਸ ਵਿੱਚ PostgreSQL ਟਾਈਪ ਨੰਬਰਾਂ ਦਾ ਇੱਕਮਾਤਰ ਸਰੋਤ ਵਜੋਂ ਕੰਮ ਕਰਦਾ ਹੈ।
- `pg_type`: `PgTypeMeta` ਹਰ ਟਾਈਪ ਦਾ `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, ਅਤੇ `typelem` ਇੱਕਸਾਰ ਢੰਗ ਨਾਲ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ, ਨਾਲ ਹੀ ਐਕਸਟੈਂਸ਼ਨ ਟਾਈਪ ਨਾਂ ਮੈਪਿੰਗ ਅਤੇ ਟਾਈਪ-ਨਾਂ ਰੈਜ਼ੋਲਿਊਸ਼ਨ ਵੀ ਦਿੰਦਾ ਹੈ।
- `builtin`: ਬਿਲਟ-ਇਨ ਫੰਕਸ਼ਨ ਨਾਂਾਂ ਦਾ ਪੂਰਾ ਰਜਿਸਟਰੀ, ਜੋ ਬਾਈਂਡਰ, ਡੀਪਾਰਸਰ, ਅਤੇ `pg_proc` ਡਿਕਸ਼ਨਰੀ ਦੁਆਰਾ ਸਾਂਝਾ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।

## ਵਿਸ਼ੇਸ਼ਤਾਵਾਂ

ਡਿਫਾਲਟ ਤੌਰ 'ਤੇ ਕੋਈ ਵੀ ਵਿਸ਼ੇਸ਼ਤਾ ਚਾਲੂ ਨਹੀਂ ਹੁੰਦੀ। `errmsg-lookup` ਕੇਵਲ ਉਦੋਂ ਚਾਲੂ ਹੁੰਦਾ ਹੈ ਜਦੋਂ ਕਿਸੇ ਟੂਲ ਜਾਂ ਟੈਸਟ ਨੂੰ SQLSTATE ਦੇ ਆਧਾਰ 'ਤੇ PostgreSQL ਸੁਨੇਹਾ ਟੈਂਪਲੇਟਾਂ ਦੀ ਉਲਟ-ਖੋਜ ਕਰਨ ਦੀ ਲੋੜ ਹੋਵੇ; ਪ੍ਰੋਡਕਸ਼ਨ ਇਮੇਜ਼ਾਂ ਵਿੱਚ ਡਿਫਾਲਟ ਤੌਰ 'ਤੇ ਇਹ ਟੇਬਲ ਸ਼ਾਮਲ ਨਹੀਂ ਹੁੰਦੀ:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## ਟਾਈਪ ਮੈਟਾਡਾਟਾ

`OidMap` ਅਤੇ `PgTypeMeta` ਨੂੰ `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, ਅਤੇ `db/pg/sysview` ਦੁਆਰਾ ਸਾਂਝਾ ਕੀਤਾ ਜਾਂਦਾ ਹੈ। `pg_type` ਡਾਇਰੈਕਟਰੀ ਦੀਆਂ ਰੋਅਾਂ ਅਤੇ ਰੋਅ ਵੇਰਵਿਆਂ ਵਿੱਚ `typlen` ਮੁੱਲ, ਨਾਲ ਹੀ ਲੌਜੀਕਲ ਰਿਪਲੀਕੇਸ਼ਨ ਲਈ ਐਕਸਟੈਂਸ਼ਨ ਟਾਈਪ ਐਲਾਨ, ਸਾਰੇ ਇੱਥੋਂ ਲਏ ਜਾਂਦੇ ਹਨ ਤਾਂ ਜੋ ਹਰ ਲੇਅਰ ਨੂੰ ਆਪਣੀ ਨੰਬਰਕ ਟੇਬਲ ਕਾਇਮ ਨਾ ਰੱਖਣੀ ਪਵੇ।

ਐਕਸਟੈਂਸ਼ਨ ਟਾਈਪਾਂ ਵਿੱਚ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, ਅਤੇ `clob` ਸ਼ਾਮਲ ਹਨ। ਸਕੇਲਰਾਂ ਅਤੇ ਇੱਕ-ਅਯਾਮੀ ਐਰੇ ਦੋਵਾਂ ਦੇ OIDs, `OidMap::EXT_BASE` ਤੋਂ ਬਾਅਦ ਰਾਖਵੇਂ ਰੇਂਜ ਵਿੱਚ ਆਉਂਦੇ ਹਨ।
