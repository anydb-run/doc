# anydb_cli

`anydb` คือจุดเข้าใช้งานบรรทัดคำสั่งแบบรวมศูนย์ของ anydb: เป็นทั้งไคลเอนต์แบบโต้ตอบที่เขียนด้วย Rust ล้วนสำหรับ PostgreSQL v3 และเป็นเครื่องมือดูแลระบบสำหรับองค์กร ฐานข้อมูล บทบาท การทำซ้ำ และค่าใช้จ่าย ไฟล์ไบนารีนี้มีชื่อว่า `anydb` ส่วน crate มีชื่อว่า `anydb_cli` และจงใจหลีกเลี่ยงการพึ่งพา `app/embed` เพื่อให้สามารถสร้างควบคู่ไปกับเอนจินแบบฝังได้

ชั้นโปรโตคอลนำรูปแบบเฟรมและการส่งผ่าน TLS จาก [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) กลับมาใช้โดยตรง รวมถึงการเข้ารหัส/ถอดรหัสแพ็กเกจเริ่มต้น, SCRAM-SHA-256, `RowDescription` และ `DataRow` จาก [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)

## ฟีเจอร์

- ภายใต้รันไทม์ `hio` แบบคอร์เดียว การเชื่อมต่อและการจับมือ TLS จะถูกจัดการบนคอร์ปัจจุบันทั้งหมด โดยแต่ละเธรดจะไม่แชร์สถานะกัน
- `clap_args` ทำหน้าที่วิเคราะห์อาร์กิวเมนต์คอมมานด์ไลน์ และรองรับการแสดงผล `--version` / `--help` โดยอัตโนมัติ; คำสั่งย่อยแต่ละคำสั่งมีหน้าช่วยเหลือของตนเอง
- `serde_nt` ใช้สำหรับอ่านคอนฟิกูเรชัน NestedText; ลำดับความสำคัญตายตัวคือ: คอมมานด์ไลน์ > ตัวแปรแวดล้อม > ไฟล์ `.nt` > ค่าเริ่มต้น
- การยืนยันตัวตนรองรับแบบ plain, MD5 และ SCRAM-SHA-256 (RFC 5802 / 7677)
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` และ `--no-tls` ใช้ควบคุมความปลอดภัยของทรานสปอร์ต; โดย `--no-tls` มีความสำคัญสูงสุด
- ผลลัพธ์ถูกส่งออกในรูปแบบตารางจัดแนว CSV หรือ JSON; ในรูปแบบ JSON ค่าจำนวนเต็ม ค่าทศนิยม และค่าบูลีนจะคงประเภท native ไว้ ส่วนค่าอื่นทั้งหมดจะถูกส่งออกเป็นรูปแบบสตริง
- เมื่อเซิร์ฟเวอร์ส่งกลับ `42501` กระบวนการจะสิ้นสุดด้วย exit code ที่ไม่เป็นศูนย์ และพิมพ์ข้อความ HINT ที่สามารถนำไปปฏิบัติได้

## การสร้างและรัน

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

หรือสามารถรันโดยตรงได้ดังนี้:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ตัวเลือกทั่วไป

- `--host <HOST>`: ที่อยู่ของ PostgreSQL / anydbd ค่าเริ่มต้นคือ `127.0.0.1`
- `--port <PORT>`: พอร์ต ค่าเริ่มต้นคือ `5432`
- `--user <USER>`: บทบาทที่ใช้ล็อกอิน สามารถเขียนในรูปแบบ `role@org` ได้
- `--password <PASSWORD>`: รหัสผ่าน หากไม่ระบุ จะอ่านค่าจาก `PGPASSWORD`
- `--database <DATABASE>`: ฐานข้อมูลเป้าหมาย
- `--org <ORG>`: องค์กรของเซสชัน มีลำดับความสำคัญสูงกว่าองค์กรใน `role@org`
- `--keyspace-prefix <PREFIX>`: คำนำหน้าของ key space ที่เอนจินต่างๆ ใช้ร่วมกัน ค่าเริ่มต้นคือ `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: บังคับให้ใช้การส่งข้อมูลแบบข้อความธรรมดา โดยไม่สนใจ `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv` ค่าเริ่มต้นคือ `table`
- `--config <PATH>`: อ่านไฟล์การกำหนดค่า `.nt`

`--keyspace-prefix` ที่ระบุอย่างชัดเจนจะถูกส่งไปยัง anydbd ในฐานะพารามิเตอร์เริ่มต้น `keyspace`

