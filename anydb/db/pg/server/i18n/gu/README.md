# anydb_pg_server

anydb નું PostgreSQL 19 સેશન સ્ટેટ મશીન: પ્રમાણિત લૉગિન, SQL અને રેપ્લિકેશન પ્રોટોકોલ વિભાજન, પાંચ પ્રકારના ટાઇમઆઉટ, નિષ્ક્રિય કનેક્શન પાર્કિંગ.

## કઈ સમસ્યા ઉકેલવામાં આવે છે

`pg/net` માત્ર બાઇટ્સના અદાન-પ્રદાન અને TLS હેન્ડશેક માટે જવાબદાર છે; એન્જિન માત્ર SQL અને રેપ્લિકેશન ઇન્ટરફેસ ઊભાં કરે છે, અને બંને વચ્ચે હજી પ્રોટોકોલ સ્ટેટ મશીનનો એક પાયો બાકી છે. આ crate આ પાયો પૂરો કરે છે: તે `StartupMessage` ને લૉગિન રિક્વેસ્ટમાં વિશ્લેષિત કરે છે, સંગઠન રૂટિંગ દ્વારા SCRAM-SHA-256 પ્રમાણિત કરે છે, અને ત્યારબાંનાં મેસેજને વ્યવહારિક ગોઠવણી મુજબ `SqlSessionSpi` અથવા `ReplHandlerSpi` ને મોકલે છે.

સેશન હંમેશાં કનેક્શન સ્વીકારે તે `hio` કોર પર જ રહે છે. રનટાઇમ દરમિયાન કોઈ ક્રોસ-કોર લૉક, એટોમિક કાઉન્ટર અથવા શેર થયેલ સેશન સ્ટેટ નથી; નિષ્ક્રિય કનેક્શન માટે ટાસ્ક કે ટાઇમર પણ રાખવામાં આવતા નથી.

## આર્કિટેક્ચર

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> સંગઠન, ડેટાબેસ, રોલ મેટાડેટા
      |
      +-- SqlSessionSpi      સાદા ક્વેરી, વિસ્તૃત ક્વેરી, એક્ઝિક્યુશન અને રોલબેક
      +-- ReplHandlerSpi     replication=database કમાન્ડ અને CopyBoth સ્ટ્રીમ
```

`Server<S, R, A>` ત્રણ SPI જેનરિક્સ ધરાવે છે: `S` SQL ચલાવે છે, `R` રેપ્લિકેશન સંભાળે છે, `A` લૉગિન મેટાડેટા વિશ્લેષિત કરીને કનેક્શન ક્વોટા ચકાસે છે. તેના ઉપરાંત `SessionOpenSpi` પ્રમાણિત સફળ થયા પછી `S` અને `R` ના ઇનસ્ટન્સ બનાવે છે.

`Server::stat()` વર્તમાન કોરનો `ServerStat` પાછો આપે છે, જેમાં `active()` નો અર્થ નોંધાયેલા સેશનની સંખ્યા છે અને `idle()` નો અર્થ પાર્ક કરેલા કનેક્શનની સંખ્યા છે; બંને `Cell` કાઉન્ટર છે, તેથી એક જ રિએક્ટર પરના વ્યવસ્થાપકને સીધું વાંચી શકાય છે.

## સૂરક્ષિત શટડાઉન

`stop` મેચ થયા પછી અક્સેપ્ટ ટાસ્ક બહાર નીકળે છે, અને `Server::run` ક્રમશ: નીચે મુજબ કાર્ય કરે છે:

1. નિષ્ક્રિય કનેક્શન ટેબલમાંથી દરેક કનેક્શન કાઢીને `FATAL 57P01` (`terminating connection due to administrator command`) મોકલે છે, ત્યારબાં કનેક્શન બંધ કરીને સ્લૉટ મુક્ત કરે છે;
2. `ServerCfg::shutdown_grace` (ડિફૉલ્ટ 30 સેકન્ડ) ની અંદર સક્રિય સેશન પૂર્ણ થવાની રાહ જુએ છે;
3. ટાઇમઆઉટ પછી હજી નોંધાયેલા સેશન પર `CancelRegistry::abort_all` કૉલ કરીને એક્ઝિક્યુટરને રોલબેક કરાવે છે;
4. સેશન બે ફ્રેમ વચ્ચે રાહ જોતી વખતે પણ અબોર્ટ ટૉકન માટે લિસન કરે છે, તેથી શટડાઉન કે કેન્સલિંગથી વાંચનને જાગૃત કરીને પહેલાં રોલબેક કરી શકાય છે; હજી પણ બ્લોક થયેલા સેશનને ટાસ્ક હેન્ડલ વડે કેન્સલ કરવામાં આવે છે, જેથી શટડાઉન અનંતકાળ સુધી રાહ ન જોતું હોય.

## વાપરવું

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// દરેક કોર પર એક વાર બંધવું; CancelCfg વૈકલ્પિક છે, ક્રોસ-કોર CancelRequest માટે વપરાય છે.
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
  // listener ને કૉલરે net કન્ફિગરેશન વડે બાઈન્ડ કરે છે; examples અને ઇન્ટિગ્રેશન ટેસ્ટ જુઓ.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` માં `Disabled` એટલે "કોઈ સર્ટિફિકેટ નહીં, `SSLRequest` ને `N` પાછું મોકલવું"; `Require` નો અસ્વીકાર સ્ટાર્ટઅપ પેકેજના તબક્કા સુધી રોકી રાખવામાં આવે છે, જેથી ક્લાયન્ટને સીધું કનેક્શન તોડવાને બદલે `28000` કૉડ મોકલી શકાય.

