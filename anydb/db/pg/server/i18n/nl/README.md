# anydb_pg_server

De sessie-state-machine van PostgreSQL 19 in anydb: authenticatie en inloggen, afsplitsing van SQL- en replicatieprotocollen, vijf soorten time-outs en het parkeren van inactieve verbindingen.

## Welk probleem wordt opgelost?

`pg/net` is uitsluitend verantwoordelijk voor het verzenden en ontvangen van bytes en de TLS-handshake; de engine biedt alleen SQL- en replicatie-interfaces aan; tussen beide ontbreekt nog een protocolstate-machine. Deze crate vult die laag aan: hij parseert `StartupMessage` tot een inlogverzoek, voltooxt de SCRAM-SHA-256-authenticatie via de organisatie-routering en deelt nacheuren berichten op basis van syntaxis toe aan `SqlSessionSpi` of `ReplHandlerSpi`.

Een sessie blijft altijd op de `hio`-core die de verbinding heeft aanvaard. Tijdens de uitvoering zijn er geen locks over cores heen, geen atomische tellingen en geen gedeelde sessiestatus; voor geparkeerde inactieve verbindingen worden zelfs geen taken of timers behouden.

## Architectuur

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadata over organisaties, databases en rollen
      |
      +-- SqlSessionSpi      eenvoudige queries, uitgebreide queries, uitvoering en rollback
      +-- ReplHandlerSpi     replication=database-commando's en CopyBoth-streams
```

`Server<S, R, A>` heeft drie generieke SPI's: `S` voert SQL uit, `R` verwerkt replicatie en `A` analyseert inlogmetadata en controleert de verbindingsquotas. Daarnaast creëert `SessionOpenSpi` na een succesvolle authenticatie instanties van `S` en `R`.

`Server::stat()` geeft de `ServerStat` van deze core terug, waarin `active()` het aantal geregistreerde sessies aangeeft en `idle()` het aantal geparkeerde verbindingen; beide zijn `Cell`-tellingen die door de beheercomponent op dezelfde reactor rechtstreeks kunnen worden uitgelezen.

## Netjes afsluiten

Zodra `stop` wordt geraakt, verlaat de accepttaak de uitvoering. `Server::run` doet vervolgens het volgende:

1. haalt elke verbinding uit de tabel met inactieve verbindingen, stuurt `FATAL 57P01` (`terminating connection due to administrator command`) en sluit de verbinding en geeft de sloten vrij;
2. wacht gedurende `ServerCfg::shutdown_grace` (standaard 30 seconden) tot actieve sessies zijn afgerond;
3. roept na het verstrijken van de time-out `CancelRegistry::abort_all` aan voor sessies die nog steeds geregistreerd staan, zodat de uitvoerders een rollback uitvoeren;
4. Sessies die tussen twee frames wachten, luisteren ook naar een abort-token. Daardoor kunnen afsluiten of annuleren de leesoperatie wekken en eerst een rollback teweegbrengen. Sessies die nog steeds geblokkeerd zijn, worden vervolgens via de taakhandle geannuleerd, zodat het afsluiten niet oneindig blijft wachten.

## Gebruik

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Eén keer per core construeren; CancelCfg is optioneel en wordt gebruikt voor CancelRequest over meerdere cores.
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
  // De listener wordt door de aanroeper gebonden met een net-configuratie; zie de examples en integratietests.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` zet `Disabled` om in "geen certificaat, `SSLRequest` antwoordt met `N`". Bij `Require` wordt de weigering uitgesteld tot de startpakketfase, zodat de client `28000` kan ontvangen in plaats van direct te worden losgekoppeld.

## Starten en inloggen

`StartupMessage` ondersteunt `user`, `database`, `options`, `org` en `replication=database`.

De hoofdversie moet 3 zijn; als de subversie hoger is dan 3.2, wordt teruggevallen op 3.2 en wordt eerst `NegotiateProtocolVersion` verzonden. Onbekende startparameters die beginnen met `_pq_.` worden eveneens via dit bericht gerapporteerd, zodat de client kan bepalen welke protocoluitbreidingen niet zijn geaccepteerd.

De organisatiebron wordt volgens prioriteit geanalyseerd:

1. de `<org>.domain` uit TLS SNI;
2. `options -c org=...` of `-c anydb.org=...`;
3. de samengestelde rolenaam `<role>@<org>`;
4. de standaardorganisatie in een enkele-organisatie- of ingebedde implementatieconfiguratie.

