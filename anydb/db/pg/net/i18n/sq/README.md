# anydb_pg_net

Shtresa e qasjes në rrjet e anydb: çdo bërthamë pune hio monitoron në mënyrë të pavarur socketet TCP dhe të domenit Unix, përfundon negociatën e nisjes së PostgreSQL dhe përditësimin TLS, si dhe ofron rrjedha të ripërdorshme me korniza, anulim të rrugëtimit ndërbërthamor dhe mbyllje elegante.

Runtime me një bërthamë, bazuar në [hio](https://atomgit.com/net3/hio); rruga e nxehtë nuk ndan gjendje ndërmjet fijeve. Mbyllja nxitet nga watch-i i sinjaleve dhe transmetimi i mbylljes me zero tamponë, pa polling me timer.

## Karakteristikat

- Çdo bërthamë përdor `bind_reused` për të monitoruar të njëjtën adresë TCP; bërthama i shpërndan lidhjet në radhët e secilës bërthamë. E njëjta ndërfaqe mbështet gjithashtu sockete lokale në formën `/tmp/.s.PGSQL.<port>`.
- Paketa e nisjes pranon çdo version nën të versionit kryesor 3; versionet nën mbi 3.2 i kalojnë serverit për të bërë fallback dhe për të dërguar `NegotiateProtocolVersion`; shtresa e transmetimit nuk i refuzon paraprakisht.
- `SSLRequest` përditësohet në vend në [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); lidhja ndan tamponët e `NetCore::shared_pool()` të bërthamës aktuale.
- Kur baiti i parë është `0x16`, trajtohet si TLS i drejtpërdrejtë (`sslnegotiation=direct`): fillimisht bëhet një peek për zbulim, baitet mbeten në radhën e pranimit të bërthamës, dhe shtresa TLS e lexon drejtpërdrejt ClientHello-n, pa pasur nevojë të bashkojë një parashtesë ose të presë `SSLRequest`.
- Pas aktivizimit të karakteristikës `tls` të `hio`, përdoret kTLS: sapo përfundon dorëzimi, çelësat e trafikut i kalojnë bërthamës dhe gjendja TLS e hapësirës së përdoruesit resetohet në zero; `-EIO`-ja (`close_notify` nga ana tjetër) e raportuar nga bërthama në kufijtë e regjistrave normalizohet si EOF normal.
- `NetCfg::tls_mode` ofron `Disabled`, `Allow` dhe `Require`: kur certifikata nuk është konfiguruar, `Allow` degradohet në `Disabled` dhe mund të nisëhet pa certifikata; `Require` kthen SQLSTATE `28000` për `StartupMessage` në tekst të thjeshtë.
- Certifikatat TLS ndërrohen në mënyrë të nxehtë, bërthamë për bërthamë, përmes `TlsAcceptorSlot`; SIGHUP nxit rileximin e skedarëve, ndërsa dorëzimet në vazhdim vazhdojnë të përdorin certifikatën e vjetër.
- `PgStream` huazon një bllok prej 4 KiB nga grupi i tamponëve vetëm gjatë leximit të parë; kornizat normale nuk kopjohen. Kur është i pashfrytëzuar, nuk mban tamponë leximi/shkrimi; pritja e pashfrytëzuar mbulon vetëm `AsyncReadable::readable()` dhe skadimi nuk e anullon `io.read` në vazhdim.
- Lidhjet me tekst të thjeshtë dhe kTLS mund të thahen me `into_idle` në `IdleState` dhe të parkohen në `hio::idle::IdleTcpSet`; `from_idle` i rikthen leximet e mëvonshme, ndërsa nëse ka ende baitë në tamponë, kthen `WouldBlock`. Leximi i parë në tekst të thjeshtë përdor `recv_managed()`.
- `CancelHub` rrugëton `CancelReq` drejt bërthamës ku ndodhet seanca sipas `pid % core_cnt`; `CancelRegistry` mban vetëm një MAC me çelës prej 16 baitësh; `derive_cancel_secret` mund të nxjerrë pa ruajtur gjendje çelësa sipas `pid`, brezit të lidhjes dhe versionit të protokollit.
- `Shutdown` zgjohet nga `watch_shutdown_with` dhe transmetimi i mbylljes së `hio::chan`; `wait()` nuk përcakton interval polling.
- Klientët përdorin në mënyrë të unifikuar `connect_tcp` (Happy Eyeballs v2) dhe `connect_uds` për lidhje; `PgReplClient` ofron lidhje dalëse për replikim logjik.

## Përdorimi

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Eho-son çdo kornizë protokoll pas paketës së nisjes.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Kur nuk ka kërkesa për t'u lexuar, shkruaj menjëherë përgjigjen për të shmangur vonesën e ACK.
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

Runtime me shumë bërthama përdor `#[hio::main(core_cnt = 2, mode = "each")]`; çdo bërthamë ekzekuton të njëjtën logjikë lidhjeje dhe ripërdor adresën. Shembullin e plotë shiheni në `examples/echo.rs`.

## Ndërfaqet

### Monitorimi

- `Listener::bind_tcp`: lidh TCP me `bind_reused`; disa bërthama mund të lidhen me të njëjtën adresë.
- `Listener::bind_uds`: lidh sockete të domenit Unix; `uds_path(port)` jep rrugën parazgjedhëse të PostgreSQL.
- `Listener::accept`: pranon lidhje dhe, sipas nevojës, përfundon negociatën `SSLRequest`/TLS, duke kthyer `Incoming::Conn` ose `Incoming::Cancel`.
- `Listener::serve`: trajton secilën seancë në mënyrë të integruar; seancat paralele i dorëzon të gjitha `anydb_net::CoreServer` për orkestrim.
- `NetCfg`: konfiguron kanalin e kornizave, TLS, `TlsMode`, rrugëtimin e anulimit, vonesën e nisjes dhe `TCP_NODELAY` (aktivizuar parazgjedhurazi); `tcp_defer_accept`, `keep_alive` dhe `tcp_user_timeout` pasqyrojnë përkatësisht `TCP_DEFER_ACCEPT`, `TCP_KEEP*` dhe `TCP_USER_TIMEOUT`, të cilat janë të çaktivizuara parazgjedhurazi; kur backend-i nuk i mbështet opsionet, vetëm regjistrohet një log debugimi pa ndërprerë pranimin; `effective_tls_mode` tregon politikën që zbatohet në të vërtetë.
- Monitoruesi nuk vendos `SO_RCVBUF`/`SO_SNDBUF`, por ua lë bërthamës optimizimin automatik të tamponëve të pranimit dhe dërgimit.

### Seancat

- `Conn::read_startup`: lexon paketën e nisjes.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: lexim/shkrim i kornizave të tipizuara.
- `PgStream::buffered_in`: numri i baitëve të kërkesave të tamponuara, por të pashfrytëzuara.
- `PgStream::pending_out`: numri i baitëve të përgjigjeve që presin të flushohen.
- `Conn::into_idle` / `Conn::from_idle`: tharja dhe rikthimi i lidhjeve të pashfrytëzuara; `PgStream::into_idle` kthen `Error::IdleWouldBlock` kur ka ende tamponë për dërgim ose pranim.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: tekst i thjeshtë, i përzier dhe TLS i detyruar; `Require` refuzon nisjen me tekst të thjeshtë dhe e pasqyron në `28000`.
- `TlsSource::pem` / `der`: Burimi i certifikatës, mbështet skedarë PEM ose DER të gjeneruar në kohë ekzekutimi.
- `TlsAcceptorSlot::new` / `with_pool`: Krijon acceptor-in e kësaj bërthame, duke ndarë grupin e tamëve.
- `TlsAcceptorSlot::reload` / `install`: Rilexon ose zëvendëson certifikatën.
- `TlsAcceptorSlot::arm_reload`: Ndërrim i nxehtë automatik me SIGHUP.

### Anulimi dhe ndalimi

- `CancelReq`: POD me gjatësi fikse, që përmban pid-in, gjatësinë e çelësit dhe një tamë çelësi prej 256 bajtësh; `new` verifikon nga 4 deri në 256 bajtë, `secret_slice` merr parashtesën e vlefshme.
- `CancelHub::new`: Krijon një kuti hyrëse pa kyçje për çdo bërthamë.
- `CancelHub::pid_for` / `owner_of` / `route`: Cakton, lokalizon dhe drejton `CancelReq`-in e plotë sipas pid-it; `route_u32` është i përputhshëm me thirrjet e vjetra me çelës zero.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Regjistrimi i seancës në këtë bërthamë dhe verifikimi me kohë konstante; hyrjet ruajnë vetëm MAC prej 16 bajtësh; `register_u32` është i përputhshëm me thirrjet e vjetra.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Nxjerr pa gjendje një `CancelKey` sipas `pid`, `conn_epoch` dhe versionit të protokollit; seancat pa aktivitet nuk kanë nevojë të ruajnë çelësin.
- `is_ktls_close_notify`: Njeh `EIO`-në në kufijtë e regjistrimeve kTLS.
- `serve_cancel`: Konsumon kërkesat e anulimit në bërthamën ku ndodhet seanca; një verifikim i dështuar nuk aktivizon `AbortToken`.
- `Shutdown`: Klonon shulën e përbashkët SIGINT/SIGTERM dhe transmetimin e mbylljes; `wait` pret sipas ngjarjeve, `trigger` aktivizohet manualisht.

### Klienti

- `connect_tcp`: Happy Eyeballs v2; emri fillimisht zgjidhet me dy stivë protokolli dhe më pas garohet në mënyrë të ndërthurur.
- `connect_uds`: Lidhje me një soket lokal.
- `dial`: Zgjedh në mënyrë të unifikuar sipas `Endpoint`.
- `ReplCfg`, `PgReplClient`: Niset me `replication=database`, autentikim SCRAM-SHA-256, TLS opsional në hapësirën e përdoruesit (pa aktivizuar nxjerrjen e çelësave); `start_replication` dërgon `START_REPLICATION` dhe konsumon deri në `CopyBothResponse`, pastaj dërgon dhe merr `XLogData`, `PrimaryKeepalive` dhe `StandbyStatusUpdate`; `stream_mut` u mundëson komandave të tjera të replikimit të ripërdorin të njëjtin kanal kuadri.

## Pikat kryesore të dizajnit

Tamët e leximit huazohen nga `BufPool`: blloku i parë është fiks 4 KiB; kur një kuadër mbërrin brenda një ose dy leximeve, huazohet drejtpërdrejt, pa kopjim kuadër pas kuadri. Kuadrot që e tejkalojnë kufirin prej 64 KiB të grupit kthehen në tamë në grumbull; kapaciteti dyfishohet sipas madhësisë aktuale, ndërsa leximi është O(n) i amortizuar; pas konsumimit të plotë, tamët që tejkalojnë 4 blloqe leximi lirohen; tamët e shkrimit kthehen menjëherë pas flush-it, ndërsa lidhjet pa aktivitet nuk zënë tamë në hapësirën e përdoruesit.

Ana e shkrimit grumbullohet në grupe sipas kuadrove. Kur një grup e tejkalon kapacitetin e segmentit të parë, hapet një segment i dytë, pa kopjuar më të gjithë segmentin e parë në një tamë më të madhe; flush-i, përmes `hio_buf::IoPair`, ia dorëzon të dy segmentet një `writev`-je të vetme; përgjigjet e pipeline-it zakonisht prodhojnë vetëm një thirrje sistemi.

Konfigurimi TLS mbahet nga rustls përmes `Arc`; ky është i vetmi kufi i ndarjes në këtë crate; pas krijimit të lidhjes, çdo bërthamë mban vetëm `Rc<TlsAcceptor>` dhe `Rc<BufPool>`.

Kërkesat e anulimit mund të bien në çdo bërthamë; `CancelHub` zgjedh kutinë hyrëse vetëm sipas pid-it, pa futur kyçje; bërthama objektive verifikon përmes krahasimit me kohë konstante një MAC prej 16 bajtësh ose një çelës të nxjerrë, dhe vetëm pasi kalon verifikimi, `AbortSource` i kësaj bërthame njofton seancën.

TLS direkt përdor `MSG_PEEK` për të hetuar vetëm një bajt, pa konsumuar radhën e pranimit; dorëzimi, autentikimi dhe kuadrot e replikimit ripërdorin të njëjtin `PgStream` dhe grupin e tamëve sipas bërthamës.
