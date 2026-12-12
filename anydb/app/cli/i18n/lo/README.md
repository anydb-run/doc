# anydb_cli

`anydb` ແມ່ນຈຸດເຂົ້າໃຊ້ງານແບບຄຳສັ່ງທີ່ເປັນເອກະພາບຂອງ anydb: ມັນທັງເປັນໂຄລາຍແອັບ PostgreSQL v3 ແບບໂຕ້ຕອບທີ່ພັດທະນາດ້ວຍ Rust ລ້ວນໆ ແລະ ເປັນເຄື່ອງມືດຳເນີນງານແບບບໍລິບູນສຳລັບຜູ້ເຊົ່າ, ຖານຂໍ້ມູນ, ບົດບາດ, ການປະກອບ ແລະ ການຄິດຄ່າບໍລິການ. ຊື່ໄຟລ໌ໄບນາຣີແມ່ນ `anydb`, ຊື່ crate ແມ່ນ `anydb_cli`, ແລະ ໄດ້ຕັ້ງໃຈບໍ່ໃຫ້ພຶ່ງພາ `app/embed` ເພື່ອໃຫ້ສາມາດສ້າງພ້ອມກັບເອັນຈິນແບບ embedded ໄດ້.

ຊັ້ນໂປຣໂຕຄົນນຳໃຊ້ຄືນ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ສຳລັບການແບ່ງເຟຣມ ແລະ ການສົ່ງຂໍ້ມູນ TLS, ລວມທັງ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) ສຳລັບແພັກເກດເລີ່ມຕົ້ນ, SCRAM-SHA-256, ການເຂົ້າລະຫັດ ແລະ ການແກະລະຫັດ `RowDescription` ແລະ `DataRow`. ຄຳສັ່ງ keyspace ແລະ ການກວດກາຈະເຂົ້າເຖິງຜ່ານ PD HTTP API v2 ໂດຍບໍ່ຈຳເປັນຕ້ອງເລີ່ມຕົ້ນ runtime ຂອງ TiKV client.

## ຄຸນສົມບັດ

- ໃນ runtime `hio` ແບບ single-core, ການເຊື່ອມຕໍ່, TLS ແລະ ຄຳຮ້ອງຂໍ PD HTTP ລ້ວນແຕ່ດຳເນີນການໃນ core ດຽວກັນ, ບໍ່ມີການແບ່ງປັນສະຖານະຂ້າມ thread.
- `clap_args` ຮັບຜິດຊອບການວິເຄາະຄຳສັ່ງ, ຮອງຮັບ `--version` / `--help` ໂດຍອັດຕະໂນມັດ; ຄຳສັ່ງຍ່ອຍແຕ່ລະອັນມີໜ້າຄູ່ມືຂອງຕົນເອງ.
- `serde_nt` ອ່ານການກຳນົດຄ່າແບບ NestedText; ລຳດັບຄວາມສຳຄັນແມ່ນກຳນົດຄົງທີ່ວ່າ: ຄຳສັ່ງ > ຕົວແປສະພາບແວດລ້ອມ > `.nt` > ຄ່າເລີ່ມຕົ້ນ.
- ການຢືນຢັນຕົວຕົນຮອງຮັບ cleartext, MD5 ແລະ SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ແລະ `--no-tls` ຄວບຄຸມຄວາມປອດໄພຂອງການສົ່ງຂໍ້ມູນ; `--no-tls` ມີລຳດັບຄວາມສຳຄັນສູງສຸດ.
- ຜົນລັບຈະຖືກສະແດງເປັນຕາຕະລາງທີ່ຈັດແນວ, CSV ຫຼື JSON ຢ່າງເປັນເອກະພາບ; ໃນ JSON, ຄ່າປະເພດຈຳນວນເຕັມ, ທົດສະນິຍົມ ແລະ ບູລຽນຈະຖືກຮັກສາປະເພດເດີມໄວ້, ສ່ວນທີ່ເຫຼືອຈະຖືກສະແດງເປັນສະຕຣິງ.
- ເມື່ອ `42501` ຖືກສົ່ງກັບມາຈາກຝ່າຍເຊີບເວີ, ໂປຣເຊສຈະອອກດ້ວຍລະຫັດທີ່ບໍ່ແມ່ນສູນ ແລະ ສະແດງ HINT ທີ່ສາມາດດຳເນີນການຕໍ່ໄດ້.

