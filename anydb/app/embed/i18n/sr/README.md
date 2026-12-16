# anydb

`anydb` је уграђени енџин крете за anydb: у оквиру процеса спаја „једно Infra/CDC/GC језгро + N SQL радних језгара", директно позивајући каталог, извршиоца и TiKV клијент, заобилазећи кодирање/декодирање PostgreSQL Wire протокола.

Обухвата две категорије проблема:

- Апликацији или тестовима је потребно да у оквиру истог процеса покрећу стварни SQL енџин за више организација, без додатних трошкова мреже или протокола;
- Демон `anydbd` захтева поново употребљиву подлогу за извршење: избор језгара, везивање, емитовање неважећих података између језгара, агрегација наплате и грациозно гашење — све се овде централизује.

## Брзи почетак

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // додаје 1 Infra језгро, укупно 3 језгра
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` има по један слот за инстанцу по нити. Покушај дуплирања враћа `Error::DuplicateInstance`; инстанца се може поново креирати након што се прва отбаци.

## Типови језгара

- `AnyDbInstance`: поседује Infra језгро и `worker_core_cnt` радних језгара; задужен је за избор језгара, наредбено емитовање CDC неважећих података, наплату и контролне редове.
- `SessionHandle`: уграђена SQL ручица типа `!Send`, везана за тренутни реактор. Изјаве се извршавају преко `anydb_parser -> anydb_plan -> anydb_exec`; виртуелне табеле синтетише `anydb_sysview`, док `EXPLAIN` генерише `anydb_gen`. Подржава JOIN на више табела, `WHERE`, агрегацију, прозорске функције, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, експлицитне трансакције и проширене параметре протокола.
- `PgOrgAuth`: решавање пријављивања и прихватање веза на основу `OrgPlane`, рутирање по редоследу TLS SNI, параметра `org`, `user@org` и подразумеване организације, као и примена ограничења веза на нивоу организације/базе података/улоге преко `SYS_CONN_LEASE`.
- `EmbedSqlSession`: реализује `SqlSessionSpi`, омогућавајући `pg/server` да га директно управља преко PG Wire веза.
- `EmbedReplBackend`: реализује `ReplBackend` из `pg/repl`; слотов
- `UsageFlushMsg`: `Copy` segment za naplatu koji se šalje sa radnih jezgri na Infra jezgru putem `hio::chan`.

## Пруге функција

Функција `pg` омогућава цео ланац SQL извршавања, Tier-2, претрагу пуног текста и способности партиционисања, уз привлачење зависности попут `sql/*`, `anydb_fts` и `anydb_partition`; `mariadb`, `oracle` и `valkey` тренутно региструју само своје одговарајуће `EngineModuleSpi` дескрипторе без привлачења SQL стека.

Ако је потребан само engine који није PostgreSQL, користите `--no-default-features --features valkey` (или `mariadb`, `oracle`): уграђени слој тада излаже само конфигурацију, модулске дескрипторе, runtime метрике и billing исеке, док SQL типови попут `AnyDbInstance` и `EmbedSqlSession` бивају искључени из компилације.

## Поставке

`AnyDbConfig` обухвата keyspace, избор језгра, work_mem, TiKV 9 тунирање, gRPC компресију, AutoID кеш, TLS, billing flush и cold-tier placeholder-е. Када је `pd_endpoint_li` празно, користи се in-process детерминистички mock кластер; када није празно, повезује се са PD-ом, решава или креира keyspace, открива store-ове и успоставља прави TiKV клијент.

`tls_mode_explicit` бележи да ли је начин експлицитно наведен од стране оперативног особља: само инферисани начин се унапређује у `allow` када су сертификати доступни, док експлицитни `disabled` остаје непромењен. `auto_create_keyspace` контролише да ли се keyspace креира када недостаје.

Кључна ограничења:

- `default_org_timeout` представља само шаблон за време креирања за `CREATE ORG`; подразумевана вредност `0` значи без ограничења. Не постоји глобални хрда кап за timeout током runtime-а.
- Време сесије одређује се узимањем минималне ненulte вредности на нивоима org, базе података, улоге и сесије; `SET ... = 0` или преграна вредност не могу да препишу гornju ненулу грану.
- `autoid` подразумеване вредности: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` подразумева `None`.

## Семантика извршавања изрека

- `SimpleQuery` може садржати више инструкција: `execute_simple` их извршава једну по једну на границама које одређује парсер, враћа излаз сваке инструкције и зауставља се при првом неуспеху. Неуспех у оквиру експлицитне трансакције поништава текућу трансакцију и улази у стање `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` одржавају дубину тачака очувања у оквиру текуће трансакције; њихова употреба ван трансакције враћа `25P01`. `BEGIN ISOLATION LEVEL ...` покреће трансакцију на захтеваном нивоу изолације; write-skew у серијализованим трансакцијама одбија се у тренутку потврђивања провером предиката и враћа `40001`.
- Неизвршени Portal материјализује и кешира све редове при првом позиву `Execute`; накнадни позиви `Execute` само одређују подскупо на основу офсета и не понављају DML. Временски рокови проверавају се пре везивања.
- CTE-и који модификују податке најпре извршавају `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, материјализују враћене редове у `VALUES` релацију, а затим извршавају главну инструкцију; CTE-и који модификују податке без `RETURNING` нису подржани. У оквиру имплицитних трансакција цела инструкција се потврђује у истој трансакцији.
- SQL курсори се материјализују у оквиру трансакције помоћу `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` подржавају `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` и `BACKWARD`. `CLOSE` затвара један курсор или све курсоре. Курсори који нису задржани затварају се при потврђивању или поништавању трансакције. `WITH HOLD` враћа `0A000`.
- Временске ознаке инструкција, као што су `now()` и `current_timestamp`, остају доследне за све редове и изразе у оквиру исте инструкције.
- DML без `RETURNING` и даље генерише `INSERT 0 N`, `UPDATE N` и `DELETE N` на основу стварног броја погођених редова.
- `ON CONFLICT DO UPDATE` преписује само `SET` колоне из реда у сукобу. И `EXCLUDED` колоне и колоне циљне табеле могу учествовати у изразима. Када је `anydb.on_conflict_defer_autoid` омогућен, сукоби примарног кључа и јединствених индекса откривају се пре додељивања AutoID-а. Неуспех уписа поништава последњу доделу AutoID-а. Повторни сукоб на истој мети у оквиру исте команде враћа `21000`. `DO UPDATE`, `DO SELECT` и `MERGE` сваки имају сопствену изворну PostgreSQL поруку о грешци.

## Могућности другог нивоа

`SessionHandle` обрађује скуп проширених инструкција пре планера:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` и `SELECT func()` без параметара компилирају се и извршавају помоћу `anydb_plpgsql`. Тренутни хост извршава само контролу тока, доделе, `RAISE` и изразе. SQL уграђен у тело функције враћа `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` региструје дескрипторе за `anydb_trigger`. Пре и после `INSERT`/`UPDATE`/`DELETE`, тригери нивоа инструкције `BEFORE`/`AFTER` активирају се једном по догађају. Једноставни и проширени протоколи упита деле исти пут тригера. Тригери нивоа реда и табела прелаза и даље захтевају цевовод редова извршаваоца.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` креира директоријум `anydb_partition`. `partition_for(table, key)` враћа одговарајућу физичку партицију.
- `to_tsvector(...) @@ to_tsquery(...)` директно оцењује `anydb_fts`. Параметри се деле по зарезима на највишем нивоу. Зарези унутар низова се не деле. `LISTEN`/`UNLISTEN`/`NOTIFY` се прослеђују преко табеле слушања сесије у оквиру енџина. `take_notification_li()` преузима и доставља обавештења. `NOTIFY` се доставља искључиво при потврђивању трансакције. Одложене ставке се одбацују при повлачењу трансакције или неуспеху инструкције. `rls_visible(table, cmd, ...)` одређује видљивост редова користећи `RlsPolicy`/`RlsPlan`.

## Топологија и гашење

`new()` бира језгро преко `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Када је `pin_cpu_li` непразан, користи се `Placement::PinList`. Ако се везивање за процесор одбије у ограниченом контејнеру, одабрано језгро се задржава и евидентира се једно експлицитно упозорење.

`run_topology()` користи `hio::run_each` за покретање стварних `N + 1` везаних нити. Свака нит интерно позива `pin_verify`. Инфраструктурно језгро прикупља `CoreState` од свих радних језгара, прослеђује крајње тачке пријема издвојене из `ChangeWatcher` одговарајућим радним језгрима, завршава обрачунска дела и помера безбедне тачке GC-а на стварном кластеру. Свако радно језгро гради сопствени енџин и покреће циклус рада који обезбеђује позивалац.

Infra jezgro isključivo poseduje uređen CDC pipeline kataloga, koordinaciju GC i završavanje naplate. Radna jezgra ne dele poslovno stanje koje se može pisati. `CdcPipeline` projektuje potvrđene promene u kompaktne `InvalidationKey` unose. `ChangeWatcher` ih isporučuje u redosledu potvrde svakom od rukovalaca nevaženja kataloga, organizacije, AutoID i particija radnog jezgra. Kada je prstenasti red radnog jezgra pun, ažuriranja se spajaju u jedno potpuno nevaženje i isporučuju nakon oporavka, bez gubitka u tišini. Ugrađeni jedno-nitni sklop i `run_topology` dele iste `ChangeWatcher` krajnje tačke.

Jedinstveni slot je atomski flag na nivou procesa. Druga instanca u istom procesu vraća `Error::DuplicateInstance`. Flag se oslobađa nakon što se prva instanca poništi. `shutdown()` prestaje da prihvata posao i oslobađa flag. Ne generišu se nikakvi preostali handle.
