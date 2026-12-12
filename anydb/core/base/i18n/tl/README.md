# anydb_base

Mga pangunahing type na pinagsasaluhan ng bawat layer ng anydb: mga identifier ng tenant at object, mga permission bit, key range, version timestamp, mga numeriko ng PostgreSQL, zero-copy na `Datum`, columnar microbatch, at pinag-isang error.

Umaasa lamang ito sa `anydb_int` at hindi nagsasagawa ng IO. Ginagamit ito ng mga upper layer upang ilarawan ang tenant isolation, mga hangganan ng key space, mga online type, at failure semantics.

Ang `OwnedDatum`, `SqlDecimal`, at mga time-stamp type ay ginagamit nang sabay-sabay ng SQL engine, ng row encoding sa `core/tuple`, at ng decoding path sa `kv/tikv`. Kaya naman, ang high-precision decimal at time dependency ay pinapanatiling shared sa crate level at hindi nahahati ayon sa SQL dialect.

## Paggamit

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Ang tenant na ID 0 ay nakareserba para sa system directory; dapat ay non-zero ang mga business tenant.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Half-open range na [prefix, strinc(prefix)); ang prefix na puro 0xFF ay umaabot hanggang sa dulo ng key space.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Sinusuportahan ng PostgreSQL numeric ang NaN at positive/negative infinity.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Ang columnar microbatch ay nag-iimbak ng mga fixed-width column at gumagamit ng hiwalay na bitmap upang itala ang mga null value.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Mga interface

### Mga identifier at permission

- `TenantId`: `u64` na identifier ng tenant; ang `SYS` ay 0 at nakareserba para sa system directory; tinatanggihan ng `check_user` ang system tenant.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: mga identifier ng four-level namespace at mga directory object (ginagamit ang `ScopeId` para sa prefix isolation ng shared template sa Mode A, at ginagamit din ang `ColId` bilang Fory Tag ID).
- `RoleScope`: saklaw ng administrasyon ng role—`ClusterSuperuser`, `TenantAdmin`, at `DatabaseScoped`; natatanging tinutukoy sa buong repository; ginagamit ang `to_u8` / `from_u8` para sa metadata encoding at decoding.
- `StorageEpoch`: storage generation; ginagamit ang `advance` para sa O(1) na pag-truncate at paghihiwalay sa mga lumang task.
- `PrivFlag`: mga permission bit para sa `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, at `MAINTAIN`; sinusuportahan ang bitwise operations at kombinasyon gamit ang `ALL`.

### Layered na imbakan

- `StorageTier`: `Hot`, `Hybrid`, at `Cold`; ang default ng hot path ay `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, at `ReadOnly`.
- `TierPolicy`: ang tiering at write policy para sa `Copy`; ang `HOT_ONLY` ang zero-overhead default, at ang `is_hot_only` at `allows_write` ay `const fn`; tinatanggihan ng `Cold` o `ReadOnly` ang anumang pagsulat.

### Saklaw ng key

- `KeyBound`: tatlong uri ng endpoint—`Unbounded`, `Included`, at `Excluded`.
- `KeyRange`: isang half-open interval na `[begin, end)`; nagbibigay ng `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, at `fingerprint`.
- `strinc`: ang agad na kasunod ng isang prefix; kung walang prefix o kung ang buong prefix ay `0xFF`, nagbabalik ng `None`.

### Bersyon at key space

- `Tso`: isang 64-bit na monotonic Timestamp Oracle na inilalaan ng TiKV PD (46 na bit na physical milliseconds sa itaas + 18 na bit na logical counter sa ibaba); nagbibigay ng `compose`, `physical_ms`, `logical`, at `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: nagpe-verify ng 24-bit na cluster keyspace ID para sa TiKV API v2 (maximum ay `MAX_KEYSPACE_ID = 0x00FF_FFFF`); ang `api_v2_prefix` ay naglalabas ng 4 na byte na `[b'x', b2, b1, b0]`; ang `api_v2_upper_bound` ay nagbibigay ng eksklusibong upper bound, at ang huling keyspace ay nagbabalik ng `[b'y']` para tumugma sa rule ng TiKV para sa non-empty `end_key`.
- `KeyPrefix`: ang physical key prefix na iniimbak sa inline stack (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); nagbibigay ng `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, at `range`.
- `RootScope`: ang root isolation domain sa antas ng TiKV cluster, na kinabibilangan ng `Default` (`"anydb"`), `Named` (ginagawa at binibigyan ng validation na hindi ito empty at walang `'/'` gamit ang `named`), at `Id(KeyspaceId)`.

### Mga halaga at uri

- `PgNumeric`: isang finite na decimal na may `NaN`, `Infinity`, at `-Infinity`; ang pagkakasunod-sunod ay sumusunod sa PostgreSQL; sinusuportahan ang parsing, formatting, at half-away-from-zero rounding.
- `SqlType`: mga built-in na uri ng PostgreSQL 19, mga unsigned at high-width extension types (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), pati na rin ang `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, at `clob` ng MariaDB at Oracle; may two-way mapping para sa `oid` / `from_oid`, at ang mga extension type ay nagbibigay din ng forward at reverse mapping para sa array OID.
- `OidMap`: mga native OID ng PostgreSQL at ang fixed extension interval na `EXT_BASE`.

