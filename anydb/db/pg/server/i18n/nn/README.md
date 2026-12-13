# anydb_pg_server

Tilstandsmaskina for PostgreSQL 19-sesjonar i anydb: autentiseringsinnlogging, skiljing av SQL- og replikeringsprotokollar, fem typar timeoutar og parkering av inaktive samband.

## Kva problem løyser dette?

`pg/net` tek seg berre av sending og mottaking av byte samt TLS-handskjaking. Motoren eksponerer berre SQL- og replikeringsgrensesnitt, og mellom dei manglar det eit protokolltilstandsmaskinelag. Denne crate-en legg til dette laget: Han tolkar `StartupMessage` som ein innloggingsforespurnad, gjennomfører SCRAM-SHA-256-autentisering via leigetararuting, og dirigerer deretter følgjande meldingar etter syntaksen til anten `SqlSessionSpi` eller `ReplHandlerSpi`.

Sesjonen blir alltid verande på den `hio`-kjernen som tok imot sambandet. I køyretida finst det ingen lås mellom kjernar, atomære teljarar eller delt sesjonstilstand; inaktive samband held ikkje eingong på oppgåver eller timarar.

## Arkitektur

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadata om leigetarar, databasar og roller
      |
      +-- SqlSessionSpi      enkle spørringar, utvida spørjar, køyring og tilbakeføring
      +-- ReplHandlerSpi     replication=database-kommandoar og CopyBoth-strøymar
```

`Server<S, R, A>` har tre generiske SPI-ar: `S` køyrer SQL, `R` handterer replikering, og `A` tolkar innloggingsmetadata og verifiserer sambandskvotar. `SessionOpenSpi` opprettar dessutan instansar av `S` og `R` etter at autentiseringa er fullført.

`Server::stat()` returnerer `ServerStat` for denne kjernen, der `active()` er talet på registrerte sesjonar og `idle()` er talet på parkerte samband. Begge er teljarar av typen `Cell`, og administrasjonsenden på same reactor kan lese dei direkte.

## Elegant nedstenging

Når `stop` blir utløyst, avsluttar motoren oppgåva og `Server::run` gjer følgjande i rekkjefølgje:

1. Hentar kvart samband frå tabellen over inaktive samband, sender `FATAL 57P01` (`terminating connection due to administrator command`), stengjer sambandet og frigjer plassen;
2. ventar i `ServerCfg::shutdown_grace` (standard 30 sekund) på at aktive sesjonar skal gjere seg ferdige;
3. når timeouten går ut, kallar `CancelRegistry::abort_all` på alle sesjonar som framleis er registrerte, slik at utførarane tilbakefører transaksjonane;
4. når sesjonar ventar mellom to ramar, overvakar dei òg eit avbrotssignal. Nedstenging eller avbrot kan difor vekkje lesinga og få ho til å tilbakeføre først; sesjonar som framleis er blokkerte, blir avbrotne av oppgavehandtaket, slik at nedstenginga ikkje ventar uavgrensa.

## Bruk

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Konstruer éin gong per kjerne; CancelCfg er valfritt og blir brukt til CancelRequest mellom kjernar.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_tenant: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // Kallaren konfigurerer og binder listeneren med net-innstillingar; sjå examples og integrasjonstestane.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` gjer `Disabled` om til «ingen sertifikat, `SSLRequest` svarar med `N`», og utset avvisinga for `Require` til oppstartsfasen. Dermed kan klienten få `28000` i staden for at sambandet blir brote direkte.

## Oppstart og innlogging

`StartupMessage` støttar `user`, `database`, `options`, `tenant` og `replication=database`.

Hovudversjonen må vere 3; dersom sekundversjonen er høgare enn 3.2, blir han redusert til 3.2, og `NegotiateProtocolVersion` blir sendt først. Ukjende oppstartsparametrar som byrjar med `_pq_.` blir òg sende tilbake gjennom denne meldinga, slik at klienten kan avgjere kva protokollutvidingar som ikkje blei godtekne.

Leigetarkjelda blir tolka etter prioritet:

