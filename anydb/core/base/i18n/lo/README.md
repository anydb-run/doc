# anydb_base

ປະເພດພື້ນຖານທີ່ທຸກຊັ້ນຂອງ anydb ໃຊ້ຮ່ວມກັນ: ລາຍການລະບຸແຖວ ແລະ ອັບເຈັກ, ບິດສິດ, ໄລຍະຄີ, ຕົວຢັດສະບັບ, ຄ່າຕົວເລກ PostgreSQL, `Datum` ແບບ zero-copy, ການແບ່ງກຸ່ມຂໍ້ມູນແບບຄໍລຳ ແລະ ຂໍ້ຜິດພາດແບບເປັນເອກະພາບ.

ມັນພຽງແຕ່ອາໄສ `anydb_int`, ບໍ່ມີການດຳເນີນ IO. ຊັ້ນເທິງໃຊ້ມັນເພື່ອອະທິບາຍການແຍກແຖວ, ຂອບເຂດພື້ນທີ່ຄີ, ປະເພດອອນລາຍ ແລະ ຄວາມໝາຍຂອງຄວາມລົ້ມເຫຼວ.

`OwnedDatum`, `SqlDecimal` ແລະ ປະເພດຕົວຢັດເວລາຖືກໃຊ້ພ້ອມກັນໂດຍເຄື່ອງຈັກ SQL, ເສັ້ນທາງການເຂົ້າລະຫັດແຖວ `core/tuple` ແລະ ເສັ້ນທາງການຖອດລະຫັດ `kv/tikv`, ດັ່ງນັ້ນ ຄ່າທົດສະຫຼາຍຄວາມແມ່ນຍຳສູງ ແລະ ການອາໄສເວລາຈຶ່ງຖືກແບ່ງປັນໃນລະດັບ crate ໂດຍບໍ່ແຍກຄຸນສົມບັດຕາມ SQL dialect.

## ການນຳໃຊ້

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // ແຖວເລກ 0 ຖືກຈອງໄວ້ສຳລັບໄດເຣັກທໍລີຂອງລະບົບ; ແຖວທາງທຸລະກິດຕ້ອງບໍ່ແມ່ນສູນ.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // ໄລຍະເປີດດ້ານຂວາ [prefix, strinc(prefix)); ຄ່າ prefix 0xFF ທັງໝົດຈະຂະຫຍາຍໄປຈົນຮອດທ້າຍພື້ນທີ່ຄີ.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric ຮອງຮັບ NaN ແລະ ອິນຟິນິຕີທັງບວກ ແລະ ລົບ.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // ການແບ່ງກຸ່ມຂໍ້ມູນແບບຄໍລຳຈະບັນທຶກຄໍລຳທີ່ມີຄວາມກວ້າງຄົງທີ່ ແລະ ໃຊ້ bitmap ຕ່າງຫາກເພື່ອບັນທຶກຄ່າ null.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## ເວັ້ນໜ້າ

### ລາຍການລະບຸ ແລະ ສິດ

- `TenantId`: ລາຍການລະບຸແຖວ `u64`, `SYS` ແມ່ນ 0 ແລະ ຖືກຈອງໄວ້ສຳລັບໄດເຣັກທໍລີຂອງລະບົບ; `check_user` ຈະປະຕິເສດແຖວລະບົບ.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: ລາຍການລະບຸອັບເຈັກໄດເຣັກທໍລີ 4 ລະດັບ ແລະ ອັບເຈັກໄດເຣັກທໍລີ (`ScopeId` ໃຊ້ສຳລັບການແຍກທາງດ້ານໜ້າຂອງແມ່ແບບແບບແບ່ງປັນໃນ Mode A, `ColId` ຍັງໃຊ້ເປັນ Fory Tag ID ດ້ວຍ).
- `RoleScope`: ຂອບເຂດການບໍລິຫານຂອງບົດບາດ, `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`, ມີນິຍາມພຽງໜຶ່ງດຽວໃນທັງໝົດໂຄງສ້າງ, `to_u8` / `from_u8` ສຳລັບການເຂົ້າ-ຖອດລະຫັດ metadata.
- `StorageEpoch`: ຍຸກສະໄໝຂອງພື້ນທີ່ເກັບ, `advance` ໃຊ້ສຳລັບການຕັດອອກແບບ O(1) ແລະ ການແຍກງານເກົ່າອອກ.
- `PrivFlag`: ບິດສິດ `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`, ຮອງຮັບການດຳເນີນການທາງບິດ ແລະ ການລວມ `ALL`.

