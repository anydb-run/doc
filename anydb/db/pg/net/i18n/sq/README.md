# anydb_pg_net

Shtresa e aksesit në rrjet e anydb: çdo bërthamë punëtore hio dëgjon në mënyrë të pavarur në sockete TCP dhe Unix domain, përfundon negociatën e nisjes së PostgreSQL dhe përditësimin TLS, si dhe ofron rrjedha të ripërdorshme të kornizuara, rrugëzim anulimi ndërbërthamor dhe mbyllje graduale.

Një runtime me një bërthamë, i bazuar në [hio](https://atomgit.com/net3/hio); rrugët e nxehta nuk ndajnë gjendje ndërmjet thread-eve. Mbyllja nxitet nga monitorimi i sinjaleve dhe një transmetim mbylljeje pa buffer—pa kontrollim periodik.

## Karakteristikat

- Çdo bërthamë dëgjon në të njëjtën adresë TCP përmes `bind_reused`; kernel-i shpërndan lidhjet në radët përkatëse të bërthamave. Ndërfaqja e njëjtë mbështet gjithashtu sockete lokale të formës `/tmp/.s.PGSQL.<port>`.
- Paketa e nisjes pranon çdo version minor të versionit kryesor 3; versionet minor mbi 3.2 i kalojnë serverit për fallback, i cili dërgon `NegotiateProtocolVersion`. Shtresa e transportit nuk i refuzon ato herët.
- `SSLRequest` përditësohet në vend te [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); lidhjet ndajnë grupin e buffer-eve `NetCore::shared_pool()` të çdo bërthame.
- Kur byte-i i parë është `0x16`, TLS-ja e drejtpërdrejtë (`sslnegotiation=direct`) është në fuqi: bëhet fillimisht një parashikim, në mënyrë që byte-at të mbeten në radën e marrjes së kernel-it; shtresa TLS lexon ClientHello-n drejtpërdrejt, pa bashkim prefikshesh ose pritje për `SSLRequest`.
- Me aktivizimin e veçorisë `tls` të `hio`, trafiku kalon përmes kTLS: sapo të përfundojë dorezimi, çelësat e trafikut i kalojnë kernel-it dhe gjendja TLS në hapësirën e përdoruesit zerohet; `-EIO` i raportuar nga kernel-i në kufijtë e rekordeve (`close_notify` nga partneri) normalizohet në një EOF të pastër.
- `NetCfg::tls_mode` ofron `Disabled`, `Allow` dhe `Require`: kur nuk është konfiguruar asnjë certifikatë, `Allow` degradohet në `Disabled`, duke mundësuar nisjen pa certifikata; `Require` kthen SQLSTATE `28000` për një `StartupMessage` në tekst të thjeshtë.
- Certifikatat TLS ndërrohen në kohë reale për çdo bërthamë përmes `TlsAcceptorSlot`; SIGHUP nxit ribashkimin e skedarit, ndërsa dorezimet në vazhdim vazhdojnë me certifikatën e vjetër.
- `PgStream` huazon një bllok 4 KiB nga grupi i buffer-eve vetëm gjatë leximit të parë; kornizat normale nuk kopjohen. Kur është në pushim, nuk mbahen buffer-e leximi/shkrimi; pritja në pushim mbështjell vetëm `AsyncReadable::readable()`, dhe një skadencë nuk e anullon një `io.read` në proces.
- Të dyja lidhjet me tekst të thjeshtë dhe kTLS mund të dehidratohen në `IdleState` përmes `into_idle` dhe të parkohen në `hio::idle::IdleTcpSet`; `from_idle` vazhdon leximet e mëvonshme dhe kthen `WouldBlock` kur mbeten byte të bufferuara. Leximi i parë me tekst të thjeshtë kalon përmes `recv_managed()`.
- `CancelHub` i drejton `CancelReq` te bërthama e seancës përmes `pid % core_cnt`; `CancelRegistry` ruaj vetëm një MAC me çelës 16-bajtësh, dhe `derive_cancel_secret` nxjerr çelësat pa gjendje nga `pid`, gjenerimi i lidhjes dhe versioni i protokollit.
- `Shutdown` zgjohet nga `watch_shutdown_with` dhe transmetimi i mbylljes së `hio::chan`; `wait()` nuk përdor interval kërkimi.
- Klienti bashkon dialimin `connect_tcp` (Happy Eyeballs v2) dhe `connect_uds`; `PgReplClient` ofron lidhje dalëse logjike replikimi.

## Përdorimi

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Ekogu çdo kornizë protokoll pas paketës së nisjes.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Shkruan prapa menjëherë kur nuk ka lexime në pranim, duke shmangur ACK të vonuar.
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

Për runtime me shumë bërthama, përdorni `#[hio::main(core_cnt = 2, mode = "each")]`; çdo bërthamë ekzekuton të njëjtën logjikë lidhjeje për të ndarë adresën. Shihni `examples/echo.rs` për një shembull të plotë.

## API

### Dëgjimi

- `Listener::bind_tcp`: lidh TCP përmes `bind_reused`; shumë bërthama mund të lidhin të njëjtën adresë.
- `Listener::bind_uds`: lidh një soket në domenin Unix; `uds_path(port)` jep rrugën parazgjedhje të PostgreSQL.
- `Listener::accept`: pranon një lidhje dhe përfundon negociimin e `SSLRequest`/TLS sipas nevojës, duke kthyer `Incoming::Conn` ose `Incoming::Cancel`.
- `Listener::serve`: trajton çdo seancë në vijë; seancat e njëkohshme shpërndahen në mënyrë të njëtrajtshme te `anydb_net::CoreServer`.
- `NetCfg`: konfiguron kanalet e kornizave, TLS, `TlsMode`, rrugëzimin e anulimit, kohëzgjatjen e nisjes dhe `TCP_NODELAY` (aktivizuar si parazgjedhje); `tcp_defer_accept`, `keep_alive` dhe `tcp_user_timeout` përkatësisht mapojnë te `TCP_DEFER_ACCEPT`, `TCP_KEEP*` dhe `TCP_USER_TIMEOUT`, të gjitha të çaktivizuara si parazgjedhje—nëse backend-i nuk e mbështet një opsion, regjistrohet një log i detajuar pa ndërprerë pranimet; `effective_tls_mode` raporton politikën reale të zbatimit.
- Dëgjuesit nuk e vendosin `SO_RCVBUF`/`SO_SNDBUF`; tamponët e marrjes dhe dërgimit lihen rregullimit automatik të kernelit.

### Sesione

- `Conn::read_startup`: lexon paketën e nisjes.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O e kuadrove të tipizuara.
- `PgStream::buffered_in`: numri i baitëve të kërkesave të tamponuara, por që ende nuk janë përpunuar.
- `PgStream::pending_out`: numri i baitëve të përgjigjeve që presin të fluten.
- `Conn::into_idle` / `Conn::from_idle`: dehidratojnë dhe rivendosin lidhjet në gjendje pushimi; `PgStream::into_idle` kthen `Error::IdleWouldBlock` kur tamponët e dërgimit ose marrjes janë ende të mbushur.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: TLS me tekst të thjeshtë, i përzier dhe i detyruar; `Require` refuzon nisjen me tekst të thjeshtë dhe i korrespondon `28000`.
- `TlsSource::pem` / `der`: burimi i certifikatës, duke mbështetur skedarë PEM ose DER të gjeneruar gjatë ekzekutimit.
- `TlsAcceptorSlot::new` / `with_pool`: krijon një pranues për këtë bërthamë, duke ndarë një grup tamponësh.
- `TlsAcceptorSlot::reload` / `install`: rimbush ose zëvendëson certifikatën.
- `TlsAcceptorSlot::arm_reload`: zëvendësim automatik i nxehtë gjatë SIGHUP.

### Anulimi dhe mbyllja

- `CancelReq`: një POD me madhësi fikse që përmban një pid, gjatësinë e çelësit dhe një tampon 256-bajtësh të çelësit; `new` vërteton nga 4 deri në 256 baitë, ndërsa `secret_slice` kthen parashtesën e vlefshme.
- `CancelHub::new`: krijon një kuti hyrëse pa kyçje për çdo bërthamë.
- `CancelHub::pid_for` / `owner_of` / `route`: cakton, lokalizon dhe rrugëzon një `CancelReq` të plotë sipas pid-it; `route_u32` është i përputhshëm me thirrjet e vjetra pa çelës.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: regjistron një sesion në këtë bërthamë me vërtetim në kohë konstante; hyrjet ruajnë vetëm një MAC 16-bajtësh; `register_u32` është i përputhshëm me thirrjet e vjetra.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: nxjerr pa ruajtur shtet një `CancelKey` nga `pid`, `conn_epoch` dhe versioni i protokollit; sesionet në gjendje pushimi nuk kanë nevojë të ruajnë çelësa.
- `is_ktls_close_notify`: zbulon `EIO` në kufijtë e rekordeve kTLS.
- `serve_cancel`: përpunon kërkesat e anulimit në bërthamën ku ndodhet sesioni; dështimet e vërtetimit nuk shkaktojnë `AbortToken`.
- `Shutdown`: kopjon bllokimin e përbashkët SIGINT/SIGTERM dhe transmetimin e mbylljes; `wait` bllokon në mënyrë të drejtuar nga ngjarjet, ndërsa `trigger` e nxit manualisht.

### Klienti

- `connect_tcp`: Happy Eyeballs v2, zgjidh fillimisht emrin e hostit për dy shtresa protokollish, pastaj ndërthur lidhjet.
- `connect_uds`: lidhet me një soket lokal.
- `dial`: zgjedh në mënyrë të njëtrajtshme sipas `Endpoint`.
- `ReplCfg`, `PgReplClient`: fillon me `replication=database`, vërtetim SCRAM-SHA-256, TLS opsional në hapësirën e përdoruesit (pa nxjerrje çelësi); `start_replication` dërgon `START_REPLICATION` dhe konsumon deri në `CopyBothResponse`, më pas shkëmben `XLogData`, `PrimaryKeepalive`, dhe `StandbyStatusUpdate`; `stream_mut` lejon komandat e tjera të replikimit të ripërdorin të njëjtin kanal kornizash.

## Pikat kryesore të dizajnit

Bufferat e leximit merren me qira nga `BufPool`: blloku i parë është fiks në 4 KiB, dhe kur një kornizë arrin brenda një ose dy leximeve, ajo huazohet drejtpërdrejt pa kopjim për kornizë. Kornizat që tejkalojnë kufirin e pool-it prej 64 KiB kalojnë në një buffer në heap, me kapacitetin që dyfishohet bazuar në madhësinë aktuale dhe leximet që marrin O(n) të amortizuar; pas konsumimit të plotë, bufferat që tejkalojnë 4 blloqe leximi lëshohen. Bufferat e shkrimit kthehen menjëherë pas flush-it, dhe lidhjet idle nuk mbajnë bufferë në hapësirën e përdoruesit.

Shkrimet grumbullohen në grupe sipas çdo kuadri. Kur një grup e tejkalon kapacitetin e segmentit të parë, hapet një segment i dytë në vend që i gjithë segmenti i parë të kopjohet në një tampon më të madh; spastrimi i dërgon të dyja segmentet në një të vetme `writev` përmes `hio_buf::IoPair`, ndaj përgjigjet e pipelinezuara zakonisht rezultojnë në një thirrje të vetme sistemi.

Konfigurimet TLS mbahen nga rustls pas një `Arc`—kufiri i vetëm i përbashkët në këtë kabinë; pasi lidhja krijohet, çdo bërthamë ruan vetëm `Rc<TlsAcceptor>` dhe `Rc<BufPool>`.

Kërkesat për anulim mund të mbërrijnë në çdo bërthamë; `CancelHub` zgjedh një kuti hyrëse vetëm sipas pid-it, pa futur asnjë kyçje. Bërthama synim verifikon një MAC 16-bajtësh ose një çelës të nxjerrë përmes krahasimi me kohë konstante dhe vetëm pas verifikimit `AbortSource` i kësaj bërthame njofton seancën.

TLS-ja e drejtpërdrejtë përdor `MSG_PEEK` për të shqyrtuar një byte të vetëm pa e konsumuar radhën e marrjes; dëshmimet, autentikimi dhe kornizat e replikimit përdorin të njëjtën `PgStream` dhe rezervuarin e tamponëve për çdo bërthamë.
