# anydb_pg_server

anydbର PostgreSQL 19 ସେସନ୍ ଷ୍ଟେଟ୍ ମେସିନ୍: ପ୍ରମାଣୀକରଣ ଲଗଇନ୍, SQL ଓ ରେପ୍ଲିକେସନ୍ ପ୍ରୋଟୋକଲ୍ ବିଭାଜନ, ପାଞ୍ଚ ପ୍ରକାରର ଟାଇମ୍‌ଆଉଟ୍, ଓ ନିଷ୍କ୍ରିୟ ସଂଯୋଗ ପାର୍କିଂ।

## କେଉଁ ସମସ୍ୟାର ସମାଧାନ କରେ

`pg/net` କେବଳ ବାଇଟ୍ ପ୍ରଦାନ-ପ୍ରାପ୍ତି ଏବଂ TLS ହ୍ୟାଣ୍ଡସେକ୍‌ଅପ୍‌ରେ ଦାୟିତ୍ୱ ରଖେ, ଏଂଜିନ୍ କେବଳ SQL ଓ ପ୍ରତିଲିପି ମୁଖ୍ୟକେତ୍ର ପ୍ରଦାନ କରେ, ଉଭୟ ମଧ୍ୟରେ ଏକ ସ୍ତରରେ ପ୍ରୋଟୋକଲ୍ ସ୍ଥିତିଯାନ୍ତ୍ରିକ ଅନୁପସ୍ଥିତ। ଏହି crate ସେହି ସ୍ତରଟି ପୂରଣ କରେ: ଏହା `StartupMessage` କୁ ଲଗଇନ୍ ଅନୁରୋଧ ଭାବରେ ବିଶ୍ଳେଷଣ କରେ, ସଂସ୍ଥା ରାଉଟିଂ ମାଧ୍ୟମରେ SCRAM-SHA-256 ପ୍ରମାଣିକରଣ ସମ୍ପନ୍ନ କରେ, ତତ୍ପରେ ପରବର୍ତ୍ତୀ ବାହାରୀ ପ୍ରତି ସିଣ୍ଟାକ୍ସ ଅନୁସାରେ `SqlSessionSpi` କିମ୍ବା `ReplHandlerSpi`କୁ ପଠାଏ।

ସେସନ୍ ସବୁବେଳେ ସଂଯୋଗ ଗ୍ରହଣ କରୁଥିବା ସେହି `hio` କୋର୍‌ରେ ରହେ। ରନ୍‌ଟାଇମ୍‌ରେ କୋର୍-ଅତିକ୍ରମୀ ଲକ୍, ଆଟମିକ୍ ଭେରିଏବଲ୍ କିମ୍ବା ସେୟାର୍‌ଡ୍ ସେସନ୍ ଷ୍ଟେଟ୍ ନଥାଏ; ନିଷ୍କ୍ରିୟ ସଂଯୋଗ ପାଇଁ ଟାସ୍କ କିମ୍ବା ଟାଇମର୍ ମଧ୍ୟ ରଖାଯାଏ ନାହିଁ।

## ସ୍ଥାପତ୍ୟ

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> ସଂସ୍ଥା, ଡାଟାବେସ୍, ଭୂମିକା ମେଟାଡାଟା
      |
      +-- SqlSessionSpi      ସରଳ କ୍ୱେରି, ବିସ୍ତାରିତ କ୍ୱେରି, ନିଷ୍ପାଦନ ଓ ରୋଲ୍‌ବ୍ୟାକ୍
      +-- ReplHandlerSpi     replication=database କମାଣ୍ଡ ଓ CopyBoth ଧାରା
