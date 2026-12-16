# anydb_base

ປະເພດພື້ນຖານທີ່ແບ່ງປັນໃນທຸກຊັ້ນຂອງ anydb: ລະຫັດລະບຸ org ແລະ object, ບິດສິດທິພິເສດ, ໄລຍະຄีย์, ປ້າມເວີຊັນ, ຕົວເລກ PostgreSQL, `Datum` ແບບ zero-copy, ກຸ່ມຂໍ້ມູນຍ່ອຍແບບຄອລຸມນ໌, ແລະ ຂໍ້ຜິດພາດແບບເອກະພາບ.

ມັນຂຶ້ນກັບພຽງແຕ່ `anydb_int` ແລະ ບໍ່ເຮັດ I/O ໃດໆ. ຊັ້ນເທິງໃຊ້ມັນເພື່ອອະທິບາຍການແຍກຕົວຂອງ org, ຂອບເຂດ keyspace, ປະເພດຂໍ້ມູນສື່ສານ, ແລະ ຄວາມໝາຍຂອງຄວາມລົ້ມເຫຼວ.

`OwnedDatum`, `SqlDecimal`, ແລະ ປະເພດ timestamp ຖືກໃຊ້ພ້ອມກັນໂດຍ SQL engine, ການເຂົ້າລະຫັດແຖວຂອງ `core/tuple`, ແລະ ເສັ້ນທາງການດີໂຄດຂອງ `kv/tikv`. ດັ່ງນັ້ນ, ການຂຶ້ນກັບຕົວເລກສ່ວນພັດຄວາມແມ່ນຍຳສູງ ແລະ ເວລາຈຶ່ງຍັງຄົງຖືກແບ່ງປັນຢູ່ລະດັບ crate ແລະ ບໍ່ໄດ້ແຍກອອກເປັນ feature ຕາມແຕ່ລະ SQL dialect.

## ການນຳໃຊ້

```rust
use std::str::FromStr;

ໃຊ້ anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

ຟັງຊັນ main() -> Result<(), Error> {
  // Org 0 ຖືກຈອງໄວ້ສຳລັບລະບົບຄາຕາລັກ; ອົງການທຸລະກິດຕ້ອງບໍ່ເປັນສູນ.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // ໄລຍະເຄິ່ງເປີດ [prefix, strinc(prefix)); ຄ່າ prefix ທີ່ເປັນ 0xFF ທັງໝົດຈະຂະຫຍາຍໄປຈົນຮອດທ້າຍ keyspace.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric ຮອງຮັບ NaN ແລະ ຄ່າອະນັນບວກ/ລົບ.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Micro-batch ແບບຄລຸມນ໌ຈະເກັບຄລຸມນ໌ທີ່ມີຄວາມກວ້າງຄົງທີ່ ແລະ ໃຊ້ bitmap ຕ່າງຫາກເພື່ອບັນທຶກຄ່າ null.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## ເວັ້ນໜ້າ

### ຕົວຕົນ ແລະ ສິດທິ

- `OrgId`: ລະຫັດລະບຸອົງການປະເພດ `u64`; `SYS` ແມ່ນ 0 ແລະ ຖືກຈອງໄວ້ສຳລັບລະບົບຄາຕາລັກ. `check_user` ປະຕິເສດອົງການລະບົບ.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: ລະຫັດລະບຸວັດຖຸໃນ namespace ສີ່ລະດັບ ແລະ ຄາຕາລັກ (`ScopeId` ໃຫ້ການແຍກຕົວເລີ່ມຕົ້ນສຳລັບແມ່ແບບແບ່ງປັນຂອງ Mode A; `ColId` ຍັງໃຊ້ເປັນ Fory Tag ID ອີກດ້ວຍ).
- `RoleScope`: ຂອບເຂດການບໍລິຫານຂອງບົດບາດ — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. ມັນເປັນນິຍາມດຽວກັນທົ່ວທັງ repository; `to_u8` / `from_u8` ຖືກຈັດສຳລັບການເຂົ້າລະຫັດ ແລະ ດີເຂົ້າລະຫັດ metadata.
- `StorageEpoch`: ລຸ້ນຂອງພື້ນທີ່ເກັບຂໍ້ມູນ. `advance` ຖືກໃຊ້ສຳລັບການຕັດທ້າຍແບບ O(1) ແລະ ເພື່ອແຍກງານທີ່ເກົ່າອອກ.
- `PrivFlag`: ບິດສິດທິສຳລັບ `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, ແລະ `MAINTAIN`, ໂດຍມີການຮອງຮັບການດຳເນີນການແບບ bitwise ແລະ ການລວມກັນຂອງ `ALL`.

