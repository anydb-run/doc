# anydb_partition

anydb හි දැක්වීමේ පාදක ස්ථරය.

`RANGE`, `LIST`, `HASH` සහ බහු-ස්ථර උප පාදක එකම පාදක මංගලය බෙදා භාවිතා කරයි. ඛුඵ පාදකයට ස්වාධීන `phys_table_id` එකක් ඇත. `DROP PARTITION` මගින් එක් භෞතික ප්‍රදේශයක් විනාශ කිරීම ප්‍රමාණවත් වන අතර, ගත වන කාලය ඓතිහාසික පේළි ගණනට සම්බන්ධ නොවේ.

පාදක කප්පල් කිරීම TiKV හි තවමත් ක්‍රියාත්මක නොවූ `TypePartitionTableScan` මත රඳා නොපවතී: සැලැස්මාඥයා මුලින්ම ආකල්ප අනුව කප්පල් කරන අතර, ඉන්පසු ගණුදෙනුවන් ලත් පාදක අසීමිත ආන්තරික `Append` ලෙස පුළුල් කරයි. පරාස රවුටිංය වන්ග්ගී සීමා මත ද්විභාජන සොයාගතීමක් වන අතර, ලැයිස්තු රවුටිංය එක සම්මත ඛුද්ද සොයාගතීමක්, හැෂ් රවුටිංය එක මොඩියුලෝ සොයාගතීමකි.

පාදක උරාගත් `UPDATE` හි මූල සහ අරමුණු භෞතික පූෂ්ටි විවිධ වන විට එක-දශකා සම්පූර්ණය තහනම් කරන අතර, ඔක්කොම එක Percolator ගමන්ය මගින් සිදු කරයි. භෞතික දෘෂ්ටි නැවත ලේඛනය සහ CDC ඛුද්ද පවත්වා ගැනීම `anydb_ddl` හි දක්වා ඇත.

## භාවිතය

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
  // ඛුද්ද පාදකයක් ගණුදෙනුවන් ලබන විට එක විස්ලේෂණයක් පමණි; දහස ගණනක් පාදක ගණුදෙනුවන් ලබන විට ප්‍රදේශය අපූරුව ඉක්මවා යෑම නැත.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## අතුරු මුහුණත

### පාදක මංගලය

- `SchemeCfg`, `PartitionScheme::new`: පාදක ඛුද්ද, නියමය සහ මූල පූෂ්ටි ස්වභාවය දැක්වීම; නිර්මාණය විට සීමා පළල, ආකාරය සහ පතිකරණය පරීක්ෂා කිරීම.
- `PartitionMeta`: පාදක නාමය, තාර්කික පූෂ්ටි අංකය, භෞතික පූෂ්ටි අංකය, විකල්ප `TierPolicy` ආවරණය සහ ආයුෂ් චක්‍ර අවස්ථාව.
- `PartitionDirectory::route`: ඛුඵ ස්ථරයේ පාදක ඛුද්ද අනුව වැල් පාදක වෙත රවුට් කිරීම, `INSERT`/`UPDATE` භාවිතයට.
- `PartitionDirectory::prune`: `PartPred` අනුව කප්පල් කිරීම, පරාස අනුපිළිවෙලින් සකසන වැල් ලැයිස්තුවක් ආපසු ලබා දේ; `Detached` පාදක ස්වයංක්‍රීයව ඉවත් කරයි.
- `PartitionDirectory::attach`, `create_default`: නව පාදකයක් එකතු කිරීමට පෙර `DEFAULT` පාදකයේ පවතින පේළි විස්ලේෂණය කරයි; නව සීමා හෝ පෘෂ්ට පාදක ගණුදෙනුවන් ලබන විට ප්‍රතික්ෂේප කරයි.
- `PartitionDirectory::set_tier_policy`: පාදක අනුව පූෂ්ටි මට්ටම් නියමය ආවරණය කරයි; `Hash` පාදක පරාස පදනම් කරගත් ස්වයංක්‍රීය මට්ටම් බෙදීම ප්‍රතික්ෂේප කරයි.
- `begin_detach`, `poll_detach`, `drop_partition`: දෙ-දශකා ඉවත් කිරීම; මුලින්ම නව ලියීම් ප්‍රතික්ෂේප කර එම පාදකය සහ එහි උප ව්‍යුහයේ ඛුඵ වැල් භෞතික පූෂ්ටිවල පරන්තර ගමන් ඖෘෂ්ට වීම සඳහා බලා, ඉන්පසු මෙම භෞතික පූෂ්ටි විනාශ කරයි; අසාර්ථක වුවහොත් නැවත කැදවිය හැක.
- `PartitionDirectory::publication_identity`: `publish_via_partition_root` සත්‍ය වන විට තාර්කික පූෂ්ටි අංකය මූල පූෂ්ටියෙන් ගනී, භෞතික පූෂ්ටි අංකය සැමවිටම වැල් පාදකයට අරඹයි.

