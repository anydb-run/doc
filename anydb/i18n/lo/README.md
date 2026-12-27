<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lo/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lo/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lo/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lo/mobile.24.svg" width="100%" alt="ກົດເພື່ອລອງໃຊ້ AnyDB ຖານຂໍ້ມູນແບບກະຈາຍຫຼາຍໂປຣໂຕຄໍ" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB ແມ່ນຖານຂໍ້ມູນຫຼາຍໂປຣໂຕຄອນທີ່ຂຽນດ້ວຍ Rust ທັງໝົດ, ສ້າງບົນພື້ນຖານການຕິດຕໍ່ເກັບຂໍ້ມູນແບບ key-value ທີ່ເປັນເອກະພາບ, runtime ແບບ lock-free ທີ່ແບ່ງປັນໃນແກນດຽວ ແລະ engine ເກັບຂໍ້ມູນຄວາມໜາແໜ້ນສູງໃນທ້ອງຖິ່ນ.

ມັນລວມໂປຣໂຕຄອນຫຼາຍຊະນິດເຂົ້າກັບ engine ເກັບຂໍ້ມູນທີ່ເປັນເອກະພາບ, ພື້ນຖານ multi-tenant ແລະ ການວັດແທກການນຳໃຊ້, ໂດຍບໍ່ຈຳເປັນຕ້ອງຮັກສາ instance ແຍກຕ່າງຫາກສຳລັບ engine ຕ່າງໆ. ມັນຮອງຮັບການຂະຫຍາຍຕົວຢ່າງລຽບລື່ນ ແລະ ການຢຸດພັກແບບ dehydrate ຂອງການເຊື່ອມຕໍ່ທີ່ວ່າງເປົ່າຫຼາຍລ້ານ.

ນອກຈາກການເປັນຊຸດຂໍ້ມູນຫຼັກແບບອື່ນດັ່ງກ່າວ, AnyDB ຍັງສາມາດເຕີມເປັນ replica ຂອງ PostgreSQL (PG) ຫຼື Valkey (Redis) ຊຸດຂໍ້ມູນຫຼັກທີ່ມີຢູ່ແລ້ວ, ສຳລັບການກໍານົດ backup ທີ່ຫ່າງກັນ, ການວິເຄາະແບບອ່ານເທົ່ານັ້ນ, ແລະການຍ້າຍຂໍ້ມູນທີ່ເພີ່ມເຕີມ. ຄວາມສາມາດທີ່ເທົ່າກັບຂອງ MariaDB ແລະ Oracle ຍັງຢູ່ໃນ roadmap.

## ການຮອງຮັບໂປຣໂຕຄອນ

PostgreSQL ແລະ Valkey ຖືກເປີດໃຊ້ຢູ່ຝ່າຍເຊີເວີໂດຍຄ່າເລີ່ມຕົ້ນ, ສາມາດຕັດຫຼຸດຕາມຄວາມຕ້ອງການໄດ້ຜ່ານແຟັກຄຸນລັກສະນະຂອງ Cargo. MariaDB ແລະ Oracle ບໍ່ຢູ່ໃນຊຸດຄຸນລັກສະນະເລີ່ມຕົ້ນ, ຕ້ອງເປີດຢ່າງຊັດເຈນ. ແຕ່ລະໂປຣໂຕຄອນຮັບຟັງພອດແຍກຕ່າງຫາກ, ແລະແຍກເຂດຂໍ້ມູນສະເພາະຂອງມັນຜ່ານຄຳນຳໜ້າ keyspace, ເຮັດໃຫ້ອິນສະຕັນດຽວສາມາດໂຮສຫຼາຍພື້ນທີ່ເຮັດວຽກໂດຍບໍ່ລົບກວນກັນ.