## ການສ້າງ ແລະ ການເຮັດວຽກ

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ຍັງສາມາດເຮັດວຽກໂດຍກົງໄດ້:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ຕົວເລືອກທົ່ວໄປ

| ຕົວເລືອກ | ຄຳອະທິບາຍ |
| --- | --- |
| `--host <HOST>` | ທີ່ຢູ່ຂອງ PostgreSQL / anydbd, ເລີ່ມຕົ້ນເປັນ `127.0.0.1` |
| `--port <PORT>` | ພອດ, ເລີ່ມຕົ້ນເປັນ `5432` |
| `--user <USER>` | ບົດບາດທີ່ໃຊ້ລອກອິນ, ສາມາດຂຽນເປັນ `role@tenant` |
| `--password <PASSWORD>` | ລະຫັດຜ່ານ; ຖ້າບໍ່ໄດ້ກຳນົດຈະອ່ານຈາກ `PGPASSWORD` |
| `--database <DATABASE>` | ຖານຂໍ້ມູນເປົ້າໝາຍ |
| `--tenant <TENANT>` | ຜູ້ເຊົ່າຂອງຊ່ວງ session; ມີຄວາມສຳຄັນສູງກວ່າຜູ້ເຊົ່າໃນ `role@tenant` |
| `--keyspace-prefix <PREFIX>` | ຄຳນຳໜ້າ keyspace ຂອງ API v2, ເລີ່ມຕົ້ນເປັນ `anydb` |
| `--pd <PD>` | ທີ່ຢູ່ PD HTTP, ເລີ່ມຕົ້ນເປັນ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | ບັງຄັບໃຊ້ຂໍ້ມູນແບບ cleartext, ຫຼີກລ່ຽງ `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, ເລີ່ມຕົ້ນເປັນ `table` |
| `--config <PATH>` | ອ່ານໄຟລ໌ການກຳນົດຄ່າ `.nt` |

`--keyspace-prefix` ທີ່ກຳນົດຢ່າງຊັດເຈນຈະຖືກສົ່ງໄປໃຫ້ anydbd ໃນຖານະພາລາມິເຕີເລີ່ມຕົ້ນ `keyspace` ແລະ ຍັງຖືກນຳໃຊ້ໂດຍຄຳສັ່ງຍ່ອຍ `keyspace` / `doctor` ເພື່ອເຂົ້າເຖິງ PD API v2.

ການກຳນົດເສັ້ນທາງການລອກອິນຈະສອດຄ່ອງກັບ `pg/server`:

1. `--tenant` ຖືກສົ່ງຜ່ານພາລາມິເຕີເລີ່ມຕົ້ນ `tenant` ແລະ `options=-c tenant=...`.
2. `--user role@tenant` ຈະສົ່ງຊື່ບົດບາດແບບປະສົມໄປໃຫ້ຝ່າຍເຊີບເວີວິເຄາະໂດຍກົງ.
3. TLS SNI ໃຊ້ `--host`; ເມື່ອເອກະສານ SSL ຖືກກວດຄອບຄຸມຕາມຂໍ້ກຳນົດ `<tenant>.domain`, ຝ່າຍເຊີບເວີຈະຖອດຖອນຜູ້ເຊົ່າຈາກ label ທີ່ຢູ່ຊ້າຍສຸດ.

## ໄຟລ໌ການກຳນົດຄ່າ

ຕົວຢ່າງການກຳນົດຄ່າແບບ NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` ຈະຖືກໃຊ້ເປັນຄ່າປອກປອມສຳລັບ `statement_timeout` ກໍຕໍ່ເມື່ອ `tenant create` / `tenant set-timeout` ບໍ່ໄດ້ກຳນົດພາລາມິເຕີເວລາໝົດໃດໆຢ່າງຊັດເຈນ. CLI ຈະບໍ່ກຳນົດຂອບເຂດເທິງແບບສາກົນ; ຂອບເຂດສຸດທ້າຍຈະເລືອກຄ່າທີ່ບໍ່ແມ່ນສູນທີ່ຕ່ຳທີ່ສຸດຈາກສີ່ຊັ້ນຄື: ຜູ້ເຊົ່າ, ຖານຂໍ້ມູນ, ບົດບາດ ແລະ ຊ່ວງ session.

