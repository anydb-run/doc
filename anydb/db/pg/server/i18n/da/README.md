# anydb_pg_server

anydb's PostgreSQL 19-session state machine: authentication login, SQL and replication protocol dispatch, five timeout categories, idle connection parking.

## Hvilket problem løser det?

`pg/net` er ansvarlig udelukkende for at sende og modtage bytes samt TLS-håndtryk; motoren eksponerer kun SQL- og replikeringsgrænseflader. Mellem dem mangler stadig et protokollstatmaskinelag. Denne crate udfylder netop dette lag: Den fortolker `StartupMessage` som en loginanmodning, gennemfører SCRAM-SHA-256-godkendelse via tenant-routing og videresender derefter efterfølgende meddelelser til enten `SqlSessionSpi` eller `ReplHandlerSpi` baseret på syntaksen.

En session forbliver altid på den `hio`-kerne, der accepterede forbindelsen. Under kørsel findes der ingen kernelåse, atomare tællere eller delt sessionsstatus; inaktive forbindelser gemmer hverken opgaver eller timere.

## Arkitektur

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadata om tenants, databaser og roller
      |
      +-- SqlSessionSpi      enkle forespørgsler, udvidede forespørgsler, eksekvering og rollback
      +-- ReplHandlerSpi     replication=database-kommandoer og CopyBoth-streams
```

`Server<S, R, A>` er generisk over tre SPI'er: `S` eksekverer SQL, `R` håndterer replikering, og `A` fortolker loginmetadata og kontrollerer forbindelseskvoter. Desuden opretter `SessionOpenSpi` instanser af `S` og `R` efter en vellykket godkendelse.

`Server::stat()` returnerer `ServerStat` for den aktuelle kerne, hvor `active()` angiver antallet af registrerede sessioner og `idle()` antallet af parkerede forbindelser; begge er `Cell`-tællere, som administrerende komponenter på samme reactor kan læse direkte.

## Elegant nedlukning

Når `stop` udløses, afslutter acceptopgaven arbejdet, og `Server::run` udfører følgende trin:

1. Henter hver forbindelse fra tabellen over inaktive forbindelser, sender `FATAL 57P01` (`terminating connection due to administrator command`) og lukker derefter forbindelsen samt frigør pladsen;
2. Venter, indtil aktive sessioner er færdige, inden for `ServerCfg::shutdown_grace` (standard 30 sekunder);
3. Efter timeout kaldes `CancelRegistry::abort_all` for de sessioner, der stadig er registreret, så eksekvereren ruller tilbage;
4. Sessioner, der venter mellem to frames, lytter også efter afbrydelsessignalet, så nedlukning eller annullering kan vække læsningen og gennemføre rollback først; sessioner, der stadig blokerer, annulleres derefter via opgavehåndteringen, så nedlukningen ikke venter ubegrænset.

## Brug

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Konstrueres én gang pr. kerne; CancelCfg er valgfri og bruges til CancelRequest på tværs af kerner.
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
  // listener bindes af kaldende kode med net-konfiguration; se examples og integrationstestene.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` omdanner `Disabled` til "ingen certifikat, `SSLRequest` besvares med `N`" og udskyder afvisning ved `Require` til startup-pakkefasen, så klienten kan modtage `28000` i stedet for en direkte afbrydelse.

## Start og login

`StartupMessage` understøtter `user`, `database`, `options`, `tenant` og `replication=database`.

Hovedversionen skal være 3; hvis sekundærversionen er højere end 3.2, nedgraderes den til 3.2, og `NegotiateProtocolVersion` sendes først. Ukendte startupparametre, der begynder med `_pq_.`, besvares ligeledes via denne meddelelse, så klienten kan afgøre, hvilke protokolekspansioner der ikke blev accepteret.

Tenantkilden fortolkes i prioriteret rækkefølge:

1. `<tenant>.domain` fra TLS SNI;
2. `options -c tenant=...` eller `-c anydb.tenant=...`;
3. Sammenthængende rolle i formatet `<role>@<tenant>`;
4. Standardtenanten for en konfiguration med én tenant eller en indlejret installation.

`EngineAuthSpi` returnerer tenantisolerede roller, databaser og timeoutgrænser som nøglen `(tenant_id, name)`; derafter kontrolleres `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)`, og ved overskridelse returneres `53300`.

Godkendelse udføres udelukkende med SCRAM-SHA-256; verifieringsdelen stammer fra rollens `TenantRole.credential`. Hvis rollens `rolvaliduntil` (`TenantRole.valid_until_us`) er udløbet, afvises forbindelsen ligeledes med `28P01`; klienten kan derfor ikke skelne mellem forkert adgangskode og udløbne legitimationsoplysninger. Ved succes sendes `server_version=19.0`, `server_version_num=190000`, kodning, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` og `is_superuser` i PG 19's rækkefølge, efterfulgt af `BackendKeyData` og den første `ReadyForQuery`.

`SessionIdentity` skrives én gang under godkendelsen og deles som `Rc<SessionIdentity>` mellem aktive og parkerede sessioner; databasenavnet er et rent navn og svarer til `pg_database.datname` i kataloget.

## Forespørgselsprotokol

Enkle forespørgsler opdeles efter semikolon på højeste niveau ved hjælp af tokenisereren i `anydb_parser`, så semikolon i anførselstegn, dollar-referencer, kommentarer og escapede strengesekvenser ikke fejlagtigt opdeles. En fejl i ét statement stopper alle efterfølgende statements.

Udvidede forespørgsler understøtter `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` og `Sync`. Ved fejl ignoreres meddelelser indtil næste `Sync`; når `Execute` når `max_row`, returneres `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` returnerer `25001` uden for en transaktionsblok og overlades inden for en transaktionsblok til eksekvereren at knytte til et cluster-bredt snapshot.

## Opdeling af replikering

`replication=database`-forbindelsen overdrages ikke i sin helhed til replikationslaget. Hvert enkelt forespørgselssegment vurderes først for at afgøre, om det er en replikationskommando: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` m.fl. sendes til `ReplHandlerSpi`, mens resten fortsat er SQL. Samme forbindelse kan efter hinanden udføre `BEGIN`, `COPY ... TO STDOUT` og `START_REPLICATION`, hvilket understøtter PG 19's `CreateSubscription` og tablesync.

Strømmen, der returneres af `START_REPLICATION`, kodes som `CopyBothResponse`, `CopyData`, `CopyDone` og `CommandComplete`, mens man samtidig læser `StandbyStatusUpdate` fra abonnementsenden.

## Tidsudløb

Alle fem GUC'er beregnes af `EffectiveTimeout::resolve(session, tenant, database, role)`, hvor hvert lag tager den mindste ikke-nul-værdi. `0` betyder kun, at laget ikke er konfigureret, og kan ikke deaktivere en øvre grænse fra et overordnet lag; der findes ingen global kørselstidsovre grænse.

| GUC | SQLSTATE | Niveau |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, tæller kun under faktisk låsevente og har prioritet, når den udløber samtidig med statement |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Både tidsudløb, annullering og afbrydelse udløser først `AbortToken` og kalder derefter `abort_and_rollback()` for at frigive pessimistiske låse og uncommittede transaktioner.

De øvre grænser for tenant, database og rolle skrives ved login til den uændringsbare `SessionIdentity`; efter hver `SET` beregnes de på ny ud fra disse grænser. En allerede autentificeret forbindelse skal logge ind igen for at registrere en efterfølgende sænkning af metadatagrænserne.

Sessionen eksponerer desuden `anydb.on_conflict_defer_autoid` (standard `on`), som besvares direkte af `SET`, `SHOW` og `RESET`.

## Inaktive forbindelser

En session dehydreres, når den er i `ReadyForQuery('I')` og både læse- og skrivebufferten er tom:

- Socket'en og den kompakte `PgIdleSession` anbringes i `anydb_net::IdleConnPool`; denne struktur er begrænset til 112 bytes, og autentificeringsoplysninger deles via `Rc<SessionIdentity>` uden kopiering af identiteten;
- En anbragt forbindelse bevarer ikke executioneropgaver, timers eller aktive annulleringsregistreringer; kun annulleringskilden og en fastlængdenøgle bevares i `IdleCancel`;
- `GucDelta` og `PrepTable` holdes efter behov i `Box`; under dyb dvale serialiseres de til `DehydratedOverlay` og afkodes ved genoptagelse;
- Én gang i sekundet udføres en grov scanning af `idle_session_timeout`; ved et match tages forbindelsen tilbage, og `FATAL 57P05` sendes;
- Når forbindelsen igen bliver læsbar, hentes den fra den inaktive samling, executioneren genåbnes, GUC'er og navngivne præparerede sætninger genoprettes, og behandlingen af meddelelser fortsætter. Vejene for genhentning og lukning genbruger lytterens `StreamCfg` og falder ikke længere tilbage på standardkonfigurationen.

Lokale sockets har ingen anbringelsessti, så `ServerCfg.idle_park` deaktiveres automatisk for dem, og sessionen forbliver aktiv.

## Annullering

Aktive forbindelser gemmer en fastlængde-MAC af nøglen i `CancelRegistry`. Protokol 3.0 bruger en 4-bytes nøgle, mens protokol 3.2 bruger en afledt 16-bytes nøgle; alle kontroller udføres i konstant tid.

Inaktive forbindelser gemmer ikke en post i `CancelRegistry`, men kun en anbragt post med annulleringskilde og fastlængdenøgle: Når en `CancelRequest` ankommer, afledes nøglen på ny ud fra `pid`, `conn_epoch` og protokolversionen, hvorefter den sammenlignes. Annulleringen leveres via `CancelHub` til den kerne, forbindelsen tilhører, og vækker den ventende statement; en anbragt forbindelse modtager `57014` ved næste scanning og lukkes.

## Transmissionssikkerhed

- `Disabled`: Ingen certifikat, `SSLRequest` besvares med `N`, og klartekst accepteres.
- `Allow`: Samme lytter accepterer både klartekst og TLS og understøtter både PG 17's direkte TLS-start med `0x16` og TLS-aflastning i kernen.
- `Require`: Start med klartekst besvares med `28000`; tenants `require_tls` besvares også med `28000`.

SNI overføres af transmissionsintegrationen ved `serve_conn`. Den nuværende lytter i `pg/net` eksponerer ikke SNI; produktionsindgangen bruger standardtenanten eller `options`/det sammensatte rolle navn til routing; i tests overstyres prioriteten ved direkte at indsende SNI.

## Test

Integrationstestene bruger ægte loopback-TCP- og TLS-forbindelser og implementerer simulerede executionere til tre SPI'er:

- Opstart, pludselige parameterændringer, `user@tenant`, `options`, SNI, SCRAM og `28P01`;
- Flere statements standser ved fejl, komplette felter i `ErrorResponse`, udvidede forespørgsler i `'E'`-tilstand og genopretning med `Sync`, `PortalSuspended`;
- Blanding af SQL og replikationskommandoer på samme forbindelse med `replication=database`;
- De fem tidsudløb, tenants øvre grænser og omgåelse af nulværdier samt lukning ved FATAL;
- Både den aktive og den anbragte vej for `CancelRequest`, ugyldige nøgler samt version 3.0 og 3.2;
- Anbringelse/genhentning i `IdleTcpSet`, genopretning af GUC'er og præparerede sætninger samt serialisering af dyb dvale-side;
- TLS-opgradering, direkte TLS og `Disabled`-besvarelse med `N`.

Kørsel:

```text
cargo nextest run -p anydb_pg_server
```