### ການຈັດຊັ້ນພື້ນທີ່ເກັບຂໍ້ມູນ

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; ເສັ້ນທາງ hot ມີຄ່າເລີ່ມຕົ້ນເປັນ `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: ການວາງຊັ້ນ ແລະ ນະໂຍບາຍການຂຽນສຳລັບ `Copy`; `HOT_ONLY` ເປັນຄ່າເລີ່ມຕົ້ນທີ່ບໍ່ມີ overhead; `is_hot_only` ແລະ `allows_write` ເປັນ `const fn`; `Cold` ຫຼື `ReadOnly` ທັງສອງຈະປະຕິເສດການຂຽນ.

### ຊ່ວງ Key

- `KeyBound`: ສາກສິ້ນສຸດ 3 ແບບ — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: ໄລຍະເປີດດ້ານເທິງ `[begin, end)`; ຫ້າວ `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, ແລະ `fingerprint`.
- `strinc`: ຄ່າຕົວຫຼັກທີ່ຕາມຫຼັງ prefix ຕໍ່; ສົ່ງຄືນ `None` ສຳລັບ prefix ເປົ່າ ຫຼື prefix ທີ່ມີແຕ່ `0xFF`.

### ເວີຊັນ ແລະ ຂອບເຂດ Key

- `Tso`: Timestamp Oracle ແບບ monotonic 64-bit ທີ່ TiKV PD ຈັດສັນໃຫ້ (46 ບິດອັນດັບສູງສຳລັບ physical-millisecond + 18 ບິດອັນດັບຕ່ຳສຳລັບ logical-counter); ຫ້າວ `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: ກວດສອບ keyspace ID ຂອງ cluster ແບບ 24-bit ສຳລັບ TiKV API v2 (ຂອບເຂດເທິງ `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` ສົ່ງຄືນ 4 ໄບຕ້ `[b'x', b2, b1, b0]`; `api_v2_upper_bound` ໃຫ້ຂອບເຂດເທິງແບບບໍ່ລວມ, ໂດຍສົ່ງຄືນ `[b'y']` ສຳລັບ keyspace ສຸດທ້າຍເພື່ອໃຫ້ກົງກັບກົດ `end_key` ທີ່ບໍ່ເປົ່າຂອງ TiKV.
- `KeyPrefix`: prefix ຂອງ physical key ໃນ inline stack (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); ຫ້າວ `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, ແລະ `range`.
- `RootScope`: ຂອບເຂດການແຍກຂໍ້ມູນລະດັບ root ຂອງ TiKV cluster, ປະກອບມີ `Default` (`"anydb"`), `Named` (ສ້າງດ້ວຍ `named`; ກວດສອບວ່າບໍ່ເປົ່າ ແລະ ບໍ່ມີ `'/'`), ແລະ `Id(KeyspaceId)`.

### ຄ່າຕົວເລກ ແລະ ແບບຂໍ້ມູນ

- `PgNumeric`: ຈຳນວນທົດສົມທີ່ມີຄ່າຈຳກັດ ພ້ອມ `NaN`, `Infinity`, `-Infinity`; ການຈັດລຽງອັນ
- `SqlType`: ປະເພດຂໍ້ມູນພາຍໃນຂອງ PostgreSQL 19, ປະເພດຂະຫຍາຍແບບບໍ່ມີເຄື່ອງໝາຍ ແລະ ແບບກວ້າງ (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), ບວກກັບ `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` ຂອງ MariaDB ແລະ Oracle; `oid` / `from_oid` ເປັນແບບສອງທິດທາງ, ແລະ ປະເພດຂະຫຍາຍຍັງລວມມີການຈັບຄູ່ array-OID ທັງແບບໄປຂ້າງໜ້າ ແລະ ຍ້ອນກັບ.
- `OidMap`: OID ດັ້ງເດີມຂອງ PostgreSQL ແລະ ຂອບເຂດຂອງສ່ວນຂະຫຍາຍທີ່ກຳນົດຄົງທີ່ `EXT_BASE`.