## સ્ટાર્ટઅપ અને લૉગિન

`StartupMessage` માં `user`, `database`, `options`, `org` અને `replication=database` ની સમર્થન છે.

મેઇન વર્ઝન 3 જ હોવું જોઈએ; સબ-વર્ઝન 3.2 કરતાં વધારે હોય તો તે 3.2 પર ફીટ થાય છે અને પહેલાં `NegotiateProtocolVersion` મોકલવામાં આવે છે. `_pq_.` થી શરૂ થતા અજાણ્યા સ્ટાર્ટઅપ પેરામીટર પણ સમાન રીતે તે જ મેસેજ દ્વારા પાછા મોકલાય છે, જેના આધારે ક્લાયન્ટ નક્કી કરી શકે છે કે કયા પ્રોટોકોલ એક્સ્ટેનશન સ્વીકાર્યાં નથી.

સંગઠનનો સ્રોત પ્રાથમિકતાના ક્રમ મુજબ વિશ્લેષિત થાય છે:

1. TLS SNI માંથી `<org>.domain`;
2. `options -c org=...` અથવા `-c anydb.org=...`;
3. સંયુક્ત રોલ નામ `<role>@<org>`;
4. એકલ સંગઠન અથવા ઇમ્બેડેડ ડિપ્લોયમેન્ટ કન્ફિગમાં ડિફૉલ્ટ સંગઠન.

`EngineAuthSpi` `(org_id, name)` અનુસાર સંગઠન-આઇસોલેટેડ રોલ, ડેટાબેસ અને ટાઇમઆઉટની મર્યાદા પાછી આપે છે; ત્યારબાં તે `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)` ચકાસે છે અને મર્યાદા પાર થાય તો `53300` કૉડ પાછો આપે છે.

