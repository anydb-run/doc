# anydb_cli

`anydb` ແມ່ນຈຸດເຂົ້າທາງ command-line ທີ່ລວມເຂົ້າກັນສຳລັບ anydb: ມັນເປັນທັງໂຄລແຽນແບບ interactive ທີ່ຂຽນດ້ວຍ Rust ຄືບດຽວ ສຳລັບ PostgreSQL v3 ແລະ ເປັນເຄື່ອງມືດຽວສຳລັບການດຳເນີນງານຂອງອົງກອນ, ຖານຂໍ້ມູນ, ໜ້າທີ່, ການເຊື່ອມຢ້ຽມຂໍ້ມູນ ແລະ ການຄຳນວນບໍລິການ. ໄຟລ໌ binary ມີຊື່ວ່າ `anydb`, crate ມີຊື່ວ່າ `anydb_cli`, ແລະ ມັນໄດ້ຫຼີກລ່ຽງການອາໄສ `app/embed` ໂດຍເຈດຕະນາ ເພື່ອໃຫ້ສາມາດສ້າງໄດ້ພ້ອມກັບເອັນຈິນແບບ embedded.

ຊັ້ນ protocol ໃຊ້ຊ້ຳກົນໄກການແຕກໄຟ (framing) ແລະ ການສົ່ງຂໍ້ມູນ TLS ຈາກ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), ພ້ອມທັງການເຂົ້າລະຫັດ/ແຍກລະຫັດຂອງຜົນປະກົດເລີ່ມຕົ້ນ, SCRAM-SHA-256, `RowDescription` ແລະ `DataRow` ຈາກ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). ຄຳສັ່ງ Keyspace ແລະ ການກວດສຸຂະພາບຖືກເຂົ້າເຖິງຜ່ານ PD HTTP API v2 ແລະ ບໍ່ຈຳເປັນຕ້ອງເລີ່ມເວລາເຮັດວຽກຂອງ TiKV client.

## ຄຸນສົມບັດ

- ໃນເວລາເຮັດວຽກ `hio` ແບບຫຼັກດຽວ, ການເຊື່ອມຕໍ່, TLS ແລະ ຄຳຮ້ອງຂໍ PD HTTP ຈະຖືກຈັດການທັງໝົດເທິງຫຼັກປັດຈຸບັນ ໂດຍບໍ່ມີການແບ່ງປັນສະຖານະລະຫວ່າງເທຣດ.
- `clap_args` ຈັດການການແຍກສ່ວນຄຳສັ່ງແບບ command-line ແລະ ຮອງຮັບການສະແດງ `--version` / `--help` ໂດຍອັດຕະໂນມັດ; ທຸກຄຳສັ່ງຍ່ອຍມີໜ້າຄູ່ມືສະເພາະຂອງຕົນເອງ.
- `serde_nt` ອ່ານການກຳນົດ NestedText; ລຳດັບຄວາມສຳຄັນຖືກກຳນົດຄົງທີ່ເປັນ command line > environment variables > `.nt` > defaults.
- ການຢືນຢັນຕົວຕົນຮອງຮັບ cleartext, MD5 ແລະ SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ແລະ `--no-tls` ຄວບຄຸມຄວາມປອດໄພຂອງການສົ່ງຂໍ້ມູນ; `--no-tls` ມີລຳດັບຄວາມສຳຄັນສູງສຸດ.
- ຜົນລັບຖືກສະແດງຢ່າງເປັນເອກະພາບໃນຮູບແບບຕາຕະລາງທີ່ຈັດແນວ, CSV ຫຼື JSON; ໃນ JSON, ຈຳນວນເຕັມ, ຈຳນວນທົດສະນິຍົມ ແລະ ຄ່າບູລີຍັງຄົງຮັກສາປະເພດເດີມຂອງຕົນ, ໃນຂະນະທີ່ຄ່າອື່ນໆທັງໝົດຈະຖືກສະແດງເປັນສາຍອັກສອນ.
- ເມື່ອເຊີບເວີສົ່ງຄ່າ `42501` ກັບຄືນ, ໂປຣເຊສຈະອອກດ້ວຍລະຫັດທີ່ບໍ່ແມ່ນສູນ ແລະ ພິມ HINT ທີ່ສາມາດນຳໄປປະຕິບັດໄດ້.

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

