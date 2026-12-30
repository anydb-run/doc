# anydb_partition

anydb ର ଧୱାତ୍ମକ ବଂଡ଼ନ ସ୍ତର।

`RANGE`, `LIST`, `HASH` ଓ ବହୁ-ସ୍ତରୀୟ ଉପବଂଡ଼ନଗୁଡ଼ିକ ଏକ ସାଧାରଣ ବଂଡ଼ନ ଡିରେକ୍ଟରୀ ବ୍ୟବହାର କରନ୍ତି। ପ୍ରତ୍ୟେକ ବଂଡ଼ନର ନିଜସ୍ୱ `phys_table_id` ଅଛି, `DROP PARTITION` କେବଳ ଗୋଟିଏ ଭୌତିକ ଅନ୍ତରାଳ ସଂହାର କରେ, ଯାହାର ସମୟ ପୂର୍ବେକାର ଧଡ଼ ସଂଖ୍ୟା ଉପରେ ନିର୍ଭର କରେ ନାହିଁ।

ବଂଡ଼ନ କ୍ଷାରଣ TiKV ରେ ଅବିଦ୍ୟମାନ `TypePartitionTableScan` ଉପରେ ନିର୍ଭର କରେ ନାହିଁ: ପ୍ଲାନର୍ ପ୍ରଥମେ ପ୍ରଦର୍ଶନ ଅନୁସାରେ କ୍ଷାରିତ କରେ, ତା'ପରେ ମାପିଥିବା ବଂଡ଼ନଗୁଡ଼ିକୁ ସୀମିତ ସମାନ୍ତରାଳ `Append` ରେ ବିସ୍ତାରିତ କରେ। ପରିସର ରୋଊଟିଂ କ୍ରମଗତ ସୀମା ଉପରେ ଦ୍ୱିବିଭାଜନ ଅନ୍ୱେଷଣ, ତାଲିକା ରୋଊଟିଂ ଗୋଟିଏ ପ୍ରମାଣିକୀକୃତ ତୁଳାକ ଅନ୍ୱେଷଣ, ହେଶ ରୋଊଟିଂ ଗୋଟିଏ ଶେଷଭାଗ ଅନ୍ୱେଷଣ।

ବହୁ-ବଂଡ଼ନ `UPDATE` ରେ ଉତ୍ସ ଓ ଲକ୍ଷ୍ୟ ଭୌତିକ ଟେବଲ୍ ଭିନ୍ନ ହେଲେ ଏକ-ପର୍ଯ୍ୟାୟ କମିଟ୍ ନିଷିଦ୍ଧ, ଏକକ Percolator ଟ୍ରାଞ୍ଜେକ୍ସନ ଦେଇ ଯାଏ। ମ୍ୟାଟେରିଆଲାଇଜଡ୍ ଭ୍ୟୁ ରିଫ୍ରେଶ ଓ CDC ବୃଦ୍ଧିସମ୍ଭାଳନ `anydb_ddl` ରେ ଦେଖନ୍ତୁ।

## ବ୍ୟବହାର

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
  // ଗୋଟିଏ ବଂଡ଼ନ ମାପିଲେ କେବଳ ଗୋଟିଏ ସ୍କାନ ପଠାଯାଏ; ଦହାର ବଂଡ଼ନ ମାପିଲେ ବି ଡାହୋଇ ବଜେଟ୍ ଅତିକ୍ରମ କରେ ନାହିଁ।
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## ଇଣ୍ଟରଫେସ୍

### ବଂଡ଼ନ ଡିରେକ୍ଟରୀ

