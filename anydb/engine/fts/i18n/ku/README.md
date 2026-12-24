# anydb_fts

Sê kapasîteyên asta duyemîn ên anydb: lêgerîna tevahî, ewlehiya asta rêzê û agahdarkirina bûyerên komekê.

Her sê pergalên alî ji hev serbixwe ne û hemû bi sêwrandina xwedîtiya yek-navendî hatine çêkirin: sesyon, kîşeya planê û destgiranên depokirinê di navbera têran de nayên parvekirin; di navbera navendan de tenê bi rêya `hio_mesh` peyam tên derbas kirin.

## Lêgerîna tevahî

`TsVector` token, cih û giraniyên li gorî rêza ferhengê hatine rêzkirin diparêze; `TsQuery` piştgirî dide `&`, `|`, `!` û hevokên cihî yên `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Rêkxistina Îngilîzî peyvên bêbandor bavêje, lê hejmartina cihan bi awayekî asayî berdewam dike; ji ber vê yekê dûrahiya hevokan ên ku peyvên bêbandor di navbera wan de hene bi PostgreSQL re yek e. Parçkirina peyvan tenê guhartina ber bi tîpên biçûk ên ASCII dike; tîpên pir-byte bi byteyên xwe yên orîjînal tên parastin.

Indeksa berevajî ne lihevhatina posting listekî tevahî di nav yek mifteyê de dike. Hemû rêz pêşgirê `t{phys}_i{idx}{scope}` parve dikin; `ShardedGin::with_prefix` dihêle ku motorên ne-SQL pêşgirê mantiqî yê `v{org}{db}V{ver}` bi kar bînin:

- `\x00 || token || \x01 || parçeya u48`: parçeyên kompreskirî, nirx `roaring::RoaringBitmap` e, her parçe herî zêde `2^16` ofsetên belgeyan dihewîne.
- `\x02 || doc_id`: rêza kompakt ji belgeyê ber bi destgiranê ve; `\x03 || cure || destgiran`: ji destgiranê ber bi hejmara belgeyê ve.
- `\x04 || token || \x01 || doc_id`: zêdekirinên `+1` / `-1` ên ku bi awayê serhêl tên nivîsandin.
- `\x06 || doc_id`: `tsvector`-a tevahî, tenê dema ku ji bo hevokan an kontrolkirina rastbûna rêzkirinê tê xwendin.
- `\x07 || doc_id`: rêza statîstîkên BM25, dirêjahiya belgeyan û frekansa her tokenê kod dike, ji ber vê yekê di rêzkirinê de ne hewce ye ku vektorê tevahî ji nû ve bê xwendin.

Hejmarên belgeyan ji aliyê rêzika `GinDoc` a `anydb_autoid` ve tên veqetandin; destpêkbûna ji nû ve, jêbirin û kompreskirin wan paşde nadin.

Hesabkirina Booleanê pêşî pirsê veguherîne bernameya paşveçûnê û paşê bi awayê dubare pêk bîne, bêyî ku ji bo her girêkê future-ek pakêtkirî biafirîne. `Not` bi skana herikbar a komplementê rêzên belgeyan dixwîne û êdî hemû belgeyan pêşî materyalîze nake; di `And` de bendên neyînî rasterast ji encamên bendên berê tên kêmkirin. Berevajîkirina hevokan û bendên bi giranî hîn jî divê li gorî cih an giranî bi awayekî rast bên kontrolkirin; ji ber vê yekê hemû namzed tên parastin û tenê bi kontrolkirina vegera tabloyê tên tengkirin. Kontrolkirina vegera tabloyê vektor û destgiranên li gorî `SCAN_PAGE` bi rûpelan dixwîne; pirsên fireh hemû vektoran di heman demê de di bîranînê de nahêlin.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Di jîngeha hilberînê de `TiKvGinStore` `GinStore` bi `SqlTxn`-a heyî ve girêdide; her rêbaza xwendin û nivîsandinê pêşî `TimeoutBudget`-a bangker kontrol dike û bi kar tîne, û heke budce derbas bibe, berî ku daxwazên komî bên şandin `Error::Timeout` vedigere. Mîhengên mayî yên `GinStore` dikarin ji bo entegrekirin û ceribandinan bên bikaranîn.

## Ewlehiya asta rêzê

`RlsPolicy` bi yek rêza `pg_policy` re têkildar e. `RlsPlanner::compile` `RlsRequest`-ekê veguherîne `using`, `check`, parastina ewlehiyê û mifteya kîşeya planê.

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

Rêzikên kombînasyonê bi PostgreSQL re yek in: polîtîkayên `PERMISSIVE` pêşî `OR` dikin, polîtîkayên `RESTRICTIVE` paşê `AND` dikin, û di navbera her du komên de `AND` tê kirin. Heke tu polîtîkaya nerm a guncaw tune be, bi awayekî bingehîn tê redkirin. Heke `role_li` ya polîtîkayê vala be, ev tê wateya `PUBLIC`.

`WITH CHECK` li ser `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` û `COPY FROM` bername dike. Heke di daxuyaniya nûvekirinê de `WITH CHECK` neyê nivîsandin, vegera `USING` tê kirin. Heke kontrol têk biçe, `Error::RlsViolation` tê vegerandin û SQLSTATE `42501` e; rapora xeletiyê yekem polîtîkayê nîşan dide ku bi rastî beşdarî îfadeya `WITH CHECK` bûye, ne polîtîkayê ku tenê di `USING` de beşdar bûye an tenê ji bo `SELECT` hatiye bikaranîn.

Parastina `LEAKPROOF` şertê polîtîkayê dike du beşan:

- `barrier.pushdown` tenê îfadeyên leakproof dihewîne û dikare bi ewlehî bê şandin jêrê depokirinê an indeksê;
- `barrier.local` îfadeyên mayî dihewîne û divê li jor parastinê bê nirxandin.

Şertên ne-leakproof ên ku bikarhêner pêşkêş dike qet berî şertê polîtîkayê nayên pêkanîn; `1 / (secret - 10)` rêzên ku ji aliyê polîtîkayê ve hatine veşartin nabîne. `AND` li gorî her bendê tê parçekirin; heke di `OR` de tenê yek şaxa ne-leakproof hebe, tevahiya `OR` li herêmî dimîne.


Mifteya kîşeya planê `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` rola derbasdar a ku piştî şîrovekirina konteksta ewlehiyê ya dîtinê hatiye diyarkirin, herwiha sînorê pola A yê ku di şertê de sabît hatiye kirin dihewîne. Dîtina `SECURITY DEFINER` li gorî rola xwediyê polîtîkayan li hev tîne û bi `SecurityMode::definer` nîşaneyên `bypass_rls`/`is_owner` yên xwediyê bi awayekî eşkere dibe; ji ber vê yekê bangkerên xwedî `BYPASSRLS` an nasnameya xwediyê tabloyê jî nikarin desthilatên vê fonksiyonê bilind bikin; `SECURITY INVOKER` nîşaneyên bangkerê bixwe bi kar tîne.

`INSERT ... ON CONFLICT DO UPDATE` û `MERGE` dikarin di yek daxuyaniyê de çend şaxan bişopînin. `RlsPlan::branch_check_li` û `branch_using_li` ji bo her çalakiyê şertên serbixwe diparêzin; `enforce_branch` û `visible_branch` tenê şaxên ku bi rastî hatine pêkanîn kontrol dikin, lê `enforce` `AND`-eke muhafezekar a hemû şaxan diparêze.

`FilterPlan::barrier` nîşan dide ka piştî yekkirina şertê polîtîkayê û şertên bikarhêner hîn jî parastin pêwîst e an na; heta heke hemû polîtîka leakproof be jî, heke şertên bikarhêner ne-leakproof bin, ev nîşane hîn jî rast e.

## Agahdarkirina komekê

`NotifyBuffer` di nav danûstandinê de `NOTIFY`-an bi demkî diparêze:

- Sînorê barê 8000 byte e û sînorê navê kanalê 63 byte e;
- Di heman danûstandinê de `(kanal, bar)` tên paqijkirin;
- `SAVEPOINT` kûrahiyê tomar dike, `RELEASE` agahdarkirinên qata hundirîn bi qata dêûbav re dike yek, û `ROLLBACK TO` tenê yên qata hundirîn bavêje;
- Tenê dema ku aliyê bangker `COMMIT` dike, `commit_buffer` agahdariya saxmayînê dinivîse `MutationOverlay`-a heman tranzaksiyonê.

Mifteyên `SYS_NOTIFY_LOG` ev in:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Hemû skan û GC ji pêşgirê `(org_id, database_id)` dest pê dikin û ji organîzasyonên din nayên dîtin. Binketên demê li gorî TSO, her 60 saniyeyan bi mîlîçirkeyên fizîkî tên parçekirin; GC tenê binketên temam dipakije û dest bi binketa niha nade.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` di dema avakirinê de `now_tso`-ya destpêkê werdigire û ji wê morkirina demê ve dest bi abonebûnê dike; dîroka ji berê ve nayê dubare lîstin. `poll` her carê ji wê asta avê ji nû ve skan dike û li gorî mifteyên mayînde dubareyan paqij dike: mifte li gorî `start_ts` tên rêzkirin, lê tranzaksiyon li gorî rêza pejirandinê tên dîtin. Heke rêza mifteyan wek asta avê were bikaranîn, tranzaksiyonên dirêj ên dereng hatine pejirandin dê her tim bên derbaskirin. Koma paqijkirina dubareyan bihayê vê rastbûnê ye; `advance_since_ts` asta avê ber bi sînorê pejirandina ewle ya GC ve pêş dixe û hemû mifteyên di bin wê sînorê de paqij dike, da ku di abonebûnên demdirêj de mezinahiya komê sînordar bimîne.

