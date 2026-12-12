# anydb_base

anydb ਦੇ ਸਾਰੇ ਪਰਤਾਂ ਲਈ ਸਾਂਝੇ ਬੁਨਿਆਦੀ ਟਾਈਪ: ਟੈਨੈਂਟ ਅਤੇ ਆਬਜੈਕਟ ਆਈਡੈਂਟੀਫਾਇਰ, ਪ੍ਰਾਈਵਲੇਜੀ ਬਿੱਟ, ਕੀ-ਰੇਂਜ, ਵਰਜ਼ਨ ਸਟੈਂਪ, PostgreSQL ਨੰਬਰਿਕ, ਜ਼ੀਰੋ-ਕਾਪੀ `Datum`, ਕਾਲਮ-ਆਧਾਰਿਤ ਮਾਈਕਰੋ-ਬੈਚ ਅਤੇ ਇਕਸਾਰ ਐਰਰ।

ਇਹ ਸਿਰਫ਼ `anydb_int` ਉੱਤੇ ਨਿਰਭਰ ਹੈ, ਕੋਈ IO ਨਹੀਂ ਕਰਦਾ। ਉੱਪਰਲੇ ਪਰਤ ਇਸ ਦੀ ਵਰਤੋਂ ਟੈਨੈਂਟ ਆਈਸੋਲੇਸ਼ਨ, ਕੀ-ਸਪੇਸ ਬਾਊਂਡਰੀ, ਰਨਟਾਈਮ ਟਾਈਪ ਅਤੇ ਫੇਲਯੂਰ ਸੈਮਾਂਟਿਕਸ ਦਾ ਵਰਣਨ ਕਰਨ ਲਈ ਕਰਦੇ ਹਨ।

`OwnedDatum`, `SqlDecimal` ਅਤੇ ਟਾਈਮਸਟੈਂਪ ਟਾਈਪ ਇੱਕੋ ਸਮੇਂ SQL ਇੰਜਣ, `core/tuple` ਰੋ ਐਨਕੋਡਿੰਗ ਅਤੇ `kv/tikv` ਡੀਕੋਡਿੰਗ ਪਾਥ ਦੁਆਰਾ ਵਰਤੇ ਜਾਂਦੇ ਹਨ, ਇਸ ਲਈ ਉੱਚ ਸਟੀਕਤਾ ਦਸ਼ਮਲਵ ਅਤੇ ਸਮਾਂ-ਨਿਰਭਰਤਾਵਾਂ ਨੂੰ crate ਪੱਧਰ ਉੱਤੇ ਸਾਂਝਾ ਰੱਖਿਆ ਜਾਂਦਾ ਹੈ, SQL ਡਾਇਲੈਕਟ ਅਨੁਸਾਰ ਫੀਚਰ ਨਹੀਂ ਵੰਡੇ ਜਾਂਦੇ।

## ਵਰਤੋਂ

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // 0 ਨੰਬਰ ਟੈਨੈਂਟ ਸਿਸਟਮ ਕੈਟਲੋਗ ਲਈ ਰਿਜ਼ਰਵ ਹੈ; ਬਿਜ਼ਨਸ ਟੈਨੈਂਟ ਲਾਜ਼ਮੀ ਤੌਰ 'ਤੇ ਗੈਰ-ਸਿਫ਼ਰ ਹੋਣਾ ਚਾਹੀਦਾ ਹੈ।
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // ਅਰਧ-ਖੁੱਲ੍ਹੀ ਰੇਂਜ [prefix, strinc(prefix)); ਪੂਰੀ 0xFF ਪ੍ਰੀਫਿਕਸ ਕੀ-ਸਪੇਸ ਦੇ ਅੰਤ ਤੱਕ ਫੈਲਦੀ ਹੈ।
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric NaN ਅਤੇ ਧਨਾਤਮਕ/ਰਿਣਾਤਮਕ ਅਨੰਤ ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ।
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // ਕਾਲਮ-ਆਧਾਰਿਤ ਮਾਈਕਰੋ-ਬੈਚ ਫਿਕਸਡ-ਵਿਡਥ ਕਾਲਮ ਸੰਭਾਲਦੇ ਹਨ ਅਤੇ ਖਾਲੀ ਮੁੱਲਾਂ ਲਈ ਵੱਖਰੀ ਬਿੱਟਮੈਪ ਵਰਤਦੇ ਹਨ।
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## ਇੰਟਰਫੇਸ

