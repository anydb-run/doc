# anydb_base

Mga pangunahing uri na ibinabahagi sa lahat ng layer ng anydb: mga identifier ng org at object, mga privilege bit, mga saklaw ng key, mga version stamp, mga numeriko ng PostgreSQL, zero-copy na `Datum`, mga columnar micro-batch, at pinag-isang mga error.

Depende lamang ito sa `anydb_int` at hindi nagsasagawa ng anumang I/O. Ginagamit ito ng mga nasa itaas na layer upang ilarawan ang org isolation, mga hangganan ng keyspace, mga wire type, at failure semantics.

Ang `OwnedDatum`, `SqlDecimal`, at mga uri ng timestamp ay sabay-sabay na ginagamit ng SQL engine, ng `core/tuple` row encoding, at ng `kv/tikv` decode path. Kaya naman, ang mga dependency para sa high-precision decimal at oras ay nananatiling ibinabahagi sa antas ng crate at hindi hinahati sa mga feature para sa bawat SQL dialect.

## Paggamit

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Nakareserba ang Org 0 para sa system catalog; dapat ay hindi zero ang mga business org.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Half-open na interval [prefix, strinc(prefix)); ang isang prefix na puro 0xFF ay umaabot hanggang sa dulo ng keyspace.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Sinusuportahan ng numeriko ng PostgreSQL ang NaN at positibo/negatibong infinity.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Ang mga columnar micro-batch ay nag-iimbak ng mga fixed-width na column at gumagamit ng hiwalay na bitmap para itala ang mga null.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interface

### Pagkakakilanlan at mga Pribilehiyo

- `OrgId`: isang `u64` na identifier ng org; ang `SYS` ay 0 at nakareserba para sa system catalog. Tinatanggihan ng `check_user` ang system org.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: mga identifier ng apat-anting namespace at catalog object (ang `ScopeId` ay nagbibigay ng nangungunang isolation para sa mga shared template ng Mode A; ang `ColId` ay nagsisilbi ring Fory Tag ID).
- `RoleScope`: ang saklaw ng administratibong kapangyarihan ng isang role — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Ito ang iisang kahulugan sa buong repository; ibinibigay ang `to_u8` / `from_u8` para sa pag-encode at pag-decode ng metadata.
- `StorageEpoch`: ang henerasyon ng storage. Ginagamit ang `advance` para sa O(1) na pag-truncate at para ihiwalay ang mga luma nang task.
- `PrivFlag`: mga privilege bit para sa `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, at `MAINTAIN`, na may suporta para sa mga bitwise operation at sa kombinasyong `ALL`.

### Pagpapatong ng storage layer

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; ang default ng hot path ay `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: layering at write policy para sa `Copy`; ang `HOT_ONLY` ang zero-overhead na default; ang `is_hot_only` at `allows_write` ay `const fn`; parehong tinatanggihan ng `Cold` o `ReadOnly` ang mga write.

### Mga saklaw ng key

- `KeyBound`: tatlong uri ng endpoint — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: half-open na interval na `[begin, end)`; nagbibigay ng `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, at `fingerprint`.
- `strinc`: agad na kasunod ng isang prefix; nagbabalik ng `None` para sa isang walang laman na prefix o isang puro-`0xFF` na prefix.

### Bersyon at keyspace

- `Tso`: isang 64-bit na monotonic na Timestamp Oracle na inilaan ng TiKV PD (46 na high-order na physical-millisecond bit + 18 na low-order na logical-counter bit); nagbibigay ng `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: nagpapatunay sa 24-bit na cluster keyspace ID para sa TiKV API v2 (ang itaas na hangganan ay `MAX_KEYSPACE_ID = 0x00FF_FFFF`); ang `api_v2_prefix` ay naglalabas ng 4 na byte na `[b'x', b2, b1, b0]`; ang `api_v2_upper_bound` ay nagbibigay ng eksklusibong itaas na hangganan, na nagbabalik ng `[b'y']` para sa huling keyspace upang tumugma sa non-empty na `end_key` rule ng TiKV.
- `KeyPrefix`: physical na key prefix sa isang inline stack (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); nagbibigay ng `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, at `range`.
- `RootScope`: TiKV cluster-level na root isolation scope, na naglalaman ng `Default` (`"anydb"`), `Named` (binuo sa pamamagitan ng `named`; pinapatunayang non-empty at walang `'/'`), at `Id(KeyspaceId)`.

### Mga numero at uri

- `PgNumeric`: mga finite decimal kasama ang `NaN`, `Infinity`, `-Infinity`; ang pagkakasunod-sunod ay sumusunod sa PostgreSQL; sumusuporta sa parsing, formatting, at half-away-from-zero na rounding.
- `SqlType`: mga built-in na uri ng PostgreSQL 19, mga unsigned at wide extended type (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), kasama ang `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` ng MariaDB at Oracle; ang `oid` / `from_oid` ay bidirectional, at ang mga extended type ay may dala ring forward/reverse na array-OID mapping.
- `OidMap`: PostgreSQL na native OID at fixed extension range na `EXT_BASE`.

### Modelo ng Data

- `Datum<'a>`: Nanghihiram ng text, byte string, at mga numeric value para sa zero-copy na decoding; kasama rin ang `Date` (mga araw mula sa Unix epoch), `Time` / `TimeTz` (microsecond), `Interval`, `Vector`, `Oid`, at `Jsonb`.
- `OwnedDatum`: Nagmamay-ari ng text, byte string, at vector, at maaaring muling hiramin bilang `Datum`.
- `PgInterval`: Isang representasyon na may tatlong component ng `interval` ng PostgreSQL sa buwan, araw, at microsecond, kung saan ang buwan at araw ay mga kantidad na nakabatay sa kalendaryo sa halip na mga nakapirming tagal.
- `RowSlice<'a>`: Isang row na naglalaman ng 16 na value sa loob ng isang `SmallVec`.
- `BatchChunk`: Isang fixed-width na column buffer, null bitmap, at `SelVec` para sa pagpili ng mga aktibong row; sinusuportahan ng `SelVec` ang select-all at bitmask.

