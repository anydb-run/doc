# anydb_cli

`anydb` คือจุดเชื่อมต่อผ่านบรรทัดคำสั่งแบบครบวงจรสำหรับ anydb: เป็นทั้งไคลเอนต์โต้ตอบที่เขียนด้วย Rust ล้วนสำหรับ PostgreSQL v3 และเครื่องมือปฏิบัติการแบบครบวงจรสำหรับองค์กร ฐานข้อมูล บทบาท การทำซ้ำข้อมูล และการเรียกเก็บเงิน ไฟล์ไบนารีมีชื่อว่า `anydb` ส่วน crate มีชื่อว่า `anydb_cli` โดยจงใจหลีกเลี่ยงการพึ่งพา `app/embed` เพื่อให้สามารถสร้างควบคู่ไปกับเอนจินที่ฝังอยู่ได้

เลเยอร์โปรโตคอลนำเฟรมมิงและการส่งผ่าน TLS จาก [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) กลับมาใช้โดยตรง รวมถึงแพ็กเก็ตเริ่มต้น, SCRAM-SHA-256, การเข้ารหัส/ถอดรหัส `RowDescription` และ `DataRow` จาก [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) คำสั่งเกี่ยวกับคีย์สเปซและการตรวจสอบสถานะสุขภาพจะเข้าถึงผ่าน PD HTTP API v2 และไม่จำเป็นต้องเริ่มรันไทม์ของไคลเอนต์ TiKV

## คุณสมบัติ

- บนรันไทม์ `hio` แบบคอร์เดียว การเชื่อมต่อ, TLS และคำขอ PD HTTP ทั้งหมดจะถูกจัดการบนคอร์ปัจจุบัน โดยไม่มีการแชร์สถานะระหว่างเธรด
- `clap_args` จัดการการแยกส่วนคำสั่งผ่านบรรทัดคำสั่งและรองรับ `--version` / `--help` อัตโนมัติ โดยแต่ละคำสั่งย่อยจะมีหน้าความช่วยเหลือเฉพาะของตนเอง
- `serde_nt` อ่านการกำหนดค่า NestedText โดยลำดับความสำคัญถูกกำหนดตายตัวเป็น บรรทัดคำสั่ง > ตัวแปรสภาพแวดล้อม > `.nt` > ค่าเริ่มต้น
- การยืนยันตัวตนรองรับรูปแบบข้อความธรรมดา, MD5 และ SCRAM-SHA-256 (RFC 5802 / 7677)
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` และ `--no-tls` ควบคุมความปลอดภัยในการส่งผ่าน โดย `--no-tls` มีลำดับความสำคัญสูงสุด
- ผลลัพธ์จะถูกแสดงผลอย่างสม่ำเสมอในรูปแบบตารางที่จัดแนว, CSV หรือ JSON; ใน JSON จำนวนเต็ม, จำนวนทศนิยม และค่าตรรกะจะยังคงรักษารูปแบบดั้งเดิม ส่วนค่าอื่นๆ ทั้งหมดจะถูกส่งออกมาเป็นสตริง
- เมื่อเซิร์ฟเวอร์ส่งคืน `42501` โปรเซสจะสิ้นสุดด้วยรหัสที่ไม่ใช่ศูนย์และพิมพ์ HINT ที่สามารถนำไปปฏิบัติตามได้

## การสร้างและรัน

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

คุณยังสามารถรันได้โดยตรง:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ตัวเลือกทั่วไป

| ตัวเลือก | คำอธิบาย |
| --- | --- |
| `--host <HOST>` | ที่อยู่ PostgreSQL / anydbd, ค่าเริ่มต้น `127.0.0.1` |
| `--port <PORT>` | พอร์ต, ค่าเริ่มต้น `5432` |
| `--user <USER>` | บทบาทที่ใช้ล็อกอิน ซึ่งสามารถเขียนเป็น `role@org` ได้ |
| `--password <PASSWORD>` | รหัสผ่าน; หากไม่ระบุ จะอ่านจาก `PGPASSWORD` |
| `--database <DATABASE>` | ฐานข้อมูลเป้าหมาย |
| `--org <ORG>` | องค์กรของเซสชัน; มีลำดับความสำคัญสูงกว่าองค์กรใน `role@org` |
| `--keyspace-prefix <PREFIX>` | คำนำหน้าคีย์สเปซของ API v2, ค่าเริ่มต้น `anydb` |
| `--pd <PD>` | ที่อยู่ PD HTTP, ค่าเริ่มต้น `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | บังคับใช้ข้อความธรรมดา โดยไม่สนใจค่า `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; ค่าเริ่มต้นคือ `table` |
| `--config <PATH>` | อ่านไฟล์การกำหนดค่า `.nt` |

เมื่อระบุ `--keyspace-prefix` ไว้อย่างชัดเจน ค่านี้จะถูกส่งไปยัง anydbd ในฐานะพารามิเตอร์เริ่มต้น `keyspace` และในขณะเดียวกันยังถูกใช้โดยคำสั่งย่อย `keyspace` / `doctor` เพื่อเข้าถึง PD API v2

การกำหนดเส้นทางล็อกอินจะสอดคล้องกับ `pg/server`:

1. `--org` จะถูกส่งผ่านพารามิเตอร์เริ่มต้น `org` และ `options=-c org=...`
2. `--user role@org` จะส่งชื่อ role แบบผสมไปยังเซิร์ฟเวอร์โดยตรงเพื่อให้ทำการระบุ
3. TLS SNI ใช้ `--host`; เมื่อใบรับรองละเมิดข้อกำหนด `<org>.domain` เซิร์ฟเวอร์จะระบุ org จากป้ายกำกับซ้ายสุด

## ไฟล์การกำหนดค่า

ตัวอย่างการกำหนดค่า NestedText:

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

`default_org_timeout` ทำหน้าที่เป็นค่าสำรองสำหรับ `statement_timeout` เฉพาะเมื่อไม่มีการระบุพารามิเตอร์เวลาหมดอายุไว้อย่างชัดเจนใน `org create` / `org set-timeout` CLI ไม่กำหนดขีดสูงสุดแบบครอบคลุมทั้งหมด; ขีดจำกัดที่มีผลบังคับใช้คือค่าที่น้อยที่สุดที่ไม่ใช่ศูนย์จากทั้งระดับ org, ฐานข้อมูล, role และเซสชัน

## คำสั่งย่อย

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` สามารถระบุซ้ำได้ ในโหมดโต้ตอบ คำสั่งจะสิ้นสุดที่ `;` และ `\q`, `quit` หรือ `exit` จะสิ้นสุดเซสชัน `RowDescription` และ `DataRow` จะถูกแยกวิเคราะห์โดยเลเยอร์โปรโตคอลโดยตรง; โหมดตารางจะรวบรวมแถวเพื่อคำนวณความกว้างของคอลัมน์; รองรับ CSV / JSON เช่นกัน

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` จะดำเนินการเฉพาะการโหลดเป็นค่าเริ่มต้น; หากไม่มี keyspace ให้เพิ่ม `--auto-create` เพื่อส่งคำขอ `POST /pd/api/v2/keyspaces` ส่วน `state` จะคืนค่ารหัสการออกที่ไม่ใช่ศูนย์เมื่อสถานะไม่ใช่ `ENABLED`

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` จะดำเนินการ `SET anydb.org` ในเซสชันปัจจุบันและไม่คงอยู่หลังกระบวนการสิ้นสุด; คำสั่งถัดไปควรส่ง `--org acme` อย่างชัดเจน

