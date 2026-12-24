# anydb_fts

Trí chumas leibhéal 2 a bhaineann le anydb: cuardach iomlán, sábháilteacht ar leibhéal sraithe agus fógraíocht tharlaíochtaí comhla.

Tá na trí fho-thógra neamhspleách ar a chéile, agus tá siad deartha de réir seilbh aon chroí amháin: ní roinntear seisiúin, taisceadán pleanála ná láimhseálaithe stórála idir snáithíní, agus ní sheoltar teachtaireachtaí idir croíthe ach trí `hio_mesh`.

## Cuardach iomlán

Coinníonn `TsVector` téarmaí, suíomhanna agus meáchain ordaithe de réir ord leicisigh; tacaíonn `TsQuery` le `&`, `|`, `!` agus frásaí suímh `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Scriosann an chumraíocht Béarla focail stoptha, ach leanann an comhaireamh suímh ar aghaidh mar is gnách; dá bhrí sin, tá spásáil frásaí a théann thar fhocail stoptha comhsheasmhach le PostgreSQL. Ní dhéantar ach litreacha beaga ASCII a chomhchuibhriú le linn roinnte focail; coinnítear carachtair ilbhite mar atá iad ar bhonn bhiteanna.

Ní chuirtear liosta postála iomlán isteach in eochair amháin sa chló inbhéartaithe. Roinneann na sraitheanna uile an réimír `t{phys}_i{idx}{scope}`; ligeann `ShardedGin::with_prefix` do inneall neamh-SQL réimír loighciúil `v{org}{db}V{ver}` a úsáid ina áit:

- `\x00 || téarma || \x01 || roinnt u48`: roinnt comhbhrúite, agus `roaring::RoaringBitmap` mar luach; ní bhíonn níos mó ná `2^16` dísleacht doiciméid in aon roinnt amháin.
- `\x02 || doc_id`: sraith chomhbhrúite ó dhoiciméad go láimhseála; `\x03 || cineál || láimhseála`: ó láimhseála go huimhir doiciméid.
- `\x04 || téarma || \x01 || doc_id`: méadú `+1` / `-1` a scríobhtar ar líne.
- `\x06 || doc_id`: `tsvector` iomlán, nach léitear ach agus frásaí nó seiceálacha cruinn ordaithe á ndéanamh.
- `\x07 || doc_id`: sraith staitisticí BM25, a chódú fad an doiciméid agus minicíocht gach téarma, ionas nach gá an veicteoir iomlán a ailéamh le haghaidh ordaithe.

Comhaithníonn seicheamh `GinDoc` de chuid `anydb_autoid` uimhreacha doiciméid; ní bhruítear iad ar ais le hathsholáthair, le scriosadh ná le comhbhrú.

Comhchlóscríobhtar ceist booleach ar dtús ina chlár postfíochta, ansin déantar é a chur chun feidhme go hitearatach, gan future bogtha a chruthú do gach nóid. Úsáideann `Not` scanadh i sruth chun coipthe na sraitheanna doiciméad a dhéanamh, seachas na doiciméid uile a mhatarú ar dtús; díoltar na míreanna diúltacha in `And` díreach as toradh na míre roimhe sin. Fós féin, caithfear diúltú frásaí agus diúltú meáchain a sheiceáil go cruinn de réir suímh nó meáchain, agus mar sin coinnítear an tsraith iomlán iarrthóirí, agus cuirtear í faoi chois trí sheiceáil ar ais sa tábla. Léitear veicteoirí agus láimhseálaithe de réir leathanaigh `SCAN_PAGE` le linn an tseiceála ar ais sa tábla; ní choinníonn ceist leathan na veicteoirí uile sa chuimhne ag an am céanna.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Sna timpeallachtaí táirgeachta, nascann `TiKvGinStore` `GinStore` leis an `SqlTxn` reatha; seiceálann agus cuirtear `TimeoutBudget` an ghlaoiteora i bhfeidhm roimh ré ag gach modh léitheoireachta agus scríbhneoireachta, agus má théann an buiséad thar dáta, aisghairtear `Error::Timeout` sula seoltar iarratais bhaisc. Is féidir an chuid eile den chur chun feidhme `GinStore` a úsáid le haghaidh ionsú agus tástála.

## Sábháilteacht ar leibhéal sraithe

Freagraíonn `RlsPolicy` do shraith amháin i `pg_policy`. Comhchlóscríobhann `RlsPlanner::compile` `RlsRequest` ina `using`, `check`, bac sábháilteachta agus eochair taisceadáin pleanála.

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

Tá na rialacha cumaisc comhsheasmhach le PostgreSQL: déantar `OR` ar dtús ar bheartais `PERMISSIVE`, déantar `AND` ar bheartais `RESTRICTIVE`, agus déantar `AND` idir an dá ghrúpa. Mura bhfuil aon bheartas maol in annfeidhme ann, diúltófar go huathoibríoch. Má tá `role_li` beartais fágtha folamh, ciallaíonn sé `PUBLIC`.

Cumhdaíonn `WITH CHECK` `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` agus `COPY FROM`. Mura scríobhtar `WITH CHECK` i gcás gníomh `UPDATE`, téitear ar ais go `USING`. Má theipeann ar an seiceáil, aisghairtear `Error::RlsViolation` agus is é `42501` an SQLSTATE; tugann an t-earráid an chéad bheartas a thug rannchuidiú iarbhír don choinníoll `WITH CHECK` le fios, seachas beartas nach raibh rannpháirteach ach in `USING` nó a úsáideadh le haghaidh `SELECT` amháin.

Roinneann bac `LEAKPROOF` coinníoll an bheartais ina dhá chuid:

- Ní bhíonn `barrier.pushdown` ach in eispéiris leakproof, agus is féidir é a phutadh síos go sábháilte chuig an stóras nó an cló;
- Bíonn na heispéiris eile i `barrier.local`, agus caithfear iad a mheas os cionn an bhaic.

Ní dhéantar coinníollacha neamh-leakproof a sholáthraíonn an t-úsáideoir a chur chun feidhme riamh roimh choinníoll an bheartais; ní fheicfidh `1 / (secret - 10)` na sraitheanna atá i bhfolach faoin mbeartas. Roinntear `AND` mír ar mhír; má tá fiú aon ghéag neamh-leakproof in `OR`, fanann an `OR` iomlán sa treo áitiúil.


Áirítear sa phacáiste eochair taisceadáin pleanála `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` an ról bailí a fuarthas tar éis comhthéacs sábháilteachta an radhairc a pharsáil, chomh maith le raon feidhme an phatrúin A a ddaingníodh sa choinníoll. Meaitseálann radharc `SECURITY DEFINER` beartais de réir ról an úinéara agus iompraíonn sé go follasach comharthaí `bypass_rls`/`is_owner` an úinéara trí `SecurityMode::definer`; dá bhrí sin, ní féidir le glaoiteoir a bhfuil `BYPASSRLS` nó stádas úinéara an tábla aige cumhachtaí an fheidhme a ardú; úsáideann `SECURITY INVOKER` comharthaí an ghlaoiteora féin.

Féadann `INSERT ... ON CONFLICT DO UPDATE` agus `MERGE` roinnt ghéag a rith laistigh de chéad abairt amháin. Coinníonn `RlsPlan::branch_check_li` agus `branch_using_li` coinníollacha neamhspleácha do gach gníomh; ní dhéanann `enforce_branch` agus `visible_branch` seiceáil ach ar na géaga a riteadh i ndáiríre, agus coinníonn `enforce` `AND` choimeádach na ngéag uile.

Seasann `FilterPlan::barrier` do sin nach mbeadh bac fós riachtanach tar éis coinníoll an bheartais agus coinníoll an úsáideora a chomhcheangal; fiú má tá an beartas go hiomlán leakproof, fanann an comhartha seo fíor mura bhfuil coinníoll an úsáideora leakproof.

## Fógraíocht chomhla

Coinníonn `NotifyBuffer` `NOTIFY` go sealadach laistigh den trasdul:

- Tá teorainn 8000 bait ar an lucht; tá teorainn 63 bait ar ainm an chainéil;
- Deisnítear `(cainéal, lucht)` laistigh den trasdul céanna;
- Cláraíonn `SAVEPOINT` doimhneacht; nuair a úsáidtear `RELEASE`, comhcheanglaítear na fógraí ón sraith inmheánach leis an sraith thuismitheora, agus nuair a úsáidtear `ROLLBACK TO`, díbrítear na fógraí inmheánacha amháin;
- Ní scríobhann `commit_buffer` fógra maireachtála i `MutationOverlay` an trasdul chéanna ach amháin nuair a dhéanann an glaochóir `COMMIT`.

Na heochracha atá ag `SYS_NOTIFY_LOG`:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Tosaíonn gach scanadh agus GC ar an réimse `(org_id, database_id)`; ní bhíonn feiceálach iad thar eagraíochtaí. Roinntear buicéid ama de réir TSO i mílteasoind gach 60 soicind; ní scriosann GC ach buicéid iomlána, gan teagmhas leis an mbuicéad reatha.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

Nuair a thógtar `NotifyHub`, glacann sé `now_tso` tosaigh agus tosaíonn sé ag foilsiú ón stampáil ama sin, gan stair níos luaithe a athsheinm. Déanann `poll` athscanadh ón leibhéal sin gach uair agus déanann sé dí-athdhúblú de réir eochracha sóisearaithe: ordófar na heochracha de réir `start_ts`, ach feictear trasdul de réir ord seachadta; dá n-úsáidfí ord na heochracha mar leibhéal, fágfaí trasdul fada a seachadtar go déanach ar lár go buan. Is é an tacar dí-athdhúblaithe an costas a bhaineann leis an gceartas sin; brúnn `advance_since_ts` an leibhéal go dtí teorainn seachadta atá sábháilte do GC agus glanann sé eochracha faoin teorainn sin, ionas go bhfanfaidh méid an tacair teoranta i bhfoilseachain fhadtéarmacha.

Cuirtear fráma `'A'` ag `poll` i gcúire an tseisiúin sprioc agus spreagtar an Worker Core comhfhreagrach trí `CoreWakeGate` de `WakeMatrix`; ní dhéanann croí atá ag rith glao córais, agus ní spreagtar i ndáiríre ach ag imeall codla. Tugann `drain_core_frame_li` na frámaí go léir atá le seoladh ó chroí amháin do chroí Infra, a sheolann iad trí mhesh; in fine, coinníonn Worker Core féin `SessionNotifyQueue` agus glaoigh sé ar `ready_for_query` chun é a scaoileadh.

Ní seoltar frámaí seisiúin ach ag imeall `ReadyForQuery('I')`. Leanann frámaí `T` nó `E` a bheith i gcuimhneachán, mar sin ní chuirtear fógraí i lár sreabh il-shrón `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Sriananna úsáide