```

`Server<S, R, A>` ତିନୋଟି SPI ଜେନେରିକ୍‌କୁ ସମର୍ଥନ କରେ: `S` SQL ନିଷ୍ପାଦନ କରେ, `R` ରେପ୍ଲିକେସନ୍ ସମ୍ଭାଳେ, `A` ଲଗଇନ୍ ମେଟାଡାଟା ବିଶ୍ଳେଷଣ କରି ସଂଯୋଗ କୋଟା ଯାଞ୍ଚ କରେ। ଏହାଛଡ଼ା, `SessionOpenSpi` ପ୍ରମାଣୀକରଣ ସଫଳ ହେବା ପରେ `S` ଓ `R` ଇନ୍‌ଷ୍ଟାନ୍ସ ସୃଷ୍ଟି କରେ।

`Server::stat()` ଏହି କୋର୍‌ର `ServerStat` ଫେରାଏ, ଯେଉଁଥିରେ `active()` ହେଉଛି ପଞ୍ଜୀକୃତ ସେସନ୍ ସଂଖ୍ୟା ଏବଂ `idle()` ହେଉଛି ପାର୍କ୍‌ଡ୍ ସଂଯୋଗ ସଂଖ୍ୟା; ଉଭୟ `Cell` କାଉଣ୍ଟର୍, ତେଣୁ ସମାନ reactor ଉପରେ ଥିବା ପରିଚାଳନା ପକ୍ଷ ସିଧାସଳଖ ପଢ଼ିପାରେ।

## ସୌମ୍ୟ ବନ୍ଦକରଣ

`stop` ଟ୍ରିଗର୍ ହେବା ପରେ ଗ୍ରହଣକାରୀ ଟାସ୍କ ବାହାରିଯାଏ, `Server::run` କ୍ରମେ ନିମ୍ନଲିଖିତ କାରିଏ:

1. ନିଷ୍କ୍ରିୟ ତାଲିକାରୁ ପ୍ରତ୍ୟେକ ସଂଯୋଗ ବାହାର କରି, `FATAL 57P01`（`terminating connection due to administrator command`）ପଠାଇ ଡିସ୍କନେକ୍ଟ କରି ସ୍ଲଟ୍ ମୁକ୍ତ କରେ;
2. `ServerCfg::shutdown_grace`（ଡିଫଲ୍ଟ 30 ସେକେଣ୍ଡ）ଅବଧି ମଧ୍ୟରେ ସକ୍ରିୟ ସେସନ୍‌ଗୁଡ଼ିକ ସମାପ୍ତ ହେବାକୁ ଅପେକ୍ଷା କରେ;
3. ଟାଇମ୍‌ଆଉଟ୍ ପରେ ଏବେ ବି ପଞ୍ଜୀକୃତ ସେସନ୍‌ଗୁଡ଼ିକ ପାଇଁ `CancelRegistry::abort_all` କଲ୍ କରି ନିଷ୍ପାଦକକୁ ରୋଲ୍‌ବ୍ୟାକ୍ କରାଏ;
4. ସେସନ୍ ଦୁଇଟି ଫ୍ରେମ୍ ମଧ୍ୟରେ ଅପେକ୍ଷା କରୁଥିବା ବେଳେ ମଧ୍ୟ ଅବସାନ ଟୋକେନ୍ ଉପରେ ଶୁଣାରେ ରହେ, ତେଣୁ ବନ୍ଦକରଣ କିମ୍ବା ବାତିଲ ପଢ଼ାକୁ ଜାଗ୍ରତ କରି ପ୍ରଥମେ ରୋଲ୍‌ବ୍ୟାକ୍ କରିପାରେ; ଏବେ ବି ବ୍ଲକ୍ ହୋଇଥିବା ସେସନ୍‌ଗୁଡ଼ିକୁ ଟାସ୍କ ହ୍ୟାଣ୍ଡଲ୍ ଦ୍ୱାରା ବାତିଲ କରାଯାଏ, ଯାହାଦ୍ୱାରା ବନ୍ଦକରଣ ଅସୀମିତ ଅପେକ୍ଷା କରେ ନାହିଁ।

## ବ୍ୟବହାର

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// ପ୍ରତ୍ୟେକ କୋର୍‌ରେ ଥରେ ନିର୍ମାଣ କରାଯାଏ; CancelCfg ବୈକଳ୍ପିକ, ଏହା କୋର୍-ଅତିକ୍ରମୀ CancelRequest ପାଇଁ ବ୍ୟବହୃତ ହୁଏ।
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
  // listenerକୁ କଲର୍‌ଙ୍କ ଦ୍ୱାରା net କନଫିଗରେସନ୍ ବ୍ୟବହାର କରି ବାଇଣ୍ଡ କରାଯାଏ; examples ଓ ଇଣ୍ଟିଗ୍ରେସନ୍ ଟେଷ୍ଟ ଦେଖନ୍ତୁ।
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` `Disabled`କୁ "ସର୍ଟିଫିକେଟ୍ ନାହିଁ, `SSLRequest`କୁ `N` ଫେରାଏ"ରେ ପରିଣତ କରେ; `Require`ର ପ୍ରତ୍ୟାଖ୍ୟାନକୁ ଷ୍ଟାର୍ଟଅପ୍ ପ୍ୟାକେଟ୍ ପର୍ଯ୍ୟାୟ ପର୍ଯ୍ୟନ୍ତ ବିଳମ୍ବିତ କରେ, ଫଳରେ କ୍ଲାଏଣ୍ଟକୁ ସିଧାସଳଖ ଡିସ୍କନେକ୍ଟ କରିବା ପରିବର୍ତ୍ତେ `28000` ଫେରାଇଦିଏ।

