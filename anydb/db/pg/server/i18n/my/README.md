# anydb_pg_server

anydb ၏ PostgreSQL 19 ဆက်သွယ်မှုအခြေအနေ စက်မှုစနစ်—အတည်ပြုဝင်ခြင်း၊ SQL နှင့် ပြန်လည်ထုတ်လုပ်မှုပရိုတိုက်ခွဲဝေပို့ဆောင်ခြင်း၊ အချိန်ကုန်သက်တမ်း ငါးမျိုး၊ အလုပ်မလုပ်နေသော ဆက်သွယ်မှုများ ထားရှိခြင်း။

## ဘယ်ပြဿနာကို ဖြေရှင်းပေးသလဲ

`pg/net` သည် byte များ send/receive လုပ်ခြင်းနှင့် TLS handshake ပြုလုပ်ခြင်းသာ တာဝန်ယူပြီး၊ engine သည် SQL နှင့် replication interface များကိုသာ expose လုပ်သည်၊ နှစ်ခုကြားတွင် protocol state machine တစ် layer လိုအပ်နေသေးသည်။ ဤ crate သည် ထို layer ကို ပြည့်စုံစေသည် - `StartupMessage` ကို login request အဖြစ် parse လုပ်၍၊ organization routing မှတစ်ဆင့် SCRAM-SHA-256 authentication ပြီးစီးစေပြီး၊ နောက်တိုင်း message များကို syntax အလိုက် `SqlSessionSpi` သို့မဟုတ် `ReplHandlerSpi` သို့ dispatch လုပ်ပေးသည်။

ဆက်သွယ်မှုသည် ဆက်သွယ်မှုကို လက်ခံပေးနေသော `hio` core တစ်ခုတည်းပေါ်တွင် အမြဲတမ်း ရှိနေသည်။ run-time တွင် core များကြား lock၊ atomic count သို့မဟုတ် မျှဝေထားသော ဆက်သွယ်မှုအခြေအနေ မရှိပေ။ အလုပ်မလုပ်နေသော ဆက်သွယ်မှုများတွင် task နှင့် timer တို့ပင် မထိန်းသိမ်းထားပေ။

## ဗိသုကာ

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> အဖွဲ့အစည်း၊ database၊ role metadata
      |
      +-- SqlSessionSpi      simple query၊ extended query၊ execution နှင့် rollback
      +-- ReplHandlerSpi     replication=database command နှင့် CopyBoth stream
