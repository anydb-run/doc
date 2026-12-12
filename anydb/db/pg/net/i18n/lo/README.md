# anydb_pg_net

ຊັ້ນການເຂົ້າເຖິງເຄືອຂ່າຍຂອງ anydb: ແຕ່ລະ core ວຽກງານຂອງ hio ຈະຕິດຕາມ TCP ແລະ Unix domain socket ໂດຍອິດສະຫຼະ, ດຳເນີນການເຈລະຈາເລີ່ມຕົ້ນຂອງ PostgreSQL ແລະ ອັບເກຣດ TLS, ພ້ອມທັງສະໜອງການໄຫຼຂໍ້ມູນແບບແບ່ງຊ່ອງທີ່ນຳໃຊ້ຊ້ຳໄດ້, ການສົ່ງຕໍ່ການຍົກເລີກຂ້າມ core ແລະ ການປິດລະບົບຢ່າງສະຫງົບ.

ເວລາເຮັດວຽກແບບ single-core ທີ່ອີງໃສ່ [hio](https://atomgit.com/net3/hio), ທາງເດີນທີ່ເຮັດວຽກໜັກຈະບໍ່ແບ່ງປັນສະຖານະຂ້າມ thread. ການປິດລະບົບຖືກຂັບເຄື່ອນໂດຍ signal watch ແລະ ການສົ່ງຂໍ້ຄວາມປິດແບບ broadcast ທີ່ບໍ່ມີ buffer, ໂດຍບໍ່ມີການ poll ເປັນໄລຍະ.

## ຄຸນສົມບັດ

- ແຕ່ລະ core ໃຊ້ `bind_reused` ເພື່ອຕິດຕາມ TCP address ໜຶ່ງດຽວກັນ, ໂດຍ kernel ຈະຈັດສັນການເຊື່ອມຕໍ່ໄປຍັງຄູ່ຂອງແຕ່ລະ core; ເຄື່ອງມືດຽວກັນນີ້ຍັງຮອງຮັບ local socket ໃນຮູບແບບ `/tmp/.s.PGSQL.<port>`.
- ປາກເປີດເລີ່ມຕົ້ນຮັບຮອງໃນທຸກໆ subversion ຂອງ main version 3; ສຳລັບ subversion ທີ່ສູງກວ່າ 3.2, ຈະສົ່ງໃຫ້ server ກັບໄປໃຊ້ເວີຊັນເກົ່າ ແລະ ສົ່ງ `NegotiateProtocolVersion`, ຊັ້ນການສົ່ງຂໍ້ມູນຈະບໍ່ປະຕິເສດກ່ອນ.
- `SSLRequest` ຈະຖືກອັບເກຣດໃສ່ທີ່ເປັນ [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), ໂດຍການເຊື່ອມຕໍ່ຈະແບ່ງປັນ buffer pool `NetCore::shared_pool()` ຂອງ core ນີ້.
- ເມື່ອໄບຕ໌ທຳອິດເປັນ `0x16`, ຈະປະມວນຜົນເປັນ TLS ໂດຍກົງ (`sslnegotiation=direct`): ເລີ່ມຈາກການ peek ເພື່ອກວດສອບ, ໄບຕ໌ຈະຖືກເກັບໄວ້ໃນ receive queue ຂອງ kernel, ແລະ ຊັ້ນ TLS ຈະອ່ານ ClientHello ໂດຍກົງ, ບໍ່ຈຳເປັນຕ້ອງຕໍ່ເພີ່ມ prefix ຫຼື ລໍຖ້າ `SSLRequest`.
- ເມື່ອເປີດໃຊ້ຄຸນສົມບັດ `tls` ຂອງ `hio`, ຈະໃຊ້ kTLS: ຫຼັງຈາກ handshake ສຳເລັດ, ກະແສ key ຂອງການໂອນຂໍ້ມູນຈະຖືກສົ່ງໃຫ້ kernel, ສະຖານະ TLS ໃນ user space ຈະຖືກ reset ເປັນສູນ; `-EIO` (ກົງກັບ `close_notify` ຈາກ side ກົງກັນຂ້າມ) ທີ່ kernel ລາຍງານຢູ່ຂອບເຂດຂອງ record ຈະຖືກປັບໃຫ້ເປັນ EOF ປົກກະຕິ.
- `NetCfg::tls_mode` ສະໜອງ `Disabled`, `Allow`, `Require`: ເມື່ອບໍ່ໄດ້ກຳນົດ certificate, `Allow` ຈະຫຼຸດລົງເປັນ `Disabled`, ເຮັດໃຫ້ສາມາດເລີ່ມລະບົບໂດຍບໍ່ມີ certificate ໄດ້; `Require` ຈະສົ່ງ SQLSTATE `28000` ກັບຄືນສຳລັບ `StartupMessage` ແບບ plaintext.
- TLS certificate ສາມາດປ່ຽນແປງແບບ hot-swap ໂດຍ single-core ຜ່ານ `TlsAcceptorSlot`, ເມື່ອໄດ້ຮັບ SIGHUP ຈະກະຕຸ້ນໃຫ້ອ່ານໄຟລ໌ຄືນໃໝ່, ແຕ່ handshake ທີ່ກຳລັງດຳເນີນຢູ່ຈະຍັງຄົງໃຊ້ certificate ເກົ່າຕໍ່ໄປ.
- `PgStream` ຈະເຊົ່າ block ໃຫຍ່ 4 KiB ຈາກ buffer pool ກໍຕໍ່ເມື່ອອ່ານຄັ້ງທຳອິດເທົ່ານັ້ນ, ສຳລັບ frame ປົກກະຕິຈະບໍ່ມີການກັອບປີ; ເມື່ອ idle ຈະບໍ່ຖື buffer ສຳລັບການອ່ານ/ຂຽນ, ການລໍຖ້າ idle ຈະປົກຄຸມພຽງ `AsyncReadable::readable()` ເທົ່ານັ້ນ, ແລະ ເມື່ອ timeout ຈະບໍ່ຍົກເລີກ `io.read` ທີ່ກຳລັງດຳເນີນຢູ່.
- ການເຊື່ອມຕໍ່ແບບ plaintext ແລະ kTLS ສາມາດຖືກດຶງອອກຈາກສະຖານະເຮັດວຽກໄປເປັນ `IdleState` ດ້ວຍ `into_idle`, ແລະ park ເຂົ້າໄປໃນ `hio::idle::IdleTcpSet`; `from_idle` ຈະຟື້ນຟູການອ່ານຕໍ່ໄປ, ແລະ ຖ້າຍັງມີໄບຕ໌ໃນ buffer ຈະສົ່ງຄືນ `WouldBlock`. ການອ່ານຄັ້ງທຳອິດຂອງ plaintext ຈະໃຊ້ `recv_managed()`.
- `CancelHub` ສົ່ງຕໍ່ `CancelReq` ໄປຍັງ core ທີ່ຢູ່ໃນ session ດ້ວຍ `pid % core_cnt`; `CancelRegistry` ຈະເກັບໄວ້ພຽງ keyed MAC ໃຫຍ່ 16 ໄບຕ໌, ແລະ `derive_cancel_secret` ສາມາດສ້າງ key ແບບ stateless ອີງໃສ່ `pid`, generation ຂອງການເຊື່ອມຕໍ່ ແລະ ເວີຊັນຂອງ protocol.
- `Shutdown` ຖືກປຸກໂດຍ `watch_shutdown_with` ແລະ ການສົ່ງຂໍ້ຄວາມປິດຂອງ `hio::chan`, ໂດຍ `wait()` ຈະບໍ່ກຳນົດໄລຍະການ poll.
- ການເຊື່ອມຕໍ່ຂອງ client ຈະໃຊ້ `connect_tcp` (Happy Eyeballs v2) ແລະ `connect_uds` ເປັນເວລາໜຶ່ງ; `PgReplClient` ສະໜອງການເຊື່ອມຕໍ່ logical replication ແບບ outgoing.

## ການນຳໃຊ້

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// ສະທ້ອນ frame ຂອງ protocol ແຕ່ລະ frame ຫຼັງຈາກປາກເປີດເລີ່ມຕົ້ນ.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // ເມື່ອບໍ່ມີຄຳຮ້ອງຂໍທີ່ລໍຖ້າອ່ານ, ຈະຂຽນກັບທັນທີເພື່ອຫຼີກລ່ຽງການລ່າຊ້າຂອງ ACK.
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

ໃນເວລາເຮັດວຽກແບບ multi-core, ໃຊ້ `#[hio::main(core_cnt = 2, mode = "each")]`, ແຕ່ລະ core ສາມາດດຳເນີນການ bind ແບບດຽວກັນ ເພື່ອແບ່ງປັນ address ໄດ້. ຕົວຢ່າງຄົບຖ້ວນເບິ່ງໄດ້ທີ່ `examples/echo.rs`.

## ອິນເຕີເຟດ

### ການຕິດຕາມ

- `Listener::bind_tcp`: ການ bind TCP ດ້ວຍ `bind_reused`, ເຮັດໃຫ້ຫຼາຍ core ສາມາດ bind ໃສ່ address ໜຶ່ງດຽວກັນໄດ້.
- `Listener::bind_uds`: ການ bind Unix domain socket; `uds_path(port)` ຈະສະໜອງ path ປົກກະຕິຂອງ PostgreSQL.
- `Listener::accept`: ຮັບການເຊື່ອມຕໍ່ ແລະ ດຳເນີນການເຈລະຈາ `SSLRequest`/TLS ເມື່ອຈຳເປັນ, ສົ່ງຄືນ `Incoming::Conn` ຫຼື `Incoming::Cancel`.
- `Listener::serve`: ປະມວນຜົນແຕ່ລະ session ໂດຍກົງ; ສຳລັບ session ທີ່ເກີດຂຶ້ນພ້ອມກັນຈະຖືກສົ່ງໄປໃຫ້ `anydb_net::CoreServer` ຈັດສັນ.
- `NetCfg`: ກຳນົດ frame channel, TLS, `TlsMode`, ການສົ່ງຕໍ່ການຍົກເລີກ, ເວລາໝັ້ນໃຈເລີ່ມຕົ້ນ ແລະ `TCP_NODELAY` (ເປີດໂດຍ default); `tcp_defer_accept`, `keep_alive` ແລະ `tcp_user_timeout` ຈະແປງເປັນ `TCP_DEFER_ACCEPT`, `TCP_KEEP*` ແລະ `TCP_USER_TIMEOUT` ຕາມລຳດັບ, ໂດຍ default ຈະປິດ, ແລະ ຖ້າ backend ບໍ່ຮອງຮັບ option ດັ່ງກ່າວ ຈະພຽງແຕ່ບັນທຶກ debug log ໂດຍບໍ່ຂັດຂວາງການຮັບ; `effective_tls_mode` ຈະສະແດງນະໂຍບາຍທີ່ຈະນຳໃຊ້ແທ້ຈິງ.
- ການຕິດຕາມຈະບໍ່ກຳນົດ `SO_RCVBUF`/`SO_SNDBUF`, ໂດຍຈະປະໜ້ອຍ buffer ຮັບ/ສົ່ງໃຫ້ kernel ປັບຄ່າໂດຍອັດຕະໂນມັດ.

### Session

- `Conn::read_startup`: ອ່ານປາກເປີດເລີ່ມຕົ້ນ.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: ການອ່ານ/ຂຽນ frame ແບບມີ type.
- `PgStream::buffered_in`: ຈຳນວນໄບຕ໌ຂອງຄຳຮ້ອງຂໍທີ່ຖືກ buffer ແຕ່ຍັງບໍ່ໄດ້ຖືກນຳໃຊ້.
- `PgStream::pending_out`: ຈຳນວນໄບຕ໌ຂອງ response ທີ່ລໍຖ້າການ flush.
- `Conn::into_idle` / `Conn::from_idle`: ການດຶງອອກຈາກສະຖານະເຮັດວຽກ ແລະ ຟື້ນຟູການເຊື່ອມຕໍ່ idle; `PgStream::into_idle` ຈະສົ່ງຄືນ `Error::IdleWouldBlock` ຖ້າຍັງມີ buffer ສຳລັບການອ່ານ/ຂຽນ.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: plaintext, ແບບປະສົມ ແລະ TLS ແບບບັງຄັບ; `Require` ຈະປະຕິເສດການເລີ່ມຕົ້ນແບບ plaintext ແລະ ແປງເປັນ `28000`.
- `TlsSource::pem` / `der`：ແຫຼ່ງຂອງຜູ້ປັບໃຈ, ຮອງຮັບໄຟລ໌ PEM ຫຼື DER ທີ່ສ້າງຂຶ້ນໃນເວລາເຮັດວຽກ.
- `TlsAcceptorSlot::new` / `with_pool`：ສ້າງ acceptor ສຳລັບ core ນີ້, ແບ່ງປັນ pool ບຸບເບີ.
- `TlsAcceptorSlot::reload` / `install`：ອ່ານຜູ້ປັບໃຈຄືນໃໝ່ ຫຼື ແທນທີ່.
- `TlsAcceptorSlot::arm_reload`：ແລກປ່ຽນຮ້ອນໂດຍອັດຕະໂນມັດເມື່ອໄດ້ຮັບ SIGHUP.

### ການຍົກເລີກ ແລະ ການຕັດການປະຕິບັດງານ

- `CancelReq`：POD ຂະໜາດຄົງ, ບັນຈຸ pid, ຄວາມຍາວຂອງ key ແລະ ບຸບເບີ key 256 ໄບ; `new` ກວດສອບ 4 ຫາ 256 ໄບ, `secret_slice` ເອົາສ່ວນທ້ອງຕົ້ນທີ່ຖືກຕ້ອງ.
- `CancelHub::new`：ສ້າງຫ້ອງຮັບຂໍ້ຄວາມແບບບໍ່ໃຊ້ lock ສຳລັບແຕ່ລະ core.
- `CancelHub::pid_for` / `owner_of` / `route`：ຈັດສັນ, ຊອກຫາ ແລະ ສົ່ງຕໍ່ `CancelReq` ເຕັມຕົວຕາມ pid; `route_u32` ສອດຄ່ອງກັບການເອີ້ນແບບເກົ່າທີ່ບໍ່ມີ key.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：ການລົງທະບຽນ session ຂອງ core ນີ້ ແລະ ການກວດສອບໂດຍໃຊ້ເວລາຄົງ, ເອັນທຣີຊ່າງເກັບ MAC 16 ໄບພໍ; `register_u32` ສອດຄ່ອງກັບການເອີ້ນແບບເກົ່າ.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：ສ້າງ `CancelKey` ແບບບໍ່ເກັບສະຖານະຕາມ `pid`, `conn_epoch` ແລະ ເວີຊັນໂປຣໂຕຄອລ, session ທີ່ບໍ່ໄດ້ໃຊ້ງານບໍ່ຈຳເປັນຕ້ອງເກັບ key.
- `is_ktls_close_notify`：ລະບຸ `EIO` ທີ່ຢູ່ຂອບເຂດຂອງບັນທຶກ kTLS.
- `serve_cancel`：ຮັບມືກັບຄຳຮ້ອງຂໍຍົກເລີກໃນ core ທີ່ session ຢູ່, ການກວດສອບລົ້ມເຫຼວຈະບໍ່ກະຕຸ້ນ `AbortToken`.
- `Shutdown`：ຄັດລອກລັອກ SIGINT/SIGTERM ທີ່ແບ່ງປັນກັນ ແລະ ການໂຄສະນາປິດລະບົບ, `wait` ລໍຖ້າໂດຍອີງໃສ່ເຫດການ, `trigger` ກະຕຸ້ນດ້ວຍຕົນເອງ.

### ລູກຄ້າ

- `connect_tcp`：Happy Eyeballs v2, ປ່ຽນຊື່ໃຫ້ແກ່ DNS ທັງ IPv4 ແລະ IPv6 ກ່ອນແລ້ວຈຶ່ງແຂ່ງກັນແບບສະຫຼັບກັນ.
- `connect_uds`：ເຊື່ອມຕໍ່ UNIX domain socket ໃນເຄື່ອງ.
- `dial`：ເລືອກໂດຍສະໜິດຕາມ `Endpoint`.
- `ReplCfg`、`PgReplClient`：ເລີ່ມດ້ວຍ `replication=database`, ຢັ້ງຢືນດ້ວຍ SCRAM-SHA-256, ສາມາດເລືອກໃຊ້ TLS ຢູ່ຝັ່ງຜູ້ໃຊ້ໄດ້ (ບໍ່ເປີດໃຊ້ການດຶງກະລຸນາ), `start_replication` ສົ່ງ `START_REPLICATION` ແລະ ຮັບຂໍ້ຄວາມຈົນຮອດ `CopyBothResponse`, ຈາກນັ້ນຈຶ່ງສົ່ງ-ຮັບ `XLogData`, `PrimaryKeepalive` ແລະ `StandbyStatusUpdate`; `stream_mut` ໃຫ້ຄຳສັ່ງຮັບຜົນຂໍ້ມູນອື່ນໆນຳໃຊ້ຊ່ອງ frame ດຽວກັນ.

## ຈຸດສຳຄັນຂອງການອອກແບບ

ບຟເຟີອ່ານແມ່ນເຊົ່າຈາກ `BufPool`: ກ້ອນທຳອິດມີຂະໜາດຄົງ 4 KiB, ເມື່ອ frame ໜຶ່ງມາຮອດພາຍໃນການອ່ານ 1-2 ຄັ້ງກໍຈະຍືມໃຊ້ໂດຍກົງ, ບໍ່ເກີດການກັອບປີລະ frame. Frame ທີ່ເກີນຂອບເຂດສູງສຸດ 64 KiB ຂອງ pool ຈະກັບໄປໃຊ້ heap buffer, ຄວາມຈຸຈະເພີ່ມເປັນສອງເທົ່າຕາມຂະໜາດປັດຈຸບັນ, ການອ່ານມີຄ່າໃຊ້ຈ່າຍ amortized O(n); ຫຼັງຈາກໃຊ້ງານແລ້ວເຕັມທີ່, ບຟເຟີທີ່ມີຫຼາຍກວ່າ 4 ກ້ອນອ່ານຈະຖືກປ່ອຍຄືນ, ບຟເຟີຂຽນຈະຖືກຄືນທັນີຫຼັງ flush, ການເຊື່ອມຕໍ່ທີ່ບໍ່ໄດ້ໃຊ້ງານຈະບໍ່ກິນບຟເຟີຝັ່ງຜູ້ໃຊ້.

ຝັ່ງຂຽນຈະສະສົມເປັນກຸ່ມຕາມ frame. ເມື່ອກຸ່ມມີຂະໜາດເກີນກ້ອນທຳອິດຈະເປີດກ້ອນທີສອງ, ບໍ່ມີການກັອບປີກ້ອນທຳອິດທັງໝົດໄປຍັງ buffer ທີ່ໃຫຍ່ກວ່າ; ເມື່ອ flush ຈະໃຊ້ `hio_buf::IoPair` ສົ່ງທັງສອງກ້ອນໃຫ້ `writev` ໜຶ່ງຄັ້ງ, ການຕອບກັບແບບ pipeline ໂດຍທົ່ວໄປຈະເກີດ system call ພຽງຄັ້ງດຽວ.

ການຕັ້ງຄ່າ TLS ຖືກຖືໄວ້ດ້ວຍ `Arc` ຈາກ rustls, ເຊິ່ງເປັນຂອບເຂດການແບ່ງປັນດຽວຂອງ crate ນີ້; ຫຼັງຈາກສ້າງການເຊື່ອມຕໍ່ແລ້ວ, ແຕ່ລະ core ຈະເກັບໄວ້ພຽງ `Rc<TlsAcceptor>` ແລະ `Rc<BufPool>`.

ຄຳຮ້ອງຂໍຍົກເລີກອາດຈະໄປຮອດ core ໃດກໍໄດ້, `CancelHub` ເລືອກຫ້ອງຮັບຂໍ້ຄວາມຕາມ pid ເທົ່ານັ້ນ ໂດຍບໍ່ໃຊ້ lock; core ເປົ້າໝາຍຈະກວດສອບ MAC 16 ໄບ ຫຼື key ທີ່ສ້າງຂຶ້ນດ້ວຍການປຽບທຽບໂດຍໃຊ້ເວລາຄົງ, ຫຼັງຈາກຜ່ານແລ້ວຈຶ່ງໃຫ້ `AbortSource` ຂອງ core ນັ້ນແຈ້ງໃຫ້ session ຮູ້.

TLS ໂດຍກົງໃຊ້ `MSG_PEEK` ເພື່ອກວດສອບພຽງໄບດຽວ, ບໍ່ກິນຊັບພະຍາກອນໃນ queue ຮັບ; ການຈັບມື, ການຢັ້ງຢືນ ແລະ frame ຮັບຜົນຂໍ້ມູນຕ່າງກໍໃຊ້ `PgStream` ຊຸດດຽວກັນ ແລະ pool ບຸບເບີຕາມ core.