| ຕົວເລືອກ | ຄຳອະທິບາຍ |
| --- | --- |
| `--host <HOST>` | ທີ່ຢູ່ PostgreSQL / anydbd, ຄ່າເລີ່ມຕົ້ນ `127.0.0.1` |
| `--port <PORT>` | ພອດ, ຄ່າເລີ່ມຕົ້ນ `5432` |
| `--user <USER>` | ບົດບາດເຂົ້າສູ່ລະບົບ, ເຊິ່ງສາມາດຂຽນເປັນ `role@org` |
| `--password <PASSWORD>` | ລະຫັດຜ່ານ; ຖ້າບໍ່ໄດ້ໃຫ້, ຈະອ່ານຈາກ `PGPASSWORD` |
| `--database <DATABASE>` | ຖານຂໍ້ມູນເປົ້າໝາຍ |
| `--org <ORG>` | ອົງການໃນຊ່ວງເວລາເຮັດວຽກ; ມີຄວາມສຳຄັນສູງກວ່າອົງການໃນ `role@org` |
| `--keyspace-prefix <PREFIX>` | ຄຳນຳໜ້າ keyspace ຂອງ API v2, ຄ່າເລີ່ມຕົ້ນ `anydb` |
| `--pd <PD>` | ທີ່ຢູ່ PD HTTP, ຄ່າເລີ່ມຕົ້ນ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | ບັງຄັບໃຊ້ຂໍ້ຄວາມບໍ່ເສັື້ອລັບ ໂດຍບໍ່ສົນໃຈ `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; ຄ່າເລີ່ມຕົ້ນແມ່ນ `table` |
| `--config <PATH>` | ອ່ານໄຟລ໌ການກຳນົດຄ່າ `.nt` |

ການກຳນົດ `--keyspace-prefix` ໂດຍຊັດເຈນຈະຖືກສົ່ງໄປຫາ anydbd ໃນຖານະພາລາມິເຕີເລີ່ມຕົ້ນ `keyspace` ແລະ ໃຊ້ພ້ອມກັນໂດຍສັບຄຳສັ່ງ `keyspace` / `doctor` ເພື່ອເຂົ້າເຖິງ PD API v2.

ການກຳນົດເສັ້ນທາງການເຂົ້າສູ່ລະບົບແມ່ນສອດຄ່ອງກັບ `pg/server`:

1. `--org` ຖືກສົ່ງຜ່ານພາລາມິເຕີເລີ່ມຕົ້ນ `org` ແລະ `options=-c org=...`.
2. `--user role@org` ສົ່ງຊື່ບົດບາດແບບປະສົມໂດຍກົງໄປຫາເຊີບເວີເພື່ອແກ້ໄຂ.
3. TLS SNI ໃຊ້ `--host`; ເມື່ອຊີວິດພິດທິພາບແຕກຕ່າງຈາກຂໍ້ກຳນົດ `<org>.domain`, ເຊີບເວີຈະແກ້ໄຂ org ຈາກປ້າຍກຳກັດທາງຊ້າຍສຸດ.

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
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` ໃຊ້ເປັນຄ່າສຳຮອງສຳລັບ `statement_timeout` ກໍຕໍ່ເມື່ອບໍ່ມີການກຳນົດພາລາມິເຕີເວລາໝັດໂດຍຊັດເຈນໃນ `org create` / `org set-timeout` ເທົ່ານັ້ນ. CLI ບໍ່ໄດ້ກຳນົດຂອບເຂດສູງສຸດແບບສາກົນ; ຂອບເຂດທີ່ມີຜົນແມ່ນຄ່າທີ່ນ້ອຍທີ່ສຸດທີ່ບໍ່ແມ່ນສູນຈາກຊັ້ນ org, ຖານຂໍ້ມູນ, ບົດບາດ ແລະ ສະໄໝ.

