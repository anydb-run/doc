# anydb_pg_server

anydb PostgreSQL 19 sesiju stāvokļu automāts: autentifikācijas pieteikšanās, SQL un replikācijas protokolu sadale, pieci laika limitu veidi, neaktivitātes savienojumu novietošana.

## Kādu problēmu tas atrisina

`pg/net` atbild tikai par baitu pārraidi un saņemšanu, kā arī TLS sasaistes noslēgšanu; dzinējs atklāj tikai SQL un replikācijas saskarnes, un starp abiem vēl trūkst viena protokola stāvokļu automāta. Šis crate aizpilda šo trūkstošo slāni: tas `StartupMessage` parse pieteikšanās pieprasījumā, pēc organizācijas maršrutēšanas pabeidz SCRAM-SHA-256 autentifikāciju un turpmākos ziņojumus sintakses pamatā pārdala `SqlSessionSpi` vai `ReplHandlerSpi`.

Sesija visu laiku paliek tajā `hio` kodolā, kurā tika pieņemts savienojums. Darbības laikā nav slēdžu starp kodoliem, atomāro skaitītāju vai kopīgas sesijas stāvokļa informācijas; neaktivitātes savienojumiem netiek saglabāti pat uzdevumi vai taimeri.

## Arhitektūra

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> organizācijas, datubāzu un lomu metadati
      |
      +-- SqlSessionSpi      vienkāršie vaicājumi, paplašinātie vaicājumi, izpilde un atcelšana
      +-- ReplHandlerSpi     replication=database komandas un CopyBoth plūsmas
```

`Server<S, R, A>` ir trīs SPI vispārīgie parametri: `S` izpilda SQL, `R` apstrādā replikāciju, bet `A` parse pieteikšanās metadatus un pārbauda savienojumu kvotas. Turklāt `SessionOpenSpi` pēc veiksmīgas autentifikācijas izveido `S` un `R` instances.

`Server::stat()` atgriež šā kodola `ServerStat`, kurā `active()` ir reģistrēto sesiju skaits, bet `idle()` — novietoto neaktivitātes savienojumu skaits; abi ir `Cell` skaitītāji, kurus tajā pašā reaktora pārvaldības komponentē var nolasīt tieši.

## Gluda izslēgšana

Pēc `stop` trāpīšanas pieņemšanas uzdevums beidzas, un `Server::run` secīgi:

1. izņem katru savienojumu no neaktivitātes savienojumu tabulas, nosūta `FATAL 57P01` (`terminating connection due to administrator command`), pēc tam aizver un atbrīvo slotu;
2. gaida līdz `ServerCfg::shutdown_grace` (noklusējuma vērtība — 30 sekundes), lai aktīvās sesijas pabeigtu darbu;
3. pēc laika limitāta pārkāpšanas izsauc `CancelRegistry::abort_all` sesijām, kas joprojām ir reģistrētas, lai izpildītājs veiktu atcelšanu;
4. sesijas, kas gaida starp diviem kadriem, arī klausās pārtraukuma žetonus, tāpēc izslēgšana vai atcelšana var modināt lasīšanu un vispirms veikt atcelšanu; joprojām bloķētās sesijas pēc tam atceļ uzdevuma rokturis, nodrošinot, ka izslēgšana negaida bezgalīgi.

## Izmantošana

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Katrā kodolā tiek izveidots vienu reizi; CancelCfg ir opcionāls un paredzēts starpkodolu CancelRequest.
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
  // listener piesaista izsaukējs, izmantojot net konfigurāciju; skat. examples un integrācijas testus.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` pārveido `Disabled` par „bez sertifikāta, `SSLRequest` atgriež `N`", bet `Require` noraidīšanu atliek līdz sākuma paketes posmam, tādējādi klientam varot atgriezt `28000` nevis nekavējoties pārtraukt savienojumu.

## Sākšana un pieteikšanās

`StartupMessage` atbalsta `user`, `database`, `options`, `org` un `replication=database`.

Galvenajai versijai jābūt 3; ja sekundārā versija ir augstāka par 3.2, tiek izmantota 3.2 un vispirms tiek nosūtīts `NegotiateProtocolVersion`. Nezināmi sākuma parametri, kas sākas ar `_pq_.`, tiek atgriezti ar šo pašu ziņojumu, lai klients varētu noteikt, kuri protokola paplašinājumi netika pieņemti.

Organizācijas avots tiek noteikts prioritātes secībā:

1. TLS SNI `<org>.domain`;
2. `options -c org=...` vai `-c anydb.org=...`;
3. sarežģītais lomas nosaukums `<role>@<org>`;
4. Noklusējuma organizācija vienorgānizācijas vai iegultās izvietošanas konfigurācijā.

