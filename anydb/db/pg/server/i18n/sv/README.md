# anydb_pg_server

Tillståndsmaskin för PostgreSQL 19-sessioner i anydb: autentisering och inloggning, uppdelning av SQL- och replikeringsprotokoll, fem typer av tidsavbrott samt parkering av inaktiva anslutningar.

## Vilket problem löser detta?

`pg/net` ansvarar enbart för att skicka och ta emot bytes samt TLS-handskakning. Motorn exponerar enbart SQL- och replikeringsgränssnitt, och mellan dessa saknas ett protokolltillståndslager. Denna crate kompletterar med just det lagret: den analyserar `StartupMessage` till en inloggningsförfrågan, genomför SCRAM-SHA-256-autentisering via hyresgistruttering och dirigerar därefter efterföljande meddelanden enligt syntaxen till antingen `SqlSessionSpi` eller `ReplHandlerSpi`.

En session stannar alltid på den `hio`-kärna som tog emot anslutningen. Under körning förekommer inga lås mellan kärnor, atomära operationer eller delat sessionstillstånd; för inaktiva anslutningar sparas inte ens uppgifter eller timers.

## Arkitektur

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> hyresgäster, databaser och roll-metadata
      |
      +-- SqlSessionSpi      enkla frågor, utökade frågor, exekvering och rollback
      +-- ReplHandlerSpi     kommandon med replication=database samt CopyBoth-strömmar
```

`Server<S, R, A>` har tre generiska SPI:er: `S` exekverar SQL, `R` hanterar replikering och `A` analyserar inloggningsmetadata samt kontrollerar anslutningskvoter. Därtill skapar `SessionOpenSpi` instanser av `S` och `R` efter att autentiseringen lyckats.

`Server::stat()` returnerar `ServerStat` för den aktuella kärnan, där `active()` anger antalet registrerade sessioner och `idle()` antalet parkerade anslutningar. Båda är `Cell`-räknare som hanteringskoden på samma reactor kan läsa direkt.

## Gracefull nedstängning

När `stop` matchas och uppgiften avslutas gör `Server::run` följande i ordning:

1. den hämtar varje anslutning från tabellen för inaktiva anslutningar, skickar `FATAL 57P01` (`terminating connection due to administrator command`), stänger sedan anslutningen och frigör platsen;
2. den väntar under `ServerCfg::shutdown_grace` (standard 30 sekunder) på att aktiva sessioner ska slutföras;
3. vid tidsavbrott anropas `CancelRegistry::abort_all` för sessioner som fortfarande är registrerade, så att exekveraren utför rollback;
4. när sessioner väntar mellan två ramar lyssnar de även efter avbrottsflaggor. Därför kan nedstängning eller avbrott väcka läsningen och få den att utföra rollback först; sessioner som fortfarande blockerar avbryts sedan via uppgiftshanteraren, så att nedstängningen inte väntar oändligt.

## Användning

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Konstrueras en gång per kärna; CancelCfg är valfritt och används för CancelRequest mellan kärnor.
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
  // Anroparen konfigurerar och binder listener med hjälp av net; se examples och integrationstesterna.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` omvandlar `Disabled` till "inga certifikat, `SSLRequest` svarar med `N`" och skjuter upp avvisning för `Require` till startpaketstadiet, så att klienten kan få `28000` istället för att anslutningen bryts direkt.

## Start och inloggning

`StartupMessage` stöder `user`, `database`, `options`, `tenant` samt `replication=database`.

Huvudversionen måste vara 3; om delversionen är högre än 3.2 sker en nedgradering till 3.2, och `NegotiateProtocolVersion` skickas först. Okända startparametrar som börjar med `_pq_.` rapporteras också via detta meddelande, så att klienten kan avgöra vilka protokollutökningar som inte accepterades.

Hyresgästkällor analyseras i följande prioritet:

1. `<tenant>.domain` från TLS SNI;
2. `options -c tenant=...` eller `-c anydb.tenant=...`;
3. sammansatt rollnamn `<role>@<tenant>`;
4. standardhyresgästen för konfigurationer med en enda hyresgäst eller inbäddad driftsättning.

`EngineAuthSpi` returnerar hyresgästens isolerade roll, databas och tidsavbrottsgränser enligt `(tenant_id, name)`. Därefter kontrolleras `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)`; om gränsen överskrids returneras `53300`.

Endast SCRAM-SHA-256 används för autentisering, och verifieringsdelen hämtas från rollens `TenantRole.credential`. Om rollens `rolvaliduntil` (`TenantRole.valid_until_us`) har löpt ut avvisas anslutningen också med `28P01`. Klienten kan inte skilja på felaktigt lösenord och utgångna autentiseringsuppgifter utifrån detta. Vid lyckad autentisering skickas `server_version=19.0`, `server_version_num=190000`, kodning, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` och `is_superuser` i den ordning som PG 19 kräver, följt av `BackendKeyData` och den första `ReadyForQuery`.

`SessionIdentity` skrivs en gång under autentiseringen och delas som `Rc<SessionIdentity>` mellan aktiva och parkerade sessioner. Databasnamnet i den är ett rent namn och överensstämmer med `pg_database.datname` i katalogen.

## Frågeprotokoll

Enkla frågor delas upp vid semikolon på högsta nivå. Uppdelningen använder `anydb_parser`-lexaren, så semikolon inom citattecken, dollar-referenser, kommentarer och eskaperade strängar delas inte felaktigt. Om en sats misslyckas avbryts alla efterföljande satser.

Utökade frågor stöder `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` och `Sync`. Vid fel ignoreras meddelanden fram till nästa `Sync`; om `Execute` når `max_row` returneras `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` returnerar `25001` utanför ett transaktionsblock och överlämnas till exekveraren inom en transaktion för att kopplas till en snapshot för hela klustret.

## Uppdelning av replikering

En anslutning med `replication=database` överförs inte i sin helhet till replikeringslagret. Varje enkelt frågefragment avgörs först om det är ett replikeringskommando: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` m.fl. skickas till `ReplHandlerSpi`, medan övrigt fortfarande behandlas som SQL. Samma anslutning kan i tur och ordning köra `BEGIN`, `COPY ... TO STDOUT` och `START_REPLICATION`, vilket stödjer `CreateSubscription` och tablesync i PG 19.

Strömmen från `START_REPLICATION` kodas med `CopyBothResponse`, `CopyData`, `CopyDone` och `CommandComplete`, samtidigt som `StandbyStatusUpdate` från prenumerationsänden läses in.

## Tidsgränser

Alla fem GUC-värden beräknas av `EffectiveTimeout::resolve(session, tenant, database, role)`, där varje lager tar det minsta nollskilda värdet. `0` innebär endast att det lagret inte har konfigurerats och kan inte avaktivera en övre gräns från ett högre lager; det finns ingen global hård gräns under körning.

| GUC | SQLSTATE | Nivå |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, tidtagningen sker endast under faktisk låsväntan; vid samtidig utgång med en instruktion ges den företräde |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Både tidsöverskridande, avbrott och frånkopplingar utlöser först `AbortToken` och anropar därefter `abort_and_rollback()` för att frigiva pessimistiska lås och ej committade transaktioner.

Övre gränser för hyresgäst, databas och roll skrivs vid inloggning till den oföränderliga `SessionIdentity`; efter varje `SET` beräknas värdena på nytt utifrån dessa gränser. En redan autentiserad anslutning måste logga in på nytt för att uppfatta senare sänkningar av metadata-gränserna.

Sessionen exponerar även `anydb.on_conflict_defer_autoid` (standard `on`), som besvaras direkt med `SET`, `SHOW` och `RESET`.

## Inaktiva anslutningar

