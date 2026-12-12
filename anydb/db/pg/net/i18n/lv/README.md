# anydb_pg_net

anydb tīkla piekļuves slānis: katrs hio darba kodols neatkarīgi klausās TCP un Unix domēna ligzdus, pabeidz PostgreSQL sākuma vienošanos un TLS paaugstināšanu, kā arī nodrošina atkārtoti izmantojamus sadalītu kadru plūsmus, starpkodolu atteikšanas maršrutēšanu un gludu izslēgšanu.

Balstoties uz [hio](https://atomgit.com/net3/hio) viena kodola izpildlaiku, karstajā ceļā stāvoklis netiek koplietots starp pavedieniem. Izslēgšanu virza signālu watch un nulles bufera slēgšanas broadcast, bez periodiskās aptaujas.

## Iespējas

- Katrs kodols ar `bind_reused` klausās tajā pašā TCP adresē, un sistēmas kodols sadala savienojumus starp kodolu rindām; tā paša saskarne atbalsta arī lokālos ligzdus formātā `/tmp/.s.PGSQL.<port>`.
- Sākuma pakete pieņem jebkuru galvenās versijas 3 atkārtoto versiju; atkārtotās versijas virs 3.2 tiek nodotas serverim atkāpšanās apstrādei, nosūtot `NegotiateProtocolVersion`, un transporta slānis tās iepriekš neatteica.
- `SSLRequest` tiek paaugstināts uz vietas līdz [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), un savienojums koplieto šā kodola `NetCore::shared_pool()` buferu pulku.
- Ja pirmais bytes ir `0x16`, tas tiek apstrādāts kā tiešs TLS (`sslnegotiation=direct`): vispirms tiek veikta peek pārbaude, bytes paliek sistēmas kodola saņemšanas rindā, un TLS slānis tieši nolasī ClientHello, bez prefiksa salīmēšanas vai `SSLRequest` gaidīšanas.
- Ieslēdzot `hio` `tls` iespēju, tiek izmantots kTLS: pēc vienošanās pabeigšanas plūsmas atslēga tiek nodota sistēmas kodolam, un lietotāja režīma TLS stāvoklis tiek nullei; sistēmas kodola pie pierakstu robežām ziņotais `-EIO` (pretējās puses `close_notify`) tiek noformēts kā parasts EOF.
- `NetCfg::tls_mode` nodrošina `Disabled`, `Allow` un `Require`: ja sertifikāts nav konfigurēts, `Allow` atkāpjas uz `Disabled`, ļaujot startēt bez sertifikātiem; `Require` atgriež SQLSTATE `28000` par nešifrētu `StartupMessage`.
- TLS sertifikāti tiek karsti nomainīti, izmantojot `TlsAcceptorSlot` vienā kodolā; SIGHUP izraisa faila pārlasīšanu, bet notiekošā vienošanās turpina izmantot veco sertifikātu.
- `PgStream` pirmās lasīšanas reizē no buferu pulka aizņem 4 KiB bloku; parastie kadri netiek kopēti. Dīkstāves laikā lasīšanas vai rakstīšanas buferi netiek turēti, un dīkstāves gaidīšana ietver tikai `AsyncReadable::readable()`; laika izbeigšanās neatceļ notiekošo `io.read`.
- Nešifrētus un kTLS savienojumus var dehidrēt līdz `IdleState`, izmantojot `into_idle`, un parkot tos `hio::idle::IdleTcpSet`; `from_idle` atjauno turpmāko lasīšanu, un, ja joprojām ir buferēti bytes, tiek atgriezts `WouldBlock`. Pirmā nešifrētā lasīšana izmanto `recv_managed()`.
- `CancelHub` maršrutē `CancelReq` uz sesijas kodolu pēc formulas `pid % core_cnt`; `CancelRegistry` saglabā tikai 16 baitu atslēgto MAC, un `derive_cancel_secret` var bezstāvokļa veidā izveidot atslēgu pēc `pid`, savienojuma paaudzes un protokola versijas.
- `Shutdown` tiek aktivizēts ar `watch_shutdown_with` un `hio::chan` slēgšanas broadcast; `wait()` nenosaka aptaujas intervālu.
- Klienti vienoti izmanto `connect_tcp` (Happy Eyeballs v2) un `connect_uds` zvanīšanu; `PgReplClient` nodrošina izejošus loģiskās replikācijas savienojumus.

## Izmantošana

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Atgriež katru protokola kadru pēc sākuma paketes.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Ja nav gaidāmu lasīšanas pieprasījumu, atbilde tiek uzrakstīta nekavējoties, lai izvairītos no aizkavētas ACK.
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

Daudzkodolu izpildlaikā izmanto `#[hio::main(core_cnt = 2, mode = "each")]`; katrs kodols izpilda vienu un to pašu piesaistes loģiku, lai koplietotu adresi. Pilnīgs piemērs atrodams `examples/echo.rs`.

## Saskarne

### Klausīšanās

- `Listener::bind_tcp`: piesaista TCP, izmantojot `bind_reused`; vairāki kodoli var piesaistīt vienu un to pašu adresi.
- `Listener::bind_uds`: piesaista Unix domēna ligzdu; `uds_path(port)` norāda PostgreSQL noklusējuma ceļu.
- `Listener::accept`: pieņem savienojumu un vajadzības gadījumā pabeidz `SSLRequest`/TLS vienošanos, atgriežot `Incoming::Conn` vai `Incoming::Cancel`.
- `Listener::serve`: iekšēji apstrādā katru sesiju; vienlaicīgas sesijas vienoti nodod `anydb_net::CoreServer` plānošanai.
- `NetCfg`: konfigurē kadru kanālu, TLS, `TlsMode`, atteikšanas maršrutēšanu, sākuma laika limitu un `TCP_NODELAY` (pēc noklusējuma ieslēgts); `tcp_defer_accept`, `keep_alive` un `tcp_user_timeout` attiecīgi atbilst `TCP_DEFER_ACCEPT`, `TCP_KEEP*` un `TCP_USER_TIMEOUT`, pēc noklusējuma ir izslēgti, un, ja opcijas nav atbalstītas backendā, tiek tikai reģistrēts debug žurnāls, nevis pārtraukta pieņemšana; `effective_tls_mode` norāda faktiski izpildāmo politiku.
- Klausīšanās neiestata `SO_RCVBUF`/`SO_SNDBUF`, bet atstāj saņemšanas un nosūtīšanas buferus sistēmas kodola automātiskai optimizācijai.

### Sesijas

- `Conn::read_startup`: nolasī sākuma paketi.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tipizēta kadru lasīšana un rakstīšana.
- `PgStream::buffered_in`: buferēto, bet vēl neizmantoto pieprasījuma baitu skaits.
- `PgStream::pending_out`: atbildes baitu skaits, kas gaida flush.
- `Conn::into_idle` / `Conn::from_idle`: dīkstāves savienojuma dehidrēšana un atjaunošana; `PgStream::into_idle` atgriež `Error::IdleWouldBlock`, ja joprojām ir saņemšanas vai nosūtīšanas buferi.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nešifrēts, jaukts un obligāts TLS; `Require` noraida nešifrētu sākumu un atbilst `28000`.
- `TlsSource::pem` / `der`: sertifikāta avots; atbalstīti PEM faili vai izpildlaikā ģenerēti DER.
- `TlsAcceptorSlot::new` / `with_pool`: izveido šī kodola akceptoru, kopīgs buferu pulks.
- `TlsAcceptorSlot::reload` / `install`: pārlasa vai nomaina sertifikātu.
- `TlsAcceptorSlot::arm_reload`: automātiska karstā nomaiņa pēc SIGHUP.

### Atcelšana un izslēgšana

- `CancelReq`: fiksēta izmēra POD; satur pid, atslēgas garumu un 256 baitu atslēgas buferi; `new` validē 4 līdz 256 baitus, `secret_slice` ņem derīgo prefiksu.
- `CancelHub::new`: izveido katram kodolam bez bloķēšanas saņēmējapastu.
- `CancelHub::pid_for` / `owner_of` / `route`: piešķir, lokalizē un maršrutē pilnu `CancelReq` pēc pid; `route_u32` ir saderīgs ar vecajiem izsaukumiem bez atslēgas.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: sesijas reģistrācija un konstanta laika validācija šajā kodolā; ierakstā saglabāts tikai 16 baitu MAC; `register_u32` ir saderīgs ar vecajiem izsaukumiem.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: bez stāvokļa atvasina `CancelKey` pēc `pid`, `conn_epoch` un protokola versijas; neaktīvām sesijām nav jāglabā atslēga.
- `is_ktls_close_notify`: atpazīst kTLS ieraksta robežas `EIO`.
- `serve_cancel`: apstrādā atcelšanas pieprasījumu sesijas kodolā; neveiksmīga validācija neizraisa `AbortToken`.
- `Shutdown`: klonē kopīgo SIGINT/SIGTERM slēdži un slēgšanas paziņojumu; `wait` gaida notikumu vadībā, `trigger` tiek aktivizēts manuāli.

### Klients

- `connect_tcp`: Happy Eyeballs v2; nosaukums vispirms tiek risināts divu kārtnes DNS, pēc tam notiek pārmaiņus sacensība.
- `connect_uds`: lokālo ligzdu pieslēgšana.
- `dial`: vienota izvēle pēc `Endpoint`.
- `ReplCfg`, `PgReplClient`: sāk darbību ar `replication=database`, SCRAM-SHA-256 autentifikācija, fakultatīvs lietotāja režīma TLS (atslēgu iegūšana nav iespējota); `start_replication` nosūta `START_REPLICATION` un apstrādā līdz `CopyBothResponse`, pēc tam sūta un saņem `XLogData`, `PrimaryKeepalive` un `StandbyStatusUpdate`; `stream_mut` ļauj citām replikācijas komandām izmantot to pašo kadra kanālu.

## Dizaina galvenie punkti

Lasīšanas buferi tiek aizņemti no `BufPool`: pirmais bloks ir fiksēts 4 KiB apjomā; ja kadrs tiek saņemts vienas vai divu lasīšanas darbību laikā, tas tiek izmantots tieši, neradot kopēšanu pa kadriem. Kadri, kas pārsniedz 64 KiB pulka robežu, tiek novirzīti uz kaudzes buferi, kura ietilpība tiek divkāršota atbilstoši pašreizējam apjomam; lasīšana ir amorticēta O(n). Pēc pilnīgas apstrādes buferi, kas pārsniedz 4 lasīšanas blokus, tiek atbrīvoti; rakstīšanas buferi tiek atgriezti tūlīt pēc flush; neaktīvi savienojumi neaizņem lietotāja režīma buferus.

Rakstīšanas pusē dati tiek uzkrāti pa kadriem. Ja partija pārsniedz pirmās daļas ietilpību, tiek izveidota otrā daļa; pirmā daļa vairs netiek pilnībā kopēta lielākā buferī. Flush ar `hio_buf::IoPair` nodod abas daļas vienam `writev` izsaukumam; cauruļvada atbilse parasti rada tikai vienu sistēmas izsaukumu.

TLS konfigurāciju glabā rustls ar `Arc` — tā ir vienīgā kopīgā robeža šajā crate; pēc savienojuma izveides katrs kodols saglabā tikai `Rc<TlsAcceptor>` un `Rc<BufPool>`.

Atcelšanas pieprasījums var nonākt jebkurā kodolā; `CancelHub` saņēmējapastu izvēlas tikai pēc pid, neieviešot bloķēšanu; mērķa kodols konstantā laikā validē 16 baitu MAC vai atvasināto atslēgu, un tikai pēc veiksmīgas pārbaudes šī kodola `AbortSource` paziņo sesijai.

Tiešais TLS izmanto `MSG_PEEK`, lai pārbaudītu tikai vienu baitu, neiztērējot saņemšanas rindu; saskaņošanas, autentifikācijas un replikācijas kadri izmanto vienu un to pašu `PgStream` un kodoliem piešķirtos buferu pulkus.