1. `<tenant>.domain` frå TLS SNI;
2. `options -c tenant=...` eller `-c anydb.tenant=...`;
3. eit sammensett rollenamn `<role>@<tenant>`;
4. standardleigetaren for einleigetar- eller innebygd drift.

`EngineAuthSpi` returnerer roller, databasar og timeoutgrenser isolerte etter leigetar, basert på `(tenant_id, name)`. Deretter verifiserer han `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` og returnerer `53300` dersom grensa blir overskriden.

Autentiseringa nyttar alltid SCRAM-SHA-256, og verifikasjonsdelen kjem frå `TenantRole.credential` til rolla. Dersom `rolvaliduntil` (`TenantRole.valid_until_us`) for rolla har gått ut, blir tilgangen òg avvist med `28P01`. Klienten kan ikkje skilje mellom feil passord og utgåtte legitimasjonar ut frå dette. Ved suksess blir `server_version=19.0`, `server_version_num=190000`, teiknkoding, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` og `is_superuser` sendt i den rekkjefølgja som er fastsett for PG 19, etterfølgde av `BackendKeyData` og den første `ReadyForQuery`.

`SessionIdentity` blir skrive éin gong under autentiseringa og blir delt mellom aktive og parkerte sesjonar som ein `Rc<SessionIdentity>`. Databasenamnet i han er eit reint namn og samsvarar med `pg_database.datname` i katalogen.

## Spørringsprotokoll

Einfalde spørringar blir delte opp etter semikolon på toppnivå. Delinga nyttar leksikaren frå `anydb_parser`, slik at semikolon innanfor anførselsteikn, dollarreferansar, kommentarar og eskalerte strengar ikkje blir delte opp ved feil. Dersom éi setning feilar, blir alle følgjande setningar stansa.

Utvida spørringar støttar `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` og `Sync`. Ved feil blir meldingane ignorerte fram til `Sync`; dersom `Execute` når `max_row`, blir `PortalSuspended` sendt tilbake.

`SET TRANSACTION SNAPSHOT '<id>'` returnerer `25001` utanfor ein transaksjonsblokk og blir i staden send til utføraren for å knyte til eit samla klustersnappshot innanfor ein transaksjon.

## Replikeringsskiljing

`replication=database`-tilkoplinga blir ikkje heilskapleg overlevert til replikeringslaget. Kvar enkel spørringsdel blir først vurdert for å sjå om han er ei replikeringskommando: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` og liknande går inn i `ReplHandlerSpi`, medan resten framleis er SQL. Samme tilkopling kan etter tur køyre `BEGIN`, `COPY ... TO STDOUT` og `START_REPLICATION`, og støttar `CreateSubscription` og tablesync i PG 19.

`START_REPLICATION`-straumen som blir returnert, blir kodet med `CopyBothResponse`, `CopyData`, `CopyDone` og `CommandComplete`, medan `StandbyStatusUpdate` frå abonnementsenden òg blir lese.

## Tidsavbrot

Alle dei fem GUC-ane blir rekna ut med `EffectiveTimeout::resolve(session, tenant, database, role)`, og kvart lag tek den minste ikkje-null-verdien. `0` tyder berre at laget ikkje har noka innstilling, og kan ikkje slå av øvre grensa i eit overordna lag; det finst ingen global hard øvre grense for køyretida.

| GUC | SQLSTATE | Nivå |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, tel berre tid medan det faktisk ventast på lås, og har prioritet når tidsavbrotet samefaller med statementet |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Både tidsavbrot, avbryting og fråkopling utløyser først `AbortToken`, før `abort_and_rollback()` blir kalla for å frigje pessimistiske lås og ikkje-festa transaksjonar.

Øvre grenser for leigetar, database og rolle blir skrivne til den uforandrelege `SessionIdentity` ved innlogging; etter kvar `SET` blir dei rekna ut på nytt ut frå desse grensene. Ein godkjend tilkopling må logge inn på nytt for å oppdage at metadatagrensene er senka i ettertid.

Økta eksponerer òg `anydb.on_conflict_defer_autoid` (standard `on`), som blir svart direkte med `SET`, `SHOW` og `RESET`.

## Inaktive tilkoplingar