การกำหนดเส้นทางเข้าสู่ระบบสอดคล้องกับ `pg/server`:

1. `--org` ถูกส่งผ่านพารามิเตอร์สตาร์ตอัพ `org` และ `options=-c org=...`
2. `--user role@org` ส่งชื่อ role แบบ compound ตรงให้เซิร์ฟเวอร์เพื่อวิเคราะห์
3. TLS SNI ใช้ `--host`; เมื่อใบรับรองครอบคลุมตามรูปแบบ `<org>.domain` เซิร์ฟเวอร์จะวิเคราะห์ org จาก label ด้านซ้ายสุด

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
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` จะถูกใช้เป็นค่า fallback ของ `statement_timeout` เฉพาะเมื่อไม่ได้ระบุพารามิเตอร์เวลาหมดใน `org create` / `org set-timeout` อย่างชัดเจน CLI ไม่ได้กำหนดขีดจำกัดตายตัวระดับสากล; ขีดจำกัดที่มีผลจริงคือค่าที่ต่ำสุดที่ไม่ใช่ศูนย์ในแต่ละระดับของ องค์กร ฐานข้อมูล บทบาท และเซสชัน

## คำสั่งย่อย

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ใช้ซ้ำได้ ในโหมดเชิงโต้ตอบ คำสั่งลงท้ายด้วย `;` และ `\q` `quit` หรือ `exit` สิ้นสุดเซสชันได้ `RowDescription` และ `DataRow` ถูกวิเคราะห์โดยชั้นโพรโทคอลโดยตรง; โหมดตารางจะรวบรวมแถวเพื่อคำนวณความกว้างของคอลัมน์; รองรับรูปแบบ CSV / JSON เช่นเดียวกัน

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` จะดำเนินการ `SET anydb.org` ในเซสชันปัจจุบัน แต่การตั้งค่านี้จะไม่ถูกเก็บไว้หลังจากกระบวนการสิ้นสุด; คำสั่งถัดไปควรส่ง `--org acme` อย่างชัดเจน

พารามิเตอร์เวลาหมดรองรับ suffix `ms` `s` `m` `h` และ `d` จะสร้าง `CREATE ORG ... WITH (...)` หรือ `ALTER ORG ... SET (...)`

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

เมื่อ `SET` เกินขีดจำกัดขององค์กรปัจจุบัน หรือตั้งขีดจำกัดภายในองค์กรเป็น `0` เซิร์ฟเวอร์จะส่งกลับ `42501`; CLI จะแสดงข้อผิดพลาดนั้นตามเดิม และแนะนำให้ลดค่าหรือติดต่อกับ `OrgAdmin` คำสั่ง `RESET` จะทำให้ระดับย่อยรับค่าขีดจำกัดจากองค์กรอีกครั้ง

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

