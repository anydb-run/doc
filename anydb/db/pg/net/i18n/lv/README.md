# anydb_pg_net

anydb tīkla piekļuves slānis: katrs hio darba kodols neatkarīgi klausās TCP un Unix domēna ligzdās, pabeidz PostgreSQL sākuma vienošanos un TLS paaugstināšanu, kā arī nodrošina atkārtoti izmantojamas kadru plūsmas, starkodolu atcelšanas maršrutēšanu un gludu izslēgšanu.

Uz [hio](https://atomgit.com/net3/hio) balstīts viena kodola izpildlaiks; karstajā ceļā starp pavedumiem netiek kopīgots nekāds stāvoklis. Izslēgšanu virza signāla klausīšanās un nulles bufera slēgšanas platīšana — periodiska aptauja nav nepieciešama.

## Funkcijas

- Katrs kodols ar `bind_reused` klausās tajā pašā TCP adresē; kodols sadala savienojumus pa katra kodola rindām. Tā pati saskarne atbalsta arī lokālās ligzdas, piemēram, `/tmp/.s.PGSQL.<port>`.
- Sākuma pakete pieņem jebkuru galvenās versijas 3 atvasinājumu; atvasinājumus, kas lielāki par 3.2, apstrādā servera atkāpšanās mehānisms, un serveris nosūtīs `NegotiateProtocolVersion`. Pārraides slānis tos iepriekš neatteiks.
- `SSLRequest` tiek paaugstināts uz vietas līdz [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); savienojums koplieto visu kodolu `NetCore::shared_pool()` buferu pulci.
- Ja pirmais baits ir `0x16`, tas ir tiešais TLS (`sslnegotiation=direct`): vispirms tiek veikta skatīšanās (peek), lai šie baiti paliktu kodola saņemšanas rindā; TLS slānis tieši nolasī ClientHello, bez prefiksa pievienošanas vai `SSLRequest` gaidīšanas.
- Aktivizējot `hio` `tls` funkcionalitāti, trafiks iet caur kTLS: pēc rokas saspiešanas pabeigšanas trafika atslēga tiek nodota kodolam, un lietotāja režīma TLS stāvoklis tiek iztīrīts; kodola ziņotais `-EIO` pie ieraksta robežas (pretējās puses `close_notify`) tiek normalizēts par tīru EOF.
- `NetCfg::tls_mode` nodrošina `Disabled`, `Allow` un `Require`: ja sertifikāts nav konfigurēts, `Allow` tiek pazemināts līdz `Disabled`, tādējādi atbalstot sākumu bez sertifikātiem; par nešifrētu `StartupMessage` `Require` atgriež SQLSTATE `28000`.
- TLS sertifikāti tiek karsti nomainīti pa kodoliem, izmantojot `TlsAcceptorSlot`; SIGHUP izraisa failu pārlasīšanu, bet notiekošā rokas saspiešana turpina izmantot veco sertifikātu.
- `PgStream` tikai pirmajā lasīšanā aizņemas 4 KiB bloku no buferu pulka; parastie kadri netiek kopēti. Dīkstāves laikā tas neuztur ne lasīšanas, ne rakstīšanas buferus; dīkstāves gaidīšana aptver tikai `AsyncReadable::readable()`, un laika izbeigšanās neatceļ notiekošo `io.read`.
- Gan nešifrētus, gan kTLS savienojumus var dehidrēt līdz `IdleState`, izmantojot `into_idle`, un novietot `hio::idle::IdleTcpSet`; `from_idle` atjauno turpmāko lasīšanu un, ja buferī joprojām ir baiti, atgriež `WouldBlock`. Pirmā nešifrētā lasīšana iet caur `recv_managed()`.
- `CancelHub` ar `pid % core_cnt` maršrutē `CancelReq` uz sesijas kodolu; `CancelRegistry` glabā tikai 16 baitu ar atslēgu apstrādātu MAC, bet `derive_cancel_secret` bezstāvokļa veidā izved atslēgu no `pid`, savienojuma paaudzes un protokola versijas.
- `Shutdown` tiek aktivizēts ar `watch_shutdown_with` un `hio::chan` slēgšanas platīšanu; `wait()` neizmanto aptaujas intervālu.
- Klientā ir vienota `connect_tcp` (Happy Eyeballs v2) un `connect_uds` piezvanīšanas loģika; `PgReplClient` nodrošina izejošo loģiskās replikācijas savienojumu.

## Lietošana

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Atbalso katru protokola kadru pēc sākuma paketes.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Ja nav gaidāmu datu, uzreiz atsūta atpakaļ, lai izvairītos no apstiprinājuma aiztures.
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

Daudzkodolu izpildlaikam izmantojiet `#[hio::main(core_cnt = 2, mode = "each")]`; katrs kodols izpilda vienādu pieslēgšanas loģiku, lai koplietotu adresi. Pilnu piemēru skatiet `examples/echo.rs`.

## API

### Klausīšanās

- `Listener::bind_tcp`: pieslēdzas TCP, izmantojot `bind_reused`; vairāki kodoli var pieslēgties tai pašai adresei.
- `Listener::bind_uds`: pieslēdzas Unix domēna ligzdai; `uds_path(port)` ģenerē PostgreSQL noklusējuma ceļu.
- `Listener::accept`: pieņem savienojumu un nepieciešamības gadījumā pabeidz `SSLRequest`/TLS sarunas, atgriežot `Incoming::Conn` vai `Incoming::Cancel`.
- `Listener::serve`: secīgi apstrādā katru sesiju; vienlaicīgās sesijas tiek vienoti piešķirtas `anydb_net::CoreServer`.
- `NetCfg`: konfigurē kadru kanālu, TLS, `TlsMode`, atcelšanas maršrutēšanu, sākuma laika izbeigšanos un `TCP_NODELAY` (pēc noklusējuma ieslēgts); `tcp_defer_accept`, `keep_alive` un `tcp_user_timeout` atbilst attiecīgi `TCP_DEFER_ACCEPT`, `TCP_KEEP*` un `TCP_USER_TIMEOUT`, un pēc noklusējuma visi ir izslēgti — ja aizmugure neatbalsta kādu opciju, tiek tikai pierakstīts atkļūdošanas žurnāls, neapturot savienojumu pieņemšanu; `effective_tls_mode` ziņo par faktiski spēkā esošo politiku.
- Klausītājs neiestata `SO_RCVBUF`/`SO_SNDBUF`; saņemšanas un sūtīšanas buferus automātiski regulē kodols.

### Sesijas

- `Conn::read_startup`: nolasī sākuma paketi.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O ar tipizētiem kadriem.
- `PgStream::buffered_in`: buferēto, bet vēl neapstrādāto pieprasījuma baitu skaits.
- `PgStream::pending_out`: atbildes baitu skaits, kas gaida izrakstīšanu.
- `Conn::into_idle` / `Conn::from_idle`: izņem un atjauno dīkstāves savienojuma stāvokli; ja sūtīšanas vai saņemšanas buferī joprojām ir atlikušie dati, `PgStream::into_idle` atgriež `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nešifrēts, jaukts un obligāts TLS; `Require` noraida nešifrētu sākumu un to kartē uz `28000`.
- `TlsSource::pem` / `der`: sertifikāta avots, kas atbalsta PEM failus vai izpildes laikā ģenerētus DER.
- `TlsAcceptorSlot::new` / `with_pool`: izveido TLS akceptētāju šim kodolam, kopīgs buferu pulks.
- `TlsAcceptorSlot::reload` / `install`: pārlādē vai aizstāj sertifikātu.
- `TlsAcceptorSlot::arm_reload`: automātiska karšā nomaiņa, saņemot SIGHUP.

### Atcelšana un slēgšana

- `CancelReq`: fiksēta izmēra POD, kas satur pid, atslēgas garumu un 256 baitu atslēgas buferi; `new` validē 4 līdz 256 baitiem, `secret_slice` atgriež derīgo prefiksu.
- `CancelHub::new`: izveido bez bloķēšanas saņemšanas kasti katram kodolam.
- `CancelHub::pid_for` / `owner_of` / `route`: piešķir, identificē un maršrutē pilnu `CancelReq` pēc pid; `route_u32` saderīgs ar iepriekšējās versijas izsaukumiem bez atslēgas.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: reģistrē sesiju šajā kodolā, izmantojot konstantā laika validāciju; ierakstā glabāts tikai 16 baitu MAC; `register_u32` saderīgs ar iepriekšējās versijas izsaukumiem.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: bezstāvokļa veidā atvasina `CancelKey` no `pid`, `conn_epoch` un protokola versijas; neaktīvām sesijām atslēgas glabāšana nav nepieciešama.
- `is_ktls_close_notify`: atpazīst `EIO` kTLS ieraksta robežā.
- `serve_cancel`: apstrādā atcelšanas pieprasījumu tajā kodolā, kurā atrodas sesija; validācijas kļūda neizsauc `AbortToken`.
- `Shutdown`: klonē kopīgo SIGINT/SIGTERM aizslēgu un slēgšanas paziņojumu; `wait` bloķē notikumu vadītā veidā, `trigger` aktivizē manuāli.

### Klients

- `connect_tcp`: Happy Eyeballs v2 — vispirms izšķir hosta vārdu dual-stack atbalstam, pēc tam pārmaiņus izveido savienojumus.
- `connect_uds`: izveido savienojumu ar lokālo ligzdu.
- `dial`: vienmērīga izvēle pēc `Endpoint`.
- `ReplCfg`, `PgReplClient`: startē ar `replication=database`, izmanto SCRAM-SHA-256 autentifikāciju, pēc izvēles lietotāja telpas TLS (bez atslēgu iegūšanas); `start_replication` nosūta `START_REPLICATION` un patērē līdz `CopyBothResponse`, pēc tam apmainās ar `XLogData`, `PrimaryKeepalive` un `StandbyStatusUpdate`; `stream_mut` ļauj citām replicācijas komandām izmantot to pašu kadru kanālu.

## Arhitektūras izcelumi

Lasīšanas buferi tiek nomāti no `BufPool`: pirmais bloks ir fiksēts 4 KiB; ja kadrs ienāk vienas vai divu lasīšanas darbību laikā, to izmanto tieši, bez kadru kopēšanas. Kadri, kas pārsniedz 64 KiB pulka ietilpību, tiek novirzīti uz kaudzes buferi ar ietilpību, kas dubultojas atkarībā no pašreizējā lieluma; lasīšanas amortizētā sarežģītība ir O(n). Pēc pilnīgas apstrādes buferi, kas pārsniedz četrus lasīšanas blokus, tiek atbrīvoti. Rakstīšanas buferi tiek atgriezti tūlīt pēc atjaunošanas, un neaktīvi savienojumi saglabā nekādus lietotāja telpas buferus.

Rakstīšana tiek apstrādāta kadru partijās. Ja partija pārsniedz pirmā segmenta ietilpību, tiek atvērts otrais segments, nevis viss pirmais segments tiek kopēts lielākā buferī; atjaunošanas darbība caur `hio_buf::IoPair` nodod abus segmentus vienam `writev`, tāpēc cauruļvada atbilžu gadījumā parasti pietiek ar vienu sistēmas izsaukumu.

TLS konfigurāciju rustls tur `Arc` — tā ir vienīgā kopīgā robeža šajā crate; pēc savienojuma izveides katrs kodols saglabā tikai `Rc<TlsAcceptor>` un `Rc<BufPool>`.

Atcelšanas pieprasījumi var nonākt jebkurā kodolā; `CancelHub` izvēlas saņemšanas kasti tikai pēc pid, neieviešot nekādas bloķēšanas. Mērķa kodols validē 16 baitu MAC vai atvasināto atslēgu ar konstantā laika salīdzināšanu, un tikai pēc sekmīgas validācijas šī kodola `AbortSource` paziņo sesijai.

Tieša TLS izmanto `MSG_PEEK`, lai nolasītu vienu baitu, neiztērējot saņemšanas rindu; rokas sauciena, autentifikācijas un replicācijas kadri izmanto to pašu `PgStream` un katra kodola buferu pulku.