### ການຈັດຊັ້ນພື້ນທີ່ເກັບ

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; ເສັ້ນທາງທີ່ໃຊ້ງານໜັກໂດຍປົກກະຕິແມ່ນ `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: ການຈັດຊັ້ນ ແລະ ນະໂຍບາຍການຂຽນຂອງ `Copy`; `HOT_ONLY` ແມ່ນຄ່າເລີ່ມຕົ້ນທີ່ບໍ່ມີຄ່າໃຊ້ຈ່າຍເພີ່ມ, `is_hot_only` ແລະ `allows_write` ເປັນ `const fn`; `Cold` ຫຼື `ReadOnly` ຈະປະຕິເສດການຂຽນທັງໝົດ.

### ໄລຍະຄີ

- `KeyBound`: ຈຸດສິ້ນສາມປະເພດຄື `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: ໄລຍະເປີດດ້ານຂວາ `[begin, end)`, ມີ `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ແລະ `fingerprint`.
- `strinc`: ຄ່າທີ່ຢູ່ຕໍ່ຈາກ prefix ທັນທີ; ຖ້າ prefix ວ່າງເປົ່າ ຫຼື ເປັນ `0xFF` ທັງໝົດຈະສົ່ງຄືນ `None`.

### ສະບັບ ແລະ ພື້ນທີ່ຄີ

- `Tso`: Timestamp Oracle ແບບເພີ່ມຂຶ້ນຕາມເວລາຂະໜາດ 64 ບິດທີ່ TiKV PD ຈັດສັນ (46 ບິດເທິງເປັນມິນິວິນາທີທາງກາຍະພາບ + 18 ບິດລຸ່ມເປັນຕົວນັບທາງເລກ), ມີ `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: ກວດສອບ keyspace ID ຂອງຄລັສເຕີຂະໜາດ 24-bit ຂອງ TiKV API v2 (ຄ່າສູງສຸດ `MAX_KEYSPACE_ID = 0x00FF_FFFF`), `api_v2_prefix` ສົ່ງຄ່າ 4 ໄບ `[b'x', b2, b1, b0]`; `api_v2_upper_bound` ໃຫ້ຂອບເຂດເທິງແບບບໍ່ລວມ, ແລະ keyspace ສຸດທ້າຍຈະສົ່ງ `[b'y']` ເພື່ອໃຫ້ກົງກັບກົດ `end_key` ທີ່ບໍ່ວ່າງເປົ່າຂອງ TiKV.
- `KeyPrefix`: prefix ຄີທາງກາຍະພາບທີ່ເກັບໄວ້ໃນສະແຕັກ (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), ມີ `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ແລະ `range`.
- `RootScope`: ຂອບເຂດການແຍກລະດັບຮາກຂອງຄລັສເຕີ TiKV, ປະກອບມີ `Default` (`"anydb"`), `Named` (ສ້າງໂດຍ `named` ແລະ ກວດສອບວ່າບໍ່ວ່າງເປົ່າ ແລະ ບໍ່ມີ `'/'`) ແລະ `Id(KeyspaceId)`.

### ຄ່າຕົວເລກ ແລະ ປະເພດ

- `PgNumeric`: ຄ່າທົດສະຫຼາຍແບບມີຂອບເຂດ ພ້ອມ `NaN`, `Infinity`, `-Infinity`; ການຈັດລຽງເປັນໄປຕາມ PostgreSQL; ຮອງຮັບການວິເຄາະ, ການຈັດຮູບແບບ ແລະ ການປັດເລກແບບ half-away-from-zero.
- `SqlType`: ປະເພດພາຍໃນ PostgreSQL 19, ປະເພດຂະຫຍາຍແບບບໍ່ມີສັນຍາລັກ ແລະ ມີຄວາມກວ້າງສູງ (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), ພ້ອມທັງ `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` ຂອງ MariaDB ແລະ Oracle; `oid` / `from_oid` ເຊື່ອມຕໍ່ສອງທາງ, ແລະ ປະເພດຂະຫຍາຍຍັງມີການແບບທາງກັບຂອງ OID ແບບອາເຣ ດ້ວຍ.
- `OidMap`: OID ດັ້ງເດີມຂອງ PostgreSQL ແລະ ໄລຍະຂະຫຍາຍຄົງທີ່ `EXT_BASE`.

### ແບບຈຳລອງຂໍ້ມູນ

- `Datum<'a>`: ຍືມຂໍ້ຄວາມ, ຊຸດໄບ ແລະ ຄ່າຕົວເລກ ເພື່ອຖອດລະຫັດແບບ zero-copy; ຍັງມີ `Date` (ຈຳນວນມື້ນັບຈາກ Unix epoch), `Time` / `TimeTz` (ໄມໂຄຣວິນາທີ), `Interval`, `Vector`, `Oid` ແລະ `Jsonb`.
- `OwnedDatum`: ເປັນເຈົ້າຂອງຂໍ້ຄວາມ, ຊຸດໄບ ແລະ ແຖວ; ສາມາດຍືມຄືນໃໝ່ເປັນ `Datum` ໄດ້.
- `PgInterval`: ການສະແດງ `interval` ຂອງ PostgreSQL ໃນສາມສ່ວນຄື ເດືອນ, ມື້ ແລະ ໄມໂຄຣວິນາທີ; ເດືອນ ແລະ ມື້ເປັນປະລິມານຕາມປະຕິທິນ ບໍ່ແມ່ນໄລຍະເວລາຄົງທີ່.
- `RowSlice<'a>`: ແຖວທີ່ `SmallVec` ເກັບຄ່າ 16 ຄ່າແບບ inline.
- `BatchChunk`: ບັບເຟີຖັນຄວາມກວ້າງຄົງທີ່, ບິດແມັບຄ່າຫວ່າງ ແລະ ການເລືອກແຖວທີ່ເຄື່ອນໄຫວດ້ວຍ `SelVec`; `SelVec` ຮອງຮັບການເລືອກທັງໝົດ ແລະ ບິດແມັບ.