### Modelo ng data

- `Datum<'a>`: humihiram ng text, byte string, at mga numeric para sa zero-copy decoding; mayroon ding `Date` (mga araw mula sa Unix epoch), `Time` / `TimeTz` (microseconds), `Interval`, `Vector`, `Oid`, at `Jsonb`.
- `OwnedDatum`: nagmamay-ari ng text, byte string, at vector, at maaaring i-reborrow bilang `Datum`.
- `PgInterval`: tatlong bahaging representasyon ng `interval` ng PostgreSQL—mga buwan, araw, at microseconds; ang mga buwan at araw ay mga calendar quantity at hindi fixed na tagal.
- `RowSlice<'a>`: Isang row na naka-inline sa `SmallVec` na may 16 na value.
- `BatchChunk`: Buffer para sa mga column na may fixed width, bitmap para sa mga null value, at `SelVec` para sa pagpili ng mga aktibong row; sinusuportahan ng `SelVec` ang pagpili sa lahat at bit mask.

### Timeout

- `TimeoutKind`: Limang uri ng timeout: statement, transaction, idle sa loob ng transaction, paghihintay ng lock, at idle ng session; tumutugma ang `sqlstate` at `message` sa SQLSTATE at orihinal na mensahe ng PostgreSQL 19, habang pinag-iiba ng `is_fatal` ang `ERROR` at `FATAL`.
- `TimeoutCeiling`: Isang mahigpit na limitasyon na maaaring ipatupad sa antas ng tenant, database, o role; ibinibigay ng `strict_multi_tenant` ang default value para sa multi-tenant isolation; ang `0` ay nangangahulugang walang limitasyon sa antas na iyon. Tinatanggihan ng `validate_child` ang configuration ng child layer na mas maluwag kaysa sa parent layer; tinatanggihan naman ng `validate_explicit_set` ang mga value na lumalampas sa limitasyon at ang tahasang `0` kapag hindi zero ang parent layer (sa halip, gagamitin ang `RESET` para mag-inherit); pinahihigpit ng `clamp_to` ang kasalukuyang configuration ayon sa parent layer sa runtime.
- `TimeoutCfg`: Mga timeout value na hinihiling ng session; ang `0` ay nangangahulugang walang hiling, at hindi nito maaaring lampasan ang anumang non-zero na limitasyon.
- `EffectiveTimeout`: Kinukuha ng `resolve` ang pinakamaliit na non-zero value mula sa apat na antas (session request, tenant, database, role); ang `lock_ttl_cap_ms` ay tinutukoy lamang ng huling tatlong antas (tenant, database, role) at walang global na limitasyon sa antas ng proseso.
- `resolve_conn_limit`: Kinukuha ang pinakamaliit na epektibong limitasyon sa koneksyon mula sa tatlong antas (tenant, database, role); ang `0` at mga negatibong value ay nangangahulugang walang limitasyon o mag-i-inherit sa antas na iyon; kung walang itinakda sa tatlong antas, magbabalik ito ng `0`.
- `TimeoutBudget`: Tatlong set ng `Instant` na deadline para sa statement, transaction, at lock; nagbibigay ito ng `effective_deadline`, `remaining_ms`, `remaining_dur`, at `expired_kind`; kapag tabla, prayoridad ang lock, at ang timeout ng transaction ang unang iniuulat dahil sa `FATAL`.

### Mga error at tool

- `Error`: Nakategoryang error; ini-map ng `sqlstate` sa SQLSTATE ng PostgreSQL, minamarkahan ng `is_retryable` ang mga conflict na maaaring subukang ulitin, at kino-convert ng `to_pg_diag` para sa online na diagnosis.
- `PgDiag`: Nagmamap sa mga field na `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ng `ErrorResponse` v3 ng PostgreSQL; nagbibigay ng `with_detail`, `with_hint`, `with_position`, `with_object`, at mga constructor para sa mga karaniwang error.
- `pg_err`: 269 na SQLSTATE constant at 3603 na error template na binuo mula sa PostgreSQL 19 gamit ang `tool/pgErrSync.js`; ini-match ng `lookup_errmsg_sqlstate` ang mga mensahe batay sa mga literal na fragment at ibinabalik ang SQLSTATE.
- `Result<T>`: Isang result alias na palaging gumagamit ng `Error`.
- `crc32`, `now_us`: Para sa checksum at coarse-grained na clock na may microsecond-level na precision.
