# anydb_base

ຕົວເມືອງພື້ນຖານທີ່ໃຊ້ຮ່ວມກັນໃນທຸກຊັ້ງຂອງ anydb: ສັນຍາລັກຈັດຕັ້ງ ແລະ ວັດຖຸ, ບິດສິດທິ, ຊ່ວງຂີດ, ຖອ້ງຫຼັງເວລາ version, ແບບຈຳນວນຂອງ PostgreSQL, Datum ແບບ zero-copy, ແບັດຍະໜຸ່ມແບບຄັລຽມ ແລະ ອຸປະຕິເກນຮ່ວມກັນ.

ໂມດູນນີ້ຂຶ້ນກັບ `anydb_int` ເທົ່ານັ້ນ, ບໍ່ກ່ຽວຂ້ອງກັບການ I/O ໃດໆ. ໂມດູນຊັ້ງເທິງໃຊ້ມັນເພື່ອອະທິບາຍການແຍກຈັດຕັ້ງ, ຂອບເຂດ keyspace, ແບບການສົ່ງສື່ທາງເນື້ອຍ ແລະ ຄວາມໝາຍຂອງການລົງ.

`OwnedDatum`, `SqlDecimal` ແລະ ຕົວເມືອງ timestamp ໄດ້ຮັບການໃຊ້ແບບ concurrent ໂດຍ SQL ເອັນຈິນ, ການ encode ຊ້ອນຂອງ `core/tuple` ແລະ ລາຍທາງ decode ຂອງ `kv/tikv`. ດັ່ງນັ້ນ, ສ່ວນຂຶ້ນກັບຂອງ high-precision decimal ແລະ ສ່ວນກ່ຽວຂ້ອງກັບເວລາ ຈຶ່ງຖືກຮັກສາໄວ້ໃນລະດັບ crate ແບບຮ່ວມກັນ, ບໍ່ແຍກຕາມ SQL dialect ເປັນ features ແຍກກັນ.

## ວັດແທກ CPU ແຕ່ລະ request

`cpu::CpuMeter` ອ່ານ thread CPU clock ໃນເວລາ start ແລະ end ຂອງ async task. ເວລາ suspend ຢູ່ໃນ wait ເນື້ອຍ ແລະ lock ບໍ່ຖືກຄ່ອນຄ່າ. ກຸ່ມ default ຂອງ hosted service ມີ CPU limit ແຕ່ລະຄັ້ງ 1 ວິນາທີ.

`UsageSlice` ເປັນ record ຄົງຂະໜາດ 128 bytes ທີ່ worker core ເອົາໃຫ້ collector. `user_id` ແມ່ນ stable database user ID ໃນເວລາ auth, ຄ່າ 0 ໝາຍເຖິງບໍ່ມີຂ້າມ. `cpu_ns` ຮັກສາ thread CPU ເປັນ nanoseconds, ບໍ່ລວມຕາມ user ກ່ອນຈຶ່ງ convert. Login role ແລະ diagnostic counts ແບບ microsecond ບໍ່ຖືກຄ່ອນຄ່າ.

## ຕົວຢ່າງການໃຊ້

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

