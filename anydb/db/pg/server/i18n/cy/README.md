# anydb_pg_server

Cyflwr peiriant sesiwn PostgreSQL 19 anydb: dilysiad mewngofnodi, gwahanu protocolau SQL a chofnodi, pum math o amseroedd terfyn, a pharcio cysylltiadau diweithred.

## Pa broblem sy'n cael ei datrys

Mae `pg/net` yn gyfrifol am anfon a derbyn byciau a llawshafnau TLS yn unig; mae'r peiriant yn datgelu rhyngwynebau SQL a chofnodi yn unig; rhwng y ddau y mae angen haen ychwanegol o beiriant cyflwr protocol. Mae'r crate hwn yn cwblhau'r haen hon: mae'n dadansoddi `StartupMessage` yn gais mewngofnodi, yn cwblhau dilysiad SCRAM-SHA-256 drwy lwybr tenant, ac yna'n dosbarthu negeseuon dilynol i `SqlSessionSpi` neu `ReplHandlerSpi` yn ôl eu gramer.

Mae'r sesiwn yn aros ar y craidd `hio` a dderbyniodd y cysylltiad drwy'r cyfan. Nid oes cloeon traws-graidd, mesurau atomig na chyflwr sesiwn a rennir yn ystod gweithrediad; nid yw cysylltiadau diweithred yn cadw tasgau na thimerau chweil.

## Bensaernïaeth

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadata tenant, cronfa ddata a rôl
      |
      +-- SqlSessionSpi      ymholiadau syml, ymholiadau estynedig, gweithredu a dadwneud
      +-- ReplHandlerSpi     gorchymyn replication=database a ffrydiau CopyBoth
```

Mae `Server<S, R, A>` yn generig dros dri SPI: mae `S` yn gweithredu SQL, mae `R` yn trin cofnodi, ac mae `A` yn dadansoddi metadata mewngofnodi ac yn gwirio cotâ cysylltiad. Hefyd, mae `SessionOpenSpi` yn creu enghreifftiau o `S` a `R` ar ôl dilysiad llwyddiannus.

Mae `Server::stat()` yn dychwelyd `ServerStat` ar gyfer y craidd hwn, lle mae `active()` yn nifer y sesiynau cofrestredig a `idle()` yn nifer y cysylltiadau parcio; mae'r ddau yn gyfrifon `Cell`, a gall y rhaglen reoli ar yr un reactor ddarllen y rhain yn uniongyrchol.

## Cau'n elegantaidd

Pan fydd `stop` yn cael ei daro, mae'r tasg dderbyn yn cymryd i lawr, ac mae `Server::run` yn:

1. cymryd pob cysylltiad o'r tabl diweithred, anfon `FATAL 57P01` (`terminating connection due to administrator command`), a'u cau a rhyddhau'r slotiau;
2. arhosos am sesiynau gweithredol i gwblhau o fewn `ServerCfg::shutdown_grace` (30 eiliad yn ddiofyn);
3. ar ôl yr amser terfyn, galw `CancelRegistry::abort_all` ar gyfer sesiynau sy'n dal wedi'u cofrestru, fel bod y gweithredydd yn dadwneud;
4. Pan fydd sesiynau'n aros rhwng fframiau, maent hefyd yn gwrando ar ddynodiadau diddymu, felly gall cau neu diddymu eu gwybu i ddarllen a dadwneud yn gyntaf; mae sesiynau sy'n dal wedi'u blocio yn cael eu canslo gan y drin tasg, gan sicrhau nad yw cau'n aros yn anfeidrol.

## Defnydd

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Caiff ei lunio unwaith am bob craidd; mae CancelCfg yn dewisol, ar gyfer CancelRequest traws-graidd.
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
  // Mae'r galwr yn rhwymo'r `listener` gan ddefnyddio cyfluniad net, gweler yr enghreifftiau a'r profion integreiddio.
  let _ = (server, listener, open);
}
```

