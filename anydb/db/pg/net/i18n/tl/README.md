# anydb_pg_net

Network access layer ng anydb: bawat hio worker core ay hiwalay na nakikinig sa mga TCP at Unix domain socket, natutulungan ang PostgreSQL startup negotiation at TLS upgrade, at nagbibigay ng muling-magamit na framed stream, cross-core cancellation routing, at graceful shutdown capability.

Single-core runtime na nakabatay sa [hio](https://atomgit.com/net3/hio); sa hot path, hindi ginagawa ng mga thread na ihihatid na shared state. Ang shutdown ay pinapatakbo ng signal listening at zero-buffer close broadcast—hindi kailangan ng periodic polling.

## Mga Tampok

- Bawat core ay nakikinig sa parehong TCP address gamit ang `bind_reused`; ipinamamahagi ng kernel ang mga koneksyon sa mga queue ng bawat core. Sinusuportahan din ng parehong interface ang mga lokal na socket na tulad ng `/tmp/.s.PGSQL.<port>`.
- Tinatanggap ng startup packet ang anumang minor version ng major version 3; ang mga minor version na mas mataas sa 3.2 ay ipinapasa sa server para sa fallback, at magpapadala ang server ng `NegotiateProtocolVersion`. Hindi tinatanggi nang maaga ng transport layer.
- Ang `SSLRequest` ay inu-upgrade in-place sa [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); ibinabahagi ng koneksyon ang `NetCore::shared_pool()` buffer pool ng bawat core.
- Kapag ang unang byte ay `0x16`, ito ay direct TLS (`sslnegotiation=direct`): magsasagawa muna ng peek para manatili ang mga byte na ito sa kernel receive queue; direktang babasahin ng TLS layer ang ClientHello nang hindi kailangang mag-join ng prefix o maghintay ng `SSLRequest`.
- Kapag naka-enable ang `tls` feature ng `hio`, dadaan sa kTLS ang traffic: pagkatapos ng handshake, ipapasa ang traffic key sa kernel at i-zero out ang user-space TLS state; ang `-EIO` na iniuulat ng kernel sa record boundary (sa `close_notify` ng kabilang panig) ay i-normalize bilang malinis na EOF.
- Nagbibigay ang `NetCfg::tls_mode` ng `Disabled`, `Allow`, at `Require`: kapag walang naka-configure na certificate, ang `Allow` ay magde-degrade sa `Disabled` para suportahan ang zero-certificate startup; para sa plaintext `StartupMessage`, magbabalik ang `Require` ng SQLSTATE `28000`.
- Ang mga TLS certificate ay maaaring i-hot-swap bawat core gamit ang `TlsAcceptorSlot`; pinapagana ng SIGHUP ang muling pagbasa ng mga file, habang ang mga ongoing handshake ay patuloy na gumagamit ng lumang certificate.
- Uuwi lang ang `PgStream` ng isang 4 KiB block mula sa buffer pool sa unang pagbasa; hindi kinokopya ang mga ordinaryong frame. Kapag idle, wala itong hawak na anumang read/write buffer; ang idle wait ay nakakapalibot lang sa `AsyncReadable::readable()`, at hindi kinakansela ng timeout ang ongoing na `io.read`.
- Parehong maaaring i-dehydrate ang plaintext at kTLS connections gamit ang `into_idle` patungong `IdleState`, at ipahinto sa `hio::idle::IdleTcpSet`; ibabalik ng `from_idle` ang mga susunod na read, at magbabalik ng `WouldBlock` kung may natitirang bytes pa sa buffer. Ang unang plaintext read ay dadaan sa `recv_managed()`.
- Iro-route ng `CancelHub` ang `CancelReq` sa session core gamit ang `pid % core_cnt`; ang `CancelRegistry` ay nag-iimbak lang ng 16-byte na keyed MAC, habang ang `derive_cancel_secret` ay statelessly na nagde-derive ng key mula sa `pid`, connection generation, at protocol version.
- Ang `Shutdown` ay ginigising ng `watch_shutdown_with` at ng `hio::chan` close broadcast; hindi gumagamit ng polling interval ang `wait()`.
- Pinag-isa ng client ang dialing logic ng `connect_tcp` (Happy Eyeballs v2) at `connect_uds`; nagbibigay ang `PgReplClient` ng outbound logical replication connection.

## Paggamit

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Ine-echo ang bawat protocol frame pagkatapos ng startup packet.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Kapag walang data na hinihintay basahin, isulat agad pabalik para maiwasan ang delayed acknowledgment.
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

Para sa multi-core runtime, gamitin ang `#[hio::main(core_cnt = 2, mode = "each")]`; ang bawat core ay isinasagawa ang kaparehong binding logic upang magbahagi ng address. Tingnan ang `examples/echo.rs` para sa kumpletong halimbawa.

## API

### Pakikinig

- `Listener::bind_tcp`: I-bind ang TCP gamit ang `bind_reused`; maaaring mag-bind ang maraming core sa iisang address.
- `Listener::bind_uds`: I-bind ang Unix domain socket; ang `uds_path(port)` ay gumagawa ng default na path ng PostgreSQL.
- `Listener::accept`: tumatanggap ng koneksyon at kinukumpleto ang negosasyon ng SSLRequest/TLS kung kinakailangan, na nagbabalik ng `Incoming::Conn` o `Incoming::Cancel`.
- `Listener::serve`: Nag-o-process ng bawat session ayon sa pagkakasunod; ang mga concurrent session ay ina-dispatch nang iisang paraan sa `anydb_net::CoreServer`.
- `NetCfg`: Nagko-configure ng frame channel, TLS, `TlsMode`, cancellation routing, startup timeout, at `TCP_NODELAY` (naka-enable bilang default); ang `tcp_defer_accept`, `keep_alive`, at `tcp_user_timeout` ay tumutugma sa `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, at `TCP_USER_TIMEOUT`, at lahat ay naka-off bilang default—kung hindi sinusuportahan ng backend ang isang opsyon, magtatala lamang ito ng debug log nang hindi pinipigil ang pagtanggap ng koneksyon; iniuulat ng `effective_tls_mode` ang aktwal na nagkabisang policy.
- Hindi itinatag ng listener ang `SO_RCVBUF`/`SO_SNDBUF`; ipinagpatuloy ang receive at send buffer sa awtomatikong pag-tune ng kernel.

### Mga session

- `Conn::read_startup`: Binabasa ang startup data packet.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O ng mga typed frame.
- `PgStream::buffered_in`: Bilang ng request byte na na-buffer na ngunit hindi pa naproseso.
- `PgStream::pending_out`: Bilang ng response byte na naghihintay ng flush.
- `Conn::into_idle` / `Conn::from_idle`: Kinukuha at ibinabalik ang idle connection state; kung may natitirang data pa sa send o receive buffer, ibinabalik ng `PgStream::into_idle` ang `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: plaintext, mixed, at forced TLS; tinatanggihan ng `Require` ang plaintext startup at ini-map ito sa `28000`.
- `TlsSource::pem` / `der`: pinagmumulan ng certificate, sumusuporta sa mga PEM file o DER na nabuo sa runtime.
- `TlsAcceptorSlot::new` / `with_pool`: Gumagawa ng TLS acceptor para sa core na ito, na nagbabahagi ng buffer pool.
- `TlsAcceptorSlot::reload` / `install`: Muling naglo-load o pumapalit ng mga sertipiko.
- `TlsAcceptorSlot::arm_reload`: Awtomatikong nagsasagawa ng hot-replace kapag nakatanggap ng SIGHUP.

### Pagkansela at Pagsasara

- Isang POD na may takdang laki, na naglalaman ng pid, haba ng key, at 256-byte na key buffer; sinusuri ng `new` ang 4 hanggang 256 na byte, at ibinabalik ng `secret_slice` ang valid na prefix.
- `CancelHub::new`: Gumagawa ng lock-free na inbox para sa bawat core.
- `CancelHub::pid_for` / `owner_of` / `route`: Nagtatalaga, naghahanap, at nagro-route ng kumpletong `CancelReq` batay sa pid; ang `route_u32` ay compatible sa lumang tawag na walang key.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Nagrerehistro ng session sa kasalukuyang core gamit ang constant-time na pagpapatunay; 16-byte na MAC lang ang iniimbak ng entry; ang `register_u32` ay compatible sa lumang tawag.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Walang state na nagde-derive ng `CancelKey` mula sa `pid`, `conn_epoch`, at bersyon ng protocol; hindi kailangang mag-imbak ng key para sa mga idle na session.
- `is_ktls_close_notify`: Nakakadetect ng `EIO` sa mga boundary ng kTLS record.
- `serve_cancel`: Pinoproseso ang mga request sa pagkansela sa core kung nasaan ang session; ang bigong pagpapatunay ay hindi nagti-trigger ng `AbortToken`.
- Kinokopya ang shared na SIGINT/SIGTERM latch at broadcast para sa pagsasara; ang `wait` ay nagba-block gamit ang event-driven na paraan, habang ang `trigger` ay manu-manong nagti-trigger nito.

### Client

- `connect_tcp`: Happy Eyeballs v2—una, nireresolve ang hostname para suportahan ang dual stack, pagkatapos ay itinatayo ang mga koneksyon nang mag-alternate.
- `connect_uds`: Kumokonekta sa isang lokal na socket.
- Pumipili nang pantay batay sa `Endpoint`.
- Inilulunsad gamit ang `replication=database`, gumagamit ng SCRAM-SHA-256 na authentication, at may opsyonal na user-space TLS (hindi kasama ang key extraction); ipinapadala ng `start_replication` ang `START_REPLICATION` at kinokonsumo hanggang sa `CopyBothResponse`, pagkatapos ay nagpapalitan ng `XLogData`, `PrimaryKeepalive`, at `StandbyStatusUpdate`; pinapayagan ng `stream_mut` ang ibang mga command sa replication na muling gamitin ang parehong frame channel.

## Mga Tampok ng Disenyo

Ang mga read buffer ay inuupa mula sa `BufPool`: ang unang block ay nakatakda sa 4 KiB; kung darating ang frame sa loob ng isa o dalawang read, direktang ito'y uupahan nang hindi na kailangang kopyahin bawat frame. Ang mga frame na lumalampas sa 64 KiB na limitasyon ng pool ay babalik sa heap buffer, kung saan dodoblehin ang kapasidad batay sa kasalukuyang laki, at ang amortized complexity ng pagbasa ay O(n); matapos ganap na maubos, ilalabas ang mga buffer na lampas sa 4 na read block. Agad na ibinabalik ang mga write buffer pagkatapos ng flush, at walang user-space buffer na pinapanatili para sa mga idle na koneksyon.

Ang mga write ay pinoproseso nang batch ayon sa frame. Kapag lumampas ang batch sa kapasidad ng unang segment, bubuksan ang pangalawang segment sa halip na kopyahin ang buong unang segment sa mas malaking buffer; sa pamamagitan ng `hio_buf::IoPair`, ipinapasa ng flush operation ang parehong segment sa iisang `writev`, kaya karaniwang isang system call lang ang kailangan para sa pipelined na tugon.

Ang TLS configuration ay hawak ng rustls gamit ang `Arc`—ito lang ang tanging shared boundary sa crate na ito; matapos maitatag ang koneksyon, bawat core ay nagpapanatili na lang ng `Rc<TlsAcceptor>` at `Rc<BufPool>`.

Ang mga request sa pagkansela ay maaaring mapunta sa anumang core; pinipili lang ng `CancelHub` ang inbox batay sa pid nang hindi nagdadala ng anumang lock. Pinapatunayan ng target na core ang 16-byte na MAC o ang derived key gamit ang constant-time na paghahambing, at ipinapaalam lamang nito sa session sa pamamagitan ng `AbortSource` ng core na iyon kapag matagumpay ang pagpapatunay.

Ginagamit ng direktang TLS ang `MSG_PEEK` para suriin ang isang byte nang hindi kumokonsumo ng data sa receive queue; ang handshake, authentication, at mga replication frame ay parehong gumagamit ng `PgStream` at ng buffer pool bawat core.
