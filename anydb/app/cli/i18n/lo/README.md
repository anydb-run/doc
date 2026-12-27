# anydb_cli

`anydb` ແມ່ນຈຸດເຂົ້າໃຊ້ງານຜ່ານ command line ດຽວກັນຂອງ anydb: ມັນທັງເປັນໂຄລາຍແອັນແບບໂຕ້ຕອບທີ່ພັດທະນາດ້ວຍ Rust ລ້ວນໆສຳລັບ PostgreSQL v3 ແລະ ເປັນເຄື່ອງມືດ້ານການດຳເນີນງານສຳລັບອົງກອນ, ຖານຂໍ້ມູນ, ບົດບາດ, ການສຳເນົາ ແລະ ການຄິດຄ່າບໍລິການ. ໄຟລ໌ binary ນີ້ມີຊື່ວ່າ `anydb`, crate ມີຊື່ວ່າ `anydb_cli` ແລະ ໄດ້ຫຼີກລ່ຽງການອາໄສ `app/embed` ໂດຍເຈຕະນາ ເພື່ອໃຫ້ສາມາດສ້າງພ້ອມກັບເອັນຈິນແບບ embedded ໄດ້.

ຊັ້ນໂປຣໂຕຄອນໄດ້ນຳໃຊ້ຮູບແບບເຟຣມ ແລະ ການສົ່ງຂໍ້ມູນ TLS ຈາກ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ໂດຍກົງ, ພ້ອມທັງການເຂົ້າລະຫັດ/ຖອດລະຫັດຂອງແປກແຕ້ມເລີ່ມຕົ້ນ, SCRAM-SHA-256, `RowDescription` ແລະ `DataRow` ຈາກ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## ຄຸນສົມບັດ

- ໃນ runtime `hio` ແບບ single-core, ການເຊື່ອມຕໍ່ ແລະ TLS handshake ຈະຖືກປະມວນຜົນເທິງ core ດຽວກັນ ໂດຍບໍ່ມີການແບ່ງປັນ state ລະຫວ່າງ thread.
- `clap_args` ຮັບຜິດຊອບການວິເຄາະ command line ແລະ ສະໜອງ `--version` / `--help` ໄດ້ໂດຍອັດຕະໂນມັດ; ຂໍ້ສັ່ງຍ່ອຍແຕ່ລະອັນມີໜ້າຄູ່ມືຂອງຕົນເອງ.
- `serde_nt` ຖືກນຳໃຊ້ເພື່ອອ່ານການຕັ້ງຄ່າ NestedText; ລຳດັບຄວາມສຳຄັນແມ່ນກຳນົດຄົງທີ່: command line > ຕົວແປງແວດລ້ອມ > ໄຟລ໌ `.nt` > ຄ່າເລີ່ມຕົ້ນ.
- ການຢືນຢັນຕົວຕົນສະໜັບສະໜູນ plaintext, MD5 ແລະ SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ແລະ `--no-tls` ຖືກນຳໃຊ້ເພື່ອຄວບຄຸມຄວາມປອດໄພຂອງການສົ່ງຂໍ້ມູນ; ໃນນັ້ນ `--no-tls` ມີລຳດັບຄວາມສຳຄັນສູງສຸດ.
- ຜົນລັບຈະຖືກສົ່ງອອກຢ່າງເປັນເອກະພາບໃນຮູບແບບຕາຕະລາງທີ່ຈັດຂະໜາດ, CSV ຫຼື JSON; ໃນ JSON, ຈຳນວນຕັ້ງ, ຈຳນວນແບບທົດສົມ ແລະ ຄ່າບູລຽນຈະຖືກຮັກສາປະເພດເດີມໄວ້, ສ່ວນຄ່າອື່ນໆທັງໝົດຈະຖືກສົ່ງອອກເປັນສະຕຣິງ.
- ເມື່ອເຊີບເວີສົ່ງຄືນ `42501`, ໂປຣເຊສຈະສິ້ນສຸດດ້ວຍລະຫັດການອອກທີ່ບໍ່ແມ່ນສູນ ແລະ ພິມຂໍ້ຄວາມ HINT ທີ່ສາມາດດຳເນີນການຕໍ່ໄດ້.

## ການສ້າງ ແລະ ການເຮັດວຽກ

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ທ່ານຍັງສາມາດເຮັດວຽກໂດຍກົງໄດ້:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ຕົວເລືອກທົ່ວໄປ

