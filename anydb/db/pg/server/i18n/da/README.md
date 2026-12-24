# anydb_pg_server

anydb's PostgreSQL 19-session state machine: authentication login, SQL and replication protocol dispatch, five timeout categories, idle connection parking.

## Hvilket problem løser det?

`pg/net` er udelukkende ansvarlig for at modtage og sende bytes samt udføre TLS-håndtryk, og motoren udsætter kun SQL- og replikationsgrænseflader. Mellem disse to mangler et lag af protokolstatemaskine. Dette crate udfylder netop dette lag: Det fortolker `StartupMessage` som en logindforespørgsel, gennemfører SCRAM-SHA-256-autentificering via organisationsroutning og fordeler efterfølgende beskeder syntaksbaseret til `SqlSessionSpi` eller `ReplHandlerSpi`.

En session forbliver altid på den `hio`-kerne, der accepterede forbindelsen. Under kørsel findes der ingen kernelåse, atomare tællere eller delt sessionsstatus; inaktive forbindelser gemmer hverken opgaver eller timere.

## Arkitektur

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> organisations-, database- og rollemetadata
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
    default_org: Some("acme".into()),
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

`StartupMessage` understøtter `user`, `database`, `options`, `org` og `replication=database`.

Hovedversionen skal være 3; hvis sekundærversionen er højere end 3.2, nedgraderes den til 3.2, og `NegotiateProtocolVersion` sendes først. Ukendte startupparametre, der begynder med `_pq_.`, besvares ligeledes via denne meddelelse, så klienten kan afgøre, hvilke protokolekspansioner der ikke blev accepteret.

Organisationskilden fortolkes efter prioritetsrækkefølge:

1. TLS SNI's `<org>.domain`;
2. `options -c org=...` eller `-c anydb.org=...`;
3. sammensat rolleangivelse `<role>@<org>`;
4. standardorganisationen i konfigurationen for enkeltorganisation- eller indlejrede udrullinger.

`EngineAuthSpi` returnerer organisationsisolerede roller, dataer og timeoutgrænser på `(org_id, name)`; herefter verificeres `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)`, og overskridning returnerer `53300`.

Autentificering foregår altid med SCRAM-SHA-256; verifikatoren hentes fra rolleens `OrgRole.credential`. Når rolleens `rolvaliduntil` (`OrgRole.valid_until_us`) er udløbet, afvises den ligeledes med `28P01`, så klienten ikke kan skelne mellem forkert adgangskode og udløbt credential. Ved succes sendes i PG 19-rækkefølge `server_version=19.0`, `server_version_num=190000`, encoding, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` og `is_superuser`, herefter `BackendKeyData` og den første `ReadyForQuery`.

`SessionIdentity` skrives én gang under godkendelsen og deles som `Rc<SessionIdentity>` mellem aktive og parkerede sessioner; databasenavnet er et rent navn og svarer til `pg_database.datname` i kataloget.

## Forespørgselsprotokol

Enkle forespørgsler opdeles efter semikolon på højeste niveau ved hjælp af tokenisereren i `anydb_parser`, så semikolon i anførselstegn, dollar-referencer, kommentarer og escapede strengesekvenser ikke fejlagtigt opdeles. En fejl i ét statement stopper alle efterfølgende statements.

Udvidede forespørgsler understøtter `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` og `Sync`. Ved fejl ignoreres meddelelser indtil næste `Sync`; når `Execute` når `max_row`, returneres `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` returnerer `25001` uden for en transaktionsblok og overlades inden for en transaktionsblok til eksekvereren at knytte til et cluster-bredt snapshot.

## Opdeling af replikering

`replication=database`-forbindelsen overdrages ikke i sin helhed til replikationslaget. Hvert enkelt forespørgselssegment vurderes først for at afgøre, om det er en replikationskommando: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` m.fl. sendes til `ReplHandlerSpi`, mens resten fortsat er SQL. Samme forbindelse kan efter hinanden udføre `BEGIN`, `COPY ... TO STDOUT` og `START_REPLICATION`, hvilket understøtter PG 19's `CreateSubscription` og tablesync.

Strømmen, der returneres af `START_REPLICATION`, kodes som `CopyBothResponse`, `CopyData`, `CopyDone` og `CommandComplete`, mens man samtidig læser `StandbyStatusUpdate` fra abonnementsenden.

## Tidsudløb

De fem GUC'er beregnes alle af `EffectiveTimeout::resolve(session, org, database, role)`, hvor hvert lag tager den mindste ikke-nul-værdi. `0` angiver kun, at laget ikke er indstillet, og kan ikke deaktivere øverlags grænser; der er ingen global hårdt loft i kørselstiden.

| GUC | SQLSTATE | Niveau |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, tæller kun under faktisk låsevente og har prioritet, når den udløber samtidig med statement |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Både tidsudløb, annullering og afbrydelse udløser først `AbortToken` og kalder derefter `abort_and_rollback()` for at frigive pessimistiske låse og uncommittede transaktioner.

Organisations-, database- og rollegrænser skrives ved logind til den uforanderlige `SessionIdentity`; efter hver `SET` genberegnes værdierne på disse grænser. For at en autentificeret forbindelse kan registrere senere nedsatte metadata-grænser er en ny logind nødvendig.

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
- `Require`: Start i klartext returnerer `28000`; organisationens `require_tls` returnerer ligeledes `28000`.

SNI fremsendes af transportintegrationen ved `serve_conn`. `pg/net`'s nuværende lytter udsætter ikke SNI; produktionsindgangen bruger standardorganisationen eller `options`/sammensat rolleangivelse til routing; tests overlever SNI direkte for at teste prioriteten.

## Test

Integrationstestene bruger ægte loopback-TCP- og TLS-forbindelser og implementerer simulerede executionere til tre SPI'er:

- start, parameterflood, `user@org`, `options`, SNI, SCRAM og `28P01`;
- Flere statements standser ved fejl, komplette felter i `ErrorResponse`, udvidede forespørgsler i `'E'`-tilstand og genopretning med `Sync`, `PortalSuspended`;
- Blanding af SQL og replikationskommandoer på samme forbindelse med `replication=database`;
- de fem timeouts, organisationsgrænser og nulværdi-bypass, FATAL-afslutning;
- Både den aktive og den anbragte vej for `CancelRequest`, ugyldige nøgler samt version 3.0 og 3.2;
- Anbringelse/genhentning i `IdleTcpSet`, genopretning af GUC'er og præparerede sætninger samt serialisering af dyb dvale-side;
- TLS-opgradering, direkte TLS og `Disabled`-besvarelse med `N`.

Kørsel:

```text
cargo nextest run -p anydb_pg_server
```
