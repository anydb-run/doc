# anydb_pg_net

เลเยอร์การเข้าถึงเครือข่ายของ anydb: คอร์ทำงาน hio แต่ละคอร์จะ listen ทั้ง TCP และ Unix domain socket อย่างอิสระ ดำเนินการ startup negotiation และ TLS upgrade ของ PostgreSQL และจัดเตรียม framed stream ที่ reuse ได้, cross-core cancel routing และ graceful shutdown

รันไทม์ single-core บน [hio](https://atomgit.com/net3/hio); hot path ไม่ share สถานะใด ๆ ระหว่างเธรด การปิดทำงานขับเคลื่อนโดย signal watcher และ zero-buffer close broadcast——ไม่ต้อง poll เป็นระยะ

## ฟีเจอร์

- คอร์แต่ละคอร์ listen ที่ TCP address เดียวกันผ่าน `bind_reused`; kernel จะกระจาย connection ไปยังคิวของแต่ละคอร์ อินเทอร์เฟซเดียวกันยังรองรับ local socket ในรูปแบบ `/tmp/.s.PGSQL.<port>` ด้วย
- Startup packet รับ minor version ใด ๆ ของ major version 3; minor version ที่สูงกว่า 3.2 จะถูกส่งต่อให้ server ทำ fallback โดย server จะส่ง `NegotiateProtocolVersion` เลเยอร์การส่งข้อมูลจะไม่ reject ล่วงหน้า
- `SSLRequest` จะ upgrade เป็น [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) ในที่; connection share buffer pool จาก `NetCore::shared_pool()` ของแต่ละคอร์
- เมื่อ byte แรกเป็น `0x16` ถือว่าเป็น TLS ตรง (`sslnegotiation=direct`): peek ก่อน เพื่อให้ byte เหล่านี้คงอยู่ใน kernel receive queue; เลเยอร์ TLS อ่าน ClientHello โดยตรง ไม่ต้องต่อ prefix หรือรอ `SSLRequest`
- เมื่อเปิด feature `tls` ของ `hio` แล้ว traffic จะผ่าน kTLS: เมื่อ handshake เสร็จจะส่ง traffic key ให้ kernel และ zero out TLS state ใน userspace; `-EIO` ที่ kernel รายงานที่ record boundary (peer `close_notify`) จะถูก normalize เป็น EOF สะอาด
- `NetCfg::tls_mode` มี `Disabled`, `Allow` และ `Require`: เมื่อไม่ได้กำหนด certificate, `Allow` จะ degrade เป็น `Disabled` ซึ่งรองรับ zero-certificate startup; สำหรับ `StartupMessage` แบบ plain text, `Require` จะคืนค่า SQLSTATE `28000`
- TLS certificate ถูกระบุ hot-swap รายคอร์ผ่าน `TlsAcceptorSlot`; SIGHUP จะ trigger การอ่านไฟล์ใหม่ โดย handshake ที่กำลังดำเนินอยู่จะยังใช้ certificate เดิม
- `PgStream` จะ borrow บล็อก 4 KiB จาก buffer pool เฉพาะตอน read ครั้งแรก; frame ทั่วไปจะไม่ถูก copy เมื่อ idle จะไม่ถือ read/write buffer ใด ๆ การรอ idle แค่อม `AsyncReadable::readable()` เท่านั้น timeout จะไม่ cancel `io.read` ที่กำลังดำเนินอยู่
- ทั้ง plain connection และ kTLS connection ล้วนสามารถถูกทำให้เข้าสู่ `IdleState` ผ่าน `into_idle` และถูกจัดเก็บใน `hio::idle::IdleTcpSet` ได้ ส่วน `from_idle` จะกู้คืนการอ่านที่ค้างอยู่ และจะคืนค่า `WouldBlock` หากบัฟเฟอร์ยังมีไบต์เหลืออยู่ การอ่านแบบ plain ครั้งแรกจะผ่าน `recv_managed()`
- `CancelHub` จะส่งต่อ `CancelReq` ไปยัง core ของเซสชันผ่าน `pid % core_cnt` ส่วน `CancelRegistry` จะจัดเก็บเพียง MAC ขนาด 16 ไบต์ที่มีคีย์กำกับ ขณะที่ `derive_cancel_secret` จะสร้างคีย์แบบ stateless จาก `pid`、หมายเลขรอบของ connection และเวอร์ชันโปรโตคอล
- `Shutdown` จะถูกปลุกผ่าน broadcast ปิดของ `watch_shutdown_with` และ `hio::chan` ส่วน `wait()` จะไม่ใช้ช่วงเวลาในการ poll
- ฝั่ง client ได้รวมตรรกะการ dial ของ `connect_tcp` (Happy Eyeballs v2) และ `connect_uds` ให้เป็นหนึ่งเดียว ส่วน `PgReplClient` จะให้ connection คัดลอกตรรกะขาออก

## การใช้งาน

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
    // เมื่อไม่มีข้อมูลพร้อมอ่าน ให้เขียนกลับทันทีเพื่อหลีกเลี่ยงการยืนยันที่ล่าช้า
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

สำหรับ runtime แบบหลายคอร์ กรุณาใช้ `#[hio::main(core_cnt = 2, mode = "each")]` แต่ละคอร์จะรันตรรกะ bind เดียวกันเพื่อแชร์ address ตัวอย่างฉบับเต็มดูได้ที่ `examples/echo.rs`

## API

### การรับฟัง

- `Listener::bind_tcp`: bind TCP ผ่าน `bind_reused` หลายคอร์สามารถ bind address เดียวกัน
- `Listener::bind_uds`: bind Unix domain socket; `uds_path(port)` จะสร้าง path ค่าเริ่มต้นของ PostgreSQL
- `Listener::accept`: รับการเชื่อมต่อและทำ negotiation `SSLRequest`/TLS ตามความจำเป็น คืนค่า `Incoming::Conn` หรือ `Incoming::Cancel`
- `Listener::serve`: จัดการเซสชันทีละตัวตามลำดับ เซสชันที่ทำงานพร้อมกันจะถูกส่งต่อไปยัง `anydb_net::CoreServer` อย่างเป็นเอกภาพ
- `NetCfg`: กำหนดค่า frame channel、TLS、`TlsMode`、การส่งต่อ cancel、timeout เมื่อเริ่ม และ `TCP_NODELAY` (เปิดโดยค่าเริ่มต้น); `tcp_defer_accept`、`keep_alive`、`tcp_user_timeout` สอดคล้องกับ `TCP_DEFER_ACCEPT`、`TCP_KEEP*`、`TCP_USER_TIMEOUT` ตามลำดับ ซึ่งทั้งหมดปิดโดยค่าเริ่มต้น—if backend ไม่รองรับตัวเลือกใด ให้บันทึก debug log เท่านั้นโดยไม่ขัดจังหวะการ accept connection ส่วน `effective_tls_mode` จะรายงาน policy ที่มีผลจริง
- listener จะไม่ตั้งค่า `SO_RCVBUF`/`SO_SNDBUF`; บัฟเฟอร์รับและส่งจะปล่อยให้ kernel ปรับแต่งอัตโนมัติ

### เซสชัน

- `Conn::read_startup`: อ่าน startup packet
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O ของ typed frame
- `PgStream::buffered_in`: จำนวนไบต์ของ request ที่ถูก buffered ไว้แต่ยังไม่ได้ประมวลผล
- `PgStream::pending_out`: จำนวนไบต์ของ response ที่รอ flush
- `Conn::into_idle` / `Conn::from_idle`: ดึงและกู้คืนสถานะ idle connection; หากบัฟเฟอร์ส่งหรือรับยังมีข้อมูลค้างอยู่ `PgStream::into_idle` จะคืนค่า `Error::IdleWouldBlock`

### TLS

- `TlsMode::{Disabled, Allow, Require}`: plain、mixed และบังคับ TLS; `Require` จะปฏิเสธการ start แบบ plain และ map เป็น `28000`
- `TlsSource::pem` / `der`: แหล่งที่มาของใบรับรอง รองรับไฟล์ PEM หรือ DER ที่สร้างขณะรันไทม์
- `TlsAcceptorSlot::new` / `with_pool`: สร้าง TLS acceptor สำหรับคอร์นี้ และแชร์ buffer pool
- `TlsAcceptorSlot::reload` / `install`: โหลดใบรับรองใหม่หรือแทนที่ใบรับรอง
- `TlsAcceptorSlot::arm_reload`: เปลี่ยนใบรับรองแบบ hot-reload โดยอัตโนมัติเมื่อได้รับ SIGHUP

### การยกเลิกและการปิด

- `CancelReq`: POD ขนาดคงที่ ประกอบด้วย pid ความยาวคีย์ และบัฟเฟอร์คีย์ขนาด 256 ไบต์; `new` ตรวจสอบว่าขนาดอยู่ระหว่าง 4 ถึง 256 ไบต์ `secret_slice` คืนค่าส่วนหน้าที่ใช้งานได้
- `CancelHub::new`: สร้าง inbox แบบไร้ล็อกสำหรับแต่ละคอร์
- `CancelHub::pid_for` / `owner_of` / `route`: จัดสรร ระบุตำแหน่ง และส่งต่อ `CancelReq` แบบสมบูรณ์ตาม pid; `route_u32` รองรับคำเรียกแบบเก่าที่ไม่มีคีย์
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: ลงทะเบียนเซสชันบนคอร์ปัจจุบันโดยใช้การตรวจสอบแบบ constant-time; แต่ละ entry เก็บเพียง MAC ขนาด 16 ไบต์; `register_u32` รองรับคำเรียกแบบเก่า
- `CancelRegistry::register_derived` / `derive_cancel_secret`: สร้าง `CancelKey` จาก `pid` `conn_epoch` และเวอร์ชันโปรโตคอลแบบ stateless; เซสชันที่ไม่ได้ใช้งานไม่จำเป็นต้องเก็บคีย์
- `is_ktls_close_notify`: ตรวจจับ `EIO` ที่ขอบเขตของ kTLS record
- `serve_cancel`: จัดการคำขอยกเลิกบนคอร์ที่เซสชันนั้นทำงานอยู่; การตรวจสอบล้มเหลวจะไม่ทริกเกอร์ `AbortToken`
- `Shutdown`: คัดลอก latch SIGINT/SIGTERM และ broadcast การปิดที่ใช้ร่วมกัน; `wait` จะบล็อกแบบ event-driven ส่วน `trigger` จะเป็นการกระตุ้นด้วยตนเอง

### ฝั่งผู้ใช้

- `connect_tcp`: Happy Eyeballs v2 resolve ชื่อโฮสต์ก่อนเพื่อรองรับ dual-stack จากนั้นจึงสร้างการเชื่อมต่อแบบสลับกัน
- `connect_uds`: เชื่อมต่อกับ local socket
- `dial`: เลือกแบบสุ่มสม่ำเสมอจาก `Endpoint`
- `ReplCfg`, `PgReplClient`: เริ่มต้นด้วย `replication=database` ใช้การยืนยันตัวตนแบบ SCRAM-SHA-256 และ TLS ใน user space แบบเลือกได้ (ไม่รวมการสกัดคีย์); `start_replication` ส่ง `START_REPLICATION` และอ่านข้อมูลจนถึง `CopyBothResponse` จากนั้นจะสลับส่ง `XLogData` `PrimaryKeepalive` และ `StandbyStatusUpdate`; `stream_mut` ช่วยให้คำสั่ง replication อื่นๆ ใช้ frame channel เดียวกัน

## จุดเด่นของดีไซน์

บัฟเฟอร์สำหรับอ่านจะเช่าจาก `BufPool`: บล็อกแรกมีขนาดคงที่ 4 KiB หากเฟรมมาถึงภายในหนึ่งถึงสองครั้งของการอ่านก็จะยืมมาใช้โดยตรงโดยไม่ต้องคัดลอกทีละเฟรม สำหรับเฟรมที่เกินขีดจำกัด 64 KiB ของ pool จะถูกย้ายไปใช้บัฟเฟอร์บน heap ซึ่งจะขยายขนาดเป็นสองเท่าตามขนาดปัจจุบัน ทำให้ความซับซ้อนแบบ amortized ของการอ่านอยู่ที่ O(n); หลังจากอ่านจนหมดแล้ว บัฟเฟอร์ที่เกิน 4 reading blocks จะถูกคืน ส่วนบัฟเฟอร์สำหรับเขียนจะถูกคืนทันทีหลัง flush และ connection ที่ไม่ได้ใช้งานจะไม่เก็บบัฟเฟอร์ใน user space ไว้เลย

การเขียนจะถูกจัดการเป็นชุดตามเฟรม เมื่อชุดข้อมูลเกินความจุของส่วนแรก จะจัดสรรส่วนที่สองแทนที่จะคัดลอกส่วนแรกทั้งหมดไปยังบัฟเฟอร์ที่ใหญ่ขึ้น; การ flush จะส่งทั้งสองส่วนผ่าน `hio_buf::IoPair` ไปยัง `writev` เพียงครั้งเดียว ทำให้การตอบสนองแบบ pipeline จึงมักใช้ system call เพียงครั้งเดียว

การกำหนดค่า TLS ถูกเก็บโดย rustls ใน `Arc` ซึ่งเป็น shared boundary เพียงแห่งเดียวใน crate นี้; หลังจากสร้างการเชื่อมต่อแล้ว แต่ละคอร์จะเก็บไว้เพียง `Rc<TlsAcceptor>` และ `Rc<BufPool>` เท่านั้น

คำขอยกเลิกอาจมาถึงคอร์ใดก็ได้; `CancelHub` เลือก inbox โดยใช้เพียง pid โดยไม่มีการใช้ล็อกใดๆ คอร์เป้าหมายจะตรวจสอบ MAC ขนาด 16 ไบต์หรือคีย์ที่สร้างขึ้นด้วยการเปรียบเทียบแบบ constant-time และจะแจ้งเตือนเซสชันผ่าน `AbortSource` ของคอร์นั้นเฉพาะเมื่อการตรวจสอบผ่านเท่านั้น

TLS แบบตรงจะใช้ `MSG_PEEK` เพื่อตรวจดูไบต์เดียวโดยไม่บริโภคข้อมูลใน receive queue; ทั้ง handshake การยืนยันตัวตน และเฟรม replication ต่างใช้ `PgStream` และ buffer pool ของแต่ละคอร์ร่วมกัน
