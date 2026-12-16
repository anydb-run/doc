# anydb_pg_net

anydb tīkla piekļuves slānis: katrs hio darbinieka kodols neatkarīgi klausās TCP un Unix domēna ligznēs, pabeidz PostgreSQL sākumsarunas sarunu un TLS pāreju un nodrošina atkārtoti izmantojamus ietvaru plūsmas, starpkodolu atcelšanas maršrutēšanu un gludu izslēgšanu.

Viena kodola izpildlaiks, balstīts uz [hio](https://atomgit.com/net3/hio); karstie ceļi nedala stāvokli starp pavednēm. Izslēgšanu virza signālu uzraudzītāji un nulles bufera slēgšanas plūsma — nav periodiskas apsekošanas.

## Funkcijas

- Katrs kodols klausās tajā pašā TCP adresē ar `bind_reused`; OS kodols sadalī savienojumus pa kodoliem rindās. Tā pati saskarne arī atbalsta lokālās ligzdas formā `/tmp/.s.PGSQL.<port>`.
- Sākuma pakete pieņem jebkuru mazāko versiju no 3. galvenās versijas; mazās versijas virs 3.2 tiek nodotas serverim rezerves režīmam, kas nosūta `NegotiateProtocolVersion`. Transporta slānis neatsakās agrāk.
- `SSLRequest` uz vietas pāriet uz [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); savienojumi kopīgo katra kodola `NetCore::shared_pool()` buferu baseinu.
- Ja pirmais baitis ir `0x16`, stāspēkā ir tiešā TLS (`sslnegotiation=direct`): vispirms ieskatās, lai baiti paliktu OS kodola saņemšanas rindā; TLS slānis lasa ClientHello tieši, bez prefiksa salīmēšanas vai gaidīšanas uz `SSLRequest`.
- Ar `hio` `tls` funkciju ieslēgtu, trafiks iet caur kTLS: pēc saskaņošanas pabeigšanas trafika atslēgas tiek nodotas OS kodolam, un lietotāja telpas TLS stāvoklis tiek nullejts; OS kodola ziņotais `-EIO` ierakstu robežās (pretendent `close_notify`) tiek normalizēts uz tīru EOF.
- `NetCfg::tls_mode` piedāvā `Disabled`, `Allow` un `Require`: ja sertifikāts nav konfigurēts, `Allow` pazeminās līdz `Disabled`, ļaujot sākumu bez sertifikātiem; `Require` atgriež SQLSTATE `28000` par nešifrētu `StartupMessage`.
- TLS sertifikāti tiek karsti nomainīti pa kodoliem ar `TlsAcceptorSlot`; SIGHUP izraisa faila pārlasīšanu, bet notiekošās saskaņošanas turpinās ar veco sertifikātu.
- `PgStream` aizņemas 4 KiB bloku no buferu baseina tikai pirmajā lasījumā; parastie ietvari netiek kopēti. Neaktīvā režimā netiek turēti lasīšanas/rakstīšanas buferi; neaktivitātes gaidīšana aptver tikai `AsyncReadable::readable()`, un laika izbeigšanās neatceļ notiekošu `io.read`.
- Gan nešifrētus, gan kTLS savienojumus var dehidrēt uz `IdleState` ar `into_idle` un novietot `hio::idle::IdleTcpSet`; `from_idle` atsāk turpmākos lasījumus un atgriež `WouldBlock`, ja paliek buferēti baiti. Pirmais nešifrēts lasījums iet caur `recv_managed()`.
- `CancelHub` maršrutē `CancelReq` uz sesijas kodolu, izmantojot `pid % core_cnt`; `CancelRegistry` glabā tikai 16 baitu atslēgas MAC, un `derive_cancel_secret` bezstāvoklīgi izveido atslēgas no `pid`, savienojuma ģenerācijas un protokola versijas.
- `Shutdown` tiek aktivizēts ar `watch_shutdown_with` un `hio::chan` aizvēršanas paziņojumu; `wait()` neizmanto apsekošanas intervālu.
- Klients apvieno `connect_tcp` (Happy Eyeballs v2) un `connect_uds` pieslēgšanos; `PgReplClient` nodrošina izejošas loģiskās replikācijas savienojumus.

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
    // Uzreiz nosūta atpakaļ, ja nav gaidāmu lasījumu, izvairoties no aizkavēta ACK.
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

Ja tiek izmantoti vairāku kodolu laiki, izmantojiet `#[hio::main(core_cnt = 2, mode = "each")]`; katrs kodols izpilda to pašu pieslēgšanas loģiku, lai koplietotu adresi. Pilnīgu piemēru skatiet `examples/echo.rs`.

## API

### Klausīšanās

- `Listener::bind_tcp`: pieslēdzas TCP, izmantojot `bind_reused`; vairāki kodoli var pieslēgties tai pašai adresei.
- `Listener::bind_uds`: pieslēdzas Unix domēna ligzdai; `uds_path(port)` atgriež PostgreSQL noklusējuma ceļu.
- `Listener::accept`: pieņem savienojumu un nepieciešamības gadījumā pabeidz `SSLRequest`/TLS sarunas, atgriežot `Incoming::Conn` vai `Incoming::Cancel`.
- `Listener::serve`: apstrādā katru sesiju tieši; vienlaicīgas sesijas tiek vienmērīgi novirzītas uz `anydb_net::CoreServer`.
- `NetCfg`: konfigurē kadru kanālus, TLS, `TlsMode`, atcelšanas maršrutēšanu, sākuma laika limitu un `TCP_NODELAY` (pēc noklusējuma ieslēgts); `tcp_defer_accept`, `keep_alive` un `tcp_user_timeout` atbilst `TCP_DEFER_ACCEPT`, `TCP_KEEP*` un `TCP_USER_TIMEOUT` attiecīgi, visi pēc noklusējuma izslēgti — ja aizmugure neatbalsta opciju, tiek reģistrēts atklāšanas žurnāls, neiztraucot pieņemšanu; `effective_tls_mode` atgriež faktisko īstenošanas politiku.
- Klausītāji neiestata `SO_RCVBUF`/`SO_SNDBUF`; saņemšanas un nosūtīšanas buferi tiek atstāti kodola automātiskai regulēšanai.

### Sesijas

- `Conn::read_startup`: lasa sākuma pakotni.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tipizētu kadru I/O.
- `PgStream::buffered_in`: buferēto, bet vēl neapstrādāto pieprasījuma baitu skaits.
- `PgStream::pending_out`: izvadīšanai gaidošo atbildes baitu skaits.
- `Conn::into_idle` / `Conn::from_idle`: neaktivizē un atjauno neaktīvos savienojumus; `PgStream::into_idle` atgriež `Error::IdleWouldBlock`, ja nosūtīšanas vai saņemšanas buferos joprojām ir dati.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nešifrēts, jaukts un obligāts TLS; `Require` noraida nešifrētu sākuma saziņu un tiek kartēts uz `28000`.
- `TlsSource::pem` / `der`: sertifikāta avots, kas atbalsta PEM failus vai izpildes laikā ģenerētus DER.
- `TlsAcceptorSlot::new` / `with_pool`: izveido akceptoru šim kodolam, izmantojot kopīgu buferu pulku.
- `TlsAcceptorSlot::reload` / `install`: pārlādē vai aizstāj sertifikātu.
- `TlsAcceptorSlot::arm_reload`: automātiska karstā nomaiņa pie SIGHUP.

### Atcelšana un izslēgšana

- `CancelReq`: fiksēta izmēra POD, kas nes pid, atslēgas garumu un 256 baitu atslēgas buferi; `new` validē 4 līdz 256 baitus, `secret_slice` atgriež derīgo prefiksu.
- `CancelHub::new`: izveido bezslēgu iesūtni katram kodolam.
- `CancelHub::pid_for` / `owner_of` / `route`: piešķir, atrod un maršrutē pilnu `CancelReq` pēc pid; `route_u32` ir saderīgs ar vecākiem izsaukumiem ar nulles atslēgu.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: reģistrē sesiju šajā kodolā ar konstanta laika validāciju; ierakstos tiek glabāts tikai 16 baitu MAC; `register_u32` ir saderīgs ar vecākiem izsaukumiem.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: bezstāvoklī iegūst `CancelKey` no `pid`, `conn_epoch` un protokola versijas; neaktīvām sesijām nav jāglabā atslēgas.
- `is_ktls_close_notify`: atklāj `EIO` kTLS pierakstu robežās.
- `serve_cancel`: apstrādā atcelšanas pieprasījumus kodolā, kurā atrodas sesija; validācijas kļūdas neizraisa `AbortToken`.
- `Shutdown`: klonē kopīgo SIGINT/SIGTERM slēdzi un izslēgšanas paziņojumu; `wait` bloķē notikumu vadībā, `trigger` aktivizē manuāli.

### Klients

- `connect_tcp`: Happy Eyeballs v2, vispirms izšķir nosaukumu divu kaudžu režīmā, pēc tam pārmaiņus izveido savienojumus.
- `connect_uds`: izveido savienojumu ar lokālu ligzdu.
- `dial`: vienmērīgi izvēlas, pamatojoties uz `Endpoint`.
- `ReplCfg`, `PgReplClient`: sāks ar `replication=database`, SCRAM-SHA-256 autentifikāciju, neobligātu lietotāja telpas TLS (bez atslēgu izvilkšanas); `start_replication` sūta `START_REPLICATION` un patērē līdz `CopyBothResponse`, pēc tam apmainās ar `XLogData`, `PrimaryKeepalive` un `StandbyStatusUpdate`; `stream_mut` ļauj citām replikācijas komandām atkārtoti izmantot to pašu ietvada kanālu.

## Dizaina izceltie aspekti

Lasīšanas buferi tiek iznomāti no `BufPool`: pirmais bloks ir fiksēts 4 KiB, un, kad ietvads pienāk viena vai divu lasīšanu laikā, to tieši aizlieg bez kopēšanas katram ietvam. Ietvadi, kas pārsniedz 64 KiB bufi pulka ierobežojumu, pāriet uz krājnesa bufferi, ar kapacitāti, kas dubelšas, balstoties uz pašreizējo izmēru, un lasīšana prasa amortizēti O(n); pēc pilnīgas patēriņa, buferi, kas pārsniedz 4 lasīšanas blokus, tiek atbrīvoti. Rakstīšanas buferi tiek atgriezti nekavējoties pēc iztukšošanas, un neaktīvi savienojumi nesatur lietotāja telpas buferus.

Rakstīšana tiek grupēta pēc ietvada. Kad partija pārsniedz pirmā segmenta kapacitāti, tiek atvērts otrs segments, nevis viss pirmais segments tiek kopēts lielākā bufferī; iztukšošana nodod abus segmentus vienai `writev` caur `hio_buf::IoPair`, tāpēc cauruļveida atbildes parasti rezultējas vienā sistēmas izsaukumā.

TLS konfigurācijas tiek turētas ar rustls aiz `Arc` — vienīgā kopīgā robeža šajā crate; pēc tam, kad savienojums ir izveidots, katrs kodols satur tikai `Rc<TlsAcceptor>` un `Rc<BufPool>`.

Atcelšanas pieprasījumi var nonākt jebkurā kodolā; `CancelHub` izvēlas ienākošo kasti, balstoties tikai uz pid, neieviešot slēģus. Mērķa kodols validē 16 baitu MAC vai atvasinātu atslēgu, izmantojot nemainīga laika salīdzinājumu, un tikai pēc validācijas šī kodola `AbortSource` paziņo sesijai.

Tiešā TLS izmanto `MSG_PEEK`, lai izpētītu vienu baitu, neapēdot saņemšanas rindu; rokasspiedieni, autentifikācija un replikācijas ietvadi visi atkārtoti izmanto to pašu `PgStream` un kodola bufi pulku.