- `SchemeCfg`, `PartitionScheme::new`: ବଂଡ଼ନ କୀ, ନୀତି ଓ ମୂଳ ଟେବଲ୍ ପରିଚୟ ଧୱାତ୍ମକ କରିବା; ନିର୍ମାଣ ସମୟରେ ସୀମା ପ୍ରସ୍ତର, ପ୍ରକାର ଓ ଅସମ୍ବେଦନ ପରୀକ୍ଷା।
- `PartitionMeta`: ବଂଡ଼ନ ନାମ, ଲଓଜିକାଲ୍ ଟେବଲ୍ ସଂଖ୍ୟା, ଭୌତିକ ଟେବଲ୍ ସଂଖ୍ୟା, ବିକଳ୍ପ `TierPolicy` ଅବଚଳନ ଓ ଜୀବନଚକ୍ର ଅବସ୍ଥା।
- `PartitionDirectory::route`: ପ୍ରତ୍ୟେକ ସ୍ତରର ବଂଡ଼ନ କୀ ଅନୁସାରେ ପତ୍ର ବଂଡ଼ନକୁ ରୋଊଟ୍ କରେ, `INSERT`/`UPDATE` ପାଇଁ ବ୍ୟବହୃତ।
- `PartitionDirectory::prune`: `PartPred` ଅନୁସାରେ କ୍ଷାରିତ କରେ, ପରିସର କ୍ରମରେ ସଜ୍ଜିତ ପତ୍ର ତାଲିକା ପ୍ରତିଦାନ କରେ; `Detached` ବଂଡ଼ନ ସ୍ୱତଃ ବାଦ୍ ପଡ଼େ।
- `PartitionDirectory::attach`, `create_default`: ନୂତନ ବଂଡ଼ନ ଯୋଡ଼ିବା ପୂର୍ବରୁ `DEFAULT` ବଂଡ଼ନର ଅବସ୍ଥିତ ଧଡ଼ଗୁଡ଼ିକୁ ସ୍କାନ କରେ, ନୂତନ ସୀମା କିମ୍ବା ସ୍ପଷ୍ଟ ବଂଡ଼ନରେ ପଡ଼ିଲେ ଅବକାରଣ କରେ।
- `PartitionDirectory::set_tier_policy`: ବଂଡ଼ନ ଅନୁସାରେ ଟେବଲ୍-ସ୍ତରୀୟ ନୀତି ଅବଚଳନ; `Hash` ବଂଡ଼ନ ପରିସର-ଆଧାରିତ ସ୍ୱତଃ-ତାରତମ୍ୟକୁ ଅବକାରଣ କରେ।
- `begin_detach`, `poll_detach`, `drop_partition`: ଦ୍ୱି-ପର୍ଯ୍ୟାୟ ବର୍ଜନ; ପ୍ରଥମେ ନୂତନ ଲେଖକୁ ଅବକାରଣ କରି ଏହି ବଂଡ଼ନ ଓ ତା'ର ପ୍ରତ୍ୟେକ ପତ୍ର ଭୌତିକ ଟେବଲ୍ ର ପୂର୍ବେକାର ଟ୍ରାଞ୍ଜେକ୍ସନ ଖାଲି ହେବାକୁ ଅପେକ୍ଷା କରେ, ତା'ପରେ ସେଗୁଡ଼ିକୁ ସଂହାର କରେ, ବିଫଳ ହେଲେ ପୁନଃ ପ୍ରକଳ୍ପନ କରାଯାଇପାରିବ।
- `PartitionDirectory::publication_identity`: `publish_via_partition_root` ସତ୍ୟ ହେଲେ ଲଓଜିକାଲ୍ ଟେବଲ୍ ସଂଖ୍ୟା ମୂଳ ଟେବଲ୍ ରୁ ନିଆଯାଏ, ଭୌତିକ ଟେବଲ୍ ସଂଖ୍ୟା ସର୍ବଦା ପତ୍ର ବଂଡ଼ନକୁ ସୂଚାଏ।

### ଫ୍ୟାନ୍-ଆଉଟ୍ ଓ କ୍ରମାନୁସାରେ ଆଦ୍ୟ-ବିରତି