Mae `ServerCfg::listener_cfg` yn troi `Disabled` yn "dim tystysgrif, `SSLRequest` yn dychwelyd `N`", ac yn ohirio gwrthod `Require` nes y cam pecyn cychwyn, fel y gellir dychwelyd `28000` i'r cleient yn hytrach na chaeu'r cysylltiad yn syth.

## Cychwyn a mewngofnodi

Mae `StartupMessage` yn cefnogi `user`, `database`, `options`, `tenant` a `replication=database`.

Rhaid i'r fersiwn brif fod yn 3; os yw'r fersiwn isaf yn uwch na 3.2, mae'n disgyn i 3.2 ac yn anfon `NegotiateProtocolVersion` yn gyntaf. Mae paramedrau cychwyn anhysbys sy'n dechrau ag `_pq_.` hefyd yn cael eu dychwelyd drwy'r neges hon, fel y gall y cleient benderfynu pa estyniadau protocol nad ydynt wedi'u derbyn.

Dadansoddir tarddiad y tenant yn ôl blaenoriaeth:

1. `<tenant>.domain` o SNI TLS;
2. `options -c tenant=...` neu `-c anydb.tenant=...`;
3. enw rôl cyfansawdd `<role>@<tenant>`;
4. tenant rhagosod cyfluniad un-tenant neu osodiad mewnblanedig.

Mae `EngineAuthSpi` yn dychwelyd y rôl, y cronfa ddata a'r terfyn amseroedd ar gyfer y tenant yn ôl `(tenant_id, name)`; yna mae'n gwirio `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)`, ac os yw'n fwy na'r terfyn, mae'n dychwelyd `53300`.

Mae dilysiad yn defnyddio SCRAM-SHA-256 yn barhaus, a'r is-ddilysydd yn dod o `TenantRole.credential` y rôl. Os yw `rolvaliduntil` (`TenantRole.valid_until_us`) y rôl wedi'i rhagori, mae'n gwrthod hefyd gyda `28P01`; ni all y cleient wahaniaethu rhwng cyfrinair anghywir a chredydau wedi'u rhagori. Ar ôl llwyddiant, mae'n anfon `server_version=19.0`, `server_version_num=190000`, yr amgodiad, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` a `is_superuser` yn ôl trefn PG 19, ac yna `BackendKeyData` a'r `ReadyForQuery` cyntaf.

Mae `SessionIdentity` yn cael ei ysgrifennu unwaith yn ystod dilysiad, ac yn cael ei rannu rhwng sesiynau gweithredol a pharcio fel `Rc<SessionIdentity>`; mae enw'r cronfa ddata ynddo yn enw noeth, yn gyson â `pg_database.datname` yn y catalog.

## Protocol ymholiadau

Mae ymholiadau syml yn cael eu rhannu yn ôl pwyntiau-semiton ar lefel uchaf, gan ddefnyddio'r leksigwr `anydb_parser`; felly ni chaiff pwyntiau-semiton mewn dyfynodau, cyfeiriadau doler, sylwadau a strigau wedi'u trosglwyddo eu rhannu'n anghywir. Os yw un frawddeg yn methu, mae'r gweddill yn cael eu stopio.

Mae ymholiadau estynedig yn cefnogi `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` a `Sync`. Ar ôl camgymeriad, mae negeseuon yn cael eu hanwybyddu nes `Sync`; pan fydd `Execute` yn cyrraedd `max_row`, mae'n dychwelyd `PortalSuspended`.

Mae `SET TRANSACTION SNAPSHOT '<id>'` y tu allan i floc trafodiad yn dychwelyd `25001`, ac y tu mewn i floc trafodiad yn cael ei drosglwyddo i'r gweithredydd i gysylltu snapshot y clwstwr cyfan.

## Gwahanu cofnodi

