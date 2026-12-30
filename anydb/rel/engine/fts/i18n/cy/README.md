# anydb_fts

Tair gallu lefel-ddau anydb: chwiliad testun llawn, diogelwch lefel-rhes a hysbysiadau digwyddiadau clwstwr.

Mae'r tri is-system yn annibynnol ar ei gilydd, pob un wedi'i dylunio ar sail perchnogaeth un craidd: nid yw sesiynau, cach cynlluniau na llawiau storio yn cael eu rhannu rhwng thrwyddau; rhwng cregyn, mae negeseuon yn cael eu pasio trwy `hio_mesh` yn unig.

## Chwiliad testun llawn

Mae `TsVector` yn cadw termiau wedi'u trefnu'n alffbetaidd, gyda'u lleoliadau a'u pwysau; mae `TsQuery` yn cefnogi `&`, `|`, `!` a phrifiau lleoliad `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Mae'r cyfluniad Saesneg yn taflu geiriau diffeithiol, ond mae cyfrif lleoliad yn parhau fel arfer, felly mae gwlch prifau sy'n croesi geiriau diffeithiol yn gyson â PostgreSQL. Dim ond is-litro ASCII y mae'n ei wneud wrth ranu gair; cadwir cymeriadau aml-byte yn eu byteddau gwreiddiol.

Nid yw'r mynegai gwrthdro yn rhoi rhestr postio gyfan mewn un allwedd. Mae pob rhes yn rhannu'r rhagflaen `t{phys}_i{idx}{scope}`; mae `ShardedGin::with_prefix` yn caniatáu i beiriannau nad ydynt yn SQL newid i ragflaen rhesymegol `v{org}{db}V{ver}`:

- `\x00 || term || \x01 || rhaniad u48`: rhaniad wedi'i gwasgu, gwerth `roaring::RoaringBitmap`, hyd at `2^16` o offset dogfen bob rhaniad.
- `\x02 || doc_id`: rhes grynion o ddogfen i law; `\x03 || math || llaw`: o law i rif dogfen.
- `\x04 || term || \x01 || doc_id`: cynyddiad `+1` / `-1` a ysgrifennir ar-lein.
- `\x06 || doc_id`: `tsvector` cyflawn, a darllenir yn unig wrth wirio prifiau neu drefnu'n fanwl.
- `\x07 || doc_id`: rhes ystadegau BM25, sy'n codio hyd y ddogfen a amlder pob term, fel nad oes angen ail darllen y fector cyflawn wrth drefnu.

Rhif dogfen a neilltuwyd gan dilyniant `GinDoc` `anydb_autoid`; ni fydd ailgychwyn, dileu na gwasgu yn eu cymryd yn ôl.

Wrth werthuso cais Boliaidd, cyfieithir y cais yn raglen sufics yn gyntaf, yna gweithredir ef yn ailadroddol heb greu `future` wedi'i becynnu ar gyfer pob nod. Mae `Not` yn sganio'r rhesi dogfen fel cyflenwad cymhwyso heb faterio'r holl ddogfennau yn gyntaf; tynnir eitemau negyddol `And` yn uniongyrchol o ganlyniadau'r eitem flaenorol. Mae gwrthdroi prifiau a gwrthdroi â phwysau yn dal angen gwirio manwl yn ôl lleoliad neu bwysau, felly cadwir y set gyfan o ymgeiswyr a chafir eu cyfyngu gan wirio'r ddogfen. Mae gwirio'r ddogfen yn darllen fectorau a llawiau fesul tudalen yn ôl `SCAN_PAGE`; ni fydd cais llydan yn cadw'r holl fectorau yn y cof ar yr un pryd.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Mewn amgylchedd cynhyrchu, mae `TiKvGinStore` yn rhwymo `GinStore` i'r `SqlTxn` presennol; mae pob dull darllen/ysgrifennu yn gwirio ac yn cymhwyso `TimeoutBudget` y galwr yn gyntaf, ac os bydd y gyllideb wedi dod i ben cyn anfon y cais grwp, dychwela `Error::Timeout`. Gellir defnyddio gweithreduadau eraill `GinStore` ar gyfer mewnblannu a phrofion.

## Diogelwch lefel-rhes

Mae `RlsPolicy` yn cyfateb i un rhes o `pg_policy`. Mae `RlsPlanner::compile` yn cyfieithu `RlsRequest` yn `using`, `check`, arffordd diogelwch a allwedd cach cynllun.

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

Mae'r rheol cyfuno yn gyson â PostgreSQL: mae polisïau `PERMISSIVE` yn gwneud `OR` yn gyntaf, polisïau `RESTRICTIVE` yn gwneud `AND` wedyn, a'r ddau grŵp yn cael eu cysylltu ag `AND`. Os nad oes polis llyfn y gellir ei chymhwyso, gwrthodir y cais yn ddiofyn. Pan fo `role_li` y polisi'n wag, mae'n golygu `PUBLIC`.

Mae `WITH CHECK` yn cwmpasu `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` a `COPY FROM`. Os nad defnyddir `WITH CHECK` mewn datganiad diweddaru, dychwylyd i `USING`. Pan fydd y gwirio yn methu, dychwylyd `Error::RlsViolation` gyda SQLSTATE `42501`; mae'r adroddiad gwall yn nodi'r polisi cyntaf a gyfrannodd yn wirioneddol at ymadrodd `WITH CHECK`, nid y polisi a gyfranogodd yn unig yn `USING` neu a ddefnyddiwyd yn unig ar gyfer `SELECT`.

Mae'r arffordd `LEAKPROOF` yn rhannu rhagdyrchiad y polisi yn ddwy ran:

- Mae `barrier.pushdown` yn cynnwys ymadroddion leakproof yn unig, a gellir eu pwyso'n ddiogel i lawr i'r storfa neu'r mynegai;
- Mae `barrier.local` yn cynnwys yr holl ymadroddion eraill, ac rhaid eu gwerthuso uwchben yr arffordd.

Ni fydd amod an-leakproof a ddarperir gan y defnyddiwr byth yn cael ei weithredu cyn rhagdyrchiad y polisi; ni all `1 / (secret - 10)` weld y rhesi a guddiwyd gan y polisi. Rhennir `AND` yn eitemau unigol; os oes gan `OR` un gangen an-leakproof, mae'r `OR` cyfan yn aros yn lleol.


Mae allwedd y cach cynllun `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` yn cynnwys y rôl ddilys wedi'i ddatrys o gytunediad diogelwch y golwg, ynghyd â chylchred modd A a gafodd ei pharatoi i'r rhagdyrchiad. Mae golwg `SECURITY DEFINER` yn cyfateb i bolisïau yn ôl rôl y perchennog, ac mae'n cludo'n amlwg fflagiau `bypass_rls`/`is_owner` y perchennog drwy `SecurityMode::definer`; felly ni all galwr sydd â `BYPASSRLS` neu statws perchennog y tabl godi hawliau'r ffwythiant hwn; mae `SECURITY INVOKER` yn defnyddio fflagiau'r galwr ei hun.

Gall datganiad `INSERT ... ON CONFLICT DO UPDATE` a `MERGE` fynd drwy nifer o gangenau. Mae `RlsPlan::branch_check_li` a `branch_using_li` yn cadw rhagdyrchiad annibynnol ar gyfer pob gweithrediad; mae `enforce_branch` a `visible_branch` yn gwirio'r cangen a weithredwyd mewn gwirionedd yn unig, tra bod `enforce` yn cadw `AND` cadarn o bob cangen.

Mae `FilterPlan::barrier` yn nodi a yw angen arffordd ar ôl cyfuno rhagdyrchiad y polisi ag amodau'r defnyddiwr; hyd yn oed os yw'r polisi'n llawn leakproof, bydd y fflag yn dal yn wir os nad yw amodau'r defnyddiwr yn leakproof.

## Hysbysiadau clwstwr

Mae `NotifyBuffer` yn cadw `NOTIFY` dros dro o fewn trafodiad:

- Uchafswm y llwyth yw 8000 baiwt, ac uchafswm enw'r sianel yw 63 baiwt;
- Dileu ailadroddiadau `(sianel, llwyth)` o fewn yr un trafodiad;
- Mae `SAVEPOINT` yn cofio'r dyfnder, mae `RELEASE` yn cyfuno hysbysiadau'r haen fewnol â'r haen rhiant, ac mae `ROLLBACK TO` yn taflu'r haen fewnol yn unig;
- Dim ond pan fydd y galwch yn `COMMIT` y bydd `commit_buffer` yn ysgrifennu hysbysiad byw i `MutationOverlay` yr un frawddeg.

Mae allwedd `SYS_NOTIFY_LOG` fel a ganlyn:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Mae pob sganio a GC yn dechrau o'r rhagflas `(org_id, database_id)`, ac nid yw'n weladwy ar draws sefydliadau. Rhennir y bwcedi amser yn ôl TSO fesul milieiliad ffisegol, bob 60 eiliad; dim ond bwcedi cyfan y mae GC yn eu dileu, heb gyffwrdd â'r bwced cyfredol.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

Mae `NotifyHub` yn derbyn `now_tso` wrth ei lunio, ac yn tanysgrifio o'r marc amser hwnnw ymlaen heb ailchwarae hanes cynharach. Ym mhob `poll`, mae'n ail-sganio o'r lefel honno ac yn tynnu dupligadau yn ôl allweddi persistiedig: mae'r allweddi'n cael eu trefnu yn ôl `start_ts`, ond mae'r frawddegau'n weladwy yn ôl eu trefn cyflwyno; pe bai trefn yr allweddi'n cael ei defnyddio fel lefel, byddai frawddegau hir a gyflwynwyd yn hwyr yn cael eu hepgor yn barhaol. Y casgliad tynnu dupligadau yw pris y cywirdeb hwn; mae `advance_since_ts` yn symud y lefel ymlaen i ffin cyflwyno diogel i GC ac yn glirio pob allwedd o dan y ffin, fel bod maint y casgliad yn aros yn gyfyngedig mewn tanysgrifiadau hirdymor.

Mae `poll` yn rhoi ffrâm `'A'` i becyn sesiwn y targed, ac yna'n defnyddio `CoreWakeGate` o `WakeMatrix` i gyfryngu'r Worker Core cyfatebol; nid yw craidd sy'n rhedeg yn cynhyrchu galwadau system, a dim ond ar ymyl cysgu y caiff ei gyfryngu mewn gwirionedd. Mae `drain_core_frame_li` yn trosglwyddo holl fframiau aros un craidd i'r Infra Core, a fydd yn eu hanfon drwy'r mesh; yn y pen draw, `SessionNotifyQueue` yw'r Worker Core ei hun sy'n ei ddal, ac yn galw `ready_for_query` i'w ryddhau.

Dim ond ar ffin `ReadyForQuery('I')` y caiff fframiau pob sesiwn eu hanfon. Ar ffiniau `T` neu `E`, maent yn parhau i gael eu storio, felly ni fydd hysbysiadau'n cael eu mewnosod yng nghanol sawl llinell `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Cyfyngiadau defnydd