પ્રમાણિત કરવામાં હંમેશાં SCRAM-SHA-256 વપરાય છે અને વેરિફિકેશન શંકય રોલના `OrgRole.credential` માંથી મેળવવામાં આવે છે. રોલનું `rolvaliduntil` (`OrgRole.valid_until_us`) સમયસીમા પૂરી થઈ ગઈ હોય તો પણ `28P01` કૉડ સાથે અસ્વીકાર થાય છે; ક્લાયન્ટ આ આધારે પાસવર્ડની ભૂલ અને ક્રેડન્શિયલની સમયસીમા પૂરી થવા વચ્ચેનો તફાવત જોખી શકતો નથી. સફળતા પછી PG 19 ના ક્રમ મુજબ `server_version=19.0`, `server_version_num=190000`, એન્કોડિંગ, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` અને `is_superuser` મોકલવામાં આવે છે, ત્યારબાં `BackendKeyData` અને પહેલું `ReadyForQuery` મોકલવામાં આવે છે.

`SessionIdentity` પ્રમાણિત સમયે એક જ વાર લખવામાં આવે છે અને સક્રિય સેશન અને પાર્ક કરેલા સેશન વચ્ચે `Rc<SessionIdentity>` તરીકે શેર કરવામાં આવે છે; તેમાંનું ડેટાબેસનું નામ બલ્કેટ નામ છે, જે કેટલૉગમાં રહેલા `pg_database.datname` સાથે સમાન છે.

## ક્વેરી પ્રોટોકોલ

સાદા ક્વેરીને ટોપ-લેવલ સેમિકોલન પર વિભાજિત કરવામાં આવે છે. આ વિભાજનમાં `anydb_parser` નો લેક્સર વપરાય છે, તેથી ક્વોટ્સ, ડૉલર રેફરન્સ, કમેન્ટ અને એસ્કેપ્ડ સ્ટ્રિંગમાં રહેલા સેમિકોલન ખોટી રીતે વિભાજિત થતા નથી. કોઈ એક નિયમમાં ભૂલ થાય તો ત્યારબાંનાં નિયમોનું નિષ્ણેપન બંધ થાય છે.

વિસ્તૃત ક્વેરીમાં `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` અને `Sync` ની સમર્થન છે. ભૂલ થયા પછી `Sync` સુધીના મેસેજ અવગણવામાં આવે છે; `Execute` માં `max_row` મર્યાદા પૂરી થાય તો `PortalSuspended` પાછું મોકલવામાં આવે છે.

`SET TRANSACTION SNAPSHOT '<id>'` ટ્રાન્ઝેક્શન બ્લૉકની બહાર હોય તો `25001` પાછું આપે છે; ટ્રાન્ઝેક્શનની અંદર હોય તો તે એક્ઝિક્યુટરને સોંપીને સંપૂર્ણ ક્લસ્ટર સ્નેપશૉટ સાથે સંલૉક કરવામાં આવે છે.

## રેપ્લિકેશન વિભાજન

`replication=database` કનેક્શન સંપૂર્ણપણે રિપ્લિકેશન સ્તરે સોંપવામાં આવતું નથી. દરેક સરળ ક્વેરી ફ્રેગમેન્ટ પ્રથમ તપાસે છે કે તે રિપ્લિકેશન કમાન્ડ છે કે નહીં: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` વગેરે `ReplHandlerSpi` માં પ્રવેશ કરે છે, બાકીના SQL જ રહે છે. એક જ કનેક્શન ક્રમથી `BEGIN`, `COPY ... TO STDOUT` અને `START_REPLICATION` ચલાવી શકે છે, PG 19 ના `CreateSubscription` અને tablesync ને અનુરૂપીકરણ સાથે.

`START_REPLICATION` દ્વાારા પ્રાપ્ત સ્ટ્રીમ `CopyBothResponse`, `CopyData`, `CopyDone` અને `CommandComplete` પ્રમાણે કોડ થયેલો છે, સાથે જ સબ્સ્ક્રિપ્શન તરફથી મોકલવામાં આવેલો `StandbyStatusUpdate` વાંચાય છે.

## કાઇ

પાંચેય GUC `EffectiveTimeout::resolve(session, org, database, role)` દ્વાારે ગણવામાં આવે છે, દરેક સ્તર સૌથી નાનું non-zero મૂલ્ય લે છે. `0` માત્ર સૂચવે છે કે તે સ્તરે સેટ કરવામાં આવ્યું નથી, ઉપરના સ્તરની મર્યાદા રદ કરી શકાતી નથી; કોઈ વ્યાપક runtime hard cap નથી.

| GUC | SQLSTATE | સ્તર |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, ફક્ત વાસ્તવિક લૉક પ્રતિકષા દરમિયાન ગણતરી, statement સાથે એકસાથે સમાપ્ત થાય ત્યારે પ્રાધાન્ય |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

કાઇ, રદ અને કનેક્શન તૂટવા બધા પ્રથમ `AbortToken` ટ્રિગર કરે છે, પછી `abort_and_rollback()` કૉલ કરી pessimistic લૉક અને અપ્રકૃત transaction મુક્ત કરે છે.

organization, database અને role ની મર્યાદાઓ લૉગિન દરમિયાન અવિનશ્વ `SessionIdentity` માં લખાય છે; દરેક `SET` પછી આ મર્યાદાઓ પ્રમાણે ફરી solve થાય છે. પ્રમાણિત કનેક્શનને પછીથી ઘટાડેલી metadata મર્યાદાઓ ઓળખવા માટે ફરી લૉગિન કરવું પડે.

સેશન `anydb.on_conflict_defer_autoid` (ચોગલે `on`) પણ પ્રદાન કરે છે, જે `SET`, `SHOW`, `RESET` દ્વાારા સીધો જવાબ મળે છે.

## ઇડલ કનેક્શન

સેશન `ReadyForQuery('I')` હોય અને read/write બફર ખાલી હોય ત્યારે dehydration થાય છે:

- socket અને સંકોચિત `PgIdleSession` `anydb_net::IdleConnPool` માં park થાય છે; આ structure ની મર્યાદા 112 બાઇટ છે, authentication માહિતી `Rc<SessionIdentity>` દ્વાારા શેર કરવામાં આવે છે, identity કોપી થતું નથી;
- parked કનેક્શન executor tasks, timers કે active cancel registrations રાખતું નથી, ફક્ત `IdleCancel` માં abort source અને fixed-length key રાખે છે;
- `GucDelta` અને `PrepTable` `Box` દ્વાારા જરૂર પ્રમાણે રાખવામાં આવે છે; deep sleep દરમિયાન `DehydratedOverlay` માં serialize થાય છે, recover સમયે ફરી decode થાય છે;
- દર સેકન્ડે એકવાર coarse scan `idle_session_timeout` ચલાવે છે, hit થયા પછી કનેક્શન ફરી પ્રાપ્ત કરીને `FATAL 57P05` મોકલે છે;
- કનેક્શન ફરી readable થાય ત્યારે idle set માંથી પ્રાપ્ત કરવામાં આવે છે, executor ફરી ખોલવામાં આવે છે, GUC અને named prepared statements પુનઃસ્થાપિત થાય છે, પછી મેસેજ પ્રોસેસિંગ ચાલુ રહે છે. પ્રાપ્તિ અને close pathway listener ના `StreamCfg` ને અનુસરે છે, ડિફોલ્ટ config પર પાછું જવાનું નથી.

લોકલ socket માટે parking pathway નથી, તેથી `ServerCfg.idle_park` તે માટે સ્વચાલિત રીતે bandh છે, સેશન active રહે છે.

## રદ

active કનેક્શન `CancelRegistry` માં key નું fixed-length MAC સાચવે છે. protocol 3.0 માં 4-બાઇટ key વાપરવામાં આવે છે, protocol 3.2 માં derived 16-બાઇટ key વાપરવામાં આવે છે, સંપૂર્ણ validation constant time માં થાય છે.

idle કનેક્શન `CancelRegistry` entry રાખતું નથી, ફક્ત abort source અને fixed-length key વાળું એક parked entry રાખે છે: `CancelRequest` પહોંચ્યા પછી `pid`, `conn_epoch` અને protocol version પ્રમાણે ફરી derive કરીને compare કરવામાં આવે છે. cancel `CancelHub` દ્વાારા કનેક્શનના માલિક core પર deliver થાય છે, રાહ જોતા statements જાગે; parked કનેક્શન આગળની scan દરમિયાન `57014` પ્રાપ્ત કરીને bandh થાય છે.

## transport સુરક્ષા

- `Disabled`: કોઈ certificate નથી, `SSLRequest` પર `N` ફરી મળે છે, plaintext સ્વીકારાય છે.
- `Allow`: એક જ listener પર plaintext અને TLS બંને સ્વીકારાય છે, PG 17 direct TLS ની `0x16` શરૂઆત અને kernel TLS offload સપોર્ટ થાય છે.
- `Require`: plaintext start પર `28000` ફરી મળે છે; organization ની `require_tls` પણ `28000` ફરી આપે છે.

SNI transport integration દ્વાારા `serve_conn` સમયે pass કરવામાં આવે છે. `pg/net` ના વર્તમાન listeners SNI expose કરતા નથી, production entry ડિફોલ્ટ organization અથવા `options`/composite role name વાપરી routing પૂર્ણ કરે છે; tests માં SNI સીધો pass કરીને priority કવર કરવામાં આવે છે.

## પરીક્ષણ

integration tests વાસ્તવિક loopback TCP અને TLS connections વાપરે છે, અને ત્રણ SPI ના mock executors અંવયે કરે છે:

- startup, parameter burst, `user@org`, `options`, SNI, SCRAM અને `28P01`;
- multi-statement error stop, સંપૂર્ણ `ErrorResponse` fields, extended query `'E'` status અને `Sync` recovery, `PortalSuspended`;
- `replication=database` એક જ કનેક્શન પર SQL અને replication commands નો mix;
- પાંચ timeouts, organization મર્યાદાઓ અને zero-value bypass, FATAL bandh;
- `CancelRequest` ની active અને parked બે pathways, ખોટો key, 3.0 અને 3.2;
- `IdleTcpSet` park/reclaim, GUC અને prepared statements recovery, deep sleep page serialization;
- TLS upgrade, direct TLS અને `Disabled` પર `N` ફરી મળવું.

ચલાવો:

```text
cargo nextest run -p anydb_pg_server
```
