# anydb_base

Mga pangunahing uri na ginagamit sa lahat ng layer ng anydb: mga identifier para sa organisasyon at object, mga permission bit, saklaw ng key, timestamp ng bersyon, mga numeric type ng PostgreSQL, zero-copy na `Datum`, columnar microbatch, at pinag-isang error handling.

Ang module na ito ay umaasa lamang sa `anydb_int` at hindi nagsasagawa ng anumang I/O. Ginagamit ito ng mga upper-layer module para ilarawan ang organisasyonal na paghihiwalay, mga hangganan ng key space, mga uri ng network transmission, at semantics ng pagkabigo.

Ang `OwnedDatum`, `SqlDecimal`, at mga uri ng timestamp ay sabay-sabay na ginagamit ng SQL engine, ng row encoding sa `core/tuple`, at ng decoding path sa `kv/tikv`. Kaya naman, ang mga dependency na may mataas na precision na decimal at may kaugnayan sa oras ay pinapanatiling shared sa antas ng crate, at hindi hinahati sa iba't ibang feature ayon sa SQL dialect.

## Pagsukat ng CPU bawat request

Binabasa ng `cpu::CpuMeter` ang thread CPU clock sa pagsisimula at pagtatapos ng pagpapatakbo ng isang asynchronous task. Hindi isinasama sa pagsingil ang oras na nakabinbin habang naghihintay sa network o sa lock. Ang single-run CPU limit para sa default group ng managed service ay 1 segundo.

Ang `UsageSlice` ay isang fixed na 128-byte record na ibinibigay ng worker core sa collector. Ang `user_id` ay ang stable na database user number noong authentication; ang zero ay nangangahulugang hindi naitatalaga. Ang `cpu_ns` ay naglilinang ng thread CPU nanoseconds, na pinagsasama-samang ayon sa user bago i-convert. Hindi kasama sa pagsingil ang mga naka-log-in role at ang mga diagnostic count na naka-unit sa microseconds.

## Halimbawa ng paggamit

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Nakareserba ang organisasyon 0 para sa system catalog; dapat non-zero ang mga organisasyong pang-negosyo.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Left-closed, right-open interval na [prefix, strinc(prefix)); ang prefix na buo 0xFF ay maaaring palawakin hanggang sa dulo ng key space.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Sinusuportahan ng mga numeric type ng PostgreSQL ang NaN, positive infinity, at negative infinity.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Ang columnar microbatch ay naglilingkod ng mga column na may fixed width at gumagamit ng hiwalay na bitmap para itala ang mga null value.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interface

### Pagkakakilanlan at Pahintulot

- `OrgId`: isang organisasyonal na identifier na uri ng `u64`; ang `SYS` ay tumutugma sa 0 at nakareserba para sa system catalog. Tinatanggihan ng `check_user` ang system organization.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: mga identifier ng apat na antas na namespace at mga object sa directory.
- `RoleScope`: saklaw ng pamamahala ng role — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Natatangi ang kahulugang ito sa buong codebase; nagbibigay ito ng mga method na `to_u8` / `from_u8` para sa pag-encode at pag-decode ng metadata.
- `StorageEpoch`: generation ng storage. Ginagamit ang `advance` upang ipatupad ang O(1) truncation at ihiwalay ang mga lumagpas na task.
- `PrivFlag`: mga permission bit na tumutugma sa `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, at `MAINTAIN`; sinusuportahan ang bitwise operations at ang kumbinasyong `ALL`.

### Pagpapatong ng storage layer

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; ang default para sa hot path ay `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: mga layering at write policy para sa `Copy`; ang `HOT_ONLY` ang zero-overhead default; ang `is_hot_only` at `allows_write` ay `const fn`; tinatanggihan ng `Cold` o `ReadOnly` ang anumang pagsulat.

### Saklaw ng Key

- `KeyBound`: tatlong uri ng endpoint — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: isang half-open interval na `[begin, end)`; nagbibigay ng `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, at `fingerprint`.
- `strinc`: direktang kasunod ng isang prefix; ang empty prefix o buong `0xFF` na prefix ay nagbabalik ng `None`.

### Bersyon at keyspace

- `Tso`: isang 64-bit na monotonically increasing timestamp oracle na inilalaan ng TiKV PD (46-bit na high-order physical milliseconds + 18-bit na low-order logical counter); nagbibigay ng `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: 24-bit na cluster keyspace ID para sa pag-validate ng TiKV API v2 (ang upper bound ay `MAX_KEYSPACE_ID = 0x00FF_FFFF`); ang `api_v2_prefix` ay nagbabalik ng 4-byte na `[b'x', b2, b1, b0]`; ang `api_v2_upper_bound` ay nagbabalik ng exclusive upper bound, at ang huling keyspace ay nagbabalik ng `[b'y']` upang sumunod sa TiKV rule na hindi maaaring maging empty ang `end_key`.
- `KeyPrefix`: isang stack-inline na physical key prefix (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); nagbibigay ng `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, at `range`.
- `RootScope`: isang root isolation scope sa antas ng TiKV cluster, na kinabibilangan ng `Default` (`"anydb"`), `Named` (ginagawa gamit ang `named`; tinitiyak na hindi ito empty at walang `/`), at `Id(KeyspaceId)`.

### Mga numero at uri

- `PgNumeric`: mga finite decimal, `NaN`, `Infinity`, at `-Infinity`; ang pagkakasunod-sunod ay sumusunod sa PostgreSQL; sinusuportahan ang parsing, formatting, at half-away-from-zero rounding.
- `SqlType`: mga built-in type ng PostgreSQL 19, mga unsigned at malawak na extension type (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), pati na rin ang `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, at `clob` ng MariaDB at Oracle; ang `oid` / `from_oid` ay nagbibigay ng bidirectional conversion, at ang mga extension type ay may kasamang forward/reverse array OID mapping.
- `OidMap`: mga native OID ng PostgreSQL at ang fixed extension range na `EXT_BASE`.