### ਆਈਡੈਂਟਿਟੀ ਅਤੇ ਪ੍ਰਾਈਵਲੇਜੀ

- `TenantId`: `u64` ਟੈਨੈਂਟ ਆਈਡੈਂਟੀਫਾਇਰ, `SYS` ਦਾ ਮੁੱਲ 0 ਹੈ ਅਤੇ ਸਿਸਟਮ ਕੈਟਲੋਗ ਲਈ ਰਿਜ਼ਰਵ ਹੈ; `check_user` ਸਿਸਟਮ ਟੈਨੈਂਟ ਨੂੰ ਰੱਦ ਕਰਦਾ ਹੈ।
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: ਚਾਰ ਪੱਧਰਾਂ ਦਾ ਨੇਮਸਪੇਸ ਅਤੇ ਕੈਟਲੋਗ ਆਬਜੈਕਟ ਆਈਡੈਂਟੀਫਾਇਰ (`ScopeId` Mode A ਸਾਂਝੇ ਟੈਮਪਲੇਟ ਪ੍ਰੀਲੂਡ ਆਈਸੋਲੇਸ਼ਨ ਲਈ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ, `ColId` ਨੂੰ Fory Tag ID ਵਜੋਂ ਵੀ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ)।
- `RoleScope`: ਰੋਲ ਪ੍ਰਸ਼ਾਸਨੀਕੀ ਵਿਆਪਕਤਾ, `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`, ਪੂਰੇ ਰਿਪੋਜ਼ਿਟਰੀ ਵਿੱਚ ਇਕੋ ਪਰਿਭਾਸ਼ਾ, `to_u8` / `from_u8` ਮੈਟਾਡਾਟਾ ਐਨਕੋਡ/ਡੀਕੋਡ ਲਈ।
- `StorageEpoch`: ਸਟੋਰੇਜ ਪੀੜ੍ਹੀ, `advance` ਨੂੰ O(1) ਟ੍ਰੰਕੇਟ ਅਤੇ ਪੁਰਾਣੇ ਟਾਸਕਾਂ ਦੀ ਆਈਸੋਲੇਸ਼ਨ ਲਈ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ।
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN` ਪ੍ਰਾਈਵਲੇਜੀ ਬਿੱਟ, ਬਿੱਟ-ਆਪ੍ਰੇਸ਼ਨ ਅਤੇ `ALL` ਕੰਬੀਨੇਸ਼ਨ ਦਾ ਸਮਰਥਨ।

### ਸਟੋਰੇਜ ਤਹਿ

- `StorageTier`: `Hot`, `Hybrid`, `Cold`, ਹਾਟ ਪਾਥ ਲਈ ਡਿਫੌਲਟ `Hot`।
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`।
- `TierPolicy`: `Copy` ਦੀ ਤਹਿ ਅਤੇ ਲਿਖਾਈ ਨੀਤੀ, `HOT_ONLY` ਜ਼ੀਰੋ-ਓਵਰਹੈਡ ਡਿਫੌਲਟ ਮੁੱਲ ਹੈ, `is_hot_only` ਅਤੇ `allows_write` `const fn` ਹਨ; `Cold` ਜਾਂ `ReadOnly` ਦੋਵੇਂ ਲਿਖਾਈ ਨੂੰ ਰੱਦ ਕਰਦੇ ਹਨ।

### ਕੀ-ਰੇਂਜ