### ໂມເດລຂໍ້ມູນ

- `Datum<'a>`: ຍືມຂໍ້ມູນຂໍ້ຄວາມ, ສະຕຣິງໄບຕ໌ ແລະ ຄ່າຕົວເລກມາໃຊ້ໃນການດີໂຄດໂດຍບໍ່ມີການກັອບປີ້; ຍັງລວມມີ `Date` (ຈຳນວນມື້ນັບແຕ່ Unix epoch), `Time` / `TimeTz` (ໄມໂຄຣວິນາທີ), `Interval`, `Vector`, `Oid`, ແລະ `Jsonb`.
- `OwnedDatum`: ເປັນເຈົ້າຂອງຂໍ້ມູນຂໍ້ຄວາມ, ສະຕຣິງໄບຕ໌ ແລະ ເວັກເຕີ, ແລະ ສາມາດຢືມຄືນໃໝ່ເປັນ `Datum` ໄດ້.
- `PgInterval`: ການສະແດງຄ່າ `interval` ຂອງ PostgreSQL ໃນຮູບແບບ 3 ສ່ວນປະກອບ ແບ່ງຕາມເດືອນ, ມື້ ແລະ ໄມໂຄຣວິນາທີ, ໂດຍເດືອນ ແລະ ມື້ເປັນປະລິມານທີ່ອີງໃສ່ປະຕິທິນ ບໍ່ແມ່ນໄລຍະເວລາຄົງທີ່.
- `RowSlice<'a>`: ແຖວທີ່ເກັບຄ່າ 16 ຄ່າໄວ້ແບບ inline ໃນ `SmallVec`.
- `BatchChunk`: ບັບເຟີຄໍລຳຄວາມກວ້າງຄົງທີ່, ບິດໂມເດຄ່າ null ແລະ `SelVec` ສຳລັບການເລືອກແຖວທີ່ເຮັດວຽກ; `SelVec` ຮອງຮັບການເລືອກທັງໝົດ ແລະ ລາຍລັກອັກສາງບິດ.

### ເວລາໝັດ

