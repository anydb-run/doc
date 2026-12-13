# anydb_pg_server

anydb PostgreSQL 19 sesiju stāvokļu automāts: autentifikācijas pieteikšanās, SQL un replikācijas protokolu sadale, pieci laika limitu veidi, neaktivitātes savienojumu novietošana.

## Kādu problēmu tas atrisina

`pg/net` atbild tikai par baitu pārraidi un TLS rokasspiediena veikšanu, bet dzinējs nodrošina tikai SQL un replikācijas saskarnes; starp abiem vēl trūkst protokola stāvokļu automāta. Šis crate šo slāni papildina: tas parse `StartupMessage` par pieteikšanās pieprasījumu, pēc tenanta maršrutēšanas pabeidz SCRAM-SHA-256 autentifikāciju un pēc tam saskaņā ar sintaksi pārdala turpmākos ziņojumus `SqlSessionSpi` vai `ReplHandlerSpi`.

Sesija visu laiku paliek tajā `hio` kodolā, kurā tika pieņemts savienojums. Darbības laikā nav slēdžu starp kodoliem, atomāro skaitītāju vai kopīgas sesijas stāvokļa informācijas; neaktivitātes savienojumiem netiek saglabāti pat uzdevumi vai taimeri.

## Arhitektūra

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> tenanta, datubāzes un lomu metadati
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
    default_tenant: Some("acme".into()),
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

`StartupMessage` atbalsta `user`, `database`, `options`, `tenant` un `replication=database`.

Galvenajai versijai jābūt 3; ja sekundārā versija ir augstāka par 3.2, tiek izmantota 3.2 un vispirms tiek nosūtīts `NegotiateProtocolVersion`. Nezināmi sākuma parametri, kas sākas ar `_pq_.`, tiek atgriezti ar šo pašu ziņojumu, lai klients varētu noteikt, kuri protokola paplašinājumi netika pieņemti.

Tenanta avoti tiek parse prioritārā secībā:

1. TLS SNI `<tenant>.domain`;
2. `options -c tenant=...` vai `-c anydb.tenant=...`;
3. saliktā lomas vārds `<role>@<tenant>`;
4. noklusējuma tenanta vien-tenanta vai iestrādātās izvietošanas konfigurācijā.

`EngineAuthSpi` atgriež tenanta izolēto lomu, datubāzi un maksimālo laika limitu pēc atslēgas `(tenant_id, name)`; pēc tam tiek pārbaudīts `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)`, un pārsniegšanas gadījumā tiek atgriezts `53300`.

Autentifikācijai obligāti tiek izmantots SCRAM-SHA-256, un pārbaudes subvārds tiek ņemts no lomas `TenantRole.credential`. Ja lomas `rolvaliduntil` (`TenantRole.valid_until_us`) derīguma termiņš ir beidzies, tiek noraidīts ar `28P01`; klients pēc šīs atbildes nevar atšķirt nepareizu paroli no beidzies derīguma termiņa pieteikšanās datiem. Pēc veiksmīgas autentifikācijas secībā saskaņā ar PG 19 tiek nosūtīti `server_version=19.0`, `server_version_num=190000`, kodējums, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` un `is_superuser`, pēc tam — `BackendKeyData` un pirmais `ReadyForQuery`.

`SessionIdentity` tiek uzrakstīts vienreiz autentifikācijas laikā, un tā `Rc<SessionIdentity>` tiek kopīgots starp aktīvajām sesijām un novietotajām neaktivitātes sesijām; datubāzes vārds tajā ir vienkāršs vārds, kas atbilst katalogā esošajam `pg_database.datname`.

## Vaicājumu protokols

Vienkāršie vaicājumi tiek sadalīti pēc augstākā līmeņa semikoniem, izmantojot `anydb_parser` leksisko analizatoru, tāpēc semikoni citātu, dolāra atsauču, komentāru un ekranēto virkņu iekšienē netiek kļūdaini sadalīti. Kļūda vienā instrukcijā aptur turpmāko instrukciju izpildi.

Paplašinātie vaicājumi atbalsta `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` un `Sync`. Pēc kļūdas ziņojumi tiek ignorēti līdz `Sync`; ja `Execute` sasniedz `max_row`, tiek atgriezts `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` ārpus darījuma bloka atgriež `25001`, bet darījuma iekšienē nodod izpildītājam, lai saistītu snapshot ar visu klasteri.

## Replikācijas protokola sadale

`replication=database` savienojums netiek pilnībā nodots replikācijas slānim. Katrs vienkāršā vaicājuma fragments vispirms tiek pārbaudīts, vai tas ir replikācijas komanda: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` un tamlīdzīgi tiek nodoti `ReplHandlerSpi`, bet pārējie joprojām tiek apstrādāti kā SQL. Vienā un tajā pašā savienojumā secīgi var izpildīt `BEGIN`, `COPY ... TO STDOUT` un `START_REPLICATION`, nodrošinot saderību ar PG 19 `CreateSubscription` un tablesync.

