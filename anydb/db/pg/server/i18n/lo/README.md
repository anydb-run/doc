# anydb_pg_server

ເຄື່ອງຈັກສະຖານະການເຊື່ອມຕໍ່ PostgreSQL 19 ຂອງ anydb: ການຢັ້ງຢືນ ແລະ ການເຂົ້າລະບົບ, ການແບ່ງສາຍໂປຣໂຕຄອນ SQL ແລະ replication, ການໝົດເວລາ 5 ແປະເພດ, ແລະ ການປະຢຸດການເຊື່ອມຕໍ່ພັກ.

## ແກ້ໄຂບັນຫາຫຍັງ

`pg/net` ຮັບຜິດຊອບພຽງແຕ່ການສົ່ງ-ຮັບ bytes ແລະ ການຈັບມື TLS, ເອັນຈິນເປີດໃຫ້ໃຊ້ພຽງ interface SQL ແລະ replication, ລະຫວ່າງສອງສ່ວນນີ້ຈຶ່ງຍັງຂາດຊັ້ນ state machine ຂອງໂປຣໂຕຄອນ. crate ນີ້ຈຶ່ງເສີມຊັ້ນດັ່ງກ່າວ: ມັນວິເຄາະ `StartupMessage` ໃຫ້ເປັນ login request, ຜ່ານການ route ຂອງ tenant ເພື່ອຢັ້ງຢືນ SCRAM-SHA-256, ແລ້ວຈຶ່ງ dispatch message ຕໍ່ໄປໄປຫາ `SqlSessionSpi` ຫຼື `ReplHandlerSpi` ຕາມ syntax.

ການເຊື່ອມຕໍ່ຈະຢູ່ເທິງ core ຂອງ `hio` ດຽວກັນທີ່ຮັບການເຊື່ອມຕໍ່ຕະຫຼອດເວລາ. ໃນຊ່ວງເວລາ runtime ຈະບໍ່ມີ cross-core lock, atomic ຫຼື shared session state; ການເຊື່ອມຕໍ່ idle ຈະບໍ່ຮັກສາທັງ task ແລະ timer ໄວ້ເລີຍ.

## ສະຖາປັດຕະຍະກຳ

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadata ຂອງ tenant, database ແລະ role
      |
      +-- SqlSessionSpi      ການສອບຖາມແບບງ່າຍ, ການສອບຖາມແບບຂະຫຍາຍ, ການ execute ແລະ ການ rollback
      +-- ReplHandlerSpi     ຄຳສັ່ງ replication=database ແລະ stream CopyBoth
```

`Server<S, R, A>` ແມ່ນ generic ຕໍ່ SPI ທັງ 3 ຕົວ: `S` ດຳເນີນການ SQL, `R` ຈັດການ replication, `A` ວິເຄາະ login metadata ແລະ ກວດສອບ connection quota. ນອກຈາກນີ້ `SessionOpenSpi` ຈະສ້າງ instance ຂອງ `S` ແລະ `R` ຫຼັງຈາກ authentication ສຳເລັດ.

`Server::stat()` ສົ່ງຄືນ `ServerStat` ຂອງ core ນີ້, ເຊິ່ງ `active()` ແມ່ນຈຳນວນ session ທີ່ກຳລັງລົງທະບຽນ, `idle()` ແມ່ນຈຳນວນ connection ທີ່ປະຢຸດໄວ້; ທັງສອງເປັນ counter ແບບ `Cell`, admin ທີ່ຢູ່ເທິງ reactor ດຽວກັນສາມາດອ່ານໄດ້ທັນທີ.

## ການປິດລະບົບຢ່າງສະຫງົບ

ຫຼັງຈາກ `stop` ຖືກ trigger, accept task ຈະ exit, `Server::run` ຈະດຳເນີນການຕາມລຳດັບດັ່ງນີ້:

1. ເອົາ connection ແຕ່ລະອັນຈາກ idle table, ສົ່ງ `FATAL 57P01` (`terminating connection due to administrator command`) ແລ້ວ close ແລະ ປ່ອຍ slot;
2. ລໍຖ້າໃນຊ່ວງເວລາ `ServerCfg::shutdown_grace` (ຄ່າ default 30 ວິນາທີ) ໃຫ້ active session ສຳເລັດ;
3. ຫຼັງຈາກ timeout, ຫມາຍໃຊ້ `CancelRegistry::abort_all` ຕໍ່ session ທີ່ຍັງລົງທະບຽນຢູ່ ເພື່ອໃຫ້ executor rollback;
4. session ທີ່ລໍຖ້າລະຫວ່າງ frame ກໍຈະລະງັບ abort token ນຳ, ດັ່ງນັ້ນການ shutdown ຫຼື cancel ຈຶ່ງສາມາດ wake ການອ່ານ ແລະ ໃຫ້ rollback ກ່ອນໄດ້. ສ່ວນ session ທີ່ຍັງ block ຈະຖືກ cancel ໂດຍ task handle ຕໍ່ໄປ, ເພື່ອຮັບປະກັນວ່າການ shutdown ຈະບໍ່ລໍຖ້າອະນັນ.

## ການນຳໃຊ້

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// ສ້າງໜຶ່ງຄັ້ງຕໍ່ core; CancelCfg ເປັນ optional, ໃຊ້ສຳລັບ cross-core CancelRequest.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_tenant: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // listener ຖືກ bind ໂດຍ caller ດ້ວຍການຕັ້ງຄ່າ net, ເບິ່ງ examples ແລະ integration test.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` ປ່ຽນ `Disabled` ໃຫ້ເປັນ "ບໍ່ມີ certificate, `SSLRequest` ສົ່ງຄືນ `N`", ຍ້ອນການ reject ຂອງ `Require` ໄປຈົນຮອດຂັ້ນຕອນ startup packet, ເພື່ອໃຫ້ສາມາດສົ່ງຄືນ `28000` ໃຫ້ client ໄດ້ ແທນທີ່ຈະ disconnect ທັນທີ.

