<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lo/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lo/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lo/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lo/mobile.24.svg" width="100%" alt="ດັກເພື່ອໃຊ້ຊຸດ AnyDB ແຄ່ງຂໍ້ມູນແບບແຈກແຈງຫຼາຍໂປຣໂທຄໍລ" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB ແມ່ນຊຸດຂໍ້ມູນແບບແຖບປະຈຸໃຈມືທີ່ສາມາດເນື້ອໃນຫຼາຍໆປະເພດ, ທີ່ຂຽນດ້ວຍ Rust ແບບເຕັມທີ່. ໃຊ້ [TiKV](https://github.com/tikv/tikv) ເປັນພື້ນຖານຂໍ້ມູນແບບຫມົນຄ່າ

ມັນປະສົມປະສານປະເພດຫຼາຍໆປະເພດເຂົ້າເປັນພື້ນຖານຂໍ້ມູນແບບແຖບປະຈຸໃຈມື, ຊຸດຂໍ້ມູນຫຼາຍໆໂຍງ, ແລະການວັດແທກປະຕິບັດການ ແບບດຽວກັນ, ສຳເຫດບໍ່ຈຳເປັນຕ້ອງແກ້ໄຂ cluster ປາກົດແຍກກ່ອນ. ມັນຢູ່ຕໍ່ການຂະຫຍາຍແນວດ້ານຕັ້ງທຽບເທົ່າ, ສາມາດຂະຫຍາຍຮອດລະດັບຫຼາຍຫຼາຍ, ແລະສາມາດຮັບເອົາການເຊື່ອມຕໍ່ທີ່ບໍ່ມີຄວາມຮຸນແຮງຫຼາຍໆຫຼາຍໆ.

ນອກຈາກການເປັນຊຸດຂໍ້ມູນຫຼັກແບບອື່ນດັ່ງກ່າວ, AnyDB ຍັງສາມາດເຕີມເປັນ replica ຂອງ PostgreSQL (PG) ຫຼື Valkey (Redis) ຊຸດຂໍ້ມູນຫຼັກທີ່ມີຢູ່ແລ້ວ, ສຳລັບການກໍານົດ backup ທີ່ຫ່າງກັນ, ການວິເຄາະແບບອ່ານເທົ່ານັ້ນ, ແລະການຍ້າຍຂໍ້ມູນທີ່ເພີ່ມເຕີມ. ຄວາມສາມາດທີ່ເທົ່າກັບຂອງ MariaDB ແລະ Oracle ຍັງຢູ່ໃນ roadmap.

## ການຮອງຮັບໂປຣໂຕຄອນ

PostgreSQL ແລະ Valkey ເປັນ default ໃຊ້ໃນ server, ສາມາດຕັດຜ່ານ Cargo feature flag ຕາມຄວາມຈຳເປັນ. MariaDB ແລະ Oracle ບໍ່ຢູ່ໃນ default feature set, ຕ້ອງເປີດໃຊ້ໃຫ້ເຫັນ. ແຕ່ລະປະເພດຮັບການເຊື່ອມຕໍ່ໃນ port ຄາຍຄົນລະ, ແລະຊ່ວງກັນດ້ວຍ prefix ທີ່ປັບໄດ້ເພື່ອກັນ key space ທີ່ເອີ້ນຂອງມັນ, ເຮັດໃຫ້ TiKV cluster ໜຶ່ງສາມາດມີ AnyDB instances ຫຼາຍໆທີ່ບໍ່ກະທົບຕໍ່ກັນ.

