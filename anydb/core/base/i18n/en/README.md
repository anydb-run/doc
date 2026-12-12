# anydb_base

Foundational types shared across all layers of anydb: tenant and object identifiers, privilege bits, key ranges, version stamps, PostgreSQL numerics, zero-copy `Datum`, columnar micro-batches, and unified errors.

It depends only on `anydb_int` and performs no I/O. Upper layers use it to describe tenant isolation, keyspace boundaries, wire types, and failure semantics.

`OwnedDatum`, `SqlDecimal`, and timestamp types are used concurrently by the SQL engine, `core/tuple` row encoding, and the `kv/tikv` decode path. High-precision decimal and time dependencies therefore remain shared at the crate level and are not split into features per SQL dialect.

## Usage

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Tenant 0 is reserved for the system catalog; business tenants must be non-zero.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Half-open interval [prefix, strinc(prefix)); an all-0xFF prefix extends to the end of the keyspace.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric supports NaN and positive/negative infinity.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Columnar micro-batches store fixed-width columns and use a separate bitmap to record nulls.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interface

### Identity and Privileges

- `TenantId`: a `u64` tenant identifier; `SYS` is 0 and reserved for the system catalog. `check_user` rejects the system tenant.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: four-level namespace and catalog object identifiers (`ScopeId` provides leading isolation for Mode A shared templates; `ColId` also serves as the Fory Tag ID).
- `RoleScope`: the administrative breadth of a role — `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`. It is the single definition across the entire repository; `to_u8` / `from_u8` are provided for metadata encoding and decoding.
- `StorageEpoch`: the storage generation. `advance` is used for O(1) truncation and to isolate stale tasks.
- `PrivFlag`: privilege bits for `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, and `MAINTAIN`, with support for bitwise operations and the `ALL` combination.

### Storage layering

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; the hot path defaults to `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: layering and write policy for `Copy`; `HOT_ONLY` is the zero-overhead default; `is_hot_only` and `allows_write` are `const fn`; `Cold` or `ReadOnly` both reject writes.

### Key ranges

- `KeyBound`: three endpoint types — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: half-open interval `[begin, end)`; provides `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, and `fingerprint`.
- `strinc`: immediate successor of a prefix; returns `None` for an empty prefix or an all-`0xFF` prefix.

### Version and keyspace

- `Tso`: a 64-bit monotonic Timestamp Oracle allocated by TiKV PD (46 high-order physical-millisecond bits + 18 low-order logical-counter bits); provides `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validates the 24-bit cluster keyspace ID for TiKV API v2 (upper bound `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` outputs 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` gives the exclusive upper bound, returning `[b'y']` for the last keyspace to match TiKV's non-empty `end_key` rule.
- `KeyPrefix`: physical key prefix in an inline stack (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); provides `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, and `range`.
- `RootScope`: TiKV cluster-level root isolation scope, containing `Default` (`"anydb"`), `Named` (constructed via `named`; validated non-empty and free of `'/'`), and `Id(KeyspaceId)`.

### Numeric and types

- `PgNumeric`: finite decimals plus `NaN`, `Infinity`, `-Infinity`; ordering follows PostgreSQL; supports parsing, formatting, and half-away-from-zero rounding.
- `SqlType`: PostgreSQL 19 built-in types, unsigned and wide extended types (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), plus MariaDB and Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` are bidirectional, and extended types also carry forward/reverse array-OID mappings.
- `OidMap`: PostgreSQL native OID and fixed extension range `EXT_BASE`.

### Data Model

- `Datum<'a>`: Borrows text, byte strings, and numeric values for zero-copy decoding; also includes `Date` (days since Unix epoch), `Time` / `TimeTz` (microseconds), `Interval`, `Vector`, `Oid`, and `Jsonb`.
- `OwnedDatum`: Owns text, byte strings, and vectors, and can be re-borrowed as `Datum`.
- `PgInterval`: Three-component representation of PostgreSQL `interval` in months, days, and microseconds, where months and days are calendar-based quantities rather than fixed durations.
- `RowSlice<'a>`: A row that inlines 16 values within a `SmallVec`.
- `BatchChunk`: A fixed-width column buffer, null bitmap, and `SelVec` for active-row selection; `SelVec` supports select-all and bitmask.

### Timeout

- `TimeoutKind`: Five timeout categories—statement, transaction, idle-in-transaction, lock wait, and session idle. `sqlstate` and `message` map to PostgreSQL 19's SQLSTATE and original message text; `is_fatal` distinguishes `ERROR` from `FATAL`.
- `TimeoutCeiling`: A hard ceiling imposed at the tenant, database, or role level. `strict_multi_tenant` supplies the default for multi-tenant isolation; `0` means no limit at that level. `validate_child` rejects a child-level setting looser than its parent; `validate_explicit_set` rejects both out-of-range values and an explicit `0` when the parent is non-zero (use `RESET` to inherit instead); `clamp_to` tightens existing settings at runtime to the parent's ceiling.
- `TimeoutCfg`: The timeout value requested by the session; `0` means not requested and cannot bypass any non-zero ceiling.
- `EffectiveTimeout`: `resolve` picks the smallest non-zero value across the four tiers of session request, tenant, database, and role; `lock_ttl_cap_ms` is determined solely by the latter three tiers, with no process-level global cap.
- `resolve_conn_limit`: Picks the smallest effective connection cap among the tenant, database, and role tiers; `0` or a negative value means no limit or inherit at that tier. If none of the three tiers set a limit, returns `0`.
- `TimeoutBudget`: Three sets of `Instant` deadlines for statements, transactions, and locks, exposing `effective_deadline`, `remaining_ms`, `remaining_dur`, and `expired_kind`. On a tie, lock timeouts take precedence; transaction timeouts are surfaced first because they are `FATAL`.

### Errors & Utilities

- `Error`: Categorized errors. `sqlstate` maps to PostgreSQL SQLSTATE, `is_retryable` flags retryable conflicts, and `to_pg_diag` converts to an on-wire diagnostic.
- `PgDiag`: Maps the `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` fields of PostgreSQL v3 `ErrorResponse`; provides `with_detail`, `with_hint`, `with_position`, `with_object`, and constructors for common error cases.
- `pg_err`: 269 SQLSTATE constants and 3,603 error-message templates generated from PostgreSQL 19 by `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` matches messages by literal fragments and returns the SQLSTATE.
- `Result<T>`: A result alias that always uses `Error`.
- `crc32`, `now_us`: Record checksums and a coarse-grained clock with microsecond resolution.
