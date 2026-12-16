# anydb_pg_net

เลเยอร์การเข้าถึงเครือข่ายของ anydb: แกน worker ของ hio แต่ละตัวรับฟังบนซ็อกเก็ต TCP และ Unix domain อย่างอิสระ เสร็จสิ้นการเจรจา startup ของ PostgreSQL และการอัปเกรด TLS และให้สตรีมที่เข้ารอบแบบใช้ซ้ำได้ การกำหนดเส้นทาง cancel ข้ามแกน และการปิดระบบแบบราบรื่น

รันไทม์แบบแกนเดียวบนพื้นฐาน [hio](https://atomgit.com/net3/hio); เส้นทางที่ใช้งานบ่อย (hot paths) ไม่แชร์สภาวะข้ามเธรด การปิดระบบขับเคลื่อนโดยการเฝ้าสัญญาณและการประกาศ close แบบ zero-buffer—ไม่มีการโพลเป็นระยะ

## ฟีเจอร์

- แต่ละแกนรับฟังบนที่อยู่ TCP เดียวกันผ่าน `bind_reused`; เคอร์เนลจะกระจายการเชื่อมต่อไปยังคิวของแต่ละแกน อินเทอร์เฟซเดียวกันยังรองรับซ็อกเก็ตแบบ local ในรูป `/tmp/.s.PGSQL.<port>` ด้วย
- แพ็กเก็ต startup รับ minor version ใดก็ได้ของ major version 3; minor version ที่สูงกว่า 3.2 จะถูกส่งต่อให้เซิร์ฟเวอร์เพื่อ fallback ซึ่งเซิร์ฟเวอร์จะส่ง `NegotiateProtocolVersion` เลเยอร์ขนส่งจะไม่ปฏิเสธตั้งแต่ต้น
- `SSLRequest` จะอัปเกรด ณ ตำแหน่งเดิมเป็น [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); การเชื่อมต่อแชร์ buffer pool จาก `NetCore::shared_pool()` ของแต่ละแกน
- เมื่อไบต์แรกเป็น `0x16` TLS โดยตรง (`sslnegotiation=direct`) จะมีผล: peek ก่อนเพื่อให้ไบต์คงอยู่ในคิวรับของเคอร์เนล; เลเยอร์ TLS จะอ่าน ClientHello โดยตรงโดยไม่ต้องต่อ prefix หรือรอ `SSLRequest`
- เมื่อเปิด feature `tls` ของ `hio` ทราฟฟิกจะผ่าน kTLS: เมื่อ handshake เสร็จสิ้น คีย์ทราฟฟิกจะถูกส่งต่อให้เคอร์เนลและสภาวะ TLS ใน user-space จะถูกทำเป็นศูนย์; `-EIO` ที่เคอร์เนลรายงานที่ขอบเขต record (จาก peer `close_notify`) จะถูกทำให้เป็นระเบียบเป็น EOF ที่สะอาด
- `NetCfg::tls_mode` มีตัวเลือก `Disabled`, `Allow`, และ `Require`: เมื่อไม่มีการกำหนดค่าใบรับรอง `Allow` จะลดระดับเป็น `Disabled` ทำให้สามารถ startup แบบไม่มีใบรับรองได้เลย; `Require` จะส่งคืน SQLSTATE `28000` สำหรับ `StartupMessage` แบบ plaintext
- ใบรับรอง TLS จะถูกสลับ hot-swap ทีละแกนผ่าน `TlsAcceptorSlot`; SIGHUP จะกระตุ้นการอ่านไฟล์ใหม่ ขณะ handshake ที่กำลังดำเนินการอยู่จะยังคงใช้ใบรับรองเดิม
- `PgStream` จะยืมบล็อก 4 KiB จาก buffer pool เฉพาะตอนอ่านครั้งแรกเท่านั้น; เฟรมปกติจะไม่ถูกคัดลอก ไม่มีการถือ buffer อ่าน/เขียนเมื่ออยู่ในสถานะ idle; การรอ idle จะโอบรอบเฉพาะ `AsyncReadable::readable()` และ timeout จะไม่ยกเลิก `io.read` ที่กำลังดำเนินการอยู่
- ทั้งการเชื่อมต่อแบบ plaintext และ kTLS สามารถ dehydrate เป็น `IdleState` ผ่าน `into_idle` และจอดไว้ใน `hio::idle::IdleTcpSet`; `from_idle` จะฟื้นการอ่านต่อและส่งคืน `WouldBlock` เมื่อมีไบต์ค้างอยู่ใน buffer การอ่าน plaintext ครั้งแรกจะผ่าน `recv_managed()`
- `CancelHub` ส่งต่อ `CancelReq` ไปยัง core ของเซสชันผ่าน `pid % core_cnt`; `CancelRegistry` เก็บเฉพาะ MAC แบบ keyed ขนาด 16 ไบต์ และ `derive_cancel_secret` คำนวณ secret key แบบ stateless จาก `pid`, generation ของการเชื่อมต่อ และเวอร์ชันโปรโตคอล
- `Shutdown` จะถูกปลุกโดย `watch_shutdown_with` และการ broadcast ปิดของ `hio::chan`; `wait()` ไม่ใช้ช่วงการ polling
- ฝั่ง client รวม `connect_tcp` (Happy Eyeballs v2) และ `connect_uds` การ dial เข้าด้วยกัน; `PgReplClient` ให้การเชื่อมต่อ logical replication แบบ outbound

## วิธีใช้

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// ส่งกลับทุกเฟรมของโปรโตคอลหลังแพ็กเก็ต startup แล้ว
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // เขียนกลับทันทีเมื่อไม่มีการอ่านค้างอยู่ เพื่อหลีกเลี่ยงการหน่วง ACK
    if conn.stream.buffered_in() == 0 {
      conn.flush().await?;
    }
  }
  conn.flush().await
}

