# anydb_pg_net

anydb-ren sareko sarbide-geruza: hio langile-nukleo bakoitzak independenteki entzuten du TCP eta Unix domeinuko soketetan, PostgreSQL-ren hasierako negoziaketa eta TLS-eko igoera osatzen ditu, eta berrerabil daitezkeen markoz inguraturiko fluxuak, nukleo arteko bertan behera uzteko bideratzea eta itxi leunak ematen ditu.

Nukleo bakarreko exekuzio-ingurunea [hio](https://atomgit.com/net3/hio)-ren oinarrian; bide beroek ez dute egoerarik partekatzen harien artean. Itxiera seinaleen zaintzek eta zero-buferritako itxieraren zabalkundearak bultzatzen dute—ez dago aldizkako poliketa-rik.

## Ezaugarriak

- Nukleo bakoitzak TCP helbide berean entzuten du `bind_reused` bidez; kernelak konexioak nukleo bakoitzeko ilaraetara banatzen ditu. Interfaze berean `/tmp/.s.PGSQL.<port>` formatuko soketa lokaleak ere onartzen ditu.
- Hasierako paketeak 3. bertsio nagusiaren edozein bertsio txiki onartzen du; 3.2 baino handiagoak diren bertsio txikiak zerbitzariari pasatzen zaizkio atzerako modurako, eta honek `NegotiateProtocolVersion` bidaltzen du. Garraio-geruzak ez ditu lehenbailehen baztertzen.
- `SSLRequest` bere lekuan [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)-ra igozten da; konexioek nukleo bakoitzeko `NetCore::shared_pool()` buferraren biltegia partekatzen dute.
- Lehen baitia `0x16` bada, TLS zuzena (`sslnegotiation=direct`) eraginkorra da: lehenik begiratzen da, baitiak kernelaren jaso-ilaran geratzeko; TLS geruzak ClientHello zuzenean irakurtzen du, aurrizkiak josi gabe eta `SSLRequest`-aren zain geratu gabe.
- `hio`-ren `tls` ezaugarria gaituta dagoenean, trafikoak kTLS bidez igarotzen da: eskukada osatzen denean, trafiko-klabeak kernelari ematen zaizkio eta erabiltzaile-tarteko TLS-egoera zerotzen da; kernelak erregistro-mugatan (berdineko `close_notify`) jakinarazitako `-EIO` bat EOF garbi batera normalizatzen da.
- `NetCfg::tls_mode`-k `Disabled`, `Allow` eta `Require` aukerak eskaintzen ditu: ziurtagiririk konfiguratu ez dagoenean, `Allow` `Disabled`-ra jaisten da, ziurtagiririk gabeko hasiera ahalbidetuz; `Require`-k SQLSTATE `28000` itzultzen du testu arrunteko `StartupMessage`-rako.
- TLS ziurtagiriak nukleo bakoitzeko `TlsAcceptorSlot` bidez hot-swap-ean aldatzen dira; SIGHUP-ek fitxategia berriro irakurtzeko bultzatzen du, baina abian dauden eskukadek ziurtagiri zaharrarekin jarraitzen dute.
- `PgStream`-ek buferraren biltegietik 4 KiB-ko bloke bat hartzen du lehen irakurketan soilik; marko arruntak ez dira kopiatzen. Ez dago irakurketa-edo idazketa-buferrerik gordeak geldialdian dagoenean; geldialdiko itxaronaldia `AsyncReadable::readable()`-ren inguruan bakarrik egiten da, eta denbora-muga batek ez du bertan behera uzten abian dagoen `io.read` bat.
- Testu arrunteko zein kTLS konexioak `IdleState`-ra deshidrata daitezke `into_idle` bidez, eta `hio::idle::IdleTcpSet`-an aparkatu; `from_idle`-k ondorengo irakurketak berreskuratzen ditu eta `WouldBlock` itzultzen du buferratutako baitiak geratzen direnean. Testu arrunteko lehen irakurketa `recv_managed()` bidez egiten da.
- `CancelHub` modulua `CancelReq` mezuak saioaren nukleara bideratzen ditu `pid % core_cnt` bidez; `CancelRegistry` 16 byteko giltzadun MAC bat baino ez gordetzen du, eta `derive_cancel_secret` funtzioak giltzak egoerarik gabe eratzen ditu `pid`-tik, konexioaren belaunatik eta protokoloaren bertsiotik abiatuta.
- `Shutdown` aktibatzen da `watch_shutdown_with` funtzioak eta `hio::chan` kanalaren itxieraren difusioak; `wait()` funtzioak ez du bozketaren tartea erabiltzen.
- Bezeroak `connect_tcp` (Happy Eyeballs v2) eta `connect_uds` konexio-ekimenak bateratzen ditu; `PgReplClient` kanporako erreplikazio logikoko konexioak eskaintzen ditu.

## Erabilera

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Abiarazte-paketearen ondoren protokolo-foi guztiak itzultzen ditu.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Irakurketarik zintzilik ez dagoenean berehala bidaltzen du, ACK atzeratua saihesteko.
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

Nukleo anitzeko garapen-inguruneetarako, erabili `#[hio::main(core_cnt = 2, mode = "each")]`; nukleo bakoitzak konexioaren logika bera exekutatzen du helbidea partekatzeko. Ikusi `examples/echo.rs` adibide oso baterako.

## APIa

### Entzunak

- `Listener::bind_tcp`: `bind_reused` bidez lotzen du TCPa; nukleo anitzek helbide bera lotu dezakete.
- `Listener::bind_uds`: Unix domeinuko soketa bat lotzen du; `uds_path(port)` funtzioak PostgreSQLen lehenetsi-ibidea ematen du.
- `Listener::accept`: konexio bat onartzen du eta, behar denean, `SSLRequest`/TLS negoziaketa osatzen du; ondoren, `Incoming::Conn` edo `Incoming::Cancel` itzultzen du.
- `Listener::serve`: saio bakoitza zuzenean kudeatzen du; saio konkurrenteak uniformeki `anydb_net::CoreServer`-ra bideratzen dira.
- `NetCfg`: frame-kanalak, TLS, `TlsMode`, cancel bideratzea, abiaraztearen denbora-muga eta `TCP_NODELAY` (lehenetsiz aktibatuta) konfiguratzeko erabiltzen da; `tcp_defer_accept`, `keep_alive` eta `tcp_user_timeout` aukerak, hurrenez hurren, `TCP_DEFER_ACCEPT`, `TCP_KEEP*` eta `TCP_USER_TIMEOUT` aukerekin lotzen dira, eta guztiak desaktibatuta daude lehenetsiz. Atzerakoak aukera bat ez badu onartzen, depurazio-erregistro bat egiten da, onarpenak etengabe jarraituz; `effective_tls_mode` aukerak benetan ezarritako politika adierazten du.
- Entzuleek ez dute `SO_RCVBUF`/`SO_SNDBUF` ezartzen; jasotze- eta bidalketa-buferrak kernelaren doikuntza automatikoari uzten zaizkio.

### Saioak

- `Conn::read_startup`: hasieratze-paketea irakurtzen du.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: mota jakineko frameen sarrera-irteera.
- `PgStream::buffered_in`: buferretan dauden baina oraindik kontsumitu gabe dauden eskaera-byteen kopurua.
- `PgStream::pending_out`: buferretara igarotzeko zain dauden erantzun-byteen kopurua.
- `Conn::into_idle` / `Conn::from_idle`: atsedeneko konexioak dehidratatu eta berreskuratu; `PgStream::into_idle` funtzioak `Error::IdleWouldBlock` itzultzen du bidalketa- edo jasotze-buferrak oraindik badaudenez gero.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: testu arrunta, nahastea eta TLS behartua; `Require`-k testu arrunteko hasieratzea baztertzen du eta `28000` kodera mapatzen da.
- `TlsSource::pem` / `der`: ziurtagiri-iturria; PEM fitxategiak edo runtimean sortutako DER formakoak onartzen ditu.
- `TlsAcceptorSlot::new` / `with_pool`: sortu onartzaile bat nukleo honetarako, bufer-pool bat partekatuz.
- `TlsAcceptorSlot::reload` / `install`: berrkargatu edo ordezkatu ziurtagiria.
- `TlsAcceptorSlot::arm_reload`: ordezkapen bero automatikoa SIGHUP seinalean.

### Kancelazioa eta itxiera

- `CancelReq`: tamaina finkoko POD bat, pid, giltza-luzera eta 256 byteko giltza-buferra darama; `new` funtzioak 4 eta 256 byte arteko balioak baliozkotzen ditu, eta `secret_slice` funtzioak baliozkoko aurrizkia itzultzen du.
- `CancelHub::new`: sortu sarrera-kutxa blokeorik gabea nukleo bakoitzerako.
- `CancelHub::pid_for` / `owner_of` / `route`: esleitu, kokatu eta bideratu `CancelReq` oso bat pidaren arabera; `route_u32` funtzioa bat dator giltza nuluko deialdi zaharrekin.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: erregistratu saio bat nukleo honetan denbora konstanteko baliozkotzapenarekin; sarrerek 16 byteko MAC bat baino ez dute gordetzen; `register_u32` funtzioa bat dator deialdi zaharrekin.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: deribatu egoerarik gabe `CancelKey` bat `pid`, `conn_epoch` eta protokoloaren bertsioaren arabera; atsedeneko saioek ez dute giltzak gordetzeko beharrik.
- `is_ktls_close_notify`: detektatu `EIO` kTLS erregistroen mugen ondorioz.
- `serve_cancel`: kontsumitu kartzelazio-eskaerak saioa dagoen nukleoan; baliozkotze-hutsegiteek ez dute `AbortToken` aktibatzen.
- `Shutdown`: klonatu partekatutako SIGINT/SIGTERM atxikitzailea eta itxieraren difusioa; `wait` funtzioa gertaeretan oinarrituta blokeatzen du, eta `trigger` funtzioak eskuz abiarazten du.

### Bezeroa

- `connect_tcp`: Happy Eyeballs v2; hostnamea ebazten du lehenik dual-stack-erako, eta ondoren konexioak txandakatzen ditu.
- `connect_uds`: konektatu tokiko soket batera.
- `dial`: aukeratu modu uniformean `Endpoint`-aren arabera.
- `ReplCfg`, `PgReplClient`: `replication=database` balioarekin abiarazten dira, SCRAM-SHA-256 autentifikazioarekin eta, aukeran, erabiltzaile-espazioko TLSarekin (gako-ekstrakziorik gabe); `start_replication` funtzioak `START_REPLICATION` bidaltzen du eta gehienez `CopyBothResponse` kontsumitzen du; ondoren, `XLogData`, `PrimaryKeepalive` eta `StandbyStatusUpdate` trukatzen ditu; `stream_mut` funtzioak beste erreplikazio-agindu batzuei marko-kanal bera berrerabiltzen uzten die.

## Diseinuaren ezaugarri nagusiak

Irakurketa-buferrak `BufPool`-etik alokatzen dira: lehen blokea 4 KiB-koa da finkoki, eta marko bat irakurketa baten edo biaren barruan iristen bada, zuzenean maileguan hartzen da, marko bakoitzeko kopiorik egin gabe. 64 KiB-ko poolaren muga gainditzen duten markoak heap-eko buferrera pasatzen dira; haien edukiera tamaina unean oinarrituta bikoizten da, eta irakurketek amortizatutako O(n) konplexutasuna dute. Guztiz kontsumitu ondoren, 4 irakurketa-bloke baino gehiagoko buferrak askatzen dira. Idazketa-buferrak berehala itzultzen dira flushean ondoren, eta konexio geldoek ez dute erabiltzaile-espazioko buferrerik gordetzen.

Idazketak marko bakoitzaren arabera multzokatzen dira. Multzo batek lehen segmentuaren edukiera gainditzen duenean, bigarren segmentu bat irekitzen da, lehen segmentu osoa buferr handiago batera kopiatu beharrean; flusheak bi segmentuak `hio_buf::IoPair` bidez `writev` bakar batera pasatzen ditu, eta, beraz, pipeline-erantzunek sistema-dei bakarra sortzen dute normalean.

TLS konfigurazioak rustls-ek `Arc` baten atzean gordetzen ditu—kreditu honetako partekatze-muga bakarra—; konexioa ezarri ondoren, nukleo bakoitzak `Rc<TlsAcceptor>` eta `Rc<BufPool>` soilik gordetzen ditu.

Utzerik eskatzeko eskaerek nukleo edozeinetan irits daitezke; `CancelHub`-ek helbide-sarrera bat PIDaren arabera soilik hautatzen du, blokeorik sartu gabe. Nukleo helmugak 16 byteko MAC bat edo hartutako gakoa denbora konstanteko konparazio baten bidez egiaztatzen du, eta egiaztapena onartu ondoren soilik jakinarazten dio bere `AbortSource`-ek saioari.

TLS zuzenak `MSG_PEEK` erabiltzen du byte bakarra aztertzeko, jasotzeko ilara kontsumitu gabe; eskualdaketa, autentifikazioa eta erreplikazio-markoak `PgStream` bera eta nukleo bakoitzeko buferr-pool bera berrerabiltzen dituzte.
