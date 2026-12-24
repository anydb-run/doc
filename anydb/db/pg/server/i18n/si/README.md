# anydb_pg_server

anydb හි PostgreSQL 19 සම්බන්ධතා තත්ත්ව යන්ත්‍රය: සත්‍යාපන සහ පිවිසීම, SQL සහ ප්‍රතිනකලන ප්‍රොටෝකෝල වෙන්කිරීම, වර්ග පහක කාලසීමා ඉක්මවීම් සහ නිෂ්ක්‍රිය සම්බන්ධතා නැවතුම්.

## මෙය විසඳන ගැටලු

`pg/net` මේ ක්ෂේත්‍රයේ ඉලක්කම් පිදීම/පරිදානය සහ TLS handshake පමණකටම වගකී; engine එක SQL සහ replication interface වරු පමණකටම පරිච්ඡේදනය කරයි. දෙක අතර තවම protocol state machine එක මට්ටමක් අවශ්‍යයි. මෙම crate එම මට්ටම සම්පූර්ණ කරයි: එය `StartupMessage` login request ලෙස parse කර, organization routing හරහා SCRAM-SHA-256 authentication සම්පූර්ණ කර, අනුගාමි පණිවිඩ syntax අනුව `SqlSessionSpi` හෝ `ReplHandlerSpi` වෙත dispatch කරයි.

සම්බන්ධතාවක් සෑම විටම සම්බන්ධතාව පිළිගත් `hio` කෝරයේම රැඳේ. ක්‍රියාකාරී අවධියේදී කෝර අතර ලොක්, පරමාණුක ගණන් හෝ බෙදාගත් සම්බන්ධතා තත්ත්වයක් නොමැත; නිෂ්ක්‍රිය සම්බන්ධතාවලට කාර්ය හෝ ටයිමර් පවා නොරඳවයි.

## ගෘහනිර්මාණය

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> සංවිධාන, දත්තගබඩා සහ භූමිකා මෙටාදත්ත
      |
      +-- SqlSessionSpi      සරල ප්‍රශ්න, විස්තාරිත ප්‍රශ්න, ක්‍රියාත්මක කිරීම සහ රෝල්බැක්
      +-- ReplHandlerSpi     replication=database විධාන සහ CopyBoth ප්‍රවාහ
```

`Server<S, R, A>` SPI ජෙනරික් තුනක් භාවිත කරයි: `S` SQL ක්‍රියාත්මක කරයි, `R` ප්‍රතිනකලන කළමනාකරණය කරයි, `A` පිවිසීමේ මෙටාදත්ත විශ්ලේෂණය කර සම්බන්ධතා කොටාව සත්‍යාපනය කරයි. සත්‍යාපනය සාර්ථක වූ පසු `SessionOpenSpi` විසින් `S` සහ `R` උදාහරණ නිර්මාණය කරයි.

`Server::stat()` මෙම කෝරයේ `ServerStat` එක ආපසු ලබා දෙයි; එහි `active()` ලියාපදිංචි සම්බන්ධතා සංඛ්‍යාව ද, `idle()` නැවතුම් සම්බන්ධතා සංඛ්‍යාව ද දක්වයි. දෙකම `Cell` ගණන් වන බැවින් එකම reactor එකක පවතින කළමනාකරණ පැත්තට ඒවා කෙළින් කියවාගත හැක.

## සුමට නවත්වීම

`stop` සන්නිවේදනය ලැබුණු පසු පිළිගැනීමේ කාර්යයෙන් පිටවීම සිදු වන අතර, `Server::run` පහත පියවර අනුක්‍රමයෙන් සිදු කරයි:

1. නිෂ්ක්‍රිය වගුවෙන් සෑම සම්බන්ධතාවක්ම ගෙන, `FATAL 57P01` (`terminating connection due to administrator command`) යවා සම්බන්ධතාව වසා ස්ලොට් නිදහස් කරයි;
2. `ServerCfg::shutdown_grace` (පෙරනිමියෙන් තත්පර 30) තුළ සක්‍රිය සම්බන්ධතා සිය කාර්යයන් සම්පූර්ණ කරන තෙක් බලා සිටියි;
3. කාලසීමාව ඉක්මවූ පසු තවමත් ලියාපදිංචි සම්බන්ධතා සඳහා `CancelRegistry::abort_all` කැඳවා ක්‍රියාත්මකකරු රෝල්බැක් කරයි;
4. සම්බන්ධතා ෆ්‍රේම් දෙකක් අතර බලා සිටියදී අත්හිටුවීමේ සංඥාද නිරීක්ෂණය කරන බැවින්, නවත්වීම හෝ අවලංගු කිරීම කියවීම අවදි කර පළමුව රෝල්බැක් කළ හැක; තවමත් අවහිර වී ඇති සම්බන්ධතා කාර්ය හැන්ඩ්ලර් මඟින් අවලංගු කරනු ලබන බැවින් නවත්වීම අසීමිතව බලා නොසිටී.

## භාවිතය

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// සෑම කෝරයක් සඳහාම එක් වරක් නිර්මාණය කරනු ලැබේ; CancelCfg විකල්ප වන අතර කෝර අතර CancelRequest සඳහා භාවිත වේ.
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
  // listener එක caller විසින් net සැකසුම් භාවිතයෙන් බන්ඩ් කරයි; examples සහ ඒකාබද්ධ පරීක්ෂණ බලන්න.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` විසින් `Disabled` එක "ප්‍රමාණපත්‍ර රහිත, `SSLRequest` සඳහා `N` ආපසු දීම" ලෙස පරිවර්තනය කරයි; `Require` හි ප්‍රතික්ෂේපය ආරම්භක පැකට් අදියර දක්වා කල් දමන බැවින්, සම්බන්ධතාව කෙළින් කඩා දැමීම වෙනුවට පාරිභෝගිකයාට `28000` ආපසු ලබා දිය හැක.