`EngineAuthSpi` retourneert op basis van `(org_id, name)` de van de organisatie geïsoleerde rollen, databases en time-outlimieten; vervolgens wordt `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)` gecontroleerd en bij overschrijding `53300` geretourneerd.

Authenticatie gebruikt steevast SCRAM-SHA-256; de verifier is afkomstig uit `OrgRole.credential` van de rol. Als de `rolvaliduntil` (`OrgRole.valid_until_us`) van de rol is verlopen, wordt de verbinding eveneens geweigerd met `28P01`; de client kan hiermee geen onderscheid maken tussen een verkeerd wachtwoord en verlopen inloggegevens. Na succesvolle authenticatie worden in de volgorde van PG 19 `server_version=19.0`, `server_version_num=190000`, de codering, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` en `is_superuser` verzonden, gevolgd door `BackendKeyData` en de eerste `ReadyForQuery`.

`SessionIdentity` wordt tijdens de authenticatie eenmalig geschreven en wordt als `Rc<SessionIdentity>` gedeeld tussen actieve en geparkeerde sessies. De databasenaam daarin is een ongekwalificeerde naam en komt overeen met `pg_database.datname` in de catalogus.

## Queryprotocol

Eenvoudige queries worden op basis van het puntkomma op het hoogste niveau opgesplitst. Hiervoor wordt de lexicale analyzer van `anydb_parser` gebruikt, zodat puntkomma's binnen aanhalingstekens, dollar-referenties, commentaar en geëscaleerde strings niet per ongeluk worden opgesplitst. Bij een fout in één query worden de volgende instructies stopgezet.

Uitgebreide queries ondersteunen `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` en `Sync`. Na een fout worden berichten genegeerd tot `Sync` wordt ontvangen; als `Execute` het aantal `max_row` bereikt, wordt `PortalSuspended` geretourneerd.

`SET TRANSACTION SNAPSHOT '<id>'` retourneert `25001` buiten een transactieblok en wordt binnen een transactieblok doorgegeven aan de uitvoerder om een snapshot voor het hele cluster te koppelen.

## Replicatieafsplitsing

Verbiningen met `replication=database` worden niet als geheel doorgegeven aan de replicatielaag. Elk eenvoudig queryfragment wordt eerst gecontroleerd op replicatiecommando's: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` e.d. gaan naar `ReplHandlerSpi`, de rest blijft SQL. Op dezelfde verbinding kunnen achtereenvolgens `BEGIN`, `COPY ... TO STDOUT` en `START_REPLICATION` worden uitgevoerd, passend bij `CreateSubscription` en tablesync in PG 19.

De stroom die door `START_REPLICATION` wordt geretourneerd, wordt gecodeerd als `CopyBothResponse`, `CopyData`, `CopyDone` en `CommandComplete`; tegelijkertijd worden `StandbyStatusUpdate`-berichten van de abonneekant gelezen.

## Time-out

Alle vijf GUC's worden berekend door `EffectiveTimeout::resolve(session, org, database, role)`, waarbij per laag de kleinste niet-nulwaarde wordt genomen. `0` geeft alleen aan dat die laag niet is ingesteld en kan de limiet van een hogere laag niet uitschakelen; er is geen globale runtime-limiet.

| GUC | SQLSTATE | Niveau |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, wordt alleen geteld tijdens daadwerkelijk lock-wachten; bij gelijktijdige afloop met een statement heeft dit voorrang |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Time-outs, annuleringen en verbroken verbindingen activeren eerst `AbortToken` en roepen vervolgens `abort_and_rollback()` aan om pessimistische locks en niet-gecommitte transacties vrij te geven.

De limieten van de organisatie, database en rol worden bij het inloggen geschreven naar de onveranderlijke `SessionIdentity`; na elke `SET` worden ze opnieuw berekend op basis van deze limieten. Een reeds geauthenticeerde verbinding moet opnieuw inloggen om een achteraf verlaagde metadata-limiet waar te nemen.

De sessie exposeert ook `anydb.on_conflict_defer_autoid` (standaard `on`), dat rechtstreeks wordt beantwoord door `SET`, `SHOW` en `RESET`.

## Inactieve verbindingen