#[hio::main]
async fn main() -> io::Result<()> {
  let listener = Listener::bind_tcp(
    current_net_core(),
    (Ipv4Addr::LOCALHOST, 5432),
    NetCfg::default(),
  )?;
  let stop = Shutdown::new();
  let _ = stop.arm();
  listener.serve(stop, async |conn| echo(conn).await).await?;
  Ok(())
}
```

สำหรับ multi-core runtime ให้ใช้ `#[hio::main(core_cnt = 2, mode = "each")]`; แต่ละ core จะรัน logic การ bind เดียวกันเพื่อแชร์ที่อยู่ ดู `examples/echo.rs` สำหรับตัวอย่างครบถ้วน

## API

### การรับฟัง

- `Listener::bind_tcp`: bind TCP ผ่าน `bind_reused`; หลาย core สามารถ bind ที่เดียวกันได้
- `Listener::bind_uds`: bind Unix domain socket; `uds_path(port)` คืนค่า default path ของ PostgreSQL
- `Listener::accept`: รับการเชื่อมต่อและทำ negotiation `SSLRequest`/TLS ตามความจำเป็น คืนค่า `Incoming::Conn` หรือ `Incoming::Cancel`
- `Listener::serve`: จัดการแต่ละเซสชันแบบ inline; เซสชันที่ทำงานพร้อมกันจะถูก dispatch ไปยัง `anydb_net::CoreServer` อย่างสม่ำเสมอ
- `NetCfg`: กำหนดค่า frame channels, TLS, `TlsMode`, cancel routing, startup timeout และ `TCP_NODELAY` (เปิดใช้งานโดยค่าเริ่มต้น); `tcp_defer_accept`, `keep_alive` และ `tcp_user_timeout` จะ map ไปยัง `TCP_DEFER_ACCEPT`, `TCP_KEEP*` และ `TCP_USER_TIMEOUT` ตามลำดับ ทั้งหมดปิดโดยค่าเริ่มต้น—หาก backend ไม่รองรับตัวเลือกใดจะบันทึก debug log โดยไม่หยุดการ accept; `effective_tls_mode` รายงานนโยบายการบังคับใช้จริง
- ตัวฟังไม่ได้ตั้งค่า `SO_RCVBUF`/`SO_SNDBUF`; บัฟเฟอร์รับและส่งจะปล่อยให้เคอร์เนลปรับจูนโดยอัตโนมัติ

