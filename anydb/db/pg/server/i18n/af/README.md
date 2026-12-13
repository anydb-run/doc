# anydb_pg_server

anydb se PostgreSQL 19-sessiemasjien: autentisering en aanmelding, SQL- en replikasieprotokol-afbakening, vyf tipes tydperke, parkeer van inaktiewe verbindings.

## Watter probleem word opgelos?

`pg/net` is slegs verantwoordelik vir die ontvangs en versending van grepe en TLS-onderhandeling; die enjin bied slegs SQL- en replikasie-interfaces aan. Tussen die twee ontbreek nog 'n protokolmasjien. Hierdie crate vul dié laag aan: dit ontleed `StartupMessage` tot 'n aanmeldversoek, voltooi SCRAM-SHA-256-autentisering deur die tenant te roeteer, en stuur daaropvolgende boodskappe volgens hul sintaksis na óf `SqlSessionSpi` óf `ReplHandlerSpi`.

'n Sessie bly gedurende sy hele lewe op die `hio`-kern wat die verbinding aanvaar het. Tydens uitvoering is daar geen kernoorskrydende slotte, atomaire tellers of gedeelde sessietoestande nie; selfs take en tydskakelaars word nie vir inaktiewe verbindings behou nie.

## Argitektuur

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> tenant-, databasis- en rolmeta-data
      |
      +-- SqlSessionSpi      eenvoudige navrae, uitgebreide navrae, uitvoering en terugdraaiing
      +-- ReplHandlerSpi     replication=database-opdragte en CopyBoth-strome
```

`Server<S, R, A>` het drie generiese SPI's: `S` voer SQL uit, `R` hanteer replikasie, en `A` ontleed aanmeldingsmeta-data en verifieer verbindingskwotas. `SessionOpenSpi` skep daarna `S`- en `R`-instansies nadat autentisering suksesvol voltooi is.

`Server::stat()` gee die `ServerStat` vir hierdie kern terug, waarin `active()` die aantal geregistreerde sessies en `idle()` die aantal geparkeerde verbindings aandui; albei is `Cell`-tellers wat die bestuurder op dieselfde reactor direk kan uitlees.

## Sagkens afsluiting

Nadat `stop` tref, verlaat die aanvaarstaak die bedryf. `Server::run` doen die volgende in volgorde:

1. Haal elke verbinding uit die inaktiewe tabel, stuur `FATAL 57P01` (`terminating connection due to administrator command`), sluit die verbinding en vry die gleuf;
2. Wag binne `ServerCfg::shutdown_grace` (standaard 30 sekondes) dat aktiewe sessies voltooi;
3. Nadat die tydperk verstryk het, roep `CancelRegistry::abort_all` op vir sessies wat steeds geregistreer is, sodat die uitvoerders terugdraai;
4. Sessies luister ook na kanselleermerkers wanneer hulle tussen twee rame wag, sodat afsluiting of kansellering die leesproses kan ontwaak en eers laat terugdraai; sessies wat steeds geblokkeer is, word daarna deur die taakhanterder gekanselleer, wat verseker dat afsluiting nie oneindig wag nie.

## Gebruik

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Skep een keer per kern; CancelCfg is opsioneel en word gebruik vir CancelRequest oor kerns heen.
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
  // Die aanroeper bind die listener met net-konfigurasie; sien examples en die integrasietoetse.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` omskep `Disabled` na "geen sertifikaat nie, `SSLRequest` antwoord met `N`", en stel die weiering van `Require` uit tot die aanvangspakketfase, sodat die kliënt `28000` ontvang eerder as dat die verbinding onmiddellik verbreek word.

## Aanvang en aanmelding

`StartupMessage` ondersteun `user`, `database`, `options`, `tenant` en `replication=database`.

Die hoofweergawe moet 3 wees; as die subweergawe hoër as 3.2 is, val dit terug na 3.2 en stuur eers `NegotiateProtocolVersion`. Onbekende aanvangsparameters wat met `_pq_.` begin, word ook deur dié boodskap gerapporteer, sodat die kliënt kan bepaal watter protokoluitbreidings nie aanvaar is nie.

Die tenantbron word volgens die volgende prioriteit ontleed:

1. TLS SNI se `<tenant>.domain`;
2. `options -c tenant=...` of `-c anydb.tenant=...`;
3. 'n saamgestelde rolnaam `<role>@<tenant>`;
4. die verstek-tenant van 'n enkel-tenant- of ingeboude implementering.