- Mae un mynegai a un casgliad tanysgrifiadau sianel yn perthyn i un craidd; nid yw'r ysgrifennwyr yn rhannu cof, ac fe'u cyflwynir ar draws cregyn drwy `hio_mesh`.
- Mae safleoedd dogfennau'n defnyddio `u16`, a gall un ddogfen fynegi 16383 o safleoedd token.
- Mae'r tokenydd yn cyd-fynd â phrif a llythrennau bach ASCII yn unig; nid yw'r tokenydd yn gwneud gwreiddio, ac mae'r gosodiad `english` dim ond yn hidlo geiriau stop.
- Mae rhaid i weithredyddion y ffraisiau lleoliad fod yn tokenau neu'n gadwyni ffrasiau; pan fydd is-ddatganiadau booleaidd yn cymryd rhan mewn `<->`, ni ellir rhoi ystod lleoliad.
- Mae `NotifyHub` yn tanysgrifio yn ôl lefel lefel y Hub, gan ddibynnu ar dynnu dupligadau allweddi i sicrhau nad yw frawddegau a gyflwynwyd yn hwyr yn cael eu colli; nid yw'r log persistiedig ei hun yn becyn trefn cyflwyno.
- Mae `drain_core_frame_li` yn bwynt trosglwyddo ar draws cregyn: mae'r ffram yn gadael mapio'r Hub ac yn cyrraedd y Worker sy'n perthyn i'r sesiwn drwy'r mesh.
- Mae GC yn gweithredu yn unedau o fwcedi amser cyfan, ac ni chaiff y bwced cyfredol ei lanhau ymlaen llaw.

