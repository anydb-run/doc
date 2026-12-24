# anydb_pg_server

anydb: state machine ng session ng PostgreSQL 19: pag-authenticate sa pag-login, paghihiwalay ng SQL at replication protocol, limang uri ng timeout, at pagpapakada ng idle na koneksyon.

## Anong problema ang nilulutas

Nareresponsable lamang ng `pg/net` ang pagpapadala at pagtanggap ng mga byte at ang TLS handshake; inilalantad naman ng engine ang mga interface para sa SQL at replication, kaya may isang layer ng protocol state machine pa sa pagitan nila. Kinakumpleto ng crate na ito ang layer na iyon: inii-parse nito ang `StartupMessage` bilang isang login request, ginagawa nito ang SCRAM-SHA-256 authentication sa pamamagitan ng organisasyon routing, at pagkatapos ay iniaassign nito ang mga sunod na mensahe ayon sa syntax sa `SqlSessionSpi` o `ReplHandlerSpi`.

Ang session ay nananatili sa `hio` core kung saan ito unang tumanggap ng koneksyon. Sa runtime, walang cross-core lock, atomic counter, o shared session state; ang mga idle na koneksyon ay hindi rin nagpapanatili ng task o timer.

## Arkitektura

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadata ng organisasyon, database, at role
      |
      +-- SqlSessionSpi      simpleng query, extended query, execution, at rollback
      +-- ReplHandlerSpi     mga command na replication=database at CopyBoth stream
```

Ang `Server<S, R, A>` ay may tatlong generic na SPI: ang `S` ay nagsasagawa ng SQL, ang `R` ay humahawak ng replication, at ang `A` ay nag-parse ng metadata ng login at nagbe-verify ng quota ng koneksyon. Bukod dito, ang `SessionOpenSpi` ang lumilikha ng mga instance ng `S` at `R` matapos ang matagumpay na authentication.

Ang `Server::stat()` ay nagbabalik ng `ServerStat` para sa core na ito, kung saan ang `active()` ay ang bilang ng mga rehistradong session, at ang `idle()` ay ang bilang ng mga nakapakinggad na koneksyon; pareho itong bilang na nakaimbak sa `Cell`, kaya direktang mababasa ng management endpoint sa parehong reactor.

## Maayos na paghinto

Kapag natanggap na ang `stop`, aalisin ang accept task. Sunod-sunod na ginagawa ng `Server::run` ang mga sumusunod:

1. kinukuha ang bawat koneksyon mula sa idle table, ipinapadala ang `FATAL 57P01` (`terminating connection due to administrator command`), pagkatapos ay isinasara at inilalabas ang slot;
2. naghihintay sa loob ng `ServerCfg::shutdown_grace` (30 segundo bilang default) para makumpleto ng mga aktibong session ang kanilang gawain;
3. kapag lumipas na ang timeout, tinatawag ang `CancelRegistry::abort_all` para sa mga session na rehistrado pa rin, upang i-rollback ng mga executor ang kanilang gawain;
4. habang naghihintay ang mga session sa pagitan ng dalawang frame, nakikinig din sila sa abort token. Kaya, ang paghinto o pag-cancel ay maaaring gumising sa pagbabasa at unang mag-rollback; ang mga session na nananatiling blocked ay kinakansela naman ng task handle, para matiyak na hindi maghihintay nang walang hanggan ang paghinto.

## Paggamit

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Isang beses lang ito bubuuin sa bawat core; opsyonal ang CancelCfg para sa cross-core CancelRequest.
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
  // Ang listener ay i-bi-bind ng caller gamit ang net configuration; tingnan ang mga examples at integration tests.
  let _ = (server, listener, open);
}
```

Ginagawa ng `ServerCfg::listener_cfg` ang `Disabled` na "walang certificate, at ang `SSLRequest` ay sumasagot ng `N`"; ipinagpapaliban nito ang pagtanggi sa `Require` hanggang sa startup packet stage, kaya maaaring magbalik ng `28000` sa client sa halip na direktang putulin ang koneksyon.

## Startup at login

Sinusuportahan ng `StartupMessage` ang `user`, `database`, `options`, `org`, at `replication=database`.

Ang pangunahing bersyon ay dapat 3; kung mas mataas sa 3.2 ang pangalawang bersyon, babalik ito sa 3.2 at unang magpapadala ng `NegotiateProtocolVersion`. Ang mga hindi kilalang startup parameter na nagsisimula sa `_pq_.` ay ibabalik din sa pamamagitan ng mensaheng ito, para malaman ng client kung aling mga protocol extension ang hindi tinanggap.