Een sessie wordt gedehydrateerd wanneer deze zich in de `ReadyForQuery('I')`-status bevindt en zowel de lees- als schrijfbuffer leeg zijn:

- De socket wordt samen met een compacte `PgIdleSession` opgeslagen in `anydb_net::IdleConnPool`; deze structuur is beperkt tot 112 bytes en authenticatie-informatie wordt gedeeld via `Rc<SessionIdentity>` zonder de identiteit te kopiëren;
- Opgeslagen verbindingen behouden geen executor-taken, timers of geregistreerde annuleringen; alleen de annuleringsbron en een vaste sleutel worden bewaard in `IdleCancel`;
- `GucDelta` en `PrepTable` worden naar behoefte vastgehouden via `Box`; tijdens diepe slaap worden ze geserialiseerd naar `DehydratedOverlay` en bij herstel weer gedecodeerd;
- Eenmaal per seconde wordt een grove scan uitgevoerd om `idle_session_timeout` af te handelen; bij een match wordt de verbinding opnieuw opgehaald en `FATAL 57P05` verzonden;
- Wanneer de verbinding weer leesbaar is, wordt deze uit de inactieve verzameling gehaald, wordt de executor opnieuw geopend, worden de GUC's en genaamde prepared statements hersteld, en wordt de verwerking van berichten voortgezet. Het ophalen en sluiten volgen de `StreamCfg` van de listener en vallen niet terug op de standaardconfiguratie.

Lokale sockets hebben geen opslagpad; daarom wordt `ServerCfg.idle_park` automatisch uitgeschakeld en blijven sessies actief.

## Annulering

Actieve verbindingen slaan in `CancelRegistry` een MAC van vaste lengte van de sleutel op. Protocol 3.0 gebruikt een sleutel van 4 bytes, protocol 3.2 een afgeleide sleutel van 16 bytes; alle verificaties verlopen in constante tijd.

Inactieve verbindingen behouden geen item in `CancelRegistry`, maar alleen een opgeslagen item met de annuleringsbron en een vaste sleutel: wanneer een `CancelRequest` binnenkomt, wordt de sleutel opnieuw afgeleid en vergeleken op basis van `pid`, `conn_epoch` en protocolversie. De annulering wordt via `CancelHub` naar de eigenaarskern van de verbinding gestuurd, waardoor het wachtende statement wordt gewekt; opgeslagen verbindingen ontvangen bij de volgende scan `57014` en worden gesloten.

## Transportbeveiliging

- `Disabled`: geen certificaat; `SSLRequest` antwoordt met `N` en onversleutelde tekst wordt geaccepteerd.
- `Allow`: dezelfde listener accepteert zowel onversleutelde tekst als TLS en ondersteunt zowel de `0x16`-initiatie voor directe TLS in PG 17 als kernel-TLS-offloading.
- `Require`: een onversleutelde start retourneert `28000`; de `require_tls` van de organisatie retourneert eveneens `28000`.

SNI wordt door de transportintegratiecomponent meegegeven bij `serve_conn`. De huidige listener van `pg/net` geeft geen SNI bloot; productie-ingangen gebruiken de standaardorganisatie of `options`/samengestelde rolnamen voor de routering; tests geven SNI rechtstreeks mee om de prioriteit te overschrijven.

## Tests

De integratietests gebruiken echte TCP- en TLS-verbindingen over de loopback en implementeren gesimuleerde executors voor de drie SPI's:

- opstarten, parameteruitbarstingen, `user@org`, `options`, SNI, SCRAM en `28P01`;
- stoppen bij fouten met meerdere statements, volledige `ErrorResponse`-velden, de `'E'`-status voor uitgebreide queries en herstel via `Sync`, `PortalSuspended`;
- een mix van SQL en replicatiecommando's op dezelfde verbinding met `replication=database`;
- de vijf time-outs, de organisatie-limieten en het omzeilen van nulwaarden, FATAL-sluitingen;
- de actieve en opgeslagen paden voor `CancelRequest`, foute sleutels, en protocol 3.0 en 3.2;
- opslaan en ophalen via `IdleTcpSet`, herstel van GUC's en prepared statements, serialisatie naar een diepe-slaap-pagina;
- TLS-upgrade, directe TLS en `Disabled` die met `N` antwoordt.

Uitvoeren:

```text
cargo nextest run -p anydb_pg_server
```
