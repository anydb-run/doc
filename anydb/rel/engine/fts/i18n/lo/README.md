# anydb_fts

ຄວາມສາມາດລະດັບຍ່ອຍສາມຢ່າງຂອງ anydb: ການຄົ້ນຫາເນື້ອຫາເຕັມ, ຄວາມປອດໄພລະດັບແຖວ ແລະ ການແຈ້ງເຕືອນເຫດການຄລັສເຕີ.

ລະບົບຍ່ອຍສາມຂໍ້ເປັນເອກະລາດຈາກກັນ ແລະ ລ້ວນອອກແບບຕາມຫຼັກການເຈົ້າຂອງດຽວ: ຊ່ວນ, ແຄຊເຄື່ອງແຜນ ແລະ ຄືບຈັດເກັບບໍ່ແບ່ງປັນຂ້າມເທຣດ; ຂ້າມຄົງຕ້ອງສົ່ງຂໍ້ຄວາມຜ່ານ `hio_mesh` ເທົ່ານັ້ນ.

## ການຄົ້ນຫາເນື້ອຫາເຕັມ

`TsVector` ຈັດເກັບ token, ຕຳແໜ່ງ ແລະ ນ້ຳໜັກ ທີ່ຈັດລຽງຕາມລຳດັບພາສາສາດ; `TsQuery` ຮອງຮັບ `&`, `|`, `!` ແລະ ຄຳປະໂຄວັນຕຳແໜ່ງ `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

ການຄັດເລືອກພາສາອັງກິດຈະຕັດຄຳທີ່ບໍ່ສຳຄັນອອກ ແຕ່ການນັບຕຳແໜ່ງໄປຕໍ່ເນື່ອງເປັນປົກກະຕິ, ດັ່ງນັ້ນໄລຍະຫ່າງຂອງຄຳປະໂຄວັນທີ່ຂ້າມຄຳທີ່ບໍ່ສຳຄັນຈຶ່ງຄືກັນກັບ PostgreSQL. ການແຍກຄຳປະກອບສຳເລັດແຕ່ ASCII ໂຕໜ້ອຍ; ຕົວອັກສອນຫຼາຍ byte ຖືກຮັກສາໄວ້ຕາມ byte ເດີມ.

ດັດຊະນີກັບກັບບໍ່ໄດ້ເອົາ posting list ທັງໝົດໄວ້ໃນ key ດຽວ. ທຸກແຖວແບ່ງປັນ prefix `t{phys}_i{idx}{scope}`, `ShardedGin::with_prefix` ອະນຸຍາດໃຫ້ engine ທີ່ບໍ່ແມ່ນ SQL ປ່ຽນໄປໃຊ້ prefix ແບບເຫດການ `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || u48 shard`: shard ທີ່ຖືກບີບອັດ, ຄ່າເປັນ `roaring::RoaringBitmap`, ແຕ່ລະ shard ມີ document offset ຫຼາຍສຸດ `2^16`.
- `\x02 || doc_id`: ແຖວແໜ້ນຈາກ document ໄປຫາ handle; `\x03 || ປະເພດ || handle`: ຈາກ handle ໄປຫາໂຄ້ງ document.
- `\x04 || token || \x01 || doc_id`: ຄ່າຕັກມິງການຂຽນອອນໄລນ໌ `+1` / `-1`.
- `\x06 || doc_id`: `tsvector` ເຕັມຮູບ, ອ່ານສະເພາະເມື່ອກວດກາຄຳປະໂຄວັນ ຫຼື ການຈັດລຽງແບບແມ່ນຍຳ.
- `\x07 || doc_id`: ແຖວສະຖິຕິ BM25, ຊ່ອງໄວ້ຄວາມຍາວຂອງ document ແລະ ຄວາມຖີ່ຂອງ token ແຕ່ລະຄຳ, ການຈັດລຽງບໍ່ຕ້ອງອ່ານ vector ເຕັມອີກ.

ໂຄ້ງ document ຖືກຈັດສັນໂດຍລຳດັບ `GinDoc` ຂອງ `anydb_autoid`; ການເປີດໃໝ່, ການລຶບ ແລະ ການບີບອັດບໍ່ເຮັດໃຫ້ຄ່າຫຼຸດກັບຄືນ.

ການຄິດໄລ່ຄ່າ boolean ຈະສັງເຄາະຄຳຖາມເປັນໂປຣແກຣມ suffix ກ່ອນ ແລ້ວດຳເນີນການແບບ iterative, ບໍ່ສ້າງ future ແບບ boxed ສຳລັບໂນດແຕ່ລະຂໍ້. `Not` ໃຊ້ການສະແກນ complement ແບບ streaming ຕາມແຖວ document, ບໍ່ຈຳເປັນຕ້ອງ materialize document ທັງໝົດກ່ອນ; ຕົວແລກຂອງ `And` ຈະຖືກຫັກອອກຈາກຜົນຂອງຕົວກ່ອນໜ້າໂດຍກົງ. ການປີ້ນຄ່າຄຳປະໂຄວັນ ແລະ ການປີ້ນຄ່າທີ່ມີນ້ຳໜັກຍັງຕ້ອງກວດກາຕາມຕຳແໜ່ງ ຫຼື ນ້ຳໜັກແບບແມ່ນຍຳ, ດັ່ງນັ້ນຈຶ່ງຮັກສາຊຸດຜູ້ສະໝັກທັງໝົດໄວ້ ແລະ ໃຫ້ການກວດກາກັບຕາຕະລາງເປັນຜູ້ຫຼຸດ. ການກວດກາກັບຕາຕະລາງຈະອ່ານ vector ແລະ handle ເປັນໜ້າຕາມ `SCAN_PAGE`; ຄຳຖາມທີ່ກວ້າງຈະບໍ່ເຮັດໃຫ້ vector ທັງໝົດຢູ່ໃນ memory ພ້ອມກັນ.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

ສະພາບແວດລ້ອມການຜະລິດໃຊ້ `TiKvGinStore` ເພື່ອເຊື່ອມ `GinStore` ເຂົ້າກັບ `SqlTxn` ປັດຈຸບັນ; ທຸກວິທີການອ່ານ-ຂຽນຈະກວດສອບ ແລະ ໃຊ້ `TimeoutBudget` ຂອງຜູ້ເອີ້ນກ່ອນ, ງົບປະມານທີ່ຜ່ານກຳນົດຈະສົ່ງຄືນ `Error::Timeout` ກ່ອນສົ່ງຄຳຮ້ອງຂໍແບບ batch. ການຈັດການສ່ວນທີ່ເຫຼືອຂອງ `GinStore` ສາມາດນຳໃຊ້ສຳລັບການເຊື່ອງ ແລະ ການທົດສອບ.

## ຄວາມປອດໄພລະດັບແຖວ

`RlsPolicy` ສອດຄ່ອງກັບແຖວໜຶ່ງຂອງ `pg_policy`. `RlsPlanner::compile` ຈະສັງເຄາະ `RlsRequest` ໜຶ່ງເປັນ `using`, `check`, ປ້ອງກັ້ນຄວາມປອດໄພ ແລະ key ຂອງ plan cache.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

ກົດເກນການລວມຕາມ PostgreSQL: ນະໂຍບາຍ `PERMISSIVE` ເຮັດ `OR` ກ່ອນ, ນະໂຍບາຍ `RESTRICTIVE` ເຮັດ `AND` ຕໍ່, ແລະ ລວມສອງກຸ່ມເຂົ້າກັນດ້ວຍ `AND`. ຖ້າບໍ່ມີນະໂຍບາຍແບບອຸ່ນເຄາະທີ່ນຳໃຊ້ໄດ້, ຈະປະຕິເສດເປັນຄ່າເລີ່ມຕົ້ນ. ຖ້າ `role_li` ຂອງນະໂຍບາຍເປັນຄ່າວ່າງ ໝາຍເຖິງ `PUBLIC`.

`WITH CHECK` ກວມຄອບ `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` ແລະ `COPY FROM`. ຖ້າຄຳສັ່ງອັບເດດບໍ່ໄດ້ລະບຸ `WITH CHECK`, ຈະກັບໄປໃຊ້ `USING`. ການກວດກາລົ້ມເຫຼວຈະສົ່ງຄືນ `Error::RlsViolation`, SQLSTATE ເປັນ `42501`; ຄວາມຜິດພາດຈະລາຍງານນະໂຍບາຍທຳອິດທີ່ມີສ່ວນປະກອບແທ້ໆໃນ expression ຂອງ `WITH CHECK`, ບໍ່ແມ່ນນະໂຍບາຍທີ່ເຂົ້າຮ່ວມພຽງ `USING` ຫຼື ໃຊ້ສຳລັບ `SELECT` ເທົ່ານັ້ນ.

ປ້ອງກັ້ນ `LEAKPROOF` ຈະແຍກ predicate ຂອງນະໂຍບາຍອອກເປັນສອງສ່ວນ:

- `barrier.pushdown` ມີພຽງ expression ແບບ leakproof, ສາມາດ push down ລົງໄປຍັງ storage ຫຼື index ໄດ້ຢ່າງປອດໄພ;
- `barrier.local` ມີ expression ທີ່ເຫຼືອ, ຕ້ອງປະເມີນຢູ່ເທິງປ້ອງກັ້ນ.

ເງື່ອນໄຂທີ່ຜູ້ໃຊ້ໃຫ້ມາທີ່ບໍ່ແມ່ນ leakproof ຈະບໍ່ຖືກດຳເນີນການກ່ອນ predicate ຂອງນະໂຍບາຍເດັດຂາດ; `1 / (secret - 10)` ບໍ່ສາມາດເຫັນແຖວທີ່ຖືກນະໂຍບາຍເຊື່ອງໄວ້. `AND` ຈະແຍກແຕ່ລະຂໍ້; ຖ້າມີຂະແໜງດຽວໃນ `OR` ທີ່ບໍ່ແມ່ນ leakproof, `OR` ທັງໝົດຈະຖືກເກັບໄວ້ໃນ local.


key ຂອງ plan cache `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` ລວມເອົາ role ທີ່ຖືກຕ້ອງຫຼັງຈາກແກ້ໄຂ security context ຂອງ view, ພ້ອມທັງ scope ຂອງ mode A ທີ່ຖືກຝັງໄວ້ໃນ predicate. view `SECURITY DEFINER` ຈະຈັບຄູ່ນະໂຍບາຍຕາມ role ຂອງເຈົ້າຂອງ ແລະ ສົ່ງໂທກນ້າ `bypass_rls`/`is_owner` ຂອງເຈົ້າຂອງຢ່າງຊັດເຈນຜ່ານ `SecurityMode::definer`, ດັ່ງນັ້ນ ຜູ້ເອີ້ນທີ່ມີ `BYPASSRLS` ຫຼື ມີສິດເປັນເຈົ້າຂອງ table ກໍບໍ່ສາມາດຍົກລະດັບສິດຂອງ function ນີ້ໄດ້; `SECURITY INVOKER` ໃຊ້ໂທກນ້າຂອງຜູ້ເອີ້ນເອງ.

`INSERT ... ON CONFLICT DO UPDATE` ແລະ `MERGE` ໃນຄຳສັ່ງດຽວອາດດຳເນີນການຜ່ານຫຼາຍ branch. `RlsPlan::branch_check_li` ແລະ `branch_using_li` ຮັກສາ predicate ແຍກຕ່າງຫາກສຳລັບແຕ່ລະ action; `enforce_branch` ແລະ `visible_branch` ກວດກາພຽງ branch ທີ່ຖືກດຳເນີນການຈິງ, ສ່ວນ `enforce` ຮັກສາ `AND` ແບບເຕັມຄວາມລະວັງຂອງທຸກ branch ໄວ້.

`FilterPlan::barrier` ບົ່ງຊີ້ວ່າຫຼັງຈາກລວມ predicate ຂອງນະໂຍບາຍ ແລະ ເງື່ອນໄຂຂອງຜູ້ໃຊ້ແລ້ວ ຍັງຕ້ອງການປ້ອງກັ້ນຢູ່ຫຼືບໍ່; ເຖິງແມ່ນວ່ານະໂຍບາຍຈະເປັນ leakproof ທັງໝົດ, ຖ້າເງື່ອນໄຂຂອງຜູ້ໃຊ້ບໍ່ແມ່ນ leakproof, ໂທກນ້ານີ້ກໍຍັງເປັນ true.

## ການແຈ້ງເຕືອນຄລັສເຕີ

`NotifyBuffer` ຈະເກັບ `NOTIFY` ໄວ້ຊົ່ວຄາວພາຍໃນ transaction:

- payload ສູງສຸດ 8000 byte, ຊື່ channel ສູງສຸດ 63 byte;
- ພາຍໃນ transaction ດຽວກັນ, `(channel, payload)` ຈະຖືກກວດກາບໍ່ໃຫ້ຊ້ຳ;
- `SAVEPOINT` ບັນທຶກຄວາມເລິກ, `RELEASE` ລວມການແຈ້ງເຕືອນຂອງຊັ້ນໃນເຂົ້າກັບຊັ້ນແມ່, `ROLLBACK TO` ລຶບພຽງຊັ້ນໃນເທົ່ານັ້ນ;
- ສະເພາະເມື່ອຝ່າງເອີ້ງໃຫ້ `COMMIT`, `commit_buffer` ຈຶ່ງຂຽນແຈ້ງການຢູ່ລຽບລະດຶ່ງລົງໃນ `MutationOverlay` ຂອງເຄື່ອງເຮັດວຽກດຽວກັນ.

ປຸ່ມຂອງ `SYS_NOTIFY_LOG` ແມ່ນ:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

ການສະກັນ ແລະ GC ທັງໝົດເລີ່ມຈາກປຸ່ມລ່ວງໜ້າ `(org_id, database_id)`, ບໍ່ເຫັນກັນຂ້າມອົງກອນ. ປາກເວລາຕັ້ງແຕ່ລະ 60 ວິນາທີຕາມ TSO ບົດຖານທາງຟີຊິກ, GC ຕັດຕອບທຸງທັງໝົດຖ້າເປັນ, ບໍ່ສຳຜັດທຸງປັດຈຸບັນ.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` ເມື່ອສ້າງຈະຮັບ `now_tso` ທີ່ເລີ່ມ, ເລີ່ມສະກິບຈາກຈຸດເວລານັ້ນ, ບໍ່ຖອນກັບຄືນອາດສະຫຼະກ່ອນ. `poll` ແຕ່ລະຄັ້ງສະກັນກັບຈາກລະດັບນັ້ນ, ແລ້ວກຳຈັດຄວາມຊ້ອນຕາມປຸ່ມທີ່ເກັບໄວ້: ປຸ່ມຈັດຕາມ `start_ts`, ແຕ່ເຄື່ອງເຮັດວຽກຈັດຕາມລຽດຊະນຸກຂອງການຕັ້ງແມ່ນ, ຖ້າໃຊ້ລຽດຊະນຸກຂອງປຸ່ມເປັນລະດັບ, ເຄື່ອງເຮັດວຽກຍາວທີ່ຕັ້ງແມ່ນຕາຫຼັງຈະຖືກຂ້າມໄວ້. ເກືອບກຳຈັດຄວາມຊ້ອນນີ້ເທົ່າກັບຕຳລາຄາຂອງຄວາມຖືກຕ້ອງ; `advance_since_ts` ຂະຫຍາຍລະດັບໄປຫາເຂດບໍ່ທັນດຶງດາດ (GC safe commit boundary) ຂອງການຕັ້ງແມ່ນ, ແລ້ວກຳຈັດປຸ່ມທັງໝົດທີ່ຢູ່ຂ້າງລຸ່ມເຂດນັ້ນ, ເຮັດໃຫ້ຂະໜາດເກືອບຢູ່ໃນຂອບເຂດໄດ້ໃນການສະກິບທີ່ຍາວເວົ້າ.