Økta blir dehydrert når ho er i `ReadyForQuery('I')` og både lese- og skrivebuffertane er tomme:

- Socketen blir lagd inn i `anydb_net::IdleConnPool` saman med den kompakte `PgIdleSession`; denne strukturen har ein øvre grense på 112 byte, og godkjenningsinformasjonen blir delt via `Rc<SessionIdentity>` utan å kopiere identiteten;
- Lagde tilkoplingar held ikkje på oppdragsoppgåver, timarar eller aktiv avregistrering, men berre avbrytingskjelde og ein fastlång nøkkel i `IdleCancel`;
- `GucDelta` og `PrepTable` blir haldne med `Box` ved behov; under djupsøvn blir dei serialiserte til `DehydratedOverlay` og dekodarde ved gjenoppretting;
- Ei grovskanning blir køyrd éin gong i sekundet for `idle_session_timeout`. Ved treff blir tilkoplinga henta tilbake og `FATAL 57P05` send;
- Når tilkoplinga igjen blir lesbar, blir ho henta frå den inaktive samlinga, oppdragsmotoren blir opna på nytt, GUC og namngjevne førebudde statement blir gjenoppretta, og meldingane blir handsama vidare. Henting og lukking følgjer `StreamCfg` frå lyttaren og går ikkje lenger tilbake til standardinnstillingane.

Lokale socketar har inga lagringsveg, så `ServerCfg.idle_park` blir automatisk slått av for dei, og økta held seg aktiv.

## Avbryting

Aktive tilkoplingar lagar ein fastlång MAC for nøkkelen i `CancelRegistry`. Protokoll 3.0 nyttar ein 4-byte nøkkel, medan protokoll 3.2 nyttar ein utleidd 16-byte nøkkel; all kontroll utførast med konstant tid.

Inaktive tilkoplingar held ikkje på element i `CancelRegistry`, men berre eit lagringselement med avbrytingskjelde og fastlång nøkkel: Når ein `CancelRequest` kjem, blir nøkkelen utleidd på nytt og samanlikna ut frå `pid`, `conn_epoch` og protokollversjon. Avbrytinga blir send via `CancelHub` til kjernen tilkoplinga høyrer til, og vekkjer statementet som ventar; lagde tilkoplingar får `57014` ved neste skanning og blir lukka.

## Overføringstryggleik

- `Disabled`: Ingen sertifikat, `SSLRequest` svarar med `N`, og klartekst blir godteken.
- `Allow`: Same lyttar godtek både klartekst og TLS, og støttar både `0x16`-starten for direkte TLS i PG 17 og TLS-avlasting i kjernen.
- `Require`: Start med klartekst svarar med `28000`; `require_tls` for leigetarar svarar òg med `28000`.

SNI blir overført av overføringsintegrasjonen under `serve_conn`. Den noverande lyttaren i `pg/net` eksponerer ikkje SNI; produksjonsinngangen nyttar standardleigetar eller `options`/eit sammensett rolnamn for å fullføre ruting; i testar blir SNI overført direkte for å overskrive prioritetane.

## Testar

Integrasjonstestane nyttar ekte TCP- og TLS-tilkoplingar over loopback og implementerer simulerte oppdragsmotorar for tre SPI-ar:

- Start, parameterstøyt, `user@tenant`, `options`, SNI, SCRAM og `28P01`;
- Stans ved feil under fleire statement, fullstendige `ErrorResponse`-felt, utvida spørringsstatus `'E'` og gjenoppretting med `Sync`, `PortalSuspended`;
- Blanding av SQL og replikeringskommandoar på same tilkopling med `replication=database`;
- Dei fem tidsavbrotsgrensene, øvre grenser for leigetarar, omgåing av nullverdiar og lukking med FATAL;
- Både vegane for aktive og lagde `CancelRequest`, feilaktige nøklar, protokoll 3.0 og 3.2;
- Lagring/henting med `IdleTcpSet`, gjenoppretting av GUC og førebudde statement, serialisering av djupsøvnsida;
- TLS-oppgradering, direkte TLS og `Disabled`-svar med `N`.

Køyre:

```text
cargo nextest run -p anydb_pg_server
```