## ଷ୍ଟାର୍ଟଅପ୍ ଓ ଲଗଇନ୍

`StartupMessage` ରେ `user`, `database`, `options`, `org` ଓ `replication=database` ସମର୍ତ୍ତିତ।

ମୁଖ୍ୟ ସଂସ୍କରଣ 3 ହେବା ଆବଶ୍ୟକ; ଉପ-ସଂସ୍କରଣ 3.2ରୁ ଅଧିକ ହେଲେ 3.2କୁ ଫେରିଯାଏ ଏବଂ ପ୍ରଥମେ `NegotiateProtocolVersion` ପଠାଏ। `_pq_.`ରେ ଆରମ୍ଭ ହେଉଥିବା ଅଜଣା ଷ୍ଟାର୍ଟଅପ୍ ପାରାମିଟର୍‌ଗୁଡ଼ିକ ମଧ୍ୟ ଏହି ସନ୍ଦେଶ ମାଧ୍ୟମରେ ଫେରାଯାଏ, ଯାହା ଆଧାରରେ କ୍ଲାଏଣ୍ଟ କେଉଁ ପ୍ରୋଟୋକଲ୍ ବିସ୍ତାର ଗ୍ରହଣ ହୋଇନାହିଁ ତାହା ନିର୍ଣ୍ଣୟ କରେ।

ସଂସ୍ଥା ଉତ୍ସ ଅଧିକୃତ ଅବସ୍ଥା ଅନୁସାରେ ବିଶ୍ଳେଷଣ କରାଯାଏ:

1. TLS SNI ର `<org>.domain`;
2. `options -c org=...` କିମ୍ବା `-c anydb.org=...`;
3. ଯୁକ୍ତ role name `<role>@<org>`;
4. ଏକକ organization କିମ୍ବା embedded deployment configuration ର default organization।

`EngineAuthSpi` `(org_id, name)` ଅନୁସାରେ organization-isolated role, database ଓ timeout limit ଫେରାଏ; ତା'ପରେ `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)` validate କରେ, excess ହେଲେ `53300` ଫେରାଏ।