## ຄຳສັ່ງຍ່ອຍ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ສາມາດໃຊ້ຊ້ຳໄດ້. ໃນໂໝດໂຕ້ຕອບ, ຄຳສັ່ງຈະສິ້ນສຸດດ້ວຍ `;` ແລະ ຈະອອກດ້ວຍ `\q`, `quit` ຫຼື `exit`. `RowDescription` ແລະ `DataRow` ຖືກວິເຄາະໂດຍຊັ້ນໂປຣໂຕຄົນໂດຍກົງ; ໂໝດຕາຕະລາງຈະເກັບກຳແຕ່ລະແຖວເພື່ອຄຳນວນຄວາມກວ້າງຂອງຄໍລຳ, ແລະ ກໍຮອງຮັບ CSV / JSON ເຊັ່ນກັນ.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ໃນສະພາບເລີ່ມຕົ້ນຈະພຽງແຕ່ໂຫຼດ; ຖ້າບໍ່ມີຢູ່, ໃຫ້ເພີ່ມ `--auto-create` ເພື່ອດຳເນີນການ `POST /pd/api/v2/keyspaces`. `state` ຈະສົ່ງກັບລະຫັດການອອກທີ່ບໍ່ແມ່ນສູນ ຖ້າສະຖານະບໍ່ແມ່ນ `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` ຈະດຳເນີນ `SET anydb.tenant` ໃນຊ່ວງ session ປັດຈຸບັນ ແລະ ຄ່າຈະບໍ່ຖືກຮັກສາໄວ້ຫຼັງຈາກໂປຣເຊສອອກ; ຄຳສັ່ງຕໍ່ໄປກະລຸນາສົ່ງ `--tenant acme` ຢ່າງຊັດເຈນ.

