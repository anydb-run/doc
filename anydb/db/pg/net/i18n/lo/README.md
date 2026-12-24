# anydb_pg_net

ຊັ້ນການເຂົ້າເຖິງເຄືອຂ່າຍຂອງ anydb: ແຕ່ລະຫົວໃຈເຮັດວຽກ hio ຈະຕິດຕາມ TCP ແລະ Unix domain socket ໂດຍອິດສະຫຼະ, ດຳເນີນການເຈລະຈາເລີ່ມຕົ້ນຂອງ PostgreSQL ແລະ ອັບເກຣດ TLS, ແລະ ສະໜອງສະໄຕຣມແບບ frame ທີ່ນຳໃຊ້ຊ້ຳໄດ້, ການຍົກເລີກການສົ່ງຜ່ານຂ້າມຫົວໃຈ, ແລະ ຄວາມສາມາດໃນການປິດໂຕຢ່າງສະຫງົບ.

ເວລາເຮັດວຽກແບບຫົວໃຈດຽວທີ່ອີງໃສ່ [hio](https://atomgit.com/net3/hio); ເສັ້ນທາງເຮັດວຽກຮ້ອນບໍ່ມີການແບ່ງປັນສະຖານະໃດໆລະຫວ່າງໄທເຣດ. ການປິດໂຕຖືກຂັບເຄື່ອນໂດຍການຕິດຕາມສັນຍານ ແລະ ການສົ່ງສັນຍານປິດແບບ zero-buffer—ບໍ່ຈຳເປັນຕ້ອງມີການ poll ເປັນໄລຍະ.

## ຄຸນສົມບັດ

- ແຕ່ລະຫົວໃຈຕິດຕາມທີ່ຢູ່ TCP ໜຶ່ງດຽວກັນຜ່ານ `bind_reused`; ເຄື່ອງຈັກຈະຈັດສັນການເຊື່ອມຕໍ່ໄປຍັງຄิวຂອງແຕ່ລະຫົວໃຈ. ໃບງານດຽວກັນຍັງຮອງຮັບ socket ສະເພາະທີ່ໃນຮູບແບບ `/tmp/.s.PGSQL.<port>`.
- ແພັກເກດເລີ່ມຕົ້ນຍອມຮັບເວີຊັນຍ່ອຍໃດໆຂອງເວີຊັນຫຼັກ 3; ເວີຊັນຍ່ອຍທີ່ສູງກວ່າ 3.2 ຈະຖືກສົ່ງຕໍ່ໃຫ້ເຊີບເວີຈັດການໂດຍການຍ້ອນກັບ, ເຊິ່ງເຊີບເວີຈະສົ່ງ `NegotiateProtocolVersion`. ຊັ້ນການສົ່ງຂໍ້ມູນຈະບໍ່ປະຕິເສດກ່ອນກຳນົດ.
- `SSLRequest` ຈະຖືກອັບເກຣດໃນທີ່ໂດຍກົງເປັນ [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); ການເຊື່ອມຕໍ່ແບ່ງປັນບ່ອນເກັບຂໍ້ມູນ `NetCore::shared_pool()` ຂອງແຕ່ລະຫົວໃຈ.
- ເມື່ອໄບຕ໌ທຳອິດເປັນ `0x16`, ນັ້ນຄື TLS ໂດຍກົງ (`sslnegotiation=direct`): ຈະມີການ peek ກ່ອນເພື່ອໃຫ້ໄບຕ໌ເຫຼົ່ານີ້ຍັງຄົງຢູ່ໃນຄิวຮັບຂອງເຄື່ອງຈັກ; ຊັ້ນ TLS ຈະອ່ານ ClientHello ໂດຍກົງ, ບໍ່ຈຳເປັນຕ້ອງຕໍ່ເພີ່ມບູລິມະ ຫຼື ລໍຖ້າ `SSLRequest`.
- ເມື່ອເປີດໃຊ້ຄຸນສົມບັດ `tls` ຂອງ `hio`, ການໄຫຼຂໍ້ມູນຈະໃຊ້ kTLS: ຫຼັງຈາກ handshake ສຳເລັດ, ກະແຈກການໄຫຼຂໍ້ມູນຈະຖືກສົ່ງໃຫ້ເຄື່ອງຈັກ ແລະ ສະຖານະ TLS ຂອງຜູ້ໃຊ້ຈະຖືກລຶບໃຫ້ເປັນສູນ; `-EIO` ທີ່ເຄື່ອງຈັກລາຍງານເມື່ອຮອດຂອບເຂດຂອງບັນທຶກ (`close_notify` ຈາກຝ່າຍກົງກັນຂ້າມ) ຈະຖືກປັບໃຫ້ເປັນ EOF ທີ່ສະອາດ.
- `NetCfg::tls_mode` ສະໜອງ `Disabled`, `Allow` ແລະ `Require`: ເມື່ອບໍ່ໄດ້ກຳນົດໃບສະເໜັ້ງ, `Allow` ຈະຫຼຸດລົງເປັນ `Disabled` ເພື່ອຮອງຮັບການເລີ່ມຕົ້ນໂດຍບໍ່ມີໃບສະເໜັ້ງ; ສຳລັບ `StartupMessage` ແບບບໍ່ເຂົ້າລະຫັດ, `Require` ຈະສົ່ງຄືນ SQLSTATE `28000`.
- ໃບສະເໜັ້ງ TLS ສາມາດແທນທີ່ແບບຮ້ອນໄດ້ຕາມແຕ່ລະຫົວໃຈຜ່ານ `TlsAcceptorSlot`; SIGHUP ຈະກະຕຸ້ນໃຫ້ອ່ານໄຟລ໌ຄືນໃໝ່, ໃນຂະນະທີ່ handshake ທີ່ກຳລັງດຳເນີນຢູ່ຈະຍັງຄົງໃຊ້ໃບສະເໜັ້ງເກົ່າ.
- `PgStream` ຈະຢືມບລັອກຂະໜາດ 4 KiB ຈາກບ່ອນເກັບຂໍ້ມູນພຽງແຕ່ໃນການອ່ານຄັ້ງທຳອິດ; ແຟຣມທົ່ວໄປຈະບໍ່ຖືກກັອບປີ້. ເມື່ອບໍ່ມີກິດຈະກຳ, ມັນຈະບໍ່ຖືບ່ອນເກັບຂໍ້ມູນສຳລັບການອ່ານ ຫຼື ຂຽນ; ການລໍຖ້າເມື່ອບໍ່ມີກິດຈະກຳຈະຫໍ່ພຽງ `AsyncReadable::readable()` ເທົ່ານັ້ນ, ແລະ ເວລາໝົດຈະບໍ່ຍົກເລີກ `io.read` ທີ່ກຳລັງດຳເນີນຢູ່.
- ທັງການເຊື່ອມຕໍ່ແບບບໍ່ເຂົ້າລະຫັດ ແລະ kTLS ສາມາດຖືກປ່ຽນເປັນ `IdleState` ຜ່ານ `into_idle` ແລະ ຈັດໄວ້ໃນ `hio::idle::IdleTcpSet`; `from_idle` ຈະກູ້ຄືນການອ່ານຕໍ່ໄປ ແລະ ສົ່ງຄືນ `WouldBlock` ເມື່ອຍັງມີໄບຕ໌ຢູ່ໃນບ່ອນເກັບຂໍ້ມູນ. ການອ່ານແບບບໍ່ເຂົ້າລະຫັດຄັ້ງທຳອິດຈະຜ່ານ `recv_managed()`.
- `CancelHub` ສົ່ງ `CancelReq` ໄປຍັງຫົວໃຈຂອງຊັອບຊີນໂດຍໃຊ້ `pid % core_cnt`; `CancelRegistry` ຈະເກັບພຽງ MAC ຂະໜາດ 16 ໄບຕ໌ທີ່ມີກະແຈກ, ໃນຂະນະທີ່ `derive_cancel_secret` ຈະສ້າງກະແຈກໂດຍບໍ່ອາໄສສະຖານະຈາກ `pid`, ລຳດັບຄັ້ງຂອງການເຊື່ອມຕໍ່ ແລະ ເວີຊັນໂປຣໂຕຄອນ.
- `Shutdown` ຖືກປຸກໂດຍການສົ່ງສັນຍານປິດຜ່ານ `watch_shutdown_with` ແລະ `hio::chan`; `wait()` ບໍ່ໃຊ້ຊ່ວງເວລາ poll.
- ຄລາຍັນໄດ້ລວມເອົາເຫຼັກການເຊື່ອມຕໍ່ຂອງ `connect_tcp` (Happy Eyeballs v2) ແລະ `connect_uds` ໃຫ້ເປັນໜຶ່ງດຽວ; `PgReplClient` ສະໜອງການເຊື່ອມຕໍ່ສຳລັບການຈຳລອງຂໍ້ມູນອອກ.

## ວິທີໃຊ້

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// ກ້ອນສຽງທຸກ protocol frame ຫຼັງຈາກ startup packet.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // ເມື່ອບໍ່ມີຂໍ້ມູນລໍຖ້າອ່ານ, ຂຽນກັບທັນທີ ເພື່ອຟ້ອງການຢືນຢັນທີ່ຊ້າ.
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

ສຳລັບ runtime ຫຼາຍກໍາ, ກະລຸນາໃຊ້ `#[hio::main(core_cnt = 2, mode = "each")]`; ແຕ່ລະກໍາຈະດຳເນີນໂຫດຊົງ bind ທີ່ຄືກັນ ເພື່ອໃຊ້ address ຮ່ວມກັນ. ຕົວຢ່າງຄົບຖ້ວນ ຈະຢູ່ທີ່ `examples/echo.rs`.

## API

### ການຟັງ

- `Listener::bind_tcp`: bind TCP ຜ່ານ `bind_reused`; ຫຼາຍກໍາສາມາດ bind address ດຽວກັນໄດ້.
- `Listener::bind_uds`: bind Unix domain socket; `uds_path(port)` ສ້າງ path ເດີດຂອງ PostgreSQL.
- `Listener::accept`: ຮັບ connection ແລະດຳເນີນການ negotiate `SSLRequest`/TLS ໃຫ້ສຳເລັດຕາມຈຳເປັນ, ແລ້ວສົ່ງຄືນ `Incoming::Conn` ຫຼື `Incoming::Cancel`.
- `Listener::serve`: ຂບວຍແຕ່ລະ session ຕາມລຳດັບ; session ທີ່ເຮັດພ້ອມກັນ ທັງໝົດແຈກຈັງໄປຫາ `anydb_net::CoreServer`.
- `NetCfg`: ຕັ້ງໂຄງ frame channel, TLS, `TlsMode`, routing ຂອງການຍົກເລີກ, ເວລາລໍຖ້າເລີ່ມ ແລະ `TCP_NODELAY` (ເລີ່ມຕົ້ນເປັນເປີດ); `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` ຕັ້ງຄ່າກັບ `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT` ຕາມລັດຕັ້ງ, ເລີ່ມຕົ້ນລ້າງສາມລ້າງປິດ——ຖ້າ backend ບໍ່ສະໜັບສະໜູນ option ໜຶ່ງ, ຈະບັນທຶກ log debug ເທົ່ານັ້ນ ໂດຍບໍ່ຕັດການຍອມຮັບ connection; `effective_tls_mode` ລາຍງານ policy ທີ່ປະຕິບັດແທ້.
- Listener ບໍ່ຕັ້ງ `SO_RCVBUF`/`SO_SNDBUF`; buffer ອ່ານ ແລະ ຂຽນ ຍື່ນໃຫ້ kernel ເຮັດ auto-tune.

### ຊ່ວງການເຊື່ອມຕໍ່

- `Conn::read_startup`: ອ່ານ startup packet.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O ຂອງ frame ທີ່ມີແບບ.
- `PgStream::buffered_in`: ຈຳນວນ byte ຂໍ້ສະຫັງ ທີ່ buffer ແລ້ວ ແຕ່ຍັງບໍ່ໄດ້ຂບວຍ.
- `PgStream::pending_out`: ຈຳນວນ byte ກອງຕອບ ທີ່ລໍຖ້າ flush.
- `Conn::into_idle` / `Conn::from_idle`: ລອງເອົາ ແລະ ຕ້ານສ້າງສະຖານະ connection idle; ເມື່ອ buffer ຂຽນ ຫຼື ອ່ານ ຍັງມີຂໍ້ມູນເຫຼືອ, `PgStream::into_idle` ຈະຟັງຄືນ `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: ບໍ່ມີການເຊື່ມ, ປະກອບ ແລະ ບັງຄັບ TLS; `Require` ຍົກເລີກ startup ທີ່ບໍ່ມີການເຊື່ມ ແລະ ຍຶດເປັນ `28000`.
- `TlsSource::pem` / `der`: ແຫຼ່ງທີ່ມາຂອງໂລກ, ຮອງຮັບໄຟລ໌ PEM ຫຼື DER ທີ່ສ້າງຂຶ້ນໃນເວລາເຮັດວຽກ.
- `TlsAcceptorSlot::new` / `with_pool` ສ້າງ TLS acceptor ສຳລັບ core ນີ້, ໂດຍໃຊ້ buffer pool ທີ່ຮ່ວມກັນ.
- `TlsAcceptorSlot::reload` / `install` ນຳເຂົ້າໃໝ່ ຫຼື ແປ່ນໃສ່ certificate.
- `TlsAcceptorSlot::arm_reload` ແປ່ນໃສ່ແບບ hot ອັດຕະໂນມັດ ເມື່ອຮັບ SIGHUP.

### ການຍົກເລີກ ແລະ ການປິດ

- POD ຂະໜາດແນ່ນອນ ທີ່ລວມ pid, ລັຍະວັດ secret ແລະ buffer secret 256 ໄບັດ; `new` ກວດສອບ 4 ຫາ 256 ໄບັດ, `secret_slice` ຍືກັບ prefix ທີ່ແທ້ຈິງ.
- `CancelHub::new` ສ້າງ inbox ທີ່ບໍ່ໃຊ້ lock ສຳລັບ core ແຕ່ລະໜ່າຍ.
- `CancelHub::pid_for` / `owner_of` / `route` ຈັດໄວ້, ຊອກຫາ ແລະ ຈັດສັນ `CancelReq` ທັງໝົດ ຕາມ pid; `route_u32` ຮັບປະກັນຄວາມສອດຄ່ອງກັບການເອີ້ນເກົ່າທີ່ບໍ່ມີ secret.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)` ນິທິບຳລຸ session ຢູ່ core ນີ້ ໂດຍໃຊ້ການກວດສອບແບບ constant-time; ແຕ່ງຂ້າມຈະຮັກສາພຽງ MAC 16 ໄບັດ; `register_u32` ຮັບປະກັນຄວາມສອດຄ່ອງກັບການເອີ້ນເກົ່າ.
- `CancelRegistry::register_derived` / `derive_cancel_secret` ສ້າງ `CancelKey` ຈາກ `pid`, `conn_epoch` ແລະ ເວີຊັນ protocol ໂດຍບໍ່ຕ້ອງການ state; session ທີ່ວ່າງບໍ່ຈຳເປັນຕ້ອງຮັກສາ secret.
- `is_ktls_close_notify` ສະເໜີ `EIO` ຢູ່ແຕ່ງຂອງ kTLS record.
- `serve_cancel` ປະມວນຜົນຄວາມຕ້ອງການຍົກເລີກ ຢູ່ core ທີ່ session ຢູ່; ການກວດສອບທີ່ບໍ່ຜ່ານ ຈະບໍ່ເຮັດໃຫ້ `AbortToken` ເກີດຂຶ້ນ.
- ລວດລາບ latch ຂອງ SIGINT/SIGTERM ທີ່ຮ່ວມກັນ ແລະ ການສຳເຊີງການປິດ; `wait` ຂັນແຮງແບບ event-driven, `trigger` ເຮັດ trigger ໂດຍມື.

### ລູກຄ້າ

- `connect_tcp` Happy Eyeballs v2, ເລີ່ມຈາກການແກ້ hostname ເພື່ອຮັບຮອງ dual-stack ກ່ອນ, ແລ້ວຈຶ່ງສ້າງ connection ແບບ interleaved.
- `connect_uds` ເຊື່ອມຕໍ່ local socket.
- ຕັດສິນເລືອກເປັນສະເໝີຕາມ `Endpoint`.
- ເລີ່ມດ້ວຍ `replication=database`, ໃຊ້ SCRAM-SHA-256 ສຳລັບການຢືນຢັນ, TLS ໃນ user-space ທີ່ເລືອກໄດ້ (ບໍ່ລວມການດຶງ secret); `start_replication` ສົ່ງ `START_REPLICATION` ແລະ ຍອມຮັບຈົນເຖິງ `CopyBothResponse`, ຈາກນັ້ນສັ່ງສະເໜີ `XLogData`, `PrimaryKeepalive` ແລະ `StandbyStatusUpdate`; `stream_mut` ໃຫ້ອະນຸຍາດ command replication ອື່ນໃຊ້ frame channel ດຽວກັນ.

## ຂໍ້ເດັ່ນຂອງການອອກແບບ

Buffer ສຳລັບການອ່ານຖືກເອົາໃຊ້ຈາກ `BufPool`: block ຕົ້ນຕໍແມ່ນ 4 KiB, ຖ້າ frame ມາພາຍໃນການອ່ານໜຶ່ງສອງຄັ້ງ ຈະຖືກເອົາໃຊ້ໂດຍກົງ ບໍ່ຕ້ອງ copy ແຕ່ລະ frame. Frame ທີ່ເກີນຈຳກັດ pool 64 KiB ຈະກັບຄືນໄປໃຊ້ heap buffer, ຄວາມາດແຕ່ງສະໝ່ຽວຖືກເພີ່ມຂຶ້ນເປັນສອງເທົ່າຕາມຂະໜາດປັດຈຸບັນ, ຄວາມສັບສົນການອ່ານແບບ amortized ແມ່ນ O(n); ຫຼັງຈາກໃຊ້ໝົດ, buffer ທີ່ເກີນ 4 read block ຈະຖືກປົດປ່ອຍ. Write buffer ຖືກກັບຄືນທັນທີຫຼັງ flush, ການເຊື່ອມຕໍ່ທີ່ວ່າງຈະບໍ່ຮັກສາ user-space buffer ໃດໄວ້.

ການຂຽນຖືກຈັດລວມເປັນ batch ຕາມ frame. ຖ້າ batch ເກີນຄວາມາດແຕ່ງຂອງ segment ທຳອິດ, ຈະສ້າງ segment ທີສອງ ແທນທີ່ຈະ copy segment ທຳອິດທັງໝົດໄປໃສ່ buffer ທີ່ໃຫຍ່ກວ່າ; ການ flush ຈະນຳສອງ segment ໄປໃຫ້ `writev` ເອກະພາບໜຶ່ງ ຜ່ານ `hio_buf::IoPair`, ດັ່ງນັ້ນ response ແບບ pipeline ມັກຈະຕ້ອງໃຊ້ system call ແຄ້ມໜຶ່ງຄັ້ງ.

TLS configuration ຖືກຮັກສາໂດຍ rustls ຜ່ານ `Arc` — ນີ້ແມ່ນຂີດຈຳກັດຮ່ວມພຽງຮຸ່ງດຽວໃນ crate ນີ້; ຫຼັງຈາກສ້າງ connection ແລ້ວ, ແຕ່ລະ core ຈະຮັກສາພຽງ `Rc<TlsAcceptor>` ແລະ `Rc<BufPool>`.

ຄວາມຕ້ອງການຍົກເລີກອາດເກີດຂຶ້ນຢູ່ core ໃດກໍໄດ້; `CancelHub` ທາງເລືອກ inbox ໂດຍພຽງ pid ແທ້ ບໍ່ນຳ lock ເຂົ້າມາໃຊ້. ຕາມ core ຈະກວດສອບ MAC 16 ໄບັດ ຫຼື secret ທີ່ສ້າງໄດ້ ຜ່ານການປຽບທຽບແບບ constant-time, ແລະ ສະເພາະຫຼັງຈາກກວດສອບຜ່ານແລ້ວ ຈຶ່ງຈະໃຫ້ `AbortSource` ຂອງ core ໃນປະຈຸບັນແຈ້ງຕາມ session.

TLS ຈິງໃຊ້ `MSG_PEEK` ເພື່ອກວດໂຕອັກສອນດຽວ ໂດຍບໍ່ບໍລິໂພກ receive queue; handshake, ການຢືນຢັນ ແລະ replication frame ທັງໝົດ ຈະໃຊ້ `PgStream` ແລະ buffer pool ຂອງແຕ່ລະ core ດຽວກັນ.