## ການເລີ່ມຕົ້ນ ແລະ ການເຂົ້າລະບົບ

`StartupMessage` ຮອງຮັບ `user`, `database`, `options`, `tenant` ແລະ `replication=database`.

ເວີຊັນຫຼັກຕ້ອງເປັນ 3; ເວີຊັນຍ່ອຍທີ່ສູງກວ່າ 3.2 ຈະ fallback ໃສ່ 3.2 ແລະ ສົ່ງ `NegotiateProtocolVersion` ກ່ອນ. ພາຣາມິເຕີ startup ທີ່ບໍ່ຮູ້ຈັກ ຂຶ້ນຕົ້ນດ້ວຍ `_pq_.` ກໍຈະຖືກສົ່ງຄືນຜ່ານ message ດຽວກັນ, client ຈະໃຊ້ຂໍ້ມູນນີ້ຕັດສິນວ່າ protocol extension ອັນໃດທີ່ບໍ່ໄດ້ຮັບການຍອມຮັບ.

ແຫຼ່ງທີ່ມາຂອງ tenant ຖືກວິເຄາະຕາມລຳດັບຄວາມສຳຄັນ:

1. TLS SNI ແບບ `<tenant>.domain`;
2. `options -c tenant=...` ຫຼື `-c anydb.tenant=...`;
3. ຊື່ role ແບບປະສົມ `<role>@<tenant>`;
4. tenant ເລີ່ມຕົ້ນຂອງການຕັ້ງຄ່າແບບ single-tenant ຫຼື embedded.

`EngineAuthSpi` ສົ່ງຄືນ role, database ແລະ timeout limit ທີ່ແຍກຕາມ tenant ຕາມ `(tenant_id, name)`; ຈາກນັ້ນຈຶ່ງກວດສອບ `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)`, ຫາກເກີນຈະສົ່ງຄືນ `53300`.