### ෆෑන්-අව් සහ පිළිවෙල-ආශ්‍රිත ඉහත නිර්මාණය

- `FanoutBudget`: `kv/flow` හි ස්වයං-පරික්ෂා ප්‍රදේශය ආවරණය කරයි, `max_in_flight` තනි ප්‍රදේශයක ආන්තරික උපරිමය නියම කරයි.
- `AppendPlan::execute`: ප්‍රදේශ අනුව විස්ලේෂණ ඉදිරිපත් කරයි, පරිශ්‍රියාය ප්‍රදේශය තුළ ආන්තරිකව ඵලදායී කරයි, ප්‍රදේශ ගණන පාදක ගණන සමඟ රේඛීයව වැඩි වන අතර, එකම වේලාවේදී ඵලදායී විස්ලේෂණ ගණන සීමිතව රඳා පවතී.
- `AppendPlan::execute_stream`: ඛුද්ද පිටුවක් සම්පූර්ණ වූ තුල් අපහඹු කැදවුම්කරුට භාවිතයට ඉදිරිපත් කරයි, පරන්තර පාදක පේළි රැඳී නොවේ; ප්‍රති-කැදවුම `ControlFlow::Break` ආපසු ලබා දෙන විට ඉහත නිර්මාණය කරයි, පසු පාදක විස්ලේෂණ නොකරයි, සහ ඛුඵ භ්‍රමණ ප්‍රදේශය ආරම්භයේදී ප්‍රකාශ අපූරුව පරීක්ෂා කරයි.
- `OrderedAppendPlan`: `ORDER BY` සම්පූර්ණ පරාස පාදක ඛුද්දයෙන් ආරම්භ වන අතර ඉතිරි පෙරහන ආකල්ප නොමැති විට, පාදක අනුපිළිවෙලට විස්ලේෂණය කර ඉහත නිර්මාණය කරයි; පෙර-දැක්වූ පාදක, පරාස-වෙනත් නියමය හෝ පිළිබැඳි නොවූ පිළිවෙල ස්වයංක්‍රීයව සාමාන්‍ය `Append` වෙත ඉවත් කරයි. කුඩා පිටුවක් ඖෘෂ්ට වී නොමැති වීම පරිශ්‍රියාය ඉරියව් විරුද්ධය ලෙස සලකයි.

### පාදක උරා පේළි ගෙනයාම

- `MovePlan`: මූල/අරමුණු පථ, දෙ-ස්ථර පාදක ඛුද්ද, පරන්තර සහ නව පේළි සහ ඛුද්ද ඛුද්ද, නැවත පරීක්ෂා කළ යුත්තේ ඛුද්දත නිවැර්තීත නියමය.
- `move_row`: පරන්තර පේළිය ඛුද්ද කර එහි අගය සැලැස්මාවේ පරන්තර පේළියට සමාන බව තහවුරු කරයි, පරන්තර පේළිය සහ ඛුද්ද ඛුද්ද ඉවත් කරයි, අරමුණු සීමා සහ නිවැර්තීත නියමය පරීක්ෂා කරයි, නව පේළිය සහ ඛුද්ද ඛුද්ද ඇතුළත් කරයි, PostgreSQL අනුපිළිවෙලට `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` සහ `RETURNING` ඵලදායී කරයි; `BEFORE UPDATE` සිදුවීම OLD සහ NEW අගයන් දෙකම ගෙන යයි. ඛුද්ද අගය අනුකූල නොවන විට `40001` ආපසු ලබා දෙයි, සමාන්තර විනිවිදාභාසිත පේළි ගෙනයාම වළක්වයි.
- මූල සහ අරමුණු භෞතික පූෂ්ටි විවිධ වන විට `MoveTxnReq::forbid_one_pc` සැමවිටම සත්‍ය වේ; පසු-මුහුණත තවමත් එක-දශකා සම්පූර්ණය වාරණය ලෙස ආපසු ලබා දේ.
- `MoveHost`: ගමන්ය තුළ ඛුද්ද, පේළි සහ ඛුද්ද ඛුද්ද කියවීම/ලේඛනය, නිවැර්තීතතා සොයාගතීම, ඛුද්ද ඛුද්ද `!Send` පරිශ්‍රියාය කාර්යය.
