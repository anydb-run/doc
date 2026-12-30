# anydb_partition

የ anydb መግለጫዊ ፓርቲሽን ደረጃ።

`RANGE`፣ `LIST`፣ `HASH` እና ብዙ-ፍጥባ ሁንታ-ፓርቲሽኖች በአንድ ፓርቲሽን ዳይሬክቶሪ ይጋራሉ። እያንዳንዱ ፓርቲሽን ነጻ `phys_table_id` አለው፤ `DROP PARTITION` አንድ ፊዚካል ክፍልን ማጥፋት ብቻ ያስፈልገዋል፣ የሚያስታይ ጊዜ ከቀደም ዕጣት ብዛት ጋር አይደለም።

ፓርቲሽን ማጭል በ TiKV ውስጥ እስከሁሇም ላይ ወደማተገበረው `TypePartitionTableScan` ላይ አይመሰረትም፦ ፕላነረሩ አስቀድሞ በፕሪዲኬት ይገልፋል፣ ከዚያም ውጥፍ ፓርቲሽኖችን ወደ ገደብ-ተጣናኝ `Append` ይሰጥዋል። የወሰን መስተጋብር በቀጥሎ ኅልፍዎች ላይ ያለ ድር-ፍለጋ ነው፣ የዝርዝር መስተጋብር አንድ ማደሻ ትዩፕ ፍለጋ ነው፣ የሃሽ መስተጋብር አንድ ሞዱሎ ፍለጋ ነው።

ክፍል-ሰላለፊ `UPDATE` ምንጭ እና መጠላ ፊዚካል ጻብሎች ሲሆኑ አንድ-ክፍል ማረጋገጫ ይቋረጣል፣ በአንድ Percolator ግብረ-ጥበብ ይሄዳል። የማቴሪያላይዝድ አይን መጠብጠብ እና CDC መስፋገሪያ ማስተካከል በ `anydb_ddl` ውስጥ ይገኛሉ።

## መጠቀም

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
  // አንድ ፓርቲሽን ሲወጥፍ አንድ ማጥብጠብ ብቻ ይላካል፤ አስራ ሺ በላይ ፓርቲሽኖች ሲወጥፉ መስኩ ከገደብ አይቆይም።
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## መገናኛ

### ፓርቲሽን ዳይሬክቶሪ

- `SchemeCfg`፣ `PartitionScheme::new`፦ የፓርቲሽን ቅልጥፎችን፣ ፖለታዎችን እና የሥገር ጻብል መለያን ያብራራል፤ በመሥራት ጊዜ የህልፍ ስጋታ፣ አይነት እና ጭጋግ ይፈትሻል።
- `PartitionMeta`፦ የፓርቲሽን ስም፣ የሎጂካል ጻብል ቁጥር፣ የፊዚካል ጻብል ቁጥር፣ አማራጭ `TierPolicy` ማጣበቂያ እና የሕይወት ዘመን ክፍተት።
- `PartitionDirectory::route`፦ በእያንዳንዱ ፍጥባ ፓርቲሽን ቅልጥፎች ወደ ማንካላ ፓርቲሽኖች ያመራል፣ ለ `INSERT`/`UPDATE` የሚጠቀም።
- `PartitionDirectory::prune`፦ በ `PartPred` ይገልፋል፣ በወሰን ቅደም ተከትል የተደረጉ ማንካላ ምዝግብ ይመልሳል፤ `Detached` ፓርቲሽኖች በራስ-ራስ ይቀራረጫሉ።
- `PartitionDirectory::attach`፣ `create_default`፦ አዲስ ፓርቲሽን ከመጨመርዎ በፊት የ `DEFAULT` ፓርቲሽን ውስጥ ያሉ ዕጣቶችን ይፍጥብ፤ ምንዳደ ህልፎችን ወይም ቀጥተኛ ፓርቲሽኖችን ሲወጥፉ ይከላከላል።
- `PartitionDirectory::set_tier_policy`፦ በፓርቲሽን ላይ የጻብል ደረጃዊ ፖለታ ያጣበቃል፤ `Hash` ፓርቲሽኖች በወሰን-መሰረት ንቁ ማደሻ ማደሻን ይከላከላሉ።
- `begin_detach`፣ `poll_detach`፣ `drop_partition`፦ ሁለት-ክፍል ማጣፋት፤ አስቀድሞ አዲስ ግብዝት ይከላከላል እና በዚያ ፓርቲሽን እና ሁንታ-ወረፋ ውስጥ ያሉት እያንዳንዱ ማንካላ ፊዚካል ጻብል ከጋራ ግብረ-ጥበቦች ክፍተት እስከሆነ ድረስ ይጠብቃል፣ ከዚያም እነዚህን ፊዚካል ጻብሎች ይጥፋል፣ ከጥጣት ጊዜ ላይ ደጋፍ ማድረግ ይቻላል።
- `PartitionDirectory::publication_identity`፦ `publish_via_partition_root` ስፍራ ሲሆን የሎጂካል ጻብል ቁጥሩን ከሥገር ጻብል ይጠቀማል፣ የፊዚካል ጻብል ቁጥሩ ሁልጊዜ ወደ ማንካላ ፓርቲሽን ያመራል።

