# anydb_cli

`anydb` คือจุดเข้าใช้งานผ่านบรรทัดคำสั่งแบบรวมศูนย์ของ anydb: เป็นทั้งไคลเอนต์โต้ตอบสำหรับ PostgreSQL v3 ที่พัฒนาด้วย Rust ล้วน และยังเป็นเครื่องมือดูแลระบบแบบครบวงจรสำหรับเทเนนต์ ฐานข้อมูล บทบาท การทำซ้ำ และการเรียกเก็บเงิน ชื่อไฟล์ไบนารีคือ `anydb` ชื่อเครตคือ `anydb_cli` โดยตั้งใจไม่ให้พึ่งพา `app/embed` จึงสามารถสร้างควบคู่ไปกับเอนจินแบบฝังได้

ชั้นโปรโตคอลนำกลไกการแบ่งเฟรมและการส่งผ่าน TLS ของ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) รวมถึงแพ็กเกจเริ่มต้น SCRAM-SHA-256 และการเข้ารหัส/ถอดรหัส `RowDescription` กับ `DataRow` ของ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) มาใช้โดยตรง คำสั่งเกี่ยวกับคีย์สเปซและการตรวจสอบจะเข้าถึงผ่าน PD HTTP API v2 โดยไม่จำเป็นต้องเริ่มรันไทม์ไคลเอนต์ TiKV

## ฟีเจอร์

- รันไทม์ `hio` แบบคอร์เดียว การเชื่อมต่อ TLS และคำขอ PD HTTP ทั้งหมดดำเนินการบนคอร์ปัจจุบัน ไม่มีการแชร์สถานะข้ามเธรด
- `clap_args` รับผิดชอบการแยกวิเคราะห์บรรทัดคำสั่ง รองรับ `--version` / `--help` แบบอัตโนมัติ และแต่ละคำสั่งย่อยมีหน้าช่วยเหลือแยกต่างหาก
- `serde_nt` อ่านการตั้งค่าแบบ NestedText โดยลำดับความสำคัญคงที่: บรรทัดคำสั่ง > ตัวแปรแวดล้อม > `.nt` > ค่าเริ่มต้น
- การยืนยันตัวตนรองรับ cleartext, MD5 และ SCRAM-SHA-256 (RFC 5802 / 7677)
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` และ `--no-tls` ควบคุมความปลอดภัยในการส่งข้อมูล โดย `--no-tls` มีลำดับความสำคัญสูงสุด
- ผลลัพธ์จะแสดงผลเป็นตารางที่จัดแนว, CSV หรือ JSON อย่างสม่ำเสมอ ใน JSON ค่าจำนวนเต็ม ค่าทศนิยม และค่าบูลีนจะคงประเภทดั้งเดิม ส่วนค่าอื่นจะแสดงผลเป็นสตริง
- เมื่อเซิร์ฟเวอร์คืนค่า `42501` โปรเซสจะจบด้วยรหัสที่ไม่ใช่ศูนย์และพิมพ์ HINT ที่นำไปดำเนินการต่อได้

## การสร้างและทำงาน

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

หรือทำงานโดยตรง:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ตัวเลือกทั่วไป

| ตัวเลือก | คำอธิบาย |
| --- | --- |
| `--host <HOST>` | ที่อยู่ของ PostgreSQL / anydbd ค่าเริ่มต้น `127.0.0.1` |
| `--port <PORT>` | พอร์ต ค่าเริ่มต้น `5432` |
| `--user <USER>` | บทบาทที่ใช้ล็อกอิน เขียนเป็น `role@tenant` ได้ |
| `--password <PASSWORD>` | รหัสผ่าน หากไม่ได้ระบุจะอ่านจาก `PGPASSWORD` |
| `--database <DATABASE>` | ฐานข้อมูลเป้าหมาย |
| `--tenant <TENANT>` | เทเนนต์ของเซสชัน มีลำดับความสำคัญสูงกว่าเทเนนต์ใน `role@tenant` |
| `--keyspace-prefix <PREFIX>` | คำนำหน้าคีย์สเปซของ API v2 ค่าเริ่มต้น `anydb` |
| `--pd <PD>` | ที่อยู่ PD HTTP ค่าเริ่มต้น `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | บังคับใช้ข้อความธรรมดา ไม่สนใจ `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv` ค่าเริ่มต้น `table` |
| `--config <PATH>` | อ่านไฟล์การตั้งค่า `.nt` |

`--keyspace-prefix` ที่ระบุอย่างชัดเจนจะถูกส่งไปยัง anydbd ในฐานะพารามิเตอร์เริ่มต้น `keyspace` และใช้พร้อมกันโดยคำสั่งย่อย `keyspace` / `doctor` ในการเข้าถึง PD API v2

การกำหนดเส้นทางล็อกอินสอดคล้องกับ `pg/server`:

