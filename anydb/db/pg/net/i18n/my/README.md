# anydb_pg_net

anydb ၏ ကွန်ရက် ဝင်ရောက်မှုအဆင့်—hio worker core တစ်ခုစီသည် TCP နှင့် Unix domain socket များကို သီးခြားစီ နားထောင်ပြီး PostgreSQL startup negotiation နှင့် TLS upgrade တို့ကို ပြီးစီးစေသည်။ ထို့ပြင် ပြန်လည်အသုံးပြုနိုင်သော framed stream များ၊ cross-core cancel routing နှင့် graceful shutdown လုပ်ဆောင်နိုင်စွမ်းတို့ကိုလည်း ပံ့ပိုးပေးသည်။

[hio](https://atomgit.com/net3/hio) ပေါ်တွင် အခြေခံထားသော single-core runtime ဖြစ်ပြီး hot path တွင် thread များအကြား state တစ်စုံတစ်ရာ မမျှဝေပါ။ shutdown ကို signal listener နှင့် zero-buffer close broadcast တို့က မောင်းနှင်သဖြင့် periodic polling မလိုအပ်ပါ။

## Features

- core တစ်ခုစီသည် `bind_reused` မှတစ်ဆင့် တူညီသော TCP လိပ်စာကို နားထောင်ပြီး kernel က connection များကို core တစ်ခုစီ၏ queue သို့ ဖြန့်ဝေပေးသည်။ တူညီသော interface က `/tmp/.s.PGSQL.<port>` ပုံစံရှိသော local socket များကိုလည်း ပံ့ပိုးသည်။
- startup packet သည် major version 3 ၏ minor version မည်သည့်အခြားအရာကိုမဆို လက်ခံသည်။ 3.2 ထက်မြင့်သော minor version များကို server က backoff ပြုစုပြီး `NegotiateProtocolVersion` ကို ပြန်ပို့မည်။ transport layer က အစောပိုင်းတွင်ပင် ပယ်ချမည် မဟုတ်ပါ။
- `SSLRequest` ကို နေရာတွင်ပင် [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) သို့ upgrade လုပ်မည်။ connection များသည် core တစ်ခုစီ၏ `NetCore::shared_pool()` buffer pool ကို မျှဝေအသုံးပြုသည်။
- ပထမ byte သည် `0x16` ဖြစ်ပါက direct TLS (`sslnegotiation=direct`) ဖြစ်သည်။ ဦးစွာ peek လုပ်၍ ယင်း byte များကို kernel ၏ receive queue တွင်ပင် ထားရှိစေပြီး TLS layer က ClientHello ကို prefix များ ချိတ်ဆက်စရာ မလို၊ `SSLRequest` ကို စောင့်စရာ မလိုဘဲ တိုက်ရိုက်ဖတ်ယူသည်။
- `hio` ၏ `tls` feature ကို ဖွင့်လိုက်သည့်အခါ traffic သည် kTLS မှတစ်ဆင့် ဖြတ်သန်းမည်။ handshake ပြီးစီးသည်နှင့် traffic key ကို kernel သို့ လွှဲပြောင်းပြီး user-space TLS state ကို သုညပြန်လည်သတ်မှတ်မည်။ kernel က record boundary (ဆန့်ကျင်ဘက်၏ `close_notify`) တွင် အစီရင်သော `-EIO` ကို သန့်ရှင်းသော EOF အဖြစ် normalize လုပ်မည်။
- `NetCfg::tls_mode` တွင် `Disabled`၊ `Allow` နှင့် `Require` ပါဝင်သည်။ certificate မဖော်ပြထားပါက `Allow` သည် `Disabled` သို့ downgrade လုပ်ကာ zero-certificate startup ကို ပံ့ပိုးပေးမည်။ plaintext `StartupMessage` အတွက် `Require` က SQLSTATE `28000` ကို ပြန်ပို့မည်။
- TLS certificate များကို `TlsAcceptorSlot` မှတစ်ဆင့် core တစ်ခုစီအလိုက် hot-swap လုပ်နိုင်သည်။ SIGHUP ကို ရရှိသည်နှင့် file ကို ပြန်ဖတ်မည်ဖြစ်သော်လည်း လုပ်ဆောင်နေဆဲ handshake များကမူ certificate အဟောင်းကို ဆက်လက်အသုံးပြုမည်။
- `PgStream` သည် ပထမဆုံးဖတ်သည့်အခါတွင်သာ buffer pool မှ 4 KiB block တစ်ခုကို ချေးယူသည်။ ပုံမှန် frame များကို မကူးယူပါ။ idle အခြေအနေတွင် read/write buffer တစ်စုံတစ်ရာ မထိန်းသိမ်းဘဲ idle wait သည် `AsyncReadable::readable()` ကိုသာ ဝန်းရံသည်။ timeout ဖြစ်ပါလည်း လုပ်ဆောင်နေဆဲ `io.read` ကို cancel မလုပ်ပါ။
- plaintext connection နှင့် kTLS connection နှစ်မျိုးစလုံးကို `into_idle` မှတစ်ဆင့် `IdleState` သို့ dehydrate လုပ်ပြီး `hio::idle::IdleTcpSet` တွင် park နိုင်သည်။ `from_idle` က နောက်ဆက်တွဲ read များကို ပြန်စေပြီး buffer တွင် byte များ ကျန်ရှိနေပါက `WouldBlock` ကို ပြန်ပို့သည်။ ပထမဆုံး plaintext read သည် `recv_managed()` မှတစ်ဆင့် ဖြတ်သန်းမည်။
- `CancelHub` က `pid % core_cnt` မှတစ်ဆင့် `CancelReq` ကို session core သို့ route လုပ်သည်။ `CancelRegistry` တွင် keyed 16-byte MAC သာ သိမ်းဆည်းထားပြီး `derive_cancel_secret` က `pid`၊ connection generation နှင့် protocol version မှ stateless ပုံစံဖြင့် key ကို derive လုပ်သည်။
- `Shutdown` ကို `watch_shutdown_with` နှင့် `hio::chan` ၏ close broadcast တို့က နိုးဆော်သည်။ `wait()` သည် polling interval မအသုံးပြုပါ။
- client တွင် `connect_tcp` (Happy Eyeballs v2) နှင့် `connect_uds` တို့၏ dialing logic ကို unified လုပ်ထားပြီး `PgReplClient` က outbound logical replication connection ကို ပံ့ပိုးပေးသည်။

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
    // ဖတ်စောင့်နေသော data မရှိပါက delay ack ရှောင်ရှားရန် ချက်ချင်းပြန်ရေးပါ။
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

multi-core runtime အတွက် `#[hio::main(core_cnt = 2, mode = "each")]` ကို အသုံးပြုပါ။ လိပ်စာကို မျှဝေနိုင်ရန် core တစ်ခုစီသည် တူညီသော binding logic ကို အကယ်၍ဆောင်မည်။ နမူနာအပြည့်အစုံကို `examples/echo.rs` တွင် ကြည့်ပါ။

## API

### ခြင်းစောင့်

- `Listener::bind_tcp`—`bind_reused` မှတစ်ဆင့် TCP ကို bind လုပ်သည်။ core အများအပြားက တူညီသော လိပ်စာကို bind နိုင်သည်။
- `Listener::bind_uds`—Unix domain socket ကို bind လုပ်သည်။ `uds_path(port)` က PostgreSQL ၏ default path ကို ဖန်တီးပေးသည်။
- `Listener::accept`: connection တစ်ခုကို လက်ခံပြီး လိုအပ်ပါက `SSLRequest`/TLS negotiation ကို ပြီးစေ့စေသည်၊ `Incoming::Conn` သို့မဟုတ် `Incoming::Cancel` ကို ပြန်လည်ပေးသည်။
- `Listener::serve`—session များကို အစဉ်လိုက် ကိုင်တွယ်သည်။ concurrent session များကို `anydb_net::CoreServer` သို့ unified dispatch လုပ်သည်။
- `NetCfg`—frame channel၊ TLS၊ `TlsMode`၊ cancel routing၊ startup timeout နှင့် `TCP_NODELAY` (default enable) တို့ကို configure လုပ်သည်။ `tcp_defer_accept`၊ `keep_alive` နှင့် `tcp_user_timeout` တို့သည် အသီးသီး `TCP_DEFER_ACCEPT`၊ `TCP_KEEP*` နှင့် `TCP_USER_TIMEOUT` နှင့် ကိုက်ညီပြီး default တွင် အားလုံး disable ဖြစ်သည်။ backend က option တစ်ခုကို မပံ့ပိုးပါက debug log သာ ရေးသားပြီး connection accept ကို မဖြတ်တောက်ပါ။ `effective_tls_mode` က အမှန်တကယ် အကျုံးဝင်သော policy ကို report လုပ်သည်။
- listener က `SO_RCVBUF`/`SO_SNDBUF` ကို မသတ်မှတ်ပါ။ receive နှင့် send buffer များကို kernel က auto-tune လုပ်မည်။

### Sessions

- `Conn::read_startup`—startup packet ကို ဖတ်ယူသည်။
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`—typed frame I/O ဖြစ်သည်။
- `PgStream::buffered_in`—buffered လုပ်ထားပြီး မကိုင်တွယ်ရသေးသော request byte အရေအတွက်။
- `PgStream::pending_out`—flush စောင့်နေသော response byte အရေအတွက်။
- `Conn::into_idle` / `Conn::from_idle`—idle connection state ကို extract လုပ်ပြီး ပြန်လည်ပြန်စေသည်။ send သို့မဟုတ် receive buffer တွင် residual data ကျန်ရှိနေပါက `PgStream::into_idle` က `Error::IdleWouldBlock` ကို ပြန်ပို့သည်။

### TLS

- `TlsMode::{Disabled, Allow, Require}`—plaintext၊ mixed နှင့် TLS-only များ ဖြစ်သည်။ `Require` က plaintext startup ကို reject လုပ်ပြီး `28000` သို့ map လုပ်သည်။
- `TlsSource::pem` / `der`: certificate source ဖြစ်ပြီး PEM file များ သို့မဟုတ် runtime တွင် ဖန်တီးထားသော DER များကို ထောက်ပံ့သည်။
- `TlsAcceptorSlot::new` / `with_pool`။ဒီ core အတွက် TLS acceptor ကို ဖန်တီးပြီး buffer pool ကို မျှဝေတင်ရှိသည်။
- `TlsAcceptorSlot::reload` / `install`။ထပ်မံ load လုပ်သို့မဟုတ် certificate ကို အစားထိုးသည်။
- `TlsAcceptorSlot::arm_reload`။SIGHUP ရရှိပါက အလိုအလျောက် hot-replace လုပ်သည်။

### cancel လုပ်ခြင်းနှင့် close လုပ်ခြင်း

- `CancelReq`။သေချာသော size ရှိ POD ဖြစ်ပြီး pid၊ key length၊ 256 byte key buffer ပါဝင်သည်။`new` သည် 4 မှ 256 byte အထိ verify လုပ်ပြီး `secret_slice` သည် ထိရောက်သော prefix ကို ပြန်ပေးသည်။
- `CancelHub::new`။core တစ်ခုစီအတွက် lock-free inbox ကို ဖန်တီးသည်။
- `CancelHub::pid_for` / `owner_of` / `route`။pid နှင့် assign၊ locate၊ route လုပ်သည်၊ တစ်ပြည့်မြောက် `CancelReq` ကို။`route_u32` သည် legacy zero-key call နှင့် ချိတ်ဆက်သည်။
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`။ဒီ core မှာ session ကို register လုပ်ပြီး constant-time verification သုံးသည်။entry တစ်ခုချင်းစီက 16 byte MAC သာ store လုပ်သည်။`register_u32` သည် legacy call နှင့် ချိတ်ဆက်သည်။
- `CancelRegistry::register_derived` / `derive_cancel_secret`။stateless ဖြစ်ပြီး `pid`၊ `conn_epoch`၊ protocol version ကနေ `CancelKey` ကို derive လုပ်သည်။idle session အတွက် key ကို store လုပ်ရန် မလိုအပ်။
- `is_ktls_close_notify`။kTLS record boundary မှာ `EIO` ကို detect လုပ်သည်။
- `serve_cancel`။session ရှိနေသော core မှာ cancel request ကို process လုပ်သည်။verification မအောင်လျှင် `AbortToken` ကို trigger မလုပ်။
- `Shutdown`။မျှဝေထားသော SIGINT/SIGTERM latch နှင့် shutdown broadcast ကို clone လုပ်သည်။`wait` သည် event-driven ဖြင့် block လုပ်ပြီး `trigger` သည် manual ဖြင့် trigger လုပ်သည်။

### Client

- `connect_tcp`။Happy Eyeballs v2၊ dual-stack အတွက် အရင်က hostname ကို resolve လုပ်ပြီးမှ interleave လုပ်ကာ connection ဖွင့်သည်။
- `connect_uds`။local socket ကို connect လုပ်သည်။
- `dial`။`Endpoint` အခြေပြု ညီမျှ selection လုပ်သည်။
- `ReplCfg`၊ `PgReplClient`။`replication=database` ဖြင့် start လုပ်ပြီး SCRAM-SHA-256 auth သုံးသည်၊ userspace TLS ကို optional (key extraction မပါ)။`start_replication` သည် `START_REPLICATION` ကို send လုပ်ပြီး `CopyBothResponse` အထိ consume လုပ်သည်၊ ပြီးရင် `XLogData`၊ `PrimaryKeepalive`၊ `StandbyStatusUpdate` ကို exchange လုပ်သည်။`stream_mut` သည် replication command အခြားများက frame channel တစ်ခုတည်းကို reuse လုပ်နိုင်သည်။

## design highlight များ

read buffer ကို `BufPool` ကနေ lease လုပ်သည်။ပထမ block ကို 4 KiB သေချာထားပြီး၊ frame ကို read ၁-၂ ကြိမ်အတွင်း ရောက်လာပါက copy လိုအပ်ခြင်းမရှိဘဲ တိုက်ရိုက် borrow လုပ်နိုင်သည်။64 KiB pool limit ကို ကျော်လွန်သော frame ကို heap buffer သို့ fallback လုပ်ပြီး၊ capacity သည် ပထမ size အပေါ်အခြေခံ နှစ်ဆစပ် တိုးကြီးသည်၊ read ၏ amortized complexity သည် O(n) ဖြစ်သည်။တစ်ပြည့် consume လုပ်ပြီးသော်က 4 read block ကို ကျော်လွန်သော buffer ကို free လုပ်သည်။write buffer ကို flush ပြီးလျှင် အမြန်နီးနား ပြန်လည်ပေးသည်၊ idle connection မှာ userspace buffer မည်သည့်အရာမှ မသိမ်းထား။

write ကို frame batch ဖြင့် process လုပ်သည်။batch သည် ပထမ segment capacity ကို ကျော်လွန်ပါက ပထမ segment ကို ပိုကြီးသော buffer သို့ copy မလုပ်ဘဲ နှစ်မြောက် segment ကို ဖွင့်သည်။flush operation သည် `hio_buf::IoPair` ကြားသို့ segment နှစ်ခုလုံးကို `writev` တစ်ကြိမ်တည်းအတွက် ပေးစေသည်၊ သို့ဖြစ်၍ pipelined response များသည် system call တစ်ကြိမ်တည်းဖြင့် ပုံမှန်ပြီးစီးနိုင်သည်။

TLS configuration ကို rustls သည် `Arc` ဖြင့် hold လုပ်သည်—ဒီ crate မှာ shared boundary ဖြစ်သည့် အတစ်ခုတည်း။connection ဖွင့်ပြီးသော်က၊ core တစ်ခုစီက `Rc<TlsAcceptor>` နှင့် `Rc<BufPool>` သာ hold လုပ်သည်။

cancel request သည် core မည်သည့်တစ်ခုမှ ရောက်နိုင်သည်။`CancelHub` သည် pid သက်သက်နှင့် inbox ကို ရွေးချယ်ပြီး lock မည်သည့်တစ်ခုမှ မထည့်သွင်း။target core သည် constant-time comparison ဖြင့် 16 byte MAC သို့မဟုတ် derived key ကို verify လုပ်ပြီး၊ verify အောင်မှသာ ထို core ၏ `AbortSource` ဖြင့် session ကို notify လုပ်သည်။

direct TLS သည် `MSG_PEEK` ကို သုံးပြီး byte တစ်လုံးတည်းကို probe လုပ်သော်လည်း receive queue ကို မသုံးစွဲရ။handshake၊ authentication၊ replication frame အားလုံးက `PgStream` တစ်ခုတည်းနှင့် core တစ်ခုစီရ buffer pool ကို reuse လုပ်သည်။
