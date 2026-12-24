# anydb_pg_net

Shtresa e qasjes në rrjet për anydb: çdo bërthamë pune hio monitoron pavarësisht socketet TCP dhe të domenit Unix, përfundon negociimin e nisjes së PostgreSQL dhe përditësimin TLS, dhe ofron rrjedha të kornizuara të ripërdorshme, rrugëtim anulimi ndër-bërthamë dhe aftësi mbylljeje të butë.

Ekzekutues një-bërthamë i bazuar në [hio](https://atomgit.com/net3/hio); rruga e nxehtë nuk ndan asnjë gjendje midis fijeve. Mbyllja nxitet nga dëgjimi i sinjaleve dhe nga transmetimi i mbylljes me zero-buffer—pa nevojë për rrëfime periodike.

## Karakteristikat

- Çdo bërthamë dëgjon të njëjtën adresë TCP përmes `bind_reused`; bërthama i shpërndan lidhjet në radhat e secilës bërthamë. I njëjti ndërfaqe mbështet gjithashtu sockete lokale të formës `/tmp/.s.PGSQL.<port>`.
- Paketa e nisjes pranon çdo nënversion të versionit kryesor 3; nënversionet më të larta se 3.2 i kalojnë përpunimit të kthimit te serveri, i cili do të dërgojë `NegotiateProtocolVersion`. Shtresa e transmetimit nuk i refuzon paraprakisht.
- `SSLRequest` përditësohet në vend te [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); lidhjet ndajnë rezervuarin e tamponëve `NetCore::shared_pool()` të bërthamave.
- Kur bajti i parë është `0x16`, bëhet fjalë për TLS të drejtpërdrejtë (`sslnegotiation=direct`): fillimisht bëhet një shikim paraprak (peek), duke i lënë këta bajte në radhën e pranimit të bërthamës; shtresa TLS i lexon drejtpërdrejt ClientHello, pa nevojë për të bashkuar para-shenja ose për të pritur `SSLRequest`.
- Pas aktivizimit të veçorisë `tls` të `hio`, trafiku kalon përmes kTLS: sapo përfundon dorëzimi, çelësi i trafikut i dorëzohet bërthamës dhe gjendja TLS e nivelit të përdoruesit nulizohet; `-EIO` që raporton bërthama në kufijtë e regjistrave (`close_notify` nga pala tjetër) normalizohet në një EOF të pastër.
- `NetCfg::tls_mode` ofron `Disabled`, `Allow` dhe `Require`: kur certifikata nuk është konfiguruar, `Allow` ulet në `Disabled`, duke mundësuar nisjen pa certifikata; për `StartupMessage` me tekst të thjeshtë, `Require` kthen SQLSTATE `28000`.
- Certifikatat TLS zëvendësohen në kohë reale sipas bërthamës përmes `TlsAcceptorSlot`; SIGHUP nxit rileximin e skedarëve, ndërsa dorëzimet në proces vazhdojnë të përdorin certifikatën e vjetër.
- `PgStream` huazon një bllok 4 KiB nga rezervuari i tamponëve vetëm gjatë leximit të parë; kornizat e zakonshme nuk kopjohen. Kur është i pashfrytëzuar, nuk mban asnjë tampon leximi ose shkrimi; pritja e pashfrytëzimit mbështillet vetëm rreth `AsyncReadable::readable()`, dhe skadimi i kohës nuk e anullon `io.read` në proces.
- Si lidhjet me tekst të thjeshtë, ashtu edhe ato me kTLS mund të thahen nëpërmjet `into_idle` në `IdleState` dhe të parkohen në `hio::idle::IdleTcpSet`; `from_idle` rifillon leximet e mëvonshme dhe, nëse ka ende bajte në tampon, kthen `WouldBlock`. Leximi i parë me tekst të thjeshtë kalon përmes `recv_managed()`.
- `CancelHub` i rrugëton `CancelReq` drejt bërthamës së seancës përmes `pid % core_cnt`; `CancelRegistry` ruan vetëm një MAC 16-bajtësh me çelës, ndërsa `derive_cancel_secret` e nxjerr çelësin pa ruajtur gjendje nga `pid`, numri i rendit i lidhjes dhe versioni i protokollit.
- `Shutdown` zgjohet nga `watch_shutdown_with` dhe transmetimi i mbylljes i `hio::chan`; `wait()` nuk përdor interval rrëfimesh.
- Klienti bashkon logjikën e lidhjes për `connect_tcp` (Happy Eyeballs v2) dhe `connect_uds`; `PgReplClient` ofron lidhje replikimi dalëse.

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
    // Kur nuk ka të dhëna për t'u lexuar, shkruajini menjëherë për të shmangur vonesën e konfirmimit.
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

Për një ekzekutues me shumë bërthama, përdorni `#[hio::main(core_cnt = 2, mode = "each")]`; çdo bërthamë ekzekuton të njëjtën logjikë lidhjeje për të ndarë adresën. Për një shembull të plotë, shihni `examples/echo.rs`.

## API

### Dëgjimi

- `Listener::bind_tcp`: lidh TCP përmes `bind_reused`; disa bërthama mund të lidhen me të njëjtën adresë.
- `Listener::bind_uds`: lidh socketin e domenit Unix; `uds_path(port)` gjeneron rrugën parazgjedhëse të PostgreSQL.
- `Listener::accept`: pranon një lidhje dhe përfundon negociimin e `SSLRequest`/TLS sipas nevojës, duke kthyer `Incoming::Conn` ose `Incoming::Cancel`.
- `Listener::serve`: përpunon seancat me radhë; seancat paralele shpërndahen të gjitha te `anydb_net::CoreServer`.
- `NetCfg`: konfiguron kanalin e kornizave, TLS, `TlsMode`, rrugëtimin e anulimit, vonesën e nisjes dhe `TCP_NODELAY` (aktivizuar parazgjedhur); `tcp_defer_accept`, `keep_alive` dhe `tcp_user_timeout` i përgjigjen përkatësisht `TCP_DEFER_ACCEPT`, `TCP_KEEP*` dhe `TCP_USER_TIMEOUT`, dhe të gjitha janë çaktivizuar parazgjedhur—nëse backend-i nuk mbështet ndonjë opsion, regjistrohet vetëm një log debogimi pa ndërprerë pranimin e lidhjeve; `effective_tls_mode` raporton politikën që zbatohet në të vërtetë.
- Monitoruesi nuk vendos `SO_RCVBUF`/`SO_SNDBUF`; tamponët e pranimit dhe të dërgimit i lihen përshtatjes automatike të bërthamës.

### Sesione

- `Conn::read_startup`: lexon paketën e nisjes.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O me korniza me lloj.
- `PgStream::buffered_in`: numri i bajteve të kërkesave të tamponuara, por që ende nuk janë përpunuar.
- `PgStream::pending_out`: numri i bajteve të përgjigjeve që presin të shkarkohen.
- `Conn::into_idle` / `Conn::from_idle`: nxjerrin dhe rifillojnë gjendjen e lidhjeve të pashfrytëzuara; kur ka ende të dhëna të mbetura në tamponin e dërgimit ose të pranimit, `PgStream::into_idle` kthen `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: tekst i thjeshtë, i përzier dhe TLS i detyrueshëm; `Require` refuzon nisjen me tekst të thjeshtë dhe e përkthen në `28000`.
- `TlsSource::pem` / `der`: burimi i certifikatës, duke mbështetur skedarë PEM ose DER të gjeneruar gjatë ekzekutimit.
- `TlsAcceptorSlot::new` / `with_pool`: krijon një pranojës TLS për këtë bërthamë, duke përdorur një grup të përbashkët tamashesh.
- `TlsAcceptorSlot::reload` / `install`: rimbarkon ose zëvendëson certifikatën.
- `TlsAcceptorSlot::arm_reload`: kryen automatikisht një zëvendësim të nxehtë kur merr SIGHUP.

### Anulimi dhe mbyllja

- `CancelReq`: një POD me madhësi të fiksuar, që përmban pid-in, gjatësinë e çelësit dhe një tamash 256-bajtesh për çelësin; `new` verifikon se gjatësia është nga 4 deri në 256 bajte, ndërsa `secret_slice` kthen prefiksin e vlefshëm.
- `CancelHub::new`: krijon një kuti hyrëse pa kyçje për çdo bërthamë.
- `CancelHub::pid_for` / `owner_of` / `route`: ndajnë, lokalizojnë dhe rrugëzojnë një `CancelReq` të plotë sipas pid-it; `route_u32` është i përputhshëm me thirrjet e vjetra me çelës zero.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: regjistrojnë seancën në bërthamën aktuale, duke përdorur verifikim me kohë konstante; hyrjet ruajnë vetëm një MAC 16-bajtesh; `register_u32` është i përputhshëm me thirrjet e vjetra.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: nxjerrin pa ruajtur gjendje një `CancelKey` nga `pid`, `conn_epoch` dhe versioni i protokollit; seancat inerte nuk kanë nevojë të ruajnë çelësin.
- `is_ktls_close_notify`: zbulon `EIO` në kufijtë e regjistrimeve kTLS.
- `serve_cancel`: përpunon kërkesat e anulimit në bërthamën ku ndodhet seanca; dështimi i verifikimit nuk nxjerr `AbortToken`.
- `Shutdown`: kopjon kyçjen e përbashkët SIGINT/SIGTERM dhe transmetimin e mbylljes; `wait` bllokon në mënyrë të orientuar nga ngjarjet, ndërsa `trigger` e aktivizon manualisht.

### Klienti

- `connect_tcp`: Happy Eyeballs v2; së pari zgjidh emrin e hostit për të mbështetur dy shtresë, pastaj ngrit lidhjet në mënyrë të ndërthurur.
- `connect_uds`: lidhet me një soket lokal.
- `dial`: zgjedh në mënyrë të barabartë bazuar në `Endpoint`.
- `ReplCfg`, `PgReplClient`: nisën me `replication=database`, përdorin autentikimin SCRAM-SHA-256 dhe mund të përdorin TLS në hapësirën e përdoruesit (pa nxjerrjen e çelësave); `start_replication` dërgon `START_REPLICATION` dhe konsumon deri në `CopyBothResponse`, pastaj shkëmbejnë `XLogData`, `PrimaryKeepalive` dhe `StandbyStatusUpdate`; `stream_mut` lejon që komandat e tjera të replikimit të përdorin të njëjtin kanal kuadri.

## Pika të veçanta të dizajnit

Tamashet e leximit merren me qira nga `BufPool`: blloku i parë është i fiksuar në 4 KiB; nëse kuadri mbërrin brenda një ose dy leximesh, ai huazohet drejtpërdrejt, pa nevojë për kopjim kuadër pas kuadri. Kuadrot që e tejkalojnë kufirin prej 64 KiB të grupit kalojnë në tamashë të heap-it, me kapacitet që dyfishohet sipas madhësisë aktuale; kompleksiteti amortizuar i leximit është O(n). Pasi konsumohen plotësisht, tamashet me më shumë se 4 blloqe leximi çlirohen. Tamashet e shkrimit kthehen menjëherë pas përditësimit dhe lidhjet inerte nuk mbajnë asnjë tamash në hapësirën e përdoruesit.

Shkrimet përpunohen në grupe sipas kuadrove. Kur një grup e tejkalon kapacitetin e pjesës së parë, hapet një pjesë e dytë, në vend që e gjithë pjesa e parë të kopjohet në një tamash më të madh; përditësimi i dorëzon të dyja pjesët, përmes `hio_buf::IoPair`, te një `writev` i vetëm, prandaj përgjigjet e pipeline-izuar zakonisht kërkojnë vetëm një thirrje sistemi.

Konfigurimi TLS mbahet nga rustls nëpërmjet `Arc`—kjo është e vetmja kufi i përbashkët në këtë crate; pasi të krijohet lidhja, çdo bërthamë mban vetëm `Rc<TlsAcceptor>` dhe `Rc<BufPool>`.

Kërkesat e anulimit mund të bien në cilëndo bërthamë; `CancelHub` zgjedh kutinë hyrëse vetëm duke u bazuar në pid, pa futur asnjë kyçje. Bërthama synim verifikon MAC-un 16-bajtesh ose çelësin e nxjerrë me krahasim me kohë konstante dhe vetëm pas verifikimit të suksesshëm, `AbortSource` i bërthamës e informon seancën.

TLS-ja e drejtpërdrejtë përdor `MSG_PEEK` për të kontrolluar një bajt të vetëm pa konsumuar radhën e pranimitt; dorëzimi, autentikimi dhe kuadrot e replikimit përdorin të njëjtin `PgStream` dhe grupin e tamashave për bërthamë.