En session torkas ut när den är i `ReadyForQuery('I')` och både läs- och skrivbuffertarna är tomma:

- Socketen och den kompakta `PgIdleSession` placeras i `anydb_net::IdleConnPool`; strukturen är begränsad till 112 byte och autentiseringsinformation delas via `Rc<SessionIdentity>` utan att duplicera identiteten;
- En parkerad anslutning behåller inga exekveringsuppgifter, timers eller avregistreringar av aktiva avbrott, utan sparar endast avbrottskällan och en fixt nyckel i `IdleCancel`;
- `GucDelta` och `PrepTable` hålls vid behov med `Box`; vid djup vilaserialiseras de till `DehydratedOverlay` och avkodas vid återställning;
- En gång per sekund utförs en grovskanning för `idle_session_timeout`. Vid träff hämtas anslutningen på nytt och `FATAL 57P05` skickas;
- När anslutningen åter blir läsbar hämtas den från den inaktiva samlingen, exekveraren öppnas på nytt, GUC-värden och namngivna förberedda satser återställs, och meddelandehanteringen fortsätter. Hämtning och stängning använder lyssnarens `StreamCfg` och återgår inte längre till standardkonfigurationen.

För lokala sockets finns ingen parkeringsväg, varför `ServerCfg.idle_park` automatiskt stängs av för dem och sessionen förblir aktiv.

## Avbrott

Aktiva anslutningar sparar en fixt MAC av nyckeln i `CancelRegistry`. Protokoll 3.0 använder en 4-byte nyckel, medan protokoll 3.2 använder en härledd 16-byte nyckel; all verifiering sker med konstant tid.

Inaktiva anslutningar behåller inte en post i `CancelRegistry`, utan endast en parkerad post som innehåller avbrottskällan och en fixt nyckel: när en `CancelRequest` anländer härleds och jämförs nyckeln på nytt utifrån `pid`, `conn_epoch` och protokollversion. Avbrottet levereras via `CancelHub` till den kärna som anslutningen tillhör och väcker den väntande instruktionen; en parkerad anslutning får `57014` vid nästa skanning och stängs.

## Säker överföring

- `Disabled`: Inga certifikat, `SSLRequest` svarar med `N` och klartext tillåts.
- `Allow`: Samma lyssnare accepterar både klartext och TLS, vilket stödjer PG 17:s direkta TLS med `0x16`-start samt TLS-avlastning i kärnan.
- `Require`: Start med klartext returnerar `28000`; hyresgästens `require_tls` returnerar också `28000`.

SNI skickas in av överföringsintegrationen vid `serve_conn`. Den nuvarande lyssnaren i `pg/net` exponerar inte SNI; produktionsingången använder standardhyresgästen eller `options`/sammansatt rollnamn för routning; i tester skickas SNI in direkt för att skriva över prioriteringen.

## Tester

Integrationstesterna använder verkliga TCP- och TLS-anslutningar över loopback och implementerar simulerade exekverare för tre SPI:er:

- Start, plötsliga parameterändringar, `user@tenant`, `options`, SNI, SCRAM och `28P01`;
- Stopp vid fel i flera satser, kompletta fält i `ErrorResponse`, utökad frågestatus `'E'` och återställning med `Sync`, `PortalSuspended`;
- Blandning av SQL och replikeringskommandon på samma anslutning med `replication=database`;
- De fem tidsgränserna, hyresgästgränser och hantering av nollvärden, samt stängning med FATAL;
- Båda vägarna för `CancelRequest` – aktiv och parkerad – samt felaktiga nycklar och protokoll 3.0 och 3.2;
- Parkering/hämtning i `IdleTcpSet`, återställning av GUC och förberedda satser samt serialisering av djupvilasidor;
- TLS-uppgradering, direkt TLS och `Disabled` som svarar med `N`.

Körning:

```text
cargo nextest run -p anydb_pg_server
```