1. `--tenant` จะส่งผ่านพารามิเตอร์เริ่มต้น `tenant` และ `options=-c tenant=...`
2. `--user role@tenant` จะส่งชื่อบทบาทแบบผสมไปให้เซิร์ฟเวอร์ตีความโดยตรง
3. TLS SNI ใช้ `--host` เมื่อใบรับรองถูกเขียนทับตามข้อตกลง `<tenant>.domain` เซิร์ฟเวอร์จะดึงชื่อเทเนนต์จากป้ายกำกับซ้ายสุด

## ไฟล์การตั้งค่า

ตัวอย่างการตั้งค่าแบบ NestedText:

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

`default_tenant_timeout` จะถูกใช้เป็นค่าสำรองสำหรับ `statement_timeout` เฉพาะเมื่อคำสั่ง `tenant create` / `tenant set-timeout` ไม่ได้ระบุพารามิเตอร์เวลาหมดอายุใดๆ อย่างชัดเจน CLI จะไม่กำหนดขีดจำกัดสูงสุดแบบตายตัวในระดับสากล ขีดจำกัดสุดท้ายจะได้จากค่าที่ไม่ใช่ศูนย์ที่มีค่าน้อยที่สุดในสี่ระดับ ได้แก่ เทเนนต์ ฐานข้อมูล บทบาท และเซสชัน

## คำสั่งย่อย

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ใช้ซ้ำได้ ในโหมดโต้ตอบ คำสั่งจะจบที่ `;` และออกจากโปรแกรมด้วย `\q`, `quit`, `exit` `RowDescription` กับ `DataRow` ถูกแยกส่วนโดยตรงโดยชั้นโปรโตคอล โหมดตารางจะรวบรวมแถวเพื่อคำนวณความกว้างคอลัมน์ ส่วน CSV / JSON ก็รองรับเช่นกัน

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` โดยค่าเริ่มต้นจะโหลดเท่านั้น หากไม่พบและไม่ได้ระบุ `--auto-create` จะใช้ `POST /pd/api/v2/keyspaces` ส่วน `state` จะคืนค่ารหัสจบการทำงานที่ไม่ใช่ศูนย์เมื่อสถานะไม่ใช่ `ENABLED`

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` จะดำเนินการ `SET anydb.tenant` ในเซสชันปัจจุบัน แต่จะไม่เก็บไว้หลังโปรเซสจบ คำสั่งถัดไปให้ระบุ `--tenant acme` อย่างชัดเจน

พารามิเตอร์เวลาหมดอายุรองรับคำลงท้าย `ms`, `s`, `m`, `h`, `d` และจะสร้าง `CREATE TENANT ... WITH (...)` หรือ `ALTER TENANT ... SET (...)`

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

เมื่อ `SET` เกินขีดจำกัดของเทเนนต์ปัจจุบันหรือตั้งค่าขีดจำกัดภายในเทเนนต์เป็น `0` เซิร์ฟเวอร์จะคืนค่า `42501` CLI จะแสดงผลตามเดิมและแนะนำให้ลดค่าหรือติดต่อ `TenantAdmin` ส่วน `RESET` จะให้ชั้นย่อยกลับไปรับใช้ขีดจำกัดของเทเนนต์อีกครั้ง

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

บทบาทจะถูกจัดเก็บไว้ใน `SYS_META_ROLE` (ตารางกายภาพ 14) และแยกตามเทเน่นต์ บทบาทที่มีชื่อเดียวกันในเทเน่นต์อื่นจะมองไม่เห็น ส่วน `--conn-limit` และขีดจำกัดเวลาหมดอายุก็อยู่ภายใต้เพดานของเทเน่นต์เช่นกัน

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` ทำ keyset pagination ตาม `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) และคำนวณแฮช XOF แบบกำหนดค่าได้ 256 บิต (`ihash`) แบบสตรีมทีละแถว โดยใช้หน่วยความจำ O(1) ในแต่ละบล็อกจะเปรียบเทียบจำนวนแถวและแฮช หากพบความแตกต่างครั้งแรก จะแสดงจำนวนแถวที่ตรวจสอบแล้วและคืนค่ารหัสการออกที่ไม่ใช่ศูนย์ ตัวเลือก `--sslmode` / `--no-tls` มีผลกับทั้งสองฝั่งพร้อมกัน

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

