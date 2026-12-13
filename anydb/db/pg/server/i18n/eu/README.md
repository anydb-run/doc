# anydb_pg_server

anydb-ren PostgreSQL 19 saio-egoera-makina: autentifikazioa bidezko saioa irekitzea, SQL eta erreplikazio-protokoloen banaketa, bost motatako denbora-muga eta lotura geldoak geldiaraztea.

## Zer arazo konpontzen du

`pg/net`-ek byteak bidaltzeko eta jasotzeko ardura du, baita TLS eskukadak egitekoa ere; motorrak SQL eta erreplikazio-interfazeak baino ez ditu eskaintzen, eta bien artean protokolo-egoeren makina bat falta da. Crate honek maila hori osatzen du: `StartupMessage`-a saioa irekitzeko eskaera gisa analizatzen du, arrendatzailearen bideratzearen bidez SCRAM-SHA-256 autentifikazioa amaitzen du, eta ondorengo mezuei sintaxiaren arabera `SqlSessionSpi` edo `ReplHandlerSpi` esleitzen die.

Saioa beti geratzen da lotura onartzen duen `hio` nukleo berean. Exekuzio-denboran ez da nukleoarteko blokeorik, atomikoetarik edo saio-egoera partekatunik; lotura geldoek ez dute ez taskarik ez timerik gordetzen.

## Arkitektura

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> arrendatzailearen, datu-basearen eta rol-metadatuak
      |
      +-- SqlSessionSpi      kontsulta sinpleak, kontsulta hedatuak, exekuzioa eta atzeraegitea
      +-- ReplHandlerSpi     replication=database aginduak eta CopyBoth fluxuak
```

`Server<S, R, A>` hiru SPI generikoak ditu: `S`-k SQL exekutatzen du, `R`-k erreplikazioa kudeatzen du, eta `A`-k saioa irekitzeko metadatuak analizatzen ditu eta lotura-kota egiaztatzen du. Gainera, `SessionOpenSpi`-k `S` eta `R` instantziak sortzen ditu autentifikazioa arrakastaz amaitu ondoren.

`Server::stat()`-ek nukleo honetako `ServerStat` bat itzultzen du; bertan `active()`-ek erregistratutako saioen kopurua adierazten du, eta `idle()`-ek geldiarazitako loturen kopurua. Biak `Cell` kontagailuak dira, eta reactor bereko kudeaketa-eremuko kodeak zuzenean irakur ditzake.

## Itxitura dotorea

`stop` seinalea jaso ondoren, onartze-taska irteten da, eta `Server::run`-ek honako hau egiten du:

1. lotura geldoen taulatik lotura bakoitza ateratzen du, `FATAL 57P01` (`terminating connection due to administrator command`) bidaltzen du, eta lotura ixten du eta haren atala askatzen du;
2. `ServerCfg::shutdown_grace`-ek ezarritako denboran (lehenetsiz 30 segundo) itxaroten du saio aktiboek amaitu arte;
3. denbora-muga igarota, oraindik erregistratuta dauden saioei `CancelRegistry::abort_all` deitzen die, exekutatzaileek atzera egitea eragiteko;
4. Saioek bi fotogramaren artean itxaron bitartean ere eteneko seinalea entzuten dute; beraz, itxiturak edo etenek irakurketa esnatu eta lehenik atzera egitea eragin dezakete. Blokeatuta geratzen diren saioak taskaren esku-hartzailearen bidez bertan behera uzten dira, itxurak ez duen amaigabeko itxaronik gertatzeko.

## Erabilera

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Nukleo bakoitzean behin sortzen da; CancelCfg aukeratua da, nukleoarteko CancelRequest-ak kudeatzeko.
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
  // listener-a deitzaileak net konfigurazioaren bidez lotzen du; ikus examples eta integrazio-probak.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg`-ek `Disabled`-a ziurtagiririk gabeko modu bihurtzen du, `SSLRequest`-i `N` erantzunez; `Require`-ren ukoak, berriz, hasierako paketearen fasean arte atzeratzen ditu, bezeroari zuzenean lotura eten beharrean `28000` itzultzeko aukera emanez.

## Abiaraztea eta saioa irekitzea

`StartupMessage`-ek `user`, `database`, `options`, `tenant` eta `replication=database` onartzen ditu.

Bertsio nagusia 3 izan behar da; bigarren bertsioa 3.2-tik gorakoa bada, 3.2-ra jaisten da, eta lehenik `NegotiateProtocolVersion` bidaltzen du. `_pq_.`-rekin hasten diren hasieratze-parametro ezezagunek mezu horren bidez itzultzen dute emaitza; bezeroak, horren arabera, protokolo-hedapenak onartu ez diren jakin dezake.

Arrendatzailearen iturriak lehentasunaren arabera analizatzen dira:

1. TLS SNI-ko `<tenant>.domain`;
2. `options -c tenant=...` edo `-c anydb.tenant=...`;
3. erabiltzaile-rolen izen konposatua, `<role>@<tenant>`;
4. arrendatzaile bakarreko edo txertatutako instalazioen konfigurazioko arrendatzaile lehenetsia.

`EngineAuthSpi`-k `(tenant_id, name)` arabera itzultzen ditu arrendatzailearen isolamenduko rolak, datu-baseak eta denbora-muga gehienak; ondoren, `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` egiaztatzen du, eta muga gaindituz gero `53300` itzultzen du.

Autentifikazioak beti SCRAM-SHA-256 erabiltzen du, eta egiaztapenaren azpikoa rolaren `TenantRole.credential`-etik dator. Rolaren `rolvaliduntil`-a (`TenantRole.valid_until_us`) iragana bada, `28P01` bidez ukatzen da; bezeroak ezin du horren bidez bereizi pasahitz okerra eta baliozkotasuna amaitutako fidagarritasuna. Arrakastaz amaituz gero, PG 19-ren ordenari jarraituz `server_version=19.0`, `server_version_num=190000`, kodetzea, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` eta `is_superuser` bidaltzen dira; ondoren, `BackendKeyData` eta lehen `ReadyForQuery` bidaltzen dira.

`SessionIdentity` behin bakarrik idazten da autentifikazioan, eta `Rc<SessionIdentity>` gisa partekatzen da saio aktiboaren eta saio geldiaraziaren artean; barruko datu-basearen izena izen arrunta da, eta direktoriotako `pg_database.datname`-arekin bat dator.

## Kontsulta-protokoloa

Kontsulta sinpleak goi-mailako semikolonaren arabera zatitzen dira; zatiketa `anydb_parser`-ren lexikagailuaren bidez egiten da, eta, beraz, ez dira oker zatitzen aingerietako, dolar-referentzietako, iruzkineko edo ihes-kateetako semikolonak. Esaldi bakar batean akatsa gertatuz gero, hurrengo esaldiak ez dira exekutatzen.

Kontsulta hedatuek `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` eta `Sync` onartzen dituzte. Akats baten ondoren, mezuei kasurik egin gabe jarraitzen da `Sync`-era arte; `Execute`-k `max_row` iristen denean, `PortalSuspended` itzultzen du.

`SET TRANSACTION SNAPSHOT '<id>'` aginduak `25001` itzultzen du transakzio-blokearen kanpoan; transakzioaren barruan, berriz, exekutatzaileari esleitzen zaio kluster osoko snapshot-a lotzeko ardura.

## Replikazioaren banaketa

`replication=database` konexioa ez da osorik erreplikazio-geruzara transferitzen. Kontsulta sinple bakoitzaren zatia lehenik egiaztatzen da erreplikazio-agindu bat den: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` eta antzekoak `ReplHandlerSpi`-ra sartzen dira; gainerakoak SQL gisa mantentzen dira. Konexio berean jarraian exekuta daitezke `BEGIN`, `COPY ... TO STDOUT` eta `START_REPLICATION`; horrek PG 19-ko `CreateSubscription` eta tablesync egokitzen ditu.

`START_REPLICATION`-ek itzultzen duen fluxua `CopyBothResponse`, `CopyData`, `CopyDone` eta `CommandComplete` bidez kodetzen da, eta aldi berean irakurtzen da harpidetza-aldeak bidalitako `StandbyStatusUpdate`.

## Denbora-muga

GUC bostak `EffectiveTimeout::resolve(session, tenant, database, role)` funtzioak kalkulatzen ditu; geruza bakoitzak zero ez den balio txikiena hartzen du. `0` balioak geruza horretan ezarpenik ez dagoela adierazten du soilik, eta ezin du goiko geruzaren muga desaktibatu; ez dago exekuzio-denborarako muga gogor globalik.

| GUC | SQLSTATE | Maila |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR; benetako blokeo-itxaronaldian bakarrik neurtzen da, eta statement-a amaitzean batera iristen bada, lehentasuna du |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Denbora-muga, kanporatzea eta deskonexioa gertatzean, lehenik `AbortToken` aktibatzen da, eta ondoren `abort_and_rollback()` deitzen da blokeo pentsatiboa eta konprometitu gabeko transakzioak askatzeko.

Arloaren, datu-basearen eta erabiltzaile-rolaren mugak saioa hastean idazten dira `SessionIdentity` aldaezinean; `SET` bakoitzaren ondoren, muga horien arabera berriz kalkulatzen dira. Autentifikatutako konexioek ondoren jaitsitako metadaten muga hauteman nahi badituzte, berriro saioa hasi behar dute.

Saioak, halaber, `anydb.on_conflict_defer_autoid` (lehenetsiz `on`) agerian jartzen du; `SET`, `SHOW` eta `RESET` bidez zuzenean erantzuten zaio.

## Konexio geldoak