- `--host <HOST>`: ທີ່ຢູ່ຂອງ PostgreSQL / anydbd, ຄ່າເລີ່ມຕົ້ນ `127.0.0.1`
- `--port <PORT>`: ພອດ, ຄ່າເລີ່ມຕົ້ນ `5432`
- `--user <USER>`: ບົດບາດສຳລັບລອກອິນ, ສາມາດຂຽນໃນຮູບ `role@org`
- `--password <PASSWORD>`: ລະຫັດຜ່ານ; ຖ້າບໍ່ໄດ້ລະບຸ, ຈະອ່ານຄ່າຈາກ `PGPASSWORD`
- `--database <DATABASE>`: ຖານຂໍ້ມູນເປົ້າໝາຍ
- `--org <ORG>`: ອົງກອນຂອງ session; ມີລຳດັບຄວາມສຳຄັນສູງກວ່າອົງກອນທີ່ຢູ່ໃນ `role@org`
- `--keyspace-prefix <PREFIX>`: ຄ່າເລີ່ມຕົ້ນຂອງ key space ທີ່ເອັນຈິນຕ່າງໆໃຊ້ຮ່ວມກັນ, ຄ່າເລີ່ມຕົ້ນ `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: ບັງຄັບໃຊ້ການສົ່ງຂໍ້ມູນແບບ plaintext, ລະເລີຍ `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; ຄ່າເລີ່ມຕົ້ນ `table`
- `--config <PATH>`: ອ່ານໄຟລ໌ການຕັ້ງຄ່າ `.nt`

`--keyspace-prefix` ທີ່ລະບຸໂດຍກົງຈະຖືກສົ່ງໄປໃຫ້ anydbd ໃນຖານະພາລາມິເຕີເລີ່ມຕົ້ນ `keyspace`.

ການສົ່ງຕໍ່ການລອກອິນຈະເປັນເອກະພາບກັບ `pg/server`:

1. `--org` ຈະຖືກສົ່ງຜ່ານພາລາມິເຕີເລີ່ມຕົ້ນ `org` ແລະ `options=-c org=...`.
2. `--user role@org` ຈະສົ່ງຊື່ບົດບາດແບບປະກອບໄປໃຫ້ເຊີບເວີໂດຍກົງເພື່ອວິເຄາະ.
3. TLS SNI ໃຊ້ `--host`; ເມື່ອ certificate ອະໄຫວກົດເກນ `<org>.domain`, ເຊີບເວີຈະວິເຄາະ org ຈາກ label ທີ່ຢູ່ຊ້າຍສຸດ.

## ໄຟລ໌ການກຳນົດຄ່າ

ຕົວຢ່າງການກຳນົດຄ່າ NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` ຈະຖືກນຳໃຊ້ເປັນຄ່າ backup ສຳລັບ `statement_timeout` ກໍຕໍ່ເມື່ອບໍ່ໄດ້ລະບຸພາລາມິເຕີ timeout ໂດຍກົງໃນ `org create` / `org set-timeout` ເທົ່ານັ້ນ. CLI ບໍ່ໄດ້ຕັ້ງຄ່າຂອບເຂດສູງສຸດແບບບັງຄັບໃຊ້ໃນລະດັບ global; ຂໍ້ຈຳກັດທີ່ມີຜົນແທ້ຈິງແມ່ນຄ່າທີ່ບໍ່ແມ່ນສູນທີ່ນ້ອຍທີ່ສຸດໃນແຕ່ລະລະດັບຂອງ org, ຖານຂໍ້ມູນ, ບົດບາດ ແລະ session.

## ສັບຄຳສັ່ງ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ສາມາດໃຊ້ຊ້ຳໄດ້. ໃນໂໝດໂຕ້ຕອບ, ຂໍ້ຄວາມຈະຈົບດ້ວຍ `;` ແລະ `\q`, `quit` ຫຼື `exit` ສາມາດສິ້ນສຸດ session ໄດ້. `RowDescription` ແລະ `DataRow` ຖືກວິເຄາະໂດຍກົງໂດຍຊັ້ນໂປຣໂຕຄອນ; ໂໝດຕາຕະລາງຈະເກັບກຳ row ເພື່ອຄຳນວນຄວາມກວ້າງຂອງ column; ຮູບແບບ CSV / JSON ກໍສາມາດໃຊ້ງານໄດ້ຄືກັນ.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` ຈະດຳເນີນ `SET anydb.org` ໃນ session ປັດຈຸບັນ, ແຕ່ການຕັ້ງຄ່ານີ້ຈະບໍ່ຖືກຮັກສາໄວ້ຫຼັງຈາກໂປຣເຊສສິ້ນສຸດ; ຂໍ້ສັ່ງຕໍ່ໄປຄວນສົ່ງ `--org acme` ໂດຍກົງ.

