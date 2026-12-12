# anydb_pg_err

PostgreSQL 19 ਦੇ ਡਾਇਗਨੋਸਟਿਕਸ, SQLSTATE ਡਾਇਰੈਕਟਰੀ, ਅਤੇ `db/pg/*` ਵਿੱਚ ਸਾਂਝੇ ਕੀਤੇ ਟਾਈਪਾਂ ਅਤੇ ਬਿਲਟ-ਇਨ ਫੰਕਸ਼ਨਾਂ ਦਾ ਮੈਟਾਡਾਟਾ।

## ਮੋਡੀਊਲ ਢਾਂਚਾ

- `pg_err`：`PgDiag` PostgreSQL ਲਾਈਨ-ਲੈਵਲ ਡਾਇਗਨੋਸਟਿਕ ਪੇਲੋਡ ਹੈ, ਜੋ ਸਾਂਝੇ `anydb_base::SqlDiag` ਦਾ ਐਲਿਆਸ ਹੈ।
- `pg_err_gen`：ਤਿਆਰ ਕੀਤੇ SQLSTATE ਸਥਿਰਾਂਕ, ਕੰਡੀਸ਼ਨ ਨਾਂ ਅਤੇ ਸੁਨੇਹਾ ਟੈਂਪਲੇਟ, ਜੋ ਬਾਹਰ `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ਅਤੇ `lookup_errmsg_sqlstate` ਉਪਲਬਧ ਕਰਦਾ ਹੈ।
- `oid`：`OidMap` `pg_type` ਦੇ OID ਅਤੇ ਐਰੇ OID ਨੂੰ ਸੰਭਾਲਦਾ ਹੈ, ਅਤੇ ਪੂਰੇ ਵਰਕਸਪੇਸ ਵਿੱਚ PostgreSQL ਟਾਈਪ ਨੰਬਰਾਂ ਦਾ ਇਕੋ ਸਰੋਤ ਹੈ।
- `pg_type`：`PgTypeMeta` ਹਰ ਟਾਈਪ ਲਈ `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ਅਤੇ `typelem` ਨੂੰ ਇਕਸਾਰ ਢੰਗ ਨਾਲ ਉਪਲਬਧ ਕਰਾਉਂਦਾ ਹੈ, ਨਾਲ ਹੀ ਐਕਸਟੈਂਸ਼ਨ ਟਾਈਪ ਨਾਂ ਦਾ ਮੈਪਿੰਗ ਅਤੇ ਟਾਈਪ ਨਾਂ ਰੈਜ਼ੋਲਿਊਸ਼ਨ ਵੀ ਦਿੰਦਾ ਹੈ।
- `builtin`：ਬਿਲਟ-ਇਨ ਫੰਕਸ਼ਨ ਨਾਂ ਦੀ ਪੂਰੀ ਸੂਚੀ, ਜੋ ਬਾਈਂਡਰ, ਡੀਪਾਰਸਰ ਅਤੇ `pg_proc` ਡਿਕਸ਼ਨਰੀ ਸਾਂਝੇ ਤੌਰ ’ਤੇ ਕਵੇਰੀ ਕਰਦੇ ਹਨ।

## ਵਿਸ਼ੇਸ਼ਤਾਵਾਂ

ਡਿਫਾਲਟ ਵਿਸ਼ੇਸ਼ਤਾਵਾਂ ਖਾਲੀ ਹਨ। `errmsg-lookup` ਕੇਵਲ ਉਦੋਂ ਚਾਲੂ ਹੁੰਦਾ ਹੈ ਜਦੋਂ ਕਿਸੇ ਟੂਲ ਜਾਂ ਟੈਸਟ ਨੂੰ SQLSTATE ਦੇ ਆਧਾਰ ’ਤੇ PostgreSQL ਸੁਨੇਹਾ ਟੈਂਪਲੇਟ ਦੀ ਉਲਟ-ਖੋਜ ਕਰਨ ਦੀ ਲੋੜ ਹੋਵੇ; ਪ੍ਰੋਡਕਸ਼ਨ ਇਮੇਜ ਵਿੱਚ ਡਿਫਾਲਟ ਤੌਰ ’ਤੇ ਇਹ ਟੇਬਲ ਸ਼ਾਮਲ ਨਹੀਂ ਹੁੰਦੀ:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## ਟਾਈਪ ਮੈਟਾਡਾਟਾ

`OidMap` ਅਤੇ `PgTypeMeta` ਨੂੰ `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ਅਤੇ `db/pg/sysview` ਸਾਂਝੇ ਤੌਰ ’ਤੇ ਵਰਤਦੇ ਹਨ। `pg_type` ਡਾਇਰੈਕਟਰੀ ਦੀਆਂ ਲਾਈਨਾਂ, ਲਾਈਨ ਵੇਰਵਿਆਂ ਦਾ `typlen`, ਅਤੇ ਲੌਜਿਕਲ ਰਿਪਲੀਕੇਸ਼ਨ ਦਾ ਐਕਸਟੈਂਸ਼ਨ ਟਾਈਪ ਐਲਾਨ—ਸਭ ਕੁਝ ਇੱਥੋਂ ਹੀ ਮੁੱਲ ਲੈਂਦਾ ਹੈ, ਤਾਂ ਜੋ ਹਰ ਪਰਤ ਆਪਣੀ ਵੱਖਰੀ ਨੰਬਰ-ਟੇਬਲ ਨਾ ਸੰਭਾਲੇ।

ਐਕਸਟੈਂਸ਼ਨ ਟਾਈਪਾਂ ਵਿੱਚ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ਅਤੇ `clob` ਸ਼ਾਮਲ ਹਨ; ਸਕੇਲਰ ਅਤੇ ਇਕ-ਅਯਾਮੀ ਐਰੇ ਦੇ OID ਸਾਰੇ `OidMap::EXT_BASE` ਤੋਂ ਬਾਅਦ ਦੇ ਰਿਜ਼ਰਵ ਕੀਤੇ ਖੇਤਰ ਵਿੱਚ ਆਉਂਦੇ ਹਨ।