### เซสชัน

- `Conn::read_startup`: อ่านแพ็กเก็ตเริ่มต้น
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: การ I/O เฟรมแบบมีชนิดข้อมูลกำหนดไว้
- `PgStream::buffered_in`: จำนวนไบต์คำขอที่อยู่ในบัฟเฟอร์แต่ยังไม่ได้ประมวลผล
- `PgStream::pending_out`: จำนวนไบต์คำตอบที่รอการล้างบัฟเฟอร์
- `Conn::into_idle` / `Conn::from_idle`: สลายสถานะและกู้คืนการเชื่อมต่อที่อยู่ในสภาวะ idle; `PgStream::into_idle` จะคืนค่า `Error::IdleWouldBlock` เมื่อบัฟเฟอร์รับหรือส่งยังมีข้อมูลค้างอยู่

### TLS

- `TlsMode::{Disabled, Allow, Require}`: TLS แบบ plaintext, ผสม และบังคับใช้; `Require` จะปฏิเสธการเริ่มต้นแบบ plaintext และแมปเป็นรหัส `28000`
- `TlsSource::pem` / `der`: แหล่งที่มาของใบรับรอง รองรับไฟล์ PEM หรือ DER ที่สร้างขณะรันไทม์
- `TlsAcceptorSlot::new` / `with_pool`: สร้างตัวรับสำหรับคอร์นี้ โดยใช้พูลบัฟเฟอร์ร่วมกัน
- `TlsAcceptorSlot::reload` / `install`: โหลดหรือแทนที่ใบรับรองใหม่
- `TlsAcceptorSlot::arm_reload`: แทนที่ใบรับรองแบบ hot-replacement อัตโนมัติเมื่อได้รับ SIGHUP

### การยกเลิกและการปิดระบบ

- `CancelReq`: POD ขนาดคงที่ซึ่งเก็บ pid, ความยาว key และบัฟเฟอร์ key ขนาด 256 ไบต์; `new` จะตรวจสอบว่าอยู่ระหว่าง 4 ถึง 256 ไบต์ และ `secret_slice` จะคืนค่าพรีฟิกซ์ที่เป็นส่วนที่ถูกต้อง
- `CancelHub::new`: สร้างกล่องรับแบบ lock-free สำหรับแต่ละคอร์
- `CancelHub::pid_for` / `owner_of` / `route`: จัดสรร ระบุตำแหน่ง และส่งต่อ `CancelReq` ครบถ้วนตาม pid; `route_u32` ย้อนกลับเข้ากันได้กับการเรียกแบบ zero-key ในเวอร์ชันเก่า
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: ลงทะเบียนเซสชันบนคอร์นี้พร้อมการตรวจสอบแบบ constant-time; รายการบันทึกเฉพาะ MAC ขนาด 16 ไบต์; `register_u32` ย้อนกลับเข้ากันได้กับการเรียกแบบเดิม
- `CancelRegistry::register_derived` / `derive_cancel_secret`: สร้าง `CancelKey` โดยไม่จำเป็นต้องใช้ state จาก `pid`, `conn_epoch` และเวอร์ชันโปรโตคอล; เซสชัน idle ไม่ต้องเก็บ key
- `is_ktls_close_notify`: ตรวจจับ `EIO` ที่ขอบเขต record ของ kTLS
- `serve_cancel`: ประมวลผลคำขอการยกเลิกบนคอร์ที่เซสชันนั้นตั้งอยู่; การตรวจสอบที่ไม่ผ่านจะไม่กระตุ้น `AbortToken`
- `Shutdown`: คัดลอก latch สัญญาณ SIGINT/SIGTERM แบบ shared และ broadcast การปิดระบบ; `wait` จะบล็อกแบบ event-driven และ `trigger` จะเริ่มต้นการทำงานแบบ manual

### ฝั่งผู้ใช้

