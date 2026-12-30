# anydb_fts

Три секундарне способности система anydb: пунотекстовно претраживање, безбедност на нивоу реда и обавештења о догађајима у кластеру.

Три подсистема су међусобно независна и сви су осмишљени по принципу власништва једног језгра: сесије, кеширани планови и руковаоци складишта не деле се између нити, а између језгара поруке се преносе искључиво преко `hio_mesh`.

## Пунотекстовно претраживање

`TsVector` чува токене, положаје и тежине поређане по речничком редоследу; `TsQuery` подржава операторе `&`, `|`, `!` и фразе по положају са `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Конфигурација за енглески ј

Инвертирани индекс не смешта целу posting листу у један кључ. Сви редови деле префикс `t{phys}_i{idx}{scope}`, а `ShardedGin::with_prefix` дозвољава не-SQL покретачима да га замене логичким префиксом `v{org}{db}V{ver}`:

- `\x00 || терм || \x01 || u48 шард`: компримовани шард, вредност је `roaring::RoaringBitmap`, сваки шард држи највише `2^16` помераја докумената.
- `\x02 || doc_id`: компактани ред за мапирање документа на хендл; `\x03 || тип || хендл`: мапирање хендла на број документа.
- `\x04 || терм || \x01 || doc_id`: `+1` / `-1` инкремент за онлајн уписе.
- `\x06 || doc_id`: пун `tsvector`, чита се само при прецизној верификацији фразе или сортирања.
- `\x07 || doc_id`: BM25 статистички ред, кодира дужину документа и фреквенцију сваког терма, па сортирање не захтева поновно читање пуног вектора.

Бројеве докумената додељавалa секвенца `GinDoc` из `anydb_autoid`; поновно покретање, брисање и компресија га не враћају уназад.

Буловска евалуација најпре компилира упит у постфиксни програм, па га итеративно извршава, без креирања упакованог future-а за сваки чвор. `Not` користи стримски комплемент за скенирање редова докумената, уместо да прво материјализује све документе; негативни чланови у `And` директно се одузимају од резултата претходног члана. Негација фразе и негација са тежином и даље захтевају прецизну верификацију по позицији или тежини, па се чува скуп свих кандидата, који се сужава повратном провером табеле. Повратна провера чита векторе и хендлове по страницама према `SCAN_PAGE`, па широки упити не држе истовремено све векторе у меморији.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

У производном окружењу `TiKvGinStore` везује `GinStore` за тренутни `SqlTxn`; свака метода за читање/писање прво проверава и примењује `TimeoutBudget` позиваоца, а истекли буџет враћа `Error::Timeout` пре слања групног захтева. Остале имплементације `GinStore` доступне су за уграђивање и тестирање.

## Безбедност на нивоу реда

`RlsPolicy` одговара једном реду у `pg_policy`. `RlsPlanner::compile` компилира `RlsRequest` у `using`, `check`, безбедносни барјер и кључ кеша плана.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

Правила комбиновања усклађена су са PostgreSQL-ом: `PERMISSIVE` политике се прво спајају `OR`-ом, `RESTRICTIVE` политике `AND`-ом, а две групе се међусобно повезују `AND`-ом. Када не постоји ниједна применљива попустљива политика, приступ се по основи одбија. Празан `role_li` у политици значи `PUBLIC`.

`WITH CHECK` обухвата `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` и `COPY FROM`. Када ажурирајући упит не наводи `WITH CHECK`, враћа се на `USING`. Неуспех провере враћа `Error::RlsViolation`, SQLSTATE `42501`; грешка пријављује прву политику која је заиста допринела изразу `WITH CHECK`, а не onu која је учествовала само у `USING` или била коришћена само за `SELECT`.

Барјер `LEAKPROOF` дели предикат политике на два дела:

- `barrier.pushdown` садржи само leakproof изразе и може се безбедно спустати до складишта или индекса;
- `barrier.local` садржи преостале изразе и мора се евалуирати изнад барјера.

Кориснички не-leakproof услови никада не извршавају се пре предиката политике, па `1 / (secret - 10)` не види редове скривене политиком. `AND` се расклапа члан по члан; ако у `OR` постоји бар један не-leakproof гран, читав `OR` остаје локалан.


Кључ кеша плана `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` садржи важећу улогу након резолвирања безбедносног контекста приказа, као и домен режима A уграђен у предикат. `SECURITY DEFINER` приказ упарује политике са улогом власника и преко `SecurityMode::definer` експлицитно преноси власничке ознаке `bypass_rls`/`is_owner`, па позивалац који поседује `BYPASSRLS` или статус власника табеле не може да ескалира овлашћења те функције; `SECURITY INVOKER` користи сопствене ознаке позиваоца.

Један упит `INSERT ... ON CONFLICT DO UPDATE` или `MERGE` може да прође кроз више грана. `RlsPlan::branch_check_li` и `branch_using_li` за сваку радњу чувају независне предикате; `enforce_branch` и `visible_branch` верификују само грану која је стварно извршена, док `enforce` задржава конзервативан `AND` свих грана.

`FilterPlan::barrier` означава да ли је након споја предиката политике и корисничких услова и даље потребан барјер; чак и када су сви предикати политике leakproof, ознака остаје истинита док год кориснички услови нису leakproof.

## Обавештења кластера

`NotifyBuffer` привремено чува `NOTIFY` унутар трансакције:

- Горња граница оптерећења 8000 бајтова, назив канала највише 63 бајта;
- Де-дупликација `(канал, оптерећење)` унутар исте трансакције;
- `SAVEPOINT` бележи дубину, `RELEASE` спаја обавештења унутрашњег нивоа у родитељски, `ROLLBACK TO` одбацује само унутрашње нивое;
- `commit_buffer` upisuje obavještenje o preživljenju u `MutationOverlay` iste transakcije tek kada pozivalac izvrši `COMMIT`.

Ključevi za `SYS_NOTIFY_LOG`:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Sva skeniranja i GC počinju od prefiksa `(org_id, database_id)` i nedostupna su između organizacija. Vremenski koci dijele se na intervale od 60 sekundi prema fizičkim milisekundama TSO-a; GC briše samo cele kove i ne dodiruje trenutni koc.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` pri konstrukciji prima početni `now_tso` i počinje da prati od tog vremenskog pečata, bez pregledanja ranije istorije. `poll` pri svakom pozivu ponovo skenira od tog nivoa i uklanja duplikate na osnovu perzistentnih ključeva: ključevi su sortirani po `start_ts`, ali su transakcije vidljive redoslijedom potvrđivanja; da se za nivo koristi redoslijed ključeva, kasnije potvrđene dugotrajne transakcije bile bi trajno preskočene. Skup za uklanjanje duplikata predstavlja cenu te ispravnosti; `advance_since_ts` pomjera nivo do bezbjedne granice potvrđenih zapisa za GC i briše sve ključeve ispod te granice, čime se kod dugotrajnih pretplata održava ograničena veličina skupa.

