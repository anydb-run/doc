# anydb_pg_server

anydb හි PostgreSQL 19 සම්බන්ධතා තත්ත්ව යන්ත්‍රය: සත්‍යාපන සහ පිවිසීම, SQL සහ ප්‍රතිනකලන ප්‍රොටෝකෝල වෙන්කිරීම, වර්ග පහක කාලසීමා ඉක්මවීම් සහ නිෂ්ක්‍රිය සම්බන්ධතා නැවතුම්.

## මෙය විසඳන ගැටලු

`pg/net` බයිට් සම්ප්‍රේෂණය සහ TLS හැන්ඩ්ෂේක් විතරක් කළමනාකරණය කරයි; එන්ජිම SQL සහ ප්‍රතිනකලන අතුරුමුහුණත් පමණක් හෙළි කරයි. ඒ දෙක අතර තවත් ප්‍රොටෝකෝල තත්ත්ව යන්ත්‍රයක් අවශ්‍ය වේ. මෙම crate එය පුරවයි: එය `StartupMessage` එකක් පිවිසීමේ ඉල්ලීමක් ලෙස විශ්ලේෂණය කර, ටෙනන්ට් මාර්ගගත කිරීමෙන් පසු SCRAM-SHA-256 සත්‍යාපනය සම්පූර්ණ කරයි; ඉන්පසු පැමිණෙන සෑම පැකට් එකක්ම ව්‍යාකරණය අනුව `SqlSessionSpi` හෝ `ReplHandlerSpi` වෙත යොමු කරයි.

සම්බන්ධතාවක් සෑම විටම සම්බන්ධතාව පිළිගත් `hio` කෝරයේම රැඳේ. ක්‍රියාකාරී අවධියේදී කෝර අතර ලොක්, පරමාණුක ගණන් හෝ බෙදාගත් සම්බන්ධතා තත්ත්වයක් නොමැත; නිෂ්ක්‍රිය සම්බන්ධතාවලට කාර්ය හෝ ටයිමර් පවා නොරඳවයි.

## ගෘහනිර්මාණය

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> ටෙනන්ට්, දත්ත සමුදා සහ භූමිකා මෙටාදත්ත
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
    default_tenant: Some("acme".into()),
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

`StartupMessage` විසින් `user`, `database`, `options`, `tenant` සහ `replication=database` සහාය දක්වයි.

ප්‍රධාන අනුවාදය 3 විය යුතුය; ද්විතීයික අනුවාදය 3.2 ඉක්මවන්නේ නම් එය 3.2 වෙත පහත වැටෙන අතර පළමුව `NegotiateProtocolVersion` යවයි. `_pq_.` විසින් ආරම්භ වන නොදන්නා ආරම්භක පරාමිතිද එම පණිවිඩයෙන්ම ආපසු ලබා දෙනු ලැබේ; පාරිභෝගිකයා ඒ අනුව කුමන ප්‍රොටෝකෝල විස්තාරණ පිළිගන්නා නැති බව තීරණය කරයි.

ටෙනන්ට් මූලාශ්‍ර පහත ප්‍රමුඛතා අනුව විශ්ලේෂණය කරනු ලැබේ:

1. TLS SNI හි `<tenant>.domain`;
2. `options -c tenant=...` හෝ `-c anydb.tenant=...`;
3. සංයුක්ත භූමිකා නාමය `<role>@<tenant>`;
4. එක් ටෙනන්ට් හෝ ඇතුළත්කරණ සැකසුම්වල පෙරනිමි ටෙනන්ට්.

`EngineAuthSpi` විසින් `(tenant_id, name)` අනුව ටෙනන්ට් විභේදිත භූමිකා, දත්ත සමුදා සහ කාලසීමා උපරිම අගයන් ආපසු ලබා දෙයි; ඉන්පසු `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` සත්‍යාපනය කර, සීමාව ඉක්මවන්නේ නම් `53300` ආපසු ලබා දෙයි.