```

`Server<S, R, A>` သည် SPI ဂျီနရစ် သုံးမျိုးကို ထောက်ပံ့သည်—`S` က SQL ကို execute ပြုလုပ်၊ `R` က ပြန်လည်ထုတ်လုပ်မှုကို ကိုင်တွယ်၊ `A` က ဝင်ခြင်း metadata ကို ဖြတ်ဖြတ်ဖြတ်ဖြတ်ပြီး ဆက်သွယ်မှု quota ကို စစ်ဆေးသည်။ ထို့အပြင် `SessionOpenSpi` က အတည်ပြုမှုအောင်မြင်ပြီးနောက် `S` နှင့် `R` instance များကို ဖန်တီးပေးသည်။

`Server::stat()` က ဤ core ၏ `ServerStat` ကို ပြန်ပေးသည်။ ယင်းတွင် `active()` သည် မှတ်ပုံတင်ထားသော ဆက်သွယ်မှုအရေအတွက်ဖြစ်ပြီး `idle()` သည် ထားရှိထားသော ဆက်သွယ်မှုအရေအတွက်ဖြစ်သည်။ နှစ်မျိုးစလုံးသည် `Cell` count များဖြစ်သဖြင့် တစ် reactor ပေါ်ရှိ management endpoint မှ တိုက်ရိုက်ဖတ်ရှုနိုင်သည်။

## ယဉ်ကျေးစွာ ပိတ်သိမ်းခြင်း

`stop` ကို တွေ့သောအခါ လက်ခံရေး task က ထွက်ခွာသည်။ `Server::run` က အောက်ပါအတိုင်း အစဉ်လိုက် ဆောင်ရွက်သည်—

1. အလုပ်မလုပ်နေသော connection table မှ ဆက်သွယ်မှုတစ်ခုစီကို ထုတ်ယူကာ `FATAL 57P01` (`terminating connection due to administrator command`) ကို ပို့ပြီးနောက် ပိတ်သိမ်းကာ slot ကို ပြန်လည်လွှတ်ပေးသည်။
2. `ServerCfg::shutdown_grace` (default 30 seconds) အတွင်း active ဆက်သွယ်မှုများ ပြီးစီးမည်ကို စောင့်ဆိုင်းသည်။
3. အချိန်ကုန်သွားပြီးနောက် မှတ်ပုံတင်ထားဆဲ ဆက်သွယ်မှုများအတွက် `CancelRegistry::abort_all` ကို ခေါ်ဆိုကာ executor များကို rollback ပြုလုပ်စေသည်။
4. ဆက်သွယ်မှုများသည် frame နှစ်ခုကြား စောင့်ဆိုင်းနေစဉ်တွင်ပင် abort token ကို နားထောင်နေသဖြင့် ပိတ်သိမ်းခြင်း သို့မဟုတ် cancel ခြင်းက read operation ကို နိုးထစေပြီး ဦးစွာ rollback ပြုလုပ်စေနိုင်သည်။ ဆက်လက် block ဖြစ်နေသော ဆက်သွယ်မှုများကိုမူ task handle မှ cancel ပြုလုပ်သဖြင့် ပိတ်သိမ်းခြင်းသည် အကန့်အသတ်မဲ့ စောင့်ဆိုင်းနေခြင်း မဖြစ်စေပေ။

## အသုံးပြုပုံ

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// core တစ်ခုစီတွင် တစ်ကြိမ်သာ ဖန်တီးရန်။ CancelCfg သည် ရွေးချယ်စရာဖြစ်ပြီး core များကြား CancelRequest အတွက် အသုံးပြုသည်။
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
  // listener ကို caller မှ net configuration ဖြင့် bind ပြုလုပ်ရမည်။ examples နှင့် integration test များကို ကြည့်ပါ။
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` က `Disabled` ကို "certificate မရှိ၊ `SSLRequest` အတွက် `N` ပြန်ပေးခြင်း" အဖြစ် ပြောင်းလဲပေးသည်။ `Require` ၏ rejection ကို startup packet အဆင့်အထိ နှောင့်နှေးထားသဖြင့် client ကို တိုက်ရိုက်ချေဖျက်မည့်အစား `28000` ကို ပြန်ပေးနိုင်သည်။

## စတင်ခြင်းနှင့် ဝင်ခြင်း

`StartupMessage` သည် `user`၊ `database`၊ `options`၊ `org` နှင့် `replication=database` ကို support လုပ်သည်။

အဓိကဗားရှင်းသည် 3 ဖြစ်ရမည်။ ဒုတိယဗားရှင်းသည် 3.2 ထက် မြင့်မားပါက 3.2 သို့ ပြန်လည်ကျဆင်းပြီး `NegotiateProtocolVersion` ကို ဦးစွာ ပို့ဆောင်သည်။ `_pq_.` ဖြင့် စတင်သော မသိ startup parameter များကိုလည်း ယင်း message မှတစ်ဆင့် ပြန်ပေးသဖြင့် client က ဘယ် protocol extension များကို လက်မခံခဲ့သည်ကို သိရှိနိုင်သည်။

အဖွဲ့အစည်း အရင်းအမြစ်များကို priority အလိုက် resolve လုပ်သည် -

1. TLS SNI တွင် `<org>.domain`；
2. `options -c org=...` သို့မဟုတ် `-c anydb.org=...`；
3. ပေါင်းစပ် role အမည် `<role>@<org>`；
4. single-organization သို့မဟုတ် embedded deployment အတွက် default organization။

`EngineAuthSpi` သည် `(org_id, name)` အလိုက် organization-isolated role, database နှင့် timeout limit များကို return လုပ်ပြီး၊ ထို့နောက် `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)` ကို validate လုပ်ကာ၊ limit ကျော်လွန်ပါက `53300` ကို return လုပ်သည်။