## ສັບຄຳສັ່ງ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ສາມາດໃຊ້ຊ້ຳໄດ້. ໃນໂໝດໂຕ້ຕອບ, ຄຳສັ່ງຈະສິ້ນສຸດເມື່ອເຈິ `;`, ແລະ `\q`, `quit` ຫຼື `exit` ຈະສິ້ນສຸດສະໄໝ. `RowDescription` ແລະ `DataRow` ຖືກວິເຄາະໂດຍກົງໂດຍຊັ້ນໂປໂຕຄອນ; ໂໝດຕາຕະລາງຈະເກັບກຳແຖວຂໍ້ມູນເພື່ອຄຳນວນຄວາມກວ້າງຂອງຄໍລຳ; ຍັງຮອງຮັບ CSV / JSON ອີກດ້ວຍ.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ເຮັດການໂຫຼດຢ່າງດຽວເປັນຄ່າເລີ່ມຕົ້ນ; ຖ້າ keyspace ບໍ່ມີ, ໃຫ້ເພີ່ມ `--auto-create` ເພື່ອສົ່ງຄຳຮ້ອງຂໍ `POST /pd/api/v2/keyspaces`. `state` ຈະສົ່ງຄ່າອອກທີ່ບໍ່ແມ່ນສູນເມື່ອສະຖານະບໍ່ແມ່ນ `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` ດຳເນີນການ `SET anydb.org` ໃນສະໄໝປັດຈຸບັນ ແລະ ຈະບໍ່ຖືກບັນທຶກໄວ້ຫຼັງຈາກໂປຣເຊສສິ້ນສຸດ; ຄຳສັ່ງຕໍ່ໄປຄວນສົ່ງ `--org acme` ໂດຍຊັດເຈນ.

