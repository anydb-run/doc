# anydb_pg_net

anydbର ନେଟୱର୍କ ଆକ୍ସେସ୍ ସ୍ତର: ପ୍ରତ୍ୟେକ hio ୱର୍କର କୋର୍ ସ୍ୱାଧୀନ ଭାବରେ TCP ଏବଂ Unix ଡୋମେନ୍ ସକେଟ୍‌ଗୁଡ଼ିକରେ ଶୁଣେ, PostgreSQL ଷ୍ଟାର୍ଟଅପ୍ ଯୋଗାଯୋଗ ଏବଂ TLS ଅପଗ୍ରେଡ୍ ସମ୍ପୂର୍ଣ୍ଣ କରେ, ଏବଂ ପୁନଃବ୍ୟବହାରଯୋଗ୍ୟ ଫ୍ରେମ୍‌ଯୁକ୍ତ ଷ୍ଟ୍ରିମ୍, କ୍ରସ୍-କୋର୍ କ୍ୟାନ୍ସେଲ୍ ରାଉଟିଂ, ଏବଂ ସୁବ୍ୟବସ୍ଥିତ ଶଟ୍‌ଡାଉନ୍ ଯୋଗାଏ।

[hio](https://atomgit.com/net3/hio) ଉପରେ ଆଧାରିତ ଏକକ-କୋର୍ ରନ୍‌ଟାଇମ୍; ହଟ୍ ପାଥ୍‌ଗୁଡ଼ିକ ଥ୍ରେଡ୍‌ଗୁଡ଼ିକ ମଧ୍ୟରେ କୌଣସି ସ୍ଥିତି ସେୟାର୍ କରେ ନାହିଁ। ଶଟ୍‌ଡାଉନ୍ ସିଗ୍ନାଲ୍ ୱାଚ୍ ଏବଂ ଶୂନ୍ୟ-ବଫର୍ କ୍ଲୋଜ୍ ବ୍ରଡ୍‌କାଷ୍ଟ୍ ଦ୍ୱାରା ପରିଚାଳିତ—କୌଣସି ଆବର୍ତ୍ତିତ ପୋଲିଂ ନାହିଁ।

## ବୈଶିଷ୍ଟ୍ୟ

- ପ୍ରତ୍ୟେକ କୋର୍ `bind_reused` ମାଧ୍ୟମରେ ସମାନ TCP ଠିକଣାରେ ଶୁଣେ; କର୍ଣ୍ଣେଲ୍ ସଂଯୋଗଗୁଡ଼ିକୁ ପ୍ରତି-କୋର୍ କ୍ୟୁଗୁଡ଼ିକୁ ବଣ୍ଟନ କରେ। ସମାନ ଇଣ୍ଟରଫେସ୍ `/tmp/.s.PGSQL.<port>` ଆକାରର ସ୍ଥାନୀୟ ସକେଟ୍‌ଗୁଡ଼ିକୁ ମଧ୍ୟ ସମର୍ଥନ କରେ।
- ଷ୍ଟାର୍ଟଅପ୍ ପ୍ୟାକେଟ୍ ମେଜର୍ ଭର୍ସନ୍ 3ର ଯେକୌଣସି ମାଇନର୍ ଭର୍ସନ୍‌କୁ ସ୍ୱୀକାର କରେ; 3.2 ଠାରୁ ଉଚ୍ଚ ମାଇନର୍ ଭର୍ସନ୍‌ଗୁଡ଼ିକୁ ଫଲ୍‌ବ୍ୟାକ୍ ପାଇଁ ସର୍ଭରକୁ ହସ୍ତାନ୍ତର କରାଯାଏ, ଯାହା `NegotiateProtocolVersion` ପଠାଏ। ଟ୍ରାନ୍ସପୋର୍ଟ ସ୍ତର ଆଗକୁ ଗତିକରି ପ୍ରତ୍ୟାଖ୍ୟାନ କରେ ନାହିଁ।
- `SSLRequest` ସ୍ଥାନରେ [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)କୁ ଅପଗ୍ରେଡ୍ କରେ; ସଂଯୋଗଗୁଡ଼ିକ ପ୍ରତି-କୋର୍ `NetCore::shared_pool()` ବଫର୍ ପୁଲ୍ ସେୟାର୍ କରେ।
- ପ୍ରଥମ ବାଇଟ୍ `0x16` ହେଲେ, ପ୍ରତ୍ୟକ୍ଷ TLS (`sslnegotiation=direct`) ପ୍ରଭାବଶାଳୀ ହୁଏ: ପ୍ରଥମେ ପିକ୍ କରାଯାଏ ଯେପରି ବାଇଟ୍‌ଗୁଡ଼ିକ କର୍ଣ୍ଣେଲ୍ ରିସିଭ୍ କ୍ୟୁରେ ରହେ; TLS ସ୍ତର ପ୍ରିଫିକ୍ସ ଯୋଡ଼ିବା କିମ୍ବା `SSLRequest` ଅପେକ୍ଷା ନକରି ସିଧାସଳଖ ClientHello ପଢ଼େ।
- `hio`ର `tls` ବୈଶିଷ୍ଟ୍ୟ ସକ୍ରିୟ ଥିଲେ, ଟ୍ରାଫିକ୍ kTLS ମାଧ୍ୟମରେ ଯାଏ: ହ୍ୟାଣ୍ଡଶେକ୍ ସମ୍ପୂର୍ଣ୍ଣ ହେବା ପରେ ଟ୍ରାଫିକ୍ କୀଗୁଡ଼ିକ କର୍ଣ୍ଣେଲ୍‌କୁ ହସ୍ତାନ୍ତର କରାଯାଏ ଏବଂ ୟୁଜର୍-ସ୍ପେସ୍ TLS ସ୍ଥିତି ଶୂନ୍ୟ କରାଯାଏ; ରେକର୍ଡ ସୀମାରେ କର୍ଣ୍ଣେଲ୍ ଦ୍ୱାରା ରିପୋର୍ଟ କରାଯାଇଥିବା `-EIO` (ପିୟର୍ `close_notify`)କୁ ଏକ ସ୍ୱଚ୍ଛ EOFରେ ସାମାନ୍ୟ କରାଯାଏ।
- `NetCfg::tls_mode`ରେ `Disabled`, `Allow` ଏବଂ `Require` ରହିଛି: କୌଣସି ସର୍ଟିଫିକେଟ୍ କନଫିଗର୍ କରାଯାଇନଥିଲେ, `Allow` ଡିଗ୍ରେଡ୍ ହୋଇ `Disabled` ହୁଏ, ଯାହା ଶୂନ୍ୟ-ସର୍ଟିଫିକେଟ୍ ଷ୍ଟାର୍ଟଅପ୍ ସକ୍ଷମ କରେ; `Require` ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍ `StartupMessage` ପାଇଁ SQLSTATE `28000` ଫେରାଏ।
- TLS ସର୍ଟିଫିକେଟ୍‌ଗୁଡ଼ିକ `TlsAcceptorSlot` ମାଧ୍ୟମରେ ପ୍ରତି-କୋର୍ ହଟ୍-ସ୍ୱାପ୍ କରାଯାଏ; SIGHUP ଫାଇଲ୍‌କୁ ପୁନଃପଠନ କରାଏ, ଯେତେବେଳେ ଚାଲିଥିବା ହ୍ୟାଣ୍ଡଶେକ୍‌ଗୁଡ଼ିକ ପୁରୁଣା ସର୍ଟିଫିକେଟ୍ ସହିତ ଜାରି ରହେ।
- `PgStream` ପ୍ରଥମ ପଠନ ସମୟରେ ବଫର୍ ପୁଲ୍‌ରୁ କେବଳ 4 KiB ବ୍ଲକ୍ ଋଣ ନିଏ; ସାଧାରଣ ଫ୍ରେମ୍‌ଗୁଡ଼ିକ କପି କରାଯାଏ ନାହିଁ। ନିଷ୍କ୍ରିୟ ଅବସ୍ଥାରେ କୌଣସି ପଠନ/ଲେଖନ ବଫର୍ ରଖାଯାଏ ନାହିଁ; ନିଷ୍କ୍ରିୟ ଅପେକ୍ଷା କେବଳ `AsyncReadable::readable()`କୁ ଘେରିଥାଏ, ଏବଂ ଟାଇମ୍‌ଆଉଟ୍ ଚାଲିଥିବା `io.read`କୁ ବାତିଲ କରେ ନାହିଁ।
- ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍ ଏବଂ kTLS—ଉଭୟ ସଂଯୋଗକୁ `into_idle` ମାଧ୍ୟମରେ `IdleState`କୁ ଡିହାଇଡ୍ରେଟ୍ କରି `hio::idle::IdleTcpSet`ରେ ରଖାଯାଇପାରେ; `from_idle` ପରବର୍ତ୍ତୀ ପଠନଗୁଡ଼ିକୁ ପୁନରାରମ୍ଭ କରେ ଏବଂ ବଫର୍‌ଯୁକ୍ତ ବାଇଟ୍ ରହିଥିଲେ `WouldBlock` ଫେରାଏ। ପ୍ରଥମ ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍ ପଠନ `recv_managed()` ମାଧ୍ୟମରେ ଯାଏ।
- `CancelHub` `CancelReq`କୁ `pid % core_cnt` ମାଧ୍ୟମରେ ସେସନର କୋର୍‌କୁ ପଠାଏ; `CancelRegistry` କେବଳ ଏକ 16-ବାଇଟ୍ କି-ଆଧାରେ MAC ସଂରକ୍ଷିତ କରେ, ଏବଂ `derive_cancel_secret` `pid`, ସଂଯୋଗ ଜେନେରେସନ, ଏବଂ ପ୍ରୋଟୋକୋଲ୍ ଭର୍ସନ୍‌ରୁ statelessly କି ଡିରାଇଭ୍ କରେ।
- `Shutdown` `watch_shutdown_with` ଏବଂ `hio::chan` close broadcast ଦ୍ୱାରା active ହୁଏ; `wait()` କୌଣସି polling interval ବ୍ୟବହାର କରେ ନାହିଁ।
- କ୍ଲାଇଣ୍ଟଟି `connect_tcp` (Happy Eyeballs v2) ଏବଂ `connect_uds` dialingକୁ ଏକୀକୃତ କରେ; `PgReplClient` outbound logical replication ସଂଯୋଗ ପ୍ରଦାନ କରେ।

## ବ୍ୟବହାର

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// startup packet ପରେ ପ୍ରତ୍ୟେକ protocol frame echo କରେ।
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // କୌଣସି read pending ନହେଲେ ତୁରନ୍ତ ଫେଲେ ଲେଖାଏ, delayed ACKକୁ ବାଚ୍ଛିନ୍ନ କରେ।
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

multi-core ରଫାଇମ୍ ପାଇଁ `#[hio::main(core_cnt = 2, mode = "each")]` ବ୍ୟବହାର କରନ୍ତୁ; ପ୍ରତ୍ୟେକ କୋର୍ ସମାନ bind logic ଚାଳନା କରେ ଯାହା ଦ୍ୱାରା address share ହୁଏ। ଏକ ସମ୍ପୂର୍ଣ୍ଣ ଉଦାହରଣ ପାଇଁ `examples/echo.rs` ଦେଖନ୍ତୁ।

## API

### ଲିସେନିଂ

- `Listener::bind_tcp`: `bind_reused` ମାଧ୍ୟମରେ TCP bind କରେ; ଏକାଧିକ କୋର୍ ସମାନ address bind କରିପାରେ।
- `Listener::bind_uds`: Unix domain socket bind କରେ; `uds_path(port)` PostgreSQL default path ପ୍ରଦାନ କରେ।
- `Listener::accept`: ଏକ ସଂଯୋଗ accept କରେ ଏବଂ ଆବଶ୍ୟକ ମତେ `SSLRequest`/TLS negotiation ସମ୍ପୂର୍ଣ୍ଣ କରେ, `Incoming::Conn` କିମ୍ବା `Incoming::Cancel` ପରିସରଣ କରେ।
- `Listener::serve`: ପ୍ରତ୍ୟେକ session inline handle କରେ; concurrent sessions `anydb_net::CoreServer` କୁ uniform ଭାବରେ dispatch ହୁଏ।
- `NetCfg`: frame channels, TLS, `TlsMode`, cancel routing, startup timeout, ଏବଂ `TCP_NODELAY` (default ରେ enabled) configure କରେ; `tcp_defer_accept`, `keep_alive`, ଏବଂ `tcp_user_timeout` ଯଥାକ୍ରମେ `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, ଏବଂ `TCP_USER_TIMEOUT` କୁ ମ୍ୟାପ୍ କରେ, ସମସ୍ତ default ରେ off—ଯଦି backend କୌଣସି option ସହ୍ୟ କରେ ନାହିଁ, accept ବିରାମ ନକରି ଏକ debug log ରେକର୍ଡ କରେ; `effective_tls_mode` ବର୍ତ୍ତମାନର enforcement policy ରିପୋର୍ଟ କରେ।
- ଶ୍ରୋତାମାନେ `SO_RCVBUF`/`SO_SNDBUF` ସେଟ୍ କରନ୍ତି ନାହିଁ; ରିସିଭ୍ ଏବଂ ସେଣ୍ଡ ବଫର୍‌ଗୁଡ଼ିକ କର୍ଣ୍ଣେଲ୍‌ର ସ୍ୱୟଂଚାଳିତ ଟ୍ୟୁନିଂ ଉପରେ ଛାଡ଼ିଦିଆଯାଏ।

### ସେସନ୍‌ଗୁଡ଼ିକ

- `Conn::read_startup`: ଷ୍ଟାର୍ଟଅପ୍ ପ୍ୟାକେଟ୍ ପଢ଼େ।
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: ଟାଇପ୍‌ଯୁକ୍ତ ଫ୍ରେମ୍ I/O।
- `PgStream::buffered_in`: ବଫର୍ କରାଯାଇଥିବା କିନ୍ତୁ ଏପର୍ଯ୍ୟନ୍ତ ବ୍ୟବହୃତ ହୋଇନଥିବା ଅନୁରୋଧ ବାଇଟ୍‌ର ସଂଖ୍ୟା।
- `PgStream::pending_out`: ଫ୍ଲଶ୍ ହେବାକୁ ଅପେକ୍ଷା କରୁଥିବା ପ୍ରତିକ୍ରିୟା ବାଇଟ୍‌ର ସଂଖ୍ୟା।
- `Conn::into_idle` / `Conn::from_idle`: ନିଷ୍କ୍ରିୟ ସଂଯୋଗଗୁଡ଼ିକୁ ଡିହାଇଡ୍ରେଟ୍ ଏବଂ ପୁନରୁଦ୍ଧାର କରେ; `PgStream::into_idle` ସେଣ୍ଡ କିମ୍ବା ରିସିଭ୍ ବଫର୍ ଏପର୍ଯ୍ୟନ୍ତ ରହିଥିଲେ `Error::IdleWouldBlock` ଫେରାଏ।

### TLS

- `TlsMode::{Disabled, Allow, Require}`: ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍, ମିଶ୍ରିତ ଏବଂ ବାଧ୍ୟତାମୂଳକ TLS; `Require` ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍ ଷ୍ଟାର୍ଟଅପ୍‌କୁ ପ୍ରତ୍ୟାଖ୍ୟାନ କରେ ଏବଂ `28000` ସହ ମ୍ୟାପ୍ ହୁଏ।
- `TlsSource::pem` / `der`: ସର୍ଟିଫିକେଟ୍ ଉତ୍ସ, PEM ଫାଇଲ୍ କିମ୍ବା ରନ୍‌ଟାଇମ୍‌ରେ ଜେନେରେଟ୍ କରାଯାଇଥିବା DERକୁ ସମର୍ଥନ କରେ।
- `TlsAcceptorSlot::new` / `with_pool`: ଏକ ବଫର୍ ପୁଲ୍ ସେୟାର୍ କରି ଏହି କୋର୍ ପାଇଁ ଏକ ଆକ୍ସେପ୍ଟର୍ ସୃଷ୍ଟି କରେ।
- `TlsAcceptorSlot::reload` / `install`: ସର୍ଟିଫିକେଟ୍‌କୁ ପୁନଃଲୋଡ୍ କିମ୍ବା ପ୍ରତିସ୍ଥାପନ କରେ।
- `TlsAcceptorSlot::arm_reload`: SIGHUP ଉପରେ ସ୍ୱୟଂଚାଳିତ ହଟ୍-ରିପ୍ଲେସ୍‌ମେଣ୍ଟ।

### ବାତିଲ ଏବଂ ଶଟ୍‌ଡାଉନ୍

- `CancelReq`: ଏକ ନିର୍ଦ୍ଧାରିତ-ଆକାରର POD, ଯାହା ଏକ pid, କୀ ଦୈର୍ଘ୍ୟ ଏବଂ 256-ବାଇଟ୍ କୀ ବଫର୍ ବହନ କରେ; `new` 4ରୁ 256 ବାଇଟ୍‌କୁ ବୈଧ କରେ, `secret_slice` ବୈଧ ପ୍ରିଫିକ୍ସ ଫେରାଏ।
- `CancelHub::new`: ପ୍ରତ୍ୟେକ କୋର୍ ପାଇଁ ଏକ ଲକ୍-ଫ୍ରି ଇନ୍‌ବକ୍ସ ସୃଷ୍ଟି କରେ।
- `CancelHub::pid_for` / `owner_of` / `route`: pid ଅନୁସାରେ ଏକ ସମ୍ପୂର୍ଣ୍ଣ `CancelReq`କୁ ଆଲୋକେଟ୍, ଖୋଜି ଏବଂ ରୁଟ୍ କରେ; `route_u32` ପୁରୁଣା ଜିରୋ-କୀ କଲ୍‌ଗୁଡ଼ିକ ସହ ସୁସଙ୍ଗତ।
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: କନ୍‌ଷ୍ଟାଣ୍ଟ-ଟାଇମ୍ ବୈଧୀକରଣ ସହ ଏହି କୋର୍‌ରେ ଏକ ସେସନ୍‌କୁ ପଞ୍ଜୀକରଣ କରେ; ଏଣ୍ଟ୍ରିଗୁଡ଼ିକ କେବଳ 16-ବାଇଟ୍ MAC ସଂରକ୍ଷଣ କରେ; `register_u32` ପୁରୁଣା କଲ୍‌ଗୁଡ଼ିକ ସହ ସୁସଙ୍ଗତ।
- `CancelRegistry::register_derived` / `derive_cancel_secret`: `pid`, `conn_epoch` ଏବଂ ପ୍ରୋଟୋକଲ୍ ସଂସ୍କରଣରୁ ଷ୍ଟେଟ୍‌ଲେସ୍ ଭାବେ ଏକ `CancelKey` ଡେରାଇଭ୍ କରେ; ନିଷ୍କ୍ରିୟ ସେସନ୍‌ଗୁଡ଼ିକୁ କୀ ସଂରକ୍ଷଣ କରିବାକୁ ପଡ଼େ ନାହିଁ।
- `is_ktls_close_notify`: kTLS ରେକର୍ଡ ସୀମାରେ `EIO` ଚିହ୍ନଟ କରେ।
- `serve_cancel`: ସେସନ୍ ଯେଉଁ କୋର୍‌ରେ ରହିଛି, ସେଠାରେ ବାତିଲ ଅନୁରୋଧଗୁଡ଼ିକୁ ଗ୍ରହଣ କରେ; ବୈଧୀକରଣ ବିଫଳତା `AbortToken` ଟ୍ରିଗର୍ କରେ ନାହିଁ।
- `Shutdown`: ସେୟାର୍ କରାଯାଇଥିବା SIGINT/SIGTERM ଲ୍ୟାଚ୍ ଏବଂ ଶଟ୍‌ଡାଉନ୍ ବ୍ରଡ୍‌କାଷ୍ଟ୍‌କୁ କ୍ଲୋନ୍ କରେ; `wait` ଇଭେଣ୍ଟ୍-ଡ୍ରାଇଭ୍ଡ ଭାବେ ବ୍ଲକ୍ କରେ, `trigger` ମ୍ୟାନୁଆଲ୍ ଭାବେ ଆରମ୍ଭ କରେ।

### କ୍ଲାଏଣ୍ଟ୍

- `connect_tcp`: Happy Eyeballs v2, ପ୍ରଥମେ ଡୁଆଲ୍-ଷ୍ଟାକ୍ ପାଇଁ ହୋଷ୍ଟନେମ୍‌କୁ ରିଜଲ୍ଭ କରେ, ତା’ପରେ ସଂଯୋଗଗୁଡ଼ିକୁ ଅନ୍ତରାଳରେ ଚାଲାଏ।
- `connect_uds`: ଏକ ସ୍ଥାନୀୟ ସକେଟ୍‌ ସହ ସଂଯୋଗ କରେ।
- `dial`: `Endpoint` ଆଧାରରେ ସମାନ ଭାବେ ଚୟନ କରେ।
- `ReplCfg`, `PgReplClient`: `replication=database` ସହିତ ଆରମ୍ଭ, SCRAM-SHA-256 ପ୍ରମାଣୀକରଣ, ବିକଳ୍ପ user-space TLS (key extraction ବିହୀନ); `start_replication` `START_REPLICATION` ପଠାଏ ଏବଂ `CopyBothResponse` ପର୍ଯ୍ୟନ୍ତ ଉପଭୋଗ କରେ, ତା'ପରେ `XLogData`, `PrimaryKeepalive`, ଏବଂ `StandbyStatusUpdate` କାଠାମୋକା କରେ; `stream_mut` ଅନ୍ୟ replication commands ସମାନ frame channel ପୁନଃବ୍ୟବହାର କରିବାକୁ ସୁ ଇକରାଏ।

## ଡିଜାଇନ୍ ଉଲ୍ଲେଖନୀୟ ବିଷୟଗୁଡ଼ିକ

Read buffers `BufPool` ରୁ lease କରାଯାଏ: ପ୍ରଥମ block 4 KiB ଠାରେ ନିର୍ଦ୍ଦିଷ୍ଟ, ଏବଂ ଯେତେବେଳେ frame ଏକ କିମ୍ବା ଦୁଇଟି reads ମଧ୍ୟରେ ଆସେ, ସେତେବେଳେ ତାହା ପ୍ରତ୍ୟକ୍ଷ ଭାବରେ borrow ହୁଏ, per-frame copying ବିହୀନ। 64 KiB pool ସୀମା ଉଦ୍ଭେଦୀ frames heap buffer କୁ fallback କରେ, capacity ବର୍ତ୍ତମାନର ଆକାର ଆଧାରରେ ଦ୍ୱିଗୁଣିତ ହୁଏ ଏବଂ reads କୁ amortized O(n) ସମୟ ନେଇଥାଏ; ସମ୍ପୂର୍ଣ୍ଣ ଉପଭୋଗ ପରେ, 4 read blocks ଠାରୁ ଅଧିକ buffers release କରାଯାଏ। Write buffers flush ପରେ ତୁରନ୍ତ ପ୍ରତ୍ୟାହୃତ ହୁଅନ୍ତି, ଏବଂ idle connections କୌଣସି user-space buffers ଦୃଷ୍ଟିରେ ରଖନ୍ତି ନାହିଁ।

Writes frame ପିଞ୍ଧା batch-କରାଯାଏ। ଯେତେବେଳେ ଏକ batch ପ୍ରଥମ segment ର capacity ଅତିକ୍ରମ କରେ, ବଡ଼ buffer କୁ ସମ୍ପୂର୍ଣ୍ଣ ପ୍ରଥମ segment copy କରିବା ପରିବର୍ତ୍ତେ ଏକ ଦ୍ୱିତୀୟ segment ଖୋଲାଯାଏ; flush `hio_buf::IoPair` ମାଧ୍ୟମରେ ଉଭୟ segments କୁ ଏକା `writev` କୁ ହାତରେ ପିଣ୍ଡେଦିଏ, ତେଣୁ pipelined responses ସାଧାରଣତଃ ଏକ system call ରେ ଶେଷ ହୁଏ।

TLS configurations rustls ଦ୍ୱାରା `Arc` ପଛରେ ରଖାଯାଏ—ଏହି crate ରେ ଏକମାତ୍ର shared boundary; connection ସ୍ଥାପିତ ହେବା ପରେ, ପ୍ରତ୍ୟେକ core କେବଳ `Rc<TlsAcceptor>` ଏବଂ `Rc<BufPool>` ରଖିଥାଏ।

Cancellation requests ଯେକୌଣସି core ରେ ପହଞ୍ଚିପାରେ; `CancelHub` pid ମାତ୍ର ଦ୍ୱାରା inbox ଚୟନ କରେ, କୌଣସି lock ଇଣ୍ଟ୍ରୋଡ଼ୁ ନାହିଁ। Target core constant-time comparison ମାଧ୍ୟମରେ 16-byte MAC କିମ୍ବା derived key ମଂଗଳ କରେ, ଏବଂ ମଂଗଳ ପରେ ଏହି core ର `AbortSource` session କୁ ସୂଚିତ କରେ।

Direct TLS `MSG_PEEK` ବ୍ୟବହାର କରି receive queue ଉପଭୋଗ ନକରି ଏକ byte probe କରେ; handshakes, authentication, ଏବଂ replication frames ସମସ୍ତେ ସମାନ `PgStream` ଏବଂ per-core buffer pool ପୁନଃବ୍ୟବହାର କରନ୍ତି।