- Tá innéacs amháin agus tacar foilsíochtaí cainéil amháin faoi úinéireacht croí amháin; ní roinneann scríbhneoirí cuimhne, agus seoltar idir chroíthe trí `hio_mesh`.
- Úsáidtear `u16` le haghaidh suíomhanna doiciméad; is féidir le doiciméad aonair 16383 suíomh teirime a léiriú.
- Ní dhéanann an t-anailísí teirime ach litreacha móra agus beaga ASCII a fhilladh; ní dhéanann sé bunfhocailiú, agus ní scagann socrú `english` ach focail stopála.
- Ní mór do oibreoirí frása suímh a bheith ina dteirime nó ina slabhra frásaí; nuair a úsáidtear fo-aisling booleach i `<->`, ní féidir raon suímh a thabhairt.
- Foilsíonn `NotifyHub` de réir leibhíl an Hub agus cinntíonn sé trí dhí-athdhúblú eochracha nach gcailltear trasdul a seachadtar go déanach; ní cladach ord seachadta é an loga sóisearaithe féin.
- Is pointe seachadta idir-chroí é `drain_core_frame_li`: fágann frámaí mapáil an Hub agus sroicheann siad an Worker a bhfuil an seisean sin faoi úinéireacht aige, trí mhesh.
- Déanann GC glanadh de réir bhuaic ama iomlána; ní ghlantar an buicéad reatha roimh ré.

## Tástáil

Clúdaíonn `engine/fts/tests/`:

- Comhtháthú agus comhcheangal tras-scoilte do fhocail ardminicíochta. Tosaíonn an tástáil ag uimhreacha doiciméad a shannadh díreach roimh theorainn na scoilte, agus fíoróidh sé comhcheangal uathoibríoch, glanadh méadaitheach láimhe, agus comhchuibheas na dtacar buailte roimh agus tar éis an chomhcheangail;
- Frásaí `<->` agus fad `<N>`, clibeanna uaighe agus atógáil;
- Comhcheangail scaoilte/dian RLS, diúltú réamhshocraithe, `42501` le `WITH CHECK`, fíorú cláir ON CONFLICT/`MERGE`, bacainní `LEAKPROOF`, raon iompair phatrún A agus eochair chosain pleananna;
- Dí-athdhúblú fógraí, aisghabháil `SAVEPOINT`, logáil scríbhneoireachta seachadta/aisghabhála, scaradh eagraíochtaí agus bunachar sonraí, gan athsheinm stair tosaigh, trasdul a seachadtar go déanach, seachadadh frámaí idir chroíthe, spreagadh croíthe codlata, agus imeall fráma `ReadyForQuery('I')`.