ພາລາມິເຕີໄລຍະເວລາລໍຖ້າຮອງຮັບຄົນຕໍ່ທ້າຍ `ms`, `s`, `m`, `h`, ແລະ `d`, ເຊິ່ງຈະສ້າງຄູ່ຄັ້ມ `CREATE ORG ... WITH (...)` ຫຼື `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

ເມື່ອ `SET` ເກີນຂີດຈຳກັດປັດຈຸບັນຂອງ org ຫຼື ຕັ້ງຂີດຈຳກັດພາຍໃນ org ເປັນ `0`, ເຊີບເວີຈະສົ່ງຄືນລະຫັດ `42501`; CLI ຈະສະແດງລະຫັດນີ້ຕາມເດີມ ແລະ ແນະນຳໃຫ້ຫຼຸດຄ່າລົງ ຫຼື ຕິດຕໍ່ `OrgAdmin`. `RESET` ຈະເຮັດໃຫ້ຊັ້ນລູກສືບຕໍ່ຮັບເອົາຂີດຈຳກັດຂອງ org ໃໝ່.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ບົດບາດຖືກເກັບໄວ້ໃນ `SYS_META_ROLE` (ຕາຕລາງທາງກາຍະພາບ 14) ແລະ ຖືກແຍກຕາມ org; ບົດບາດທີ່ມີຊື່ດຽວກັນຈະບໍ່ສາມາດເບິ່ງເຫັນໄດ້ໃນ org ອື່ນ. `--conn-limit` ແລະ ຂີດຈຳກັດໄລຍະເວລາລໍຖ້າກໍຖືກຈຳກັດຕາມຂີດສູງສຸດຂອງ org ເຊັ່ນກັນ.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` ດຳເນີນການແບ່ງໜ້າດ້ວຍຊຸດກູນຄ່າໜ້າຈຳກັດຜ່ານ `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), ຄຳນວນໄຮຊ໌ XOF ແບບກຳນົດຄ່າໄດ້ຂະໜາດ 256 ບິດ (`ihash`) ທ່າງໜ້າແບບແຕ່ລະໂຣວ ໂດຍໃຊ້ຄວາມຈຳ O(1). ແຕ່ລະບລັອກຈະທຽບປຽບຈຳນວນໂຣວ ແລະ ໄຮຊ໌; ເມື່ອພົບຄວາມບໍ່ກົງກັນຄັ້ງທຳອິດ ຈະສະແດງຈຳນວນໂຣວທີ່ກວດສອບສຳເລັດ ແລະ ສົ່ງຄືນລະຫັດອອກຈາກລະບົບທີ່ບໍ່ແມ່ນສູນ. `--sslmode` / `--no-tls` ຈະຖືກນຳໃຊ້ກັບທັງສອງດ້ານພ້ອມກັນ.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

ຄຳຖາມແບບອ່ານຢ່າງດຽວຕໍ່ `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, ແລະ `pg_billing_usage_daily`. `export` ຈະກັບຄືນໄປໃຊ້ CSV ດ້ວຍອັດຕະໂນມັດເມື່ອຮູບແບບລະດັບລະບົບແມ່ນ `table`; ໃຊ້ `--format json` ເພື່ອສົ່ງອອກເປັນ JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ກວດສອບຕາມລຳດັບ ເວີຊັນ PD, ສະຖານະ keyspace ຂອງ API v2, ຈຳນວນ Region, ລາຍການ Store (ລວມທັງ `slow_score` ຖ້າ PD ໄດ້ສະໜອງ), ແລະ ການເຊື່ອມຕໍ່ແບບ plaintext ພ້ອມທັງຄຳຕອບ `SSLRequest` ເທິງພອດ PostgreSQL. ຈະກັບຄືນ exit code ທີ່ບໍ່ແມ່ນສູນ ເມື່ອການກວດ PD, TiKV (ຈຳນວນ Region ຫຼື ສະຖານະ Store), ຫຼື PostgreSQL ລົ້ມເຫຼວ, ຫຼືເມື່ອ keyspace ບໍ່ມີຢູ່ ຫຼື ຖືກປິດ, Store ຢູ່ໃນສະຖານະ offline ຫຼື tombstoned, ຫຼື `slow_score` ສູງກວ່າ 1; ຜົນການວິເຄາະທັງໝົດຍັງຄົງຖືກສະແດງອອກ.

## ບັນທຶກກ່ຽວກັບ TLS

- `disable`: ສົ່ງພຽງແຕ່ `StartupMessage` ແບບ plaintext.
- `allow`: ສົ່ງ `StartupMessage` ແບບ plaintext ກ່ອນ; ຖ້າເຊີບເວີປະຕິເສດ (ຕົວຢ່າງ: `28000`), ຈະເຊື່ອມຕໍ່ໃໝ່ ແລະ ອັບເກຣດເປັນ TLS ຜ່ານ `SSLRequest`. ສອດຄ່ອງກັບ libpq.
- `prefer`: ສົ່ງ `SSLRequest` ກ່ອນ; ອັບເກຣດເປັນ TLS ຖ້າເຊີບເວີຍິນຍອມ, ແລະ ກັບຄືນໃຊ້ plaintext ຖ້າຖືກປະຕິເສດ ຫຼື ການ handshake ລົ້ມເຫຼວ.
- `require`: ການອັບເກຣດເປັນ TLS ເປັນສິ່ງຈຳເປັນ, ແຕ່ບໍ່ມີການກວດສອບ certificate (ສອດຄ່ອງກັບໂຕຜົນຂອງ libpq).
- `verify-ca`: ກວດສອບສາຍ certificate ແຕ່ບໍ່ກວດສອບ hostname; `verify-full`: ກວດສອບທັງສາຍ certificate ແລະ hostname. root certificate ຈະຖືກອ່ານຈາກ `SSL_CERT_FILE` ກ່ອນ; ຖ້າບໍ່ມີ, ຈະລອງກວດຫາຊຸດ certificate ທົ່ວໄປຂອງລະບົບ (Debian, RHEL, Alpine ແລະ ເສັ້ນທາງອື່ນໆ) ຕາມລຳດັບ, ແລະ ສຸດທ້າຍຈະກັບຄືນໃຊ້ໄດເຣັກໂຕຣີ `SSL_CERT_DIR`.