## Profion

Mae `engine/fts/tests/` yn cwmpasu:

- Cyffordd geiriau aml-achos ar draws rhaniadau a'u cyfuno'n gwasgiedig. Mae'r prawf yn dechrau neilltuo rhifau dogfennau o'r tu blaen i ffin y rhaniad, gan wirio bod y cyfuno awtomatig, y glirio ychwanegion â llaw, a'r casgliad cyfatebau cyn ac ar ôl y cyfuno i gyd yn gyson;
- Ffrase `<->`, pellter `<N>`, cerrig bedd ac ailadeiladu;
- Cyfuniadau rhydd/stryd RLS, gwrthod rhagosodedig, `42501` o `WITH CHECK`, gwirio canghennau ON CONFLICT/`MERGE`, rhwydwaith `LEAKPROOF`, cwmpas patrwm A ac allweddi storio cynlluniau;
- Tynnu dupligadau hysbysiadau, adfer `SAVEPOINT`, ysgrifennu log cyflwyno/adfer, ymwalgariad sefydliad a chylchgrawn, peidio ag ailchwarae hanes cychwyn, frawddegau a gyflwynwyd yn hwyr, trosglwyddo fframiau ar draws cregyn, cyfryngu craiddau cysgu, a ffiniau fframiau `ReadyForQuery('I')`.