- PostgreSQL（`pg`, ເປີດໃຊ້ໂດຍຄ່າເລີ່ມຕົ້ນ, ພອດເລີ່ມຕົ້ນ `5432`）：ໂປຣໂຕຄອນ PostgreSQL 19 ແລະການສຳເນົາແບບລໍຈິກສອງທິດທາງທີ່ອີງໃສ່ `pgoutput`.
- Valkey（`valkey`, ເປີດໃຊ້ໂດຍຄ່າເລີ່ມຕົ້ນ, ພອດເລີ່ມຕົ້ນ `6379`）：ໂປຣໂຕຄອນ Valkey 9.2（RESP2 ເປັນຄ່າເລີ່ມຕົ້ນ, ອັບເກຣດເປັນ RESP3 ຜ່ານ `HELLO 3`）、Lua 5.1/ຟັງຊັນ（RESP2 ເປັນຄ່າເລີ່ມຕົ້ນ, ເປີດໃຊ້ RESP3 ຜ່ານ `setresp(3)`）ແລະການສຳເນົາ `PSYNC2`/AOF.
- MariaDB（`mariadb`, ປິດໃຊ້ໂດຍຄ່າເລີ່ມຕົ້ນ, ຢູ່ໃນແຜນການພັດທະນາ, ພອດເລີ່ມຕົ້ນ `3306`）：ໂປຣໂຕຄອນ MariaDB 13.2 ແລະການສຳເນົາ Binlog ສອງທິດທາງ.
- Oracle（`oracle`，ປິດໃຊ້ງານໂດຍຄ່າເລີ່ມຕົ້ນ、ແຜນທາງ，ພອດເລີ່ມຕົ້ນ `1521`）：ອີງໃສ່ຄວາມໝາຍ、ໂປຣໂຕຄໍ TNS ແລະ ກະແສການປ່ຽນແປງແບບລໍກິກຂອງ [IvorySQL](https://github.com/IvorySQL/IvorySQL)。

ການທົດສອບ e2e ທີ່ກວມເອົາຄວາມຊ່ວງກັນກັບຫຼັກການເຮັດວຽກຂອງ applications ແລະ tool ທີ່ເປັນ open source, ເຫັນລາຍລະອຽດໃນ [compat](https://atomgit.com/anydb/compat).

## Replica ແລະ backup ທີ່ຫ່າງກັນ

ໂດຍການເອົາ natural replica stream ຂອງແຕ່ລະປະເພດ, AnyDB ສາມາດ sync ຂໍ້ມູນແບບ replica, ໂດຍບໍ່ຕ້ອງປ່ຽນ server ຫຼື code ຂອງ application:

- ການສຳຮອງ DR ແບບໄກ: ຕິດຕາມການປ່ຽນແປງຂອງເສື່ອຫຼັກຂ້າງເທິທີ່ເດີນຜ່ານຫຼາຍ data center, ແລ້ວນຳໄປຂູ້ນໄວ້ໃນການເກັບຮັກສາ key-value ທຳມະດາ.
- ຫານຫານ read-only ແລະ ສະຖິຕິ: ປະຕິບັດການຖາມ read-only, ອອກສະຖິຕິ, ແລະ ກວດ backup, ເພື່ອຫຼຸດປະຕິບັດການຂອງ upstream server.
- ການປ້ອງກັນ loop ແລະ ການຍ້າຍຂໍ້ມູນແບບ gradual: ໃຊ້ transaction source identifier ເພື່ອປ້ອງກັນ replica loop, ຢູ່ຕໍ່ການປຽບທຽບການຂຽນ 2 ຕາງ ແລະ ການທົດລອງຍ້າຍຂໍ້ມູນ.

## ການຈັດການຜູ້ເຊົ່າຫຼາຍລາຍ ແລະ ການຄຸ້ມຄອງ

- ການແຍກໂຕລະຫວ່າງອົງກອນກັບເສື່ອຂໍ້ມູນ: ສະໜັ້ງ `u64` ເປັນ identifier ຂອງອົງກອນ ແລະ `u64` ເປັນ identifier ຂອງເສື່ອຂໍ້ມູນ. ອົງກອນທີ່ບໍ່ມີການເຮັດວຽກ (idle) ເກີບ metadata ປະມານ 1 KB ແທ້, ບໍ່ໄດ້ກຳນົດ thread ທີ່ແຈກແຈງໂດຍສະເພາະ ຫື່ງ area ທີ່ຫວ່າງ.
- Connection scheduling ແລະ ການຫຼຸດ state: ໃຊ້ [hio](https://crates.io/crates/hio) ເພື່ອ per-core binding ແລະ lock-free network event loop. State ຂອງ connection ທີ່ບໍ່ມີການເຊື່ອມຕໍ່ສາມາດຖືກ drain ແລະ suspend, ເພື່ອຄວບຄຸມ memory baseline ໃຫ້ຢູ່ໃນຂອບເຂດທີ່ຕ້ອງການ.
- ການຄວບຄຸມ timeout 4 ລະດັບ: ນຳຄ່າ non-zero ທີ່ຕ່ຳສຸດໃນ organization, database, user ແລະ session ເປັນ timeout ຂອບເຂດ, ຕັ້ງກາບ slow query ແລະ long transaction ແບບດຽວກັນ.
- Usage metering ແລະ cost allocation: ວັດແທກ read/write, compute ແລະ storage usage ໂດຍ real-time ແບບ organization, database ແລະ user, ເພື່ອສ້າງ multi-org billing system.

## ຊຸດຂໍ້ມູນຂະໜາດໃຫຍ່ ແລະ ການແຍກຄຳພາສາປາກ

- ການເກັບຮັກສາ container ຂະໜາດຫຼາຍລ້ານ: Container ດ້ວຍ Hash, Set, ZSet, List, Stream ແລະ Bitmap ທາງໃນ Valkey (Redis) ຈະຖືກປັດທິນເປັນ sub-key ທີ່ມີ version ແລ້ວນຳໄປຂູ້ນໄວ້ໃນການເກັບຮັກສາ key-value. Container ແຜ່ນໃຫຍ່ຈະຖືກລຶບໂດຍການປ່ຽນ version ລວມກັບການສະກັດສຸກ background ແບບ async, ແລະການເຕືອນ blocking queue ຖືກນຳໂດຍ change stream ແລະ inter-core notification.
- ການແຍກຄຳພາສາປາກ ແລະ full-text search: SQL full-text search ແລະ Valkey Search ຈະໃຊ້ [mcut](https://crates.io/crates/mcut) ເພື່ອແຍກຄຳພາສາປາກ, ແລະໃຊ້ [lexf](https://crates.io/crates/lexf) ເພື່ອ lemma normalization ເພື່ອສ້າງ inverted index.

## Roadmap: MariaDB ແລະ Oracle

ເວລານີ້ scope ທີ່ໃຫ້ user ລວມມີ PostgreSQL, Valkey ແລະ shared infrastructure. MariaDB ແລະ Oracle ປະເພດ, dialect, system views, replica ແລະ compatibility suite ຍັງຢູ່ໃນ codebase ແລະ regression test gate, ແຕ່ບໍ່ລວມໃນ default release:

- `app/srv` ແລະ `app/embed` default Cargo features ມີພຽງ `pg`, `valkey`, `builtin_all` ແລະ `pg_abi` ເທົ່ານັ້ນ; ການ build MariaDB ຫຼື Oracle ຕ້ອງເປີດ `mariadb` ຫຼື `oracle` feature ໃຫ້ເຫັນ.
- Container ແລະ local dev config ເປັນ default ຕັ້ງ `mariadb.enabled` ແລະ `oracle.enabled` ເປັນ `false`; specific integration config ສາມາດເປີດໃຊ້ໃໝ່.
- Task cards ທີ່ກ່ຽວຂ້ອນຢູ່ໃນ `issue/next/` directory, ແຍກໂດຍ compatibility suite, management, replica, ecosystem applications ແລະ performance ຕາມລຳດັບ. ເວລານີ້ mainline ຍັງບໍ່ມີ parallel dev channel ໃຫ້ມັນ.
- `./test.sh` ແລະ `./sh/clippy.sh` ຍັງໃຊ້ `--all-features`, ດັ່ງນັ້ນ existing tests ສຳລັບ 2 engines ຍັງເປັນ regression test gate, ບໍ່ແມ່ນ current acceptance target.

ຖ້າຕ້ອງການເປີດໃຊ້ໃໝ່, ຕ້ອງເຮັດ PostgreSQL, Valkey ແລະ shared infrastructure P0/P1 backlog ກ່ອນ, ໃຫ້ at least 1 reproducible real app acceptance path, ແລະ ຢຶ່ນແນ່ນວ່າມັນຈະບໍ່ໃຊ້ shared executor ຫຼື protocol path ໃໝ່.

## ໂຄງສ້າງໂມດູນ

- `core/`: ຕົວເລກພື້ນຖານທີ່ບໍ່ຂຶ້ນກັບ protocol, arithmetic coding, ການ serialize ທູບເລກ (tuple), ໂຄງສ້າງພື້ນຖານສຳລັບ full-text ແລະການຄຳນວນ expression ແບບ vectorized.
- `net/`: ຄະແນນ net primitive ທີ່ແບ່ງໃຫ້ຫຼາຍ protocol ແລະການສ້າງ listener.
- `kv/`: ຫຼັງຂໍ້ມູນ key-value ທຳມະດາ (`spi`), ເກນແນວ compact, ອິນຊີນ local LSM, ຕາມການ MVCC, ການ route ໂດຍ shard, RPC ແລະການ compress ແບບ async.
- `engine/`: metadata ຂອງ catalog, AutoID, ຫຼັງ index, ການເກັບຮັກສາ transaction, online DDL, ການແບ່ງ partition, ຄົ້ນຫາ full-text, ຈາງອົງກອນ, ການວັດ usage ແລະ change capture.
- `sql/`: ຟາເນວ SQL, intermediate representation, ການ optimize plan, executor, virtual machine ແລະ trigger.
- `db/pg/`: protocol ຂອງ PostgreSQL, ການ parse, ການ bind, ການເຂົ້າຮ່າງ network, ອິນຊີນ, ອັງການ view ທີ່ແບ່ງສູນ ແລະ logical replication.
- `db/valkey/`: protocol ຂອງ Valkey, ການເກັບຮັກສາ, ເຄື່ອງ server, ການ copy, ຊຳບັນ queue, Lua, JSON ແລະການຄົ້ນຫາ.
- `db/mariadb/`, `db/oracle/`: protocol ແລະການຈັດສັນ MariaDB ກັບ Oracle ທີ່ມີໃນ roadmap.
- `plugin/`: plugin ແຍກແບບ build-in ແລະ adapter ທີ່ສະໜັ້ງ PG C ABI.
- `app/`: runtime ແບບ embedded, ເທຢິດ process ທີ່ເຮັດວຽກພ້າມແບບ background (daemon), ຫຼັງຂໍ້ມູນສຳລັບການບໍລິຫານ ແລະເຄື່ອງ tool ແບບ command line.
- `dev/`: ເຄື່ອງ test stub ແລະ runtime ທີ່ຊ່ວຍການພັດທະນາ.
- `tests/`: ວິທີການ test ສຳລັບການວັດແທກ compatibility ຂອງແນວໃຈ ແລະ end-to-end.

## ເລີ່ມຕົ້ນໄວໆດ້ວຍຄອນເທນເນີ

ຈຶ່ງ copy [ຊຳບັນ AnyDB ສຳລັບ container deployment](https://github.com/anydb-run/docker) ທີ່ແຍກຕົກ, ຈະສາມາດເປີດ environment ສຳລັບການພັດທະນາແບບ local single-node ຫື່ງແບບທີ່ມີ console ທີ່ແທ້ຄືນໄດ້ດ້ວຍກຳນົດດຽວ:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# service ແບບ single-node ທີ່ບໍ່ໃຫຍ່ (ຂໍ້ມູນຖືກນຳໄປຂູ້ນໄວ້ຢ່າງຍືນດຽວຢູ່ ./data/anydb)
./up.js

# ຫື່ງເປີດ local development environment ດ້ວຍກຳນົດດຽວ ທີ່ມີ console ຂອງ pgAdmin 4, phpMyAdmin ແລະ DbGate ທີ່ບໍ່ຕ້ອງ password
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
```

- `keyspace_prefix`: ຄຳໜັງ key-space ທີ່ມຸ່ມຕ່າງໆທຳມະດາ.
- `node_id`: ຕົວເລກ node ທີ່ແຕກຕ່າງທຸກສ່ວນ.
- `auto_create_keyspace`: ຖ້າ key-space ບໍ່ມີ, ຕ້ອງສ້າງຢ່າງອັດຕະໂນມັດ ຫື່ງບໍ່.
- `worker_core_cnt`: ຈຳນວນຫຼັກຂອງໂນດເຮັດວຽກ. ລະບົບຈະຈັດສັນຫຼັກພື້ນຖານເພີ່ມເຕີມໜຶ່ງຫຼັກສຳລັບ CDC ແລະ GC ໂດຍອັດຕະໂນມັດ.
- `admin_listen`: ທີ່ຢູ່ສຳລັບຟັງການຕັ້ງຄ່າສ່ວນຕໍ່ໄປການຈັດການ ແລະ ດັດຊະນີຕິດຕາມ.
- `default_org_timeout`: ແມ່ແບບເວລາໝັ້ນທີ່ກຳນົດໄວ້ສຳລັບອົງກອນທີ່ສ້າງໃໝ່, ໜ່ວຍເປັນມິລລິວິນາທີ (`0` ໝາຍຄວາມບໍ່ມີຂໍ້ຈຳກັດ).
- `tls_mode`: ໂໝດຄວາມປອດໄພຂອງການສົ່ງຂໍ້ມູນ; ຮອງຮັບ `disabled`, `allow` ແລະ `require`, ໂດຍສອງໂໝດຫຼັງຈຳເປັນຕ້ອງຕັ້ງຄ່າທັງ `tls_cert` ແລະ `tls_key` ພ້ອມກັນ.
- `pg`, `mariadb`, `oracle`, `valkey`: ສ່ວນຕັ້ງຄ່າແຍກຕ່າງຫາກສຳລັບແຕ່ລະເອນຈິນ; `enabled` ຄວບຄຸມການເປີດ/ປິດການຟັງ, ແລະ `plain_listen` ຕັ້ງຄ່າທີ່ຢູ່ສຳລັບການຟັງແບບບໍ່ເຂົ້າລະຫັດ.
- `valkey.inline_value_max_byte`: ຂອບເຂດສູງສຸດສຳລັບການບັນທຶກຄ່າແບບ inline; ຖ້າເກີນກວ່ານີ້ຈະຖືກຍ້າຍໄປຍັງເສັ້ນທາງການແບ່ງສ່ວນ.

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