### Timeout

- `TimeoutKind`: Limang kategorya ng timeout—statement, transaction, idle-in-transaction, lock wait, at session idle. Ang `sqlstate` at `message` ay tumutugma sa SQLSTATE at orihinal na text ng mensahe ng PostgreSQL 19; pinag-iiba ng `is_fatal` ang `ERROR` mula sa `FATAL`.
- `TimeoutCeiling`: Isang mahigpit na ceiling na ipinapataw sa antas ng org, database, o role. Ang `strict_multi_org` ang nagbibigay ng default para sa multi-org isolation; ang `0` ay nangangahulugang walang limitasyon sa antas na iyon. Tinatanggihan ng `validate_child` ang isang child-level na setting na mas maluwag kaysa sa parent nito; tinatanggihan ng `validate_explicit_set` ang parehong mga value na labas sa saklaw at ang isang tahasang `0` kapag ang parent ay non-zero (gamitin ang `RESET` para mag-inherit sa halip); pinahihigpit ng `clamp_to` ang mga kasalukuyang setting sa runtime upang humarap sa ceiling ng parent.
- `TimeoutCfg`: Ang halaga ng timeout na hiniling ng session; ang `0` ay nangangahulugang hindi ito hiniling at hindi maaaring lampasan ang anumang non-zero na ceiling.
- `EffectiveTimeout`: Pinipili ng `resolve` ang pinakamaliit na non-zero na halaga sa apat na tier—session request, org, database, at role; ang `lock_ttl_cap_ms` ay natutukoy lamang ng huling tatlong tier, nang walang global cap sa antas ng proseso.
- `resolve_conn_limit`: Pinipili ang pinakamaliit na epektibong limitasyon sa koneksyon sa mga tier ng org, database, at role; ang `0` o isang negatibong halaga ay nangangahulugang walang limitasyon o mag-inherit sa tier na iyon. Kung walang itinakdang limitasyon sa alinman sa tatlong tier, nagbabalik ito ng `0`.
- `TimeoutBudget`: Tatlong set ng `Instant` na deadline para sa mga statement, transaction, at lock, na naglalantad ng `effective_deadline`, `remaining_ms`, `remaining_dur`, at `expired_kind`. Kapag may tabla, nauuna ang mga lock timeout; ipinapakita muna ang mga transaction timeout dahil ang mga ito ay `FATAL`.

### Mga Error at Utility

- `Error`: Mga error na nakategorya. Ang `sqlstate` ay tumutugma sa SQLSTATE ng PostgreSQL, minamarkahan ng `is_retryable` ang mga maaaring subukang muli na conflict, at iniuuwi ng `to_pg_diag` ito sa isang on-wire na diagnostic.
- `PgDiag`: Nagmamapa sa mga field na `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ng `ErrorResponse` ng PostgreSQL v3; naglalaman ng `with_detail`, `with_hint`, `with_position`, `with_object`, at mga constructor para sa mga karaniwang kaso ng error.
- `pg_err`: 269 SQLSTATE constant at 3,603 error-message template na nabuo mula sa PostgreSQL 19 gamit ang `tool/pgErrSync.js`; tinutugma ng `lookup_errmsg_sqlstate` ang mga mensahe gamit ang literal na fragment at ibinabalik ang SQLSTATE.
- `Result<T>`: Isang alias para sa resulta na palaging gumagamit ng `Error`.
- `crc32`, `now_us`: Itinatala ang mga checksum ng record at isang coarse-grained na orasan na may microsecond na resolution.