authentication ໃຊ້ SCRAM-SHA-256 ຕະຫຼອດ, challenge ມາຈາກ `TenantRole.credential` ຂອງ role. ຫາກ `rolvaliduntil` (`TenantRole.valid_until_us`) ຂອງ role ໝົດອາຍຸແລ້ວ ກໍຈະຖືກ reject ດ້ວຍ `28P01` ເຊັ່ນກັນ, client ຈະບໍ່ສາມາດແຍກໄດ້ວ່າເປັນ password ຜິດ ຫຼື credential ໝົດອາຍຸ. ຫຼັງຈາກສຳເລັດ, ສົ່ງ `server_version=19.0`, `server_version_num=190000`, encoding, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` ແລະ `is_superuser` ຕາມລຳດັບຂອງ PG 19, ແລ້ວຈຶ່ງສົ່ງ `BackendKeyData` ແລະ `ReadyForQuery` ອັນທຳອິດ.

`SessionIdentity` ຖືກຂຽນພຽງຄັ້ງດຽວໃນຂະນະ authentication, ແລະ ແບ່ງປັນລະຫວ່າງ active session ແລະ parked session ໃນຮູບ `Rc<SessionIdentity>`; ຊື່ database ໃນນັ້ນເປັນ bare name, ຄືກັບ `pg_database.datname` ໃນ catalog.

## ໂປຣໂຕຄອນການສອບຖາມ

ການສອບຖາມແບບງ່າຍຈະຖືກ split ຕາມ semicolon ທີ່ top-level, ໂດຍໃຊ້ lexer ຂອງ `anydb_parser`; ດັ່ງນັ້ນ semicolon ທີ່ຢູ່ໃນ quote, dollar quoting, comment ແລະ escaped string ຈະບໍ່ຖືກ split ຜິດ. ຫາກມີ error ໃນ statement ດຽວ ຈະຢຸດບໍ່ execute statement ຕໍ່ໄປ.

ການສອບຖາມແບບຂະຫຍາຍຮອງຮັບ `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` ແລະ `Sync`. ຫາກເກີດ error ຈະ ignore message ຈົນກວ່າຈະພົບ `Sync`; ຫາກ `Execute` ຮອດ `max_row` ຈະສົ່ງຄືນ `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` ຈະສົ່ງຄືນ `25001` ຫາກຢູ່ນອກ transaction block, ແລະ ຈະສົ່ງຕໍ່ໃຫ້ executor ເພື່ອ associate snapshot ຂອງທັງ cluster ຫາກຢູ່ໃນ transaction.

## ການແບ່ງສາຍ replication

ການເຊື່ອມຕໍ່ `replication=database` ບໍ່ໄດ້ສົ່ງຕໍ່ທັງໝົດໃຫ້ຊັ້ນການຈຳລອງ. ທຸກໆຊ່ວງຄຳສັ່ງຖາມແບບງ່າຍຈະກວດສອບກ່ອນວ່າເປັນຄຳສັ່ງຈຳລອງຫຼືບໍ່: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` ແລະອື່ນໆຈະເຂົ້າສູ່ `ReplHandlerSpi`, ສ່ວນທີ່ເຫຼືອຍັງຄົງເປັນ SQL. ການເຊື່ອມຕໍ່ດຽວກັນສາມາດດຳເນີນ `BEGIN`, `COPY ... TO STDOUT` ແລະ `START_REPLICATION` ແບບຕໍ່ເນື່ອງໄດ້, ເພື່ອຮອງຮັບ `CreateSubscription` ແລະ tablesync ຂອງ PG 19.

ສະໄຕຣມທີ່ສົ່ງຄືນຈາກ `START_REPLICATION` ຖືກ encode ຕາມ `CopyBothResponse`, `CopyData`, `CopyDone` ແລະ `CommandComplete`, ພ້ອມທັງອ່ານ `StandbyStatusUpdate` ທີ່ຝ່າຍ subscription ສົ່ງມາ.

## ເວລາໝົດ

GUC ທັງຫ້າຖືກຄຳນວນໂດຍ `EffectiveTimeout::resolve(session, tenant, database, role)`, ແຕ່ລະຊັ້ນຈະເອົາຄ່າຕ່ຳສຸດທີ່ບໍ່ແມ່ນສູນ. `0` ສະແດງວ່າຊັ້ນນັ້ນບໍ່ໄດ້ຕັ້ງຄ່າ, ແລະບໍ່ສາມາດປິດຂອບເຂດເທິງຂອງຊັ້ນທີ່ສູງກວ່າໄດ້; ບໍ່ມີຂອບເຂດເທິງສຸດທີ່ແໜ້ນໜາສຳລັບຊ່ວງການເຮັດວຽກທັງໝົດ.

| GUC | SQLSTATE | ລະດັບ |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, ນັບເວລາเฉพาะຕອນທີ່ລໍຖ້າ lock ແທ້ຈິງ, ເມື່ອໝົດເວລາພ້ອມກັບ statement ຈະໃຫ້ຄວາມສຳຄັນກ່ອນ |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

ການໝົດເວລາ, ການຍົກເລີກ ແລະການຕັດການເຊື່ອມຕໍ່ຈະກະຕຸ້ນ `AbortToken` ກ່ອນ, ແລ້ວຈຶ່ງເອີ້ນ `abort_and_rollback()` ເພື່ອປົດປ່ອຍ pessimistic lock ແລະ transaction ທີ່ຍັງບໍ່ໄດ້ commit.