ພາລາມິເຕີເວລາໝົດຮອງຮັບຄຳຕໍ່ທ້າຍ `ms`, `s`, `m`, `h`, `d` ເພື່ອສ້າງ `CREATE TENANT ... WITH (...)` ຫຼື `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

ເມື່ອ `SET` ເກີນຂອບເຂດສູງສຸດຂອງຜູ້ເຊົ່າປັດຈຸບັນ ຫຼື ກຳນົດຂອບເຂດສູງສຸດພາຍໃນຜູ້ເຊົ່າເປັນ `0`, ຝ່າຍເຊີບເວີຈະສົ່ງກັບ `42501`; CLI ຈະສະແດງຄ່ານີ້ຕາມເດີມ ແລະ ແນະນຳໃຫ້ຫຼຸດຄ່າລົງ ຫຼື ຕິດຕໍ່ `TenantAdmin`. `RESET` ຈະເຮັດໃຫ້ຊັ້ນລຸ່ມດຶງຄືນຂອບເຂດສູງສຸດຂອງຜູ້ເຊົ່າອີກຄັ້ງ.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ບົດບາດຖືກຈັດເກັບໄວ້ໃນ `SYS_META_ROLE` (ໂຕຈັງຫວະທາງກາຍ 14) ແລະ ຖືກແຍກຕາມຜູ້ເຊົ່າ; ບົດບາດທີ່ມີຊື່ດຽວກັນຈະບໍ່ສາມາດເບິ່ງເຫັນໄດ້ໃນຜູ້ເຊົ່າອື່ນ. `--conn-limit` ແລະ ຂອບເຂດເວລາໝົດກໍຖືກຈຳກັດໂດຍຂອບເຂດສູງສຸດຂອງຜູ້ເຊົ່າເຊັ່ນກັນ.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` ເຮັດການແບ່ງໜ້າແບບ keyset ຕາມ `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), ຄຳນວນແຮຊໄຊ XOF ແບບກຳນົດຄ່າໄດ້ 256 ບິດແບບໄຫຼຕາມແຕ່ລະແຖວ (`ihash`), ບໍລິມາດການໃຊ້ໜ່ວຍຄວາມຈຳເປັນ O(1). ແຕ່ລະບລັອກຈະທຽບທຽບຈຳນວນແຖວ ແລະ ແຮຊໄຊ, ຄວາມແຕກຕ່າງຊຶ່ງພົບທຳອິດຈະສະແດງຈຳນວນແຖວທີ່ກວດສອບສຳເລັດ ແລະ ສົ່ງຄ່າກັບຄືນທີ່ບໍ່ແມ່ນສູນ. `--sslmode` / `--no-tls` ມີຜົນກັບທັງສອງຝັ່ງພ້ອມກັນ.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

ຄຳຖາມແບບອ່ານຢ່າງດຽວສຳລັບ `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ແລະ `pg_billing_usage_daily`. ເມື່ອ `export` ໃຊ້ຮູບແບບລວມເປັນ `table` ຈະປ່ຽນໄປໃຊ້ CSV ໂດຍອັດຕະໂນມັດ, ສາມາດໃຊ້ `--format json` ເພື່ອສົ່ງອອກເປັນ JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ກວດສອບຕາມລຳດັບ: ເວີຊັນ PD, ສະຖານະ keyspace ຂອງ API v2, ຈຳນວນ Region, ລາຍການ Store (ລວມທັງ `slow_score` ຖ້າ PD ສະໜອງໃຫ້), ແລະ ການເຊື່ອມຕໍ່ແບບບໍ່ເຂົ້າລະຫັດຜ່ານພອດ PostgreSQL ພ້ອມທັງການຕອບກັບ `SSLRequest`. ຖ້າການກວດກາ PD, TiKV (ຈຳນວນ Region ຫຼື ສະຖານະ Store) ຫຼື PostgreSQL ລົ້ມເຫຼວ, ຫຼື keyspace ບໍ່ມີ, ບໍ່ໄດ້ເປີດໃຊ້, Store ຢູ່ນອກລະບົບ, ເປັນຂໍ້ໝາກ ຫຼື `slow_score` ສູງກວ່າ 1, ຈະສົ່ງຄ່າກັບຄືນທີ່ບໍ່ແມ່ນສູນ; ຢ່າງໃດກໍຕາມ ຜົນການວິເຄາະຈະຍັງຖືກສະແດງອອກຢ່າງຄົບຖ້ວນ.

## ຂໍ້ມູນກ່ຽວກັບ TLS

- `disable`: ສົ່ງພຽງ `StartupMessage` ແບບບໍ່ເຂົ້າລະຫັດ.
- `allow`: ສົ່ງ `StartupMessage` ແບບບໍ່ເຂົ້າລະຫັດກ່ອນ; ຖ້າເຊີບເວີປະຕິເສດ (ເຊັ່ນ `28000`) ຈະເຊື່ອມຕໍ່ໃໝ່ ແລະ ອັບເກຣດເປັນ TLS ຜ່ານ `SSLRequest`. ເຂົ້າກັນໄດ້ກັບ libpq.
- `prefer`: ສົ່ງ `SSLRequest` ກ່ອນ; ຖ້າເຊີບເວີຍິນຍອມຈະອັບເກຣດເປັນ TLS, ຖ້າປະຕິເສດ ຫຼື ການຈັບມືລົ້ມເຫຼວຈະກັບຄືນໃຊ້ແບບບໍ່ເຂົ້າລະຫັດ.
- `require`: ຕ້ອງອັບເກຣດເປັນ TLS, ແຕ່ບໍ່ກວດສອບใบຮັບປະກັນ (ເຊິ່ງມີຄວາມໝາຍຄືກັນກັບ libpq).
- `verify-ca`: ກວດສອບລຳດັບຊັ້ນຂອງใบຮັບປະກັນ ແຕ່ບໍ່ກວດສອບຊື່ເຮັດໂຮສ; `verify-full`: ກວດສອບທັງລຳດັບຊັ້ນຂອງใบຮັບປະກັນ ແລະ ຊື່ເຮັດໂຮສພ້ອມກັນ. ໃນການອ່ານໃບຮັບປະກັນຮາກຈະໃຫ້ຄວາມສຳຄັນກັບ `SSL_CERT_FILE` ກ່ອນ, ຖ້າບໍ່ມີຈະລອງກວດຫາ bundle ຂອງລະບົບທີ່ພົບເລື້ອຍຕາມລຳດັບ (ເຊັ່ນເສັ້ນທາງ Debian, RHEL, Alpine), ແລະ ສຸດທ້າຍຈະກັບຄືນໃຊ້ໄດເຣັກໂຕຣີ `SSL_CERT_DIR`.