สืบค้นแบบอ่านอย่างเดียวจาก `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` และ `pg_billing_usage_daily` เมื่อใช้ `export` ในรูปแบบส่วนกลางเป็น `table` จะเปลี่ยนเป็น CSV โดยอัตโนมัติ และสามารถใช้ `--format json` เพื่อส่งออกเป็น JSON ได้

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ตรวจสอบตามลำดับ ได้แก่ เวอร์ชัน PD, สถานะ keyspace ของ API v2, จำนวน Region, รายการ Store (รวมถึง `slow_score` หาก PD มีให้) ตลอดจนการเชื่อมต่อแบบข้อความธรรมดาและคำตอบ `SSLRequest` ของพอร์ต PostgreSQL หากการตรวจจับ PD, TiKV (จำนวน Region หรือสถานะ Store) หรือ PostgreSQL ล้มเหลว หรือ keyspace ขาดหายไป ไม่ได้เปิดใช้งาน Store ออฟไลน์ มีค่า tombstone หรือ `slow_score` สูงกว่า 1 จะคืนค่ารหัสการออกที่ไม่ใช่ศูนย์ แต่ยังคงแสดงผลการวินิจฉัยอย่างสมบูรณ์

## คำอธิบาย TLS

- `disable`: ส่งเฉพาะ `StartupMessage` แบบข้อความธรรมดาเท่านั้น
- `allow`: ส่ง `StartupMessage` แบบข้อความธรรมดาก่อน หากเซิร์ฟเวอร์ปฏิเสธ (เช่น `28000`) จะเชื่อมต่อใหม่และอัปเกรดเป็น TLS ผ่าน `SSLRequest` ซึ่งสอดคล้องกับ libpq
- `prefer`: ส่ง `SSLRequest` ก่อน หากเซิร์ฟเวอร์ยอมรับจะอัปเกรดเป็น TLS หากปฏิเสธหรือการเจรจา TLS ล้มเหลวจะกลับไปใช้ข้อความธรรมดา
- `require`: ต้องอัปเกรดเป็น TLS แต่ไม่ตรวจสอบใบรับรอง (ความหมายสอดคล้องกับ libpq)
- `verify-ca`: ตรวจสอบ chain ของใบรับรองแต่ไม่ตรวจสอบชื่อโฮสต์; `verify-full`: ตรวจสอบทั้ง chain ของใบรับรองและชื่อโฮสต์ ใบรับรองรากจะอ่านจาก `SSL_CERT_FILE` ก่อน หากไม่พบจะตรวจสอบ bundle ของระบบที่พบบ่อยตามลำดับ (เช่น Debian, RHEL, Alpine) และสุดท้ายจะกลับไปใช้ไดเรกทอรี `SSL_CERT_DIR`

## ขอบเขตที่ทราบ

- `repl slot-status` แสดง LSN ดิบของ `pg_replication_slots`; ส่วนความล่าช้าแบบ end-to-end ของ `pgoutput` และ `ResolvedTs` ของ TiKV จำเป็นต้องเชื่อมต่อโดยตรงกับ TiKV/CDC runtime ซึ่ง CLI นี้ไม่ได้สร้างการเชื่อมต่อดังกล่าว
- `doctor` แสดงข้อมูลเกี่ยวกับ PD, keyspace, จำนวน Region ทั้งหมด, สุขภาพของ Store (รวมถึง `slow_score` ที่ PD เปิดเผย) และการเข้าถึงพอร์ต PG ได้หรือไม่ ส่วนการกระจายตัวของ Region และจุดร้อนของแต่ละตารางต้องใช้อินเทอร์เฟซสถิติของ PD เพิ่มเติม

## การทดสอบ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ขอบเขตการทดสอบ:

- การแยกส่วน `clap_args`, ลำดับความสำคัญของค่ากำหนด `serde_nt`, การจัดรูปแบบเป้าหมายของ `--sslmode` / `--no-tls` และ `role@tenant`
- การสร้าง SQL, การวิเคราะห์ระยะเวลา, การจัดรูปแบบ JSON/CSV และตรรกะการแบ่งแฮชเป็นบล็อก
- ใช้ตัวตอบกลับ PG Wire แบบจำลองขนาดเล็กที่สร้างขึ้นด้วยตัวฟัง `pg/net` เพื่อทดสอบการยืนยันตัวตนแบบ cleartext และ SCRAM-SHA-256, `shell -c`, `billing current`, การตรวจสอบ DDL `tenant create` แบบตรงตัว และการส่งผ่าน `42501`
- `sslmode=allow` จะเชื่อมต่อใหม่และอัปเกรดเป็น TLS หลังจากที่ข้อความธรรมดาถูกปฏิเสธด้วย `28000`; เมื่อ `hash_page` เกิดข้อผิดพลาด การเชื่อมต่อยังคงสามารถนำกลับมาใช้ใหม่ได้
- จำลอง endpoint ของ PD และ PG เพื่อตรวจสอบว่า `doctor` คืนค่ารหัสการออกที่ไม่ใช่ศูนย์เมื่อ Store ออฟไลน์หรือมีภาระงานสูง, จำนวน Region ขาดหายไป หรือ TLS ที่จำเป็นถูกปฏิเสธ
