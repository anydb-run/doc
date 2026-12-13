# anydb_pg_server

Mashine ya hali ya mazungumzo ya PostgreSQL 19 ya anydb: kuthibitisha na kuingia, ugawaji wa mikataba ya SQL na ya utangamizi, aina tano za muda uliopita, na uwekaji wa viungo visivyotumika.

## Tatizo gani linatatuliwa

`pg/net` inahusika pekee na kutuma na kupokea baiti pamoja na mkanganio wa TLS; injini huonyesha pekee vifaa vya SQL na ya utangamizi; kati yao bado kuna tabaka moja la mashine ya hali ya mikataba. Crate hii hujaza tabaka hilo: huchanganua `StartupMessage` kuwa ombi la kuingia, hufikia uthibitishaji wa SCRAM-SHA-256 kupitia njia ya mteja, kisha inagawa ujumbe unaofuata kulingana na muundo wake kwa `SqlSessionSpi` au `ReplHandlerSpi`.

Mazungumzo hubaki daima kwenye kiini kilekile cha `hio` kilichopokea muunganisho. Wakati wa uendeshaji hakuna kufunga, kiasi cha atomiki wala hali ya mazungumzo zinazoshirikiwa zinazovuka viini; viungo visivyotumika havihifadhi hata jukumu wala taima.

## Muundo

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadeta ya mteja, hifadhidata, nafasi
      |
      +-- SqlSessionSpi      maombi rahisi, maombi ya kupanuliwa, utekelezaji na kurudisha nyuma
      +-- ReplHandlerSpi     amri za replication=database na mtiririko wa CopyBoth
```

`Server<S, R, A>` ina vigawo vitatu vya SPI: `S` hutekeleza SQL, `R` hudhibiti utangamizi, na `A` huchanganua metadeta ya kuingia na kuthibitisha idadi ya viungo. Pia, `SessionOpenSpi` huunda mifano ya `S` na `R` baada ya uthibitishaji kufanikiwa.

`Server::stat()` hurudulia `ServerStat` ya kiini hiki; ndiyo `active()` ni idadi ya mazungumzo yaliyosajiliwa na `idle()` ni idadi ya viungo vilivyowekwa; zote ni hesabu za `Cell`, hivyo kiungo cha usimamizi kwenye reactor ileile kinaweza kuzisoma moja kwa moja.

## Kuzimwa kwa ustadi

Baada ya `stop` kugusa, jukumu la kupokea linatoka; `Server::run` hufanya hivi kwa mfululizo:

1. Huchukua kila muunganisho kutoka kwenye orodha ya visivyotumika, hutuma `FATAL 57P01` (`terminating connection due to administrator command`), kisha hufunga na kutoa nafasi zake;
2. Husubiri kwa muda wa `ServerCfg::shutdown_grace` (kwa chaguo-msingi sekunde 30) ili mazungumzo yanayoendelea yakamilishe kazi zao;
3. Muda ukipita, huita `CancelRegistry::abort_all` kwa mazungumzo ambayo bado yamesajiliwa, ili waendeshe waturudishe nyuma;
4. Mazungumzo yanaposubiri kati ya fremu pia huhakikisha alama ya kughairiwa; hivyo kuzimwa au kughairiwa kunaweza kuamsha upakuzaji na kuanza kurudisha nyuma kwanza. Mazungumzo ambayo bado yamekwama hutolewa na kiashiria cha jukumu, kuhakikisha kuzimwa hakusubiri milele.

## Matumizi

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Kila kiini huundwa mara moja; CancelCfg ni hiari, hutumiwa kwa CancelRequest zinazovuka viini.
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
  // listener huambatishwa na mpiga ombi kwa kutumia usanidi wa net; tazama examples na majaribio ya ujumuishaji.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` hubadilisha `Disabled` kuwa "hakuna cheti, `SSLRequest` inarudisha `N`"; huahirisha ukataji wa `Require` hadi hatua ya pakiti ya kuanzisha, hivyo kuiruhusu kuirudishia mteja `28000` badala ya kuvunja muunganisho moja kwa moja.

## Uanzishaji na kuingia

`StartupMessage` inasaidia `user`, `database`, `options`, `tenant` na `replication=database`.

Toleo kuu lazima liwe 3; ikiwa toleo la pili ni zaidi ya 3.2, hushuka hadi 3.2 na kwanza kutuma `NegotiateProtocolVersion`. Vigezo vya kuanzisha visivyojulikana vinavyoanza na `_pq_.` pia hurudishwa kupitia ujumbe huu; mteja kulingana na hilo hubaini ni vipanuzi vipi vya mikataba havikubaliwi.

Chanzo cha mteja huchanganuliwa kwa mpangilio wa kipaumbele:

1. `<tenant>.domain` ya TLS SNI;
2. `options -c tenant=...` au `-c anydb.tenant=...`;
3. Jina la nafasi linalojumlisha `<role>@<tenant>`;
4. Mteja chaguo-msingi wa usanidi wa mteja mmoja au wa uwekaji wa ndani.