ພາລາມິເຕີ timeout ສະໜັບສະໜູນ suffix `ms`, `s`, `m`, `h` ແລະ `d`, ເຊິ່ງຈະສ້າງ `CREATE ORG ... WITH (...)` ຫຼື `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

ເມື່ອ `SET` ເກີນຂອບເຂດສູງສຸດຂອງອົງກອນປັດຈຸບັນ, ຫຼື ຕັ້ງຄ່າຂອບເຂດສູງສຸດພາຍໃນອົງກອນເປັນ `0`, ເຊີບເວີຈະສົ່ງຄືນ `42501`; CLI ຈະສະແດງຂໍ້ຜິດພາດນີ້ຕາມເດີມ ແລະ ແນະນຳໃຫ້ຫຼຸດຄ່າລົງ ຫຼື ຕິດຕໍ່ `OrgAdmin`. `RESET` ຈະເຮັດໃຫ້ຊັ້ນຍ່ອຍດຶງຄ່າຂອບເຂດສູງສຸດຂອງອົງກອນມາໃຊ້ໃໝ່.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ບົດບາດຖືກເກັບໄວ້ໃນ `SYS_META_ROLE` (ຕາຕະລາງທາງກາຍະພາບ 14) ແລະ ຖືກແຍກຕາມອົງກອນ; ບົດບາດທີ່ມີຊື່ດຽວກັນຈະບໍ່ສາມາດເບິ່ງເຫັນໄດ້ໃນອົງກອນອື່ນ. `--conn-limit` ແລະ ຂອບເຂດ timeout ກໍຢູ່ພາຍໃຕ້ຂອບເຂດສູງສຸດຂອງອົງກອນຄືກັນ.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` ໃຊ້ `ORDER BY <pk>` (ນັ້ນຄື `WHERE (pk...) > (last_pk...)`) ເພື່ອດຳເນີນການແບ່ງໜ້າ key set, ຄຳນວນ 256-bit deterministic XOF hash (`ihash`) ເປັນແຫຼ່ງຂໍ້ມູນທີ່ລຽນຕໍ່ກັນດ້ວຍ memory O(1). ແຕ່ລະ block ຈະປຽບທຽບຈຳນວນ row ແລະ ຄ່າ hash; ເມື່ອພົບຄວາມແຕກຕ່າງເປັນຄັ້ງທຳອິດ, ຈະສະແດງຈຳນວນ row ທີ່ໄດ້ຢືນຢັນແລ້ວ ແລະ ສົ່ງຄືນລະຫັດການອອກທີ່ບໍ່ແມ່ນສູນ. `--sslmode` / `--no-tls` ຈະຖືກນຳໃຊ້ກັບທັງສອງຝັ່ງ.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