บทบาทถูกจัดเก็บใน `SYS_META_ROLE` (ตารางกายภาพ 14) และแยกตามองค์กร; บทบาทที่มีชื่อเดียวกันในองค์กรอื่นจะไม่ปรากฏ `--conn-limit` และขีดจำกัดเวลาหมดอยู่ภายใต้ขีดจำกัดขององค์กรเช่นเดียวกัน

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` ใช้การแบ่งหน้าแบบ keyset ผ่าน `ORDER BY <pk>` (คือ `WHERE (pk...) > (last_pk...)`) คำนวณแฮช XOF แบบกำหนดได้ 256 บิต (`ihash`) ทีละแถวด้วยหน่วยความจำ O(1) แต่ละบล็อกเปรียบเทียบจำนวนแถวและค่าแฮช เมื่อพบความแตกต่างครั้งแรกจะส่งจำนวนแถวที่ตรวจสอบแล้วและกลับ exit code ที่ไม่เป็นศูนย์ `--sslmode` / `--no-tls` จะถูกนำไปใช้กับทั้งสองด้าน

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

การสืบค้นแบบอ่านอย่างเดียวสำหรับ `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` และ `pg_billing_usage_daily` เมื่อรูปแบบทั่วโลกเป็น `table` คำสั่ง `export` จะกลับไปใช้ CSV โดยอัตโนมัติ หากต้องการส่งออกเป็น JSON ให้ใช้ `--format json`

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

รายงานคำนำหน้า key space ที่กำหนดค่าไว้และเอนจินที่เลือก (`--engine`) และเมื่อเปิดใช้งาน `pg` จะตรวจสอบการเชื่อมต่อแบบข้อความธรรมดาของพอร์ต PostgreSQL และการตอบสนองของ `SSLRequest` หาก `--engine` เป็นค่าที่ไม่ถูกต้อง การตรวจหา PostgreSQL ล้มเหลวหรือหมดเวลา หรือมีการร้องขอ TLS แต่ถูกปฏิเสธ จะคืนค่ารหัสการออกที่ไม่ใช่ศูนย์ แต่ยังคงสร้างผลลัพธ์การวินิจฉัยฉบับเต็มไว้

## คำอธิบายเกี่ยวกับ TLS

- `disable`: ส่งเฉพาะ `StartupMessage` แบบข้อความธรรมดา
- `allow`: ส่ง `StartupMessage` แบบข้อความธรรมดาก่อน หากเซิร์ฟเวอร์ปฏิเสธ (เช่น คืนค่า `28000`) จะเชื่อมต่อใหม่และอัปเกรดเป็น TLS ผ่าน `SSLRequest` พฤติกรรมสอดคล้องกับ libpq
- `prefer`: ส่ง `SSLRequest` ก่อน หากเซิร์ฟเวอร์ยอมรับจะอัปเกรดเป็น TLS หากถูกปฏิเสธหรือการเจรจาไม่สำเร็จจะกลับไปใช้การเชื่อมต่อแบบข้อความธรรมดา
- `require`: ต้องอัปเกรดเป็น TLS แต่ไม่ตรวจสอบใบรับรอง (มีความหมายเชิงตรรกะสอดคล้องกับ libpq)
- `verify-ca`: ตรวจสอบ chain ของใบรับรอง แต่ไม่ตรวจสอบชื่อโฮสต์; `verify-full`: ตรวจสอบทั้ง chain ของใบรับรองและชื่อโฮสต์ อ่านใบรับรองรากจาก `SSL_CERT_FILE` ก่อน หากไม่พบ จะลองใช้แพ็กเกจใบรับรองระบบที่พบบ่อยตามลำดับ (Debian, RHEL, Alpine และพาธอื่น ๆ) และสุดท้ายจะกลับไปใช้ไดเรกทอรี `SSL_CERT_DIR`

## ข้อจำกัดที่ทราบ

- `repl slot-status` แสดงค่า LSN ดิบจาก `pg_replication_slots` ส่วนความล่าช้าแบบ end-to-end ของ `pgoutput` และระดับน้ำของการทำซ้ำจำเป็นต้องตรวจสอบโดยตรงจากรันไทม์การทำซ้ำของเซิร์ฟเวอร์
- `doctor` ตรวจสอบความสามารถในการเข้าถึงโหนด การเจรจา TLS และการกำหนดค่าเปิด/ปิดเอนจิน แต่ไม่ให้ข้อมูลการกระจายตัวของ shard ในระดับตาราง

## การทดสอบ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ขอบเขตการทดสอบ:

- การแยกส่วนประกอบ `clap_args`, ลำดับความสำคัญของค่ากำหนด `serde_nt`, `--sslmode` / `--no-tls` และรูปแบบเป้าหมาย `role@org`
- การสร้าง SQL, การวิเคราะห์ระยะเวลา, การจัดรูปแบบ JSON/CSV และตรรกะการแบ่งส่วนด้วยแฮช
- ตัวจำลองการตอบสนอง PG Wire แบบเบาบางที่สร้างบนตัวฟัง `pg/net`: รองรับการยืนยันตัวตนแบบข้อความธรรมดาและ SCRAM-SHA-256, การส่งผ่านคำสั่ง `shell -c`, `billing current`, การตรวจสอบ DDL `org create` และการส่งผ่าน `42501`
- `sslmode=allow` จะเชื่อมต่อใหม่และอัปเกรดเป็น TLS หลังการเชื่อมต่อแบบข้อความธรรมดาถูกปฏิเสธด้วยข้อผิดพลาด `28000` แม้จะเกิดข้อผิดพลาด `hash_page` การเชื่อมต่อยังนำกลับมาใช้ใหม่ได้
- จำลอง TCP ของ PostgreSQL และเอนด์พอยต์ `SSLRequest` เพื่อตรวจสอบว่า `doctor` คืนค่ารหัสการออกที่ไม่ใช่ศูนย์หรือไม่ เมื่อไม่สามารถเข้าถึงพอร์ตได้ หรือ TLS ที่ร้องขอถูกปฏิเสธ