## ຂໍ້ຈຳກັດທີ່ຮູ້ຈັກ

- `repl slot-status` ອອກຄ່າ LSN ດິບຈາກ `pg_replication_slots`; ຄວາມຊັກຊ້າແບບ end-to-end ສຳລັບ `pgoutput` ແລະ `ResolvedTs` ຂອງ TiKV ຕ້ອງການການເຊື່ອມຕໍ່ໂດຍກົງກັບ TiKV/CDC runtime, ເຊິ່ງ CLI ນີ້ບໍ່ໄດ້ສ້າງຂຶ້ນ.
- `doctor` ລາຍງານ PD, keyspace, ຈຳນວນ Region ທັງໝົດ, ສຸຂະພາບຂອງ Store (ລວມທັງ `slow_score` ທີ່ PD ເປີດເຜີຍ), ແລະ ການເຊື່ອມຕໍ່ໄປຍັງພອດ PG; ການແຈກຢາຍ Region ຕາມແຕ່ລະຕາເວ ແລະ ການກວດຫາ hotspot ຕ້ອງການໜ້າປະຕິບັດງານ statistics ເພີ່ມເຕີມຂອງ PD.

## ການທົດສອບ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ຂອບເຂດການທົດສອບ:

- ການແຍກສ່ວນ `clap_args`, ຄວາມສຳຄັນຂອງການຕັ້ງຄ່າ `serde_nt`, `--sslmode` / `--no-tls`, ແລະ ການຈັດຮູບແບບເປົ້າໝາຍ `role@org`.
- ການສ້າງ SQL, ການແຍກສ່ວນໄລຍະເວລາ, ການຈັດຮູບແບບ JSON/CSV, ແລະ ເນື້ອຫາການແບ່ງຂໍ້ມູນເປັນ chunk ດ້ວຍ hash.
- ໂຕຕອບກັບ PG Wire ແບບ mock ທີ່ເບົາໜັກ ເຊິ່ງສ້າງຂຶ້ນຈາກ `pg/net` listener: ການຢືນຢັນຕົວຕົນແບບ cleartext ແລະ SCRAM-SHA-256, `shell -c`, ການກວດສອບ DDL pass-through ຂອງ `billing current` ແລະ `org create`, ແລະ ການ passthrough `42501`.
- `sslmode=allow` ຈະເຊື່ອມຕໍ່ໃໝ່ ແລະ ອັບເກຣດເປັນ TLS ຫຼັງຈາກ plaintext ຖືກປະຕິເສດດ້ວຍ `28000`; ການເຊື່ອມຕໍ່ຍັງຄົງສາມາດນຳໃຊ້ຄືນໄດ້ຫຼັງເກີດຂໍ້ຜິດພາດ `hash_page`.
- ຈຳລອງຈຸດຈົບ PD ແລະ PG ເພື່ອກວດສອບວ່າ `doctor` ສົ່ງຄ່າອອກຈາກລະບົບທີ່ບໍ່ແມ່ນສູນ ເມື່ອ Store ຢູ່ນອກລະບົບ ຫຼື ເໜັງໜ່ວງເກີນ, ຈຳນວນ Region ບໍ່ມີ, ຫຼື TLS ທີ່ຈຳເປັນຖືກປະຕິເສດ.