`poll` ດຶງອັກສອນ `'A'` ເຂົ້າໄປໃນຄຸມຂອງເຊັຊນ໌ປະເພດ, ຈາກນັ້ນໃຊ້ `CoreWakeGate` ຂອງ `WakeMatrix` ເພື່ອຕື່ງ Worker Core ທີ່ກ່ຽວຂ້ອງ; ເຄື່ອງເຮັດວຽກທີ່ເກັບຢູ່ຈະບໍ່ຖືກຕື່ງ (system call), ພຽງແຕ່ຂອບເຂດຂອງການນັ່ງຄິດ (sleep edge) ຈະຕື່ງຖືກຕ້ອງ. `drain_core_frame_li` ສູງທັງໝົດຂອງ Worker Core ໄດ້ແຍກໃຫ້ Infrastructure Core, ເຊິ່ງຈະສົ່ງຜ່ານ mesh; ສຸດທ້າຍ `SessionNotifyQueue` ຖືກເກັບໂດຍ Worker Core ເອງ, ແລະ ເອີ້ງ `ready_for_query` ເພື່ອປ່ອຍ.

ອັກສອນແຕ່ລະເຊັຊນ໌ຈະຖືກສົ່ງພຽງແຕ່ທີ່ຂອບເຂດຂອງ `ReadyForQuery('I')`. ຂອບເຂດ `T` ຫຼື `E` ຍັງຄຸ້ມຕໍ່, ດັ່ງນັ້ນແຈ້ງການຈະບໍ່ຖືກໄປຢູ່ກາງຫຼາຍແຖວຂອງ `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## ເງື່ອນໄຂໃຊ້

- ອິດເດັກ (index) ແຕ່ລະອັນ, ການສະກິບ (subscription) ແຕ່ລະຊຸດ, ຖືກເກັບໂດຍ Worker Core ໜຶ່ງ; ຜູ້ຂຽນບໍ່ແບ່ງປັນ memory, ຂ້າມ Worker Core ຜ່ານ `hio_mesh`.
- ຕຳແຜນໃນໂຈດ (document position) ໃຊ້ `u16`, ໂຈດໜຶ່ງສາມາດຮັບ 16383 ຕຳແຜນຄຳ (token positions).
- ການແຍກຄຳ (tokenization) ຈັດທັນແຕ່ ASCII ຂະໜາດຄຳ; ເຄື່ອງແຍກຄຳບໍ່ສຳຫຼັດສູດຄຳ (stemming), ການຕັ້ງ `english` ຕັດຢືມຄຳ (stop words) ເທົ່ານັ້ນ.
- ພາຣາແມັດຂອງການປະກອບຄຳ (phrase query) ຕ້ອງເປັນຄຳ (token) ຫຼືສາຍຄຳ (phrase chain); ສ່ວນຂອງ boolean expression ທີ່ຮ່ວມໃນ `<->` ບໍ່ສາມາດໃຫ້ຊ່ວງຕຳແຜນໄດ້.
- `NotifyHub` ສະກິບຕາມລະດັບຂອງ Hub, ເອີ້ນຄວາມຖືກຕ້ອງຂອງເຄື່ອງເຮັດວຽກທີ່ຕັ້ງແມ່ນຕາຫຼັງຜ່ານການກຳຈັດຄວາມຊ້ອນຂອງປຸ່ມ; ຮອບທົ່ວທີ່ເກັບໄວ້ບໍ່ແມ່ນລຽດຊະນຸກຂອງການຕັ້ງແມ່ນ.
- `drain_core_frame_li` ເປັນຈຸດແຍກຂ້າມ Worker Core: ອັກສອນອອກຈາກການເກັບຂອງ Hub, ແລ້ວຜ່ານ mesh ໄປຮອດ Worker ທີ່ເກັບເຊັຊນ໌ນັ້ນ.
- GC ຕັດຕອບຕາມປາກເວລາທັງໝົດ, ປາກເວລາປັດຈຸບັນບໍ່ຖືກກຳຈັດກ່ອນ.

## ເສັງ

`engine/fts/tests/` ປຸງ:

- ການພົບ (intersection) ຂອງຄຳ (high-frequency words) ທີ່ຊີ້ນ (shard) ແລະ ການແກ້ງ (compression merge). ເສັງເລີ່ມຈາກກ່ອນຂອບເຂດຂອງ shard, ກວດສອບການແກ້ງອັດຕະໂນມັດ, ການລຶບປຸງໃຫຍ່ (manual clear incremental) ແລະ ການພົບກ່ອນ-ຫຼັງການແກ້ງອ່ອນ;
- ຄຳສຳຄັນ `<->` ແລະ ໄລຍະ `<N>`, ຕັດທ້ອງ (tombstone) ແລະ ການສ້າງຂຶ້ນໃໝ່;
- ການປະກອບ RLS ປ່ອຍປອດ/ຫັດຄ່ອມ, ຕັດຢືມດ້ວຍເບົ້າ, `42501` ຂອງ `WITH CHECK`, ການກວດສອບໂຕລາງ (ON CONFLICT/`MERGE` branch validation), ແພງ (LEAKPROOF barrier), ຂອບເຂດຂອງມອດ (mode A scope) ແລະ ປຸ່ມຂອງ cache ການເຊື່ອມຮູ້ (plan cache key);
- ການກຳຈັດຄວາມຊ້ອນຂອງແຈ້ງການ, ການຍ້ອນກັບ (SAVEPOINT rollback), ການຂຽນ log ຂອງຕັ້ງແມ່ນ/ຍ້ອນກັບ, ການແຍກອົງກອນ ແລະ ສຳ, ບໍ່ເສັງກ່ອນເລີ່ມ (startup history not replayed), ເຄື່ອງເຮັດວຽກຕັ້ງແມ່ນຕາຫຼັງ, ການແຍກຂ້າມ Worker Core, ການຕື່ງ Worker Core ນັ່ງຄິດ, ຂອບເຂດຂອງອັກສອນ `ReadyForQuery('I')`.