ຟັງຊັນ main() -> Result<(), Error> {
  // ຈັດຕັ້ງ 0 ຖືກ reserve ສຳລັບ system catalog; ຈັດຕັ້ງທຳມະດາຕ້ອງເປັນຄ່າທີ່ບໍ່ແມ່ນ 0.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // ຊ່ວງ left-closed right-open [prefix, strinc(prefix)); ການສັບ full 0xFF prefix ສາມາດ expand ເຖິ່ງປາຍ keyspace.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // ແບບຈຳນວນຂອງ PostgreSQL ຮອງຮັບ NaN ແລະ positive/negative infinity.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // ແບັດຍະໜຸ່ມແບບຄັລຽມ ຮັກສາ columns ທີ່ມີຄວາມກວ້າງກົດ, ແລະ ໃຊ້ bitmap ແຍກກັນເພື່ອບັນທຶກ null values.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## ເວັ້ນໜ້າ

### ຄວາມເປັນຕົວເອກະລັກ ແລະ ສິດທິ

- `OrgId`: ສັນຍາລັກຈັດຕັ້ງແບບ `u64`; `SYS` ແມ່ນ 0, ຖືກ reserve ສຳລັບ system catalog. `check_user` ຈະ reject ຈັດຕັ້ງສະຖາບ.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: ສັນຍາລັກ object ຂອງ catalog ແບບ four-level namespace.
- `RoleScope`: ອຳນາດຈັດການຂອງ role — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. ການກຳນົດນີ້ມີຢູ່ແຕ່ດັ່ງດຽວໃນ codebase; ໃຫ້ `to_u8` / `from_u8` ເພື່ອ encode ແລະ decode metadata.
- `StorageEpoch`: storage epoch. `advance` ໃຊ້ເພື່ອ O(1) truncate ແລະ isolate ເວລາທີ່ expire.
- `PrivFlag`: privilege bits ທີ່ຕົກທັບ `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` ແລະ `MAINTAIN`, ຮອງຮັບ bitwise operations ແລະ `ALL` combination.

### ການຈັດຊັ້ນພື້ນທີ່ເກັບຂໍ້ມູນ

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; hot path default ແມ່ນ `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy` tiering ແລະ write policy; `HOT_ONLY` ເປັນ zero-overhead default; `is_hot_only` ແລະ `allows_write` ເປັນ `const fn`; `Cold` ຫຼື `ReadOnly` ຈະ reject ການຂຽນ.

### ຊ່ວງຂີດ

- `KeyBound`: ຕົວເມືອງ endpoint ສາມແບບ — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: ຊ່ວງ half-open `[begin, end)`; ໃຫ້ `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ແລະ `fingerprint`.
- `strinc`: immediate successor ຂອງ prefix; empty prefix ຫຼື full `0xFF` prefix ຈະ return `None`.

### ເວີຊັນ ແລະ ຂອບເຂດ Key

- `Tso`: 64-bit monotonically increasing timestamp oracle ທີ່ TiKV PD assign (46-bit high physical ms + 18-bit low logical counter); ໃຫ້ `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: ກວດສອບ 24-bit cluster keyspace ID ຂອງ TiKV API v2 (ຂອບເທິງ `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` ອອກ 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` return exclusive upper bound, ປາຍ keyspace ປາຍສຸດຈະ return `[b'y']` ເພື່ອໃຫ້ສອດຄ່ອງກັບ TiKV non-empty `end_key` rule.
- `KeyPrefix`: physical key prefix ແບບ stack-inlined (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); ໃຫ້ `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ແລະ `range`.
- `RootScope`: TiKV cluster-level root isolation scope, ລວມ `Default` (`"anydb"`), `Named` (ຕ້ອງໃຊ້ `named`; ກວດວ່າບໍ່ແມ່ນ empty ແລະ ບໍ່ມີ `'/'`) ແລະ `Id(KeyspaceId)`.

### ຄ່າຕົວເລກ ແລະ ແບບຂໍ້ມູນ

- `PgNumeric`: finite decimals ແລະ `NaN`, `Infinity`, `-Infinity`; sorting ຕາມ PostgreSQL; ຮອງຮັບ parsing, formatting ແລະ round-half-away-from-zero.
- `SqlType`: built-in types 19 ຂອງ PostgreSQL, ແບບ unsigned ແລະ broad extension types (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), ແລະ MariaDB ແລະ Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` ແມ່ນ bidirectional conversion, extension types ຍັງມີ forward/reverse array OID mapping.
- `OidMap`: PostgreSQL native OID ແລະ fixed extension range `EXT_BASE`.

### ໂມເດລຂໍ້ມູນ

- `Datum<'a>`: ການແກ້ລະຫັດແບບ zero-copy ຈາກຂໍ້ຄວາມ, ຊຸດບາຍ ແລະ ຄ່າຕົວເລກ; ຍັງລວມມີ `Date` (ຈຳນວນມື້ນັບຈາກຈຸດເລີ່ມ Unix), `Time` / `TimeTz` (ໄມໂຄວິນາທີ), `Interval`, `Vector`, `Oid` ແລະ `Jsonb`.
- `OwnedDatum`: ເປັນເຈົ້າຂອງຂໍ້ຄວາມ, ຊຸດບາຍ ແລະ ເວັກເຕີ, ສາມາດຍືມຄືນໃຊ້ເປັນ `Datum` ໄດ້.
- ແບບ `interval` ຂອງ PostgreSQL ທີ່ສະແດງດ້ວຍສາມສ່ວນປະກອບຄື ເດືອນ, ມື້ ແລະ ໄມໂຄວິນາທີ; ເດືອນ ແລະ ມື້ເປັນຫຼາຍໜ້າເວລາທີ່ອີງໃສ່ປະຕິທິນ ບໍ່ແມ່ນຄ່າຕົວເລກທີ່ມີໄລຍະເວລາຄົງທີ່.
- ໂຄງສ້າງແບບແຖວທີ່ເກັບຄ່າ 16 ຄ່າໄວ້ໃນ `SmallVec` ໂດຍກົງ.
- ລວມມີບັບເຟີຄໍລຳຄວາມກວ້າງຄົງທີ່, ບິດໄມ້ສະແດງຄ່າວ່າງ ແລະ `SelVec` ສຳລັບການເລືອກແຖວທີ່ກຳລັງໃຊ້ງານ; `SelVec` ຮອງຮັບການເລືອກທັງໝົດ ແລະ ເອກະລັກບິດໄມ້.

### ເວລາໝັດ

- ຫ້າປະເພດການໝົດເວລາ—ຄຳສັ່ງ, ເຟີລ, ການວ່າງງານພາຍໃນເຟີລ, ການລໍຖ້າລັອກ ແລະ ການວ່າງງານຂອງຊ່ວງເວລາ. `sqlstate` ແລະ `message` ສອດຄ່ອງກັບ SQLSTATE ແລະ ຂໍ້ຄວາມຕົ້ນສະບັບຂອງ PostgreSQL 19; `is_fatal` ໃຊ້ແຍກ `ERROR` ອອກຈາກ `FATAL`.
- ຂອບເຂດສູງສຸດແບບເຂັ້ມງວດທີ່ກຳນົດໃນລະດັບອົງກອນ, ຖານຂໍ້ມູນ ຫຼື ບົດບາດ. `strict_multi_org` ໃຫ້ຄ່າເລີ່ມຕົ້ນສຳລັບການແຍກອົງກອນຫຼາຍແຫ່ງ; `0` ໝາຍຄວາມວ່າລະດັບນັ້ນບໍ່ມີຂໍ້ຈຳກັດ. `validate_child` ຈະປະຕິເສດການຕັ້ງຄ່າຂອງລູກທີ່ຜ່ອນຜັນກວ່າລະດັບແມ່; `validate_explicit_set` ຈະປະຕິເສດຄ່າທີ່ຢູ່ນອກຂອບເຂດ ແລະ `0` ທີ່ຖືກຕັ້ງຢ່າງຊັດເຈນເມື່ອລະດັບແມ່ບໍ່ແມ່ນ `0` (ຖ້າຕ້ອງການສືບທອດ ໃຫ້ໃຊ້ `RESET`); `clamp_to` ຈະດຶງການຕັ້ງຄ່າປັດຈຸບັນໃຫ້ເຂັ້ມງວດຂຶ້ນໃນເວລາເຮັດວຽກ ເພື່ອໃຫ້ສອດຄ່ອງກັບຂອບເຂດສູງສຸດຂອງລະດັບແມ່.
- ຄ່າໝົດເວລາທີ່ຊ່ວງເວລາຂໍ; `0` ໝາຍຄວາມວ່າບໍ່ໄດ້ຂໍ ແລະ ບໍ່ສາມາດຂ້າມຂອບເຂດສູງສຸດທີ່ບໍ່ແມ່ນ `0` ໄດ້.
- `resolve` ເລືອກຄ່າທີ່ບໍ່ແມ່ນ `0` ທີ່ນ້ອຍທີ່ສຸດຈາກສີ່ລະດັບຄື ຊ່ວງເວລາ, ອົງກອນ, ຖານຂໍ້ມູນ ແລະ ບົດບາດ; `lock_ttl_cap_ms` ຖືກກຳນົດໂດຍສາມລະດັບຫຼັງເທົ່ານັ້ນ ແລະ ບໍ່ມີຂອບເຂດສູງສຸດແບບທົ່ວໄປໃນລະດັບໂປຣເຊສ.
- `resolve_conn_limit`: ເລືອກຂອບເຂດຈຳນວນການເຊື່ອມຕໍ່ທີ່ມີຜົນບັງຄັບໃຊ້ທີ່ນ້ອຍທີ່ສຸດຈາກລະດັບອົງກອນ, ຖານຂໍ້ມູນ ແລະ ບົດບາດ; `0` ຫຼື ຄ່າຕິດລົບໝາຍຄວາມວ່າລະດັບນັ້ນບໍ່ມີຂອບເຂດ ຫຼື ສືບທອດຈາກລະດັບເທິງ. ຖ້າທັງສາມລະດັບບໍ່ໄດ້ຕັ້ງຂອບເຂດໄວ້, ຈະຄືນຄ່າ `0`.
- ລວມມີເວລາສິ້ນສຸດແບບ `Instant` ສາມກຸ່ມຄື ຄຳສັ່ງ, ເຟີລ ແລະ ລັອກ; ໃຫ້ `effective_deadline`, `remaining_ms`, `remaining_dur` ແລະ `expired_kind`. ເມື່ອເວລາຂັດກັນ, ການໝົດເວລາຂອງລັອກຈະຖືກໃຫ້ສິດກ່ອນ; ການໝົດເວລາຂອງເຟີລຈະເກີດຂຶ້ນກ່ອນ ເພາະລະດັບຂອງມັນເປັນ `FATAL`.

### ຂໍ້ຜິດພາດ ແລະ ເຄື່ອງມືຊ່ວຍ

- ການຈັດປະເພດຂໍ້ຜິດພາດ. `sqlstate` ສອດຄ່ອງກັບ SQLSTATE ຂອງ PostgreSQL, `is_retryable` ກຳນົດຄວາມຂັດແຍ່ງທີ່ສາມາດລອງຄືນໃໝ່ໄດ້, ແລະ `to_pg_diag` ປ່ຽນມັນເປັນຂໍ້ມູນການວິເຄາະສຳລັບການສົ່ງຜ່ານເຄືອຂ່າຍ.
- ການຈັບຄູ່ກັບຟີລດ `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ໃນ `ErrorResponse` ຂອງ PostgreSQL v3; ໃຫ້ `with_detail`, `with_hint`, `with_position`, `with_object` ແລະ ຟັງຊັນສ້າງສຳລັບກໍລະນີຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ.
- `pg_err`: ຄ່າຄົງທີ່ SQLSTATE 269 ຄ່າ ແລະ ແມ່ແບບຂໍ້ຄວາມຂໍ້ຜິດພາດ 3,603 ແມ່ນຖືກສ້າງຈາກ PostgreSQL 19 ໂດຍ `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` ຄົ້ນຫາຂໍ້ຄວາມໂດຍໃຊ້ການຈັບຄູ່ຊິ້ນສ່ວນຕົວອັກສອນຕົ້ນສະບັບ ແລະ ຄືນຄ່າ SQLSTATE.
- `Result<T>`: ຊື່ທາງເລືອກຂອງຜົນລັບທີ່ໃຊ້ `Error` ສະເໝີ.
- `crc32`, `now_us`: ການບັນທຶກຄ່າຢືນຢັນ ແລະ ນາຍົກທີ່ມີຄວາມແມ່ນຍຳລະດັບໄມໂຄວິນາທີ.
