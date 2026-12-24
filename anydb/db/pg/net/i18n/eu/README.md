# anydb_pg_net

anydb-ren sare-sarrera geruza: hio lan-nucleo bakocek modu independentean entzuten ditu TCP eta Unix domeinuko soketak, burutzen du PostgreSQL abiarazte-hitzarmena eta TLS igoera, eta ematen ditu berrikuragarriko marka-joerak, nukleoen arteko utzearren bideztatzea eta itxera zehatza.

[hio](https://atomgit.com/net3/hio) oinarritutako nukle bakarreko runtimea; bide hotzean ez da inongo estatua partekatzen hodeien artean. Itxera seinale-entzuleek eta zero-buferrako itzi-zabalgapenek bultzatzen dute — ez da polizio periodikorik behar.

## Ezaugarriak

- Nucleo bakocek `bind_reused` bidez entzuten du TCP helbide bera; kernalak konexioak nucleo bakoitzaren koadernak bideratzen ditu. Interfaze berean `/tmp/.s.PGSQL.<port>` itxurako lokaleko soketak ere onartzen ditu.
- Abiarazte-paketa 3 bertsio nagusiaren edozein azpibertsio onartzen du; 3.2-tik gora azpibertsioak zerbitzariaren berrikera-prozesuak kudeatuko ditu, eta zerbitzariak `NegotiateProtocolVersion` bidaliko du. Geruza transmitokideak ez du aurretik ukitzen.
- `SSLRequest` lekuan bertan [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) bihurtzen da; konexioek nukleo bakoitzeko `NetCore::shared_pool()` buferraren plaza partekatzen dute.
- Lehen bytea `0x16` bada, zuzeneko TLS-a da (`sslnegotiation=direct`): lehenik begiratzen da (peek), byte horiek kernelaren jaso-koaderan mantentzen direla ziurtatzeko; TLS geruzak zuzenean irakurten du ClientHello, aurrenean lotu beharrik gabe edo `SSLRequest`-aren itxaronik gabe.
- `hio`-ren `tls` ezaugarria piztuta, trafikoak kTLS bidez doa: eskutuketa amaitzean trafiko-gakoa kernelari ematen zaio, eta erabiltzaile-estatikako TLS egoera zeroztatzen da; kernelak grabazio-mugatan (bestaldeko `close_notify`) ematen duen `-EIO` garbi-EOF gisa normalizatzen da.
- `NetCfg::tls_mode`-k `Disabled`, `Allow` eta `Require` eskaintzen ditu: ziurtagiriak konfiguratuta ez badago, `Allow` `Disabled`-ra jaisten da, ziurtagiri-orrezko abiaraztea posible eginez; testuinguru-argia `StartupMessage`-ren kasuan, `Require` SQLSTATE `28000` ituliko du.
- TLS ziurtagiriak `TlsAcceptorSlot` bidez nukleka ordezkatzen dira hotzean; SIGHUP-ak fitxategiak berriro irakurtea eragiten du, eta indarrean dauden eskutaketak ziurtagiri zaharrek jarraitzen dute.
- `PgStream` lehen irakurketan soilik mailegatu egiten du 4 KiB bloke bat buferraren plazatik; marka ohikoak ez dira kopiatzen. Inaktiboan ez du irakurketa edo idazketa buferrik jasean; inaktiboaren itxaropenak `AsyncReadable::readable()`-ra soilik bultxatzen du, eta denbora-iraiketak ez du `io.read` indarrean zehaztu.
- Testuinguru-argia konexioak eta kTLS konexioak `into_idle` bidez `IdleState`-ra pasatu daitezke, eta `hio::idle::IdleTcpSet`-ean berotzen dira; `from_idle`-k jarraiko irakurketak berrezartzen ditu, eta buferran byteak badituzte `WouldBlock` ituliko du. Testuinguru-argiko lehen irakurketak `recv_managed()`-tik pasatzen du.
- `CancelHub`-k `pid % core_cnt` bidez `CancelReq` sesio-nucleora bideratzen du; `CancelRegistry`-k 16 byte-ko gako-zehaztutako MAC-a gordetzen du soilik, eta `derive_cancel_secret`-k `pid`-tik, konexio-alditik eta protokolo-bertsiotik gako-orria modu orria gabea eratorri egiten du.
- `Shutdown` `watch_shutdown_with`-ek eta `hio::chan` itzi-zabalgapenak esnaten du; `wait()`-k ez du polizio-tartea erabiltzen.
- Bezeroak `connect_tcp` (Happy Eyeballs v2) eta `connect_uds`-ko dialogika batu ditu; `PgReplClient`-k kanpo-aldizkari-kopiatzeko konexioak eskaintzen ditu.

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
    // Ez bada irakurtzeko datu itxaronik, berehala idatzi itzuli, erantzun atzerapena saihesteko.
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

Nucleo askoko runtimearentzat, `#[hio::main(core_cnt = 2, mode = "each")]` erabili mesedez; nucleo bakoitzak lotura-logika bera exekutatu egiten du helbidea partekatzeko. Adibide osoa `examples/echo.rs`-n ikus daiteke.

## API

### Entzunak

- `Listener::bind_tcp`: `bind_reused` bidez TCP lotzen du; nucleo askok helbide bera lotu dezakete.
- `Listener::bind_uds`: Unix domeinuko soketa lotzen du; `uds_path(port)`-ek PostgreSQL default bidea sortzen du.
- `Listener::accept`: konexio bat onartzen du eta, behar denean, `SSLRequest`/TLS negoziaketa osatzen du; ondoren, `Incoming::Conn` edo `Incoming::Cancel` itzultzen du.
- `Listener::serve`: sesioak ordenan kudeatzen ditu; paralelo-sesioak `anydb_net::CoreServer`-ra bideratzen dira.
- `NetCfg`: marka-bide-kanala, TLS, `TlsMode`, utzearren bideztatzea, abiarazte-denbora-muga eta `TCP_NODELAY` (lehenetsita piztuta) konfiguratzen ditu; `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` hurrenez hurren `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT`-ri dagozkio, lehenetsita itzita — atze-zerbitzuak aukera bat ez badu onartzen, debug-eguna soilik idazten du eta konexio-jasoa ez da eteten; `effective_tls_mode`-k indarrean dauden politikak ematen ditu.
- Entzuleak ez du `SO_RCVBUF`/`SO_SNDBUF` ezarri; jasotzeko eta bidaltzeko buferak kernelak modu automatikoan doitu egiten ditu.

### Saioak

- `Conn::read_startup`: abiarazte-paketa irakurtzen du.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: mota-dun marken I/O.
- `PgStream::buffered_in`: buferretan dauden baina oraindik kudeatu gabeko eskaera byteen kopurua.
- `PgStream::pending_out`: buferretan itxaroten dauden erantzun byteen kopurua.
- `Conn::into_idle` / `Conn::from_idle`: inaktibo konexio-egoera ateratzea eta berrezartzea; bidaltzeko edo jasoetako buferran datu gerorik badago, `PgStream::into_idle` `Error::IdleWouldBlock` ituliko du.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: testuinguru-argia, nahaska eta behar-beharko TLS; `Require` testuinguru-argiko abiaraztea ukatzen du eta `28000`-ra mapatzen du.
- `TlsSource::pem` / `der`: ziurtagiri-iturria; PEM fitxategiak edo runtimean sortutako DER formakoak onartzen ditu.
- `TlsAcceptorSlot::new` / `with_pool`: nukleo honetarako TLS onartzailea sortzen du, buferrak partekatuta.
- `TlsAcceptorSlot::reload` / `install`: ziurtagiriak berriz kargatzen edo ordezten ditu.
- `TlsAcceptorSlot::arm_reload`: SIGHUP jasotzean automatikoki hot-reload ordezkapena egiten du.

### Ezeztapena eta itxiera

- `CancelReq`: tamaina finkoko POD bat da; pid-a, giltzaren luzera eta 256 byteko giltz-buferra barne hartzen ditu; `new`-k 4 eta 256 byte egiaztatzen ditu, eta `secret_slice`-k aurralde baliagarria itzultzen du.
- `CancelHub::new`: nukleo bakoitzerako blokeorik gabeko sarrera-kutxa bat sortzen du.
- `CancelHub::pid_for` / `owner_of` / `route`: pidaren arabera esleitzen, kokatzen eta bideratzen du `CancelReq` osoa; `route_u32` bertsio zaharreko giltzarik gabeko deiak onartzen ditu.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: saioa nukleo honetan erregistratzen du, denbora konstanteko egiaztapena erabiliz; sarrerak 16 byteko MAC bat baino ez du gordetzen; `register_u32` bertsio zaharreko deiak onartzen ditu.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: egoerarik gabe, `pid`-tik, `conn_epoch`-tik eta protokoloaren bertsiotik `CancelKey` bat eratortzen du; saio inaktiboek ez dute giltzarik gordetzen.
- `is_ktls_close_notify`: kTLS erregistroen mugetan `EIO` detektatzen du.
- `serve_cancel`: saioa dagoen nuklean ezeztapen-eskaerak prozesatzen ditu; egiaztapenak huts egiteak ez du `AbortToken` bat aktibatzen.
- `Shutdown`: SIGINT/SIGTERM sarraila partekatua eta itxiera-iragazketa klonatzen ditu; `wait`-ek gertaeretan oinarrituta blokeatzen du, eta `trigger`-ek eskuz aktibatzen du.

### Bezeroa

- `connect_tcp`: Happy Eyeballs v2; lehenik host-izena ebazten du bi-stack onartzea ahalbidetzeko, eta gero konexioak txandaka sortzen ditu.
- `connect_uds`: tokiko soket batera konektatzen du.
- `dial`: `Endpoint`-aren arabera aukeraketa orekatua egiten du.
- `ReplCfg`, `PgReplClient`: `replication=database` aukerarekin abiarazten dira, SCRAM-SHA-256 autentifikazioarekin, eta aukarizko erabiltzaile-espazioko TLSarekin (giltzak ateratzeke); `start_replication`-ek `START_REPLICATION` bidaltzen du eta `CopyBothResponse` arte kontsumitzen du; ondoren `XLogData`, `PrimaryKeepalive` eta `StandbyStatusUpdate` trukatzen dira; `stream_mut`-ek beste erreplikazio-agindu batzuei markatzat bera berrerabiltzea baimentzen die.

## Diseinuaren ezaugarri nabarmenak

Irakurketa-buferrak `BufPool`-etik mailegatzen dira: lehen blokea 4 KiB-koa da; marka bat edo bi irakurketan iristen bada, zuzenean maileguan hartzen da, markaz-marka kopiatu beharrik gabe. 64 KiB-ko poolaren muga gainditzen duten markak heap-eko buferrerako itzultzen dira, edukiera uneko tamainaren arabera bikoiztu egiten da, eta irakurketaren konplexutasun amortizatua O(n) da; erabat kontsumitu ondoren, 4 irakurketa-bloketik gorako buferrak askatzen dira. Idazketa-buferrak freskatu bezain itzultzen dira, eta konexio aktiboek ez dute erabiltzaile-espazioko buferririk gordetzen.

Idazketak markaz marka taldeka prozesatzen dira. Taldeak lehen segmentuaren edukiera gainditzen duenean, bigarren segmentu bat irekitzen da, lehen segmentua oso-osorik buferra handiago batera kopiatu beharrean; freskatzeak `hio_buf::IoPair` bidez bi segmentuak `writev` bakar bati ematen dizkie, eta, beraz, erantzun pipelinedunek sarritan sistema-dei bakarrik behar dute.

TLS konfigurazioa rustls-ek `Arc` bidez edukitzen du — crate honetako partekatze-muga bakarra da hau—; konexioa ezarri ondoren, nukleo bakoitzak `Rc<TlsAcceptor>` eta `Rc<BufPool>` bakarrik gordetzen ditu.

Ezeztapen-eskaerak edozein nukleotan ager daitezke; `CancelHub`-ek sarrera-kutxa pidaren arabera hautatzen du, inolako blokeorik erabili gabe. Helburuko nukleoak 16 byteko MACa edo giltz eratortua denbora konstantean konparatzen du, eta egiaztapena onartu ondoren bakarriagok nukleo horretako `AbortSource`-k jakinarazten dio saioari.

TLS zuzenak `MSG_PEEK` erabiltzen du byte bakarra atzitzeke, jasotze-ilara kontsumitu gabe; eskukada, autentifikazioa eta erreplikazio-markak `PgStream` bera eta nukleo bakoitzeko buferra-pool bera berrerabiltzen dituzte.
