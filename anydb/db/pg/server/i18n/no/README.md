# anydb_pg_server

anydbs PostgreSQL 19-sesjonstilstandsmaskin: godkjenningsinnlogging, skille mellom SQL- og replikeringsprotokoller, fem typer tidsavbrudd, parkering av inaktive forbindelser.

## Hvilke problemer løses

`pg/net` håndterer bare sending og mottak av bytes samt TLS-håndtrykk. Motoren eksponerer bare SQL- og replikeringsgrensesnitt, og mellom dem mangler det et protokolltilstandslag. Denne crate-en fyller inn dette laget: Den analyserer `StartupMessage` til en innloggingsforespørsel, gjennomfører SCRAM-SHA-256-godkjenning via tenant-routing, og dirigerer etterfølgende meldinger til enten `SqlSessionSpi` eller `ReplHandlerSpi` basert på syntaksen.

Sesjonen holdes alltid på den `hio`-kjernen som tok imot forbindelsen. I kjøretilstand finnes det ingen lås mellom kjerner, atomære tellere eller delt sesjonstilstand; inaktive forbindelser beholder ikke engang oppgaver eller timer.

## Arkitektur

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadata for tenant, database og rolle
      |
      +-- SqlSessionSpi      enkle spørringer, utvidede spørringer, kjøring og tilbakestilling
      +-- ReplHandlerSpi     kommandoer med replication=database og CopyBoth-strømmer
```

`Server<S, R, A>` har tre generiske SPI-typer: `S` utfører SQL, `R` håndterer replikering, og `A` analyserer innloggingsmetadata og kontrollerer tilkoblingskvoter. `SessionOpenSpi` oppretter i tillegg instanser av `S` og `R` etter at godkjenningen er fullført.

`Server::stat()` returnerer `ServerStat` for denne kjernen, der `active()` er antallet registrerte sesjoner og `idle()` er antallet parkerte forbindelser; begge er tellere av typen `Cell`, og administrasjonsdelen på samme reactor kan lese dem direkte.

## Elegant nedstenging

Når `stop` utløses, avslutter mottaksoppgaven, og `Server::run` gjør følgende i rekkefølge:

1. Hent hver forbindelse fra inaktivitetslisten, send `FATAL 57P01` (`terminating connection due to administrator command`), lukk deretter forbindelsen og frigjør plassen;
2. vent opp til `ServerCfg::shutdown_grace` (standard 30 sekunder) mens aktive sesjoner fullfører arbeidet;
3. ved tidsavbrudd kalles `CancelRegistry::abort_all` for de sesjonene som fortsatt er registrert, slik at utførerne tilbakestiller transaksjonene;
4. En økt som venter mellom to rammer overvåker også et avbrytelsestoken, slik at nedstengning eller avbrytelse kan vekke leseren og rulle tilbake først; økter som fortsatt er blokkert avbrytes deretter via oppgavehåndtaket, slik at nedstengning ikke venter ubegrenset.

## Bruk

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Konstrueres én gang per kjerne; CancelCfg er valgfritt og brukes til CancelRequest på tvers av kjerner.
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
  // listener bindes av kalleren med net-konfigurasjon; se examples og integrasjonstestene.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` endrer `Disabled` til «ingen sertifikat, `SSLRequest` svarer `N`», og utsetter avvisning av `Require` til oppstartsfasen, slik at klienten kan få `28000` i stedet for at forbindelsen brytes direkte.

## Oppstart og innlogging

`StartupMessage` støtter `user`, `database`, `options`, `tenant` og `replication=database`.

Hovedversjonen må være 3; hvis underversjonen er høyere enn 3.2, faller den tilbake til 3.2, og `NegotiateProtocolVersion` sendes først. Ukjente oppstartsparametere som begynner med `_pq_.` rapporteres også via denne meldingen, slik at klienten kan avgjøre hvilke protokollutvidelser som ikke ble akseptert.

Leietakerkilden analyseres i prioriteringsrekkefølge:

1. TLS SNI sin `<tenant>.domain`;
2. `options -c tenant=...` eller `-c anydb.tenant=...`;
3. Samansatt rollenavn `<role>@<tenant>`;
4. Standard-leietaker for konfigurasjoner med én leietaker eller innebygd drift.

`EngineAuthSpi` returnerer leietakerisolerte roller, databaser og maksimum tidsfrister ut fra `(tenant_id, name)`; deretter kontrolleres `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)`, og ved overskridelse returneres `53300`.

Autentisering bruker alltid SCRAM-SHA-256, og verifikasjonsdelen hentes fra rollens `TenantRole.credential`. Dersom rollens `rolvaliduntil` (`TenantRole.valid_until_us`) har gått ut, avvises forbindelsen også med `28P01`, og klienten kan ikke skille mellom feil passord og utgåtte legitimasjoner. Ved suksess sendes `server_version=19.0`, `server_version_num=190000`, koding, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` og `is_superuser` i PG 19-rekkefølge, deretter `BackendKeyData` og den første `ReadyForQuery`.

`SessionIdentity` skrives én gang under autentisering og deles mellom aktive og parkerte økter som `Rc<SessionIdentity>`; databasenavnet er et rent navn og samsvarer med `pg_database.datname` i katalogen.

## Forespørselsprotokoll

Enkle forespørsler deles opp etter semikolon på øverste nivå. Oppdelingen bruker tokenisereren i `anydb_parser`, slik at semikolon i sitater, dollarreferanser, kommentarer og eskapede strenger ikke feilaktig deles. Dersom én setning feiler, stanses alle etterfølgende setninger.

Utvidede forespørsler støtter `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` og `Sync`. Ved feil ignoreres meldinger inntil `Sync`; når `Execute` når `max_row`, returneres `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` returnerer `25001` utenfor en transaksjonsblokk, mens den inne i en transaksjon overlates til eksekutoren for å knytte til et klusteromfattende øyeblikksbilde.

## Replikering og trafikkfordeling

Tilkobling med `replication=database` overføres ikke i sin helhet til replikeringslaget. Hvert enkeltstående spørringsfragment vurderes først for om det er en replikeringskommando: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` osv. sendes til `ReplHandlerSpi`, mens resten fortsatt behandles som SQL. Samme tilkobling kan på etterfølgende tidspunkter utføre `BEGIN`, `COPY ... TO STDOUT` og `START_REPLICATION`, og understøtter `CreateSubscription` og tablesync i PG 19.

Strømmen som returneres fra `START_REPLICATION` kodes som `CopyBothResponse`, `CopyData`, `CopyDone` og `CommandComplete`, samtidig som `StandbyStatusUpdate` fra abonnementsenden leses.

## Timeout

Alle de fem GUC-ene beregnes av `EffectiveTimeout::resolve(session, tenant, database, role)`, der hvert lag tar den minste verdien som ikke er null. `0` betyr bare at dette laget ikke har en innstilling, og kan ikke deaktivere øvre grense i et overordnet lag; det finnes ingen global hard kjøringsgrense.

| GUC | SQLSTATE | Nivå |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, teller bare mens det faktisk ventes på lås, og har prioritet når den og statement utløper samtidig |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Timeout, avbrytelse og frakobling utløser alle først `AbortToken`, før `abort_and_rollback()` kalles for å frigjøre pessimistiske låser og uinnleverte transaksjoner.

Øvre grenser for leietaker, database og rolle skrives ved innlogging til den uforandrete `SessionIdentity`; etter hver `SET` beregnes verdiene på nytt ut fra disse grensene. En autentisert tilkobling må logge inn på nytt for å få kjennskap til senere nedjusteringer av metadatagrensene.

Økten eksponerer også `anydb.on_conflict_defer_autoid` (standard `on`), som besvares direkte av `SET`, `SHOW` og `RESET`.

## Inaktive tilkoblinger

Økten dehydreres når den er i `ReadyForQuery('I')` og både lese- og skrivebuffertene er tomme:

- Sokkelen og den kompakte `PgIdleSession` parkeres i `anydb_net::IdleConnPool`; denne strukturen har en øvre grense på 112 byte, og autentiseringsinformasjonen deles via `Rc<SessionIdentity>` uten kopiering av identiteten;
- En parkert tilkobling beholder ikke oppgaver fra eksekvereren, timer eller aktive avbrytelsesregistreringer, men beholder bare avbrytelseskilden og en nøkkel med fast lengde i `IdleCancel`;
- `GucDelta` og `PrepTable` holdes ved behov med `Box`; under dyp dvale serialiseres de til `DehydratedOverlay` og dekoderes ved gjenoppretting;
- Én gang per sekund utføres en grov skanning som kontrollerer `idle_session_timeout`; ved treff hentes tilkoblingen tilbake og sender `FATAL 57P05`;
- Når tilkoblingen igjen blir lesbar, hentes den fra samlingen av inaktive tilkoblinger, eksekvereren åpnes på nytt, GUC-er og navngitte preparerte setninger gjenopprettes, og meldingene behandles videre. Gjenopphenting og lukking bruker fortsatt `StreamCfg` fra lytteren og går ikke tilbake til standardkonfigurasjonen.

Lokale sokler har ingen parkeringssti, og derfor deaktiveres `ServerCfg.idle_park` automatisk for dem, slik at økten forblir aktiv.

## Avbrytelse

Aktive tilkoblinger lagrer en MAC med fast lengde for nøkkelen i `CancelRegistry`. Protokoll 3.0 bruker en nøkkel på 4 byte, mens protokoll 3.2 bruker en utledet nøkkel på 16 byte; all kontroll utføres i konstant tid.

Inaktive tilkoblinger beholder ikke en post i `CancelRegistry`, men bare en parkeringspost som inneholder avbrytelseskilden og en nøkkel med fast lengde: Når en `CancelRequest` ankommer, utledes nøkkelen på nytt og sammenlignes ut fra `pid`, `conn_epoch` og protokollversjon. Avbrytelsen leveres via `CancelHub` til kjernen som tilkoblingen tilhører, og vekker den ventende setningen; en parkert tilkobling mottar `57014` ved neste skanning og lukkes.

## Overføringssikkerhet

- `Disabled`: Ingen sertifikat, `SSLRequest` svarer med `N`, og klartekst tillates.
- `Allow`: Samme lytter tillater både klartekst og TLS, og støtter både PG 17s direkte TLS-start med `0x16` og TLS-avlastning i kjernen.
- `Require`: Oppstart med klartekst returnerer `28000`; leietakerens `require_tls` returnerer også `28000`.

SNI overføres av transportintegrasjonen under `serve_conn`. Den nåværende lytteren i `pg/net` eksponerer ikke SNI; produksjonsinngangen bruker standardleietaker eller `options`/et sammensatt rollenavn for å fullføre ruting; i tester overskrives prioriteten ved å overføre SNI direkte.

## Tester

Integrasjonstestene bruker ekte loopback-TCP- og TLS-tilkoblinger og implementerer simulerte eksekverere for tre SPI-er:

- Oppstart, plutselige parameterendringer, `user@tenant`, `options`, SNI, SCRAM og `28P01`;
- Flersetting stopper ved feil, komplette felt i `ErrorResponse`, utvidet spørringsstatus `'E'` og gjenoppretting med `Sync`, samt `PortalSuspended`;
- Blanding av SQL og replikeringskommandoer på samme tilkobling med `replication=database`;
- De fem timeoutene, leietakerens øvre grenser og omgåelse av nullverdier, samt lukking med FATAL;
- Både stiene for aktive og parkerte `CancelRequest`, feilaktige nøkler, samt protokoll 3.0 og 3.2;
- Parkering og gjenopphenting i `IdleTcpSet`, gjenoppretting av GUC-er og preparerte setninger, samt serialisering av dype dvale-sider;
- TLS-oppgradering, direkte TLS og `Disabled` som svarer med `N`.

Kjøring:

```text
cargo nextest run -p anydb_pg_server
```