## ආරම්භය සහ පිවිසීම

`StartupMessage` වෙත `user`, `database`, `options`, `org` සහ `replication=database` පරිච්ඡේදනය වේ.

ප්‍රධාන අනුවාදය 3 විය යුතුය; ද්විතීයික අනුවාදය 3.2 ඉක්මවන්නේ නම් එය 3.2 වෙත පහත වැටෙන අතර පළමුව `NegotiateProtocolVersion` යවයි. `_pq_.` විසින් ආරම්භ වන නොදන්නා ආරම්භක පරාමිතිද එම පණිවිඩයෙන්ම ආපසු ලබා දෙනු ලැබේ; පාරිභෝගිකයා ඒ අනුව කුමන ප්‍රොටෝකෝල විස්තාරණ පිළිගන්නා නැති බව තීරණය කරයි.

organization මූලාශ්‍ර priority අනුව විශ්ලේෂණය වේ:

1. TLS SNI හි `<org>.domain`;
2. `options -c org=...` හෝ `-c anydb.org=...`;
3. compound role නාමය `<role>@<org>`;
4. single-organization හෝ embedded deployment සඳහා default organization.

`EngineAuthSpi` `(org_id, name)` අනුව organization-isolated role, database සහ timeout limits ආපතේ කරයි; පසුව `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)` පරීක්ෂා කර, overshoot අවස්ථාවේ `53300` ආපතේ කරයි.

authentication SCRAM-SHA-256 වලින් ස්ථාවරව සිදු වේ; verification key role එකේ `OrgRole.credential` වලින් ලැබේ. Role එකේ `rolvaliduntil` (`OrgRole.valid_until_us`) expired නම් එම `28P01` වලින් reject වේ; client එකට password error සහ credential expiry වෙනස බලාගත නොහැක. සාර්ථක වීමෙන් පසු PG 19 sequence අනුව `server_version=19.0`, `server_version_num=190000`, encoding, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` සහ `is_superuser` යවා, පසුව `BackendKeyData` සහ මුල්ම `ReadyForQuery` යවයි.

`SessionIdentity` සත්‍යාපනය වන විට එක් වරක් ලියනු ලබන අතර, සක්‍රිය සහ නැවතුම් සම්බන්ධතා අතර `Rc<SessionIdentity>` ලෙස බෙදාගනු ලැබේ; එහි දත්ත සමුදා නාමය සරල නාමයක් වන අතර නාලිකාවේ `pg_database.datname` එකට ගැළපේ.

## ප්‍රශ්න ප්‍රොටෝකෝලය

සරල ප්‍රශ්න ඉහළ මට්ටමේ අවසන් විභාජක අක්ෂරය අනුව කොටස් කරයි. කොටු කිරීමට `anydb_parser` හි ශබ්ද විශ්ලේෂකය භාවිත කරන බැවින්, උද්ධරණ, ඩොලර් ආශ්‍රිත යොමු, අදහස් සහ ඉස්කේප් කළ පෙළ තුළ ඇති අවසන් විභාජක අක්ෂර වැරදියෙන් කොටු නොවේ. එක් ප්‍රකාශයක් වැරදුණහොත් ඉන්පසු වන ප්‍රකාශ නතර කරයි.

විස්තාරිත ප්‍රශ්න `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` සහ `Sync` සහාය දක්වයි. වැරැද්දක් සිදු වූ පසු `Sync` තෙක් පැකට් නොසලකා හරියි; `Execute` විසින් `max_row` සීමාවට ළඟා වූ විට `PortalSuspended` ආපසු ලබා දෙයි.

`SET TRANSACTION SNAPSHOT '<id>'` ක්‍රියාකාරී කොටසක් පිටතදී `25001` ආපසු ලබා දෙන අතර, ක්‍රියාකාරී කොටසක් ඇතුළතදී සමස්ත ක්ලස්ටර් ස්නැප්ෂොට් එක සමඟ සම්බන්ධ කිරීම සඳහා ක්‍රියාත්මකකරු වෙත භාර දෙයි.

## ප්‍රතිනකලන වෙන්කිරීම

`replication=database` සම්බන්ධතාවය ප්‍රතිනක්ෂේපණ ස්තරයට සම්පූර්ණයෙන් භාර නොදෙනු ලැබේ. සෑම සරල ප්‍රශ්න කොටසක් සඳහාම එය ප්‍රතිනක්ෂේපණ අණුවක්ද යන්න පළමුව පරීක්ෂා කරයි: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` වැනි අණු `ReplHandlerSpi` වෙත යවන අතර, අනෙකුත් සියල්ල තවමත් SQL ලෙස පවතී. එකම සම්බන්ධතාවයෙන් `BEGIN`, `COPY ... TO STDOUT` සහ `START_REPLICATION` අනුපිළිවෙලින් ක්‍රියාත්මක කළ හැක, PG 19 හි `CreateSubscription` සහ tablesync සඳහා අනුවර්තනය කරයි.

