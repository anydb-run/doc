# anydb_partition

Sraith roinnte deacharach anydb.

`RANGE`, `LIST`, `HASH` agus móiroinní ilghlach a roinneann clár roinnte amháin. Tá `phys_table_id` neamhspleácha ag gach roinn; is leor do `DROP PARTITION` réigiún fisiceach amháin a scriosadh, agus tá an t-ama a thógann sé neamhspleách ar líon na d'óráidí atá ann cheana féin.

Ní bhraitheann garrán roinnte ar `TypePartitionTableScan` nach bhfuil curtha chun feidhme fós ag TiKV: ghearrann an plánuálaí de réir an réamhshonra ar dtús, ansin scaoiltear na roinne a mhuineann ina n-`Append` comhghluaiseach teoranta. Is cuimsigh dhá-choinnisí ar theorantáin leanúnacha é rútaíocht raoin, is cuimsigh taidhle níos simplí é rútaíocht liosta, agus is cuimsigh mhodail é rútaíocht hash.

I gcás `UPDATE` idir-roinne, nuair nach ionann an tábla fhisiceach foinseach agus an tábla fhisiceach sprioc, níl cead comhad céim-ammháin ann; úsáidtear gníomharthas Percolator amháin go hiomlán. Féach ar `anydb_ddl` le haghaidh nuashonrú amharcán ábharaithe agus cothú incriminteach CDC.

## Úsáid

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // Nuair a mhuineann roinn amháin, ní scinneann sé ach uair amháin; nuair a mhuineann mílte roinne, ní threolaíonn an fithise thar an mbiaidh.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Eanach

### Clár roinnte

- `SchemeCfg`, `PartitionScheme::new`: a chur in iúl an eochair roinnte, an bheart agus aitheantas an bhuntáibhle; ag tógáil, deimhneoidh sé leithead na mteorantán, an cineál agus an nuálú.
- `PartitionMeta`: ainm na roinne, uimhir na táibhle loighciúla, uimhir na táibhle fhisiceaí, forluas `TierPolicy` (roghnach) agus staid an tsláinte.
- `PartitionDirectory::route`: rútaíocht chuig roinn duilleog de réir eochair roinnte gach ghleáin, le húsáid do `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: garrán de réir `PartPred`, a fhadhaíonn liosta d'uduilleoga in ord an raoin; roinn `Detached` á gcairiú go huathoibríoch.
- `PartitionDirectory::attach`, `create_default`: sula n-úsáidtear roinn nua, scanfar na línte atá ann cheana sa roinn `DEFAULT`; déantar deireach nuair a mhuineann teorainn nua nó roinn shonrach.
- `PartitionDirectory::set_tier_policy`: forluas an bheart táibhle ar leibhéal na roinne; díobhann roinn `Hash` leibhéalú uathoibríoch bunaithe ar an raoin.
- `begin_detach`, `poll_detach`, `drop_partition`: díomóin dhá-theachtach; ar dtús déantar deireach le scríobhanna nua agus fanar go socrófar na sean-ghníomhartha as gach tábla fhisiceach duilleog faoin roinn sin agus faoi a fhoinsí, ansin na táibhlí fhisiceacha sin a scriosadh; in éirí leachtach inar féidir gairm athrá.
- `PartitionDirectory::publication_identity`: nuair a bhfuil `publish_via_partition_root` fíor, tógann uimhir an táibhle loighciúil ón bhuntábla, agus léiríonn uimhir an táibhle fhisiceaí an roinn duilleog i gcónaí.

### Eascú agus stopadh luath ordaithe

- `FanoutBudget`: pacáiltear an fhithise in-éagsúlaithe ó `kv/flow`, agus `max_in_flight` a chinneann uasteorainn na comhghluaiseachta in aon fhithise amháin.
- `AppendPlan::execute`: gach scannáil a chur isteach sa fhithise, ríonn an tóst iad go comhghluaiseachta isteach sa fhithise, méadaíonn líon na dfitise go líneach de réir líon na roinne, agus fanann líon na scannán atá in aer teoranta.
- `AppendPlan::execute_stream`: nuair a chomhlíontar leathanach, tabhairt é don ghairmear le haicme a dhéanamh air, gan línte roinne isteach a choinneáil; nuair a fhadhaíonn an gáirde `ControlFlow::Break`, stopann sé láithreach, ní scannfaidh sé aon roinne eile in iarla, agus seiceáiltear biaidh an ghearrthéarm ag tús gach fithise.
- `OrderedAppendPlan`: nuair a éiríonn `ORDER BY` tús le heochair raoin iomlán roinnte agus nach bhfuil aon réamhshonra scagaithe fágtha, scannfar i gclár na roinne agus stopann sé go luath; roinn réamhshocraithe, beart neamh-raon, nó eagrú neamh-in-aireamh a fhilleann go huathoibríoch ar `Append` ghnéitheach. Measfar leathanach gearr gan áisiú mar mhilleáil ón tóst.

### Bogadh línte idir-roinne

- `MovePlan`: bealach foinse/sprioc, dhá eochair roinnte, an tseanlíne agus an líne nua le a n-aonair, na srianta uathúla atá le seiceáil arís.
- `move_row`: an tseanlíne a ghreamú agus a luach a dheimhniú mar aon le tseanlíne an phleana, an tseanlíne agus a h-aonair a scriosadh, teorainneacha agus srianta uathúla an sprioc a dheimhniú, an líne nua agus a h-aonair a chur isteach, `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` agus `RETURNING` a chur i bhfeidhm de réir eangail PostgreSQL; imeacht `BEFORE UPDATE` a iolraíonn luachanna OLD agus NEW araon. Nuair nach bhfuil an luach greamaithe comhoibritheach, fadhaítear `40001`, le lín a bhogadh atá athraithe go comhghluaiseach a sheachaint.
- Nuair nach ionann an tábla fhisiceach foinseach agus an tábla fhisiceach sprioc, tá `MoveTxnReq::forbid_one_pc` fíor i gcónaí; déanann an t-athchúlaidh earráid a fhadhaíonn má fhadhaíonn an gcaithreachas comhad céim-ammháin.
- `MoveHost`: ról an tost `!Send` do ghreamú isteach sa ghníomharthas, línte agus aonair a léamh/scríobh, tástáil uathúlachta, agus bratacha.
