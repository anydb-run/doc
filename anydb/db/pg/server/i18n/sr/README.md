# anydb_pg_server

Стање сесије PostgreSQL 19 у anydb: аутентификација и пријављивање, раздвајање SQL и репликационих протокола, пет врста истека времена, задржавање неактивних веза.

## Који проблем решава

`pg/net` je zadužen isključivo za prijem i slanje bajtova i TLS rukovanje; inžin izlaže samo SQL i replikacione interfejse, a između njih i dalje nedostaje jedan sloj protokolske mašine stanja. Ovaj crate dopunjuje taj sloj: parsira `StartupMessage` u zahtev za prijavu, nakon organizacionog rutovanja obavlja SCRAM-SHA-256 autentifikaciju, a zatim dalja poruke raspoređuje prema sintaksu na `SqlSessionSpi` ili `ReplHandlerSpi`.

Сесија увек остаје на истом `hio` језгру које је примило везу. Током рада не постоје закључавања између језгара, атомске променљиве нити заједничко стање сесије; за неактивне везе не чувају се чак ни задаци ни тајмери.

## Архитектура

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metapodaci organizacije, baze podataka i uloga
      |
      +-- SqlSessionSpi      једноставни упити, проширени упити, извршавање и поништавање
      +-- ReplHandlerSpi     наредбе replication=database и CopyBoth токови
```

`Server<S, R, A>` је генеричан над три SPI-ја: `S` извршава SQL, `R` обрађује репликацију, а `A` парсира метадату пријављивања и проверава квоте веза. Поред тога, `SessionOpenSpi` након успешне аутентификације креира инстанце `S` и `R`.

`Server::stat()` враћа `ServerStat` за ово језгро, у коме `active()` означава број регистрованих сесија, а `idle()` број задржаних веза; оба су бројачи типа `Cell`, па их управљачки крај на истом reactor-у може директно прочитати.

## Глатко гашење

Након што `stop` погоди, задатак за пријем веза излази, а `Server::run` последователно:

1. узима сваку везу из табеле неактивних веза, шаље `FATAL 57P01` (`terminating connection due to administrator command`), затим је затвара и ослобађа слот;
2. чека да активне сесије заврше у року од `ServerCfg::shutdown_grace` (подразумевано 30 секунди);
3. након истека времена позива `CancelRegistry::abort_all` за све још регистроване сесије, како извршиоци би поништили трансакције;
4. сесије током чекања између два оквира такође прате ознаке прекида, па гашење или отказивање буди читање и прво изврши поништавање; сесије које су и даље блокиране отказује управљач задатка, како би се обезбедило да гашење не чека бесконачно.

## Употреба

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Конструише се једном по језгру; CancelCfg је опционалан и служи за CancelRequest између језгара.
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
  // listener повезује позивалац помоћу мрежне конфигурације; видети examples и интеграционе тестове.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` претвара `Disabled` у „без сертификата, а `SSLRequest` одговара са `N`", док одбијање за `Require` одлаже до фазе пакета за покретање, па клијенту може да врати `28000` уместо да одмах прекине везу.

## Покретање и пријављивање

`StartupMessage` podržava `user`, `database`, `options`, `org` i `replication=database`.

Главна верзија мора бити 3; ако је споредна верзија већа од 3.2, враћа се на 3.2 и прво се шаље `NegotiateProtocolVersion`. Непознати параметри за покретање који почињу са `_pq_.` такође се враћају преко ове поруке, на основу чега клијент може да утврди које проширења протокола нису прихваћена.

Izvor organizacije parsira se po redosledu prioriteta:

1. TLS SNI u obliku `<org>.domain`;
2. `options -c org=...` ili `-c anydb.org=...`;
3. složeno ime uloge `<role>@<org>`;
4. podrazumevana organizacija za deplojmane sa jednom organizacijom ili ugrađene konfiguracije.

`EngineAuthSpi` vraća organizaciono izolovane uloge, baze podataka i granice vremena čekanja prema `(org_id, name)`; zatim validira `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)` i, u slučaju prekoračenja, vraća `53300`.

Autentifikacija uvek koristi SCRAM-SHA-256, a provizija potiče iz `OrgRole.credential` uloge. Ako je `rolvaliduntil` uloge (`OrgRole.valid_until_us`) već istekao, veza se takođe odbija kodom `28P01`, pa klijent na osnovu toga ne može da razlikuje pogrešnu lozinku od isteklih kredencijala. Nakon uspeha, u skladu sa redosledom iz PG 19, šalju se `server_version=19.0`, `server_version_num=190000`, enkodiranje, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` i `is_superuser`, zatim `BackendKeyData` i prvi `ReadyForQuery`.

`SessionIdentity` се једном записује током аутентификације и дели се као `Rc<SessionIdentity>` између активних и задржаних сесија; име базе података у њему је чисто име и подудара се са `pg_database.datname` у директоријуму.

## Протокол упита

Једноставни упити деле се по тачкама са зарезом на највишем нивоу; за поделу се користи лексер из `anydb_parser`, па тачке са зарезом у наводницима, доларским референцама, коментарима и екранираним низовима не доводе до погрешне поделе. Грешка у једној наредби зауставља све наредне изјаве.

Проширени упити подржавају `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` и `Sync`. Након грешке поруке се занемарују све до `Sync`; када `Execute` достигне `max_row`, враћа се `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` ван трансакционог блока враћа `25001`, док се унутар трансакције предаје извршиоцу за повезивање са снимком читавог кластера.

## Раздвајање репликације

Веза `replication=database` не преноси се у целини слоју репликације. Сваки једноставан део упита најпре се проверава да ли је реч о команди за репликацију: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` и сличне улазе у `ReplHandlerSpi`, док остали и даље остају SQL. Иста веза може узастопно да изврши `BEGIN`, `COPY ... TO STDOUT` и `START_REPLICATION`, ради подршке за `CreateSubscription` и tablesync у PG 19.