ຂອບເຂດເທິງຂອງ tenant, database ແລະ role ຖືກຂຽນລົງໃນ `SessionIdentity` ທີ່ບໍ່ສາມາດປ່ຽນແປງໄດ້ຕອນ log in; ຫຼັງຈາກ `SET` ໃນແຕ່ລະຄັ້ງຈະຄຳນວນຄ່າໃໝ່ຕາມຂອບເຂດເທິງເຫຼົ່ານີ້. ການເຊື່ອມຕໍ່ທີ່ຜ່ານການຢືນຢັນແລ້ວຈະຕ້ອງ log in ໃໝ່ເພື່ອຮັບຮູ້ການຫຼຸດຂອບເຂດເທິງຂອງ metadata ທີ່ເກີດຂຶ້ນໃນພາຍຫຼັງ.

ສະເຊັຊັນຍັງເປີດໃຫ້ໃຊ້ `anydb.on_conflict_defer_autoid` (ຄ່າເລີ່ມຕົ້ນແມ່ນ `on`), ເຊິ່ງຕອບກົງໂດຍ `SET`, `SHOW` ແລະ `RESET`.

## ການເຊື່ອມຕໍ່ທີ່ບໍ່ໄດ້ໃຊ້ງານ

ສະເຊັຊັນຈະ dehydrate ເມື່ອຢູ່ໃນ `ReadyForQuery('I')` ແລະບັບເຟີອ່ານ-ຂຽນວ່າງເປົ່າ:

- socket ແລະ `PgIdleSession` ທີ່ກະທັດຮັດຈະຖືກ park ໄວ້ໃນ `anydb_net::IdleConnPool`; ໂຄງສ້າງນີ້ມີຂອບເຂດສູງສຸດ 112 ໄບ, ຂໍ້ມູນການຢືນຢັນແບ່ງປັນກັນໂດຍໃຊ້ `Rc<SessionIdentity>`, ບໍ່ມີການກັອບປີ້ຂໍ້ມູນລາຍງານ;
- ການເຊື່ອມຕໍ່ທີ່ຖືກ park ຈະບໍ່ຮັກສາ task ຂອງ executor, timer ຫຼືການລົບທະບຽນການຍົກເລີກທີ່ກຳລັງເຮັດວຽກໄວ້, ຈະຮັກສາພຽງແຕ່ແຫຼ່ງທີ່ຍົກເລີກ ແລະ key ຄວາມຍາວຄົງທີ່ໃນ `IdleCancel`;
- `GucDelta` ແລະ `PrepTable` ຖືກຖືໄວ້ຕາມຄວາມຈຳເປັນໂດຍໃຊ້ `Box`; ເມື່ອຢູ່ໃນສະພາບ hibernate ເລິກຈະຖືກ serialize ເປັນ `DehydratedOverlay`, ແລະ decode ໃໝ່ຕອນ recover;
- ທຸກໆວິນາທີຈະມີການສະແກນແບບຫຍາບເພື່ອດຳເນີນ `idle_session_timeout`, ເມື່ອພົບກົງຈະດຶງການເຊື່ອມຕໍ່ກັບຄືນມາ ແລະສົ່ງ `FATAL 57P05`;
- ເມື່ອການເຊື່ອມຕໍ່ສາມາດອ່ານໄດ້ອີກຄັ້ງຈະຖືກດຶງກັບມາຈາກຊຸດ idle, ເປີດ executor ໃໝ່, ກູ້ຄືນ GUC ແລະ named prepared statement, ແລ້ວຈຶ່ງດຳເນີນການຈັດການ message ຕໍ່. ຂັ້ນຕອນການດຶງກັບມາ ແລະການປິດຈະຍັງຄົງໃຊ້ `StreamCfg` ຂອງ listener, ບໍ່ກັບຄືນໄປໃຊ້ການຕັ້ງຄ່າເລີ່ມຕົ້ນ.

socket ແບບ local ບໍ່ມີຂັ້ນຕອນການ park, ດັ່ງນັ້ນ `ServerCfg.idle_park` ຈະຖືກປິດໂດຍອັດຕະໂນມັດສຳລັບ socket ແບບນີ້, ແລະສະເຊັຊັນຈະຍັງຄົງເຮັດວຽກຢູ່.

## ການຍົກເລີກ

ການເຊື່ອມຕໍ່ທີ່ກຳລັງເຮັດວຽກຈະບັນທຶກ MAC ຄວາມຍາວຄົງທີ່ຂອງ key ໄວ້ໃນ `CancelRegistry`. ໂປໂຕຄອນ 3.0 ໃຊ້ key 4 ໄບ, ໂປໂຕຄອນ 3.2 ໃຊ້ key 16 ໄບທີ່ derive ມາ, ການກວດສອບທັງໝົດໃຊ້ເວລາຄົງທີ່.