### ፋን-ኦት እና ቅደም-ተከትል-በመሰረት ቀድሞ-ማቆሚያ

- `FanoutBudget`፦ `kv/flow` ንቁ መስክን የሚጠብስ፣ `max_in_flight` የፍጥባ መስክ ሁኔታ-አጋዳ ገደብ ይወስናል።
- `AppendPlan::execute`፦ በመስክ ስፈት ማጥብጠብ ይጀምራል፣ አምር በመስክ ውስጥ ተጣናኝ ይሥራል፣ መስኮች ብዛት ከፓርቲሽኖች ብዛት ሁስ-ቀጭን ይጨምራል፣ በአንድ ጊዜ የሚፈጸሙ ማጥብጠቦች ብዛት ገደብ ይከታተላል።
- `AppendPlan::execute_stream`፦ እያንዳንዱ ገጽ ሲጨርስ ወደ ተጠቃሚ ይሰጣል፣ ቀደም ዕጣቶችን አይጠብቅም፤ ግሌ-ሌላ `ControlFlow::Break` ሲመልስ ወዲያውኑ ያቆማል፣ ቀጣይ ፓርቲሽኖችን ማጥብጠብ አያቀጥልም፣ እና በእያንዳንዱ መስክ ጀማር ጊዜ የትንታኛ ገደብ ይፈትሻል።
- `OrderedAppendPlan`፦ `ORDER BY` ሙሉ የወሰን ፓርቲሽን ቅልጥፎች ያለ ቅደም-ተከትል ሲጀምር እና ቀሪ ማጭል ፕሪዲኬት ሳይኖር፣ በፓርቲሽን ቅደም-ተከትል ማጥብጠብ እና ቀድሞ-ማቆም ያደርጋል፤ ንቁ ፓርቲሽን፣ ሳይሆን-ወሰን ፖለታ ወይም ግፉ-ቅደም ተከትል በራስ-ራስ ወደ ንቁ `Append` ይመለሳል። አጭር ገጽ ሙሉ በሙሉ ሳይጠብቅ የአምር ግጣምት ይቆጠራል።

### ክፍል-ሰላለፊ ዕጣ ፍሰት

- `MovePlan`፦ ምንጭ/መጠላ ሂደቶች፣ ሁለት-ፍጥባ ፓርቲሽን ቅልጥፎች፣ ጥቅላት እና አዲስ ዕጣ እና ውሂብ ዕጣዎች፣ እንደገና መፈተሻ ያስፈልጋቸው አንድ-ሙሉ የተፈጥሯ መገደብ።
- `move_row`፦ ጥቅላት ዕጣ ይጠብቃል እና ዋጋው ከመኪና ውስጥ ባለው ጥቅላት ጋር እንደፈታም ይፈትሻል፣ ጥቅላት ዕጣ እና ውሂብ ዕጣ ይሰረዝ፣ የመጠላ ህልፎችን እና አንድ-ሙሉ መገደብ ይፈትሻል፣ አዲስ ዕጣ እና ውሂብ ዕጣ ያስገባል፣ በ PostgreSQL ቅደም ተከትል `BEFORE UPDATE`፣ `BEFORE/AFTER DELETE`፣ `BEFORE/AFTER INSERT` እና `RETURNING` ያነቃቃል፤ `BEFORE UPDATE` ተፈጻሚ ጥቅላት እና አዲስ ዋጎችን በአንድ ጊዜ ያካላል። የተጠበቀ ዋጋ ሲተኩር `40001` ይመልሳል፣ በኩራት-ቅጣት የተቀየረ ዕጣ ማፍሰሻን ይከላከላል።
- ምንጭ እና መጠላ ፊዚካል ጻብሎች ሲሆኑ `MoveTxnReq::forbid_one_pc` ሁልጊዜ ስፍራ ነው፤ ክፍፍል ይገባል አንድ-ክፍል ማረጋገጫ ሲመልሱ ስሕተት ይከሰታል።
- `MoveHost`፦ በግብረ-ጥበብ ውስጥ መጠብቀው፣ ዕጣ እና ውሂብ ዕጣ ምሽግና፣ አንድ-ሙሉ ፍለጋ፣ መነቃቂያዎች `!Send` አምር ሚና።