### ເວລາໝົດ

- `TimeoutKind`: ເວລາໝົດ 5 ປະເພດ ຄື ຄຳສັ່ງ, ທຣານແຊັກຊັນ, ການຫວ່າງເວລາພາຍໃນທຣານແຊັກຊັນ, ການລໍຖ້າລັອກ ແລະ ການຫວ່າງເວລາຂອງເຊສຊັນ; `sqlstate` ແລະ `message` ສອດຄ່ອງກັບ SQLSTATE ແລະ ຂໍ້ຄວາມຕົ້ນສະບັບຂອງ PostgreSQL 19, ສ່ວນ `is_fatal` ແຍກ `ERROR` ອອກຈາກ `FATAL`.
- `TimeoutCeiling`: ຂອບເຂດສູງສຸດແບບບັງຄັບທີ່ກຳນົດໂດຍລະດັບໃດໜຶ່ງ ຄື ຜູ້ເຊົ່າ, ຖານຂໍ້ມູນ ຫຼື ບົດບາດ, `strict_multi_tenant` ກຳນົດຄ່າເລີ່ມຕົ້ນສຳລັບການແຍກຜູ້ເຊົ່າຫຼາຍລາຍ; `0` ໝາຍຄວາມວ່າລະດັບນັ້ນບໍ່ຈຳກັດ. `validate_child` ປະຕິເສດການຕັ້ງຄ່າຂອງລະດັບລູກທີ່ກວ້າງກວ່າລະດັບພໍ່ແມ່, `validate_explicit_set` ປະຕິເສດທັງຄ່າທີ່ເກີນຂອບເຂດ ແລະ `0` ທີ່ກຳນົດຢ່າງຊັດເຈນ ເມື່ອລະດັບພໍ່ແມ່ບໍ່ເປັນສູນ (ໃຫ້ໃຊ້ `RESET` ເພື່ອສືບທອດແທນ), ສ່ວນ `clamp_to` ຈະຮັດກຸມການຕັ້ງຄ່າທີ່ມີຢູ່ໃຫ້ຕາມລະດັບພໍ່ແມ່ໃນຂະນະທີ່ເຮັດວຽກ.
- `TimeoutCfg`: ຄ່າເວລາໝົດທີ່ເຊສຊັນຮ້ອງຂໍ, `0` ໝາຍຄວາມວ່າບໍ່ໄດ້ຮ້ອງຂໍ, ບໍ່ສາມາດຂ້າມຂອບເຂດສູງສຸດທີ່ບໍ່ເປັນສູນໄດ້.
- `EffectiveTimeout`: `resolve` ເລືອກຄ່ານ້ອຍທີ່ສຸດທີ່ບໍ່ເປັນສູນຈາກສີ່ລະດັບ ຄື ຄຳຮ້ອງຂໍຂອງເຊສຊັນ, ຜູ້ເຊົ່າ, ຖານຂໍ້ມູນ ແລະ ບົດບາດ; `lock_ttl_cap_ms` ກຳນົດໂດຍສາມລະດັບຫຼັງເທົ່ານັ້ນ, ບໍ່ມີຂອບເຂດສູງສຸດລະດັບໂປຣເຊສ.
- `resolve_conn_limit`: ເລືອກຂອບເຂດການເຊື່ອມຕໍ່ທີ່ມີຜົນນ້ອຍທີ່ສຸດຈາກສາມລະດັບ ຄື ຜູ້ເຊົ່າ, ຖານຂໍ້ມູນ ແລະ ບົດບາດ, `0` ແລະ ຄ່າລົບໝາຍຄວາມວ່າລະດັບນັ້ນບໍ່ຈຳກັດ ຫຼື ສືບທອດ, ຖ້າທັງສາມລະດັບບໍ່ຈຳກັດຈະສົ່ງຄືນ `0`.
- `TimeoutBudget`: ເວລາສິ້ນສຸດ `Instant` ສາມກຸ່ມ ຄື ຄຳສັ່ງ, ທຣານແຊັກຊັນ ແລະ ລັອກ, ມີ `effective_deadline`, `remaining_ms`, `remaining_dur` ແລະ `expired_kind`; ເມື່ອຄະແນນເທົ່າກັນ ລັອກຈະມາກ່ອນ, ສ່ວນເວລາໝົດຂອງທຣານແຊັກຊັນຈະຖືກລາຍງານກ່ອນເນື່ອງຈາກເປັນ `FATAL`.