- `connect_tcp`: Happy Eyeballs v2, resolve ชื่อโฮสต์สำหรับ dual-stack ก่อน จากนั้นสลับการเชื่อมต่อเป็นช่วง
- `connect_uds`: เชื่อมต่อเข้ากับ local socket
- `dial`: เลือกตาม `Endpoint` แบบสม่ำเสมอ
- `ReplCfg`, `PgReplClient`: เริ่มต้นด้วย `replication=database` การยืนยันตัวตนแบบ SCRAM-SHA-256 และ TLS ในระดับ user-space แบบไม่บังคับ (โดยไม่มีการสกัดคีย์); `start_replication` จะส่ง `START_REPLICATION` และรับข้อมูลจนถึง `CopyBothResponse` จากนั้นจะแลกเปลี่ยน `XLogData`, `PrimaryKeepalive` และ `StandbyStatusUpdate`; `stream_mut` ช่วยให้คำสั่ง replication อื่นๆ สามารถใช้ช่องสัญญาณเฟรมเดียวกันซ้ำได้

## จุดเด่นของการออกแบบ

บัฟเฟอร์สำหรับอ่านจะถูกเช่ามาจาก `BufPool`: บล็อกแรกมีขนาดคงที่ที่ 4 KiB และเมื่อเฟรมมาถึงภายในหนึ่งหรือสองครั้งของการอ่าน จะถูกยืมมาใช้โดยตรงโดยไม่มีการคัดลอกข้อมูลต่อเฟรม เฟรมที่มีขนาดเกินขีดจำกัดของพูล 64 KiB จะเปลี่ยนไปใช้บัฟเฟอร์บน heap แทน โดยความจุจะเพิ่มขึ้นเป็นสองเท่าตามขนาดปัจจุบัน และการอ่านจะใช้เวลาแบบ amortized O(n); หลังจากใช้งานจนหมดแล้ว บัฟเฟอร์ที่มีขนาดเกิน 4 บล็อกการอ่านจะถูกปล่อยคืน บัฟเฟอร์สำหรับเขียนจะถูกส่งคืนทันทีหลังจาก flush และการเชื่อมต่อที่ไม่ได้ใช้งานจะไม่เก็บบัฟเฟอร์ในระดับ user-space ไว้

การเขียนจะถูกรวมเป็นชุดตามเฟรม เมื่อชุดข้อมูลมีขนาดเกินความจุของเซกเมนต์แรก จะมีการเปิดเซกเมนต์ที่สองแทนที่จะคัดลอกเซกเมนต์แรกทั้งหมดไปยังบัฟเฟอร์ที่ใหญ่ขึ้น; การ flush จะส่งเซกเมนต์ทั้งสองไปยัง `writev` เพียงครั้งเดียวผ่าน `hio_buf::IoPair` ดังนั้นการตอบสนองแบบ pipelined จึงมักส่งผลให้เกิด system call เพียงครั้งเดียว

การกำหนดค่า TLS จะถูกจัดการโดย rustls ภายใต้ `Arc` ซึ่งเป็นขอบเขตที่ใช้ร่วมกันเพียงแห่งเดียวใน crate นี้; หลังจากสร้างการเชื่อมต่อสำเร็จแล้ว แต่ละ core จะเก็บไว้เพียง `Rc<TlsAcceptor>` และ `Rc<BufPool>` เท่านั้น

คำขอยกเลิกอาจมาถึง core ใดก็ได้; `CancelHub` จะเลือกกล่องรับข้อความโดยใช้เพียง pid โดยไม่มีการใช้ lock เลย core เป้าหมายจะตรวจสอบ MAC ขนาด 16 ไบต์หรือคีย์ที่สร้างขึ้นผ่านการเปรียบเทียบแบบ constant-time และหลังจากตรวจสอบผ่านแล้วเท่านั้น `AbortSource` ของ core นี้จึงจะแจ้งเตือนเซสชัน

TLS แบบตรงจะใช้ `MSG_PEEK` เพื่อตรวจสอบไบต์เดียวโดยไม่บริโภคคิวข้อมูลรับ; ทั้ง handshake, การยืนยันตัวตน และเฟรม replication ต่างก็ใช้ `PgStream` และพูลบัฟเฟอร์ประจำ core เดียวกัน