Saioa deshidratatzen da `ReadyForQuery('I')` dagoenean eta irakurketa- eta idazketa-buferrak hutsik daudenean:

- socket-a eta `PgIdleSession` trinkoa `anydb_net::IdleConnPool`-ean gordetzen dira; egitura horrek gehienez 112 byte hartzen ditu, eta autentifikazio-informazioa `Rc<SessionIdentity>` bidez partekatzen da, identitatea kopiatu gabe;
- gordetako konexioek ez dute exekutorearen zereginik, timerrik edo jarduera-kanporatze-erregistrorik gordetzen; `IdleCancel`-ek soilik gordetzen ditu kanporatze-iturria eta luzera finkoko gakoa;
- `GucDelta` eta `PrepTable` `Box` bidez beharren arabera gordetzen dira; lo sakonean `DehydratedOverlay`-ra serializatzen dira, eta berreskuratzean berriz deskodetzen;
- segundo bakoitzean, eskaneo arin baten bidez `idle_session_timeout` exekutatzen da; bat datorrenean, konexioa berreskuratzen da eta `FATAL 57P05` bidaltzen da;
- konexioa berriro irakurgarri denean, multzo geldotik berreskuratzen da, exekutorea berriz irekitzen da, GUC-ak eta izendatutako prestaldipenak berreskuratzen dira, eta mezuak prozesatzen jarraitzen da. Berreskuratze- eta itxiera-bideek entzulearen `StreamCfg`-a erabiltzen dute, eta ez dira konfigurazio lehenetara itzultzen.

tokiko socket-ek ez dute gordetze-biderik; beraz, `ServerCfg.idle_park` automatikoki desgaitzen da haietarako, eta saioak aktibo jarraitzen du.

## Kanporatzea

konexio aktiboek `CancelRegistry`-n gordetzen dute gakoen luzera finkoko MAC-a. 3.0 protokoloak 4 byteko gakoa erabiltzen du, eta 3.2 protokoloak ondorioztatutako 16 byteko gakoa; egiaztapen guztiak denbora konstantean egiten dira.

gordetako konexioek ez dute `CancelRegistry`-ko sarrerarik gordetzen; kanporatze-iturria eta luzera finkoko gakoa dituen gordetze-sarrera bat baino ez dute gordetzen: `CancelRequest` iritsi ondoren, `pid`, `conn_epoch` eta protokoloaren bertsioaren arabera berriz ondorioztatzen eta alderatzen da. Kanporatzea `CancelHub` bidez bidaltzen da konexioaren nukleora, itxaronean dagoen statement-a esnatuz; gordetako konexioek, hurrengo eskaneamenduan, `57014` jasotzen dute eta itxi egiten dira.

## Transmisio-segurtasuna

- `Disabled`: ziurtagiririk gabe; `SSLRequest`-ek `N` erantzuten du, eta testu arrunta onartzen du.
- `Allow`: entzule berean testu arrunta eta TLS onartzen ditu; PG 17-ko zuzeneko TLSaren `0x16` hasiera eta nukleoaren TLS deskargatzea onartzen ditu.
- `Require`: testu arruntean hasitako konexioek `28000` erantzuten dute; arloaren `require_tls`-ak ere `28000` erantzuten du.

SNI transmisioaren integrazio-almadurak `serve_conn` denean transmititzen du. `pg/net`-eko uneko entzuleak ez du SNI agerian jartzen; ekoizpeneko sarrerek arlo lehenetsia edo `options`/rol konposatuaren izena erabiltzen dute bidalketa egiteko; probetan, SNI zuzenean transmitituz gero, lehentasuna gainidazten da.

## Proba

integrazio-probek benetako zirkulazio-sareko TCP eta TLS konexioak erabiltzen dituzte, eta hiru SPIetarako exekutore simulatuak implementatzen dituzte:

- hastapena, parametroen uholdea, `user@tenant`, `options`, SNI, SCRAM eta `28P01`;
- esaldi anitzeko akats baten ondorengo geldialdia, `ErrorResponse`-ren eremu osoa, `'E'` estatusa duen zabalkuntza-kontsulta eta `Sync` bidezko berreskuratzea, `PortalSuspended`;
- `replication=database` bidez SQL eta erreplikazio-aginduak konexio berean nahasten;
- bost denbora-muga, arloaren mugak eta zero-balioen saihestea, FATAL bidezko itxiera;
- `CancelRequest`-en bide aktibo eta gordetua, gakoen akatsak, 3.0 eta 3.2;
- `IdleTcpSet`-eko gordetzea/berreskuratzea, GUC-ak eta prestaldipenak berreskuratzea, lo sakoneko orriaren serializazioa;
- TLS eguneratzea, zuzeneko TLSa eta `Disabled`-ek `N` erantzutea.

Exekutatzea:

```text
cargo nextest run -p anydb_pg_server
```