`EngineAuthSpi` hurudisha nafasi, hifadhidata na mipaka ya muda ya mtengano wa mteja kwa mujibu wa `(tenant_id, name)`; kisha huthibitisha `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` na kurudisha `53300` ikiwa kikomo kimevukwa.

Uthibitishaji hutumia SCRAM-SHA-256 daima; chaguo-msingi cha uthibitishaji hutolewa kutoka `TenantRole.credential` ya nafasi. Ikiwa `rolvaliduntil` ya nafasi (`TenantRole.valid_until_us`) imepitwa na wakati, pia hukataliwa kwa `28P01`; mteja hawezi kutofautisha kati ya nenosiri lisilo sahihi na uthibitishaji uliopita muda. Baada ya kufanikiwa, kwa mpangilio wa PG 19 hutumwa `server_version=19.0`, `server_version_num=190000`, msimbo, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` na `is_superuser`, kisha `BackendKeyData` na `ReadyForQuery` ya kwanza.

`SessionIdentity` huandikwa mara moja wakati wa uthibitishaji, na `Rc<SessionIdentity>` hushirikiwa kati ya mazungumzo yanayoendelea na yaliyowekwa; jina la hifadhidata lililo ndani ni jina la kawaida, linalolingana na `pg_database.datname` kwenye saraka.

## Mikataba ya maombi

Maombi rahisi hugawanywa kulingana na alama za semikolo za kiwango cha juu; ugawaji huo hutumia leksikari ya `anydb_parser`, hivyo semikolo zilizo ndani ya manukato, marejeo ya dola, maoni au tamthilia zilizoeiwa hazigawanywi kimakosa. Hitilafu moja inakomesha maombi yote yanayofuata.

Maombi ya kupanuliwa yanasaidia `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` na `Sync`. Baada ya hitilafu, ujumbe hupuuzwa hadi `Sync`; ikiwa `Execute` inafikia `max_row`, hurudisha `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` inaporodhewa nje ya kundi la shughuli hurudisha `25001`; ikiwa ndani ya shughuli, huipitishwa kwa waendeshe ili ihusishe snapshot ya klabu nzima.

## Ugawaji wa utangamizi

`replication=database` haipitishwi kama muunganisho mzima kwa tabaka la uigaji. Kila kipande rahisi cha ombi huchunguzwa kwanza ili kuamua kama ni amri ya uigaji: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` na kadhalika huingia `ReplHandlerSpi`, huku vingine vikibaki kuwa SQL. Muunganisho mmoja unaweza kutekeleza kwa mfululizo `BEGIN`, `COPY ... TO STDOUT` na `START_REPLICATION`, ili kuendana na `CreateSubscription` na tablesync za PG 19.

Mtiririko unaorudishwa na `START_REPLICATION` hupakiajiwa kwenye `CopyBothResponse`, `CopyData`, `CopyDone` na `CommandComplete`, huku `StandbyStatusUpdate` inayotumwa na upande wa usajili ikiwasomwa pia.

## Kutarajiwa umepita

GUC zote tano huhesabiwa kwa `EffectiveTimeout::resolve(session, tenant, database, role)`, na kila tabaka huchukua thamani ndogo zaidi isiyo sifuri. `0` inamaanisha tu kuwa tabaka hilo halijawekwa; haiwezi kuzima kikomo cha tabaka la juu, na hakuna kikomo kamili cha muda wa uendeshaji katika mfumo mzima.

| GUC | SQLSTATE | Kiwango |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, hupimwa wakati tu wa kusubiri kufuli, na inapokwisha wakati huohuo na statement, hupewa kipaumbele |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Kutarajiwa umepita, kufutwa na kuvunjika kwa muunganisho kote huanzisha kwanza `AbortToken`, kisha huiita `abort_and_rollback()` ili kuachia kufuli za kinzani na matranza yasiyokamilika.

Vikomo vya mwenyekiti, database na jukumu huandikwa wakati wa kuingia kwenye `SessionIdentity` isiyobadilika; baada ya kila `SET`, vikomo hivyo hupatikana upya kwa mujibu wa vikomo hivyo. Muunganisho uliothibitishwa unahitaji kuingia tena ili kuona mabadiliko ya baadaye ya vikomo vya metadeta.

Session pia hufichua `anydb.on_conflict_defer_autoid` (chaguo-msingi `on`), ambayo hujibiwa moja kwa moja kwa `SET`, `SHOW` na `RESET`.

## Muunganisho usio na shughuli

Session hujikunja wakati iko kwenye `ReadyForQuery('I')` na mabafu ya kusoma na upakiaji yakiwa matupu:

- Socket pamoja na `PgIdleSession` nyembamba huhifadhiwa kwenye `anydb_net::IdleConnPool`; muundo huu una kikomo cha baiti 112, na taarifa za uthibitishaji hushirikiwa kwa `Rc<SessionIdentity>` bila kunakili utambulisho;
- Muunganisho uliohifadhiwa haubaki na majukumu ya mtendaji, majeraha au usajili wa kufutwa kwa shughuli; katika `IdleCancel` hubaki tu chanzo cha kufuta na ufunguo wa urefu thabiti;
- `GucDelta` na `PrepTable` huhifadhiwa kwa `Box` kadiri inavyohitajika; wakati wa usingizi mzito, huhifadhiwa kama `DehydratedOverlay` na kurekebishwa wakati wa kurejesha;
- Kila sekunde, ukaguzi wa jumla hutekeleza `idle_session_timeout`; ukikuta muunganisho unaolingana, huuinua tena na kutuma `FATAL 57P05`;
- Muunganisho unapoweza kusomwa tena, huchukuliwa kutoka kwenye mkusanyiko wa yasiyo na shughuli, mtendaji hufunguliwa upya, GUC na majina ya maandalizi hurejeshwa, kisha ujumbe unaendelea kushughulikiwa. Njia za kuinua na kufunga zinaendelea kutumia `StreamCfg` ya msikilizaji, bila kurudi kwenye usanidi wa chaguo-msingi.

Socket za ndani hazina njia ya kuhifadhiwa, hivyo `ServerCfg.idle_park` huzizima moja kwa moja kwa ajili yake, na session hubaki ikiwa hai.

## Kufuta

Muunganisho hai huhifadhi MAC ya urefu thabiti ya ufunguo kwenye `CancelRegistry`. Kwa protokoli 3.0, hutumika ufunguo wa baiti 4; kwa protokoli 3.2, hutumika ufunguo wa baiti 16 uliotokana naye, na ukaguzi wote hufanywa kwa muda thabiti.

Muunganisho usio na shughuli haubaki na kipengele cha `CancelRegistry`, bali hubaki tu kipengele kilichohifadhiwa chenye chanzo cha kufuta na ufunguo wa urefu thabiti: `CancelRequest` inapofika, ufunguo hupatikana upya na kulinganishwa kwa kutumia `pid`, `conn_epoch` na toleo la protokoli. Ombi la kufuta hapelekwa kupitia `CancelHub` kwenye kiini ambacho muunganisho unamiliki, na kuamsha statement iliyokuwa ikisubiri; muunganisho uliohifadhiwa hupokea `57014` wakati wa ukaguzi unaofuata na kufungwa.

## Usalama wa uwasilishaji

- `Disabled`: Hakuna cheti; `SSLRequest` hujibu `N`, na maandishi ya kawaida yanakubalika.
- `Allow`: Msikilizaji mmoja hukubali maandishi ya kawaida na TLS kwa wakati mmoja, na kutoa msaada kwa mwanzo wa `0x16` wa TLS ya moja kwa moja ya PG 17 pamoja na upakuaji wa TLS wa kernel.
- `Require`: Uanzishaji kwa maandishi ya kawaida hujibu `28000`; `require_tls` ya mwenyekiti pia hujibu `28000`.

SNI hapelekwa na sehemu ya uunganishaji wa uwasilishaji wakati wa `serve_conn`. Msikilizaji wa sasa wa `pg/net` haufichui SNI; kwenye mlango wa uzalishaji, mwenyekiti wa chaguo-msingi au jina la `options`/la jukumu linalojumlisha hutumiwa kukamilisha uelekezaji; katika majaribio, SNI hapelekwa moja kwa moja ili kuzidi kipaumbele.

## Majaribio

Majaribio ya ujumuishaji hutumia muunganisho halisi wa TCP wa kuzunguka na TLS, na hutekeleza watendaji wa uigaji wa SPI tatu:

- Uanzishaji, miale ya ghafla ya vigezo, `user@tenant`, `options`, SNI, SCRAM na `28P01`;
- Kuwama kwa statement nyingi zinapokutana na hitilafu, ujanja kamili wa `ErrorResponse`, hali ya uchunguzi wa `E` na urejeshaji wa `Sync`, `PortalSuspended`;
- Kuchanganya SQL na amri za uigaji kwenye muunganisho mmoja kwa `replication=database`;
- Vikomo vitano vya muda, vikomo vya mwenyekiti na kupindukia thamani ya sifuri, kufungwa kwa FATAL;
- Njia mbili za `CancelRequest`—ya hai na iliyohifadhiwa, ufunguo usio sahihi, toleo 3.0 na 3.2;
- Kuhifadhiwa/kuinuliwa kwa `IdleTcpSet`, kurejesha GUC na maandalizi, na kuhifadhiwa kwenye ukurasa wakati wa usingizi mzito;
- Kuongezwa kwa TLS, TLS ya moja kwa moja na `Disabled` inayojibu `N`.

Kuendesha:

```text
cargo nextest run -p anydb_pg_server
```
