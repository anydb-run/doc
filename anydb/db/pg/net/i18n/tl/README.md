# anydb_pg_net

Layer ng network access ng anydb: bawat hio worker core ay independiyenteng nakikinig sa TCP at Unix domain sockets, pinupugay ang negosasyon sa pagsisimula ng PostgreSQL at TLS upgrade, at nag-aalok ng mga reusable na framed stream, cross-core cancel routing, at maayos na pag-shutdown.

Isang single-core runtime na nakabatay sa [hio](https://atomgit.com/net3/hio); ang mga hot path ay walang state na pinagsasaluhan sa pagitan ng mga thread. Pinapatakbo ang shutdown ng mga signal watch at isang zero-buffer na close broadcast—walang periodic polling.

## Mga Tampok

- Bawat core ay nakikinig sa parehong TCP address gamit ang `bind_reused`; pinamamahagi ng kernel ang mga koneksyon sa mga per-core queue. Sinusuportahan din ng parehong interface ang mga local socket na may format na `/tmp/.s.PGSQL.<port>`.
- Tinatanggap ng startup packet ang anumang minor version ng major version 3; ang mga minor version na higit sa 3.2 ay ipinapasa sa server para sa fallback, na nagpapadala ng `NegotiateProtocolVersion`. Hindi itinatanggihan nang maaga ng transport layer.
- Ang `SSLRequest` ay nag-a-upgrade sa mismo sa [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); pinagsasaluhan ng mga koneksyon ang per-core `NetCore::shared_pool()` buffer pool.
- Kapag ang unang byte ay `0x16`, aktibo ang direct TLS (`sslnegotiation=direct`): titingnan muna ang unang byte para manatili ang mga ito sa kernel receive queue; babasahin ng TLS layer ang ClientHello nang direkta nang walang prefix stitching o paghihintay sa `SSLRequest`.
- Kapag naka-enable ang `tls` feature ng `hio`, dumadaan ang traffic sa kTLS: pagkatapos makumpleto ang handshake, ipinapasa ang mga traffic key sa kernel at pinapa-zero ang user-space TLS state; ang `-EIO` na iniuulat ng kernel sa mga record boundary (peer `close_notify`) ay ginagawang malinis na EOF.
- Nag-aalok ang `NetCfg::tls_mode` ng `Disabled`, `Allow`, at `Require`: kapag walang naka-configure na sertipiko, nagdadating sa `Disabled` ang `Allow`, na nagpapahintulot sa pagsisimula nang walang sertipiko; ang `Require` ay nagbabalik ng SQLSTATE `28000` para sa isang plaintext na `StartupMessage`.
- Ang mga TLS certificate ay maaaring palitan nang hot-swapped sa bawat core gamit ang `TlsAcceptorSlot`; pinapatakbo ng SIGHUP ang muling pagbabasa ng file habang ipinagpapatuloy ang mga kasalukuyang handshake gamit ang lumang sertipiko.
- Ang `PgStream` ay humihiram lamang ng 4 KiB na block mula sa buffer pool sa unang read; hindi kinokopya ang mga normal na frame. Walang read/write buffer na hawak kapag idle; ang idle wait ay pumapalibot lamang sa `AsyncReadable::readable()`, at hindi kinakansela ng timeout ang isang kasalukuyang `io.read`.
- Parehong maaaring i-dehydrate ang plaintext at kTLS na mga koneksyon sa `IdleState` gamit ang `into_idle` at i-park sa `hio::idle::IdleTcpSet`; ipinagpapatuloy ng `from_idle` ang mga susunod na read at nagbabalik ng `WouldBlock` kapag may natitirang buffered bytes. Ang unang plaintext read ay dumadaan sa `recv_managed()`.
- `CancelHub` ay nagdirerekt ng `CancelReq` sa core ng session gamit ang `pid % core_cnt`; ang `CancelRegistry` ay nag-iimbak lamang ng 16-byte na keyed MAC, at ang `derive_cancel_secret` ay kumukuha ng mga key nang stateless mula sa `pid`, henerasyon ng koneksyon, at bersyon ng protocol.
- Ginigising ang `Shutdown` ng `watch_shutdown_with` at ng broadcast sa pagsasara ng `hio::chan`; hindi gumagamit ng polling interval ang `wait()`.
- Pinag-iisa ng client ang pag-dial sa `connect_tcp` (Happy Eyeballs v2) at `connect_uds`; nagbibigay ang `PgReplClient` ng mga outbound na koneksyon para sa logical replication.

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
    // Agad na nagsusulat pabalik kapag walang nakabinbing read, para maiwasan ang naantalang ACK.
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

Para sa mga multi-core runtime, gamitin ang `#[hio::main(core_cnt = 2, mode = "each")]`; pinapatakbo ng bawat core ang iisang bind logic para maibahagi ang address. Tingnan ang `examples/echo.rs` para sa kumpletong halimbawa.

## API

### Pakikinig

- `Listener::bind_tcp`: nagbi-bind ng TCP gamit ang `bind_reused`; maaaring mag-bind ang maraming core sa iisang address.
- `Listener::bind_uds`: nagbi-bind ng Unix domain socket; ibinibigay ng `uds_path(port)` ang default na path ng PostgreSQL.
- `Listener::accept`: tumatanggap ng koneksyon at kinukumpleto ang negosasyon ng SSLRequest/TLS kung kinakailangan, na nagbabalik ng `Incoming::Conn` o `Incoming::Cancel`.
- `Listener::serve`: pinangangasiwaan ang bawat session nang inline; ang mga sabay-sabay na session ay pantay na ipinapadala sa `anydb_net::CoreServer`.
- `NetCfg`: nagko-configure ng mga frame channel, TLS, `TlsMode`, pag-route ng cancel, startup timeout, at `TCP_NODELAY` (naka-enable sa default); ang `tcp_defer_accept`, `keep_alive`, at `tcp_user_timeout` ay tumutugma sa `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, at `TCP_USER_TIMEOUT` ayon sa pagkakasunod-sunod, lahat ay naka-off sa default—kung hindi sinusuportahan ng backend ang isang opsyon, may naitatalang debug log nang hindi naaantala ang mga accept; ipinapakita ng `effective_tls_mode` ang aktwal na patakaran ng pagpapatupad.
- Hindi nagtatakda ang mga listener ng `SO_RCVBUF`/`SO_SNDBUF`; ang mga receive at send buffer ay ipinapaubaya sa awtomatikong pag-tune ng kernel.

### Mga session

- `Conn::read_startup`: binabasa ang startup packet.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: typed frame I/O.
- `PgStream::buffered_in`: bilang ng mga request byte na naka-buffer ngunit hindi pa nagagamit.
- `PgStream::pending_out`: bilang ng mga response byte na naghihintay na i-flush.
- `Conn::into_idle` / `Conn::from_idle`: i-dehydrate at ibalik ang mga idle connection; ang `PgStream::into_idle` ay nagbabalik ng `Error::IdleWouldBlock` kapag mayroon pang laman ang send o receive buffer.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: plaintext, mixed, at ipinatupad na TLS; tinatanggihan ng `Require` ang plaintext startup at ini-map sa `28000`.
- `TlsSource::pem` / `der`: pinagmumulan ng certificate, sumusuporta sa mga PEM file o DER na nabuo sa runtime.
- `TlsAcceptorSlot::new` / `with_pool`: lumikha ng isang acceptor para sa core na ito, na nagbabahagi ng isang buffer pool.
- `TlsAcceptorSlot::reload` / `install`: i-reload o palitan ang certificate.
- `TlsAcceptorSlot::arm_reload`: awtomatikong hot-replacement kapag natanggap ang SIGHUP.

### Pagkansela at pag-shutdown

- `CancelReq`: isang fixed-size POD na naglalaman ng pid, haba ng key, at isang 256-byte na key buffer; binibigyang-balidasyon ng `new` ang 4 hanggang 256 na byte, at ibinabalik ng `secret_slice` ang valid na prefix.
- `CancelHub::new`: lumikha ng isang lock-free inbox para sa bawat core.
- `CancelHub::pid_for` / `owner_of` / `route`: maglaan, hanapin, at i-route ang isang kumpletong `CancelReq` ayon sa pid; ang `route_u32` ay tugma sa mga lumang tawag na walang key.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: irehistro ang isang session sa core na ito gamit ang constant-time na pagbalidasyon; ang mga entry ay nag-iimbak lamang ng 16-byte na MAC; ang `register_u32` ay tugma sa mga lumang tawag.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: walang state na mag-derive ng isang `CancelKey` mula sa `pid`, `conn_epoch`, at bersyon ng protocol; hindi kailangang mag-imbak ng mga key ang mga idle session.
- `is_ktls_close_notify`: matukoy ang `EIO` sa mga hangganan ng kTLS record.
- `serve_cancel`: kunin ang mga cancellation request sa core kung saan matatagpuan ang session; ang mga pagkabigo sa pagbalidasyon ay hindi nagti-trigger ng `AbortToken`.
- `Shutdown`: i-clone ang shared na SIGINT/SIGTERM latch at ang broadcast para sa shutdown; ang `wait` ay nagba-block nang event-driven, habang ang `trigger` ay nagsisimula nang mano-mano.

### Client

- `connect_tcp`: Happy Eyeballs v2, nireresolba muna ang hostname para sa dual-stack, pagkatapos ay pinagsasalitan ang mga koneksyon.
- `connect_uds`: kumonekta sa isang lokal na socket.
- `dial`: pumili nang pantay-pantay batay sa `Endpoint`.
- `ReplCfg`, `PgReplClient`: magsisimula sa `replication=database`, SCRAM-SHA-256 na pagpapatunay, at opsyonal na TLS sa user-space (nang walang pagkuha ng susi); ipinapadala ng `start_replication` ang `START_REPLICATION` at kumokonsumo ng hanggang `CopyBothResponse`, pagkatapos ay nagpapalitan ng `XLogData`, `PrimaryKeepalive`, at `StandbyStatusUpdate`; pinapayagan ng `stream_mut` ang ibang mga command sa replication na muling gamitin ang parehong frame channel.

## Mga tampok ng disenyo

Ang mga read buffer ay hinuhiram mula sa `BufPool`: ang unang block ay nakapirmi sa 4 KiB, at kapag dumating ang isang frame sa loob ng isa o dalawang pagbasa, direktang hihiramin ito nang walang pagkopya sa bawat frame. Ang mga frame na lumalampas sa 64 KiB na limitasyon ng pool ay babalik sa isang heap buffer, kung saan dodoblehin ang kapasidad batay sa kasalukuyang laki at ang mga pagbasa ay magkakaroon ng amortized O(n); pagkatapos ng buong pagkonsumo, ang mga buffer na higit sa 4 na read block ay ilalabas. Agad na ibinabalik ang mga write buffer pagkatapos ng flush, at ang mga idle na koneksyon ay hindi nagpapanatili ng anumang buffer sa user-space.

Ang mga pagsulat ay pinagsasama-sama bawat frame. Kapag lumampas ang isang batch sa kapasidad ng unang segment, magbubukas ng pangalawang segment sa halip na kopyahin ang buong unang segment sa isang mas malaking buffer; ipinapasa ng flush ang parehong segment sa isang solong `writev` sa pamamagitan ng `hio_buf::IoPair`, kaya karaniwang nagreresulta sa isang system call ang mga pipelined na tugon.

Ang mga konfigurasyon ng TLS ay pinapanatili ng rustls sa likod ng isang `Arc`—ang tanging shared boundary sa crate na ito; pagkatapos maitatag ang koneksyon, ang bawat core ay nagpapanatili lamang ng `Rc<TlsAcceptor>` at `Rc<BufPool>`.

Maaaring dumating ang mga kahilingan sa pagkansela sa anumang core; pinipili ng `CancelHub` ang isang inbox batay lamang sa pid, nang walang anumang lock. Pinapatunayan ng target na core ang isang 16-byte na MAC o derived key sa pamamagitan ng constant-time na paghahambing, at pagkatapos lamang ng pagpapatunay ipinapaalam ng `AbortSource` ng core na ito sa session.

Ginagamit ng direktang TLS ang `MSG_PEEK` upang suriin ang isang byte nang hindi kinokonsumo ang receive queue; ang mga handshake, pagpapatunay, at mga frame ng replication ay lahat muling gumagamit ng parehong `PgStream` at per-core buffer pool.