- `KeyBound`: `Unbounded`, `Included`, `Excluded` ਤਿੰਨ ਕਿਸਮਾਂ ਦੇ ਅੰਤ-ਬਿੰਦੂ।
- `KeyRange`: ਅਰਧ-ਖੁੱਲ੍ਹੀ ਰੇਂਜ `[begin, end)`, `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ਅਤੇ `fingerprint` ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।
- `strinc`: ਪ੍ਰੀਫਿਕਸ ਦਾ ਤੁਰੰਤ ਅਗਲਾ; ਖਾਲੀ ਪ੍ਰੀਫਿਕਸ ਜਾਂ ਪੂਰੀ `0xFF` ਪ੍ਰੀਫਿਕਸ `None` ਵਾਪਸ ਕਰਦੀ ਹੈ।

### ਵਰਜ਼ਨ ਅਤੇ ਕੀ-ਸਪੇਸ

- `Tso`: TiKV PD ਦੁਆਰਾ ਵੰਡਿਆ 64-ਬਿੱਟ ਮੋਨੋਟੋਨਿਕ Timestamp Oracle (ਉੱਚੇ 46 ਬਿੱਟ ਭੌਤਿਕ ਮਿਲੀਸਕਿੰਟ + ਹੇਠਲੇ 18 ਬਿੱਟ ਲੌਜਿਕਲ ਕਾਊਂਟਰ), `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।
- `KeyspaceId`: TiKV API v2 ਦੇ 24-bit ਕਲਸਟਰ keyspace ID ਦੀ ਜਾਂਚ (ਅਧਿਕਤਮ `MAX_KEYSPACE_ID = 0x00FF_FFFF`), `api_v2_prefix` 4 ਬਾਈਟ `[b'x', b2, b1, b0]` ਆਉਟਪੁੱਟ ਕਰਦਾ ਹੈ; `api_v2_upper_bound` ਐਕਸਕਲੂਸਿਵ ਉੱਪਰੀ ਹੱਦ ਦਿੰਦਾ ਹੈ, ਅੰਤਿਮ keyspace ਲਈ `[b'y']` ਵਾਪਸ ਕਰਦਾ ਹੈ ਤਾਂ ਜੋ TiKV ਦੇ ਗੈਰ-ਖਾਲੀ `end_key` ਨਿਯਮ ਨਾਲ ਮੇਲ ਖਾ ਸਕੇ।
- `KeyPrefix`: ਇੰਲਾਈਨ ਸਟੈਕ ਸਟੋਰੇਜ ਦਾ ਭੌਤਿਕ ਕੀ ਪ੍ਰੀਫਿਕਸ (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ਅਤੇ `range` ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।
- `RootScope`: TiKV ਕਲਸਟਰ-ਪੱਧਰੀ ਰੂਟ ਆਈਸੋਲੇਸ਼ਨ ਡੋਮੇਨ, `Default` (`"anydb"`), `Named` (`named` ਨਾਲ ਬਣਾਇਆ ਜਾਂਚ ਕੀਤੀ ਜਾਂਦੀ ਹੈ ਕਿ ਨਾਮ ਗੈਰ-ਖਾਲੀ ਹੋਵੇ ਅਤੇ `'/'` ਨਾ ਹੋਵੇ) ਅਤੇ `Id(KeyspaceId)` ਸ਼ਾਮਲ ਹੈ।

### ਨੰਬਰਿਕ ਅਤੇ ਟਾਈਪ

- `PgNumeric`: ਸੀਮਿਤ ਦਸ਼ਮਲਵ ਨਾਲ `NaN`, `Infinity`, `-Infinity`, ਕ੍ਰਮ-ਸਥਾਪਨ PostgreSQL ਦੇ ਅਨੁਸਾਰ; ਪਾਰਸਿੰਗ, ਫਾਰਮੈਟਿੰਗ ਅਤੇ ਹਾਫ਼-ਫ੍ਰਮ-ਜ਼ੀਰੋ ਰਾਊਂਡਿੰਗ ਦਾ ਸਮਰਥਨ।
- `SqlType`: PostgreSQL 19 ਬਿਲਟ-ਇਨ ਟਾਈਪ, ਅਸਾਈਨਡ ਅਤੇ ਉੱਚ-ਵਿਡਥ ਵਿਸਤਾਰਿਤ ਟਾਈਪ (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), ਅਤੇ MariaDB ਤੇ Oracle ਦੇ `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` ਦੋ-ਦਿਸ਼ਾ ਮੈਪਿੰਗ, ਵਿਸਤਾਰਿਤ ਟਾਈਪਾਂ ਲਈ ਐਰੇਈ OID ਦੀਆਂ ਸਿੱਧੀ ਅਤੇ ਉਲਟ ਮੈਪਿੰਗਾਂ ਵੀ।
- `OidMap`: PostgreSQL ਨੇਟਿਵ OID ਅਤੇ ਸਥਿਰ ਵਿਸਤਾਰਿਤ ਰੇਂਜ `EXT_BASE`।

### ਡਾਟਾ ਮਾਡਲ

- `Datum<'a>`: ਟੈਕਸਟ, ਬਾਈਟ-ਸਟ੍ਰਿੰਗ ਅਤੇ ਨੰਬਰਿਕ ਬੋਰੋ ਕਰਦਾ ਹੈ, ਜ਼ੀਰੋ-ਕਾਪੀ ਡੀਕੋਡਿੰਗ; ਇਲਾਵਾ `Date` (Unix ਯੁੱਗ ਦੇ ਦਿਨ), `Time` / `TimeTz` (ਮਾਈਕਰੋਸਕਿੰਟ), `Interval`, `Vector`, `Oid` ਅਤੇ `Jsonb`।
- `OwnedDatum`: ਟੈਕਸਟ, ਬਾਈਟ-ਸਟ੍ਰਿੰਗ ਅਤੇ ਵੈਕਟਰ ਦਾ ਮਾਲਕ, ਇਸ ਨੂੰ ਮੁੜ `Datum` ਵਜੋਂ ਬੋਰੋ ਕੀਤਾ ਜਾ ਸਕਦਾ ਹੈ।
- `PgInterval`: PostgreSQL `interval` ਦਾ ਮਹੀਨਾ-ਦਿਨ-ਮਾਈਕਰੋਸਕਿੰਟ ਤਿੰਨ-ਭਾਗੀ ਨਿਰੂਪਣ, ਮਹੀਨਾ ਅਤੇ ਦਿਨ ਕੈਲੰਡਰ ਮਾਤਰਾਵਾਂ ਹਨ ਸਥਿਰ ਅਵਧੀਆਂ ਨਹੀਂ।
- `RowSlice<'a>`: `SmallVec` ਵਿੱਚ ਇੰਲਾਈਨ ਕੀਤੇ 16 ਮੁੱਲਾਂ ਵਾਲੀ ਕਤਾਰ।
- `BatchChunk`: ਨਿਰਧਾਰਤ-ਚੌੜਾਈ ਕਾਲਮ ਬਫ਼ਰ, ਖਾਲੀ-ਮੁੱਲ ਬਿੱਟਮੈਪ ਅਤੇ `SelVec` ਸਰਗਰਮ ਕਤਾਰਾਂ ਦੀ ਚੋਣ; `SelVec` ਸਾਰੀਆਂ ਚੋਣਾਂ ਅਤੇ ਬਿੱਟ-ਮਾਸਕ ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ।

### ਟਾਈਮਆਉਟ

- `TimeoutKind`: ਕਥਨ, ਲੈਣ-ਦੇਣ, ਲੈਣ-ਦੇਣ ਦੇ ਅੰਦਰ ਨਿਸ਼ਚਲਤਾ, ਲੌਕ ਉਡੀਕ ਅਤੇ ਸੈਸ਼ਨ ਨਿਸ਼ਚਲਤਾ—ਪੰਜ ਕਿਸਮਾਂ ਦੇ ਟਾਈਮਆਉਟ; `sqlstate` ਅਤੇ `message` PostgreSQL 19 ਦੇ SQLSTATE ਅਤੇ ਮੂਲ ਪਾਠ ਨਾਲ ਮੇਲ ਖਾਂਦੇ ਹਨ, `is_fatal` `ERROR` ਅਤੇ `FATAL` ਵਿੱਚ ਫ਼ਰਕ ਕਰਦਾ ਹੈ।
- `TimeoutCeiling`: ਟੈਨੈਂਟ, ਡੇਟਾਬੇਸ ਜਾਂ ਰੋਲ—ਕਿਸੇ ਵੀ ਪੱਧਰ ਉੱਤੇ ਲਾਗੂ ਕੀਤੀ ਕੱਟੜ ਉੱਪਰੀ ਹੱਦ; `strict_multi_tenant` ਬਹੁ-ਟੈਨੈਂਟ ਆਈਸੋਲੇਸ਼ਨ ਲਈ ਡਿਫਾਲਟ ਮੁੱਲ ਦਿੰਦਾ ਹੈ; `0` ਦਾ ਅਰਥ ਹੈ ਉਸ ਪੱਧਰ ਉੱਤੇ ਕੋਈ ਹੱਦ ਨਹੀਂ। `validate_child` ਮਾਤਾ-ਪੱਧਰ ਨਾਲੋਂ ਢਿੱਲੀ ਬੱਚਾ-ਪੱਧਰ ਕੌਨਫ਼ਿਗਰੇਸ਼ਨ ਨੂੰ ਰੱਦ ਕਰਦਾ ਹੈ; `validate_explicit_set` ਮਾਤਾ-ਪੱਧਰ ਦੇ ਮੁੱਲ ਗ਼ੈਰ-ਸਿਫ਼ਰ ਹੋਣ ’ਤੇ ਹੱਦ-ਤੋਂ-ਬਾਹਰ ਮੁੱਲ ਅਤੇ ਸਪਸ਼ਟ `0` ਦੋਵਾਂ ਨੂੰ ਰੱਦ ਕਰਦਾ ਹੈ (ਇਸਦੀ ਥਾਂ `RESET` ਰਾਹੀਂ ਵਿਰਾਸਤੀ ਲਿਆਵੋ); `clamp_to` ਰਨਟਾਈਮ ’ਤੇ ਮੌਜੂਦਾ ਕੌਨਫ਼ਿਗਰੇਸ਼ਨ ਨੂੰ ਮਾਤਾ-ਪੱਧਰ ਅਨੁਸਾਰ ਸਖ਼ਤ ਕਰਦਾ ਹੈ।
- `TimeoutCfg`: ਸੈਸ਼ਨ ਵੱਲੋਂ ਮੰਗੇ ਗਏ ਟਾਈਮਆਉਟ ਮੁੱਲ; `0` ਦਾ ਅਰਥ ਹੈ ਕਿ ਕੋਈ ਮੰਗ ਨਹੀਂ ਕੀਤੀ ਗਈ, ਅਤੇ ਇਹ ਕਿਸੇ ਵੀ ਗ਼ੈਰ-ਸਿਫ਼ਰ ਉੱਪਰੀ ਹੱਦ ਨੂੰ ਪਾਰ ਨਹੀਂ ਕਰ ਸਕਦਾ।
- `EffectiveTimeout`: `resolve` ਸੈਸ਼ਨ ਦੀ ਮੰਗ ਅਤੇ ਟੈਨੈਂਟ, ਡੇਟਾਬੇਸ, ਰੋਲ—ਇਨ੍ਹਾਂ ਚਾਰ ਪੱਧਰਾਂ ਵਿੱਚੋਂ ਸਭ ਤੋਂ ਛੋਟਾ ਗ਼ੈਰ-ਸਿਫ਼ਰ ਮੁੱਲ ਲੈਂਦਾ ਹੈ; `lock_ttl_cap_ms` ਕੇਵਲ ਆਖ਼ਰੀ ਤਿੰਨ ਪੱਧਰਾਂ ਦੁਆਰਾ ਨਿਰਧਾਰਤ ਹੁੰਦਾ ਹੈ, ਕੋਈ ਪ੍ਰਕਿਰਿਆ-ਪੱਧਰੀ ਸਮੁੱਚੀ ਉੱਪਰੀ ਹੱਦ ਮੌਜੂਦ ਨਹੀਂ ਹੈ।
- `resolve_conn_limit`: ਟੈਨੈਂਟ, ਡੇਟਾਬੇਸ ਅਤੇ ਰੋਲ—ਤਿੰਨ ਪੱਧਰਾਂ ਵਿੱਚੋਂ ਸਭ ਤੋਂ ਛੋਟੀ ਪ੍ਰਭਾਵੀ ਕਨੈਕਸ਼ਨ ਹੱਦ ਲੈਂਦਾ ਹੈ; `0` ਅਤੇ ਨਕਾਰਾਤਮਕ ਮੁੱਲ ਦਰਸਾਉਂਦੇ ਹਨ ਕਿ ਉਸ ਪੱਧਰ ਉੱਤੇ ਹੱਦ ਨਹੀਂ ਜਾਂ ਵਿਰਾਸਤੀ ਹੈ; ਤਿੰਨਾਂ ਪੱਧਰਾਂ ਉੱਤੇ ਕੋਈ ਹੱਦ ਨਾ ਹੋਵੇ ਤਾਂ `0` ਵਾਪਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- `TimeoutBudget`: ਕਥਨ, ਲੈਣ-ਦੇਣ ਅਤੇ ਲੌਕ ਲਈ `Instant` ਸਮਾਂ-ਸੀਮਾਵਾਂ ਦੇ ਤਿੰਨ ਸਮੂਹ; ਇਹ `effective_deadline`, `remaining_ms`, `remaining_dur` ਅਤੇ `expired_kind` ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ; ਬਰਾਬਰੀ ’ਤੇ ਲੌਕ ਨੂੰ ਤਰਜੀਹ ਮਿਲਦੀ ਹੈ, ਅਤੇ `FATAL` ਕਾਰਨ ਲੈਣ-ਦੇਣ ਦਾ ਟਾਈਮਆਉਟ ਪਹਿਲਾਂ ਰਿਪੋਰਟ ਹੁੰਦਾ ਹੈ।

### ਤਰੁੱਟੀਆਂ ਅਤੇ ਸਾਧਨ

- `Error`: ਵਰਗੀਕ੍ਰਿਤ ਤਰੁੱਟੀ; `sqlstate` PostgreSQL SQLSTATE ਨਾਲ ਮੈਪ ਕਰਦਾ ਹੈ, `is_retryable` ਮੁੜ-ਕੋਸ਼ਿਸ਼ਯੋਗ ਟਕਰਾਅ ਨੂੰ ਚਿੰਨ੍ਹਿਤ ਕਰਦਾ ਹੈ, `to_pg_diag` ਇਸਨੂੰ ਆਨਲਾਈਨ ਡਾਇਗਨੋਸਟਿਕਸ ਵਿੱਚ ਬਦਲਦਾ ਹੈ।
- `PgDiag`: PostgreSQL v3 ਦੇ `ErrorResponse` ਵਿੱਚ `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ਫ਼ੀਲਡਾਂ ਨੂੰ ਮੈਪ ਕਰਦਾ ਹੈ ਅਤੇ `with_detail`, `with_hint`, `with_position`, `with_object` ਤੇ ਅਕਸਰ ਆਉਣ ਵਾਲੀਆਂ ਤਰੁੱਟੀਆਂ ਲਈ ਕੰਸਟ੍ਰਕਟਰ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।
- `pg_err`: `tool/pgErrSync.js` ਵੱਲੋਂ PostgreSQL 19 ਤੋਂ ਤਿਆਰ ਕੀਤੇ 269 SQLSTATE ਕੌਂਸਟੈਂਟ ਅਤੇ 3603 ਤਰੁੱਟੀ-ਸੰਦੇਸ਼ ਟੈਂਪਲੇਟ; `lookup_errmsg_sqlstate` ਸ਼ਾਬਦਿਕ ਖੰਡਾਂ ਦੇ ਮੇਲ ਰਾਹੀਂ ਸੰਦੇਸ਼ ਲੱਭਦਾ ਹੈ ਅਤੇ SQLSTATE ਵਾਪਸ ਕਰਦਾ ਹੈ।
- `Result<T>`: `Error` ਦੀ ਵਰਤੋਂ ਕਰਨ ਵਾਲੇ ਨਤੀਜਿਆਂ ਲਈ ਨਿਰਧਾਰਤ ਐਲਿਆਸ।
- `crc32`, `now_us`: ਰਿਕਾਰਡ ਪ੍ਰਮਾਣਿਕਤਾ-ਪ੍ਰੋਕਸ਼ਨ ਅਤੇ ਮਾਈਕ੍ਰੋਸਿਕੰਟ-ਪੱਧਰੀ ਮੋਟੇ-ਗ੍ਰੇਨਿਊਰਿਟੀ ਘੜੀ।
