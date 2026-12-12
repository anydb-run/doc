# anydbd

`anydbd` คือเดมอนบริการของ anydb: ผูกตัวฟัง PostgreSQL บนคอร์ทำงานจำนวน `N` คอร์ โดยมีคอร์ Infra แยกต่างหากรับผิดชอบ catalog CDC, GC และการเรียกเก็บค่า พร้อมเปิด Prometheus admin endpoint ควบคู่ไปด้วย

ออกแบบมาเพื่อสถานการณ์ที่ต้องรันบริการที่เข้ากันได้กับ PostgreSQL สำหรับหลายผู้เช่าบนเครื่องเดียวหรือในคอนเทนเนอร์ คอร์ทำงานแต่ละคอร์ผูกตัวฟัง `SO_REUSEPORT` ของตนเองโดยไม่มีตัวจัดการกลาง และแต่ละเซสชันจะอยู่ใต้คอร์เดียวเท่านั้น

การเริ่มต้นคลัสเตอร์จริงผ่าน `server::run_topology`: โดย `anydb::run_topology` สร้างโทโพโลยีการผูก `N + 1` คอร์ (คอร์ Infra + คอร์ทำงาน) คอร์ทำงานแต่ละคอร์ผูกตัวฟังของตนเอง และคอร์ทำงานตัวแรกรับผิดชอบ admin endpoint ควบด้วย การกำหนดค่า `--mock` ใช้ `serve` แบบเธรดเดียว เพื่อให้การทดสอบแบบกำหนดผลลัพธ์สามารถขับเคลื่อนได้โดยตรง

เมื่อเปิดใช้คุณสมบัติของเอนจินหลายรายการพร้อมกัน คอร์ทำงานเดียวกันนอกจากผูกตัวฟัง PostgreSQL แล้วยังจะผูกพอร์ตเริ่มต้นของเอนจินที่เหลือตามดีสคริปเตอร์ `EngineModuleSpi` อีกด้วย (MariaDB `3306`, Oracle `1521`, Valkey `6379`) โดยทุกโปรโตคอลใช้ event loop `hio` ตัวเดียวกัน การจัดการโปรโตคอลของเอนจินที่ไม่ใช่ PostgreSQL จะถูกเชื่อมต่อภายหลังโดย crate ของบริการที่เกี่ยวข้อง ส่วนการประกอบในปัจจุบันรับผิดชอบการฟัง จำนวนคอร์ทำงาน และการปิดระบบอย่างราบรื่น

คุณสมบัติ `pg` เปิดใช้ทั้ง Wire service และ admin endpoint พร้อมกัน; เมื่อเปิดใช้เฉพาะ `mariadb`, `oracle` หรือ `valkey` เท่านั้น `serve` จะผูกเฉพาะพอร์ตเริ่มต้นของเอนจินนั้น ๆ และ admin endpoint จะไม่พร้อมใช้งาน แต่ละคุณสมบัติเดี่ยวคอมไพล์แยกได้โดยไม่ดึงโปรโตคอลสแต็กที่ไม่เกี่ยวข้องเข้ามา

## ปลั๊กอินที่กำหนดเอง

