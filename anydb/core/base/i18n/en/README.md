# anydb_base

Foundational types shared across all anydb layers: organization and object identifiers, privilege bits, key ranges, version timestamps, PostgreSQL numeric types, zero-copy `Datum`, columnar micro-batches, and unified errors.

This module depends only on `anydb_int` and involves no I/O operations. Upper-layer modules use it to describe organization isolation, keyspace boundaries, network transfer types, and failure semantics.

`OwnedDatum`, `SqlDecimal`, and timestamp types are used concurrently by the SQL engine, `core/tuple` row encoding, and `kv/` decoding paths. Therefore, high-precision decimal and time-related dependencies remain shared at the crate level and are not split into separate features by SQL dialect.

## Per-Request CPU Metering

`cpu::CpuMeter` reads the thread CPU clock at the start and end of an async task. Time spent suspended waiting for network and locks is not charged. The default group for hosted services enforces a 1-second per-invocation CPU cap.

`UsageSlice` is a fixed 128-byte record handed from a worker core to the collector. `user_id` is the stable database user number from authentication; zero means unattributed. `cpu_ns` stores thread CPU nanoseconds, aggregated per user before conversion. Login roles and microsecond-unit diagnostic counters do not participate in billing.

## Usage Examples

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organization 0 is reserved for system catalogs; business organizations must be non-zero.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Half-open interval [prefix, prefix_end(prefix)); an all-0xFF prefix can extend to the end of the keyspace.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric types support NaN and positive/negative infinity.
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

- `OrgId`: a `u64` organization identifier; `SYS` maps to 0, reserved for system catalogs. `check_user` rejects the system organization.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifiers for four-level namespaces and catalog objects.
- `RoleScope`: the administrative scope of a role — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. This definition is unique across the entire codebase; `to_u8` / `from_u8` methods are provided for metadata encoding and decoding.
- `StorageEpoch`: storage epoch. `advance` enables O(1) truncation and isolates stale tasks.
- `PrivFlag`: privilege bits corresponding to `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, and `MAINTAIN`, supporting bitwise operations and the `ALL` combination.

### Storage layering

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; the hot path defaults to `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: tiering and write policies for `Copy`; `HOT_ONLY` is the zero-overhead default; `is_hot_only` and `allows_write` are `const fn`; both `Cold` and `ReadOnly` reject writes.

### Key Ranges

- `KeyBound`: three endpoint types — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: half-open interval `[begin, end)`; provides `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, and `fingerprint`.
- When scanning an entire prefix, directly use `ordkey::prefix_end` to obtain the exclusive upper bound. Empty prefixes and all-`0xFF` prefixes have no finite upper bound. When reading a single key, use `ordkey::next_key` to append a zero byte after the key.

### Version and keyspace

- `Tso`: the 64-bit monotonically increasing timestamp oracle assigned by TiKV PD (46-bit high physical milliseconds + 18-bit low logical counter); provides `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validates the 24-bit cluster keyspace ID for TiKV API v2 (upper bound `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` emits the 4-byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` returns the exclusive upper bound — the last keyspace returns `[b'y']` to satisfy TiKV's non-empty `end_key` rule.
- `KeyPrefix`: a stack-inlined physical key prefix (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); provides `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, and `range`.
- `RootScope`: the TiKV cluster-level root isolation scope, containing `Default` (`"anydb"`), `Named` (constructed via `named`; validated as non-empty and not containing `'/'`), and `Id(KeyspaceId)`.

### Numeric and types

Text encoding and decoding for binary fields is provided by [pg_bytea](https://crates.io/crates/pg_bytea). When writing a prefixed hexadecimal value to an existing buffer, directly call `pg_bytea::write`.

- `PgNumeric`: finite decimals plus `NaN`, `Infinity`, `-Infinity`; ordering follows PostgreSQL; supports parsing, formatting, and half-away-from-zero rounding.
- `SqlType`: PostgreSQL 19 built-in types, unsigned and broad extension types (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), plus MariaDB and Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` for bidirectional conversion, with extension types also carrying forward/reverse array OID mappings.
- `OidMap`: PostgreSQL native OIDs and the fixed extension range `EXT_BASE`.

### Data Model

- `Datum<'a>`: enables zero-copy decoding of borrowed text, byte strings, and numeric values; also includes `Date` (days since the Unix epoch), `Time` / `TimeTz` (microseconds), `Interval`, `Vector`, `Oid`, and `Jsonb`.
- `OwnedDatum`: owns text, byte strings, and vectors; can be reborrowed as a `Datum`.
- A PostgreSQL `interval` type represented by three components—months, days, and microseconds—where months and days are calendar-based time quantities rather than fixed-duration numeric values.
- A row structure that inlines up to 16 values directly within a `SmallVec`.
- Contains fixed-width column buffers, a null bitmap, and a `SelVec` for active-row selection; `SelVec` supports select-all and bit-mask modes.

### Timeout

- Five timeout categories: statement, transaction, transaction-idle, lock-wait, and session-idle. `sqlstate` and `message` correspond to PostgreSQL 19's SQLSTATE and original message text; `is_fatal` distinguishes between `ERROR` and `FATAL`.
- Hard limits enforced at the organization, database, or role level. `strict_multi_org` provides a default for multi-organization isolation; `0` means no limit at that level. `validate_child` rejects child settings looser than the parent; `validate_explicit_set` rejects out-of-range values and an explicit `0` when the parent is non-zero (use `RESET` to inherit); `clamp_to` tightens existing settings at runtime to conform to the parent's limit.
- The timeout value requested by the session; `0` means no request was made, and no non-zero limit can be bypassed.
- `resolve` selects the smallest non-zero value among the four levels—session request, organization, database, and role; `lock_ttl_cap_ms` is determined only by the latter three levels and has no process-level global cap.
- `resolve_conn_limit`: selects the smallest valid connection-limit among the organization, database, and role levels; `0` or a negative value indicates no limit at that level or inheritance from the parent. If none of the three levels sets a limit, it returns `0`.
- Contains three sets of `Instant` deadlines for statements, transactions, and locks, and provides `effective_deadline`, `remaining_ms`, `remaining_dur`, and `expired_kind`. Lock timeouts take precedence on ties; transaction timeouts trigger first because their severity level is `FATAL`.

### Retry and Cancellation

`AbortableBackoff` and `cas_backoff_wait` respect statement, transaction, and lock-wait budgets. The former can also respond to cancellation. Backoff strategies, same-key request coalescing, and sliding-window rate limiting are imported directly by callers from [hio_ctrl](https://crates.io/crates/hio_ctrl).

### Errors & Utilities

- Classified errors. `sqlstate` corresponds to PostgreSQL SQLSTATE, `is_retryable` marks retryable conflicts, and `to_pg_diag` converts them into wire-protocol diagnostic messages.
- Maps the `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` fields in PostgreSQL v3 `ErrorResponse`; provides `with_detail`, `with_hint`, `with_position`, `with_object`, and constructors for common error scenarios.
- `pg_err`: 269 SQLSTATE constants and 3,603 error-message templates generated from PostgreSQL 19 by `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` matches messages by literal fragment and returns the corresponding SQLSTATE.
- `Result<T>`: a result alias that always uses `Error`.
- `crc32`, `now_us`: record checksums and a coarse-grained clock with microsecond precision.
