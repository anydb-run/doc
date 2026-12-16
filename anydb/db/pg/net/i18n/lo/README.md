# anydb_pg_net

ຊັ້ນການເຂົ້າເຖິງເຄືອຂ່າຍຂອງ anydb: ແຕ່ລະ core ຂອງ hio worker ຈະຟັງຢູ່ເທິງ TCP ແລະ Unix domain sockets ຢ່າງເປັນເອກະລາດ, ດຳເນີນການເຈລະຈາການເລີ່ມຕົ້ນ PostgreSQL ແລະການອັບເກຣດ TLS ໃຫ້ສຳເລັດ, ພ້ອມທັງສະໜອງ framed streams ທີ່ນຳໃຊ້ຊ້ຳໄດ້, ການສົ່ງຕໍ່ການຍົກເລີກຂ້າມ core ແລະການປິດຢ່າງເປັນລະບຽບ.

ຮັນໄທມ໌ແບບ single-core ທີ່ອີງໃສ່ [hio](https://atomgit.com/net3/hio); ສ່ວນ hot path ບໍ່ແບ່ງປັນ state ລະຫວ່າງ thread. ການປິດຖືກຂັບເຄື່ອນໂດຍ signal watches ແລະການ broadcast ຕິດປິດໂດຍບໍ່ໃຊ້ buffer—ບໍ່ມີການ polling ເປັນໄລຍະ.

## ຄຸນສົມບັດ

- ແຕ່ລະ core ຈະຟັງຢູ່ເທິງ TCP address ໜຶ່ງດຽວກັນຜ່ານ `bind_reused`; kernel ຈະແຈກຈ່າຍການເຊື່ອມຕໍ່ໄປຍັງຄิวຂອງແຕ່ລະ core. ເຄື່ອງມືດຽວກັນນີ້ຍັງຮອງຮັບ local sockets ໃນຮູບ `/tmp/.s.PGSQL.<port>` ອີກດ້ວຍ.
- startup packet ຮັບເອົາ minor version ໃດກໍໄດ້ຂອງ major version 3; ສ່ວນ minor version ທີ່ສູງກວ່າ 3.2 ຈະຖືກສົ່ງຕໍ່ໄປໃຫ້ server ເພື່ອ fallback, ເຊິ່ງຈະສົ່ງ `NegotiateProtocolVersion` ກັບມາ. ຊັ້ນການຂົນສົ່ງບໍ່ປະຕິເສດແຕ່ເລີ່ມຕົ້ນ.
- `SSLRequest` ຈະອັບເກຣດໃນທີ່ໄປເປັນ [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); ການເຊື່ອມຕໍ່ຈະແບ່ງປັນ buffer pool `NetCore::shared_pool()` ຂອງແຕ່ລະ core.
- ເມື່ອໄບຕ໌ທຳອິດແມ່ນ `0x16`, TLS ໂດຍກົງ (`sslnegotiation=direct`) ຈະຖືກໃຊ້ງານ: ໃຫ້ peek ກ່ອນເພື່ອໃຫ້ໄບຕ໌ຍັງຄົງຢູ່ໃນ receive queue ຂອງ kernel; ຊັ້ນ TLS ຈະອ່ານ ClientHello ໂດຍກົງໂດຍບໍ່ຕ້ອງຕໍ່ prefix ຫຼືລໍຖ້າ `SSLRequest`.
- ເມື່ອເປີດໃຊ້ຄຸນສົມບັດ `tls` ຂອງ `hio`, ການສື່ສານຈະຜ່ານ kTLS: ເມື່ອ handshake ສຳເລັດ, ກະແຈສຳລັບການສື່ສານຈະຖືກສົ່ງຕໍ່ໃຫ້ kernel ແລະ TLS state ໃນ user-space ຈະຖືກລຶບເປັນສູນ; `-EIO` ທີ່ kernel ລາຍງານຢູ່ boundary ຂອງ record (peer `close_notify`) ຈະຖືກປັບໃຫ້ເປັນ EOF ທີ່ສະອາດ.
- `NetCfg::tls_mode` ມີຕົວເລືອກ `Disabled`, `Allow` ແລະ `Require`: ເມື່ອບໍ່ໄດ້ກຳນົດ certificate ໃດໆ, `Allow` ຈະຫຼຸດລົງເປັນ `Disabled` ເພື່ອໃຫ້ສາມາດເລີ່ມຕົ້ນໂດຍບໍ່ມີ certificate ໄດ້; `Require` ຈະສົ່ງຄືນ SQLSTATE `28000` ສຳລັບ `StartupMessage` ແບບ plaintext.
- TLS certificates ສາມາດແລກປ່ຽນແບບ hot-swap ໄດ້ໃນແຕ່ລະ core ຜ່ານ `TlsAcceptorSlot`; SIGHUP ຈະກະຕຸ້ນໃຫ້ອ່ານໄຟລ໌ຄືນໃໝ່ ໃນຂະນະທີ່ handshake ທີ່ກຳລັງດຳເນີນຢູ່ຍັງຄົງໃຊ້ certificate ເກົ່າຕໍ່ໄປ.
- `PgStream` ຈະຢືມ block ຂະໜາດ 4 KiB ຈາກ buffer pool ພຽງເທື່ອທຳອິດທີ່ອ່ານ; ເຟຣມທົ່ວໄປຈະບໍ່ຖືກກັອບປີ. ເມື່ອ idle ຈະບໍ່ມີການຖື buffer ສຳລັບອ່ານ/ຂຽນໄວ້; ການລໍຖ້າ idle ຈະຫໍ່ພຽງ `AsyncReadable::readable()` ເທົ່ານັ້ນ ແລະ timeout ຈະບໍ່ຍົກເລີກ `io.read` ທີ່ກຳລັງດຳເນີນຢູ່.
- ທັງການເຊື່ອມຕໍ່ແບບ plaintext ແລະ kTLS ສາມາດ dehydrate ໄປເປັນ `IdleState` ຜ່ານ `into_idle` ແລະຈອດໄວ້ໃນ `hio::idle::IdleTcpSet`; `from_idle` ຈະກຳນົດໃຫ້ການອ່ານຄັ້ງຕໍ່ໄປດຳເນີນຕໍ່ ແລະສົ່ງຄືນ `WouldBlock` ເມື່ອຍັງມີໄບຕ໌ທີ່ buffer ໄວ້. ການອ່ານ plaintext ຄັ້ງທຳອິດຈະຜ່ານ `recv_managed()`.
- `CancelHub` ແຈກຈ່າຍ `CancelReq` ໄປຫາສ່ວນຫຼັກຂອງ session ໂດຍໃຊ້ `pid % core_cnt`; `CancelRegistry` ເກັບໄວ້ພຽງ MAC ທີ່ມີ key ຂະໜາດ 16 ໄບ, ແລະ `derive_cancel_secret` ສ້າງ key ໂດຍອິດເອກະສຽງ state ຈາກ `pid`, ການຜະລິດ connection, ແລະ protocol version.
- `Shutdown` ຖືກກະຕຸ້ນໂດຍ `watch_shutdown_with` ແລະການ broadcast ເມື່ອ `hio::chan` ຖືກປິດ; `wait()` ບໍ່ໃຊ້ໄລຍະເວລາ polling.
- Client ລວມການເຊື່ອມຕໍ່ຂອງ `connect_tcp` (Happy Eyeballs v2) ແລະ `connect_uds` ເຂົ້າໃນຮູບແບບດຽວກັນ; `PgReplClient` ສະໜອງ connection ສຳລັບ logical replication ທີ່ອອກໄປຂ້າງນອກ.

## ການນຳໃຊ້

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
    // ຂຽນກັບທັນທີເມື່ອບໍ່ມີການອ່ານທີ່ຄ້າງຢູ່, ເພື່ອຫຼີກລ່ຽງ ACK ທີ່ຊັກຊ້າ.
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

ສຳລັບ runtime ທີ່ມີຫຼາຍ core, ໃຊ້ `#[hio::main(core_cnt = 2, mode = "each")]`; ແຕ່ລະ core ຈະເຮັດວຽກ logic ການ bind ເຊັ່ນດຽວກັນເພື່ອແບ່ງປັນ address ດຽວກັນ. ເບິ່ງ `examples/echo.rs` ສຳລັບຕົວຢ່າງຄົບຖ້ວນ.

## API

### ການຟັງ

- `Listener::bind_tcp`: ບິນ TCP ໂດຍໃຊ້ `bind_reused`; ຫຼາຍ core ສາມາດບິນ address ດຽວກັນໄດ້.
- `Listener::bind_uds`: ບິນ Unix domain socket; `uds_path(port)` ຈະໃຫ້ path ເລີ່ມຕົ້ນຂອງ PostgreSQL.
- `Listener::accept`: ຮັບ connection ແລະດຳເນີນການ negotiate `SSLRequest`/TLS ໃຫ້ສຳເລັດຕາມຈຳເປັນ, ແລ້ວສົ່ງຄືນ `Incoming::Conn` ຫຼື `Incoming::Cancel`.
- `Listener::serve`: ຈັດການແຕ່ລະ session ໃນທາງ inline; session ທີ່ເກີດຂຶ້ນພ້ອມກັນຈະຖືກຈັດສົ່ງໄປຫາ `anydb_net::CoreServer` ເປັນເອກະພາບ.
- `NetCfg`: ກຳນົດຄ່າສຳລັບ frame channels, TLS, `TlsMode`, ການແຈກຈ່າຍ cancel, ເວລາ timeout ຂອງ startup, ແລະ `TCP_NODELAY` (ເປີດໃຊ້ໂດຍ default); `tcp_defer_accept`, `keep_alive`, ແລະ `tcp_user_timeout` ແມ່ນແປງເປັນ `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, ແລະ `TCP_USER_TIMEOUT` ຕາມລຳດັບ, ໂດຍທັງໝົດຖືກປິດໂດຍ default—ຖ້າ backend ບໍ່ຮອງຮັບ option ໃດໜຶ່ງ, ຈະມີການບັນທຶກ debug log ໂດຍບໍ່ຂັດຂວາງການຮັບ connection; `effective_tls_mode` ຈະລາຍງານນະໂຍບາຍທີ່ຖືກບັງຄັບໃຊ້ແທ້ຈິງ.
- ຜູ້ຮັບສັນຍານບໍ່ໄດ້ກຳນົດ `SO_RCVBUF`/`SO_SNDBUF`; ບັບເຟີຮັບ ແລະ ສົ່ງຈະຖືກປະໄວ້ໃຫ້ໄຄເອີນຈັດການໂດຍອັດຕະໂນມັດ.

### ຊ່ວງການເຊື່ອມຕໍ່

- `Conn::read_startup`: ອ່ານແພັກເກັດເລີ່ມຕົ້ນ.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: ການຮັບສົ່ງເຟຣມແບບມີປະເພດ.
- `PgStream::buffered_in`: ຈຳນວນໄບຕ໌ຂໍ້ມູນຮ້ອງຂໍທີ່ຖືກບັບເຟີໄວ້ແຕ່ຍັງບໍ່ທັນຖືກນຳໃຊ້.
- `PgStream::pending_out`: ຈຳນວນໄບຕ໌ຂໍ້ມູນຕອບກັບທີ່ລໍຖ້າການຟລັດ.
- `Conn::into_idle` / `Conn::from_idle`: ການຫຼຸດສະພາບ ແລະ ການຟື້ນຟູການເຊື່ອມຕໍ່ທີ່ບໍ່ໄດ້ໃຊ້ງານ; `PgStream::into_idle` ຈະສົ່ງຄືນ `Error::IdleWouldBlock` ເມື່ອຍັງມີບັບເຟີສົ່ງ ຫຼື ຮັບຄ້າງຢູ່.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: ຂໍ້ມູນທົ່ວໄປ, ແບບປະສົມ ແລະ TLS ແບບບັງຄັບ; `Require` ຈະປະຕິເສດການເລີ່ມຕົ້ນແບບຂໍ້ມູນທົ່ວໄປ ແລະ ຈັບຄູ່ກັບ `28000`.
- `TlsSource::pem` / `der`: ແຫຼ່ງທີ່ມາຂອງໂລກ, ຮອງຮັບໄຟລ໌ PEM ຫຼື DER ທີ່ສ້າງຂຶ້ນໃນເວລາເຮັດວຽກ.
- `TlsAcceptorSlot::new` / `with_pool`: ສ້າງຕົວຮັບສຳລັບຄອນນີ້, ໂດຍແບ່ງປັນຊຸດບັບເຟີ.
- `TlsAcceptorSlot::reload` / `install`: ໂຫຼດໂລກຄືນໃໝ່ ຫຼື ແທນທີ່.
- `TlsAcceptorSlot::arm_reload`: ການແທນທີ່ໂດຍອັດຕະໂນມັດເມື່ອໄດ້ຮັບ SIGHUP.

### ການຍົກເລີກ ແລະ ການປິດ

- `CancelReq`: POD ຂະໜາດຄົງທີ່ທີ່ບັນຈຸ pid, ຄວາມຍາວຂອງກະແຈ ແລະ ບັບເຟີກະແຈ 256 ໄບຕ໌; `new` ຈະກວດສອບວ່າມີຂໍ້ມູນ 4 ຫາ 256 ໄບຕ໌, ສ່ວນ `secret_slice` ຈະສົ່ງຄືນສ່ວນຕົ້ນທີ່ຖືກຕ້ອງ.
- `CancelHub::new`: ສ້າງກ່ອງໄປສະນີແບບບໍ່ຕ້ອງໃຊ້ກະແຈສຳລັບແຕ່ລະຄອນ.
- `CancelHub::pid_for` / `owner_of` / `route`: ການຈັດສັນ, ຄົ້ນຫາ ແລະ ສົ່ງຕໍ່ `CancelReq` ໃບເຕັມໂດຍອີງໃສ່ pid; `route_u32` ສາມາດໃຊ້ງານຮ່ວມກັບການເອີ້ນແບບເກົ່າທີ່ບໍ່ມີກະແຈໄດ້.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: ລົງທະບຽນຊ່ວງການເຊື່ອມຕໍ່ໃນຄອນນີ້ດ້ວຍການກວດສອບແບບເວລາຄົງທີ່; ຂໍ້ມູນທີ່ເກັບໄວ້ມີພຽງ MAC 16 ໄບຕ໌; `register_u32` ສາມາດໃຊ້ງານຮ່ວມກັບການເອີ້ນແບບເກົ່າໄດ້.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: ສ້າງ `CancelKey` ໂດຍບໍ່ຕ້ອງເກັບສະຖານະຈາກ `pid`, `conn_epoch` ແລະ ເວີຊັນໂປຣໂຕຄອນ; ຊ່ວງການເຊື່ອມຕໍ່ທີ່ບໍ່ໄດ້ໃຊ້ງານບໍ່ຈຳເປັນຕ້ອງເກັບກະແຈ.
- `is_ktls_close_notify`: ກວດຈັບ `EIO` ຢູ່ຕາມຂອບເຂດຂອງບັນທຶກ kTLS.
- `serve_cancel`: ດຳເນີນການຕາມຂໍ້ຄວາມຍົກເລີກໃນຄອນທີ່ຊ່ວງການເຊື່ອມຕໍ່ນັ້ນຢູ່; ການກວດສອບທີ່ບໍ່ຜ່ານຈະບໍ່ກະຕຸ້ນ `AbortToken`.
- `Shutdown`: ສ້າງກອບຂອງຕົວລັອກ SIGINT/SIGTERM ທີ່ແບ່ງປັນກັນ ແລະ ການໂຄສະນາການປິດ; `wait` ຈະລໍຖ້າແບບເກີດຈາກເຫດການ, ສ່ວນ `trigger` ຈະເລີ່ມດ້ວຍຕົນເອງ.

### ລູກຄ້າ

- `connect_tcp`: Happy Eyeballs v2, ຄົ້ນຫາຊື່ໂຮສເພື່ອໃຊ້ດູອັນສະເຕັກກ່ອນ, ແລ້ວຈຶ່ງສະຫຼັບການເຊື່ອມຕໍ່ແບບສະຫຼັບກັນ.
- `connect_uds`: ເຊື່ອມຕໍ່ກັບໂຊເຄັດໃນລັບ.
- `dial`: ເລືອກຢ່າງສະໝ່ຳສະເໝີອີງໃສ່ `Endpoint`.
- `ReplCfg`, `PgReplClient`: ເລີ່ມຕົ້ນດ້ວຍ `replication=database`, ການຢືນຢັນຕົວຕົນແບບ SCRAM-SHA-256, ແລະ TLS ໃນຊັ້ນຜູ້ໃຊ້ແບບເລືອກໄດ້ (ໂດຍບໍ່ມີການສະກັດກະແຈ); `start_replication` ຈະສົ່ງ `START_REPLICATION` ແລະຮັບຂໍ້ມູນຈົນເຖິງ `CopyBothResponse`, ຈາກນັ້ນຈະແລກປ່ຽນ `XLogData`, `PrimaryKeepalive`, ແລະ `StandbyStatusUpdate`; `stream_mut` ຊ່ວຍໃຫ້ຄຳສັ່ງ replication ອື່ນໆສາມາດນຳໃຊ້ຊ່ອງທາງ frame ດຽວກັນຄືນໄດ້.

## ຈຸດເດັ່ນຂອງການອອກແບບ

ບັຟເຟີການອ່ານຖືກເຊົ່າຈາກ `BufPool`: ບລັອກທຳອິດກຳນົດໄວ້ທີ່ 4 KiB, ແລະເມື່ອ frame ມາຮອດພາຍໃນການອ່ານໜຶ່ງ ຫຼືສອງຄັ້ງ ມັນຈະຖືກຢືມໃຊ້ໂດຍກົງໂດຍບໍ່ມີການກັອບປີ້ຕໍ່ frame. Frame ທີ່ເກີນຂີດຈຳກັດ 64 KiB ຂອງ pool ຈະຫັນໄປໃຊ້ບັຟເຟີ heap ແທນ, ໂດຍຄວາມຈຸຈະເພີ່ມເປັນສອງເທົ່າອີງຕາມຂະໜາດປັດຈຸບັນ ແລະການອ່ານໃຊ້ເວລາແບບ amortized O(n); ຫຼັງຈາກບໍລິໂພກຄົບແລ້ວ, ບັຟເຟີທີ່ເກີນ 4 ບລັອກການອ່ານຈະຖືກປ່ອຍຄືນ. ບັຟເຟີຂຽນຈະຖືກສົ່ງຄືນທັນທີຫຼັງ flush, ແລະການເຊື່ອມຕໍ່ທີ່ວ່າງເບົາຈະບໍ່ຖືບັຟເຟີໃນຊັ້ນຜູ້ໃຊ້ໄວ້.

ຂໍ້ຄວາມຂຽນຖືກຈັດຊຸດຕາມແຕ່ລະເຟຣມ. ເມື່ອຊຸດໃຫ້ຄວາມສາມາດຮອງຮັບຂອງເຊກມັນທີໜຶ່ງ, ເຊກມັນທີສອງຈະຖືກເປີດຂຶ້ນ ແທນທີ່ຈະໂຄດລ້າງເຊກມັນທີໜຶ່ງທັງໝົດເຂົ້າໃສ່ບັບເຟີກໃຫຍ່ກວ່າ; ໜ້າ flush ຈະສົ່ງທັງສອງເຊກມັນໄປຫາການຄັ້ງ `writev` ເອກະລັກ ຜ່ານ `hio_buf::IoPair`, ດັ່ງນັ້ນ ຄວາມຕອບແບບ pipeline ສ່ວນຫຼາຍຈະສ້າງການຄັ້ງຂອງລະບົບພຽງຄັ້ງດຽວ.

ການຕັ້ງຄ່າ TLS ຖືກຮັກສາໂດຍ rustls ຫຼັງໜ້າ `Arc` — ເຂດສ່ວນຫມວນດຽວໃນ crate ນີ້; ຫຼັງຈາກການເຊື່ອມຕໍ່ຖືກສ້າງຂຶ້ນແລ້ວ, ຕາມແຕ່ລະ core ຮັກສາໄວ້ພຽງ `Rc<TlsAcceptor>` ແລະ `Rc<BufPool>`.

ຂໍ້ຄວາມຕ້ອງການຍົກເລີກອາດຈະຮອບໃສ່ core ໃດກໍໄດ້; `CancelHub` ເລືອກ inbox ດ້ວຍ pid ເທົ່ານັ້ນ, ໂດຍບໍ່ສ້າງ lock ເດັ່ງໃດ. ເປົ້າໄປໃຫ້ core ຢືນຢັນ MAC ຂະໜາດ 16-byte ຫຼື ຄຳແປທີ່ສ້າງຂຶ້ນ ຜ່ານການປຽບທຽບແບບຄວາມໄວຄົງທີ່, ແລະ ຫຼັງຈາກຢືນຢັນແລ້ວ `AbortSource` ຂອງ core ນີ້ຈຶ່ງແຈ້ງໃຫ້ session ຮູ້.

Direct TLS ໃຊ້ `MSG_PEEK` ເພື່ອສອບສັງ byte ເອກະລັກ ໂດຍບໍ່ໃຫ້ໃຊ້ queue ຮັບຂໍ້ຄວາມ; ການ handshake, ການຢືນຢັນຕົວທຽບ, ແລະ ເຟຣມ replication ທັງໝົດ ໃຊ້ `PgStream` ແລະ ແມ່້ນບັບເຟີກຕາມແຕ່ລະ core ດຽວກັນ.