ການຄືນຄ່າແບບອ່ານສະເພາະ ຕໍ່ `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ແລະ `pg_billing_usage_daily`. ເມື່ອໂຫຼຫຼາຍແບບທົ່ວໄປເປັນ `table`, ເຄື່ອງມຸມ `export` ຈະກັບຄືນເປັນ CSV ຢ່າງອັດຕະໂນມັດ; ໃຊ້ `--format json` ເພື່ອອັດຕາຂໍ້ມູນເປັນ JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ສະເໜີປະໂຫຍກນາມວັດທີ່ໄດ້ວາງໂຄງການແລ້ວ ແລະ ເອົງຈີນທີ່ເລືອກ (`--engine`), ແລະ ເມື່ອຖ້ວນ `pg` ຈະກວດສອບການເຊື່ອມຕໍ່ແບບປະກາດຕໍ່ເປີດທາງຂອງ PostgreSQL ແລະ ຄຳຕອບຂອງ `SSLRequest`. ເມື່ອຄ່າຂອງ `--engine` ບໍ່ຖືກຕ້ອງ, ການກວດສອບ PostgreSQL ບໍ່ສຳເລັດ ຫຼື ຈົງຢຸດ, ຫຼື ຕ້ອງການ TLS ແຕ່ຖືກປະຕິເສດ, ຈະກັບຄືນໂທດລາຍທີ່ບໍ່ແມ່ນສູນ; ອຸດທະພັນທາງການກວດສອບຢ່າງຄົບຖ້ວນຍັງຈະຖືກສ້າງຂຶ້ນ.

## ຂໍ້ແຈ້ງເຕືອນກ່ຽວກັບ TLS

- `disable`: ສົ່ງສະເພາະ `StartupMessage` ແບບປະກາດ.
- `allow`: ສົ່ງ `StartupMessage` ແບບປະກາດກ່ອນ; ຖ້າເຊີບເວີປະຕິເສດ (ເຊັ່ນກັ່ງຄືນ `28000`), ຈະເຊື່ອມຕໍ່ຄືນ ແລະ ປັບຂຶ້ນສູ່ TLS ຜ່ານ `SSLRequest`. ເຄັ່ງກັບພຶດຕິກຳຂອງ libpq.
- `prefer`: ສົ່ງ `SSLRequest` ກ່ອນ; ຖ້າເຊີບເວີຮັບ, ຈະປັບຂຶ້ນສູ່ TLS, ຖ້າຖືກປະຕິເສດ ຫຼື ການແທ່ນມືບໍ່ສຳເລັດ, ຈະກັບຄືນສູ່ການເຊື່ອມຕໍ່ແບບປະກາດ.
- `require`: ຕ້ອງປັບຂຶ້ນສູ່ TLS, ແຕ່ບໍ່ກວດສອບສະບັບຢັ້ງ (ເຄັ່ງກັບຄວາມໝາຍຂອງ libpq).
- `verify-ca`: ກວດສອບໂສດສະບັບຢັ້ງ, ແຕ່ບໍ່ກວດສອບຊື່ເຮີສ໌໌; `verify-full`: ກວດສອບທັງໂສດສະບັບຢັ້ງ ແລະ ຊື່ເຮີສ໌໌. ກ່ອນອື່ນໝູ່ອ່ານສະບັບຢັ້ງຮາກຈາກ `SSL_CERT_FILE`; ຖ້າບໍ່ພົບ, ຈະພະຍາຍາມຫ້າມສະບັບຢັ້ງລະບົບທົ່ວໄປ (Debian, RHEL, Alpine ແລະ ເສັ້ນທາງອື່ນໆ) ຕາມລຳດັບ, ແລ້ວສຸດທ້າຍກັບຄືນສູ່ໂຟລເດີ `SSL_CERT_DIR`.

## ຂໍ້ຈຳກັດທີ່ຮູ້ຈັກ

- `repl slot-status` ສະແດງ LSN ດິບໃນ `pg_replication_slots`; ຄວາມຫາ່ງທາງປາຍຕໍ່ປາຍລະຫວ່າງ `pgoutput` ກັບລະດັບນ້ຳແຫ່ງການຈຳລອງ ຕ້ອງສອບຖາມ runtime ການຈຳລອງຂອງເຊີເວີໂດຍກົງ.
- `doctor` ກວດສອບການເຂົ້າເຖິງ node, ການເຈລະຈາ TLS ແລະ ການຕັ້ງຄ່າສະວິດຂອງ engine, ບໍ່ໃຫ້ຂໍ້ມູນການແບ່ງປັນ shard ລະດັບຕາຕະລາງ.

## ການທົດສອບ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ຂອບເຂດການທົດສອບ:

- ການແຍກວິເຄາະ `clap_args`, ລຳດັບຄວາມສຳຄັນການຕັ້ງຄ່າ `serde_nt`, `--sslmode` / `--no-tls` ແລະ ຮູບແບບເປົ້າໝາຍ `role@org`.
- ການສ້າງ SQL, ການແຍກວິເຄາະລະຍະເວລາ, ການຈັດຮູບແບບ JSON/CSV ແລະ ໂລຈິກການແບ່ງຊັອກແບບ hash.
- ຜູ້ຕອບສະໜອງຈຳລອງ PG Wire ແບບເບົາທີ່ສ້າງຈາກຕົວຮັບຟັງ `pg/net`: ຮອງຮັບການຢືນຢັນຕົວຕົນແບບບໍ່ເຂົ້າລະຫັດ ແລະ SCRAM-SHA-256, `shell -c`, `billing current`, ການກວດສອບການສົ່ງຜ່ານ DDL ຂອງ `org create` ແລະ ການສົ່ງຜ່ານ `42501`.
- `sslmode=allow` ຫຼັງຈາກການເຊື່ອມຕໍ່ແບບບໍ່ເຂົ້າລະຫັດຖືກປະຕິເສດຍ້ອນຂໍ້ຜິດພາດ `28000` ຈະເຊື່ອມຕໍ່ຄືນໃໝ່ ແລະ ຍົກລະດັບເປັນ TLS; ເຖິງແມ່ນວ່າເກີດຂໍ້ຜິດພາດ `hash_page`, ການເຊື່ອມຕໍ່ກໍຍັງສາມາດນຳມາໃຊ້ຄືນໄດ້.
- ຈຳລອງ PostgreSQL TCP ແລະ ຈຸດປາຍທາງ `SSLRequest`, ກວດສອບວ່າ `doctor` ສົ່ງຄືນລະຫັດອອກທີ່ບໍ່ແມ່ນສູນ ຫຼືບໍ່ ເມື່ອພອດເຂົ້າບໍ່ໄດ້ ຫຼື TLS ທີ່ຮ້ອງຂໍຖືກປະຕິເສດ.