## ຂໍ້ຈຳກັດທີ່ຮູ້ຈັກ

- `repl slot-status` ສະແດງ LSN ດັ້ງເດີມຂອງ `pg_replication_slots`; ຄວາມຊັກຊ້າແບບຕົ້ນທາງ-ປາຍທາງຂອງ `pgoutput` ແລະ `ResolvedTs` ຂອງ TiKV ຕ້ອງການການເຊື່ອມຕໍ່ໂດຍກົງກັບ TiKV/CDC runtime, ເຊິ່ງ CLI ນີ້ບໍ່ໄດ້ສ້າງການເຊື່ອມຕໍ່ດັ່ງກ່າວ.
- `doctor` ສະແດງຂໍ້ມູນ PD, keyspace, ຈຳນວນ Region ທັງໝົດ, ສຸຂະພາບຂອງ Store (ລວມທັງ `slow_score` ທີ່ PD ເປີດເຜີຍ) ແລະ ການເຂົ້າເຖິງພອດ PG; ສ່ວນການແຈກຢາຍ Region ແລະ ຈຸດຮ້ອນຂອງແຕ່ລະຕາຕະລາງຕ້ອງການໂຕເຊື່ອມຕໍ່ສະຖິຕິຂອງ PD ເພີ່ມເຕີມ.

## ການທົດສອບ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ຂອບເຂດການທົດສອບ:

- ການແຍກສ່ວນ `clap_args`, ລຳດັບຄວາມສຳຄັນຂອງການຕັ້ງຄ່າ `serde_nt`, `--sslmode` / `--no-tls` ແລະ ການຈັດຮູບແບບເປົ້າໝາຍ `role@tenant`.
- ການສ້າງ SQL, ການແຍກສ່ວນຄ່າເວລາ, ການຈັດຮູບແບບ JSON/CSV ແລະ ວິທີການແບ່ງແຮຊໄຊເປັນບລັອກ.
- ໃຊ້ໂຕຮັບສັນຍານ mock PG Wire ຂະໜາດເລັກທີ່ສ້າງຂຶ້ນດ້ວຍ `pg/net` listener: ການຢັ້ງຢືນແບບ cleartext ແລະ SCRAM-SHA-256, `shell -c`, `billing current`, ການກວດສອບ DDL `tenant create` ແບບຕາມເດີມ, ແລະ ການສົ່ງຕໍ່ `42501`.
- `sslmode=allow` ຈະເຊື່ອມຕໍ່ໃໝ່ ແລະ ອັບເກຣດເປັນ TLS ຫຼັງຈາກການເຊື່ອມຕໍ່ແບບບໍ່ເຂົ້າລະຫັດຖືກປະຕິເສດດ້ວຍ `28000`; ຫາກ `hash_page` ເກີດຂໍ້ຜິດພາດ ການເຊື່ອມຕໍ່ຍັງສາມາດນຳໃຊ້ຄືນໄດ້.
- ຈຳລອງຈຸດເຊື່ອມຕໍ່ PD ແລະ PG ເພື່ອກວດສອບວ່າ `doctor` ຈະສົ່ງຄ່າກັບຄືນທີ່ບໍ່ແມ່ນສູນ ເມື່ອ Store ຢູ່ນອກລະບົບ ຫຼື ມີໂຫຼດສູງ, ຈຳນວນ Region ທີ່ຈຳເປັນບໍ່ມີ, ຫຼື TLS ທີ່ຈຳເປັນຖືກປະຕິເສດ.