พารามิเตอร์เวลาหมดอายุรองรับคำลงท้าย `ms`, `s`, `m`, `h` และ `d` ซึ่งจะสร้าง `CREATE ORG ... WITH (...)` หรือ `ALTER ORG ... SET (...)`

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

เมื่อ `SET` เกินขีดจำกัดสูงสุดขององค์กรปัจจุบัน หรือตั้งค่าขีดจำกัดภายในองค์กรเป็น `0` เซิร์ฟเวอร์จะส่งคืน `42501` CLI จะแสดงตามเดิมและแนะนำให้ลดค่าหรือติดต่อ `OrgAdmin` ส่วน `RESET` จะทำให้เลเยอร์ลูกสืบทอดขีดจำกัดขององค์กรอีกครั้ง

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

บทบาทจะถูกจัดเก็บใน `SYS_META_ROLE` (ตารางกายภาพ 14) และแยกตามองค์กร บทบาทที่มีชื่อเดียวกันจะมองไม่เห็นในองค์กรอื่น `--conn-limit` และขีดจำกัดเวลาหมดอายุก็ถูกจำกัดตามเพดานขององค์กรเช่นกัน

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` จะทำการแบ่งหน้าแบบ keyset ผ่าน `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) พร้อมคำนวณแฮช XOF แบบกำหนดค่าได้ขนาด 256 บิต (`ihash`) ทีละแถวแบบสตรีมมิงโดยใช้หน่วยความจำ O(1) แต่ละบล็อกจะเปรียบเทียบจำนวนแถวและแฮช ความไม่สอดคล้องกันครั้งแรกจะแสดงจำนวนแถวที่ตรวจสอบแล้วและคืนค่ารหัสออกที่ไม่ใช่ศูนย์ `--sslmode` / `--no-tls` จะมีผลกับทั้งสองฝั่งพร้อมกัน

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