| ປະເພດ | Port ເປັນ default | Feature flag | ເກີນ default | ຄວາມຊ່ວງກັນ ແລະ ສະເພດ replica |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | ເປີດໃຊ້ | PostgreSQL 19 ປະເພດ ແລະ ລັກສະນະ logical replica ທີ່ໃຊ້ `pgoutput` ແບບ 2 ທາງ |
| Valkey(Redis) | `6379` | `valkey` | ເປີດໃຊ້ | Valkey 9.2 ປະເພດ (ເປັນ default ໃຊ້ RESP2, ເພີ່ມຂຶ້ນເປັນ RESP3 ໂດຍ `HELLO 3`), Lua 5.1/ functions (ເປັນ default ໃຊ້ RESP2, ເປີດໃຊ້ RESP3 ໂດຍ `setresp(3)`) ແລະ `PSYNC2`/AOF replica |
| MariaDB(MySQL) | `3306` | `mariadb` | ປິດໄວ້, ໃນ roadmap | MariaDB 13.2 ປະເພດ ແລະ ລັກສະນະ Binlog replica ແບບ 2 ທາງ |
| Oracle(IvorySQL) | `1521` | `oracle` | ປິດໄວ້, ໃນ roadmap | ຄວາມໝາຍທີ່ໂຊ້ [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS ປະເພດ ແລະ logical change stream |

ການທົດສອບ e2e ທີ່ກວມເອົາຄວາມຊ່ວງກັນກັບຫຼັກການເຮັດວຽກຂອງ applications ແລະ tool ທີ່ເປັນ open source, ເຫັນລາຍລະອຽດໃນ [compat](https://atomgit.com/anydb/compat).

## Replica ແລະ backup ທີ່ຫ່າງກັນ

ໂດຍການເອົາ natural replica stream ຂອງແຕ່ລະປະເພດ, AnyDB ສາມາດ sync ຂໍ້ມູນແບບ replica, ໂດຍບໍ່ຕ້ອງປ່ຽນ server ຫຼື code ຂອງ application:

- Backup disaster recovery ທີ່ຫ່າງກັນ: subscribe ການປ່ຽນຂອງ upstream server ທີ່ຢູ່ຫ່າງກັນ, ແລະບັນທຶກໃສ່ TiKV cluster ດຽວກັນ.
- ຫານຫານ read-only ແລະ ສະຖິຕິ: ປະຕິບັດການຖາມ read-only, ອອກສະຖິຕິ, ແລະ ກວດ backup, ເພື່ອຫຼຸດປະຕິບັດການຂອງ upstream server.
- ການປ້ອງກັນ loop ແລະ ການຍ້າຍຂໍ້ມູນແບບ gradual: ໃຊ້ transaction source identifier ເພື່ອປ້ອງກັນ replica loop, ຢູ່ຕໍ່ການປຽບທຽບການຂຽນ 2 ຕາງ ແລະ ການທົດລອງຍ້າຍຂໍ້ມູນ.

## ການຈັດການຜູ້ເຊົ່າຫຼາຍລາຍ ແລະ ການຄຸ້ມຄອງ

- ຄວາມຊ່ວງກັນຂອງ organization ແລະ database: ເອື່ອນໃຊ້ `u64` organization identifier ແລະ `u64` database identifier. Organization ທີ່ບໍ່ມີການເຊື່ອມຕໍ່ໃຊ້ metadata ແປ້ນ 1 KB, ບໍ່ມີ dedicated thread ຫຼື empty Region.
- Connection scheduling ແລະ ການຫຼຸດ state: ໃຊ້ [hio](https://crates.io/crates/hio) ເພື່ອ per-core binding ແລະ lock-free network event loop. State ຂອງ connection ທີ່ບໍ່ມີການເຊື່ອມຕໍ່ສາມາດຖືກ drain ແລະ suspend, ເພື່ອຄວບຄຸມ memory baseline ໃຫ້ຢູ່ໃນຂອບເຂດທີ່ຕ້ອງການ.
- ການຄວບຄຸມ timeout 4 ລະດັບ: ນຳຄ່າ non-zero ທີ່ຕ່ຳສຸດໃນ organization, database, user ແລະ session ເປັນ timeout ຂອບເຂດ, ຕັ້ງກາບ slow query ແລະ long transaction ແບບດຽວກັນ.
- Usage metering ແລະ cost allocation: ວັດແທກ read/write, compute ແລະ storage usage ໂດຍ real-time ແບບ organization, database ແລະ user, ເພື່ອສ້າງ multi-org billing system.

## ຊຸດຂໍ້ມູນຂະໜາດໃຫຍ່ ແລະ ການແຍກຄຳພາສາປາກ

- ຊຸດຂໍ້ມູນຂະໜາດຫຼາຍຫຼາຍ: Valkey (Redis) ໃນ Hash, Set, ZSet, List, Stream ແລະ Bitmap containers ຈະຖືກແຍກເປັນ versioned sub-keys ແລະ ບັນທຶກໃສ່ TiKV. ການລຶບ containers ຂະໜາດໃຫຍ່ໃຊ້ version switch ແລະ ການ clean ໃນ background ທີ່ເປັນ async, ແລະ blocking queue wakeup ໂດຍ change stream ແລະ inter-core notification.
- ການແຍກຄຳພາສາປາກ ແລະ full-text search: SQL full-text search ແລະ Valkey Search ຈະໃຊ້ [mcut](https://crates.io/crates/mcut) ເພື່ອແຍກຄຳພາສາປາກ, ແລະໃຊ້ [lexf](https://crates.io/crates/lexf) ເພື່ອ lemma normalization ເພື່ອສ້າງ inverted index.

## Roadmap: MariaDB ແລະ Oracle

ເວລານີ້ scope ທີ່ໃຫ້ user ລວມມີ PostgreSQL, Valkey ແລະ shared infrastructure. MariaDB ແລະ Oracle ປະເພດ, dialect, system views, replica ແລະ compatibility suite ຍັງຢູ່ໃນ codebase ແລະ regression test gate, ແຕ່ບໍ່ລວມໃນ default release:

- `app/srv` ແລະ `app/embed` default Cargo features ມີພຽງ `pg`, `valkey`, `builtin_all` ແລະ `pg_abi` ເທົ່ານັ້ນ; ການ build MariaDB ຫຼື Oracle ຕ້ອງເປີດ `mariadb` ຫຼື `oracle` feature ໃຫ້ເຫັນ.
- Container ແລະ local dev config ເປັນ default ຕັ້ງ `mariadb.enabled` ແລະ `oracle.enabled` ເປັນ `false`; specific integration config ສາມາດເປີດໃຊ້ໃໝ່.
- Task cards ທີ່ກ່ຽວຂ້ອນຢູ່ໃນ `issue/next/` directory, ແຍກໂດຍ compatibility suite, management, replica, ecosystem applications ແລະ performance ຕາມລຳດັບ. ເວລານີ້ mainline ຍັງບໍ່ມີ parallel dev channel ໃຫ້ມັນ.
- `./test.sh` ແລະ `./sh/clippy.sh` ຍັງໃຊ້ `--all-features`, ດັ່ງນັ້ນ existing tests ສຳລັບ 2 engines ຍັງເປັນ regression test gate, ບໍ່ແມ່ນ current acceptance target.

ຖ້າຕ້ອງການເປີດໃຊ້ໃໝ່, ຕ້ອງເຮັດ PostgreSQL, Valkey ແລະ shared infrastructure P0/P1 backlog ກ່ອນ, ໃຫ້ at least 1 reproducible real app acceptance path, ແລະ ຢຶ່ນແນ່ນວ່າມັນຈະບໍ່ໃຊ້ shared executor ຫຼື protocol path ໃໝ່.

## ໂຄງສ້າງໂມດູນ

| ໄດເຣັກຕໍຣີ | ໜ້າທີ່ຮັບຜິດຊອບ |
| --- | --- |
| `core/` | Protocol-agnostic types, frame codec, arithmetic coding, tuple serialization, full-text infrastructure ແລະ vectorized expression evaluation |
| `net/` | ການ network primitives ທີ່ໃຊ້ຮ່ວມລະຫວ່າງ protocol ແລະ listener assembly |
| `kv/` | TiKV gRPC transport layer, coprocessor, flow control, Keyspace handles ແລະ transaction coordination |
| `engine/` | Directory metadata, AutoID, index, transaction storage, online DDL, partitioning, full-text search, org directory, usage metering ແລະ change capture |
| `sql/` | ໄຟລັງ SQL, ການສະແດງຜົນກາງ, ການປັບປຸງແຜນ, ໜ່ວຍປະມວນຜົນ, ເຄື່ອງຈັກແບບຈິງ ແລະ ໄທເກີ |
| `db/pg/` | ໂປຣໂຕຄອລ PostgreSQL, ການວິເຄາະ, ການຜູກ, ການເຂົ້າເຖິງເຄືອຂ່າຍ, ເອນຈິນ, ມຸມມອງລະບົບ ແລະ ການຄືນຂໍ້ມູນແບບສາງ |
| `db/valkey/` | ໂປຣໂຕຄອລ Valkey, ການຈັດເກັບ, ເຊີບເວີ, ການຄືນ, ຄິວ, Lua, JSON ແລະ ການຄົ້ນຫາ |
| `db/mariadb/`、`db/oracle/` | ໂປຣໂຕຄອລ ແລະ ການນຳໃຊ້ MariaDB ແລະ Oracle ໃນເສັ້ນທາງພັດທະນາ |
| `plugin/` | ໂປຣກຣາມຂະຫຍາຍພາກໃນຕົວ ແລະ ແດັບເຕີທີ່ເຂົ້າກັນໄດ້ກັບ PG C ABI |
| `app/` | ເວລາເຮັດວຽກແບບປະກອບໃນ, ເດໂມນບໍລິການ, ສ່ວນຕໍ່ໄປການຈັດການ ແລະ ເຄື່ອງມືແບບຄຳສັ່ງ |
| `dev/` | ເວລາເຮັດວຽກເຄື່ອງທົດສອບ ແລະ ເວລາເຮັດວຽກຊ່ວຍພັດທະນາ |
| `tests/` | ກໍລະນີທົດສອບການປະເມີນຄວາມເຂົ້າກັນໄດ້ຂອງສ່ວນຫຼັກ ແລະ ການກວດສອບຕັ້ງແຕ່ຕົ້ນຈົນຈົບ |

## ເລີ່ມຕົ້ນໄວໆດ້ວຍຄອນເທນເນີ

ຄັດໂຄປີ [ຊຸດຄວາມຮູ້ຝັງງານເຊີນຄອນເທນເນີ AnyDB](https://github.com/anydb-run/docker) ທີ່ແຍກຕ່າງຫາກ, ເພື່ອເປີດໃຊ້ຄລັສເຕີສາທິດ ຫຼື ສະພາບແວດລ້ອມການພັດທະນາສະຖານທີ່ທີ່ມີແຜງກອງທັບໃນຕົວໄດ້ດ້ວຍຄຳສັ່ງດຽວ:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# ຄລັສເຕີຫຼັກຂະໜາດນ້ອຍສຸດ (ຈັດເກັບຂໍ້ມູນຢ່າງຄົງຄົວໄປຍັງ ./data/pd ແລະ ./data/tikv)
./up.js

# ຫຼື ເປີດໃຊ້ສະພາບແວດລ້ອມການພັດທະນາສະຖານທີ່ດ້ວຍຄຳສັ່ງດຽວ, ເຊິ່ງລວມມີແຜງກອງທັບ pgAdmin 4 ແລະ phpMyAdmin ທີ່ບໍ່ຕ້ອງໃຊ້ລະຫັດຜ່ານ
./dev.js
```

ສຳລັບເຄືອຂ່າຍໃນຈີນແຜ່ນດິນໃຫຍ່, ສາມາດໃຊ້ທີ່ຢູ່ AtomGit `https://atomgit.com/anydb/docker.git` ແທນໄດ້; ສຳລັບຂໍ້ມູນເພີ່ມເຕີມກ່ຽວກັບຕົວເລືອກການຕັ້ງຄ່າ ແລະ ພາລາມິເຕີ, ກະລຸນາເບິ່ງ [docker](https://atomgit.com/anydb/docker).

## ການສ້າງ ແລະ ການດຳເນີນງານ

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### ການເຮັດວຽກການທົດສອບ

ໃນໄຟລ໌ຮາກຂອງຊຸດຄວາມຮູ້, ໃຫ້ເຮັດວຽກ `./test.sh` ເພື່ອເປີດໃຊ້ທຸກໆຟັງຊັນ, ດຳເນີນການທົດສອບປົກກະຕິ ແລະ ສະຫຼຸບຂໍ້ຜິດພາດ. ໃນຂະນະພັດທະນາ, ໃຊ້ `-p` ເພື່ອເລືອກແພັກເກດ ແລະ `--test` ເພື່ອເລືອກກຸ່ມການທົດສອບ, ເພື່ອຫຼີກລ່ຽງການທົດສອບທີ່ບໍ່ກ່ຽວຂ້ອງກັບການແກ້ໄຂ. ທ້າຍສາມາດເພີ່ມສ່ວນນ້ອຍຂອງກໍລະນີທົດສອບໄດ້.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

ກໍລະນີທົດສອບກ່ຽວກັບສິດ, ຄຳສັ່ງ, ເຄືອຂ່າຍ, ແລ່ນໄຟ ແລະ ການຈັດເກັບຂອງ Valkey ຢູ່ໃນ `access`, `command`, `network`, `pipeline` ແລະ `storage` ຕາມລຳດັບ. ກໍລະນີທົດສອບໃໝ່ໃຫ້ວາງໄວ້ໃນໄຟລ໌ທີ່ກ່ຽວຂ້ອງ ແລະ ລົງທະບຽນໂມດູນໃນ `main.rs`. ການທົດສອບທີ່ຕ້ອງການໜ່ວຍຈັດສັນທົ່ວໄປແຍກຕ່າງຫາກຈະຕ້ອງແກ້ໄຂເປັນເອກະລາດ.

ສ່ວນຕໍ່ໄປການຈັດການມີພື້ນທີ່ເຮັດວຽກແຍກຕ່າງຫາກ; ເຮັດວຽກ `./app/admin/test.sh` ເພື່ອກວດສອບສິດທາງທ້ອງຖິ່ນ ແລະ ການອ່ານ/ຂຽນການໃຊ້ງານ. ເພີ່ມ `--all` ເພື່ອກວດສອບການເປີດຖານຂໍ້ມູນແທ້, ກຸ່ມການຄຳນວນ ແລະ ຂັ້ນຕອນການວັດແທກໄປພ້ອມກັນ; ຈຳເປັນຕ້ອງສ້າງ `anydbd` ກ່ອນ.

### ການຕັ້ງຄ່າ

ໄຟລ໌ຕັ້ງຄ່າໃຊ້ຮູບແບບ [NestedText](https://nestedtext.org/) ແລະ ຖືກວິເຄາະໂດຍ [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: ຄຳນຳໜ້າຂອງພື້ນທີ່ກີ API v2 ທີ່ທຸກເອນຈິນໃຊ້ຮ່ວມກັນ.
- `node_id`: ລະຫັດຈຳນວນຂອງໂນດການຄຳນວນທີ່ບໍ່ຊ້ຳກັນທົ່ວໂລກ.
- `auto_create_keyspace`: ຖ້າພື້ນທີ່ກີບໍ່ມີຢູ່, ຈະສ້າງໂດຍອັດຕະໂນມັດຜ່ານ PD ຫຼືບໍ່.
- `worker_core_cnt`: ຈຳນວນຫຼັກຂອງໂນດເຮັດວຽກ. ລະບົບຈະຈັດສັນຫຼັກພື້ນຖານເພີ່ມເຕີມໜຶ່ງຫຼັກສຳລັບ CDC ແລະ GC ໂດຍອັດຕະໂນມັດ.
- `admin_listen`: ທີ່ຢູ່ສຳລັບຟັງການຕັ້ງຄ່າສ່ວນຕໍ່ໄປການຈັດການ ແລະ ດັດຊະນີຕິດຕາມ.
- `default_org_timeout`: ແມ່ແບບເວລາໝັ້ນທີ່ກຳນົດໄວ້ສຳລັບອົງກອນທີ່ສ້າງໃໝ່, ໜ່ວຍເປັນມິລລິວິນາທີ (`0` ໝາຍຄວາມບໍ່ມີຂໍ້ຈຳກັດ).
- `tls_mode`: ໂໝດຄວາມປອດໄພຂອງການສົ່ງຂໍ້ມູນ; ຮອງຮັບ `disabled`, `allow` ແລະ `require`, ໂດຍສອງໂໝດຫຼັງຈຳເປັນຕ້ອງຕັ້ງຄ່າທັງ `tls_cert` ແລະ `tls_key` ພ້ອມກັນ.
- `pg`, `mariadb`, `oracle`, `valkey`: ສ່ວນຕັ້ງຄ່າແຍກຕ່າງຫາກສຳລັບແຕ່ລະເອນຈິນ; `enabled` ຄວບຄຸມການເປີດ/ປິດການຟັງ, ແລະ `plain_listen` ຕັ້ງຄ່າທີ່ຢູ່ສຳລັບການຟັງແບບບໍ່ເຂົ້າລະຫັດ.
- `valkey.inline_value_max_byte`: ຂອບເຂດສູງສຸດສຳລັບການບັນທຶກຄ່າແບບ inline; ຖ້າເກີນກວ່ານີ້ຈະຖືກຍ້າຍໄປຍັງເສັ້ນທາງການແບ່ງສ່ວນ.
- `tikv.pd_endpoint_li`: ລາຍການທີ່ຢູ່ຂອງໂນດ PD ທີ່ແຍກດ້ວຍຈຸລະພາກ.

## ການປ່ອຍຕົວແບບກະກຽມໄວ້ ແລະ ການສ້າງແບບຂ້າມແພລດຟອມ

ທຸກຄັ້ງທີ່ push tag `pg-v*`, ເວີກໂຟລ໌ຈະສ້າງແພັກເກດປ່ອຍຕົວສຳລັບຫົວໜ່ວຍເປົ້າໝາຍ 6 ການ (Linux, macOS ແລະ Windows (MSVC)) ແບບຄູ່ໄປພ້ອມໃນ Linux container (`anydb.pg-<os>-<arch>.tar.zst` ແລະ `SHA256SUMS.txt`), ແລະ ປ່ອຍຕົວໄປຍັງ GitHub Releases.

ຂັ້ນຕອນການສ້າງແບບຝຶກພື້ນທີ່, ກວດສອບ ແລະ ປ່ອຍຕົວດ້ວຍຄລິກດຽວ:

```bash
# ສ້າງແບບ cross-compile ໃນ Docker ພື້ນທີ່ ແລະ ກວດສອບທຸກຫົວໜ່ວຍເປົ້າໝາຍ (ໂດຍປົກກະຕິໃຊ້ແຫຼ່ງ image ຈາກ ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# ສຳຫຼວດ ຫຼື ດຳເນີນການປ່ອຍຕົວດ້ວຍຄລິກດຽວ (ອັບເດດ VERSION, commit, ສ້າງ tag ແລະ push ໄປ GitHub ຜ່ານ SSH)
./dist.js --dry-run
./dist.js
```

ສຳລັບຄຳອະທິບາຍກ່ຽວກັບ environment variable ແບບເຊັດຊັ້ນ (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), ການອັບເດດ image ແບບຕາມເວລາ ແລະ ສະຄຣິບເວີກໂຟລ໌, ໃຫ້ເບິ່ງ [ການປ່ອຍຕົວຂ້າມແພລດຟອມ ແລະ ການລວມເຂົ້າຢ່າງຕໍ່ເນື່ອງ](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

ສຳລັບຜົນການທົດສອບຄວາມກົດດັນດ້ານປະສິດທິພາບ ແລະ ການປຽບທຽບ, ກະລຸນາເບິ່ງ [bench](https://atomgit.com/anydb/bench).