Authentication သည် SCRAM-SHA-256 ကို fixed အဖြစ် use လုပ်ပြီး၊ verification substring သည် role ၏ `OrgRole.credential` မှ ရယူသည်။ Role ၏ `rolvaliduntil` (`OrgRole.valid_until_us`) သက်တမ်းကုန်ပါက `28P01` ဖြင့် reject လုပ်သည်၊ client သည် password အမှားနှင့် credential သက်တမ်းကုန်ခြင်းကို ခွဲခြား၍ မသိနိုင်။ အောင်မြင်ပါက PG 19 order အတိုင်း `server_version=19.0`၊ `server_version_num=190000`၊ encoding၊ `DateStyle`၊ `TimeZone`၊ `integer_datetimes`၊ `standard_conforming_strings` နှင့် `is_superuser` ကို send လုပ်ပြီး၊ ထို့နောက် `BackendKeyData` နှင့် ပထမ `ReadyForQuery` ကို send လုပ်သည်။

`SessionIdentity` ကို အတည်ပြုမှုအချိန်တွင် တစ်ကြိမ်တည်းသာ ရေးသားပြီး၊ `Rc<SessionIdentity>` အဖြစ် active ဆက်သွယ်မှုနှင့် idle ဆက်သွယ်မှုတို့အကြား မျှဝေသည်။ ယင်းထဲရှိ database နာမည်သည် raw name ဖြစ်ပြီး directory ရှိ `pg_database.datname` နှင့် ကိုက်ညီသည်။

## Query ပရိုတိုက်

simple query ကို အထွတ်အထိပ်ရှိ semicolon များဖြင့် ခွဲခြားသည်။ ခွဲခြားရာတွင် `anydb_parser` ၏ lexical analyzer ကို အသုံးပြုသဖြင့် quote၊ dollar reference၊ comment နှင့် escape string တို့အတွင်းရှိ semicolon များကို မှားယွင်းခွဲခြားမည် မဟုတ်ပေ။ တစ်ခုတည်းသော statement တွင် error ဖြစ်ပါက နောက်ထပ် statement များကို ဆက်လက်မဆောင်ရွက်ပေ။

extended query က `Parse`၊ `Bind`၊ `Describe`၊ `Execute`၊ `Close`၊ `Flush` နှင့် `Sync` တို့ကို ထောက်ပံ့သည်။ error ဖြစ်ပြီးနောက် `Sync` ရရှိသည်အထိ message များကို လျစ်လျူရှုသည်။ `Execute` က `max_row` ကို ရောက်ရှိပါက `PortalSuspended` ကို ပြန်ပေးသည်။

`SET TRANSACTION SNAPSHOT '<id>'` ကို transaction block အပြင်ဘက်တွင် အသုံးပြုပါက `25001` ကို ပြန်ပေးသည်။ transaction အတွင်းတွင် အသုံးပြုပါက cluster တစ်ခုလုံး၏ snapshot နှင့် ဆက်သွယ်ရန် executor ထံ လွှဲပေးသည်။

## ပြန်လည်ထုတ်လုပ်မှု ခွဲဝေပို့ဆောင်ခြင်း

`replication=database` လက်ဆန့်ကို replication layer သို့ တစ်လုံးတစ်ပြင်ညီ လွှဲအပ်ခြင်း မရှိပါ။ ရိုးရှင်းသော query အပိုင်းအစတိုင်း replication command ဖစ်မဖစ်ကို အရင်ဆုံး ဆုံးဖြတ်ပြီး၊ `IDENTIFY_SYSTEM`၊ `CREATE_REPLICATION_SLOT`၊ `START_REPLICATION` စသည့် command များကို `ReplHandlerSpi` သို့ သွယ်ကာ၊ ကျန်လုံးများကို ဆက်လက် SQL အဖြစ် သွယ်သည်။ တစ်လက်ဆန့်တည်းဖြင့် `BEGIN`၊ `COPY ... TO STDOUT` နှင့် `START_REPLICATION` တို့ကို အဆင့်ဆင့် ခြိမ်းစွမ်းနိုင်ပြီး၊ PG 19 ၏ `CreateSubscription` နှင့် tablesync ကို ထောက်ပံ့သည်။

