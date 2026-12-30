# anydb_fts

Uwezo tatu wa kiwango cha pili wa anydb: utafutaji wa maandishi yote, usalama wa kiwango cha mstari na taarifa za matukio ya kundi.

Mifumo mitatu ndogo hiyo ni huru; yote yameundwa kwa kuzingatia umiliki wa kiini kimoja: sesheni, kachia ya mipango na hendi za uhifadhi hazigawanywi kati ya nyuzi; kati ya viini, ujumbe hutumwa kupitia `hio_mesh` tu.

## Utafutaji wa maandishi yote

`TsVector` huhifadhi tokeni zilizopangwa kwa mpangilio wa kamusi, pamoja na nafasi na uzani; `TsQuery` inasaidia `&`, `|`, `!` na sentensi za nafasi za `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Mipangilio ya Kiingereza huondoa tokeni za kuzuia, lakaina idadi ya nafasi huendelea kama kawaida; hivyo, umbali wa sentensi zinazovuka tokeni za kuzuia huendana na wa PostgreSQL. Ugawaji wa tokeni hufanya tu ubadilishaji wa herufi kubwa hadi ndogo kwa ASCII; herufi zenye baiti nyingi huhifadhiwa kama baiti zao asili.

Fahirisi ya kinyume haiweki orodha nzima ya posting list ndani ya ufunguo mmoja. Mistari yote hugawania kiambishi cha awali `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` huiruhusu injini isiyo ya SQL kubadilisha kiambishi cha awali kuwa kiambishi cha mantiki cha `v{org}{db}V{ver}`:

- `\x00 || tokeni || \x01 || u48 sehemu`: sehemu iliyosakinishwa, ambayo thamani yake ni `roaring::RoaringBitmap`; kila sehemu huweka zaidi ya ofseti `2^16` za nyaraka.
- `\x02 || doc_id`: safu imara kutoka nyaraka hadi hendi; `\x03 || aina || hendi`: kutoka hendi hadi namba ya nyaraka.
- `\x04 || tokeni || \x01 || doc_id`: ongezeko la `+1` / `-1` linaloandikwa mtandaoni.
- `\x06 || doc_id`: `tsvector` kamili, inayosomwa tu wakati wa uthibitisho sahihi wa sentensi au upangaji.
- `\x07 || doc_id`: safu ya takwimu za BM25, inayoandika urefu wa nyaraka na marudio ya kila tokeni; hivyo, upangaji hauhitaji kusoma tena vekta kamili.

Nambari za nyaraka hutolewa na mfuatano wa `GinDoc` wa `anydb_autoid`; kuanzisha upya, kufuta na kusakinisha havirudishi nambari hizo nyuma.

Tathmini ya Boolean hatafsiri kwanza ombi kuwa programu ya sufiksi, kisha huiendesha kwa kurudia, bila kuunda future zilizofungwawa kwa kila nodi. `Not` hutumia ukaguzi wa ukamilishaji wa mtiririko kwenye mistari ya nyaraka, badala ya kutengeneza kwanza nyaraka zote; vipengele vya hasi vya `And` huvuliwa moja kwa moja kutoka matokeo ya vipengele vilivyotangulia. Kugeuka kwa sentensi na kugeuka linalo na uzani bado kunahitaji uthibitisho sahihi wa nafasi au uzani, hivyo seti kamili ya wagombea huhifadhiwa na kupunguzwa wakati wa ukaguzi wa kurudi kwenye meza. Ukaguzi huo husoma vekta na hendi kwa kuruka kwa ukubwa wa `SCAN_PAGE`; maombi mapana hayaruhusu vekta zote kuwa wazi wakati mmoja.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Katika mazingira ya uzalishaji, `TiKvGinStore` huhusisha `GinStore` na `SqlTxn` ya sasa; kila mbinu ya kusoma au kuandika huchunguza kwanza na kutumia `TimeoutBudget` ya mteja, na bajeti iliyopita muda hurejesha `Error::Timeout` kabla ya kutuma maombi ya jumla. Sehemu nyingine za utekelezaji wa `GinStore` zinaweza kutumiwa kwa ajili ya uwekaji ndani na majaribio.

## Usalama wa kiwango cha mstari

`RlsPolicy` inalingana na safu moja ya `pg_policy`. `RlsPlanner::compile` hatafsiri `RlsRequest` moja kuwa `using`, `check`, kinga ya usalama na ufunguo wa kachia ya mpango.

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

Kanuni za muunganisho zinaendana na PostgreSQL: sera za `PERMISSIVE` hufanya `OR` kwanza, sera za `RESTRICTIVE` hufanya `AND` kisha, na kundi hizo mbili hufanya `AND` kati yake. Iwapo hakuna sera rahisi zinazohusika, zinalirujwa kiotomatiki. `role_li` ya sera ikiwa tupu, inamaanisha `PUBLIC`.

`WITH CHECK` hujumuisha `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` na `COPY FROM`. Iwapo amri ya sasisho haijaandika `WITH CHECK`, hurudi kwenye `USING`. Kushindwa kwa uthibitisho hurejesha `Error::RlsViolation`, huku SQLSTATE ikiwa `42501`; taarifa ya hitilafu hutoa sera ya kwanza ambayo kwa kweli ilichangia usemi wa `WITH CHECK`, si sera iliyohusika tu katika `USING` au iliyotumiwa tu katika `SELECT`.

Kinga ya `LEAKPROOF` hugawanya masharti ya sera katika sehemu mbili:

- `barrier.pushdown` hujumuisha tu usemi ulio-leakproof, ambao unaweza kushushwa kwa usalama hadi kwenye uhifadhi au fahirisi;
- `barrier.local` hujumuisha sehemu zilizosalia, ambazo lazima tathminiwe juu ya kinga.

Masharti yasiyo-leakproof yanayotolewa na mtumiaji hayawezi kutekelezwa kabla ya masharti ya sera; `1 / (secret - 10)` haiwezi kuona mistari iliyofichwa na sera. `AND` hugawanywa kipengele kwa kipengele; iwapo tawi moja tu la `OR` halina leakproof, `OR` yote hubaki kwenye eneo la ndani.


Ufunguo wa kachia ya mpango `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` hujumuisha jukumu halali lililotolewa baada ya uchanganuzi wa muktadha wa usalama wa mtazamo, pamoja na eneo la Hali A lililowekwa katika masharti. Mtazamo wa `SECURITY DEFINER` hulinganisha sera kwa mujibu wa jukumu la mwenye wake, na hubeba wazi alama za `bypass_rls`/`is_owner` za mwenye kupitia `SecurityMode::definer`; kwa hiyo, hata mteja mwenye `BYPASSRLS` au utambulisho wa mwenye wa meza hawezi kuinua idhini za utendaji huo; `SECURITY INVOKER` hutumia alama za mteja mwenyewe.

`INSERT ... ON CONFLICT DO UPDATE` na `MERGE` zinaweza kupitia matawi mengi katika amri moja. `RlsPlan::branch_check_li` na `branch_using_li` huhifadhi masharti tofauti kwa kila hatua; `enforce_branch` na `visible_branch` huthibitisha tu tawi lililotekelezwa, ilhali `enforce` huhifadhi `AND` tahadhari ya matawi yote.

`FilterPlan::barrier` huonyesha iwapo, baada ya kuunganisha masharti ya sera na yale ya mtumiaji, bado kuna haja ya kinga; hata kama sera zote ni leakproof, alama hii bado huwa kweli iwapo masharti ya mtumiaji hayana leakproof.

## Taarifa za kundi

`NotifyBuffer` huhifadhi kwa muda `NOTIFY` ndani ya muamala:

- Kikomo cha mavuso ni baiti 8000, na kikomo cha jina la chaneli ni baiti 63;
- Ndani ya muamala mmoja, `(chaneli, mavuso)` hufutwa marudio;
- `SAVEPOINT` hurekodi kina; `RELEASE` hujumuisha taarifa za tabaka la ndani na tabaka la juu, huku `ROLLBACK TO` ikiondoa tu tabaka la ndani;
- `commit_buffer` hufikisha taarifa ya uhai kwa `MutationOverlay` ya muamala uleule tu wakati mteule anayoitumia anapotekeleza `COMMIT`.

Fungu la `SYS_NOTIFY_LOG` ni:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Uchunguzi na GC zote huanza kwa kiambishi `(org_id, database_id)`, na hazionekani kati ya mashirika tofauti. Vifungu vya wakati hugawanywa kwa milisekendi ya TSO kila sekunde 60; GC hufuta tu vifungu kamili, bila kugusa kifungu cha sasa.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` hupokea `now_tso` ya kuanzia wakati wa uundaji, huanza kujiandikisha kuanzia muhuri huo wa wakati, na hairejelei historia ya zamani zaidi. Kila `poll` huanza upya kutoka kiwango hicho na kuondoa marudio kwa kutumia fungu lililohifadhiwa: fungu hupangwa kwa `start_ts`, lakini muamala huonekana kwa mpangilio wa kuwasilishwa. Ikiwa mpangilio wa fungu utatumika kuweka kiwango, muamala mrefu uliowasilishwa baadaye utapuuzwa milele. Mkusanyiko wa kuondoa marudio ndio gharama ya uhakika huu; `advance_since_ts` husukuma kiwango hadi mpaka salama wa kuwasilishwa wa GC na kufuta fungu zote zilizo chini yake, ili ukubwa wa mkusanyiko uendelee kuwa na kikomo katika usajili wa muda mrefu.