### ຂໍ້ຜິດພາດ ແລະ ເຄື່ອງມື

- `Error`: ຂໍ້ຜິດພາດທີ່ຈັດປະເພດແລ້ວ, `sqlstate` ແມັບກັບ PostgreSQL SQLSTATE, `is_retryable` ກຳນົດຂໍ້ຂັດແຍ່ງທີ່ລອງໃໝ່ໄດ້, `to_pg_diag` ແປງເປັນການວິນິດໄສອອນລາຍ.
- `PgDiag`: ແມັບກັບຟິວດ໌ `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ຂອງ `ErrorResponse` PostgreSQL v3, ມີ `with_detail`, `with_hint`, `with_position`, `with_object` ແລະ ໂຕສ້າງຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ.
- `pg_err`: ຄ່າຄົງທີ່ SQLSTATE ຈຳນວນ 269 ແລະ ແມ່ແບບຂໍ້ຜິດພາດ 3603 ລາຍການທີ່ສ້າງຈາກ PostgreSQL 19 ໂດຍ `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` ຈັບຄູ່ຂໍ້ຄວາມຕາມສ່ວນຂໍ້ຄວາມແບບ literal ແລະ ສົ່ງຄືນ SQLSTATE.
- `Result<T>`: ຊື່ປະເພດຜົນລັບທີ່ໃຊ້ `Error` ຄົງທີ່.
- `crc32`, `now_us`: ການກວດສອບບັນທຶກ ແລະ ໂມງຄວາມລະອຽດຕ່ຳລະດັບໄມໂຄຣວິນາທີ.
