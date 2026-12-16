# anydb_pg_net

anydb ၏ network access layer: hio worker core တိုင်းသည် TCP နှင့် Unix domain socket များကို သီးခြားစီ monitor လုပ်ပြီး၊ PostgreSQL startup negotiation နှင့် TLS upgrade ကို ပြီးဆုံးစေကာ၊ ပြန်သုံးနိုင်သော framed streams၊ cross-core cancel routing နှင့် graceful shutdown ကို ဖြည့်ဆည်းပေးသည်။

[hio](https://atomgit.com/net3/hio) ကို အခြေခံထားသော single-core runtime တစ်ခုဖြစ်ပြီး; hot path များတွင် thread ကြား state မျိုး မမျှဝေပါ။ Shutdown သည် signal watches နှင့် zero-buffer close broadcast ဖြင့် လမ်းညွှန်ခံရသည်—periodic polling မရှိပါ။

## Features

- Core တိုင်းသည် `bind_reused` မှတဆင့် တူညီသော TCP address များကို monitor လုပ်သည်; kernel သည် connection များကို per-core queue များသို့ ဖြန့်ဝေပေးသည်။ တူညီသော interface ဖြင့် `/tmp/.s.PGSQL.<port>` ပုံစံ ရှိ local socket များကိုလည်း ခံစားမှုရှိသည်။
- Startup packet သည် major version 3 ၏ minor version မည်သို့မျှကို ခံစားပေးပြီး; 3.2 ထက်ကြီးသော minor version များကို server သို့ fallback အဖြစ် hand off ပေးလျှက်၊ server တွင် `NegotiateProtocolVersion` send ပြန်လေ့ရှိသည်။ Transport layer သည် အစောပိုင်းတွင် reject မလုပ်ပါ။
- `SSLRequest` သည် [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) သို့ in-place upgrade ဖြစ်သည်; connection များသည် per-core `NetCore::shared_pool()` buffer pool ကို အသုံးပြုကြသည်။
- ပထမ byte သည် `0x16` ဖြစ်ပါက direct TLS (`sslnegotiation=direct`) ကျ力行သောအခါ: bytes များသည် kernel receive queue တွင် ကျန်ရှိနေစေရန် peek ပြုလုပ်သည်; TLS layer သည် prefix stitching မလုပ်ဘဲ၊ `SSLRequest` ကို စောင့်မဘဲ ClientHello ကို တိုက်ရိုက် ဖတ်သည်။
- `hio` ၏ `tls` feature ကို enable ပြုလုပ်လိုက်လျှင် traffic သည် kTLS ဖြင့် မောင်းနှင်သည်: handshake ပြီးဆုံးသောအခါ traffic keys များကို kernel သို့ hand off ပေးပြီး user-space TLS state ကို zeroed လုပ်သည်; record boundaries တွင် kernel က ပြန်ပြောသော `-EIO` (peer `close_notify`) သည် clean EOF အဖြစ် normalize လုပ်ထားသည်။
- `NetCfg::tls_mode` သည် `Disabled`, `Allow`, နှင့် `Require` များကို ဖြစ်ပေါ်ပေးသည်: certificate မှန်ကန်မဟုတ်လျှင် `Allow` သည် `Disabled` သို့ degrade ဖြစ်ပြီး zero-certificate startup ကို ခွင့်ပြုသည်; `Require` သည် plaintext `StartupMessage` အတွက် SQLSTATE `28000` ကို return ပေးသည်။
- TLS certificates များသည် `TlsAcceptorSlot` မှတဆင့် per-core hot-swap ဖြစ်သည်; SIGHUP သည် file ကို re-read ပြုလုပ်ပြီး in-progress handshakes များသည် မှတ်တမ်းရှိနေသော certificate ဖြင့် ဆက်လက်လုပ်ဆောင်သည်။
- `PgStream` သည် buffer pool ကနေ 4 KiB block ကို ပထမဆုံး read ဖြစ်သည့်အခါ သာ borrow ပြုလုပ်သည်; ပုံမှန် frames များကို copy မလုပ်ပါ။ idle ဖြစ်နေစဉ် read/write buffer များ မရှိပါ; idle wait သည် `AsyncReadable::readable()` ကိုသာ wrap လုပ်ပြီး၊ timeout သည် in-progress `io.read` ကို cancel မလုပ်ပါ။
- Plaintext နှင့် kTLS connection များ နှစ်မျိုးလုံးကို `into_idle` မှတဆင့် `IdleState` သို့ dehydrate ပြုလုပ်၍ `hio::idle::IdleTcpSet` တွင် park လုပ်နိုင်သည်; `from_idle` သည် နောက်ပိုင်း reads များကို resume ပြုလုပ်ပြီး buffered bytes များ ကျန်ရှိနေလျှင် `WouldBlock` ကို return ပေးသည်။ ပထမဆုံး plaintext read သည် `recv_managed()` ကို ဖြတ်သန်းပြီး ဖြစ်သည်။
- `CancelHub` သည် `pid % core_cnt` ကိုသုံး၍ `CancelReq` ကို session ၏ core သို့ လမ်းကြောင်းခွဲပေးသည်; `CancelRegistry` သည် 16-byte keyed MAC ကိုသာ သိမ်းဆည်းထားပြီး၊ `derive_cancel_secret` သည် `pid`၊ connection generation နှင့် protocol version မှ statelessly key များကို ထုတ်ယူသည်။
- `Shutdown` သည် `watch_shutdown_with` နှင့် `hio::chan` close broadcast မှ တိုးပွားစေခြင်းခံရသည်; `wait()` သည် polling interval မသုံးပါ။
- Client သည် `connect_tcp` (Happy Eyeballs v2) နှင့် `connect_uds` dialing များကို ပေါင်းစပ်ထားပြီး; `PgReplClient` သည် outbound logical replication connection များကို ပေးစွမ်းသည်။

## အသုံးပြုနည်း

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// startup packet ကို ပြီးနောက် protocol frame အားလုံးကို echo လုပ်သည်။
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // reads များ pending မရှိပါက delayed ACK ကို ကာကွယ်ရန် အမြန်ဆုံး write back လုပ်သည်။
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

Multi-core runtime များအတွက် `#[hio::main(core_cnt = 2, mode = "each")]` ကို အသုံးပြုပါ; core တစ်ခုစီသည် address ကို မျှဝေရန် same bind logic ကို လည်ပတ်သည်။ ပြီးပြည့်စုံသော example အဖြစ် `examples/echo.rs` ကို ကြည့်ပါ။

## API

### ခြင်းစောင့်

- `Listener::bind_tcp`: `bind_reused` ဖြင့် TCP ကို bind လုပ်သည်; core များစွာသည် same address ကို bind လုပ်နိုင်သည်။
- `Listener::bind_uds`: Unix domain socket ကို bind လုပ်သည်; `uds_path(port)` သည် PostgreSQL default path ကို ပေးသည်။
- `Listener::accept`: connection တစ်ခုကို လက်ခံပြီး လိုအပ်ပါက `SSLRequest`/TLS negotiation ကို ပြီးစေ့စေသည်၊ `Incoming::Conn` သို့မဟုတ် `Incoming::Cancel` ကို ပြန်လည်ပေးသည်။
- `Listener::serve`: session တစ်ခုစီကို inline ဖြင့် handle လုပ်သည်; concurrent session များကို `anydb_net::CoreServer` သို့ uniformly dispatch လုပ်သည်။
- `NetCfg`: frame channels, TLS, `TlsMode`, cancel routing, startup timeout နှင့် `TCP_NODELAY` (default ဖြင့် ဖွင့်ထားသည်) ကို ချိန်ညှိသည်; `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` သည် အลำดับအလိုက် `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT` များနှင့် တူညီပြီး၊ အားလုံး default ဖြင့်ပိတ်ထားသည်—backend မှ option တစ်ခုကို မထောက်ပံ့ပါက accepts ကို မပြတ်တောက်ဘဲ debug log ကို မှတ်တမ်းတင်သည်; `effective_tls_mode` သည် လက်တွေ့ enforcement policy ကို အသိပေးသည်။
- Listener များသည် `SO_RCVBUF`/`SO_SNDBUF` ကို သတ်မှတ်ခြင်းမရှိသဖြင့် receive နှင့် send buffer များကို kernel ၏ အလိုအလျောက် ချိန်ညှိမှုအပေါ် ချန်ထားသည်။

### Sessions

- `Conn::read_startup`: startup packet ကို ဖတ်သည်။
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: type သတ်မှတ်ထားသော frame I/O။
- `PgStream::buffered_in`: buffer ထားပြီးသော်လည်း မသုံးဆောင်သေးသော request byte အရေအတွက်။
- `PgStream::pending_out`: flush လုပ်ရန် စောင့်ဆိုင်းနေသော response byte အရေအတွက်။
- `Conn::into_idle` / `Conn::from_idle`: idle connection များကို dehydrate လုပ်ပြီး ပြန်လည်ပြန်လည်ထူထောင်သည်; send သို့မဟုတ် receive buffer များ ကျန်ရှိနေသေးလျှင် `PgStream::into_idle` သည် `Error::IdleWouldBlock` ကို ပြန်ပေးသည်။

### TLS

- `TlsMode::{Disabled, Allow, Require}`: plaintext, mixed နှင့် enforced TLS; `Require` သည် plaintext startup ကို ငြင်းပယ်ပြီး `28000` သို့ map လုပ်သည်။
- `TlsSource::pem` / `der`: certificate source ဖြစ်ပြီး PEM file များ သို့မဟုတ် runtime တွင် ဖန်တီးထားသော DER များကို ထောက်ပံ့သည်။
- `TlsAcceptorSlot::new` / `with_pool`: ဤ core အတွက် acceptor တစ်ခု ဖန်တီးပြီး buffer pool တစ်ခုကို မျှဝေသည်။
- `TlsAcceptorSlot::reload` / `install`: certificate ကို ပြန်လည်တင်သွင်းခြင်း သို့မဟုတ် အစားထိုးခြင်း။
- `TlsAcceptorSlot::arm_reload`: SIGHUP ရရှိသောအခါ အလိုအလျောက် hot-replacement လုပ်သည်။

### Cancellation နှင့် shutdown

- `CancelReq`: pid, key length နှင့် 256-byte key buffer ပါဝင်သော fixed-size POD တစ်ခု; `new` သည် 4 မှ 256 bytes အတွင်း ဖြစ်ကြောင်း စစ်ဆေးပြီး `secret_slice` သည် သင့်တင့်သော prefix ကို ပြန်ပေးသည်။
- `CancelHub::new`: core တစ်ခုစီအတွက် lock-free inbox တစ်ခု ဖန်တီးသည်။
- `CancelHub::pid_for` / `owner_of` / `route`: pid အရ `CancelReq` ပြည့်စုံတစ်ခုကို allocate, locate နှင့် route လုပ်သည်; `route_u32` သည် key မပါသော ယခင် call များနှင့် ကိုက်ညီသည်။
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: constant-time validation ဖြင့် ဤ core ပေါ်တွင် session တစ်ခုကို register လုပ်သည်; entry များသည် 16-byte MAC တစ်ခုသာ သိမ်းဆည်းထားသည်; `register_u32` သည် ယခင် call များနှင့် ကိုက်ညီသည်။
- `CancelRegistry::register_derived` / `derive_cancel_secret`: stateless ဖြင့် `pid`, `conn_epoch` နှင့် protocol version တို့မှ `CancelKey` တစ်ခုကို derive လုပ်သည်; idle session များသည် key များကို သိမ်းဆည်းထားရန် မလိုအပ်ပေ။
- `is_ktls_close_notify`: kTLS record boundary များတွင် `EIO` ကို ရှာဖွေသိရှိသည်။
- `serve_cancel`: session တည်ရှိသော core ပေါ်တွင် cancellation request များကို လုပ်ဆောင်သည်; validation မအောင်မြင်ခြင်းသည် `AbortToken` ကို မ trigger လုပ်ပေ။
- `Shutdown`: မျှဝေထားသော SIGINT/SIGTERM latch ကို clone လုပ်ပြီး shutdown broadcast လုပ်သည်; `wait` သည် event-driven ဖြင့် block လုပ်ပြီး `trigger` သည် လက်ဖြင့် စတင်သည်။

### Client

- `connect_tcp`: Happy Eyeballs v2 ဖြစ်ပြီး hostname ကို dual-stack အတွက် အရင်ဆုံး resolve လုပ်ပြီးနောက် connection များကို အစားထိုးပေါင်းစပ်သည်။
- `connect_uds`: local socket တစ်ခုနှင့် connect လုပ်သည်။
- `dial`: `Endpoint` အပေါ်အခြေခံ၍ တစ်ပုံစံတည်း ရွေးချယ်သည်။
- `ReplCfg`, `PgReplClient`: `replication=database` ဖြင့် စတင်ပြီး SCRAM-SHA-256 အထောက်အထားစစ်ဆေးမှုကို အသုံးပြုကာ၊ အသုံးပြုသူဘက် TLS ကို ရွေးချယ်အသုံးပြုနိုင်သည် (ကီးထုတ်ယူမှုမပါဘဲ)။ `start_replication` သည် `START_REPLICATION` ကို ပို့ဆောင်ပြီး `CopyBothResponse` အထိ စားသုံးကာ၊ ထို့နောက် `XLogData`၊ `PrimaryKeepalive` နှင့် `StandbyStatusUpdate` တို့ကို လဲလှယ်သည်။ `stream_mut` သည် အခြား replication အမိန့်များအား အတူတူ frame channel ကို ပြန်လည်အသုံးပြုနိုင်စေသည်။

## ဒီဇိုင်း၏ အဓိကထူးခြားချက်များ

ဖတ်ရှု buffer များကို `BufPool` မှ ငှားရမ်းအသုံးပြုသည်။ ပထမ block ကို 4 KiB တွင် သတ်မှတ်ထားပြီး၊ frame တစ်ခု ဖတ်ရှုမှု တစ်ကြိမ် သို့မဟုတ် နှစ်ကြိမ်အတွင်း ရောက်ရှိလာပါက frame တစ်ခုချင်း copy လုပ်မှုမရှိဘဲ တိုက်ရိုက်ငှားယူသည်။ 64 KiB pool အကန့်အသတ်ကို ကျော်လွန်သော frame များသည် heap buffer သို့ ပြန်လည်သွားရောက်ပြီး၊ လက်ရှိအရွယ်အစားအပေါ် အခြေခံ၍ capacity ကို နှစ်ဆတိုးကာ ဖတ်ရှုမှုများသည် amortized O(n) ဖြစ်သည်။ အပြည့်အဝ စားသုံးပြီးနောက် ဖတ်ရှု block 4 ခုထက် ကျော်လွန်သော buffer များကို ပြန်လည်လွှတ်ပေးသည်။ ရေးသား buffer များကို flush ပြီးနောက် ချက်ချင်းပြန်လည်ပေးပြီး၊ idle connection များသည် အသုံးပြုသူဘက် buffer များကို မထိန်းသိမ်းထားပါ။

ရေးသားမှုများကို frame တစ်ခုချင်းစီအလိုက် batch လုပ်သည်။ batch တစ်ခုသည် ပထမ segment ၏ capacity ကို ကျော်လွန်သွားပါက ပထမ segment အားလုံးကို ပိုကြီးသော buffer ထဲသို့ copy လုပ်မည့်အစား ဒုတိယ segment တစ်ခုကို ဖွင့်သည်။ flush သည် segment နှစ်ခုလုံးကို `hio_buf::IoPair` မှတစ်ဆင့် `writev` တစ်ခုတည်းသို့ လွှဲပြောင်းပေးသဖြင့် pipelined response များသည် ယေဘုယျအားဖြင့် system call တစ်ခုတည်းသာ ဖြစ်ပေါ်စေသည်။

TLS configuration များကို rustls က `Arc` နောက်တွင် ထိန်းသိမ်းထားသည်—ဤ crate အတွင်းရှိ မျှဝေထားသော boundary တစ်ခုတည်းဖြစ်သည်။ connection တစ်ခု တည်ဆောက်ပြီးနောက် core တစ်ခုစီသည် `Rc<TlsAcceptor>` နှင့် `Rc<BufPool>` တို့ကိုသာ ထိန်းသိမ်းထားသည်။

Cancellation အချက်ပြချက်များသည် core မည်သည့် core တွင်မဆို ရောက်ရှိနိုင်သည်။ `CancelHub` သည် pid ကိုသာ အခြေခံ၍ inbox တစ်ခုကို ရွေးချယ်သဖြင့် lock များ မလိုအပ်ပါ။ target core သည် 16-byte MAC သို့မဟုတ် derived key ကို constant-time comparison ဖြင့် အတည်ပြုပြီး၊ အတည်ပြုမှု ပြီးဆုံးသွားသည့်နောက်မှသာ ဤ core ၏ `AbortSource` က session ကို အသိပေးသည်။

Direct TLS သည် receive queue ကို မစားသုံးဘဲ byte တစ်ခုကို စစ်ဆေးရန် `MSG_PEEK` ကို အသုံးပြုသည်။ handshake၊ authentication နှင့် replication frame များအားလုံးသည် အတူတူ `PgStream` နှင့် core တစ်ခုစီ၏ buffer pool ကို ပြန်လည်အသုံးပြုကြသည်။