Authentication ନିଶ୍ଚିତ ଭାବେ SCRAM-SHA-256 ବ୍ୟବହାର କରେ, verifier role ର `OrgRole.credential` ରୁ ଆସେ। Role ର `rolvaliduntil` (`OrgRole.valid_until_us`) expired ହେଲେ ମଧ୍ୟ `28P01` ଦ୍ୱାରା reject କରେ, client password error ଓ credential expiry ମଧ୍ୟରେ ପାର୍ଥକ୍ୟ କରିପାରିବ ନାହିଁ। Success ପରେ PG 19 କ୍ରମ ଅନୁସାରେ `server_version=19.0`, `server_version_num=190000`, encoding, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` ଓ `is_superuser` send କରେ, ତା'ପରେ `BackendKeyData` ଓ ପ୍ରଥମ `ReadyForQuery` send କରେ।

`SessionIdentity` ପ୍ରମାଣୀକରଣ ସମୟରେ ଥରେ ଲେଖାଯାଏ ଏବଂ `Rc<SessionIdentity>` ଭାବେ ସକ୍ରିୟ ଓ ପାର୍କ୍‌ଡ୍ ସେସନ୍‌ଗୁଡ଼ିକ ମଧ୍ୟରେ ସେୟାର୍ କରାଯାଏ; ଏଥିରେ ଥିବା ଡାଟାବେସ୍ ନାମ ନଗ୍ନ ନାମ, ଯାହା ଡିରେକ୍ଟୋରିର `pg_database.datname` ସହ ମେଳ ଖାଏ।

## କ୍ୱେରି ପ୍ରୋଟୋକଲ୍

ସରଳ କ୍ୱେରିକୁ ଶୀର୍ଷ-ସ୍ତରୀୟ ସେମିକୋଲନ୍ ଆଧାରରେ ବିଭକ୍ତ କରାଯାଏ। ଏହି ବିଭାଜନ ପାଇଁ `anydb_parser`ର ଲେକ୍ସର୍ ବ୍ୟବହୃତ ହୁଏ, ତେଣୁ କୋଟ୍, ଡଲାର୍ ରେଫରେନ୍ସ, କମେଣ୍ଟ ଓ ଏସ୍କେପ୍ଡ ଷ୍ଟ୍ରିଙ୍ଗ୍‌ରେ ଥିବା ସେମିକୋଲନ୍ ଭୁଲରେ ବିଭକ୍ତ ହୁଏ ନାହିଁ। ଗୋଟିଏ ଷ୍ଟେଟମେଣ୍ଟରେ ତ୍ରୁଟି ହେଲେ ପରବର୍ତ୍ତୀ ଷ୍ଟେଟମେଣ୍ଟଗୁଡ଼ିକ ନିଷ୍ପାଦନ ବନ୍ଦ ହୋଇଯାଏ।

ବିସ୍ତାରିତ କ୍ୱେରି `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` ଓ `Sync`କୁ ସମର୍ଥନ କରେ। ତ୍ରୁଟି ପରେ `Sync` ପର୍ଯ୍ୟନ୍ତ ପ୍ୟାକେଟ୍‌ଗୁଡ଼ିକୁ ଅଣଦେଖା କରାଯାଏ; `Execute` `max_row`କୁ ପହଞ୍ଚିଲେ `PortalSuspended` ଫେରାଯାଏ।

`SET TRANSACTION SNAPSHOT '<id>'` ଟ୍ରାନ୍ଜାକ୍ସନ୍ ବ୍ଲକ୍‌ର ବାହାରେ ଥିଲେ `25001` ଫେରାଏ, ଆଉ ଟ୍ରାନ୍ଜାକ୍ସନ୍ ଭିତରେ ଥିଲେ ସମଗ୍ର କ୍ଲଷ୍ଟର୍ ସ୍ନାପ୍‌ଶଟ୍ ସହ ଯୋଡ଼ିବା ପାଇଁ ଏହାକୁ ନିଷ୍ପାଦକକୁ ଦିଏ।

## ରେପ୍ଲିକେସନ୍ ବିଭାଜନ

`replication=database` କନେକ୍ସନ୍‌କୁ ସମ୍ପୂର୍ଣ୍ଣ ଭାବେ ରେପ୍ଲିକେସନ୍ ଲେୟର୍‌କୁ ହସ୍ତାନ୍ତର କରାଯାଏ ନାହିଁ। ପ୍ରତ୍ୟେକ ସରଳ କ୍ୱେରି ଖଣ୍ଡ ପାଇଁ ପ୍ରଥମେ ଏହା ରେପ୍ଲିକେସନ୍ କମାଣ୍ଡ କି ନାହିଁ ଯାଞ୍ଚ କରାଯାଏ: `IDENTIFY_SYSTEM`、`CREATE_REPLICATION_SLOT`、`START_REPLICATION` ଆଦି `ReplHandlerSpi`କୁ ଯାଏ, ଅନ୍ୟଗୁଡ଼ିକ ଏବେ ମଧ୍ୟ SQL ରହେ। ଏକେ କନେକ୍ସନ୍‌ରେ କ୍ରମାଗତ ଭାବେ `BEGIN`、`COPY ... TO STDOUT` ଏବଂ `START_REPLICATION` ଚଳାଇହେବ; ଏହା PG 19ର `CreateSubscription` ଏବଂ tablesync ସହ ଅନୁକୂଳ।

`START_REPLICATION`ରୁ ଫେରୁଥିବା ଷ୍ଟ୍ରିମ୍‌କୁ `CopyBothResponse`、`CopyData`、`CopyDone` ଏବଂ `CommandComplete` ଆକାରରେ ଏନ୍‌କୋଡ୍ କରାଯାଏ, ସେହି ସମୟରେ ସବ୍‌ସ୍କ୍ରିପ୍ସନ୍ ପକ୍ଷରୁ ଆସୁଥିବା `StandbyStatusUpdate` ମଧ୍ୟ ପଢ଼ାଯାଏ।

## ଟାଇମ୍‌ଆଉଟ୍

ପାଞ୍ଚ GUC ମାନ `EffectiveTimeout::resolve(session, org, database, role)` ଦ୍ୱାରା compute ହୁଏ, ପ୍ରତ୍ୟେକ layer ର minimum non-zero value ନିଆଯାଏ। `0` ମନାଇଥାଏ ଯେ ସେହି layer set ହୋଇନାହିଁ, upper layer limit disable କରିବ ନାହିଁ; କୌଣସି global runtime hard cap ନାହିଁ।

| GUC | SQLSTATE | ସ୍ତର |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, କେବଳ ପ୍ରକୃତ ଲକ୍ ଅପେକ୍ଷା ସମୟରେ ଗଣନା ହୁଏ; statement ସହ ଏକା ସମୟରେ ଶେଷ ହେଲେ ଏହାକୁ ଅଗ୍ରାଧିକାର ଦିଆଯାଏ |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

ଟାଇମ୍‌ଆଉଟ୍、କ୍ୟାନ୍ସଲ୍ ଏବଂ ଡିସ୍‌କନେକ୍ସନ୍ ସବୁ ପ୍ରଥମେ `AbortToken` ଟ୍ରିଗର୍ କରେ, ତା'ପରେ `abort_and_rollback()` କଲ୍ କରି ପେସିମିଷ୍ଟିକ୍ ଲକ୍ ଏବଂ ଅନକମିଟ୍ ଟ୍ରାଞ୍ଜାକ୍ସନ୍‌ଗୁଡ଼ିକୁ ମୁକ୍ତ କରେ।

Organization, database ଓ role limit login ସମୟରେ immutable `SessionIdentity` ରେ write ହୁଏ; ପ୍ରତ୍ୟେକ `SET` ପରେ ଏହି limit ଅନୁସାରେ ପୁନଃ resolve କରେ। Authenticated connection ପରବର୍ତ୍ତୀତମେ lowered metadata limit ଜାଣିବାକୁ ହେଲେ ପୁନଃ login ଆବଶ୍ୟକ।

ସେସନ୍ `anydb.on_conflict_defer_autoid`（ଡିଫଲ୍ଟ `on`）ମଧ୍ୟ ଉପଲବ୍ଧ କରାଏ, ଯାହାକୁ `SET`、`SHOW` ଏବଂ `RESET` ସିଧାସଳଖ ଉତ୍ତର ଦିଏ।

## ନିଷ୍କ୍ରିୟ କନେକ୍ସନ୍

ସେସନ୍ `ReadyForQuery('I')` ଅବସ୍ଥାରେ ଥିବା ଏବଂ ରିଡ୍-ରାଇଟ୍ ବଫର୍ ଖାଲି ଥିବାବେଳେ ଡିହାଇଡ୍ରେଟ୍ ହୁଏ:

- socket ଏବଂ ସଂକୁଚିତ `PgIdleSession`କୁ `anydb_net::IdleConnPool`ରେ ସ୍ଥଗିତ କରାଯାଏ; ଏହି ଢାଞ୍ଚାର ସର୍ବାଧିକ ଆକାର 112 ବାଇଟ୍, ପ୍ରମାଣୀକରଣ ସୂଚନା `Rc<SessionIdentity>` ଦ୍ୱାରା ସେୟାର୍ କରାଯାଏ ଏବଂ ପରିଚୟକୁ କପି କରାଯାଏ ନାହିଁ;
- ସ୍ଥଗିତ କନେକ୍ସନ୍ କାର୍ଯ୍ୟନିର୍ବାହକ ଟାସ୍କ、ଟାଇମର୍ କିମ୍ବା ସକ୍ରିୟ କ୍ୟାନ୍ସଲ୍ ଅନ୍‌ରେଜିଷ୍ଟ୍ରେସନ୍ ସଂରକ୍ଷଣ କରେ ନାହିଁ; `IdleCancel`ରେ କେବଳ ଅବରୋଧ ସ୍ରୋତ ଏବଂ ସ୍ଥିର-ଦୈର୍ଘ୍ୟ କୀ ସଂରକ୍ଷିତ ରହେ;
- `GucDelta` ଏବଂ `PrepTable`କୁ `Box` ଦ୍ୱାରା ଆବଶ୍ୟକତା ଅନୁସାରେ ରଖାଯାଏ; ଗଭୀର ନିଦ୍ରାବସ୍ଥାରେ ସେଗୁଡ଼ିକୁ `DehydratedOverlay`ରେ ସିରିଆଲାଇଜ୍ କରାଯାଏ ଏବଂ ପୁନରୁଦ୍ଧାର ସମୟରେ ପୁନର୍ବାର ଡିକୋଡ୍ କରାଯାଏ;
- ପ୍ରତି ସେକେଣ୍ଡରେ ଥରେ `idle_session_timeout`ର କୋର୍ ସ୍କାନ୍ ଚାଲେ; ମ୍ୟାଚ୍ ହେଲେ କନେକ୍ସନ୍‌କୁ ପୁନର୍ବାର ପାଇ `FATAL 57P05` ପଠାଯାଏ;
- କନେକ୍ସନ୍ ପୁନର୍ବାର ପଢ଼ଯୋଗ୍ୟ ହେଲେ ଏହାକୁ ନିଷ୍କ୍ରିୟ ସେଟ୍‌ରୁ ପୁନର୍ବାର ନିଆଯାଏ, କାର୍ଯ୍ୟନିର୍ବାହକ ପୁନର୍ବାର ଖୋଲାଯାଏ, GUC ଏବଂ ନାମିତ ପ୍ରିପେୟାର୍ଡ ଷ୍ଟେଟ୍‌ମେଣ୍ଟଗୁଡ଼ିକ ପୁନରୁଦ୍ଧାର କରାଯାଏ, ତା'ପରେ ମେସେଜ୍ ପ୍ରକ୍ରିୟାକରଣ ଜାରି ରହେ। ପୁନର୍ବାର ନେବା ଏବଂ ବନ୍ଦ କରିବା ପଥରେ ଲିସେନର୍‌ର `StreamCfg` ବ୍ୟବହାର ହୁଏ; ଡିଫଲ୍ଟ କନଫିଗରେସନ୍‌କୁ ପୁନର୍ବାର ଫେରାଯାଏ ନାହିଁ।

ଲୋକାଲ୍ socket ପାଇଁ ସ୍ଥଗନ ପଥ ନାହିଁ, ତେଣୁ `ServerCfg.idle_park` ଏହା ପାଇଁ ସ୍ୱୟଂଚାଳିତ ଭାବେ ବନ୍ଦ ହୋଇଯାଏ ଏବଂ ସେସନ୍ ସକ୍ରିୟ ରହେ।

## କ୍ୟାନ୍ସଲ୍

ସକ୍ରିୟ କନେକ୍ସନ୍ `CancelRegistry`ରେ କୀର ସ୍ଥିର-ଦୈର୍ଘ୍ୟ MAC ସଂରକ୍ଷଣ କରେ। ପ୍ରୋଟୋକଲ୍ 3.0ରେ 4-ବାଇଟ୍ କୀ ବ୍ୟବହୃତ ହୁଏ, ପ୍ରୋଟୋକଲ୍ 3.2ରେ ଏଥିରୁ ବ୍ୟୁତ୍ପନ୍ନ 16-ବାଇଟ୍ କୀ ବ୍ୟବହୃତ ହୁଏ; ସମସ୍ତ ଯାଞ୍ଚ କନ୍‌ଷ୍ଟାଣ୍ଟ-ଟାଇମ୍‌ରେ ହୁଏ।

ନିଷ୍କ୍ରିୟ କନେକ୍ସନ୍ `CancelRegistry` ଆଇଟମ୍ ସଂରକ୍ଷଣ କରେ ନାହିଁ; କେବଳ ଅବରୋଧ ସ୍ରୋତ ଏବଂ ସ୍ଥିର-ଦୈର୍ଘ୍ୟ କୀ ଥିବା ଏକ ସ୍ଥଗିତ ଆଇଟମ୍ ରଖେ: `CancelRequest` ଆସିଲେ `pid`、`conn_epoch` ଏବଂ ପ୍ରୋଟୋକଲ୍ ସଂସ୍କରଣ ଅନୁସାରେ କୀ ପୁନର୍ବାର ବ୍ୟୁତ୍ପନ୍ନ କରି ତୁଳନା କରାଯାଏ। କ୍ୟାନ୍ସଲ୍‌କୁ `CancelHub` ମାଧ୍ୟମରେ କନେକ୍ସନ୍‌ର ସମ୍ବନ୍ଧିତ କୋର୍‌କୁ ପଠାଯାଏ ଏବଂ ଅପେକ୍ଷାରତ ଷ୍ଟେଟ୍‌ମେଣ୍ଟକୁ ଜଗାଇ ଦିଆଯାଏ; ସ୍ଥଗିତ କନେକ୍ସନ୍ ପରବର୍ତ୍ତୀ ସ୍କାନ୍‌ରେ `57014` ପାଇ ବନ୍ଦ ହୋଇଯାଏ।

## ସ୍ଥାନାନ୍ତରଣ ସୁରକ୍ଷା

- `Disabled`: କୌଣସି ସର୍ଟିଫିକେଟ୍ ନାହିଁ, `SSLRequest`କୁ `N` ଉତ୍ତର ମିଳେ ଏବଂ ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍ ଗ୍ରହଣ କରାଯାଏ।
- `Allow`: ଏକେ ଲିସେନର୍ ଏକାସାଙ୍ଗେ ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍ ଏବଂ TLS ଗ୍ରହଣ କରେ; PG 17ର ସିଧାସଳଖ TLS `0x16` ଷ୍ଟାର୍ଟ ଏବଂ କର୍ଣ୍ଣେଲ୍ TLS ଅନ୍‌ଲୋଡିଂକୁ ସମର୍ଥନ କରେ।
- `Require`: plain text startup `28000` ଫେରାଏ; organization ର `require_tls` ମଧ୍ୟ `28000` ଫେରାଏ।

SNI transport integrator ଦ୍ୱାରା `serve_conn` ସମୟରେ pass ହୁଏ। `pg/net` ର ବର୍ତ୍ତମାନ listener SNI expose କରେ ନାହିଁ, production entry point default organization କିମ୍ବା `options`/ଯୁକ୍ତ role name ଦ୍ୱାରା routing ସମ୍ପୂର୍ଣ୍ଣ କରେ; test SNI directly pass କରି priority override କରେ।

## ଟେଷ୍ଟିଂ

ଇଣ୍ଟିଗ୍ରେସନ୍ ଟେଷ୍ଟରେ ପ୍ରକୃତ ଲୁପ୍‌ବ୍ୟାକ୍ TCP ଏବଂ TLS କନେକ୍ସନ୍ ବ୍ୟବହୃତ ହୁଏ, ଏବଂ ତିନୋଟି SPI ପାଇଁ ସିମ୍ୟୁଲେଟେଡ୍ କାର୍ଯ୍ୟନିର୍ବାହକ କାର୍ଯ୍ୟକ୍ଷମ କରାଯାଏ:

- startup, parameter burst, `user@org`, `options`, SNI, SCRAM ଓ `28P01`;
- ଏକାଧିକ ଷ୍ଟେଟ୍‌ମେଣ୍ଟରେ ତ୍ରୁଟି ଘଟିଲେ ଅଟକାଇବା、ସମ୍ପୂର୍ଣ୍ଣ `ErrorResponse` ଫିଲ୍ଡ、ଏକ୍ସଟେନ୍ସନ୍ କ୍ୱେରିର `'E'` ଅବସ୍ଥା ଏବଂ `Sync` ପୁନରୁଦ୍ଧାର、`PortalSuspended`;
- `replication=database` ସହ ଏକେ କନେକ୍ସନ୍‌ରେ SQL ଏବଂ ରେପ୍ଲିକେସନ୍ କମାଣ୍ଡର ମିଶ୍ରଣ;
- ପାଞ୍ଚ timeout, organization limit ଓ zero-value bypass, FATAL close;
- `CancelRequest`ର ସକ୍ରିୟ ଏବଂ ସ୍ଥଗିତ—ଦୁଇଟି ପଥ、ତ୍ରୁଟିପୂର୍ଣ୍ଣ କୀ、3.0 ଏବଂ 3.2;
- `IdleTcpSet`ର ସ୍ଥଗନ/ପୁନର୍ବାର ନେବା、GUC ଏବଂ ପ୍ରିପେୟାର୍ଡ ଷ୍ଟେଟ୍‌ମେଣ୍ଟର ପୁନରୁଦ୍ଧାର、ଗଭୀର ନିଦ୍ରା ପେଜ୍ ସିରିଆଲାଇଜେସନ୍;
- TLS ଅପ୍‌ଗ୍ରେଡ୍、ସିଧାସଳଖ TLS ଏବଂ `Disabled`ରୁ `N` ଫେରା।

ଚଳାଇବା:

```text
cargo nextest run -p anydb_pg_server
```