- `TimeoutKind`: ປະເພດເວລາໝັດ 5 ປະເພດ—ຄຳສັ່ງ, ການທົບຖົງ, ດຽງດາຍໃນການທົບຖົງ, ການລໍຖ້າລັອກ ແລະ ຊ່ວງເວລາດຽງດາຍ. `sqlstate` ແລະ `message` ກົງກັບ SQLSTATE ແລະ ຂໍ້ຄວາມຕົ້ນສະບັບຂອງ PostgreSQL 19; `is_fatal` ໃຊ້ແຍກ `ERROR` ອອກຈາກ `FATAL`.
- `TimeoutCeiling`: ຂອບເຂດສູງສຸດແບບເຂັ້ມງວດທີ່ກຳນົດໃນລະດັບອົງກອນ, ຖານຂໍ້ມູນ ຫຼື ໜ້າທີ່. `strict_multi_org` ກຳນົດຄ່າເລີ່ມຕົ້ນສຳລັບການແຍກຂໍ້ມູນແບບຫຼາຍອົງກອນ; `0` ໝາຍຄວາມວ່າບໍ່ມີຂອບເຂດໃນລະດັບນັ້ນ. `validate_child` ປະຕິເສດການຕັ້ງຄ່າໃນລະດັບລູກທີ່ຜ່ອນຜັນກວ່າລະດັບແມ່; `validate_explicit_set` ປະຕິເສດທັງຄ່າທີ່ຢູ່ນອກໄລຍະ ແລະ ການກຳນົດ `0` ໂດຍຊັດເຈນ ເມື່ອລະດັບແມ່ມີຄ່າບໍ່ເປັນສູນ (ໃຊ້ `RESET` ເພື່ອຮັບຄ່າຈາກແມ່ແທນ); `clamp_to` ຈະດຶງການຕັ້ງຄ່າທີ່ມີຢູ່ໃຫ້ເຂັ້ມງວດຂຶ້ນຕາມຂອບເຂດສູງສຸດຂອງລະດັບແມ່ໃນຂະນະເຮັດວຽກ.
- `TimeoutCfg`: ຄ່າເວລາໝັດທີ່ຊ່ວງເວລາຂໍ; `0` ໝາຍຄວາມວ່າບໍ່ໄດ້ຂໍ ແລະ ບໍ່ສາມາດຂ້າມຂອບເຂດສູງສຸດທີ່ບໍ່ເປັນສູນໄດ້.
- `EffectiveTimeout`: `resolve` ເລືອກຄ່າທີ່ນ້ອຍທີ່ສຸດທີ່ບໍ່ເປັນສູນຈາກທັງ 4 ລະດັບ ເຊິ່ງປະກອບດ້ວຍຄ່າທີ່ຊ່ວງເວລາຂໍ, ອົງກອນ, ຖານຂໍ້ມູນ ແລະ ໜ້າທີ່; `lock_ttl_cap_ms` ຖືກກຳນົດຈາກສາມລະດັບຫຼັງເທົ່ານັ້ນ ໂດຍບໍ່ມີຂອບເຂດສູງສຸດແບບທົ່ວໄປໃນລະດັບໂປຣເຊສ.
- `resolve_conn_limit`: ເລືອກຂອບເຂດການເຊື່ອມຕໍ່ທີ່ມີຜົນບັງຄັບໃຊ້ທີ່ນ້ອຍທີ່ສຸດໃນບັນດາລະດັບອົງກອນ, ຖານຂໍ້ມູນ ແລະ ໜ້າທີ່; `0` ຫຼື ຄ່າຕິດລົບໝາຍຄວາມວ່າບໍ່ມີຂອບເຂດ ຫຼື ໃຫ້ຮັບຄ່າຈາກລະດັບນັ້ນ. ຖ້າບໍ່ມີລະດັບໃດຈາກທັງ 3 ກຳນົດຂອບເຂດ, ຈະຄືນຄ່າ `0`.
- `TimeoutBudget`: ຊຸດຂອງເວລາໝົດ `Instant` ສາມຊຸດສຳລັບຄຳສັ່ງ, ການທົບຖົງ ແລະ ລັອກ, ໂດຍສະແດງ `effective_deadline`, `remaining_ms`, `remaining_dur` ແລະ `expired_kind`. ຖ້າຄ່າເທົ່າກັນ, ເວລາໝັດຂອງລັອກຈະຖືກໃຫ້ສິດກ່ອນ; ເວລາໝັດຂອງການທົບຖົງຈະຖືກສະແດງກ່ອນເພາະເປັນ `FATAL`.

### ຂໍ້ຜິດພາດ ແລະ ເຄື່ອງມືຊ່ວຍ

- `Error`: ຂໍ້ຜິດພາດທີ່ຖືກຈັດປະເພດ. `sqlstate` ກົງກັບ SQLSTATE ຂອງ PostgreSQL, `is_retryable` ກຳນົດຄວາມຂັດແຍ່ງທີ່ສາມາດລອງຄົນໃໝ່ໄດ້ ແລະ `to_pg_diag` ປ່ຽນຄ່າເປັນຂໍ້ມູນແຈ້ງເຕືອນສຳລັບການສົ່ງຜ່ານເຄືອຂ່າຍ.
- `PgDiag`: ການຈັບຄູ່ຟີລດ `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ຂອງ `ErrorResponse` ເວີຊັນ 3 ຂອງ PostgreSQL; ມີ `with_detail`, `with_hint`, `with_position`, `with_object` ແລະ ຟັງຊັນສ້າງຄ່າສຳລັບກໍລະນີຂໍ້ຜິດພາດທົ່ວໄປ.
- `pg_err`: ຄ່າຄົງທີ່ SQLSTATE ຈຳນວນ 269 ແລະ ແມ່ແບບຂໍ້ຄວາມຂໍ້ຜິດພາດ 3,603 ອັນ ທີ່ສ້າງຈາກ PostgreSQL 19 ໂດຍ `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` ຈັບຄູ່ຂໍ້ຄວາມດ້ວຍສ່ວນຂໍ້ຄວາມຕາມຕົວອັກສອນ ແລະ ສົ່ງຄືນຄ່າ SQLSTATE.
- `Result<T>`: ຊື່ກຳນົດຜົນລັບທີ່ໃຊ້ `Error` ສະເໝີ.
- `crc32`, `now_us`: ບັນທຶກຄ່າ checksum ແລະ ໂມງທີ່ມີຄວາມລະອຽດລະດັບໄມໂຄວິນາທີ.