Sinusuri ang pinagmulan ng organisasyon ayon sa sumusunod na prayoridad:

1. ang `<org>.domain` mula sa TLS SNI;
2. ang `options -c org=...` o `-c anydb.org=...`;
3. ang pinagsamang pangalan ng role na `<role>@<org>`;
4. ang default na organisasyon para sa single-organisasyon o embedded deployment configuration.

Ibinabalik ng `EngineAuthSpi` ang mga role, database, at maximum timeout na hiwalay ayon sa organisasyon gamit ang `(org_id, name)`; pagkatapos ay sinusuri nito ang `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)`, at kung lumampas, ibinabalik ang `53300`.

Palaging SCRAM-SHA-256 ang ginagamit para sa authentication, at ang verifier ay kinukuha mula sa `OrgRole.credential` ng role. Kung nag-expire na ang `rolvaliduntil` (`OrgRole.valid_until_us`) ng role, tinatanggihan din ito gamit ang `28P01`; hindi ito matutukoy ng client kung dahil ba ito sa maling password o sa pag-expire ng credentials. Pagkatapos ng tagumpay, ipinapadala ayon sa pagkakasunod-sunod ng PG 19 ang `server_version=19.0`, `server_version_num=190000`, encoding, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings`, at `is_superuser`, at pagkatapos ay ang `BackendKeyData` at ang unang `ReadyForQuery`.

Ang `SessionIdentity` ay isinusulat nang isang beses lang sa panahon ng authentication, at ibinabahagi bilang `Rc<SessionIdentity>` sa pagitan ng aktibo at nakapakinggad na session; ang pangalan ng database dito ay plain name lang, na tumutugma sa `pg_database.datname` sa directory.

## Protocol ng query

Ang mga simpleng query ay hinahati batay sa semicolon sa top level. Ginagamit para dito ang lexical analyzer ng `anydb_parser`, kaya hindi mali ang paghahati dahil sa mga semicolon sa loob ng quote, dollar sign reference, comment, o escaped string. Kapag nagkamali ang isang statement, ititigil na ang pagproseso sa mga sumunod.

Sinusuportahan ng extended query ang `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush`, at `Sync`. Kapag nagkamali, babalewalain ang mga mensahe hanggang sa makarating sa `Sync`; kapag naabot na ng `Execute` ang `max_row`, magbabalik ito ng `PortalSuspended`.

Ang `SET TRANSACTION SNAPSHOT '<id>'` ay magbabalik ng `25001` kung nasa labas ng transaction block; kung nasa loob naman, ipapasa ito sa executor para iugnay sa snapshot ng buong cluster.

## Paghihiwalay ng replication

Ang koneksyon na may `replication=database` ay hindi buo na ipinapasa sa replication layer. Bawat simpleng query fragment ay una nang sinusuri kung replication command o hindi: ang `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` atbp. ay pumapasok sa `ReplHandlerSpi`, ang iba ay SQL pa rin. Isang koneksyon ay maaaring maghuling `BEGIN`, `COPY ... TO STDOUT`, at `START_REPLICATION` — angkop sa `CreateSubscription` at tablesync ng PG 19.

Ang stream na naibabalik ng `START_REPLICATION` ay naka-encode ayon sa `CopyBothResponse`, `CopyData`, `CopyDone`, at `CommandComplete`, habang binabasa rin ang `StandbyStatusUpdate` na nanggaling sa subscriber.

## Timeouts

Ang limang GUC ay kinakalkula lahat ng `EffectiveTimeout::resolve(session, org, database, role)`, kung saan kinukuha ang pinakamaliit na non-zero value sa bawat layer. Ang `0` ay nangangahulugan lamang na hindi ito itinakda sa layer na iyon at hindi nito maaaring patayin ang limitasyon ng mas mataas na layer; walang pangkalahatang hard limit sa runtime.

| GUC | SQLSTATE | Antas |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, tinuturan lamang sa aktwal na lock wait period; may priority kapag sabay-sabay na dumating ang deadline ng statement |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Ang timeout, cancel, at disconnect ay una nang mag-trigger ng `AbortToken`, katapos ay tumatawag ng `abort_and_rollback()` para labasin ang mga pessimistic lock at hindi pa naka-commit na transaksyon.

Ang mga limitasyon para sa organisasyon, database, at role ay isinusulat sa `SessionIdentity` na hindi na mababago sa oras ng login; pagkatapos ng bawat `SET`, muling kinakalkula ang mga ito batay sa mga limitasyong iyon. Kung kailangang mapansin ng isang authenticated connection ang mga pagbaba sa metadata limit na nangyari pagkatapos, kailangan itong mag-log in muli.

Ang session ay nag-e-expose rin ng `anydb.on_conflict_defer_autoid` (default `on`), sinasagot direkta ng `SET`, `SHOW`, `RESET`.

## Idle connections

Ang session ay naka-dehydrate kapag nasa `ReadyForQuery('I')` at ang read/write buffers ay walang laman:

- Ang socket at compact na `PgIdleSession` ay nakapark sa `anydb_net::IdleConnPool`; ang structure na ito ay may 112-byte na limit, ang auth info ay naka-share gamit ang `Rc<SessionIdentity>`, hindi naka-duplicate ang identity;
- Ang naka-park na koneksyon ay hindi nananatili ng executor tasks, timers, o active cancellation registrations; naka-retain lamang ng abort source at fixed-length key sa `IdleCancel`;
- Ang `GucDelta` at `PrepTable` ay naka-hold gamit ang `Box` as needed; sa deep sleep ay naka-serialize bilang `DehydratedOverlay`, sa pag-restore ay naka-decode ulit;
- Bawat segundo ang coarse scan ay tumatawag ng `idle_session_timeout`; kapag hit, inuubos muli ang koneksyon at ipinapadala ang `FATAL 57P05`;
- Kapag muling nabasa ang koneksyon, iniuwi mula sa idle set, binubuksan ulit ang executor, inu-restore ang mga GUC at named prepared statements, at tinutuloy ang pag-process ng mga message. Ang retrieve at close paths ay gumagamit pa rin ng `StreamCfg` ng listener, hindi na bumabalik sa default configuration.

Ang local socket ay walang parking path, kaya ang `ServerCfg.idle_park` ay awtomatikong naka-off para sa ito; ang session ay nananatiling active.

## Cancellation

Ang active na koneksyon ay naka-imbak ng fixed-length MAC ng key sa `CancelRegistry`. Ang protocol 3.0 ay gumagamit ng 4-byte key, ang protocol 3.2 ay gumagamit ng derived na 16-byte key; ang lahat ng verification ay constant-time.

Ang idle na koneksyon ay hindi naka-retain ng `CancelRegistry` entry; naka-retain lamang ng isang parking item na may abort source at fixed-length key: pagdating ng `CancelRequest`, ini-derive at pinagbabahagi muli base sa `pid`, `conn_epoch`, at protocol version. Ang cancellation ay idadagdag sa `CancelHub` papunta sa core ng koneksyon, nagwewake ng naka-hold na statement; ang naka-park na koneksyon ay tinatanggap ang `57014` at pinapatay sa susunod na scan.

## Transport security

- `Disabled`: walang certificate, ang `SSLRequest` ay may sagot na `N`, tinitiyak ang plaintext.
- `Allow`: ang iisang listener ay tumatanggap ng plaintext at TLS nang sabay, na-aa-support ang PG 17 direct TLS na may `0x16` start at kernel TLS offload.
- `Require`: kung nagsimula nang walang encryption, ibinabalik ang `28000`; kung naka-set din ang `require_tls` ng organisasyon, ibinabalik din ang `28000`.

Ang SNI ay ipinapasa ng transport integration layer sa `serve_conn`. Hindi inilalantad ng kasalukuyang listener ng `pg/net` ang SNI; sa production, ginagamit ang default na organisasyon o ang `options`/pinagsamang pangalan ng role para sa routing; sa testing, direktang ipinapasa ang SNI para i-overwrite ang prayoridad.

## Tests

Ang integration tests ay gumagamit ng tunay na loopback TCP at TLS connections, at may mock executors para sa tatlong SPI:

- Startup, biglaang pagbabago sa parameter, `user@org`, `options`, SNI, SCRAM, at `28P01`;
- Multi-statement stop-on-error, buong mga field ng `ErrorResponse`, extended query na may `'E'` status at `Sync` recovery, `PortalSuspended`;
- `replication=database` na may mixed SQL at replication commands sa iisang koneksyon;
- Limang timeout, pag-iwas sa limitasyon gamit ang zero value, at pagsasara dahil sa FATAL;
- Ang dalawang path ng `CancelRequest` — active at parked — maliwang key, 3.0 at 3.2;
- `IdleTcpSet` park/retrieve, GUC at prepared statement recovery, deep sleep page serialization;
- TLS upgrade, direct TLS, at `Disabled` na may sagot na `N`.

Ehukin:

```text
cargo nextest run -p anydb_pg_server
```