`poll` ubacuje okvir `'A'` u red ciljne sesije, a zatim putem `CoreWakeGate` modula `WakeMatrix` budi odgovarajući Worker Core; aktivno jezgro ne izaziva sistemske pozive, već se budi tek na ivici stanja spavanja. `drain_core_frame_li` predaje sve okvire za slanje jednog jezgra Infra Core-u, koji ih šalje preko mesh-a; na kraju `SessionNotifyQueue` zadržava sam Worker Core i poziva `ready_for_query` da bi ga oslobodio.

Okviri svake sesije šalju se samo na granici `ReadyForQuery('I')`. Granice `T` ili `E` nastavljaju da ih keširaju, pa obavještenja ne ulaze između više redova `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Ograničenja korištenja

- Jedno jezgro posjeduje jedan indeks i jedan skup pretplata na kanale; pisac ne dijeli memoriju, a između jezgara se podaci dostavljaju putem `hio_mesh`.
- Pozicije u dokumentu koriste `u16`, pa jedan dokument može da predstavi 16383 pozicije tokena.
- Tokenizacija samo objedinjuje ASCII velika i mala slova; tokenizator ne vrši stemovanje, a konfiguracija `english` samo filtrira stop-riječi.
- Operandi za frazu pozicije moraju biti tokeni ili lanci fraza; boolevske podizrazi koji učestvuju u `<->` ne mogu da zadaju interval pozicija.
- `NotifyHub` se pretplaćuje na nivou Hub-a i pomoću uklanjanja duplikata po ključu obezbeđuje da se kasnije potvrđene transakcije ne izgube; sam perzistentni dnevnik nije redoslijed potvrđenih zapisa.
- `drain_core_frame_li` predstavlja tačku predaje između jezgara: okviri napuštaju mapiranje Hub-a i preko mesh-a stižu do Workera koji posjeduje tu sesiju.
- GC radi po cijelim vremenskim kocima i trenutni koc se ne čisti unaprijed.

## Testiranje

`engine/fts/tests/` pokriva:

- Presjek visoko-frekventnih riječi između šarvova i komprimesovano spajanje. Test počinje dodjelom brojeva dokumenata prije granice šarva i provjerava automatsko spajanje, ručno brisanje inkremenata te dosljednost skupova pogodaka prije i nakon spajanja;
- Fraza `<->` i rastojanje `<N>`, nadgrobne ploče i ponovna izgradnja;
- Kombinacije RLS režima opušten/strog, podrazumijevano odbijanje, `42501` za `WITH CHECK`, provera grana ON CONFLICT/`MERGE`, barijera `LEAKPROOF`, opseg modala A i ključevi keširanja planova;
- Uklanjanje duplikata obavještenja, povlačenje putem `SAVEPOINT`, pisanje dnevnika pri potvrđivanju/povlačenju, izolacija organizacija i baza podataka, nepregledavanje istorije pri pokretanju, kasnije potvrđene transakcije, predaja okvira između jezgara, buđenje jezgara u spavanju i granice okvira `ReadyForQuery('I')`.