### Modelo ng Data

- `Datum<'a>`: Zero-copy na pag-decode gamit ang paghiram (borrow) ng text, byte string, at numeric value; kasama rin ang `Date` (bilang ng araw mula sa Unix epoch), `Time` / `TimeTz` (sa microsecond), `Interval`, `Vector`, `Oid`, at `Jsonb`.
- `OwnedDatum`: Nagmamay-ari ng text, byte string, at vector; maaaring muling hiramin bilang `Datum`.
- Ang PostgreSQL `interval` type na kinakatawan ng tatlong component: buwan, araw, at microsecond. Ang buwan at araw ay mga time quantity na batay sa kalendaryo, hindi mga value na may nakapirmang haba.
- Isang row structure na direktang naka-inline sa loob ng isang `SmallVec` para sa 16 na value.
- Naglalaman ng buffer para sa mga fixed-width na column, null bitmap, at `SelVec` para sa pagpili ng mga active na row; ang `SelVec` ay sinusuportahan ang select-all at bit mask.

### Timeout

- Lima na kategorya ng timeout—statement, transaction, idle sa loob ng transaction, lock wait, at session idle. Ang `sqlstate` at `message` ay tumutugma sa SQLSTATE at orihinal na text ng mensahe ng PostgreSQL 19; ginagamit ang `is_fatal` upang i-iba ang `ERROR` at `FATAL`.
- Mahigpit na limitasyon na ipinapataw sa antas ng organisasyon, database, o role. Ang `strict_multi_org` ay nagbibigay ng default value para sa multi-organization isolation; ang `0` ay nangangahulugang walang limitasyon sa antas na iyon. Tinatanggihan ng `validate_child` ang mga setting ng child na mas maluwag kaysa sa parent; tinatanggihan ng `validate_explicit_set` ang mga value na nasa labas ng saklaw, pati na rin ang `0` na hayagang itinakda kapag hindi zero ang parent (kung kailangan mag-maninherit, gamitin ang `RESET`); pinahihigpit ng `clamp_to` sa runtime ang mga kasalukuyang setting upang umayon sa limitasyon ng parent.
- Ang timeout value na hinihiling ng session; ang `0` ay nangangahulugang walang hinihiling, at hindi maaaring lampasan ang anumang non-zero na limitasyon.
- Pipiliin ng `resolve` ang pinakamaliit na non-zero value sa apat na antas: session request, organisasyon, database, at role. Ang `lock_ttl_cap_ms` ay tinutukoy lamang ng huling tatlong antas, at walang process-level na global na limitasyon.
- `resolve_conn_limit`: Pipiliin ang pinakamaliit na valid na limitasyon sa bilang ng koneksyon sa mga antas ng organisasyon, database, at role; ang `0` o negatibong value ay nangangahulugang walang limitasyon sa antas na iyon o maninira mula sa parent. Kung walang limitasyong itinakda sa alinman sa tatlong antas, ibinalik na lang ang `0`.
- Naglalaman ng tatlong set ng `Instant` na deadline para sa statement, transaction, at lock; nagbibigay ng `effective_deadline`, `remaining_ms`, `remaining_dur`, at `expired_kind`. Kapag magkasabay, prayoridad ang lock timeout; unang naa-trigger ang transaction timeout dahil nasa antas ito ng `FATAL`.

### Mga Error at Utility

- Pag-uuri ng error. Ang `sqlstate` ay tumutugma sa PostgreSQL SQLSTATE, minamarkahan ng `is_retryable` ang mga retryable na conflict, at ginagawa itong `to_pg_diag` upang i-convert ito sa network transmission diagnostic information.
- Ini-map ang mga field na `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` sa PostgreSQL v3 `ErrorResponse`; nagbibigay ng `with_detail`, `with_hint`, `with_position`, `with_object`, at mga constructor para sa mga karaniwang sitwasyon ng error.
- `pg_err`: 269 na SQLSTATE constant at 3,603 error message template na binuo mula sa PostgreSQL 19 gamit ang `tool/pgErrSync.js`; hinahanap ng `lookup_errmsg_sqlstate` ang mga mensahe sa pamamagitan ng literal na fragment matching at ibinabalik ang SQLSTATE.
- `Result<T>`: Isang alias para sa result na palaging gumagamit ng `Error`.
- `crc32`, `now_us`: Pagtatala ng checksum at isang coarse-grained na clock na may microsecond-level na precision.