සත්‍යාපනය සඳහා නිශ්චිතවම SCRAM-SHA-256 භාවිත කරන අතර, උප-සත්‍යාපන තොරතුරු භූමිකාවේ `TenantRole.credential` වෙතින් ලබා ගනී. භූමිකාවේ `rolvaliduntil` (`TenantRole.valid_until_us`) කල් ඉක්මවී ඇත්නම්ද `28P01` මඟින් ප්‍රතික්ෂේප කරනු ලැබේ; පාරිභෝගිකයාට මෙයින් රහස්සුපද වැරදිද හෝ සත්‍යාපන තොරතුරු කල් ඉක්මවීද යන්න වෙන්කර හඳුනාගත නොහැක. සාර්ථක වූ පසු PG 19 අනුක්‍රමය අනුව `server_version=19.0`, `server_version_num=190000`, කේතනය, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` සහ `is_superuser` යවා, ඉන්පසු `BackendKeyData` සහ පළමු `ReadyForQuery` යවයි.

`SessionIdentity` සත්‍යාපනය වන විට එක් වරක් ලියනු ලබන අතර, සක්‍රිය සහ නැවතුම් සම්බන්ධතා අතර `Rc<SessionIdentity>` ලෙස බෙදාගනු ලැබේ; එහි දත්ත සමුදා නාමය සරල නාමයක් වන අතර නාලිකාවේ `pg_database.datname` එකට ගැළපේ.

## ප්‍රශ්න ප්‍රොටෝකෝලය

සරල ප්‍රශ්න ඉහළ මට්ටමේ අවසන් විභාජක අක්ෂරය අනුව කොටස් කරයි. කොටු කිරීමට `anydb_parser` හි ශබ්ද විශ්ලේෂකය භාවිත කරන බැවින්, උද්ධරණ, ඩොලර් ආශ්‍රිත යොමු, අදහස් සහ ඉස්කේප් කළ පෙළ තුළ ඇති අවසන් විභාජක අක්ෂර වැරදියෙන් කොටු නොවේ. එක් ප්‍රකාශයක් වැරදුණහොත් ඉන්පසු වන ප්‍රකාශ නතර කරයි.

විස්තාරිත ප්‍රශ්න `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` සහ `Sync` සහාය දක්වයි. වැරැද්දක් සිදු වූ පසු `Sync` තෙක් පැකට් නොසලකා හරියි; `Execute` විසින් `max_row` සීමාවට ළඟා වූ විට `PortalSuspended` ආපසු ලබා දෙයි.

`SET TRANSACTION SNAPSHOT '<id>'` ක්‍රියාකාරී කොටසක් පිටතදී `25001` ආපසු ලබා දෙන අතර, ක්‍රියාකාරී කොටසක් ඇතුළතදී සමස්ත ක්ලස්ටර් ස්නැප්ෂොට් එක සමඟ සම්බන්ධ කිරීම සඳහා ක්‍රියාත්මකකරු වෙත භාර දෙයි.

## ප්‍රතිනකලන වෙන්කිරීම

`replication=database` සම්බන්ධතාවය ප්‍රතිනක්ෂේපණ ස්තරයට සම්පූර්ණයෙන් භාර නොදෙනු ලැබේ. සෑම සරල ප්‍රශ්න කොටසක් සඳහාම එය ප්‍රතිනක්ෂේපණ අණුවක්ද යන්න පළමුව පරීක්ෂා කරයි: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` වැනි අණු `ReplHandlerSpi` වෙත යවන අතර, අනෙකුත් සියල්ල තවමත් SQL ලෙස පවතී. එකම සම්බන්ධතාවයෙන් `BEGIN`, `COPY ... TO STDOUT` සහ `START_REPLICATION` අනුපිළිවෙලින් ක්‍රියාත්මක කළ හැක, PG 19 හි `CreateSubscription` සහ tablesync සඳහා අනුවර්තනය කරයි.