`START_REPLICATION` မှ ပြန်အပ်သော stream သည် `CopyBothResponse`၊ `CopyData`၊ `CopyDone` နှင့် `CommandComplete` ဖြင့် encode လုပ်ထားပြီး၊ subscription ဘက်မှ ပို့လာသော `StandbyStatusUpdate` ကိုလည်း ပါမည်။

## Timeout

GUC ၅ များသည် `EffectiveTimeout::resolve(session, org, database, role)` ဖြင့် compute လုပ်ပြီး၊ တစ် layer တစ်လျှောက်တွင် minimum non-zero value ကို take လုပ်သည်။ `0` သည် ထို layer တွင် set မထားခြင်းကိုသာ ဖော်ပြပြီး၊ အထက် layer ၏ limit ကို disable လုပ်၍ မရပါ။ global runtime hard cap မရှိ။

| GUC | SQLSTATE | Level |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR၊ လက်တွေ့ lock ဆင့်ရောက်သည့် period တွင်သာ တိုင်းတာ၊ statement နှင့် အတူတကွ period ကုန်သည့်အခါ ဦးစားပေးသည် |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Timeout၊ cancel နှင့် disconnect များသည် အရင်ဆုံး `AbortToken` ကို trigger လုပ်ပြီး၊ `abort_and_rollback()` ကို call လုပ်ကာ pessimistic lock များနှင့် မတည်ဆောက်သေးသော transaction များကို ထုတ်လွှတ်သည်။

Organization, database, role ၏ limit များသည် login လုပ်ချိန်တွင် immutable `SessionIdentity` ထဲသို့ write လုပ်ပြီး၊ `SET` တစ်ကြိမ်တိုင်းတွင် ထို limit များအလိုက် re-resolve လုပ်သည်။ Authenticated connection သည် နောက်မှ ပြန်လျှော့လိုက်သော metadata limit များကို သိရှိလိုပါက ပြန် login လုပ်ရမည်။

Session သည် `anydb.on_conflict_defer_autoid` (default `on`) ကိုလည်း ပြသပြီး၊ `SET`၊ `SHOW`၊ `RESET` ဖြင့် တိုက်ရိုက် ပြန်ခွင့်သည်။

## Idle connections

Session သည် `ReadyForQuery('I')` တွင်ရှိပြီး read/write buffer များ ပြားနေပါက dehydrate လုပ်သည် -

- Socket နှင့် compact `PgIdleSession` တို့ကို `anydb_net::IdleConnPool` တွင် park လုပ်ပြီး၊ ထို structure ၏ အများဆုံး 112 byte ဖြစ်ကာ၊ authentication အချက်အလက်ကို `Rc<SessionIdentity>` ဖြင့် share လုပ်ပြီး identity ကို မduplicate လုပ်ပါ -
- Park လုပ်ထားသော လက်ဆန့်များသည် executor task၊ timer သို့မဟုတ် active cancel registration များကို မထိန်းသိမ်းဘဲ၊ `IdleCancel` တွင် abort source နှင့် fixed-length key များသာ ထိန်းသိမ်းသည် -
- `GucDelta` နှင့် `PrepTable` များကို `Box` ဖြင့် လိုအပ်သည့်အခါသာ hold လုပ်သည်။ deep sleep အခါ `DehydratedOverlay` အဖြစ် serialize လုပ်ပြီး၊ ပြန်လည် အသုံးပြုသည့်အခါ decode လုပ်သည် -
- စက္ကန့်တစ်လှည့်အလို ချောမွေ့သော scan တစ်ခုအလို `idle_session_timeout` ကို ခြိမ်းစွမ်းပြီး၊ ကိုက်ညီပါက လက်ဆန့်ကို ပြန်လည် ရယူကာ `FATAL 57P05` ပို့သည် -
- လက်ဆန့် ပြန်လည် readable ဖြစ်သည့်အခါ idle set မှ ပြန်လည် ရယူကာ executor ကို ပြန်ဖွင့်၊ GUC နှင့် named prepared statement များကို ပြန်လည် ရှိအောင် ကျေလွန်ပြီး၊ ဆက်လက် ဆက်လက် သီရက်သည်။ ပြန်လည် ရယူခြင်းနှင့် ပိတ်ပင်ခြင်း path များသည် listener ၏ `StreamCfg` ကို ဆက်လက် အသုံးပြုပြီး default config သို့ မပြန်သွားပါ။

