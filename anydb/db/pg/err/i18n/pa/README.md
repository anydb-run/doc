# anydb_pg_err

PostgreSQL 19 ਦੀ ਡਾਇਗਨੋਸਟਿਕ ਜਾਣਕਾਰੀ, SQLSTATE ਡਾਇਰੈਕਟਰੀ, ਅਤੇ `db/pg/*` ਅਧੀਨ ਸਾਂਝੇ ਟਾਈਪਾਂ ਤੇ ਅੰਦਰੂਨੀ ਫੰਕਸ਼ਨਾਂ ਦਾ ਮੈਟਾਡਾਟਾ।

## ਮੋਡਿਊਲ ਢਾਂਚਾ

- `pg_err`：`PgDiag` PostgreSQL ਕਨੈਕਸ਼ਨ ਦਾ ਡਾਇਗਨੋਸਟਿਕ ਪੇਲੋਡ ਹੈ, ਜਿਸਦਾ ਐਲੀਅਸ ਸਾਂਝਾ `anydb_base::SqlDiag` ਹੈ।
- `pg_err_gen`：ਤਿਆਰ ਕੀਤੇ SQLSTATE ਕਾਨਸਟੈਂਟ, ਕੰਡੀਸ਼ਨ ਨਾਂ ਅਤੇ ਸੁਨੇਹਾ ਟੈਂਪਲੇਟ; ਇਹ `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ਅਤੇ `lookup_errmsg_sqlstate` ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।
- `oid`：`OidMap` `pg_type` ਤੋਂ ਪ੍ਰਾਪਤ OID ਅਤੇ ਐਰੇ OID ਕਾਇਮ ਰੱਖਦਾ ਹੈ, ਸਾਰੇ ਵਰਕਸਪੇਸ ਵਿੱਚ PostgreSQL ਟਾਈਪ ਨੰਬਰਾਂ ਦਾ ਇਕੱਲਾ ਸਰੋਤ।
- `pg_type`：`PgTypeMeta` ਹਰ ਟਾਈਪ ਲਈ `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ਅਤੇ `typelem` ਇਕਸਾਰ ਤੌਰ ’ਤੇ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ, ਨਾਲ ਹੀ ਵਿਸਤਾਰਿਤ ਟਾਈਪ ਨਾਂ ਮੈਪਿੰਗ ਅਤੇ ਟਾਈਪ ਨਾਂ ਰੈਜ਼ੋਲਿਊਸ਼ਨ ਵੀ।
- `builtin`：ਅੰਦਰੂਨੀ ਫੰਕਸ਼ਨ ਨਾਂਾਂ ਦੀ ਪੂਰੀ ਰਜਿਸਟਰੀ, ਜਿਸਨੂੰ ਬਾਈਂਡਰ, ਡੀਪਾਰਸਰ ਅਤੇ `pg_proc` ਡਿਕਸ਼ਨਰੀ ਸਾਂਝੀ ਵਰਤਦੇ ਹਨ।

## ਫੀਚਰ

ਡਿਫਾਲਟ ਤੌਰ ’ਤੇ ਕੋਈ ਫੀਚਰ ਚਾਲੂ ਨਹੀਂ। `errmsg-lookup` ਕੇਵਲ ਉਦੋਂ ਚਾਲੂ ਹੁੰਦਾ ਹੈ ਜਦੋਂ ਟੂਲ ਜਾਂ ਟੈਸਟ ਨੂੰ SQLSTATE ਰਾਹੀਂ PostgreSQL ਸੁਨੇਹਾ ਟੈਂਪਲੇਟਾਂ ਦੀ ਉਲਟ ਖੋਜ ਕਰਨੀ ਪਵੇ; ਪ੍ਰੋਡਕਸ਼ਨ ਇਮੇਜ ਵਿੱਚ ਡਿਫਾਲਟ ਤੌਰ ’ਤੇ ਇਹ ਟੇਬਲ ਨਹੀਂ ਹੁੰਦੀ:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## ਟਾਈਪ ਮੈਟਾਡਾਟਾ

`OidMap` ਅਤੇ `PgTypeMeta` ਨੂੰ `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ਅਤੇ `db/pg/sysview` ਸਾਂਝੀ ਵਰਤਦੇ ਹਨ। `pg_type` ਡਾਇਰੈਕਟਰੀ ਦੀਆਂ ਲਾਈਨਾਂ ਅਤੇ ਲਾਈਨ ਵੇਰਵਿਆਂ ਵਿੱਚ `typlen` ਮੁੱਲ, ਨਾਲ ਹੀ ਲੌਜਿਕਲ ਰਿਪਲੀਕੇਸ਼ਨ ਲਈ ਵਿਸਤਾਰਿਤ ਟਾਈਪ ਡਿਕਲੇਰੇਸ਼ਨ, ਸਾਰੇ ਇੱਥੋਂ ਹੀ ਲਏ ਜਾਂਦੇ ਹਨ, ਤਾਂ ਜੋ ਹਰ ਪਰਤ ਵੱਖਰੀ ਤੌਰ ’ਤੇ ਨੰਬਰਿਕ ਟੇਬਲ ਨਾ ਰੱਖੇ।

ਵਿਸਤਾਰਿਤ ਟਾਈਪਾਂ ਵਿੱਚ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ਅਤੇ `clob` ਸ਼ਾਮਲ ਹਨ। ਸਕੇਲਰ ਅਤੇ ਇਕ-ਅਯਾਮੀ ਐਰੇ ਦੇ OID ਦੋਵੇਂ `OidMap::EXT_BASE` ਤੋਂ ਬਾਅਦ ਦੇ ਰਿਜ਼ਰਵਡ ਰੇਂਜ ਵਿੱਚ ਹਨ।