`ServerApp` โหลดส่วนขยายในตัวทั้งหมดที่คุณสมบัติปัจจุบันเปิดไว้โดยค่าเริ่มต้น และซ้อนส่วนขยายที่กำหนดเองทับได้ ปลั๊กอินแบบไม่มีสถานะจะถูกติดตั้งอัตโนมัติเมื่อเริ่มทำงานผ่าน `with_auto_plugin` ส่วน `with_plugin` เพียงแค่ลงทะเบียนส่วนขยายและรอ `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "ตัวอย่างส่วนขยายที่กำหนดเอง")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

ปลั๊กอินที่มีสถานะภายในคอร์เช่น `Rc` หรือ `Cell` ใช้ `with_plugin_factory` หรือ `with_auto_plugin_factory` โดย factory closure ถูกส่งข้ามคอร์ และตัวปลั๊กอินเองไม่จำเป็นต้องเป็น `Send` เนื่องจากจะถูกสร้างขึ้นใหม่ในแต่ละคอร์ทำงาน:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

ดูตัวอย่างฉบับเต็มได้ที่ `examples/custom_plugin.rs`

ส่วนขยายในตัวที่ไม่ต้องการสามารถตัดออกได้ใน `Cargo.toml` โดยยังคงรักษาคุณสมบัติของเอนจินที่จำเป็น:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

เปิดใช้รายการใดจาก `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` ก็คอมไพล์เฉพาะรายการนั้น; ส่วนขยายที่ไม่ได้เปิดใช้รวมถึงส่วนที่ต้องพึ่งพาจะไม่ถูกรวมในไฟล์ไบนารี

## การสร้างและรัน

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` ใช้คลัสเตอร์แบบกำหนดผลลัพธ์ภายในกระบวนการ เหมาะกับการพัฒนาและการทดสอบแบบรวมระบบ หากไม่ระบุพารามิเตอร์นี้ โปรแกรมจะอ่าน `--pd-endpoint-li` แล้วใช้ PD เพื่อแยกวิเคราะห์ keyspace, ค้นหา store และสร้างไคลเอนต์ TiKV จริง

การหยุดกระบวนการใช้ `SIGTERM` หรือ `SIGINT`: บริการจะหยุดรับการเชื่อมต่อใหม่ การเชื่อมต่อที่ว่างอยู่จะถูกปิดหลังจากได้รับ `FATAL 57P01`; ส่วนเซสชันที่ยังทำงานอยู่จะรอได้นานสุดตาม `--shutdown-grace-ms` หากเกินเวลาจะทำการย้อนกลับผ่านโทเค็นการยกเลิกและคืนทรัพยากร

`anydb_conn{state="active"|"idle"}` ใน `/metrics` นำมาจาก `ServerStat` แต่ละรายการ สะท้อนจำนวนเซสชันและการเชื่อมต่อที่รออยู่ในปัจจุบัน ไม่ใช่จำนวนคำสั่งที่ดำเนินการ

## คำสั่งบรรทัดคำสั่ง

- `--config <PATH>`: อ่านไฟล์กำหนดค่า `.nt`
- `--keyspace <NAME>`: ชื่อ keyspace สำหรับ API v2 ค่าเริ่มต้น `anydb`
- `--keyspace-id <24-BIT>`: ตัวระบุ keyspace แบบระบุค่าโดยตรง
- `--auto-create-keyspace <true|false>`: สร้าง keyspace ผ่าน PD API v2 เมื่อไม่พบ ค่าเริ่มต้นเปิดอยู่; การระบุ `false` อย่างชัดเจนจะเขียนทับค่าเริ่มต้น
- `--worker-core-cnt <N>`: จำนวนคอร์ทำงานสำหรับ SQL; นอกจากนี้มีคอร์ Infra อีก 1 คอร์
- `--pin-cpu-li <0,2,4>`: รายการ CPU ที่ผูกติดโดยตรง
- `--default-tenant-timeout <MS>`: เทมเพลตช่วงเวลาสำหรับการสร้าง `CREATE TENANT` ค่าเริ่มต้น `0` หมายถึงไม่จำกัด
- `--tls-mode <disabled|allow|require>`: โหมดความปลอดภัยในการส่งข้อมูล; การระบุ `disabled` อย่างชัดเจนจะไม่ถูกเปลี่ยนเป็น `allow` โดยคู่ใบรับรอง
- `--tls-cert <PATH>` / `--tls-key <PATH>`: ใบรับรองและคีย์ส่วนตัวของฝั่งเซิร์ฟเวอร์
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: ที่อยู่สำหรับฟังแบบ plaintext และแบบ TLS แยกต่างหาก; ทั้งสองทำงานพร้อมกันได้
- `--admin-listen <ADDR>`: ที่อยู่สำหรับ admin endpoint ค่าเริ่มต้น `127.0.0.1:9187`
- `--pg-port <PORT>`: พอร์ตที่ใช้ในชื่อไฟล์ socket ภายในเครื่อง
- `--uds-dir <DIR>`: ไดเรกทอรีสำหรับ socket ภายในเครื่อง; เมื่อตั้งค่าจะฟัง `.s.PGSQL.<port>` เพิ่มเติม
- `--shutdown-grace-ms <MS>`: ช่วงเวลาผ่อนผันในการปิดระบบ ค่าเริ่มต้น `30000`
- `--grpc-compression <none|gzip>` และ `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: การบีบอัด gRPC ของ TiKV
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: แคชของ AutoID
- `--pd-endpoint-li <A,B>`: ที่อยู่ PD ที่คั่นด้วยจุลภาค
- `--mock`: ใช้คลัสเตอร์แบบกำหนดผลลัพธ์ภายในกระบวนการ

ลำดับความสำคัญจะถูกกำหนดตายตัวดังนี้: บรรทัดคำสั่ง > ไฟล์ `.nt` > ค่าเริ่มต้นในตัว

## ไฟล์กำหนดค่า

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` และ `autoid.max_entry` สามารถใช้ได้ทั้งคู่ โดยทั้งสองมีความหมายเทียบเท่ากัน