Local socket တွင် park path မရှိသဖြင့် `ServerCfg.idle_park` သည် ၎င်းအတွက် အလိုအလျောက် ပိတ်ပင်ပြီး၊ session သည် active မှာ ရှိနေသည်။

## Cancel

Active လက်ဆန့်များသည် `CancelRegistry` တွင် fixed-length MAC key ကို သိမ်းဆည်းထားသည်။ Protocol 3.0 သည် 4 byte key ကို အသုံးပြုပြီး၊ protocol 3.2 သည် derived 16 byte key ကို အသုံးပြုကာ၊ verification အားလုံးသည် constant time ဖြစ်သည်။

Idle လက်ဆန့်များသည် `CancelRegistry` entry များကို မထိန်းသိမ်းဘဲ၊ abort source နှင့် fixed-length key ပါဝင်သော park entry တစ်ခုသာ ထိန်းသိမ်းသည် - `CancelRequest` မှာရောက်သည့်အခါ `pid`၊ `conn_epoch` နှင့် protocol version အရ ပြန်လည် derive လုပ်ကာ နှိုင်းယှဉ်သည်။ Cancel သည် `CancelHub` မှတစ်ဆင့် လက်ဆန့်ရှိသော core သို့ ပို့ပြီး၊ စောင့်ဆောင်နေသော statement များကို wakeup လုပ်သည်။ Park လုပ်ထားသော လက်ဆန့်များသည် နောက် scan တွင် `57014` ကို မှတ်မိပြီး ပိတ်ပင်သည်။

## Transport security

- `Disabled` - မှတ်တမာမရှိ၊ `SSLRequest` သို့ `N` ပြန်၊ plaintext ကို လက်ခံသည်။
- `Allow` - တစ် listener တည်းဖြင့် plaintext နှင့် TLS နှစ်မျိုးလုံးကို လက်ခံပြီး၊ PG 17 ၏ direct TLS `0x16` စတင်ခြင်းနှင့် kernel TLS offload ကို support လုပ်သည်။
- `Require` - plaintext startup အတွက် `28000` ကို return လုပ်ပြီး၊ organization ၏ `require_tls` သည်လည်း `28000` ကို return လုပ်သည်။

SNI သည် transport integration side ၏ `serve_conn` ချိန်တွင် pass လုပ်သည်။ `pg/net` ၏ လက်ရှိ listener သည် SNI ကို expose မလုပ်၊ production entry point သည် default organization သို့မဟုတ် `options`/compound role name ဖြင့် routing ပြီးစေသည်။ Test များတွင် SNI ကို direct pass လုပ်၍ priority ကို override လုပ်သည်။

## Tests

Integration tests သည် အစစ်အမှန် loopback TCP နှင့် TLS လက်ဆန့်များကို အသုံးပြုပြီး SPI သုံးခု၏ mock executor များကို implement လုပ်သည် -

- Startup, parameter burst, `user@org`, `options`, SNI, SCRAM နှင့် `28P01`；
- Multi-statement error တွင် ရပ်၊ ပြည့်စုံသော `ErrorResponse` fields၊ extended query `'E'` state နှင့် `Sync` recovery၊ `PortalSuspended` -
- `replication=database` တစ်လက်ဆန့်တည်းတွင် SQL နှင့် replication command များ ရောနှောခြင်း -
- Timeout ၅ မျိုး၊ organization limit နှင့် zero value bypass၊ FATAL close；
- `CancelRequest` ၏ active နှင့် parked path နှစ်ခု၊ မှားနေသော key၊ 3.0 နှင့် 3.2 -
- `IdleTcpSet` park/retrieve၊ GUC နှင့် prepared statement recovery၊ deep sleep page serialization -
- TLS upgrade၊ direct TLS နှင့် `Disabled` မှ `N` ပြန်ခြင်း။

ခြိမ်းစွမ်း -

```text
cargo nextest run -p anydb_pg_server
```