Nid yw cysylltiad gyda `replication=database` yn cael ei drosglwyddo'n gyfan gwbl i'r haen atgynhyrchu. Ar gyfer pob darn syml o ymholiad, gwirir yn gyntaf a yw'n gorchymyn atgynhyrchu: mae `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` ac ati yn mynd i mewn i `ReplHandlerSpi`, tra bod y gweddill yn aros yn SQL. Gall yr un cysylltiad weithredu `BEGIN`, `COPY ... TO STDOUT` a `START_REPLICATION` yn olynol, gan addasu i `CreateSubscription` a tablesync yn PG 19.

Mae'r llif a ddychwelir gan `START_REPLICATION` yn cael ei godio fel `CopyBothResponse`, `CopyData`, `CopyDone` a `CommandComplete`, tra'n darllen ar yr un pryd `StandbyStatusUpdate` a anfonir gan y llonydd.

## Amseroedd terfyn

Mae'r pum GUC i gyd yn cael eu cyfrifo gan `EffectiveTimeout::resolve(session, tenant, database, role)`, gan gymryd y gwerth lleiaf nad yw'n sero ym mhob haen. Mae `0` yn golygu dim ond nad yw'r haen honno wedi'i gosod, ac ni all ddileu'r terfyn uchaf o'r haen uwch; nid oes terfyn uchaf caled ar lefel y rhaglen gyfan.

| GUC | SQLSTATE | Lefel |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, dim ond yn ystod yr adeg pan fo arogl yn aros y caiff ei amseru; pan fydd yn dod i ben ar yr un pryd â'r gorchymyn, caiff flaenoriaeth |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Pan fydd amser terfyn, canslo neu ddatgysylltu'n digwydd, mae `AbortToken` yn cael ei sbarduno yn gyntaf, ac yna caiff `abort_and_rollback()` ei alw i ryddhau aroglau pesimistaidd a thrafodion heb eu cyflwyno.

Mae terfynau uchaf y tenant, y gronfa ddata a'r rôl yn cael eu hysgrifennu i `SessionIdentity` annewidiol wrth fewngofnodi; ar ôl pob `SET`, cânt eu hailgyfrifo yn ôl y terfynau hyn. Er mwyn i gysylltiadau wedi'u dilysu sylweddoli gostyngiadau wedi'u gwneud ar ôl hynny yn y terfynau metaddata, rhaid iddynt ailfewngofnodi.

Mae'r sesiwn hefyd yn datgelu `anydb.on_conflict_defer_autoid` (yn ddiofyn `on`), a atebir yn uniongyrchol gan `SET`, `SHOW` a `RESET`.

## Cysylltiadau gwag

Mae'r sesiwn yn cael ei ddat-hydradu pan fydd yn `ReadyForQuery('I')` ac mae'r byfferiadau darllen a ysgrifennu'n wag:

- Mae'r soced a'r `PgIdleSession` cydlyn yn cael eu parcio yn `anydb_net::IdleConnPool`; mae'r strwythur hwn yn gyfyngedig i 112 bait, ac mae gwybodaeth dilysu yn cael ei rhannu drwy `Rc<SessionIdentity>` heb gopïo'r hunaniaeth;
- Nid yw cysylltiadau parcied yn cadw tasgau gweithredydd, timeriaid na chofrestriadau canslo gweithredol; dim ond y ffynhonnell canslo a'r allwedd hyd cyson y cânt eu cadw yn `IdleCancel`;
- Mae `GucDelta` a `PrepTable` yn cael eu dal gan `Box` pan fo angen; yn ystod cysgu dwfn, cânt eu serialio i `DehydratedOverlay` ac yna'u dadgodio wrth adfer;
- Unwaith yr eiliad, cynhelir sgan bras i weithredu `idle_session_timeout`; pan fydd yn cyd-fynd, caiff y cysylltiad ei adennill a anfonir `FATAL 57P05`;
- Pan fydd y cysylltiad yn ddarllenadwy eto, caiff ei dynnu o'r casgliad gwag, agor y gweithredydd o'r newydd, adfer y GUC a'r enwau gorchmynion parod, ac yna parhau i brosesu'r negeseuon. Mae'r llwybrau adennill a chau yn dilyn `StreamCfg` y gwrandewr, heb ddychwelyd i'r gosodiadau diofyn.