`EngineAuthSpi` gee die tenant-geïsoleerde rol, databasis en maksimum tydperk terug volgens `(tenant_id, name)`; daarna word `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` geverifieer, en `53300` word teruggegee indien die limiet oorskry word.

Autentisering gebruik altyd SCRAM-SHA-256, en die verifier kom uit die rol se `TenantRole.credential`. Indien die rol se `rolvaliduntil` (`TenantRole.valid_until_us`) verval het, word die aansoek ook met `28P01` geweier; die kliënt kan nie op grond hiervan onderskei tussen 'n verkeerde wagwoord en 'n vervalde geloofsbriewe nie. Ná sukses word `server_version=19.0`, `server_version_num=190000`, kodeerding, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` en `is_superuser` in die PG 19-volgorde gestuur, gevolg deur `BackendKeyData` en die eerste `ReadyForQuery`.

`SessionIdentity` word eenmalig tydens autentisering geskryf en tussen aktiewe en geparkeerde sessies gedeel as `Rc<SessionIdentity>`; die databasenaam daarin is 'n ongekwalifiseerde naam en stem ooreen met `pg_database.datname` in die katalogus.

## Navraagprotokol

Eenvoudige navrae word volgens semikolons op die hoogste vlak opgesplits. Die opsplitsing gebruik die tokenisator van `anydb_parser`, sodat semikolons binne aanhalingstekens, dollarverwysings, kommentaar en geëskapereerde stringe nie verkeerdelik opgesplits word nie. Indien een opdrag 'n fout veroorsaak, word daaropvolgende opdragte gestaak.

Uitgebreide navrae ondersteun `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` en `Sync`. Ná 'n fout word boodskappe geïgnoreer totdat `Sync` ontvang word; wanneer `Execute` `max_row` bereik, word `PortalSuspended` teruggegee.

`SET TRANSACTION SNAPSHOT '<id>'` gee `25001` terug buite 'n transaksieblok, maar stuur dit binne 'n transaksie na die uitvoerder om dit met die klusterwye snitkopies te koppel.

## Replikasieafbakening

`replication=database`-verbinding word nie as 'n geheel aan die replikasie-laag oorgegee nie. Elke eenvoudige navraaggedeelte word eers ondersoek of dit 'n repliseringsopdrag is: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` en dies meer gaan na `ReplHandlerSpi`; die res bly SQL. Dieselfde verbinding kan agtereenvolgens `BEGIN`, `COPY ... TO STDOUT` en `START_REPLICATION` uitvoer, ter ondersteuning van PG 19 se `CreateSubscription` en tablesync.

`START_REPLICATION` se teruggegee stroom word volgens `CopyBothResponse`, `CopyData`, `CopyDone` en `CommandComplete` gekodeer, terwyl `StandbyStatusUpdate`-boodskappe van die intekenende kant gelees word.

## Oortyd

Al vyf GUC's word deur `EffectiveTimeout::resolve(session, tenant, database, role)` bereken; elke laag neem die kleinste nie-nulwaarde. `0` beteken slegs dat dié laag nie ingestel is nie en kan nie die boonste limiet van 'n hoër laag uitskakel nie; daar is geen globale hardkopies vir die uitvoeringstyd nie.

| GUC | SQLSTATE | Vlak |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, word slegs tydens werklike slotwagting getel; wanneer dit gelyktydig met die instruksie verval, kry dit voorkeur |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Oortyd, kansellasie en verbindingsbreuk aktiveer almal eers `AbortToken` en roep daarna `abort_and_rollback()` aan om pessimistiese slotte en nie-gedoneerde transaksies vry te stel.

Die boonste limiete vir die huurder, databasis en rol word tydens aanmelding in die onveranderlike `SessionIdentity` geskryf; ná elke `SET` word hulle opnuut volgens hierdie limiete bereken. Geauthentiseerde verbindings wat agterna verlaagde metadata-limiete moet raaksien, moet weer aanmeld.

Die sessie stel ook `anydb.on_conflict_defer_autoid` (standaard `on`) beskikbaar, wat direk deur `SET`, `SHOW` en `RESET` beantwoord word.

## Inaktiewe verbindings

'n Sessie word gedehydrateer wanneer dit `ReadyForQuery('I')` is en beide lees- en skryfbufers leeg is:

- Die soket word saam met die kompakte `PgIdleSession` in `anydb_net::IdleConnPool` geplaas; dié struktuur is tot 112 grepe beperk, en autentiseringsinligting word deur `Rc<SessionIdentity>` gedeel sonder om die identiteit te kopieer;
- Geplaasde verbindings behou geen uitvoerdertake, tydskakelaars of aktiewe kansellasie-afregistrasies nie; slegs die kanselleerbron en 'n vaste-lengte-sleutel word in `IdleCancel` behou;
- `GucDelta` en `PrepTable` word met `Box` na behoefte aangehou; tydens diep slaap word hulle na `DehydratedOverlay` geserialiseer en tydens herstel weer ontsleutel;
- 'n Groftelike deurgang voer elke sekonde `idle_session_timeout` uit; wanneer dit 'n treffer lewer, word die verbinding teruggeneem en `FATAL 57P05` gestuur;
- Wanneer die verbinding weer leesbaar is, word dit uit die inaktiewe versameling teruggeneem, die uitvoerder heropen, GUC's en benoemde voorbereide stellings herstel, waarna boodskappe verder verwerk word. Die teruggawepad en sluitingspad gebruik steeds die lener se `StreamCfg` en val nie meer terug op die standaardkonfigurasie nie.

Lokale sokette het geen plaaspad nie; daarom word `ServerCfg.idle_park` outomaties vir hulle uitgeskakel en bly die sessie aktief.

## Kansellasie

Aktiewe verbindings bewaar 'n vaste-lengte-MAC van die sleutel in `CancelRegistry`. Protokol 3.0 gebruik 'n 4-grepe-sleutel, terwyl protokol 3.2 'n afgeleide 16-grepe-sleutel gebruik; al die verifikasies vind in konstante tyd plaas.

Inaktiewe verbindings behou geen `CancelRegistry`-inskrywing nie, slegs 'n geplaaste item met die kanselleerbron en vaste-lengte-sleutel: wanneer `CancelRequest` aankom, word die sleutel opnuut volgens `pid`, `conn_epoch` en protokolweergawe afgelei en vergelyk. Die kansellasie word deur `CancelHub` na die kern behoortend aan die verbinding gestuur en wek die wagende instruksie; geplaasde verbindings ontvang `57014` tydens die volgende deurgang en word gesluit.

## Oordragveiligheid

- `Disabled`: geen sertifikaat nie; `SSLRequest` antwoord met `N` en klarteks word aanvaar.
- `Allow`: dieselfde lener aanvaar sowel klarteks as TLS en ondersteun PG 17 se direkte TLS met `0x16`-begin en kernel-TLS-ontlading.
- `Require`: 'n klarteksverbinding antwoord met `28000`; die huurder se `require_tls` antwoord ook met `28000`.

SNI word deur die oordragintegrasiekomponent tydens `serve_conn` deurgegee. Die huidige lener in `pg/net` maak nie SNI beskikbaar nie; produksie-inlaat gebruik die standaardhuurder of `options`/saamgestelde rolname vir roeteplanning; vir toetsing word SNI direk deurgegee om die prioriteit te oorskry.

## Toetsing

Integrasietoetsing gebruik werklike TCP- en TLS-verbindings oor die terugloop en implementeer gesimuleerde uitvoerders vir drie SPI's:

- opstart, parameterstote, `user@tenant`, `options`, SNI, SCRAM en `28P01`;
- meervoudige stellings wat by 'n fout stop, volledige `ErrorResponse`-velde, die uitbreidingsnavraag se `'E'`-status en `Sync`-herstel, en `PortalSuspended`;
- 'n gemengde gebruik van SQL en repliseringsopdragte op dieselfde `replication=database`-verbinding;
- al vyf oortydlimiete, huurderlimiete en die oorslaan van nulwaardes, asook FATAL-sluitings;
- beide aktiewe en geplaaste paaie vir `CancelRequest`, foutiewe sleutels, en protokolle 3.0 en 3.2;
- plaas/terugwinning deur `IdleTcpSet`, herstel van GUC's en voorbereide stellings, en serialisering van die diepslaapbladsy;
- TLS-opgradering, direkte TLS en `Disabled` wat met `N` antwoord.

Uitvoer:

```text
cargo nextest run -p anydb_pg_server
```