`EngineAuthSpi` pēc `(org_id, name)` atgriež organizācijas izolētās lomas, datubāzes un laika limitu augšējās robežas; tad tiek pārbaudīts `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)`, un, ja pārsniegts, atgriež `53300`.

Autentifikācijā fiksēti tiek izmantots SCRAM-SHA-256; pārbaudes verifikators nāk no lomas `OrgRole.credential`. Ja lomas `rolvaliduntil` (`OrgRole.valid_until_us`) derīguma termiņš ir beidzies, pieprasījums tiek noraidīts arī ar `28P01`; klients nevar uz tā pamata izšķirt, vai parole ir nepareiza, vai akreditācijas dati ir beigušies. Pēc veiksmīgas autentifikācijas secībā saskaņā ar PG 19 tiek nosūtīti `server_version=19.0`, `server_version_num=190000`, kodējums, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` un `is_superuser`, pēc tam — `BackendKeyData` un pirmais `ReadyForQuery`.

`SessionIdentity` tiek uzrakstīts vienreiz autentifikācijas laikā, un tā `Rc<SessionIdentity>` tiek kopīgots starp aktīvajām sesijām un novietotajām neaktivitātes sesijām; datubāzes vārds tajā ir vienkāršs vārds, kas atbilst katalogā esošajam `pg_database.datname`.

## Vaicājumu protokols

Vienkāršie vaicājumi tiek sadalīti pēc augstākā līmeņa semikoniem, izmantojot `anydb_parser` leksisko analizatoru, tāpēc semikoni citātu, dolāra atsauču, komentāru un ekranēto virkņu iekšienē netiek kļūdaini sadalīti. Kļūda vienā instrukcijā aptur turpmāko instrukciju izpildi.

Paplašinātie vaicājumi atbalsta `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` un `Sync`. Pēc kļūdas ziņojumi tiek ignorēti līdz `Sync`; ja `Execute` sasniedz `max_row`, tiek atgriezts `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` ārpus darījuma bloka atgriež `25001`, bet darījuma iekšienē nodod izpildītājam, lai saistītu snapshot ar visu klasteri.

## Replikācijas protokola sadale

`replication=database` savienojums netiek pilnībā nodots replikācijas slānim. Katrs vienkāršā vaicājuma fragments vispirms tiek pārbaudīts, vai tas ir replikācijas komanda: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` un tamlīdzīgi tiek nodoti `ReplHandlerSpi`, bet pārējie joprojām tiek apstrādāti kā SQL. Vienā un tajā pašā savienojumā secīgi var izpildīt `BEGIN`, `COPY ... TO STDOUT` un `START_REPLICATION`, nodrošinot saderību ar PG 19 `CreateSubscription` un tablesync.

`START_REPLICATION` atgrieztā straume tiek kodēta ar `CopyBothResponse`, `CopyData`, `CopyDone` un `CommandComplete`, vienlaikus nolasot no abonentpuses sūtītos `StandbyStatusUpdate`.

## Laiklimiti

Visus piecus GUC aprēķina `EffectiveTimeout::resolve(session, org, database, role)`, katrā slānī izvēloties mazāko nenulles vērtību. `0` nozīmē tikai to, ka attiecīgajā slānī vērtība nav iestatīta; tas nevar atspējot augstāka līmeņa augšējo robežu. Globāla izpildlaika stingra augšējā robeža nav.

| GUC | SQLSTATE | Līmenis |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR; laiks tiek rēķināts tikai reālās bloķēšanas gaidīšanas laikā, un, ja termiņš beidzas vienlaikus ar statement, tam ir priekšroka |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Laiklimita pārsniegšana, pārtraukšana un savienojuma zaudēšana vispirms izraisa `AbortToken`, pēc tam tiek izsaukta `abort_and_rollback()`, lai atbrīvotu pesimistiskos bloķējumus un neizpildītās transakcijas.

Organizācijas, datubāzes un lomas augšējās robežas pieteikšanās laikā tiek ierakstītas nemainīgajā `SessionIdentity`; pēc katra `SET` tiek pārrēķinātas, ņemot vērā šīs robežas. Ja autentificētajam savienojumam ir jāatpazīst pēc tam samazinātas metadatu robežas, tas jāpieslēdz no jauna.

Sesija atklāj arī `anydb.on_conflict_defer_autoid` (noklusējuma vērtība `on`), uz kuru tieši atbild `SET`, `SHOW` un `RESET`.

## Neaktīvie savienojumi

Sesija tiek dehidrēta, kad ir saņemts `ReadyForQuery('I')` un gan lasīšanas, gan rakstīšanas buferi ir tukši:

- sokets un kompaktais `PgIdleSession` tiek ievietots `anydb_net::IdleConnPool`; šīs struktūras lielums nepārsniedz 112 baitus, autentifikācijas informācija tiek koplietota ar `Rc<SessionIdentity>`, tādēļ identitāte netiek kopēta;
- glabātais savienojums neuzglabā izpildītāja uzdevumus, taimerus vai aktīvo pārtraukumu reģistrācijas; `IdleCancel` tiek saglabāts tikai pārtraukuma avots un fiksēta garuma atslēga;
- `GucDelta` un `PrepTable` tiek turēti ar `Box` pēc nepieciešamības; dziļas miega režīma laikā tie tiek serializēti kā `DehydratedOverlay` un atkodēti atjaunošanas brīdī;
- katru sekundi tiek veikta aptuvena skenēšana, lai izpildītu `idle_session_timeout`; trāpījuma gadījumā savienojums tiek atgūts un tiek nosūtīts `FATAL 57P05`;
- kad savienojums atkal kļūst gatavs lasīšanai, tas tiek paņemts no neaktivitātes kolekcijas, atkal tiek atvērts izpildītājs, atjaunoti GUC un vārdoti sagatavotie vaicājumi, pēc tam turpināta ziņojumu apstrāde. Atgūšanas un slēgšanas ceļi izmanto tīkla klausītāja `StreamCfg`, neatgriežoties pie noklusējuma konfigurācijas.

lokālajiem soketiem glabāšanas ceļš nav pieejams, tādēļ `ServerCfg.idle_park` tiem tiek automātiski atspējots un sesijas paliek aktīvas.

## Pārtraukšana

aktīvajos savienojumos `CancelRegistry` tiek glabāta fiksēta garuma atslēgas MAC. Protokola 3.0 versijā tiek izmantota 4 baitu atslēga, bet protokola 3.2 versijā — no tās iegūta 16 baitu atslēga; abos gadījumos pārbaude tiek veikta konstantā laikā.

neaktīvie savienojumi neuzglabā `CancelRegistry` ierakstu, bet tikai glabāšanas ierakstu ar pārtraukuma avotu un fiksēta garuma atslēgu: kad tiek saņemts `CancelRequest`, atslēga tiek atkārtoti iegūta un salīdzināta, izmantojot `pid`, `conn_epoch` un protokola versiju. Pārtraukums ar `CancelHub` tiek piegādats savienojumam piederošajam kodolam, modinot gaidošo statement; glabātais savienojums nākamās skenēšanas laikā saņem `57014` un tiek slēgts.

## Pārraides drošība

- `Disabled`: sertifikāti nav pieejami; `SSLRequest` atgriež `N` un tiek pieņemts nešifrēts teksts.
- `Allow`: tas pats tīkla klausītājs pieņem gan nešifrētu tekstu, gan TLS, nodrošinot saderību ar PG 17 tiešo TLS sākuma sekvenci `0x16` un kodola TLS atslodzi.
- `Require`: pieteikšanās nešifrētā veidā atgriež `28000`; organizācijas `require_tls` arī atgriež `28000`.

SNI pārraides integrācijas komponente ievada `serve_conn` izpildes laikā. Pašlaik `pg/net` klausītājs SNI neatklāj; ražošanas piekļuves punktā maršrutēšanai tiek izmantota noklusējuma organizācija vai `options`/sarežģītais lomas nosaukums; testos SNI tiek ievadīts tieši, lai pārrakstītu prioritātes.

## Testēšana

integrācijas testos tiek izmantoti reāli TCP un TLS savienojumi ar cilpas adresi, kā arī simulēti izpildītāji trim SPI:

- sākšana, parametru pēkšņās izmaiņas, `user@org`, `options`, SNI, SCRAM un `28P01`;
- vairāku statement apstrādes pārtraukšana kļūdas gadījumā, pilnīgi `ErrorResponse` lauki, paplašinātā vaicājuma `'E'` stāvoklis un atjaunošana ar `Sync`, kā arī `PortalSuspended`;
- SQL un replikācijas komandu jaukta izpilde vienā un tajā pašā `replication=database` savienojumā;
- pieci laika limiti, organizācijas augšējās robežas un nulles vērtību apekšana, FATAL aizvēršana;
- `CancelRequest` aktīvā un glabātā ceļa testēšana, nepareiza atslēga, protokola 3.0 un 3.2 versijas;
- `IdleTcpSet` glabāšana un atgūšana, GUC un sagatavoto statement atjaunošana, dziļās miega režīma lapas serializācija;
- TLS pāreja, tiešais TLS un `Disabled` atgrieztā `N`.

Izpilde:

```text
cargo nextest run -p anydb_pg_server
```