- `FanoutBudget`: `kv/flow` ର ସ୍ୱୟଂଚାଳିତ ଡାହୋଇକୁ ପ୍ରଦାନ କରେ, `max_in_flight` ଏକକ ଡାହୋଇରେ ସମାନ୍ତରାଳ ସର୍ବୋଚ୍ଚ ନିର୍ଦ୍ଧାରଣ କରେ।
- `AppendPlan::execute`: ଡାହୋଇ ଅନୁସାରେ ସ୍କାନ ପଠାଯାଏ, ହୋଷ୍ଟ୍ ଡାହୋଇ ଭିତରେ ସମାନ୍ତରାଳ ଚାଲାଏ, ଡାହୋଇ ସଂଖ୍ୟା ବଂଡ଼ନ ସଂଖ୍ୟା ସହିତ ସରଳରേଖୀୟ ଭାବେ ବୃଦ୍ଧି ପାଏ, ଏକସାଙ୍ଗରେ ଚାଲୁଥିବା ସ୍କାନ ସଂଖ୍ୟା ସୀମିତ ରହେ।
- `AppendPlan::execute_stream`: ପ୍ରତ୍ୟେକ ପେଜ୍ ପୂର୍ଣ୍ଣ ହେଲେ ତାକୁ ଅଭିମାନୀକୁ ପ୍ରଦାନ କରେ, ପୂର୍ବେକାର ବଂଡ଼ନ ଧଡ଼ ରଖାଯାଏ ନାହିଁ; ପ୍ରତିକ୍ରିୟା `ControlFlow::Break` ପ୍ରତିଦାନ କଲେ ତୁରନ୍ତ ବନ୍ଦ, ପରବର୍ତ୍ତୀ ବଂଡ଼ନ ସ୍କାନ ନକରାଯାଏ, ଓ ପ୍ରତ୍ୟେକ ଡାହୋଇ ଆରମ୍ଭରେ ବାକ୍ୟ ବଜେଟ୍ ପରୀକ୍ଷା କରେ।
- `OrderedAppendPlan`: ଯେତେବେଳେ `ORDER BY` ପୂର୍ଣ୍ଣ ପରିସର ବଂଡ଼ନ କୀ ସହିତ ଆରମ୍ଭ ହୁଏ ଓ ବାକି ଫିଲ୍ଟର ପ୍ରଦର୍ଶନ ନଥାଏ, ତେବେ ବଂଡ଼ନ କ୍ରମରେ ସ୍କାନ କରି ଆଗରୁ ବିରତି; ପ୍ରତିଦାନ ବଂଡ଼ନ, ଅ-ପରିସର ନୀତି କିମ୍ବା ଅ-ସମାନ୍ୟ ସଜ୍ଜନ ସ୍ୱତଃ ସାଧାରଣ `Append` ରେ ପଛକୁ ଯାଏ। ଛୋଟ ପେଜ୍ ଅଧୁରା ରହେଲେ ତାକୁ ହୋଷ୍ଟ୍ ଉଲଂଘନ ବୋଲି ବିଚାର କରାଯାଏ।

### ବହୁ-ବଂଡ଼ନ ଧଡ଼ ଗତି

- `MovePlan`: ଉତ୍ସ/ଲକ୍ଷ୍ୟ ପଥ, ଦ୍ୱି-ସ୍ତର ବଂଡ଼ନ କୀ, ପୂର୍ବ ଓ ନୂତନ ଧଡ଼ ଓ ସେଗୁଡ଼ିକର ଇଣ୍ଡେକ୍ସ ଧଡ଼, ପୁନଃ-ପରୀକ୍ଷ୍ୟା ଆବଶ୍ୟକ ଅନନ୍ୟତା ପ୍ରତିବନ୍ଧକ।
- `move_row`: ପୂର୍ବ ଧଡ଼କୁ ଅବରୋଧ କରି ତା'ର ମାନ ଓ ଯୋଜନାର ପୂର୍ବ ଧଡ଼ ସହ ସମ୍ମତି ପରୀକ୍ଷା, ପୂର୍ବ ଧଡ଼ ଓ ଇଣ୍ଡେକ୍ସ ମୁଚ୍ଚନ, ଲକ୍ଷ୍ୟ ସୀମା ଓ ଅନନ୍ୟତା ପ୍ରତିବନ୍ଧକ ପରୀକ୍ଷା, ନୂତନ ଧଡ଼ ଓ ଇଣ୍ଡେକ୍ସ ସମ୍ବେଦନ, PostgreSQL କ୍ରମରେ `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` ଓ `RETURNING` ଟ୍ରିଗର; `BEFORE UPDATE` ଘଟନା OLD ଓ NEW ମାନ ଉଭୟ ବହନ କରେ। ଅବରୋଧିତ ମାନ ଅସମ୍ମତି ହେଲେ `40001` ପ୍ରତିଦାନ, ସମାନ୍ତରାଳ ପରିବର୍ତ୍ତନ ହୋଇଥିବା ଧଡ଼କୁ ଗତି ନକରିବା ପାଇଁ।
- ଉତ୍ସ ଓ ଲକ୍ଷ୍ୟ ଭୌତିକ ଟେବଲ୍ ଭିନ୍ନ ହେଲେ `MoveTxnReq::forbid_one_pc` ସର୍ବଦା ସତ୍ୟ; ପଛଭାଗ ଏକ-ପର୍ଯ୍ୟାୟ କମିଟ୍ ରେ ତଥାପି ତ୍ରୁଟି ପ୍ରତିଦାନ କରେ।
- `MoveHost`: ଟ୍ରାଞ୍ଜେକ୍ସନ ଭିତରେ ଅବରୋଧ, ଧଡ଼ ଓ ଇଣ୍ଡେକ୍ସ ପଢ଼ା-ଲେଖା, ଅନନ୍ୟତା ଅନ୍ୱେଷଣ, ଟ୍ରିଗରର `!Send` ହୋଷ୍ଟ୍ ଭୂମିକା।