เป็นคำสั่งสืบค้นแบบอ่านอย่างเดียวจาก `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` และ `pg_billing_usage_daily` คำสั่ง `export` จะกลับไปใช้ CSV โดยอัตโนมัติเมื่อรูปแบบทั่วโลกเป็น `table` ใช้ `--format json` เพื่อส่งออกเป็น JSON

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ตรวจสอบเวอร์ชัน PD, สถานะ keyspace ของ API v2, จำนวน Region, รายการ Store (รวมถึง `slow_score` หาก PD ส่งมา) และการเชื่อมต่อแบบข้อความธรรมดา รวมถึงการตอบสนองของ `SSLRequest` บนพอร์ต PostgreSQL ตามลำดับ คืนค่า exit code ที่ไม่ใช่ศูนย์เมื่อการตรวจสอบ PD, TiKV (จำนวน Region หรือสถานะ Store) หรือ PostgreSQL ล้มเหลว หรือเมื่อ keyspace หายไปหรือถูกปิดใช้งาน, Store อยู่ในสถานะออฟไลน์หรือถูกกำจัดออกไป หรือ `slow_score` เกิน 1; อย่างไรก็ตาม ผลลัพธ์การวินิจฉัยทั้งหมดจะยังคงถูกแสดงออกมา

## หมายเหตุเกี่ยวกับ TLS

- `disable`: ส่งเฉพาะ `StartupMessage` แบบข้อความธรรมดาเท่านั้น
- `allow`: ส่ง `StartupMessage` แบบข้อความธรรมดาก่อน หากเซิร์ฟเวอร์ปฏิเสธ (เช่น `28000`) จะเชื่อมต่อใหม่และอัปเกรดเป็น TLS ผ่าน `SSLRequest` ซึ่งสอดคล้องกับ libpq
- `prefer`: ส่ง `SSLRequest` ก่อน หากเซิร์ฟเวอร์ยอมรับจะอัปเกรดเป็น TLS หากถูกปฏิเสธหรือการจับมือล้มเหลวจะกลับไปใช้ข้อความธรรมดา
- `require`: การอัปเกรดเป็น TLS เป็นสิ่งจำเป็น แต่ไม่มีการตรวจสอบใบรับรอง (สอดคล้องกับหลักการทำงานของ libpq)
- `verify-ca`: ตรวจสอบห่วงโซ่ใบรับรองแต่ไม่ตรวจสอบชื่อโฮสต์; `verify-full`: ตรวจสอบทั้งห่วงโซ่และชื่อโฮสต์ ใบรับรองรากจะถูกอ่านจาก `SSL_CERT_FILE` ก่อน หากไม่พบ จะตรวจสอบชุดใบรับรองของระบบทั่วไป (Debian, RHEL, Alpine และพาธอื่นๆ) ตามลำดับ และมี fallback สุดท้ายคือไดเรกทอรี `SSL_CERT_DIR`

## ข้อจำกัดที่ทราบ

- `repl slot-status` แสดงค่า LSN ดิบจาก `pg_replication_slots`; ค่าความล่าช้าแบบครบวงจรสำหรับ `pgoutput` และ `ResolvedTs` ของ TiKV จำเป็นต้องมีการเชื่อมต่อโดยตรงกับรันไทม์ของ TiKV/CDC ซึ่ง CLI นี้ไม่ได้สร้างขึ้น
- `doctor` รายงานสถานะ PD, keyspace, จำนวน Region ทั้งหมด, สุขภาพของ Store (รวมถึง `slow_score` ที่ PD เปิดเผย) และการเข้าถึงพอร์ต PG ได้หรือไม่; การกระจายตัวของ Region ในแต่ละตารางและการตรวจจับจุดร้อนจำเป็นต้องใช้อินเทอร์เฟซสถิติเพิ่มเติมของ PD

## การทดสอบ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ขอบเขตการทดสอบ:

- การแยกส่วน `clap_args`, ลำดับความสำคัญของการกำหนดค่า `serde_nt`, `--sslmode` / `--no-tls` และการจัดรูปแบบเป้าหมายแบบ `role@org`
- การสร้าง SQL, การแยกส่วนค่าระยะเวลา, การจัดรูปแบบ JSON/CSV และตรรกะการแบ่งส่วนแฮช
- ตัวตอบรับ PG Wire แบบจำลองขนาดเล็กที่สร้างขึ้นบนตัวฟัง `pg/net`: การยืนยันตัวตนแบบข้อความธรรมดาและ SCRAM-SHA-256, `shell -c`, การตรวจสอบ DDL แบบส่งผ่านของ `billing current` และ `org create` และการส่งต่อ `42501`
- `sslmode=allow` จะเชื่อมต่อใหม่และอัปเกรดเป็น TLS หลังจากที่ข้อความธรรมดาถูกปฏิเสธด้วย `28000`; การเชื่อมต่อยังคงสามารถนำกลับมาใช้ใหม่ได้หลังจากเกิดข้อผิดพลาด `hash_page`
- จำลองเอนด์พอยต์ PD และ PG เพื่อตรวจสอบว่า `doctor` คืนค่ารหัสการสิ้นสุดที่ไม่ใช่ศูนย์เมื่อ Store อยู่ในสถานะออฟไลน์หรือทำงานหนักเกินไป, จำนวน Region ขาดหายไป หรือ TLS ที่จำเป็นถูกปฏิเสธ
