# anydb_partition

Қабати декларативии партитсияҳои `anydb`.

`RANGE`、`LIST`、`HASH` ва зодари-партитсияҳои чандқатла як каталоги партитсияи муштарак доранд. Ҳар партитсия `phys_table_id`-и мустақил дорад; `DROP PARTITION` танҳо як фосилаи физиро нест мекунад ва вақти иҷро ба шумораи сатрҳои таърихӣ вобаста нест.

Буриши партитсия ба `TypePartitionTableScan`-и ҳанӯз иҷро нашудаи TiKV вобаста нест: планбоз аввал бо шартҳо (предикатҳо) буриш мекунад, баъдан партитсияҳои дастгиришударо ба `Append`-и ҳамвақтии маҳдуд кор мекунад. Марҳалеи range ҷустуҷӯи дуюма бар рӯи сарҳудҳои пайваста аст, марҳалеи list ҷустуҷӯи якдафъазаи торипаёндаи метупл аст, марҳалеи hash ҷустуҷӯи якдафъазаи модулӣ аст。

`UPDATE`-и байни-партитсияҳо вақте ки ҷадвали физии сарчашма ва мақсад муқаррар набошад, иҷрои якмарҳалагиро манъ мекунад ва якдистони Percolator-ро истифода мебарад. Таҷдиди намуди материализатшуда ва нигоҳдории афзунии CDC дар `anydb_ddl` дида шудааст.

## Истифода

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
  // Агар як партитсия дастгири шавад, танҳо як скан ирсо мешавад; агар бисёр ҳазорони партитсия дастгири шаванд, пурра бо буҷет парҳез намерасад.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Интерфейс

### Каталоги партитсия

- `SchemeCfg`, `PartitionScheme::new`: калиди партитсия, усул ва сифати ҷадвали решаиро иллом мекунад; дар сохтор вазъи бародарии сарҳудҳо, намуд ва такрорро санҷиш мекунад。
- `PartitionMeta`: номи партитсия, рақами ҷадвали логикӣ, рақами ҷадвали физикӣ, ивазкунии интихобии `TierPolicy` ва ҳолати даврониумрӣ。
- `PartitionDirectory::route`: бо калиди партитсияи ҳар қатъ ба партитсияи баргӣ роҳ мекунад, барои `INSERT`/`UPDATE` истифода мешавад。
- `PartitionDirectory::prune`: бо `PartPred` буриш мекунад, рӯёйи баргҳоро бо тартиби range бармегардонад; партитсияҳои `Detached` автоматикӣ хориҷ мешаванд。
- `PartitionDirectory::attach`, `create_default`: пеш аз илова кардани партитсияи нав, сатрҳои мавҷуди партитсияи `DEFAULT`-ро скан мекунад, агар ба сарҳуди нав ё партитсияи ошкор бархӯрад, рад мекунад。
- `PartitionDirectory::set_tier_policy`: сиёсати сатҳиро бо партитсия иваз мекунад; партитсияҳои `Hash` ҷудокунии автоматии бар асоси range-ро рад мекунад。
- `begin_detach`, `poll_detach`, `drop_partition`: ҷудокунии дуюм марҳила; аввал навишҳои навро рад мекунад ва интизорӣ мекунад то ки ҳушурҳои кӯҳнаи партитсия ва зодариаш дар ҳар ҷадвали физии баргӣ хомӯш шаванд, баъдан ин ҷадвалҳоро нест мекунад, агар нокомӣ рух диҳад метавонад такрор ишора карда шавад。
- `PartitionDirectory::publication_identity`: вақте `publish_via_partition_root` ҳаққат аст, рақами ҷадвали логикӣ ҷадвали реша мешавад, рақами ҷадвали физикӣ ҳамеша ба партитсияи баргӣ ишора мекунад。

### Шиносии ҷудошавӣ ва қатъи оморнок

- `FanoutBudget`: пурраи мутобиқатшудаи `kv/flow`-ро иваз мекунад, `max_in_flight` ҳадди ҳамвақтии пурраи якро муайян мекунад。
- `AppendPlan::execute`: сканҳоро бо пурра ирсо мекунад, хост дар дохили пурра ҳамвақт иҷро мекунад, шумораи пурраҳо бо шумораи партитсияҳо хаттӣ меафзояд, ба вайрон намерасад。
- `AppendPlan::execute_stream`: ҳар саҳифаро баъди анҷом ба даъирананда супоридан, сатрҳои партитсияи пешинаро нигоҳ надоранд; вақте ки даъо `ControlFlow::Break`-ро бармегардонад, фавран қатъ мешавад, партитсияҳои баъдиро скан намекунад ва дар оғози ҳар пурра буҷети нақлро санҷиш мекунад。
- `OrderedAppendPlan`: вақте `ORDER BY` бо калиди партитсияи rangeи пурра оғоз мешавад ва шартҳои оқиб нест, ба тартиби партитсияҳо скан ва қатъи ғајбӣ мекунад; партитсияи ҳаддиаксар, усули ғайри-range ё тартиби ғайри-моуте худ ба `Append`-и оддӣ бармегарад. Саҳифаи кӯтоҳе ки тамом набошад ҳамчун вайронии шарт аз ҷониби хост ба ҳисоб мерасад。

### Интиқоли сатрҳои байни партитсияҳо

- `MovePlan`: масирҳои сарчашма/мақсад, ду қатъи калиди партитсия, сатри кӯҳна ва нав ва унсурҳои индекси онҳо, муайянкунандаҳои ягонагӣ ки бозинтқоб мекунанд。
- `move_row`: қатъи сатри кӯҳна ва санҷиши мувофиқати қиммати он бо сатри кӯҳнаи нақл, нест кардани сатри кӯҳна ва индекс, санҷиши сарҳуди мақсад ва муайянкунандаи ягонагӣ, даркор кардани сатри нав ва индекс, иҷрои `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` ва `RETURNING` бо тартиби PostgreSQL; ҳодисаи `BEFORE UPDATE` ҳам қимматҳои OLD ва NEW-ро бо худ меоварад. Вақте қиммати қатъ мутаносиб набошад `40001` бармегардонад, то сатре ки бо ҳамзамон иваз шуда бошад интиқол наёбад。
- Вақте ҷадвали физии сарчашма ва мақсад муқаррар набошад, `MoveTxnReq::forbid_one_pc` ҳамеша ҳаққат аст; агар беканд ҳанӯз ҳам иҷрои якмарҳалагиро оқибат диҳад, хато бармегардонад。
- `MoveHost`: нақши хости `!Send`-е ки дар дохили ҳушур қатъ, хондани/навиштани сатрҳо ва индексоҳӣ, ҷустуҷӯи ягонагӣ ва триггерҳоро иҷро мекунад。