`poll` çarçoveya `'A'` dixe nav rêza danûstandinê ya armancê, paşê bi `CoreWakeGate`-a `WakeMatrix` Worker Core-ê têkildar vediguhezîne; core-ên ku dixebitin gaziyên pergalê çênakin, tenê li ser sînorê razanê bi rastî tên vekirin. `drain_core_frame_li` hemû çarçoveyên şandina core-ekê dide Infra Core, da ku ew bi rêya mesh bişîne; di dawiyê de `SessionNotifyQueue` bi xwe ji aliyê Worker Core ve tê ragirtin û bi `ready_for_query` tê berdan.

Çarçoveyên her danûstandinê tenê li ser sînorê `ReadyForQuery('I')` tên şandin. Li ser sînorên `T` an `E` hîn jî tên veşartin, ji ber vê yekê agahdarî di navbera rêzên `DataRow` ên pirjimar de nayê têxistin.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Sînordariyên bikaranînê

- Indeksek û komeke abonebûna kanalê ji aliyê core-ekê ve tên xwedîkirin; nivîskar bîranînê parve nakin û di navbera core-an de bi `hio_mesh` radest dikin.
- Ji bo cihê belgeyê `u16` tê bikaranîn; belgeyeke yekane dikare 16383 cihên tokenan nîşan bide.
- Parçekirina peyvan tenê mezin û biçûkên ASCII yekdike; parçeker stamirasyonê nake, û mîhengê `english` tenê peyvên bêbandor filtre dike.
- Operandên devereke cihê peyvan divê token an zincîreke devereke peyvan bin; dema bin-îfadeyên Boolean beşdarî `<->` dibin, nikarin navbera cihê bidin.
- `NotifyHub` li gorî asta avê ya asta Hub abone dibe û bi paqijkir
- `drain_core_frame_li` xala ragihandina navbera core-yan e: çarçove ji mûşebûna Hubê derdikeve û bi mesh digihîje Worker-a ku ev seans li cem wê ye.
- GC bi yekeyên tam ên bucket-a demê dixebite; bucket-a niha zû nayê paqijkirin.

## Test

`engine/fts/tests/` serwerî dike:

- Hevparçeyên peyvên bi frekansa bilind di navbera shard-yan de û yekkirina wan a kompresyonkirî. Test ji berî sînorê shard-an dest bi veqetandina hejmarên belgeyan dike, piştrastî dide yekkirina xweber, valakirina destanî ya zêdekirinan û yekbûna komên hit berî û piştî yekkirinê;
- Phrase `<->` û dûrahiya `<N>`, tombstone û ji nû ve avakirin;
- Kombînasyonên nerm/tund ên RLS, redkirina standard, `42501` ya `WITH CHECK`, kontrolkirina şaxên ON CONFLICT/`MERGE`, astengiya `LEAKPROOF`, domaina pola A û mifteyên cache-a planê;
- Rakirina dubareyên agahdariyan, vegerandina `SAVEPOINT`, tomarkirina commit/rollback di logê de, veqetandina organîzasyon û pargîdaniyan, nevedîtina dîroka destpêkê, transactionên commit-a dereng, ragihandina çarçoveyan navbera core-yan, hişyarkirina core-ên xew, sînorên çarçoveyên `ReadyForQuery('I')`.