`poll` huweka fremu ya `'A'` katika folio la mkao lengwa, kisha hutumia `CoreWakeGate` ya `WakeMatrix` kuamsha Core inayolingana ya Worker; Core inayofanya kazi haizaliti maitalo ya mfumo, na ni ukingo wa kulala tu unaouamsha kwa hakika. `drain_core_frame_li` huhamisha fremu zote zinazotarajia kutumwa za Core moja hadi Infra Core, ambayo huzituma kupitia mesh; hatimaye `SessionNotifyQueue` hushikwa na Worker Core yenyewe, kisha `ready_for_query` haitumika kuivunja.

Fremu za kila mkao hutumwa tu kwenye ukingo wa `ReadyForQuery('I')`. Ukingo wa `T` au `E` unaendelea kuhifadhiwa, hivyo taarifa hazingingi katikati ya mstari nyingi wa `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Vikwazo vya matumizi

- Fungu moja na mkusanyiko wa usajili wa chaneli hutawaliwa na Core moja; waandishi hawagawiani kumbukumbu, na mawasiliano kati ya Core hufanywa kupitia `hio_mesh`.
- Mahali pa hati hutumia `u16`, hivyo hati moja inaweza kuwakilisha mahali pa maneno 16383.
- Ugawaji wa maneno hupunguza tu herufi kubwa na ndogo za ASCII; mgawaji wa maneno haufanyi ukokotoaji wa mizizi, na usanidi wa `english` huchuja tu maneno yasiyohitajika.
- Vigezo vya uendeshaji vya sentensi za mahali lazima viwe maneno au minyororo ya sentensi; sehemu ndogo za kimantiki za Boolean hazawezi kutoa vipindi vya mahali zinaposhiriki katika `<->`.
- `NotifyHub` hujiandikisha kulingana na kiwango cha Hub, na kuhakikisha kuwa muamala uliowasilishwa baadaye hautapotea kwa kutumia kuondoa marudio kwa fungu; logi iliyohifadhiwa yenyewe si folio la mpangilio wa kuwasilishwa.
- `drain_core_frame_li` ni sehemu ya kuhamisha kati ya Core: fremu hutoa ramani ya Hub, kisha hufika kwa Worker anayemiliki mkao huo kupitia mesh.
- GC hufanya kazi kwa vifungu kamili vya wakati, na kifungu cha sasa hakifutwi mapema.

## Majaribio

`engine/fts/tests/` hujaribu:

- Sehemu ya pamoja ya maneno yanayotokea mara kwa mara kati ya sehemu na usongamano wa kuunganisha. Jaribio huanza kugawia nambari za hati kabla ya mpaka wa sehemu, halijaribu kuunganisha kwa kiotomatiki, upoaji mkono wa ongezeko, na uhakikishaji kwamba mikusanyiko ya makubaliano kabla na baada ya kuunganisha ni sawa;
- Sentensi `<->` na umbali `<N>`, mabaki ya mazishi na ujenzi upya;
- Muunganisho wa RLS laini/kali, kuzuia kwa chaguo-msingi, `42501` ya `WITH CHECK`, uhakikishaji wa matawi ya ON CONFLICT/`MERGE`, kizuizi cha `LEAKPROOF`, upeo wa Mfumo A na fungu za kumbukumbu ya mpango;
- Kuondoa marudio kwa taarifa, kurudisha `SAVEPOINT`, kuandika logi za kuwasilisha/kurudisha, kutenganisha mashirika na hifadhidata, kutorudia historia ya kuanzia, muamala uliowasilishwa baadaye, kuhamisha fremu kati ya Core, kuamsha Core zilazwa, na ukingo wa fremu wa `ReadyForQuery('I')`.