`START_REPLICATION` ආපසු ලබා දෙන ප්‍රවාහය `CopyBothResponse`, `CopyData`, `CopyDone` සහ `CommandComplete` ලෙස කේතනය කරන අතර, එමෙන්ම සබ්ස්ක්‍රයිබරයා විසින් යවන `StandbyStatusUpdate` ද කියවයි.

## කාලසීමාව ඉක්මවීම

GUC පහම වරුම `EffectiveTimeout::resolve(session, org, database, role)` වලින් ගණනය වේ, සෑම මට්ටමකින්ම අවම non-zero අගය ගනී. `0` එම මට්ටම සකස් නොකර තිබෙන බව පමණක් අදහස් වන අතර, upper-layer limits නිවැරදි කළ නොහැක; global runtime hard cap නැත.

| GUC | SQLSTATE | මට්ටම |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, සැබෑ ලොක් බලා සිටින කාලය තුළ පමණක් කාලය ගණනය කරයි; statement එකට ද එකම වේලාවේ කාලසීමාව ඉක්මවුමේදී මෙයට ප්‍රමුඛතාවය |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

කාලසීමාව ඉක්මවීම, අවලංගු කිරීම සහ සම්බන්ධතාවය කැඩීම සියල්ලම පළමුව `AbortToken` ක්‍රියාත්මක කර, ඉන්පසු `abort_and_rollback()` කැඳවා pessimistic ලොක් සහ අසම්පූර්ණ transaction මුදා හරවයි.

organization, database සහ role limits වරු login විට immutable `SessionIdentity` වලට ලිවේ; සෑම `SET` වරක් පසුව මෙම limits අනුව නැවත solve කරයි. ප්‍රථමයෙන් authenticated connection එකකට අනතුරුව අඩු කළ metadata limits දැන ගැනීමට නැවත login විය යුතුය.

session එක `anydb.on_conflict_defer_autoid` (පෙරනිමිය `on`) ද අනාවරණය කරන අතර, එය `SET`, `SHOW`, `RESET` මඟින් සෘජුව පිළිතුරු දේ.

## නිෂ්ක්‍රිය සම්බන්ධතා

session එක `ReadyForQuery('I')` තත්ත්වයේ පවතින අතර read/write buffer හි වෙද්දී dehydrate වේ:

- socket සහ සංක්ෂිප්ත `PgIdleSession` එක්ව `anydb_net::IdleConnPool` තුළ නවත්වනු ලැබේ; මෙම ව්‍යුහයේ උපරිම ප්‍රමාණය බයිට් 112ක් වන අතර, සත්‍යාපන තොරතුරු `Rc<SessionIdentity>` මඟින් බෙදාගනී, identity පිටපත් නොකරයි;
- නවත්වා තබා ඇති සම්බන්ධතා executor task, timer හෝ සක්‍රිය cancel registration රඳවා නොගනී; `IdleCancel` තුළ abort source සහ නියත-දිග key පමණක් රඳවා ගනී;
- `GucDelta` සහ `PrepTable` `Box` මඟින් අවශ්‍යතාව අනුව රඳවා ගනී; ගැඹුරු නින්ද තත්ත්වයේදී `DehydratedOverlay` ලෙස serialize කරන අතර, පුනරුත්ථාපනයේදී නැවත decode කරයි;
- තත්පරයකට එක් වරක් coarse scan එකක් `idle_session_timeout` ක්‍රියාත්මක කරයි; ගැළපුමක් සිදු වූ විට සම්බන්ධතාවය නැවත ලබාගෙන `FATAL 57P05` යවයි;
- සම්බන්ධතාවය නැවත කියවිය හැකි වූ විට idle set එකෙන් නැවත ලබාගෙන, executor නැවත විවෘත කර, GUC සහ නම් කරන ලද prepared statement පුනරුත්ථාපනය කර, ඉන්පසු පණිවිඩ සැකසීම දිගටම කරයි. ලබාගැනීම සහ වැසීමේ මාර්ග listener හි `StreamCfg` භාවිත කරන අතර, නැවත default config වෙත නොපැවතී.

local socket සඳහා නවත්වා තැබීමේ මාර්ගයක් නොමැති බැවින් `ServerCfg.idle_park` එය සඳහා ස්වයංක්‍රීයව අක්‍රිය වන අතර, session එක සක්‍රියව පවතී.

## අවලංගු කිරීම

සක්‍රිය සම්බන්ධතා `CancelRegistry` තුළ key හි නියත-දිග MAC සුරකිනු ලැබේ. Protocol 3.0 සඳහා බයිට් 4ක key භාවිත කරන අතර, protocol 3.2 සඳහා ව්‍යුත්පන්න 16-බයිට key භාවිත කරයි; සියලුම පරීක්ෂණ constant-time වේ.

idle සම්බන්ධතා `CancelRegistry` entry එකක් රඳවා නොගනී; abort source සහ නියත-දිග key සහිත parked entry එකක් පමණක් රඳවා ගනී: `CancelRequest` පැමිණි විට `pid`, `conn_epoch` සහ protocol version අනුව නැවත ව්‍යුත්පන්න කර සංසන්දනය කරයි. Cancel `CancelHub` හරහා සම්බන්ධතාවයට අයත් core වෙත යවන අතර, බලා සිටින statement අවදි කරයි; parked සම්බන්ධතා ඊළඟ scan එකේදී `57014` ලබාගෙන වැසේ.

## සම්ප්‍රේෂණ ආරක්ෂාව

- `Disabled`: certificate නොමැත, `SSLRequest` වෙත `N` ආපසු ලබා දී, plaintext පිළිගනී.
- `Allow`: එකම listener එක plaintext සහ TLS යන දෙකම පිළිගනී; PG 17 සෘජු TLS `0x16` ආරම්භය සහ kernel TLS offload සඳහා සහාය දක්වයි.
- `Require`: plaintext startup `28000` ආපතේ කරයි; organization එකේ `require_tls` ද `28000` ආපතේ කරයි.

SNI transport integration අංශය `serve_conn` විට pass කරයි. `pg/net` හි වත්මන් listener SNI expose නොකරයි; production entry point default organization හෝ `options`/compound role name භාවිතා කර routing සම්පූර්ණ කරයි; test වල SNI straight pass කර priority override කරයි.

## පරීක්ෂණ

integration test සඳහා සැබෑ loopback TCP සහ TLS සම්බන්ධතා භාවිත කරන අතර, SPI තුනක simulated executor ක්‍රියාත්මක කරයි:

- startup, parameter burst, `user@org`, `options`, SNI, SCRAM සහ `28P01`;
- multi-statement දෝෂයකදී නැවතීම, සම්පූර්ණ `ErrorResponse` ක්ෂේත්‍ර, extended query `'E'` තත්ත්වය සහ `Sync` recovery, `PortalSuspended`;
- `replication=database` එකම සම්බන්ධතාවයක SQL සහ ප්‍රතිනක්ෂේපණ අණු මිශ්‍රණය කිරීම;
- timeout පහක්, organization limits සහ zero-value bypass, FATAL close;
- `CancelRequest` සඳහා active සහ parked මාර්ග දෙක, වැරදි key, 3.0 සහ 3.2;
- `IdleTcpSet` park/retrieve, GUC සහ prepared statement recovery, ගැඹුරු නින්ද page serialization;
- TLS upgrade, සෘජු TLS සහ `Disabled` විසින් `N` ආපසු ලබා දීම.

ක්‍රියාත්මක කිරීම:

```text
cargo nextest run -p anydb_pg_server
```
