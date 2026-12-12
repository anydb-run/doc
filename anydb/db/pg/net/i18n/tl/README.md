# anydb_pg_net

Lapisan ng network access ng anydb: bawat hio na worker core ay mag-isa sa pag-listen sa mga TCP at Unix domain socket, tinatapos ang PostgreSQL na startup negotiation at TLS upgrade, at nagbibigay ng reusable na frame-stream, cross-core cancellation routing, at graceful shutdown.

Nakabase sa [hio](https://atomgit.com/net3/hio) na single-core runtime, hindi nagbabahagi ng state sa pagitan ng mga thread ang hot path. Ang shutdown ay pinapatakbo ng signal watch at zero-buffer close broadcast, nang walang timed polling.

## Mga feature

- Bawat core ay gumagamit ng `bind_reused` para makinig sa parehong TCP address; ipinapamahagi ng kernel ang mga koneksyon sa mga queue ng bawat core. Sinusuportahan din ng parehong interface ang mga lokal na socket sa format na `/tmp/.s.PGSQL.<port>`.
- Tinatanggap ng startup packet ang anumang minor version ng major version 3; ang mga minor version na mas mataas sa 3.2 ay ipinapasa sa server para sa fallback at pagpapadala ng `NegotiateProtocolVersion`, at hindi ito agad tinatanggihan ng transport layer.
- Ang `SSLRequest` ay inu-upgrade nang in-place sa [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), at ibinabahagi ng koneksyon ang `NetCore::shared_pool()` buffer pool ng current core.
- Kapag ang unang byte ay `0x16`, pinoproseso ito bilang direct TLS (`sslnegotiation=direct`): unang nagsasagawa ng peek probe, ang mga byte ay nananatili sa receive queue ng kernel; direktang binabasa ng TLS layer ang ClientHello nang hindi na kailangang mag-join ng prefix o maghintay ng `SSLRequest`.
- Kapag naka-enable ang `tls` feature ng `hio`, ginagamit ang kTLS: pagkatapos ng handshake, agad na ipinapasa ang traffic key sa kernel at nire-reset sa zero ang user-space TLS state; ang `-EIO` (peer na `close_notify`) na iniuulat ng kernel sa record boundary ay ginagawang normal na EOF.
- Nagbibigay ang `NetCfg::tls_mode` ng `Disabled`, `Allow`, at `Require`: kapag walang naka-configure na sertipiko, ang `Allow` ay nagde-degrade sa `Disabled` at maaaring mag-startup nang walang sertipiko; ang `Require` ay nagbabalik ng SQLSTATE `28000` para sa plaintext na `StartupMessage`.
- Ang TLS certificate ay maaaring palitan nang hot-swap sa isang core gamit ang `TlsAcceptorSlot`; pinapagana ng SIGHUP ang muling pagbasa ng file, habang ang mga kasalukuyang handshake ay ipinagpapatuloy ang paggamit ng lumang sertipiko.
- Uuupa lang ang `PgStream` ng 4 KiB na block mula sa buffer pool sa unang pagbasa; hindi kinokopya ang mga normal na frame. Kapag idle, hindi nito hawak ang read/write buffer; ang idle wait ay sumasaklaw lang sa `AsyncReadable::readable()`, at hindi kinakansela ng timeout ang kasalukuyang `io.read`.
- Ang mga plaintext at kTLS na koneksyon ay maaaring i-dehydrate gamit ang `into_idle` na `IdleState` at i-park sa `hio::idle::IdleTcpSet`; ibinabalik ng `from_idle` ang susunod na pagbasa, at kung mayroon pang na-buffer na byte, magbabalik ito ng `WouldBlock`. Ang unang pagbasa sa plaintext ay dumadaan sa `recv_managed()`.
- Irinoroute ng `CancelHub` ang `CancelReq` sa core kung saan nakaupo ang session gamit ang `pid % core_cnt`; ang `CancelRegistry` ay nagpapanatili lang ng 16-byte na keyed MAC, at kayang mag-derive nang stateless ang `derive_cancel_secret` ng key batay sa `pid`, connection generation, at protocol version.
- Ginigising ang `Shutdown` ng `watch_shutdown_with` at ng `hio::chan` close broadcast; walang itinakdang polling interval ang `wait()`.
- Parehong gumagamit ang client ng `connect_tcp` (Happy Eyeballs v2) at `connect_uds` para sa dialing; nagbibigay ang `PgReplClient` ng outbound logical replication connection.

## Paggamit

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// I-echo ang bawat protocol frame pagkatapos ng startup packet.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Kapag walang pending na read request, isulat agad pabalik para maiwasan ang delayed ACK.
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

Sa multi-core runtime, gumamit ng `#[hio::main(core_cnt = 2, mode = "each")]`; sapat na ang pagsasagawa ng parehong binding logic sa bawat core para muling magamit ang address. Tingnan ang `examples/echo.rs` para sa kumpletong halimbawa.

## Mga interface

### Listening

- `Listener::bind_tcp`: nagba-bind sa TCP gamit ang `bind_reused`; maaaring mag-bind ang maraming core sa parehong address.
- `Listener::bind_uds`: nagba-bind sa Unix domain socket; ibinibigay ng `uds_path(port)` ang default na path ng PostgreSQL.
- `Listener::accept`: tumatanggap ng koneksyon at, kung kinakailangan, tinatapos ang `SSLRequest`/TLS negotiation; nagbabalik ng `Incoming::Conn` o `Incoming::Cancel`.
- `Listener::serve`: inline na pinoproseso ang bawat session; ang mga concurrent na session ay ipinapasa lahat sa `anydb_net::CoreServer` para sa scheduling.
- `NetCfg`: nagko-configure ng frame channel, TLS, `TlsMode`, cancellation routing, startup timeout, at `TCP_NODELAY` (naka-enable bilang default); ang `tcp_defer_accept`, `keep_alive`, at `tcp_user_timeout` ay tumutugma sa `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, at `TCP_USER_TIMEOUT` ayon sa pagkakasunod-sunod. Naka-disable ang mga ito bilang default; kung hindi suportado ng backend ang isang option, itatala lang ito sa debug log at hindi ititigil ang pagtanggap; ibinibigay ng `effective_tls_mode` ang aktwal na patakarang ipapatupad.
- Hindi nagtatakda ang listener ng `SO_RCVBUF`/`SO_SNDBUF`; ipinapaubaya ang receive at send buffer sa awtomatikong pag-optimize ng kernel.

### Mga session

- `Conn::read_startup`: binabasa ang startup packet.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: type-safe na pagbasa at pagsulat ng frame.
- `PgStream::buffered_in`: bilang ng mga na-buffer na ngunit hindi pa consumed na request byte.
- `PgStream::pending_out`: bilang ng mga response byte na naghihintay na ma-flush.
- `Conn::into_idle` / `Conn::from_idle`: pag-dehydrate at pag-restore ng idle na koneksyon; kung mayroon pang send o receive buffer, magbabalik ang `PgStream::into_idle` ng `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: plaintext, mixed, at mandatory TLS; tinatanggihan ng `Require` ang plaintext startup at ini-map ito sa `28000`.
- `TlsSource::pem` / `der`: Pinagmulan ng sertipiko; sumusuporta sa PEM file o sa DER na nabuo habang tumatakbo.
- `TlsAcceptorSlot::new` / `with_pool`: Gumagawa ng acceptor para sa core na ito; magbabahagi ng buffer pool.
- `TlsAcceptorSlot::reload` / `install`: Muling mabasa o mapalitan ang sertipiko.
- `TlsAcceptorSlot::arm_reload`: Awtomatikong hot-reload tuwing SIGHUP.

### Pagkansela at pag-shutdown

- `CancelReq`: Fixed-length na POD na naglalaman ng pid, haba ng susi, at 256-byte na key buffer; tinitiyak ng `new` na nasa 4 hanggang 256 bytes, kinukuha naman ng `secret_slice` ang valid na prefix.
- `CancelHub::new`: Gumagawa ng lock-free inbox para sa bawat core.
- `CancelHub::pid_for` / `owner_of` / `route`: Tinutukoy, hahanap, at naa-route ang buong `CancelReq` batay sa pid; ang `route_u32` ay may backward compatibility para sa lumang zero-key na tawag.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Pagpaparehistro ng session at constant-time validation sa core na ito; 16-byte na MAC lamang ang iniimbak bawat entry; ang `register_u32` ay may backward compatibility para sa lumang tawag.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Stateless na pag-derive ng `CancelKey` batay sa `pid`, `conn_epoch`, at bersyon ng protocol; hindi kailangang i-save ang susi para sa mga idle na session.
- `is_ktls_close_notify`: Kilalanin ang `EIO` na nagsisilbing boundary ng kTLS record.
- `serve_cancel`: Ubusin ang cancel request sa core kung nasaan ang session; ang bigong validation ay hindi mag-trip ang `AbortToken`.
- `Shutdown`: Kopyahin ang shared na SIGINT/SIGTERM latch at shutdown broadcast; ang `wait` ay event-driven na paghihintay, habang ang `trigger` ay manu-manong pagtiti-trigger.

### Mga client

- `connect_tcp`: Happy Eyeballs v2; unang i-resolve ang hostname gamit ang dual-stack, pagkatapos ay mag-interleave race.
- `connect_uds`: Dial sa lokal na socket.
- `dial`: Pumili nang magkakapare-pare batay sa `Endpoint`.
- `ReplCfg`, `PgReplClient`: Simulan gamit ang `replication=database` at SCRAM-SHA-256 authentication; opsyonal ang user-space TLS (hindi pinapagana ang key extraction); ipinapadala ng `start_replication` ang `START_REPLICATION` at kinukonsumo ang output hanggang `CopyBothResponse`, pagkatapos ay nagpapadala at tumatanggap ng `XLogData`, `PrimaryKeepalive`, at `StandbyStatusUpdate`; ginagamit ng `stream_mut` ang parehong frame channel para sa iba pang replication command.

## Mga pangunahing punto ng disenyo

Pinuputol ang read buffer mula sa `BufPool`: ang unang block ay fixed sa 4 KiB; kapag dumating ang isang frame sa loob ng isa o dalawang read, direktang hihiramin ito nang walang per-frame na kopya. Ang mga frame na lumalampas sa 64 KiB pool limit ay mag-fallback sa heap buffer, at ang kapasidad ay dadoblehin ayon sa kasalukuyang laki; ang pagbasa ay may amortized O(n); matapos maubos nang buo, ilalabas ang buffer na may higit sa 4 na read block; agad na ibabalik ang write buffer pagkatapos ng flush, at hindi kumakain ng user-space buffer ang mga idle na koneksyon.

Nagsisimulat ang write side ng batch accumulation ayon sa frame. Kapag lumampas ang batch sa kapasidad ng unang segment, magbubukas ng pangalawang segment at hindi na kukuha ng buong unang segment para sa mas malaking buffer; sa flush, ipinagkabit ng `hio_buf::IoPair` ang dalawang segment sa isang `writev`, kaya karaniwang isang system call lamang ang nalilikha para sa pipelined na tugon.

Hinihingan ng rustls ang TLS configuration gamit ang `Arc`, at ito ang tanging shared boundary sa crate na ito; pagkatapos maitatag ang koneksyon, bawat core ay nagpapanatili lamang ng `Rc<TlsAcceptor>` at `Rc<BufPool>`.

Maaaring mapunta ang cancel request sa anumang core; pinipili lamang ng `CancelHub` ang inbox batay sa pid nang hindi nagdadagdag ng lock; i-verify ng target na core ang 16-byte na MAC o derived key gamit ang constant-time comparison, at kapag pumasa, ipaalam ng `AbortSource` sa core na ito ang session.

Ang direct TLS ay gumagamit ng `MSG_PEEK` para lamang suriin ang isang byte nang hindi kumokonsumo ng receive queue; ang handshake, authentication, at replication frame ay lahat ay ginagamit ang parehong `PgStream` at per-core buffer pool.