`START_REPLICATION` ආපසු ලබා දෙන ප්‍රවාහය `CopyBothResponse`, `CopyData`, `CopyDone` සහ `CommandComplete` ලෙස කේතනය කරන අතර, එමෙන්ම සබ්ස්ක්‍රයිබරයා විසින් යවන `StandbyStatusUpdate` ද කියවයි.

## කාලසීමාව ඉක්මවීම

GUC පහම `EffectiveTimeout::resolve(session, tenant, database, role)` මඟින් ගණනය කරන අතර, සෑම ස්තරයක්ම ශුන්‍ය නොවන අවම අගය ගනී. `0` යනු එම ස්තරය සඳහා අගයක් නොමැති බව පමණක් දක්වන අතර, ඉහළ ස්තරයේ උපරිම සීමාව අක්‍රිය කළ නොහැක; සමස්ත ක්‍රියාකාරී කාලය සඳහා දැඩි උපරිම සීමාවක් නොමැත.

| GUC | SQLSTATE | මට්ටම |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, සැබෑ ලොක් බලා සිටින කාලය තුළ පමණක් කාලය ගණනය කරයි; statement එකට ද එකම වේලාවේ කාලසීමාව ඉක්මවුමේදී මෙයට ප්‍රමුඛතාවය |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

කාලසීමාව ඉක්මවීම, අවලංගු කිරීම සහ සම්බන්ධතාවය කැඩීම සියල්ලම පළමුව `AbortToken` ක්‍රියාත්මක කර, ඉන්පසු `abort_and_rollback()` කැඳවා pessimistic ලොක් සහ අසම්පූර්ණ transaction මුදා හරවයි.

tenant, database සහ role සඳහා උපරිම සීමා login වේලාවේදී වෙනස් කළ නොහැකි `SessionIdentity` තුළ ලියනු ලැබේ; සෑම `SET` කිරීමකින් පසු මෙම සීමා අනුව නැවත සොයා ගනී. සත්‍යාපිත සම්බන්ධතාවයකට පසුව පහත දමන ලද metadata සීමා දැනගැනීමට නම් නැවත login විය යුතුය.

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
- `Require`: plaintext ආරම්භයකට `28000` ආපසු ලබා දේ; tenant හි `require_tls` ද `28000` ආපසු ලබා දේ.

SNI transport integrator විසින් `serve_conn` වේලාවේ සපයනු ලැබේ. `pg/net` හි වත්මන් listener එක SNI අනාවරණය නොකරයි; production entry default tenant හෝ `options`/compound role name භාවිතයෙන් routing සම්පූර්ණ කරයි; පරීක්ෂණ SNI සෘජුව සපයා priority ආවරණය කරයි.

## පරීක්ෂණ

integration test සඳහා සැබෑ loopback TCP සහ TLS සම්බන්ධතා භාවිත කරන අතර, SPI තුනක simulated executor ක්‍රියාත්මක කරයි:

- ආරම්භය, parameter burst, `user@tenant`, `options`, SNI, SCRAM සහ `28P01`;
- multi-statement දෝෂයකදී නැවතීම, සම්පූර්ණ `ErrorResponse` ක්ෂේත්‍ර, extended query `'E'` තත්ත්වය සහ `Sync` recovery, `PortalSuspended`;
- `replication=database` එකම සම්බන්ධතාවයක SQL සහ ප්‍රතිනක්ෂේපණ අණු මිශ්‍රණය කිරීම;
- කාලසීමාව ඉක්මවීම් පහ, tenant සීමා සහ zero-value bypass, FATAL close;
- `CancelRequest` සඳහා active සහ parked මාර්ග දෙක, වැරදි key, 3.0 සහ 3.2;
- `IdleTcpSet` park/retrieve, GUC සහ prepared statement recovery, ගැඹුරු නින්ද page serialization;
- TLS upgrade, සෘජු TLS සහ `Disabled` විසින් `N` ආපසු ලබා දීම.

ක්‍රියාත්මක කිරීම:

```text
cargo nextest run -p anydb_pg_server
```