`default_tenant_timeout` ส่งผลเฉพาะกับเทมเพลตช่วงเวลาการสร้างเมื่อ `CREATE TENANT` ไม่ได้ระบุขีดจำกัดไว้อย่างชัดเจนเท่านั้น ไม่ใช่ขีดจำกัดสูงสุดในระหว่างการทำงาน

## ส่วนจัดการ

- `GET /healthz`: การตรวจสอบสถานะพร้อมใช้งาน คืนค่า `ok`
- `GET /livez`: การตรวจสอบสถานะว่ายังทำงานอยู่ คืนค่า `ok`
- `GET /metrics`: ข้อมูลข้อความสำหรับ Prometheus ซึ่งประกอบด้วยจำนวนการเชื่อมต่อ, ค่าความหน่วงของ TSO, `slow_score` ของ TiKV, ค่าความหน่วงของ CDC, การรีเฟรชข้อมูลค่าบริการ, การย้อนกลับของ paging/bucket, การวิเคราะห์ล็อก, การลองใหม่ใน Region และค่าความหน่วงในการคัดลอก จำนวนการเชื่อมต่อและจำนวนคำขอมาจากตัวนับแบบเรียลไทม์ของคอร์ทำงาน ซึ่งค่าจะเปลี่ยนแปลงทันทีหลังจากการสอบถาม

การเชื่อมต่อแต่ละรายการในส่วนจัดการจะถูกประมวลผลในภารกิจที่แยกจากกัน การอ่านส่วนหัวของคำขอมีการกำหนดเวลาหมดอายุ และจำนวนการประมวลผลพร้อมกันก็มีขีดจำกัดไคลเอนต์ที่ทำงานช้าจะไม่ขัดขวางการทำงานของ `/metrics`, `/healthz` หรือ `/livez`

## เครือข่ายและเคอร์เนล

ตัวรับฟังจะเปิดใช้งาน `SO_REUSEPORT` และ `TCP_DEFER_ACCEPT` พร้อมทั้งตั้งค่า keep-alive และ `TCP_USER_TIMEOUT` แบบพยายามอย่างเต็มที่ให้กับการเชื่อมต่อ โดยจะอาศัยเพียงการปรับแต่งอัตโนมัติของ sysctl ที่ใช้ `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` เท่านั้น โดยไม่บังคับใช้ `SO_RCVBUF` เพื่อหลีกเลี่ยงการปิดการปรับแต่งหน้าต่างรับข้อมูลโดยอัตโนมัติ
