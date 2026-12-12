# anydb_pg_net

anydb ၏ network access layer — hio worker core တစ်ခုချင်းစီက TCP နှင့် Unix domain socket ကို သီးသန့် listen လုပ်ပြီး PostgreSQL startup negotiation နှင့် TLS upgrade ကို ပြီးဆုံးစေကာ reusable framed stream, cross-core cancellation routing နှင့် graceful shutdown ကို ပေးစွမ်းသည်။

[hio](https://atomgit.com/net3/hio) ကို အခြေခံ single-core runtime — hot path တွေက thread ကြား state share မလုပ်။ Shutdown က signal watch နှင့် zero-buffer close broadcast ဖြင့် drive လုပ်ပြီး timed polling မရှိ။

## လက္ခဏာများ

- Core တစ်ခုချင်းစီက `bind_reused` ဖြင့် TCP address တစ်ခုတည်းကို listen လုပ်ပြီး kernel က connection တွေကို core queue တစ်ခုချင်းသို့ distribute လုပ်သည်။ Interface တစ်ခုတည်းက `/tmp/.s.PGSQL.<port>` format local socket ကိုလည်း support လုပ်သည်။
- Startup packet က major version 3 ရဲ့ minor version ใดๆကိုမဆို accept လုပ်သည်။ 3.2 ထက်ကြီးသော minor version များကို server-side fallback သို့ လွှဲပြောင်းပြီး `NegotiateProtocolVersion` ကို send လုပ်ကာ transport layer ကို pre-reject မလုပ်။
- `SSLRequest` ကို in-place [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) သို့ upgrade လုပ်ကာ connection ကို core ၏ `NetCore::shared_pool()` buffer pool ကို share လုပ်သည်။
- First byte က `0x16` ဖြစ်လျှင် direct TLS (`sslnegotiation=direct`) အနေနဲ့ handle လုပ်သည် — အစပိုင်း peek probe လုပ်ပြီး byte များကို kernel receive queue ထဲမှာထားကာ TLS layer က ClientHello ကို direct read လုပ်စေသဖြင့် prefix join သို့ `SSLRequest` စောင့်ကြရန် မလို။
- `hio` ၏ `tls` feature ကို enable လုပ်ပြီးနောက် kTLS ကို သုံးသည် — handshake ပြီးဆုံးကဲ့တို့ traffic key ကို kernel သို့ handover လုပ်ပြီး user-space TLS state ကို zero လုပ်ကာ kernel က record boundary မှ report လုပ်သော `-EIO` (remote side `close_notify`) ကို normal EOF အဖြစ် normalize လုပ်သည်။
- `NetCfg::tls_mode` က `Disabled`, `Allow`, `Require` ကို ပေးစွမ်းသည် — certificate မရှိလျှင် `Allow` က `Disabled` သို့ degenerate လုပ်ပြီး zero-certificate start လုပ်နိုင်သည်။ `Require` က plaintext `StartupMessage` အတွက် SQLSTATE `28000` ကို return လုပ်သည်။
- TLS certificate ကို `TlsAcceptorSlot` မှတစ်ဆင့် single-core hot-swap လုပ်ပြီး SIGHUP ကို file re-read trigger လုပ်ကာ in-progress handshake မှာ old certificate ကို ဆက်သုံးသည်။
- `PgStream` က first read ပြီးမှ buffer pool မှ 4 KiB block ကို borrow လုပ်ပြီး normal frame တွေကို copy မလုပ်။ Idle မှာ read/write buffer မဟိုက်ဘဲ idle wait က `AsyncReadable::readable()` ကို cover လုပ်ပြီး timeout က in-progress `io.read` ကို cancel မလုပ်။
- Plaintext နှင့် kTLS connections ကို `into_idle` ဖြင့် `IdleState` အဖြစ် dehydrate လုပ်ပြီး `hio::idle::IdleTcpSet` ထဲ park လုပ်ကာ `from_idle` ဖြင့် resume read လုပ်နိုင်ပြီး buffer byte များကျန်ရှိလျှင် `WouldBlock` ကို return လုပ်သည်။ Plaintext first read က `recv_managed()` ကို သုံးသည်။
- `CancelHub` က `pid % core_cnt` ဖြင့် `CancelReq` ကို session သားရှိသော core သို့ route လုပ်သည်။ `CancelRegistry` က 16-byte keyed MAC မှာသာ store လုပ်ပြီး `derive_cancel_secret` က `pid`, connection generation နှင့် protocol version အခြေခံ stateless key derive လုပ်နိုင်သည်။
- `Shutdown` က `watch_shutdown_with` နှင့် `hio::chan` close broadcast ဖြင့် wake လုပ်ပြီး `wait()` က polling interval မရှိ။
- Client က `connect_tcp` (Happy Eyeballs v2) နှင့် `connect_uds` dial ကို unified သုံးပြီး `PgReplClient` က outbound logical replication connection ကို ပေးစွမ်းသည်။

## အသုံးပြုပုံ

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Startup packet ပြီးနောက် protocol frame တစ်ခုချင်းကို echo လုပ်။
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Read request မရှိလျှင် write-back ကို immediate လုပ်ကာ delayed ACK ကို avoid လုပ်။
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

Multi-core runtime အတွက် `#[hio::main(core_cnt = 2, mode = "each")]` ကို အသုံးပြုပြီး core တစ်ခုချင်းစီက bind logic တစ်ခုတည်းကို execute လုပ်ကာ address ကို reuse လုပ်နိုင်သည်။ Full example ကို `examples/echo.rs` တွင် ကြည့်ပါ。

## Interface

### Listener

- `Listener::bind_tcp` — `bind_reused` ဖြင့် TCP bind လုပ်ပြီး core များစွာက address တစ်ခုတည်းကို bind လုပ်နိုင်သည်။
- `Listener::bind_uds` — Unix domain socket bind လုပ်ကာ `uds_path(port)` က PostgreSQL default path ကို give လုပ်သည်။
- `Listener::accept` — Connection accept လုပ်ပြီး လိုအပ်လျှင် `SSLRequest`/TLS negotiation ကို ပြီးဆုံးစေကာ `Incoming::Conn` သို့ `Incoming::Cancel` ကို return လုပ်သည်။
- `Listener::serve` — Session တစ်ခုချင်းကို inline handle လုပ်ပြီး concurrent sessions များကို `anydb_net::CoreServer` သို့ unified dispatch လုပ်သည်။
- `NetCfg` — Frame channel, TLS, `TlsMode`, cancellation routing, startup timeout နှင့် `TCP_NODELAY` (default enabled) ကို configure လုပ်သည်။ `tcp_defer_accept`, `keep_alive` နှင့် `tcp_user_timeout` ကို `TCP_DEFER_ACCEPT`, `TCP_KEEP*` နှင့် `TCP_USER_TIMEOUT` အား map လုပ်ပြီး default disabled ဖြစ်ကာ backend မsupport လျှင် debug log မှာသာ record လုပ်ပြီး accept ကို interrupt မလုပ်၊ `effective_tls_mode` က actual execution policy ကို give လုပ်သည်။
- Listener က `SO_RCVBUF`/`SO_SNDBUF` မset လုပ်ဘဲ receive/send buffer ကို kernel auto-tuning သို့ လွှဲပြောင်းသည်။

### Session

- `Conn::read_startup` — Startup packet ကို read လုပ်သည်။
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown` — frame type အလိုက် read/write။
- `PgStream::buffered_in` — Buffer done ဖြစ်ပြီး မconsume ခဲ့သေးသော request byte count။
- `PgStream::pending_out` — Flush မိတ်ဆွတ်ရသော response byte count။
- `Conn::into_idle` / `Conn::from_idle` — Idle connection dehydrate နှင့် restore။ `PgStream::into_idle` က send/receive buffer ကျန်ရှိလျှင် `Error::IdleWouldBlock` ကို return လုပ်သည်။

### TLS

- `TlsMode::{Disabled, Allow, Require}` — plaintext, mixed နှင့် mandatory TLS။ `Require` သည် plaintext startup ကို reject လုပ်ပြီး `28000` သို့ map လုပ်သည်。
- `TlsSource::pem` / `der`：သက်သေခံလက်မှတ်ရင်းမြစ်ဖြစ်ပြီး PEM ဖိုင် သို့မဟုတ် runtime တွင် ဖန်တီးထားသော DER ကို ပံ့ပိုးသည်။
- `TlsAcceptorSlot::new` / `with_pool`：ဤ core ၏ acceptor ကို တည်ဆောက်ပြီး shared buffer pool ကို မျှဝေသည်။
- `TlsAcceptorSlot::reload` / `install`：သက်သေခံလက်မှတ်ကို ပြန်လည်ဖတ်ရှုခြင်း သို့မဟုတ် အစားထိုးခြင်း။
- `TlsAcceptorSlot::arm_reload`：SIGHUP ဖြင့် အလိုအလျောက် hot-swap လုပ်သည်။

### ချုပ်ချေခြင်းနှင့် ရပ်တန်းခြင်း

- `CancelReq`：ပုံသေအလျား POD ဖြစ်ပြီး pid၊ လျှို့ဝှက်သော့အလျားနှင့် byte 256 ပါသော လျှို့ဝှက်သော့ buffer ကို သယ်ဆောင်သည်။ `new` က byte 4 မှ 256 အတွင်းဖြစ်ကြောင်း စစ်ဆေးပြီး `secret_slice` က အသုံးဝင်သော ရှေ့ပိုင်းကို ရယူသည်။
- `CancelHub::new`：core တစ်ခုစီအတွက် lock မပါသော inbox တစ်ခုစီ တည်ဆောက်သည်။
- `CancelHub::pid_for` / `owner_of` / `route`：pid အရ `CancelReq` အပြည့်အစုံကို ခွဲဝေ၊ သတ်မှတ်ပြီး လမ်းကြောင်းပြသည်။ `route_u32` က လျှို့ဝှက်သော့မပါသော ယခင်ခေါ်ဆိုမှုများနှင့် ကိုက်ညီသည်။
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：ဤ core ၏ session ကို မှတ်ပုံတင်ခြင်းနှင့် constant-time စစ်ဆေးခြင်းဖြစ်ပြီး entry တစ်ခုစီတွင် byte 16 MAC သာ သိမ်းဆည်းသည်။ `register_u32` က ယခင်ခေါ်ဆိုမှုများနှင့် ကိုက်ညီသည်။
- `CancelRegistry::register_derived` / `derive_cancel_secret`：`pid`၊ `conn_epoch` နှင့် protocol version အပေါ်အခြေခံ၍ stateless ဖြင့် `CancelKey` ကို ဖန်တီးသည်။ idle session များတွင် လျှို့ဝှက်သော့ကို သိမ်းဆည်းစရာမလိုပေ။
- `is_ktls_close_notify`：kTLS record boundary တွင် တွေ့ရသော `EIO` ကို ခွဲခြားသတ်မှတ်သည်။
- `serve_cancel`：session တည်ရှိသော core တွင် cancel request ကို process လုပ်ပြီး၊ validation မအောင်မြင်ပါက `AbortToken` ကို မtrigger ပါ။
- `Shutdown`：shared SIGINT/SIGTERM latch နှင့် shutdown broadcast ကို clone လုပ်ပြီး၊ `wait` သည် event-driven ဖြင့် စောင့်ဆိုင်းကာ၊ `trigger` သည် manual ဖြင့် trigger လုပ်သည်။

### Client

- `connect_tcp`：Happy Eyeballs v2၊ hostname ကို အရင် dual-stack resolve ပြီးမှ interleaved racing လုပ်သည်။
- `connect_uds` : နီးစပ်ဒေသ socket ကို dial လုပ်သည်။
- `dial`：`Endpoint` အရ unified selection။
- `ReplCfg`၊ `PgReplClient`：`replication=database` ဖြင့် start၊ SCRAM-SHA-256 auth၊ optional user-space TLS (key extraction မဖွင့်)၊ `start_replication` သည် `START_REPLICATION` ကို send ပြီး `CopyBothResponse` အထိ process၊ ထို့နောက် `XLogData`၊ `PrimaryKeepalive` နှင့် `StandbyStatusUpdate` များကို send/receive၊ `stream_mut` သည် အခြား replication command များအတွက် တစ်ခုတည်းသော frame channel ကို reuse လုပ်နိုင်စေသည်။

## Design highlights

Read buffer ကို `BufPool` မှ borrow လုပ်သည်။ First block သည် 4 KiB fixed၊ frame တစ်ခုသည် read 1-2 ကြိမ်အတွင်း ရောက်ပါက direct borrow လုပ်ပြီး per-frame copy မဖြစ်။ 64 KiB pool limit ကို ကျော်သော frame များကို heap buffer သို့ fallback လုပ်ပြီး capacity ကို current size ၏ 2 ဆအဖြစ် တိုး၊ read သည် amortized O(n)။ Fully consumed ဖြစ်ပြီးနောက် read block 4 ခုထက် များသော buffer ကို release၊ write buffer ကို flush ပြီးချင်း return၊ idle connection များသည် user-space buffer မသုံးစွဲ။

Write side တွင် frame အလိုက် batch accumulate လုပ်သည်။ Batch သည် first segment capacity ကို ကျော်ပါက second segment ကို open၊ first segment တစ်ခုလုံးကို ပိုကြီးသော buffer ထဲသို့ copy မလုပ်တော့။ Flush သည် `hio_buf::IoPair` ဖြင့် segment နှစ်ခုကို `writev` တစ်ကြ

TLS config ကို rustls သည် `Arc` ဖြင့် ချုပ်ဆိုထားပြီး၊ ၎င်းသည် ဤ crate ၏ တစ်ခုတည်းသော shared boundary ဖြစ်သည်။ ချိတ်ဆက်မှု ဖွင့်ပြီးနောက် core တစ်ခုစီတွင် `Rc<TlsAcceptor>` နှင့် `Rc<BufPool>` ကိုသာ ထားရှိသည်။

ဖျက်သိမ်းရန် request သည် မည်သည့် core သို့မဆို ရောက်ရှိနိုင်သည်၊ `CancelHub` သည် pid အရသာ inbox ကို ရွေးချယ်ပြီး lock မထည့်သွင်းပေ။ target core သည် constant-time comparison ဖြင့် 16-Byte MAC သို့မဟုတ် derived key ကို စစ်ဆေးပြီး၊ ဖြတ်သန်းမှသာ ယင်း core ၏ `AbortSource` က session ကို အသိပေးသည်။

direct TLS သည် `MSG_PEEK` ဖြင့် byte တစ်ခုကိုသာ peek လုပ်ပြီး receive queue ကို မစားသုံးပေ။ handshake၊ authentication နှင့် replication frame တို့သည်လည်း တစ်ခုတည်းသော `PgStream` နှင့် core တစ်ခုအလိုက် buffer pool ကို ပြန်လည်အသုံးပြုကြသည်။
