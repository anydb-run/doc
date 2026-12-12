# anydb_pg_net

anydb-ren sare-konexio geruza: hio nukleo lan bakoitzak TCP eta Unix domeinuko soketeak bereizita entzuten ditu, PostgreSQL abiarazte-negoziazioa eta TLS eguneratzea osatzen ditu, eta berrerabilgarriak diren markatutako fluxuak, nukleoarteko ezeztapen-bideratzea eta itxiera dotorea eskaintzen ditu.

[hio](https://atomgit.com/net3/hio) oinarritutako nukleo bakarreko exekuzio-ingurunea; bide beroek ez dute egoerarik partekatzen harien artean. Itxirea seinaleen watch-ek eta buferrik gabeko itxiera-broadcast-ek bultzatzen dute; ez dago denbora-tarteko inkestaldirik.

## Ezaugarriak

- Nukleo bakoitzak `bind_reused` erabiltzen du TCP helbide berean entzuteko; kernelak konexioak nukleo bakoitzaren ilarara banatzen ditu. Interfaze bereak `/tmp/.s.PGSQL.<port>` formatuko tokiko soketeak ere onartzen ditu.
- Abiarazte-paketeak bertsio nagusi 3ko edozein azpibertsio onartzen du; 3.2tik gorako azpibertsioak zerbitzariari itzultzen zaizkio eta `NegotiateProtocolVersion` bidaltzen du; garraio-geruzak ez ditu aldez aurretik baztertzen.
- `SSLRequest` zehazki [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)-ra bertsionatzen da, eta konexioak nukleo honetako `NetCore::shared_pool()` bufer-poola partekatzen du.
- Lehen baitia `0x16` denean, TLS zuzen bezala (`sslnegotiation=direct`) tratatzen da: lehenik peek bidez detektatzen da, baitiak nukleoaren jasotze-ilaran geratzen dira, TLS geruzak zuzenean irakurtzen du ClientHello, aurrezkiak muntatu edo `SSLRequest`-aren zain egon beharrik gabe.
- `hio`-ren `tls` ezaugarria aktibatzean kTLS erabiltzen da: eskukada amaitu bezain laster trafikoaren giltzak nukleoari ematen zaizkio, eta erabiltzaile-espazioko TLS-egoera zeroan geratzen da; nukleoak erregistro-muturrik jakinarazitako `-EIO` (aurkako aldeko `close_notify`) normaleko EOF gisa normalizatzen da.
- `NetCfg::tls_mode`-k `Disabled`, `Allow` eta `Require` aukerak eskaintzen ditu: ziurtagiririk konfiguratu gabe `Allow` `Disabled`-ra degradatzen da, eta ziurtagiririk gabe abiarazten da; `Require`-k testu arrunteko `StartupMessage`-i SQLSTATE `28000` itzultzen dio.
- TLS ziurtagiriak `TlsAcceptorSlot` bidez nukleo bakarrean bero-trukean aldatzen dira; SIGHUP-ak fitxategia berrirakurtzea eragiten du, eta martxan dagoen eskukadak ziurtagiri zaharra erabiltzen jarraitzen du.
- `PgStream`-ek lehen irakurketan bakarrik du 4 KiB-ko bloke bat bufer-pooletik maileguratzen, eta marka arruntean ez da kopiarik egiten; atsedenean ez du irakurketa- edo idazketa-buferrik eduki, atsedeneko itxaropenak `AsyncReadable::readable()` baino ez du inguratzen, eta denbora-amaitzeak ez du martxan dagoen `io.read`-a ezabatzen.
- Testu arrunteko eta kTLS konexioak `into_idle` bidez `IdleState`-ra dehidratatu eta `hio::idle::IdleTcpSet`-ean parkatu daitezke; `from_idle`-k ondorengo irakurketak berreskuratzen ditu, oraindik buferrean byteak badaude, `WouldBlock` itzultzen du. Testu arrunteko lehen irakurketak `recv_managed()` deitzen du.
- `CancelHub`-ek `pid % core_cnt` arabera `CancelReq`-ak saioa dagoen nukleara bideratzen ditu; `CancelRegistry`-k 16 byteko keyed MAC-a baino ez du gordetzen, eta `derive_cancel_secret`-ek `pid`-aren, konexioaren belaunaldiaren eta protokoloaren bertsioaren arabera gakoa egoerarik gabe sor dezake.
- `Shutdown`-a `watch_shutdown_with`-ek eta `hio::chan`-eko itzitarazpen-irragarkiak pizten dute; `wait()`-ek ez du errepikatzeko tartea ezartzen.
- Bezeroek `connect_tcp` (Happy Eyeballs v2) eta `connect_uds` erabiltzen dituzte modu bakarrean konexioa egiteko; `PgReplClient`-ek irteerako kopia logikoko konexioak eskaintzen ditu.

## Erabilera

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Abiarazte-paketearen ondorengo protokolo-eremu guztiak errepikatu.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Irakurketa-ekarpenik ez dagoenean berehala idatzi, ACK atzerapena saihesteko.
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

Aniz-nukleoko exekuziorako `#[hio::main(core_cnt = 2, mode = "each")]` erabili; nukleo bakoitzak lotura-logika bera exekutatzean helbidea berrerabil daiteke. Adibide osoa `examples/echo.rs`-n dago.

## Interfazea

### Entzun

- `Listener::bind_tcp`: `bind_reused`-ek TCP lotzen du; nukleo askok helbide bera lotu dezakete.
- `Listener::bind_uds`: Unix domeinuko soketa lotzen du; `uds_path(port)`-ek PostgreSQL-en bide lehenetsia ematen du.
- `Listener::accept`: Konexioa onartzen du eta, behar denean, `SSLRequest`/TLS negoziaketa amaitzen du; `Incoming::Conn` edo `Incoming::Cancel` itzultzen du.
- `Listener::serve`: Saio bakoitza inline prozesatzen du; saio paralelo guztiak `anydb_net::CoreServer`-ek programatzen ditu.
- `NetCfg`: Eremu-kanala, TLS, `TlsMode`, ezeztapen-bideraketa, abiarazte-denbora muga eta `TCP_NODELAY` (lehenetsiz gaituta) konfiguratu; `tcp_defer_accept`, `keep_alive` eta `tcp_user_timeout` hurrenez hurren `TCP_DEFER_ACCEPT`, `TCP_KEEP*` eta `TCP_USER_TIMEOUT`-era mapatzen dira, lehenetsiz desgaituta; aukera atzealdeak ez badu babesten, depurazio-erregistroa bakarrik idazten da, onarpena eten gabe; `effective_tls_mode`-k benetan exekutatzen den estrategia adierazten du.
- Entzunak `SO_RCVBUF`/`SO_SNDBUF` ez du ezartzen; hartu- eta bidali-buferrak nukleoaren doikuntza automatikoari uzten zaizkio.

### Saioa

- `Conn::read_startup`: Abiarazte-paketea irakurten du.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: Motatutako eremuen irakurgaia eta idaztekoa.
- `PgStream::buffered_in`: Buferretan dauden baina kontsumitu gabe dauden eskaera-byte kopurua.
- `PgStream::pending_out`: `flush`-eko zain dauden erantzun-byte kopurua.
- `Conn::into_idle` / `Conn::from_idle`: Lasai dagoen konexioen dehidratazioa eta berreskuratzea; `PgStream::into_idle`-k `Error::IdleWouldBlock` itzultzen du, oraindik bidalketa- edo jaso-buferrak badaude.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: Testu arrunta, nahasketa eta TLS behartua; `Require`-k testu arrunteko abiarazpena ukatu eta `28000`-era mapatzen du.
- `TlsSource::pem` / `der`: ziurtapen-iturria, PEM fitxategiak edo denbora errealean sortutako DER onartzen ditu.
- `TlsAcceptorSlot::new` / `with_pool`: nukleo honetako acceptorea sortzen du, malko-poola partekatuz.
- `TlsAcceptorSlot::reload` / `install`: ziurtapenak berriro irakurtzen edo ordezten ditu.
- `TlsAcceptorSlot::arm_reload`: SIGHUP bidez trukatze-bero automatikoa.

### Utzita eta geldiaraztea

- `CancelReq`: finko-luzerako POD, pid, giltzaren luzera eta 256 byt-eko giltz-malkoa dakar; `new` 4tik 256ra byte egiaztatzen ditu, `secret_slice` baliozko aurrekarria harreratzen du.
- `CancelHub::new`: nukleo bakoitzarentzat blokeo gabeko sarrera-kaxa sortzen du.
- `CancelHub::pid_for` / `owner_of` / `route`: pid-aren arabera esleitzen, kokatzen eta `CancelReq` osoa bideratzen du; `route_u32` eski giltza-zeroko deiekin bateragarria da.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: nukleo honetako saio-enpresa eta denbora-konstanteko egiaztapena, sarrerak 16 byt-eko MAC gorde besterik ez; `register_u32` eski deiekin bateragarria da.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: `pid`, `conn_epoch` eta protokolo-bertsioaren arabera estatu-gabetako `CancelKey` eratorrien du; saio libreak ez dute giltzik gordetzeko beharrik.
- `is_ktls_close_notify`: kTLS erregistro-mugako `EIO` identifikatzen du.
- `serve_cancel`: saioaren nukloan utzita-eskaera kontsumitzen du; egiaztapenak huts egin gero ez da `AbortToken` aktibatzen.
- `Shutdown`: partekatutako SIGINT/SIGTERM kate eta geldiarazte-zabalpena klonatzen du; `wait` gertaeren bidez itxaroten du, `trigger` eskuz aktibatzen du.

### Bezeroa

- `connect_tcp`: Happy Eyeballs v2; izena lehen bi-stackeko ebazpena, ondoren txandakako lasterketa.
- `connect_uds`: lokaleko soket-deialdia.
- `dial`: `Endpoint`-en arabera aukera bakartu bakarra.
- `ReplCfg`, `PgReplClient`: `replication=database`-kin hasieratzen da, SCRAM-SHA-256 autenticazioa, aukerako erabiltzaile-espazioko TLS (giltza-erakaria gaitu gabe); `start_replication` `START_REPLICATION` bidaltzen du eta `CopyBothResponse`-ra arte kontsumitzen du, ondoren `XLogData`, `PrimaryKeepalive` eta `StandbyStatusUpdate` bidali eta jasotzen ditu; `stream_mut` beste replikazio-orduentzako marko-kanala berbera erabiltzeko.

## Diseinu-azpimarrak

Irakurketa-malkoa `BufPool`-tik iraultzan hartzen da: lehen blokea 4 KiB finkoa da, marko bat irakurketa bat edo bietan iritsi bada zuzenean maletzen da, marko-zehar kopiarik ez sortzen. 64 KiB pool-mugatik gaindiko markoak metatze-malkora itzultzen dira, gaitasuna uneko tamainaren bikoizmena da, irakurketa amortizatua O(n) da; guztiz kontsumituta eta 4 irakurketa-bloketik gaindiko malkoak askatzen dira, idazketa-malkoak flush-aren ondoren berehala itzultzen dira, konexio libreak ez dute erabiltzaile-espazioko malkorik erabiltzen.

Idazketa-aldean marko-tarteka metatzen da. Tartea lehen atzeko gaitasuna gainditzen badu, bigarren atza irekitzen da, lehen atza guztia malko handiagoan ez da kopiatzen; flush-ak `hio_buf::IoPair`-kin bi atzak `writev` bakarrari ematen dizkie, lerro-erantzunik ohikoan deialdi-sistemiko bakarra sortzen du.

TLS konfigurazioa rustls-ak `Arc`-kin mantentzen du; crate honetan muga partekatua bakarra da; konexioa ezarrita nukleo bakoitzak `Rc<TlsAcceptor>` eta `Rc<BufPool>` bakarrik gordetzen ditu.

Utzita-eskaerek nuklo edonoren gainean egingo dute; `CancelHub`-k pid-aren arabera bakarrik hautatzen du sarrera-kaxa, ez da blokeorik sartzen; nuklo helburuak denbora-konstanteko konparazioz 16 byt-eko MAC edo eratorritako giltza egiaztatzen du, pasatuta gero nuklo horren `AbortSource`-k saioa jakinarazten du.

TLS zuzeneak `MSG_PEEK` erabiltzen du byte bakarra ikusteko, jasotze-zerrenda ez da kontsumitzen; elkartua, autenticazioa eta replikazio-markoek guztiak `PgStream` eta nuklo-malko-pool berdinak erabiltzen dituzte.