Nid oes llwybr parcio ar gyfer socedau lleol, felly mae `ServerCfg.idle_park` yn cael ei ddiffodd yn awtomatig ar eu cyfer, ac mae'r sesiynau'n aros yn weithredol.

## Canslo

Mae cysylltiadau gweithredol yn cadw MAC hyd cyson yr allwedd yn `CancelRegistry`. Mae protocol 3.0 yn defnyddio allwedd 4 bait, tra bod protocol 3.2 yn defnyddio allwedd 16 bait a ddeillir ohoni; mae'r holl wiriadau'n cymryd amser cyson.

Nid yw cysylltiadau gwag yn cadw cofnod yn `CancelRegistry`, ond dim ond cofnod parcio sy'n cynnwys y ffynhonnell canslo a'r allwedd hyd cyson: pan fydd `CancelRequest` yn cyrraedd, cânt aildeillio a chymharu yn ôl `pid`, `conn_epoch` a fersiwn y protocol. Mae'r canslo yn cael ei ddanfon drwy `CancelHub` i'r craidd y mae'r cysylltiad yn perthyn iddo, gan ddeffro'r gorchymyn sy'n aros; pan fydd y cysylltiad parcied yn cael ei sganio eto, derbynir `57014` a chau'r cysylltiad.

## Diogelwch trosglwyddo

- `Disabled`: dim tystysgrif, mae `SSLRequest` yn dychwelyd `N`, ac mae testun clir yn cael ei dderbyn.
- `Allow`: mae'r un gwrandewr yn derbyn testun clir a TLS ar yr un pryd, gan gefnogi dechrau `0x16` TLS uniongyrchol PG 17 a dadlwytho TLS gan y cnewyllyn.
- `Require`: mae dechrau â thestun clir yn dychwelyd `28000`; mae `require_tls` y tenant hefyd yn dychwelyd `28000`.

Mae SNI yn cael ei basio gan yr integreiddiwr trosglwyddo yn ystod `serve_conn`. Nid yw gwrandewr `pg/net` presennol yn datgelu SNI; mae'r mynediad cynhyrchu yn defnyddio'r tenant diofyn neu `options`/enw rôl cyfansawdd i gwblhau'r fforddio; mewn profion, mae SNI yn cael ei basio'n uniongyrchol i orucharu'r flaenoriaeth.

## Profi

Mae'r profion integreiddio yn defnyddio cysylltiadau TCP a TLS cylchdroi gwirioneddol, ac yn gweithredu gweithredyddion efelychu ar gyfer tri SPI:

- Ddechrau, ystumio paramedrau, `user@tenant`, `options`, SNI, SCRAM a `28P01`;
- Atal pan fydd gwall yn digwydd wrth brosesu sawl gorchymyn, meysydd `ErrorResponse` cyflawn, cyflwr ymholiad estynedig `'E'` ac adferiad `Sync`, `PortalSuspended`;
- Ar yr un cysylltiad, cymysgu SQL a gorchmynion atgynhyrchu gyda `replication=database`;
- Pum amser terfyn, terfynau uchaf tenant a chylchdroi gwerthoedd sero, chau FATAL;
- Dau lwybr ar gyfer `CancelRequest` — gweithredol a pharcied, allweddi anghywir, 3.0 a 3.2;
- Parcio/adenillu `IdleTcpSet`, adfer GUC a gorchmynion parod, serialio tudalennau cysgu dwfn;
- Uwchraddio TLS, TLS uniongyrchol a `Disabled` yn dychwelyd `N`.

Rhedeg:

```text
cargo nextest run -p anydb_pg_server
```