Ток који врати `START_REPLICATION` кодира се помоћу `CopyBothResponse`, `CopyData`, `CopyDone` и `CommandComplete`, док се истовремено читају `StandbyStatusUpdate` поруке које шаље претплатитељ.

## Време чекања

Svih pet GUC-ova računa `EffectiveTimeout::resolve(session, org, database, role)`, pri čemu se na svakom sloju uzima najmanja vrednost različita od nule. `0` označava samo da taj sloj nije podešen i ne može da isključi gornju granicu višeg sloja; ne postoji globalna kruta gornja granica u toku rada.

| GUC | SQLSTATE | Ниво |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, време се мери само током стварног чекања на закључавање, а када истекне заједно са упитом, има предност |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Истек времена, отказивање и прекид везе најпре активирају `AbortToken`, а затим се позива `abort_and_rollback()` ради ослобађања песимистичких закључавања и непотврђених трансакција.

Gornje granice organizacije, baze podataka i uloga upisuju se pri prijavi u nepromenljivi `SessionIdentity`; nakon svakog `SET`-a ponovo se rešavaju u odnosu na te granice. Da bi već autentikovana veza uočila naknadno snižene gornje granice metapodataka, mora ponovo da se prijavi.

Сесија такође излаже `anydb.on_conflict_defer_autoid` (подразумевано `on`), на које се одговара директно помоћу `SET`, `SHOW` и `RESET`.

## Неактивне везе

Сесија се дехидрира када је у стању `ReadyForQuery('I')` и када су бафери за читање и писање празни:

- сокет се заједно са компактном структуром `PgIdleSession` смешта у `anydb_net::IdleConnPool`; ова структура има максималних 112 бајтова, а информације о аутентификацији деле се помоћу `Rc<SessionIdentity>`, без копирања идентитета;
- заустављена веза не задржава задатке извршавања, тајмере нити регистрације за отказивање активних радњи, већ у `IdleCancel` задржава само извор отказа и кључ фиксне дужине;
- `GucDelta` и `PrepTable` држе се по потреби помоћу `Box`; током дубоког спавања серијализују се у `DehydratedOverlay`, а при обнављању поново се декодирају;
- једном у секунди обавља се грубо скенирање ради извршавања `idle_session_timeout`; када се погоди погодак, веза се поново преузима и шаље се `FATAL 57P05`;
- Када веза постане поново читљива, преузима се из скупа неактивних веза, поново отварају се извршавач, обнављају GUC-ови и именоване припремљене инструкције, након чега се наставља обрада порука. Путеви преузимања и затварања настављају да користе `StreamCfg` слушалице и више се не враћају на подразумевану конфигурацију.

Локални сокет нема пут за заустављање, па се `ServerCfg.idle_park` за њега аутоматски искључује, а сесија остаје активна.

## Отказивање

Активне везе у `CancelRegistry` чувају MAC фиксне дужине за кључ. Протокол 3.0 користи кључ дужине 4 бајта, а протокол 3.2 користи изведени кључ дужине 16 бајтова; провера се у свим случајевима обавља у константном времену.

Неактивне везе не задржавају унос у `CancelRegistry`, већ само заустављени унос који садржи извор отказа и кључ фиксне дужине: када стигне `CancelRequest`, кључ се поново изводи и пореди на основу `pid`, `conn_epoch` и верзије протокола. Отказивање се преко `CancelHub` доставља језгри коме припада веза и буди упит који чека; заустављена веза при следећем скенирању добија `57014` и затвара се.

## Безбедност преноса

- `Disabled`: без сертификата, `SSLRequest` враћа `N` и прихвата нешифровани текст.
- `Allow`: иста слушалица истовремено прихвата нешифровани текст и TLS, уз подршку за почетак TLS-а помоћу `0x16` у PG 17 и отоваретње TLS-а у језгру.
- `Require`: pokretanje bez šifrovanja vraća `28000`; `require_tls` organizacije takođe vraća `28000`.

SNI prosleđuje transportna integracija pri pozivu `serve_conn`. Trenutni slušalica u `pg/net` ne izlaže SNI; produkcijski ulaz rutiranje obavljaju pomoću podrazumevane organizacije ili `options`/složenog imena uloge; u testovima SNI se direktno prosleđuje da bi se prevashao redosled prioriteta.

## Тестирање

Интеграциони тестови користе стварне TCP и TLS везе преко повратног интерфејса и реализују симулиране извршаваче за три SPI-ја:

- pokretanje, nagli porast parametara, `user@org`, `options`, SNI, SCRAM i `28P01`;
- заустављање при грешци током више упита, потпуна поља `ErrorResponse`, стање проширеног упита `'E'` и обнављање помоћу `Sync`, `PortalSuspended`;
- `replication=database` са мешаним SQL-ом и командама за репликацију на истој вези;
- pet granica vremena čekanja, organizacione granice i zaobiđavanje nultim vrednostima, zatvaranje uz FATAL;
- два пута за `CancelRequest` — активан и заустављен, погрешан кључ, верзије 3.0 и 3.2;
- заустављање и преузимање у `IdleTcpSet`, обнављање GUC-ова и припремљених инструкција, серијализација странице дубоког спавања;
- надоградња на TLS, директни TLS и враћање `N` за `Disabled`.

Покретање:

```text
cargo nextest run -p anydb_pg_server
```