ການເຊື່ອມຕໍ່ທີ່ບໍ່ໄດ້ໃຊ້ງານຈະບໍ່ຮັກສາ item ໃນ `CancelRegistry`, ຈະຮັກສາພຽງ item park ໜຶ່ງອັນທີ່ມີແຫຼ່ງທີ່ຍົກເລີກ ແລະ key ຄວາມຍາວຄົງທີ່: ເມື່ອ `CancelRequest` ມາຮອດຈະ derive ໃໝ່ຕາມ `pid`, `conn_epoch` ແລະເວີຊັນໂປໂຕຄອນ ແລ້ວນຳມາປຽບທຽບ. ການຍົກເລີກຈະຖືກສົ່ງໂດຍ `CancelHub` ໄປຍັງ core ທີ່ການເຊື່ອມຕໍ່ນັ້ນສຳພັນ, ເພື່ອປຸກ statement ທີ່ກຳລັງລໍຖ້າ; ການເຊື່ອມຕໍ່ທີ່ຖືກ park ຈະໄດ້ຮັບ `57014` ແລະຖືກປິດໃນການສະແກນຄັ້ງຕໍ່ໄປ.

## ຄວາມປອດໄພໃນການສົ່ງຂໍ້ມູນ

- `Disabled`: ບໍ່ມີ certificate, `SSLRequest` ຈະຕອບກັບ `N`, ແລະຍອມຮັບ plaintext.
- `Allow`: listener ດຽວກັນຍອມຮັບທັງ plaintext ແລະ TLS, ຮອງຮັບການເລີ່ມຕົ້ນດ້ວຍ `0x16` ຂອງ TLS ໂດຍກົງໃນ PG 17 ແລະການ offload TLS ດ້ວຍ kernel.
- `Require`: ການເລີ່ມຕົ້ນດ້ວຍ plaintext ຈະຕອບກັບ `28000`; `require_tls` ຂອງ tenant ກໍຈະຕອບກັບ `28000` ເຊັ່ນກັນ.

SNI ຖືກສົ່ງເຂົ້າມາໂດຍຜູ້ຮ່ວມມືດ້ານ transport ໃນເວລາ `serve_conn`. listener ປັດຈຸບັນຂອງ `pg/net` ບໍ່ເປີດໃຫ້ເຂົ້າເຖິງ SNI, ຈຸດເຂົ້າໃນ production ຈະໃຊ້ tenant ເລີ່ມຕົ້ນ ຫຼື `options`/ຊື່ role ແບບປະກອບເພື່ອ route; ສຳລັບການທົດສອບຈະສົ່ງ SNI ເຂົ້າມາໂດຍກົງເພື່ອ override priority.

## ການທົດສອບ

ການທົດສອບແບບ integration ໃຊ້ການເຊື່ອມຕໍ່ TCP loopback ແລະ TLS ແທ້ຈິງ, ແລະສ້າງ executor ຈຳລອງສຳລັບ SPI ທັງສາມ:

- ການເລີ່ມຕົ້ນ, ການສົ່ງ parameter ແບບ burst, `user@tenant`, `options`, SNI, SCRAM ແລະ `28P01`;
- ການຢຸດເມື່ອເກີດຂໍ້ຜິດພາດໃນຫຼາຍ statement, ຂໍ້ມູນ `ErrorResponse` ເຕັມຮູບແບບ, ສະຖານະ `'E'` ຂອງ extended query ແລະການ recover ດ້ວຍ `Sync`, `PortalSuspended`;
- `replication=database` ປະສົມປະສານ SQL ແລະຄຳສັ່ງຈຳລອງໃນການເຊື່ອມຕໍ່ດຽວກັນ;
- ເວລາໝົດທັງຫ້າ, ຂອບເຂດເທິງຂອງ tenant ແລະການຂ້າມຜ່ານຄ່າສູນ, ການປິດດ້ວຍ FATAL;
- ສອງເສັ້ນທາງຂອງ `CancelRequest` ທັງແບບ active ແລະແບບ parked, key ທີ່ຜິດພາດ, 3.0 ແລະ 3.2;
- ການ park/retrieve ຂອງ `IdleTcpSet`, ການ recover GUC ແລະ prepared statement, ການ serialize page ຕອນ hibernate ເລິກ;
- ການ upgrade TLS, TLS ໂດຍກົງ ແລະ `Disabled` ທີ່ຕອບກັບ `N`.

ການ run:

```text
cargo nextest run -p anydb_pg_server
```
