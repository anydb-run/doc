# anydb_pg_net

ชั้นการเชื่อมต่อเครือข่ายของ anydb: คอร์ทำงาน hio แต่ละคอร์จะคอยรับฟัง TCP และ Unix domain socket อย่างอิสระ ดำเนินการเจรจาการเริ่มต้น PostgreSQL และการอัปเกรด TLS รวมถึงจัดให้สตรีมเฟรมที่นำกลับมาใช้ใหม่ได้ การกำหนดเส้นทางยกเลิกข้ามคอร์ และการปิดระบบอย่างราบรื่น

รันไทม์แบบคอร์เดียวบน [hio](https://atomgit.com/net3/hio) โดยฮอตพาธจะไม่แชร์สถานะข้ามเธรด การปิดระบบขับเคลื่อนด้วยการเฝ้าดูสัญญาณและการแพร่สัญญาณปิดแบบไม่มีบัฟเฟอร์ โดยไม่มีการโพลล์ตามเวลา

## คุณสมบัติ

- แต่ละคอร์ใช้ `bind_reused` เพื่อรับฟังที่อยู่ TCP เดียวกัน และเคอร์เนลจะกระจายการเชื่อมต่อไปยังคิวของแต่ละคอร์ อินเทอร์เฟซชุดเดียวกันนี้ยังรองรับ socket แบบท้องถิ่นในรูปแบบ `/tmp/.s.PGSQL.<port>` อีกด้วย
- แพ็กเกจเริ่มต้นยอมรับเวอร์ชันย่อยใดๆ ของเวอร์ชันหลัก 3 ได้ เวอร์ชันย่อยที่สูงกว่า 3.2 จะถูกส่งต่อไปยังฝั่งเซิร์ฟเวอร์เพื่อทำ fallback และส่ง `NegotiateProtocolVersion` โดยชั้นการส่งข้อมูลจะไม่ปฏิเสธล่วงหน้า
- `SSLRequest` จะถูกอัปเกรดเป็น [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) ณ ที่นั้น และการเชื่อมต่อจะแชร์บัฟเฟอร์พูล `NetCore::shared_pool()` ของคอร์นี้
- เมื่อไบต์แรกเป็น `0x16` จะจัดการแบบ TLS โดยตรง (`sslnegotiation=direct`): ทำ peek เพื่อตรวจสอบก่อน ไบต์จะคงอยู่ในคิวรับของเคอร์เนล และชั้น TLS จะอ่าน ClientHello โดยตรง โดยไม่จำเป็นต้องต่อพ่วงคำนำหน้าหรือรอ `SSLRequest`
- เมื่อเปิดใช้งานฟีเจอร์ `tls` ของ `hio` จะใช้ kTLS: หลังจากจับมือเสร็จสิ้น คีย์ของทราฟฟิกจะถูกส่งมอบให้เคอร์เนลทันที ทำให้สถานะ TLS ใน user-space กลับเป็นศูนย์ เคอร์เนลจะแปลง `-EIO` (ซึ่งเกิดจาก `close_notify` ของฝั่งตรงข้าม) ที่รายงาน ณ ขอบเขตเรคคอร์ดให้เป็น EOF ปกติ
- `NetCfg::tls_mode` ให้ค่า `Disabled`, `Allow`, `Require`: เมื่อไม่ได้ตั้งค่าใบรับรอง `Allow` จะลดลงเป็น `Disabled` ทำให้สามารถเริ่มทำงานได้โดยไม่ต้องใช้ใบรับรอง; `Require` จะคืนค่า SQLSTATE `28000` สำหรับ `StartupMessage` แบบ plain-text
- ใบรับรอง TLS สลับแบบ hot-swap ผ่าน `TlsAcceptorSlot` ในคอร์เดียว SIGHUP จะกระตุ้นให้อ่านไฟล์ใหม่ การเจรจา (handshake) ที่กำลังดำเนินอยู่จะยังคงใช้ใบรับรองเดิม
- `PgStream` จะยืมบล็อกขนาด 4 KiB จากพูลบัฟเฟอร์เฉพาะเมื่ออ่านครั้งแรกเท่านั้น เฟรมปกติจะไม่มีการคัดลอก; เมื่อว่างจะไม่ถือครองบัฟเฟอร์อ่าน/เขียน การรอเมื่อว่างครอบคลุมเฉพาะ `AsyncReadable::readable()` เท่านั้น และ timeout จะไม่ยกเลิก `io.read` ที่กำลังดำเนินอยู่
- การเชื่อมต่อ plain-text และ kTLS สามารถใช้ `into_idle` ถอดข้อมูลเป็น `IdleState` แล้ว park เข้า `hio::idle::IdleTcpSet`; `from_idle` จะฟื้นฟูการอ่านต่อ และคืนค่า `WouldBlock` หากยังมีไบต์ค้างในบัฟเฟอร์ การอ่านครั้งแรกของ plain-text จะผ่าน `recv_managed()`
- `CancelHub` จะ route `CancelReq` ไปยังคอร์ที่เซสชันอยู่โดยใช้ `pid % core_cnt`; `CancelRegistry` เก็บเฉพาะ keyed MAC ขนาด 16 ไบต์ และ `derive_cancel_secret` สามารถสร้างคีย์แบบ stateless จาก `pid`, ชั่วอายุการเชื่อมต่อ และเวอร์ชันโปรโตคอล
- `Shutdown` จะถูกปลุกโดย `watch_shutdown_with` และ broadcast ปิดจาก `hio::chan` โดย `wait()` ไม่ตั้งค่าช่วงเวลา polling
- ฝั่ง client ใช้ `connect_tcp` (Happy Eyeballs v2) และ `connect_uds` ในการ dial อย่างรวมศูนย์; `PgReplClient` ให้การเชื่อมต่อ logical replication แบบ outbound

## การใช้งาน

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// echo ทุกเฟรมของโปรโตคอลหลังจาก startup packet แล้ว
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // หากไม่มีคำขอรออ่าน ให้เขียนกลับทันทีเพื่อหลีกเลี่ยงการหน่วงเวลาของ ACK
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

เมื่อรันแบบมัลติคอร์ ใช้ `#[hio::main(core_cnt = 2, mode = "each")]` แต่ละคอร์จะรันตรรกะ bind เดียวกันจึงสามารถ reuse ที่ได้อยู่แล้ว ตัวอย่างเต็มดูได้ที่ `examples/echo.rs`

## อินเทอร์เฟซ

### การ listen

- `Listener::bind_tcp`: `bind_reused` bind TCP ได้หลายคอร์กับที่เดียวกัน
- `Listener::bind_uds`: bind Unix domain socket; `uds_path(port)` คืนค่า path เริ่มต้นของ PostgreSQL
- `Listener::accept`: รับการเชื่อมต่อและดำเนินการเจรจา `SSLRequest`/TLS ตามความจำเป็น คืนค่า `Incoming::Conn` หรือ `Incoming::Cancel`
- `Listener::serve`: จัดการแต่ละเซสชันแบบ inline; เซสชันที่ทำงานพร้อมกันจะถูกส่งให้ `anydb_net::CoreServer` จัดการ
- `NetCfg`: ตั้งค่าช่องทางการส่งเฟรม, TLS, `TlsMode`, การ route คำขอยกเลิก, timeout ขณะเริ่มต้น และ `TCP_NODELAY` (เปิดโดยค่าเริ่มต้น); `tcp_defer_accept`, `keep_alive` และ `tcp_user_timeout` จะแมปไปยัง `TCP_DEFER_ACCEPT`, `TCP_KEEP*` และ `TCP_USER_TIMEOUT` ตามลำดับ ปิดโดยค่าเริ่มต้น หาก backend ไม่รองรับตัวเลือกดังกล่าวจะบันทึกแค่ debug log โดยไม่หยุดการ accept; `effective_tls_mode` ระบุกลยุทธ์ที่ทำงานจริง
- การ listen ไม่ตั้งค่า `SO_RCVBUF`/`SO_SNDBUF` ปล่อยให้เคอร์เนลปรับขนาดบัฟเฟอร์รับ/ส่งโดยอัตโนมัติ

### เซสชัน

- `Conn::read_startup`: อ่าน startup packet
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: อ่าน/เขียนเฟรมแบบมี type
- `PgStream::buffered_in`: จำนวนไบต์ของคำขอที่อยู่ในบัฟเฟอร์แล้วยังไม่ได้ใช้
- `PgStream::pending_out`: จำนวนไบต์ของคำตอบที่รอ flush
- `Conn::into_idle` / `Conn::from_idle`: การถอดข้อมูลและการฟื้นฟูการเชื่อมต่อแบบ idle; `PgStream::into_idle` จะคืนค่า `Error::IdleWouldBlock` หากยังมีบัฟเฟอร์รับหรือส่งค้างอยู่

### TLS

- `TlsMode::{Disabled, Allow, Require}`: plain-text, hybrid และบังคับใช้ TLS; `Require` จะปฏิเสธการเริ่มต้นแบบ plain-text และแมปเป็น `28000`
- `TlsSource::pem` / `der`: แหล่งที่มาของใบรับรอง รองรับไฟล์ PEM หรือ DER ที่สร้างขึ้นขณะรันไทม์
- `TlsAcceptorSlot::new` / `with_pool`: สร้าง acceptor สำหรับคอร์นี้ ใช้ shared buffer pool ร่วมกัน
- `TlsAcceptorSlot::reload` / `install`: อ่านใบรับรองใหม่หรือแทนที่ใบรับรองเดิม
- `TlsAcceptorSlot::arm_reload`: สลับใบรับรองแบบ hot-reload โดยอัตโนมัติเมื่อได้รับ SIGHUP

### การยกเลิกและการปิดระบบ

- `CancelReq`: POD ขนาดคงที่ บรรจุ pid, ความยาวคีย์ และบัฟเฟอร์คีย์ขนาด 256 ไบต์; `new` จะตรวจสอบให้อยู่ระหว่าง 4 ถึง 256 ไบต์ ส่วน `secret_slice` จะดึงเฉพาะส่วนหน้าที่ใช้งานได้
- `CancelHub::new`: สร้าง inbox แบบไม่ใช้ล็อกสำหรับแต่ละคอร์
- `CancelHub::pid_for` / `owner_of` / `route`: จัดสรร ระบุตำแหน่ง และส่งต่อ `CancelReq` ฉบับสมบูรณ์ตาม pid; `route_u32` รองรับการใช้งานแบบเก่าที่คีย์เป็นศูนย์
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: ลงทะเบียนเซสชันของคอร์นี้และตรวจสอบด้วย constant-time comparison โดยแต่ละรายการเก็บเพียง MAC ขนาด 16 ไบต์; `register_u32` รองรับการใช้งานแบบเก่า
- `CancelRegistry::register_derived` / `derive_cancel_secret`: สร้าง `CancelKey` แบบ stateless จาก `pid`, `conn_epoch` และเวอร์ชันโปรโตคอล เซสชันที่ว่างอยู่ไม่ต้องเก็บคีย์ไว้
- `is_ktls_close_notify`: ตรวจจับ `EIO` ที่บ่งชี้ขอบเขตของ kTLS record
- `serve_cancel`: ประมวลผลคำขอยกเลิกบนคอร์ที่เซสชันทำงานอยู่ หากการตรวจสอบล้มเหลวจะไม่กระตุ้น `AbortToken`
- `Shutdown`: คัดลอก latch ของ SIGINT/SIGTERM และ broadcast สำหรับการปิดที่ใช้ร่วมกัน; `wait` จะรอแบบ event-driven ส่วน `trigger` จะเป็นการกระตุ้นด้วยตนเอง

### ไคลเอ็นต์

- `connect_tcp`: Happy Eyeballs v2 โดยจะ resolve ชื่อแบบ dual-stack ก่อนแล้วจึงสลับการแข่งขัน (interleaving race)
- `connect_uds`: เชื่อมต่อผ่าน local socket
- `dial`: เลือกตาม `Endpoint` อย่างเป็นเอกภาพ
- `ReplCfg`, `PgReplClient`: เริ่มต้นด้วย `replication=database` ยืนยันตัวตนด้วย SCRAM-SHA-256 สามารถเลือกใช้ user-space TLS ได้ (ไม่เปิดใช้งาน key extraction); `start_replication` จะส่ง `START_REPLICATION` และรับข้อมูลจนถึง `CopyBothResponse` จากนั้นจะส่งและรับ `XLogData`, `PrimaryKeepalive` และ `StandbyStatusUpdate`; `stream_mut` ช่วยให้คำสั่ง replication อื่นๆ ใช้ channel เฟรมเดียวกันได้

## ประเด็นสำคัญในการออกแบบ

บัฟเฟอร์สำหรับอ่านจะเช่าจาก `BufPool`: บล็อกแรกมีขนาดคงที่ 4 KiB หากเฟรมมาถึงภายใน 1–2 ครั้งการอ่าน ก็จะยืมใช้โดยตรงโดยไม่มีการคัดลอกทีละเฟรม เฟรมที่เกินขีดจำกัด 64 KiB ของ pool จะถูกส่งกลับไปใช้ heap buffer โดยขยายความจุเป็นสองเท่าของขนาดปัจจุบัน ทำให้การอ่านมีค่าใช้จ่าย O(n) แบบ amortized; หลังใช้งานจนหมดแล้ว บัฟเฟอร์ที่มีขนาดเกิน 4 read block จะถูกคืนค่า ส่วนบัฟเฟอร์สำหรับเขียนจะถูกคืนทันทีหลัง flush และการเชื่อมต่อที่ว่างอยู่จะไม่ใช้ user-space buffer

ฝั่งเขียนจะสะสมข้อมูลเป็นชุดตามเฟรม หากชุดข้อมูลเกินความจุของส่วนแรก จะเปิดส่วนที่สองแยกต่างหาก โดยไม่คัดลอกส่วนแรกทั้งหมดไปยังบัฟเฟอร์ที่ใหญ่ขึ้น; เมื่อ flush จะใช้ `hio_buf::IoPair` ส่งทั้งสองส่วนผ่าน `writev` เพียงครั้งเดียว ซึ่งโดยปกติแล้ว pipeline response จะเกิด system call เพียงครั้งเดียวเท่านั้น

การกำหนดค่า TLS ถูกจัดการโดย rustls ผ่าน `Arc` ซึ่งเป็น shared boundary เพียงแห่งเดียวของ crate นี้; หลังสร้างการเชื่อมต่อแล้ว แต่ละคอร์จะเก็บไว้เพียง `Rc<TlsAcceptor>` และ `Rc<BufPool>`

คำขอยกเลิกอาจตกไปยังคอร์ใดก็ได้ `CancelHub` จะเลือก inbox ตาม pid เท่านั้นโดยไม่ใช้ล็อก; คอร์เป้าหมายจะตรวจสอบ MAC ขนาด 16 ไบต์หรือคีย์ที่ derive มาด้วยการเปรียบเทียบ constant-time และเมื่อผ่านการตรวจสอบแล้ว `AbortSource` ของคอร์นั้นจะแจ้งให้เซสชันทราบ

TLS แบบตรงจะใช้ `MSG_PEEK` เพื่อ peek เพียงหนึ่งไบต์โดยไม่บริโภคข้อมูลใน receive queue; ทั้ง handshake, การยืนยันตัวตน และเฟรม replication ต่างก็ใช้ `PgStream` ชุดเดียวกันรวมกับ buffer pool ที่จัดตามคอร์
