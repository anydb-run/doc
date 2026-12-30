# anydb_partition

Ciseal roinne eadar-theangaichte anydb.

`RANGE`, `LIST`, `HASH` is roinnean fo-roinne iom-fhillte a' roinn aon sheòlaidair roinne. Tha `phys_table_id` neo-eisimeach aig gach roinn; chan fheum `DROP PARTITION` ach aon eadar-àite fiosaigeach a dh' fhusgaileadh, is chan eil an ùine ceangailte ri àireamh nan loidhnean eachdraidh.

Chan eil gearradh roinne an urrainn do `TypePartitionTableScan` nach deach a chur an gnìomh a-rèir TiKV fhathast: nì an planaiche gearradh a rèir a' ro-innl' dh' toiseach, an uair sin sgaoilear na roinnean a b' àbhaisteach gu `Append` le coimeasg fo chasg. Is e lorgadh dà-ghabhalach air crìochan leantainneach a th' ann an sligheadal raon, is e lorgadh tubaigh ghnàthaichte a th' ann an sligheadal liosta, is e lorgadh mòd a th' ann an sligheadal hash.

Ann an `UPDATE` trans-ruinne, nuair a tha na clàran fiosaigeach tùs is targaid eadar-dhealaichte, thèid geàrr-dhìon a chur air foillseachadh aon-ghnìomh; siubhail e a h-uile uair tro thasgaireachd Percolator aon-aidh. Airson ùrachadh sealladh gheamaichte agus cumail suas eadar-ghnìomhach CDC, faic `anydb_ddl`.

## Cleachdadh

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
  // Nuair a bhuail tu aon roinn, thèid aon sganadh a chur air dòigh a-mhàin; nuair a bhuail tu deich mìle roinn, chan do dh' fhalbh an uinneag thar a' bhuidget.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Eadar-aghaidh

### Seòlaidair roinne

- `SchemeCfg`, `PartitionScheme::new`: na cinne roinne, pòlaigis is aon-aidh chlàr freumh a ghuaireachd; cuiridh an cruthachadh an fhaide crìche, an seòrsa is an sgaradh fo dheas-ghnàth.
- `PartitionMeta`: ainm na roinne, àireamh chlàr loidsgeach, àireamh chlàr fiosaigeach, còd `TierPolicy` roghnach agus staid chuairt-beatha.
- `PartitionDirectory::route`: slaingealaich gu roinn dhùileag a rèir ciar roinne gach ìre, airson `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: gearradh a rèir `PartPred`, tilleadh liosta dhùileag sa cheum raoin; thèid roinnean `Detached` a bhrùadh fho ghoillear.
- `PartitionDirectory::attach`, `create_default`: mus cuir roinn ùr ris, sganaidh na loidhnichean a tha ann mu thràth san roinn `DEFAULT`; amharc nuair a bheir e a-steach crìoch ùr no roinn so-leòmas.
- `PartitionDirectory::set_tier_policy`: còd pòlaigis aghaidh-chlàir a rèir roinne; amharc roinnean `Hash` air eagrachadh ìre fèin-ghnìomhach stèidhichte air raon.
- `begin_detach`, `poll_detach`, `drop_partition`: sgaradh dà-ghhnothach; dh' toiseach, amharc sgrìobhadh ùr is feithe ris na tasgairich a bha ann mu thràth gach clàr fiosaigeach dhùileag fo an roinn is fo-ghasaid, an uair sin fuaigh nan clàran fiosaigeach sin; faodar iomraidh a dhèanamh a-rithist an dèidh milleadh.
- `PartitionDirectory::publication_identity`: nuair a tha `publish_via_partition_root` fìor, ghabh an t-àireamh chlàr loidsgeach bho chlàr freumh; comharraich an t-àireamh chlàr fiosaigeach gu cunbhalach gu roinn dhùileag.

### Sgaoileadh is stad thranga sa cheum

- `FanoutBudget`: cùis uinneag fhèin-cheartachaidh `kv/flow`; `max_in_flight` a' comharrachadh an ìre as àirde coimeasg fo chasg san uinneag aon.
- `AppendPlan::execute`: cuir sganad air dòigh a rèir uinneig, nì an ostach gnothach coimeasg a-staigh na h-uinneig, fàs àireamh nan uinneag gu linear le àireamh nan roinne, is fuirich àireamh nan sganadh air an dreòdhan fo chasg.
- `AppendPlan::execute_stream`: nuair a chuirear duilleag gu crìch, thoir e don churadair a chleachd; chan eil loidhnichean roinne eachdraidh a' cumail; nuair a thilleas an càbach `ControlFlow::Break`, stad sa bhad, na sgan roinnean a leanas, is sgrùd air buidheadh an aghaidh aig toiseach gach uinneig.
- `OrderedAppendPlan`: nuair a thòisicheas `ORDER BY` le ciar roinne raon làn is gun ro-innle sgrùdaidh a fhàgair, sgan san òrdugh roinne is stad air adhart; thillear gu `Append` àbhaisteach fho ghoillear airson roinn àbhaisteach, pòlaigis nach eil raon no òrdugh nach eil co-chòrdail. Bithear a' gabhail ri duilleag ghoirte nach eil air a cleachdadh gu lèir mar bhriseadh an t-ostich.

### Gluasad loidhnichean trans-ruinne

- `MovePlan`: slighe tùs/targaid, dà-ìre cinne roinne, loidhnichean seann is ùra is an aonruidhean aca, crìochan aon-taobhach a dh' fheumas sgrùd a-rithist.
- `move_row`: glas an loidhne shaor is dearbhaich gu bheil a luach a' freagairt ris an loidhne shaor sa phlana, fuaigh an loidhne shaor is an aonruidh, dearbhaich crìoch targaid is crìoch aon-taobhach, cuir a-steach loidhne ùr is aonruidh, glas ann an òrdugh PostgreSQL `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` is `RETURNING`; tha an tachartas `BEFORE UPDATE` a' giùlan luachan OLD is NEW aig an aon àm. Nuair a tha luach glasach mì-chòrd, till `40001`, seach loidhne a ghluasad a chaidh a mheadhann gu coimeasg.
- Nuair a tha na clàran fiosaigeach tùs is targaid eadar-dhealaichte, tha `MoveTxnReq::forbid_one_pc` fìor a h-uile uair; thèil mearachd a thilleadh ma dh' fheuchas an cùl-aghaidh foillseachadh aon-ghnìomh a dh' aithse.
- `MoveHost`: glacadh a-staigh tasgaireachd, leugh/sgrìobh loidhnichean is aonruidhean, sgrùd aonair, pàist `!Send` glasaidh an t-ostich.
