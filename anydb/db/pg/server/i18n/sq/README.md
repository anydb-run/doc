# anydb_pg_server

Makina e gjendjeve të seancave PostgreSQL 19 në anydb: autentifikimi dhe hyrja, ndarja e protokolleve SQL dhe replikimi, pesë llojet e skadimit, pezullimi i lidhjeve të paktivuara.

## Çfarë problemi zgjidh

`pg/net` përgjigjet vetëm për dërgimin dhe marrjen e byte-ve si dhe për dorëzimin TLS; motori nxjerr vetëm ndërfaqet SQL dhe të replikimit, ndërmjet të dyjave mungon ende një shtresë e makinës së gjendjeve protokollare. Ky crate e plotëson këtë shtresë: ajo e analizon `StartupMessage`-in në kërkesë hyrjeje, e përfundon autentifikimin SCRAM-SHA-256 përmes rrugëzimit të organizatës dhe më pas i drejton paketat pasuese, sipas sintaksës, te `SqlSessionSpi` ose `ReplHandlerSpi`.

Seanca qëndron gjithmonë në atë bërthamë `hio` ku është pranuar lidhja. Gjatë ekzekutimit nuk ka kyçje ndërbërthamore, numërime atomike apo gjendje të përbashkëta seancash; lidhjet e paktivuara nuk ruajnë as detyra, as timerë.

## Arkitektura

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadatat e organizatës, bazës së të dhënave dhe rolit
      |
      +-- SqlSessionSpi      pyetje të thjeshta, pyetje të zgjeruara, ekzekutim dhe kthim prapa
      +-- ReplHandlerSpi     komandat replication=database dhe rrjedhat CopyBoth
```

`Server<S, R, A>` ka tre lloje të përgjithshëm SPI: `S` ekzekuton SQL, `R` trajton replikimin, `A` zbërthen metadatat e hyrjes dhe kontrollon kuotën e lidhjeve. Për më tepër, `SessionOpenSpi` krijon instancat e `S` dhe `R` pasi autentifikimi të ketë përfunduar me sukses.

`Server::stat()` kthen `ServerStat` për këtë bërthamë; `active()` tregon numrin e seancave të regjistruara, ndërsa `idle()` numrin e lidhjeve të pezulluara; të dyja janë numërime `Cell` dhe ana e administrimit në të njëjtën reactor mund t'i lexojë drejtpërdrejt.

## Mbyllja e rrjedhshme

Pasi të goditet `stop`, detyra e pranimit del dhe `Server::run` vepron me radhë:

1. Merr çdo lidhje nga tabela e lidhjeve të paktivuara, dërgon `FATAL 57P01` (`terminating connection due to administrator command`) dhe më pas e mbyll dhe e çliron slotin;
2. Prit për `ServerCfg::shutdown_grace` (30 sekonda si parazgjedhje) që seancat aktive të përfundojnë;
3. Pas skadimit të afatit, thërret `CancelRegistry::abort_all` për seancat që janë ende të regjistruara, në mënyrë që ekzekutuesi të kthehet prapa;
4. Seancat, kur presin ndërmjet dy kuadrove, monitorojnë gjithashtu sinjalin e ndërprerjes; prandaj mbyllja ose anulimi mund t'i zgjojë ato gjatë leximit dhe t'i bëjë të kthehen prapa fillimisht. Seancat që mbeten ende të bllokuara anulohen më pas nga doreza e detyrës, duke siguruar që mbyllja të mos presë pafundësisht.

## Përdorimi

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Krijohet një herë për çdo bërthamë; CancelCfg është opsionale dhe përdoret për CancelRequest ndërbërthamore.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_org: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // `listener`-i lidhet nga thirrësi me konfigurimin e net; shih examples dhe testet e integruara.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` e kthen `Disabled` në "pa certifikatë, `SSLRequest` përgjigjet me `N`" dhe refuzimin e `Require` e shtyn deri në fazën e paketës së nisjes, duke mundësuar t'i kthehet klientit `28000` në vend që lidhja të ndërpritet menjëherë.

## Nisja dhe hyrja

`StartupMessage` mbështet `user`, `database`, `options`, `org` dhe `replication=database`.

Versioni kryesor duhet të jetë 3; nëse versioni dytësor është më i lartë se 3.2, bie në 3.2 dhe fillimisht dërgon `NegotiateProtocolVersion`. Parametrat e panjohur të nisjes që fillojnë me `_pq_.` raportohen gjithashtu përmes këtij mesazhi, në mënyrë që klienti të përcaktojë cilat zgjerime protokollit nuk janë pranuar.

Burimi i organizatës përcaktohet sipas kësaj përparësie:

1. `<org>.domain` nga SNI-ja TLS;
2. `options -c org=...` ose `-c anydb.org=...`;
3. emri i ndërthurur i rolit `<role>@<org>`;
4. organizata parazgjedhëse e konfigurimit për një organizatë të vetme ose për instalim të ngulitur.

`EngineAuthSpi` kthen rolet, bazat e të dhënave dhe kufijtë e kohës së pritjes, të izoluar sipas organizatës, me çiftin `(org_id, name)`; më pas kontrollon `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)` dhe, në tekalim, kthen `53300`.

Autentifikimi përdor gjithmonë SCRAM-SHA-256; verifieri merret nga `OrgRole.credential` i rolit. Nëse `rolvaliduntil` i rolit (`OrgRole.valid_until_us`) ka skaduar, lidhja refuzohet gjithashtu me `28P01`; klienti nuk mund të dallojë nëse problemi është fjala e kalimit e gabuar apo skadimi i kredencialeve. Pas suksesit, sipas rendit të PG 19, dërgohen `server_version=19.0`, `server_version_num=190000`, kodimi, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` dhe `is_superuser`; më pas dërgohen `BackendKeyData` dhe `ReadyForQuery`-i i parë.

`SessionIdentity` shkruhet një herë gjatë autentifikimit dhe ndahet përmes `Rc<SessionIdentity>` ndërmjet seancave aktive dhe atyre të pezulluara; emri i bazës së të dhënave brenda tij është emri i thjeshtë dhe përputhet me `pg_database.datname` në katalog.

## Protokolli i pyetjeve

Pyetjet e thjeshta ndahen sipas pikëkomesave në nivelin më të lartë, duke përdorur leksikuesin e `anydb_parser`; prandaj pikëkomesat brenda thonëzave, referencave me dollarë, komenteve ose vargjeve të arratisura nuk ndahen gabimisht. Gabimi i një pjese të vetme ndalon ekzekutimin e pjesëve të mbetura.

Pyetjet e zgjeruara mbështesin `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` dhe `Sync`. Pas një gabimi, paketat shpërfillen deri në `Sync`; kur `Execute` arrin `max_row`, kthehet `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` kthen `25001` jashtë bllokut të transaksionit; brenda transaksionit i kalohet ekzekutuesit për ta lidhur me snapshot-in e të gjithë klasterit.

## Ndarja e replikimit

Lidhja `replication=database` nuk i dorëzohet e gjithë shtresës së replikimit. Çdo fragment i thjeshtë pyetjeje kontrollohet fillimisht nëse është komandë replikimi: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` etj. kalojnë në `ReplHandlerSpi`, ndërsa të tjerat mbeten SQL. E njëjta lidhje mund të ekzekutojë radhazi `BEGIN`, `COPY ... TO STDOUT` dhe `START_REPLICATION`, duke përshtatur `CreateSubscription` dhe tablesync-in e PG 19.

Rrjedha e kthyer nga `START_REPLICATION` kodohet sipas `CopyBothResponse`, `CopyData`, `CopyDone` dhe `CommandComplete`, ndërsa lexon njëkohësisht `StandbyStatusUpdate`-in e dërguar nga ana e abonimit.

## Kohëkufi

Të pesë GUC-et llogariten nga `EffectiveTimeout::resolve(session, org, database, role)`, duke marrë vlerën më të vogël jozero në çdo shtresë. `0` tregon vetëm se ajo shtresë nuk ka vlerë të cakuar dhe nuk mund ta çaktivizojë kufirin e shtresës së sipërme; nuk ekziston një kufi i fortë global gjatë kohës së ekzekutimit.

| GUC | SQLSTATE | Niveli |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, matet vetëm gjatë pritjes reale për kyçje; kur skadon njëkohësisht me deklaraten, ka përparësi |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Kohëkufi, anulim dhe ndarje aktivizojnë fillimisht `AbortToken`, pastaj thërrasin `abort_and_rollback()` për të çliruar kyçjet pesimiste dhe transaksionet e papërfunduara.

Kufijtë e organizatës, bazës së të dhënave dhe rolit shkruhen gjatë hyrjes në `SessionIdentity` të pandryshueshëm; pas çdo `SET`, vlerat llogariten sërish sipas këtyre kufijve. Për të perceptuar uljet e mëvonshme të kufijve të metadatave, një lidhje e autentifikuar duhet të hyjë sërish.

Seanca ekspozon gjithashtu `anydb.on_conflict_defer_autoid` (parazgjedhja `on`), të cilën `SET`, `SHOW` dhe `RESET` e përgjigjen drejtpërdrejt.

## Lidhjet inaktive

Seanca dehidratohet kur është në `ReadyForQuery('I')` dhe tamponët e leximit/shkrimit janë bosh:

- Socket-i dhe `PgIdleSession`-i kompakt parkohen së bashku në `anydb_net::IdleConnPool`; kjo strukturë ka kufi 112 bajta, informacioni i autentifikimit ndahet me `Rc<SessionIdentity>` dhe identiteti nuk kopjohet;
- Lidhjet e parkuara nuk ruajnë detyra të ekzekutuesit, timerë ose regjistrime anulimi aktiv; ruajnë vetëm burimin e anulimit dhe çelësin me gjatësi fikse në `IdleCancel`;
- `GucDelta` dhe `PrepTable` mbahen sipas nevojës me `Box`; gjatë gjumit të thellë serializohen në `DehydratedOverlay` dhe dekodohen përsëri gjatë rikuperimit;
- Një skanim i thjeshtë një herë në sekondë ekzekuton `idle_session_timeout`; kur goditet, lidhja rikthehet dhe dërgohet `FATAL 57P05`;
- Kur lidhja bëhet sërish e lexueshme, merret nga grupi i lidhjeve inaktive, hapet përsëri ekzekutuesi, rikuperohen GUC-të dhe deklaratat e parapërgatitura me emër, pastaj vazhdohet me përpunimin e mesazheve. Rrugët e rikuperimit dhe të mbylljes përdorin `StreamCfg` të dëgjuesit dhe nuk kthehen te konfigurimi parazgjedhor.

Socket-i lokal nuk ka rrugë parkimi, prandaj `ServerCfg.idle_park` çaktivizohet automatikisht për të, dhe seanca mbetet aktive.

## Anulimi

Lidhjet aktive ruajnë në `CancelRegistry` një MAC me gjatësi fikse të çelësit. Protokollit 3.0 i përdoret një çelës 4 bajta, ndërsa protokollit 3.2 i përdoret një çelës 16 bajta i nxjerrë prej tij; verifikimi kryhet gjithmonë në kohë konstante.

Lidhjet inaktive nuk ruajnë hyrje në `CancelRegistry`, por vetëm një hyrje parkimi që përmban burimin e anulimit dhe çelësin me gjatësi fikse: kur mbërrin `CancelRequest`, çelësi ripërllogaritet sipas `pid`, `conn_epoch` dhe versionit të protokollit, pastaj krahasohet. Anulimi dërgohet përmes `CancelHub` te bërthama ku i përket lidhja, duke zgjuar deklaraten në pritje; lidhjet e parkuara marrin `57014` gjatë skanimit të radhës dhe mbyllen.

## Siguria e transmetimit

- `Disabled`: pa certifikata, `SSLRequest` kthen `N`, pranon tekst të paencruar.
- `Allow`: i njëjti dëgjues pranon njëkohësisht tekst të paencruar dhe TLS, duke mbështetur fillimin me `0x16` të TLS-së së drejtpërdrejtë të PG 17 dhe shkarkimin e TLS nga bërthama.
- `Require`: nisja pa kriptim kthen `28000`; `require_tls` i organizatës gjithashtu kthen `28000`.

SNI-ja kalohet nga pjesa integruante e transportit gjatë `serve_conn`. Listener-i aktual i `pg/net` nuk e nxjerr SNI-në; hyrjet në prodhim përdorin organizatën parazgjedhëse ose `options`/emrin e ndërthurur të rolit për rrugëzimin; gjatë testimit, SNI-ja kalohet drejtpërdrejt për të zëvendësuar përparësitë.

## Testet

Testet e integruara përdorin lidhje reale TCP dhe TLS loopback, dhe implementojnë ekzekutues simulues për tri SPI-të:

- Nisja, vlerat e papritura të parametrave, `user@org`, `options`, SNI-ja, SCRAM dhe `28P01`;
- Ndalja e deklaratave të shumta në gabim, fushat e plota të `ErrorResponse`, gjendja e pyetjes së zgjeruar `'E'` dhe rikuperimi me `Sync`, `PortalSuspended`;
- Përzierje SQL-esh dhe komandash replikimi në të njëjtën lidhje me `replication=database`;
- pesë kohët e pritjes, kufijtë e organizatës dhe anashkalimi i vlerës zero, mbyllja me FATAL;
- Dy rrugët e `CancelRequest`, ajo aktive dhe ajo e parkuar, çelës i pasaktë, 3.0 dhe 3.2;
- Parkimi/rikuperimi i `IdleTcpSet`, rikuperimi i GUC-ve dhe i deklaratave të parapërgatitura, serializimi i faqes së gjumit të thellë;
- Përditësimi TLS, TLS-ja e drejtpërdrejtë dhe kthimi i `Disabled` me `N`.

Ekzekuto:

```text
cargo nextest run -p anydb_pg_server
```