`START_REPLICATION` atgrieztā straume tiek kodēta ar `CopyBothResponse`, `CopyData`, `CopyDone` un `CommandComplete`, vienlaikus nolasot no abonentpuses sūtītos `StandbyStatusUpdate`.

## Laiklimiti

Visus piecus GUC aprēķina funkcija `EffectiveTimeout::resolve(session, tenant, database, role)`, un katrs slānis izvēlas mazāko nenulles vērtību. `0` norāda tikai to, ka attiecīgajā slānī vērtība nav iestatīta, un tas nevar atspējot augstāka līmeņa ierobežojumu; globāls stingrs izpildlaika maksimums nav noteikts.

| GUC | SQLSTATE | Līmenis |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR; laiks tiek rēķināts tikai reālās bloķēšanas gaidīšanas laikā, un, ja termiņš beidzas vienlaikus ar statement, tam ir priekšroka |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Laiklimita pārsniegšana, pārtraukšana un savienojuma zaudēšana vispirms izraisa `AbortToken`, pēc tam tiek izsaukta `abort_and_rollback()`, lai atbrīvotu pesimistiskos bloķējumus un neizpildītās transakcijas.

Tenanta, datubāzes un lomas ierobežojumi pieteikšanās laikā tiek ierakstīti nemainīgajā `SessionIdentity`; pēc katra `SET` tie tiek pārrēķināti atbilstoši šiem ierobežojumiem. Lai autentificēts savienojums pamanītu pēc tam samazinātos metadatu ierobežojumus, tas ir jāpieslēdz no jauna.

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
- `Require`: nešifrētas pieslēgšanās gadījumā tiek atgriezta kļūda `28000`; arī tenanta `require_tls` atgriež `28000`.

SNI tiek ievadīts transporta integrācijas komponenta laikā funkcijā `serve_conn`. Pašlaik `pg/net` tīkla klausītājs SNI neatspoguļo; ražošanas pieslēguma punkti maršrutēšanu veic, izmantojot noklusējuma tenantu vai `options`/sarežģīto lomas nosaukumu; testos SNI var ievadīt tieši, pārrakstot prioritātes.

## Testēšana

integrācijas testos tiek izmantoti reāli TCP un TLS savienojumi ar cilpas adresi, kā arī simulēti izpildītāji trim SPI:

- palaišana, parametru strauja nosūtīšana, `user@tenant`, `options`, SNI, SCRAM un `28P01`;
- vairāku statement apstrādes pārtraukšana kļūdas gadījumā, pilnīgi `ErrorResponse` lauki, paplašinātā vaicājuma `'E'` stāvoklis un atjaunošana ar `Sync`, kā arī `PortalSuspended`;
- SQL un replikācijas komandu jaukta izpilde vienā un tajā pašā `replication=database` savienojumā;
- pieci laiklimiti, tenanta ierobežojumi, nulles vērtību apietie gadījumi un FATAL slēgšana;
- `CancelRequest` aktīvā un glabātā ceļa testēšana, nepareiza atslēga, protokola 3.0 un 3.2 versijas;
- `IdleTcpSet` glabāšana un atgūšana, GUC un sagatavoto statement atjaunošana, dziļās miega režīma lapas serializācija;
- TLS pāreja, tiešais TLS un `Disabled` atgrieztā `N`.

Izpilde:

```text
cargo nextest run -p anydb_pg_server
```
