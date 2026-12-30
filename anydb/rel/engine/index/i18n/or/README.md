# anydb_index

anydb ର ଦ୍ୱିତୀୟକ ସୂଚୀ, କ୍ଲଷ୍ଟର୍ଡ ମୂଲ୍ୟ, ଭେକ୍ଟର ସୂଚୀ ଏବଂ ଅନଲାଇନ୍ ବ୍ୟାକଫିଲ୍।

କୀ-ମାନ ଇନ୍କୋଡିଂ TiKV 9 ର `IndexScanExecutor` ସହ କଠୋର ଭାବେ ସମନ୍ୱୟ କରାଯାଇଛି: ଏକମାତ୍ର କ୍ଲଷ୍ଟର୍ଡ ସୂଚୀ `IndexValueForClusteredIndexVersion1` ରେ ଲେଖାଯାଏ, ସାଧାରଣ ସୂଚୀରେ ହ୍ୟାଣ୍ଡଲ୍ କୀର ଅନୁସାରେ ଯୋଡ଼ାଯାଏ, PostgreSQL ର `NULLS DISTINCT` ଏବଂ `NULLS NOT DISTINCT` ଉଭୟର ନିର୍ଦ୍ଦିଷ୍ଟ ସେମାଣ୍ଟିକ୍ସ ଅଛି। ଅଂଶିକ ସୂଚୀ ଏବଂ ପ୍ରକାଶ ସୂଚୀ ଲେଖିବା ପୂର୍ବେ ସ୍ଥାନୀୟ ଭାବେ ମୂଲ୍ୟାୟନ କରାଯାଏ, `INCLUDE` କଭରେଜ୍ କଲମ୍ ସ୍ଥାନୀୟ ମୂଲ୍ୟ ଭାବେ ସଂରକ୍ଷିତ ହୁଏ, TiKV କୁ ପୁଶ୍ଡାଉନ୍ ନକରି `KvScan` ଦ୍ୱାରା ଡିକୋଡ୍ କରାଯାଏ।

ଭେକ୍ଟର ସୂଚୀ KV ଆଡ୍ଜାସେନ୍ସି ଲିଷ୍ଟ ଏବଂ `VectorFloat32` ବାଇନାରୀ ଲାଯାଉଟ୍ ପ୍ରଦାନ କରେ, Mode A ର `[0x04, scope]` ଅଞ୍ଚଳ ଅନୁସାରେ, L2, କୋସାଇନ୍ ଏବଂ ଆଭ୍ୟନ୍ତରୀଣ ଗୁଣନ ଖୋଜ ସମର୍ଥନ କରେ। ଅନଲାଇନ୍ ସୂଚୀ ନିର୍ମାଣରେ `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` ସ୍ଥିତି ଯନ୍ତ୍ର ବ୍ୟବହୃତ ହୁଏ, କେବଳ `Public` ଅପ୍ଟିମାଇଜର ପାଇଁ ଦୃଶ୍ୟମାନ।

## ବ୍ୟବହାର

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // କୀ କଲମ୍, INCLUDE କଲମ୍ ଏବଂ ହ୍ୟାଣ୍ଡଲ୍ ପାଇଁ ଡିକୋଡ୍ କରିବା, ଟେବୁଲ୍ ଲୁକଆପ୍ ଆବଶ୍ୟକ ନାହିଁ।
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## ଇଣ୍ଟରଫେସ୍

### କୀ ଏବଂ ମାନ

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`।
- `Handle`: `Int` ଠିକ୍ ଆଠ ବାଇଟ୍; `Common`(ସମସ୍ତ Mode A ଟେବୁଲ୍ ସହିତ) ଭର୍ସନ କର୍ଡ ହେଡର `tail_len | 125 | 1 | 127 | u16_be(len)` ବ୍ୟବହାର କରେ।
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT` ଅନୁସାରେ ହ୍ୟାଣ୍ଡଲ୍ ଯୋଡ଼ିବା ଏବଂ ମାନ ମାର୍କିଂ ନିର୍ଦ୍ଧାରଣ କରେ; `IndexSpec::key_of` କେବଳ କୀ ଇନ୍କୋଡ୍ କରେ, ଡିଲିଟ୍ ଏବଂ କଭରିଂ ସୂଚୀ ପାଇଁ ପୁନରୁପଯୋଗ ପାଇଁ।
- `IndexSpec` ପ୍ରଥମ ବ୍ୟବହାରରେ ଷ୍ରେର୍ଡ କୀ ପ୍ରୀଫିକ୍ସ କ୍ୟାଶ୍ କରେ, ପରେ ଥିବା ଏଣ୍ଟ୍ରି ଏବଂ ଡିକୋଡିଂରେ ମୁକାବିନ୍ୟାସ ପୁନଃ ପ୍ରମାଣିକରଣ ନହୁଏ।
- `IndexSpec::decode`: କୀ କଲମ୍, `INCLUDE` କଲମ୍ ଏବଂ ହ୍ୟାଣ୍ଡଲ୍ ପୁନର୍କ୍ଷମା।
- `supports_tikv_index_pushdown`: `INCLUDE` କଲମ୍ ଥିଲେ `false` ପ୍ରତ୍ୟାବର୍ତ୍ତନ କରେ।

### ଅଂଶିକ ସୂଚୀ ଏବଂ ପ୍ରକାଶ ସୂଚୀ

- `ExprPlan`: `compile_expr` ଦ୍ୱାରା କ୍ୟାଟାଲଗ୍ ମଧ୍ୟରୁ ବାଇଟ୍ କମ୍ପାଇଲ୍ ହୁଏ, `anydb_expr` ର ଫ୍ଲାଟ୍ IR ମୂଲ୍ୟାୟନ ପୁନରୁପଯୋଗ କରେ।
- `Maintainer::on_update`: ପ୍ରଯୋଜକ `false/NULL <-> true` ମଧ୍ୟରେ ପରିବର୍ତ୍ତନ ହେଲେ, କେବଳ ସମ୍ବନ୍ଧିତ ଏଣ୍ଟ୍ରିର ଯୋଡ଼ିବା-ମିଶାଇବା କରେ।

### ଭେକ୍ଟର ସୂଚୀ

- `KvHnsw`: ଆଡ୍ଜାସେନ୍ସି ପଞ୍ଘ, ଭେକ୍ଟର ପଞ୍ଘ, ଟମ୍ବଷ୍ଟୋନ୍ ପଞ୍ଘ ଏବଂ ମେଜର କରିବା ପାଇଁ ଯାଉଥିବା କୁଇର୍ର କୀ ଅନ୍ତରାଳ, Mode A ସ୍କୋପ୍ ସ୍ୱାଭାବିକ ଭାବେ ପୃଥକ।
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: ଲେଖିବା, ମେଜର, ଟମ୍ବଷ୍ଟୋନ୍ ଏବଂ ଖୋଜ; ଖୋଜ ଦୁର୍ବଳ ଗ୍ରାଫରେ ସୀମିତ ପଡ଼ୋସୀ କ୍ଷେତ୍ର ଦ୍ୱାରା ପୂର୍ଣ୍ଣ କରେ, ସମ୍ପୂର୍ଣ୍ଣ ଭେକ୍ଟର ସ୍କାନ୍ ପର୍ଯ୍ୟନ୍ତ ନିମ୍ନସ୍ଥାପିତ ହୁଏ ନାହିଁ।
- `KvHnswIndex::with_logical_prefix`: କଲ୍ଲର ଲଜିକାଲ୍ ପ୍ରୀଫିକ୍ସ ଦ୍ୱାରା SQL ଭୌତିକ ଟେବୁଲ୍ ପ୍ରୀଫିକ୍ସ ପ୍ରତିସ୍ଥାପିତ କରେ, Valkey Search ଭଳି ନିରୀକ୍ୱ SQL ଇନ୍ଜିନ୍ ପାଇଁ ସ୍ୱାୟତ୍ତ ସଂଗଠନ ଏବଂ ବିଲେ-ଉତ୍ପାଦନ ଅଞ୍ଚଳରେ ଏକମାତ୍ର ବାସ୍ତବକରଣ ଅଭିସାର ପାଇଁ।
- `KvHnswIndex::with_hnsw_params`: ପ୍ରଥମ ଲେଖିବା ସେଟିଂ ପଞ୍ଘ ସମୟରେ ବ୍ୟବହୃତ `M` ଏବଂ `EF_CONSTRUCTION` ନିର୍ଦ୍ଧାରଣ କରେ।
- `UpperLayerCache`: `BoundedLru` ଉପରେ ଆଧାରିତ ଆଡ୍ଜାସେନ୍ସି ପଞ୍ଘ ରୋ-ଓନଲି କ୍ୟାଶ୍; ହିଟ୍ ସମୟରେ ଟମ୍ବଷ୍ଟୋନ୍ ପଞ୍ଘ ଅତିରିକ୍ତ ଲେଖା ନହୁଏ, ମେଜର କେବଳ ପରିବର୍ତ୍ତିତ କୀକୁ ଅବଲକ୍ଷ୍ୟ କରେ।

### ଅନଲାଇନ୍ ବ୍ୟାକଫିଲ୍

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`।
- `Maintainer::on_insert`, `on_delete`, `backfill`: ସ୍ଥିତି ଅନୁସାରେ ଲେଖିବା ଏବଂ ଡିଲିଟ୍ ର ପାଳନ ନିର୍ଦ୍ଧାରଣ କରେ।
- `write_reorg_batch`: ଏକ TiKV ଟ୍ରାକ୍ସକ୍ସନରେ ସୀମିତ ପରିମାଣର ଇତିହାସିକ ଏଣ୍ଟ୍ରି ଲେଖାଯାଏ; ଗୋ-ଷେଜ୍ କମିଟ୍ `one_pc_commit_ts` ପ୍ରତ୍ୟାବର୍ତ୍ତନ କଲେ ସିଧାସଳଖ ଶେଷ ହୁଏ, ଅତିରିକ୍ତ `Commit` ପଠାଯାଏ ନାହିଁ। ଦୁଇ-ଷେଜ୍ କମିଟ୍ `min_commit_ts` ଏବଂ `tso` ର ବଡ଼ ମାନ ଗ୍ରହଣ କରେ, କମିଟ୍ ବିଫଳ ହେଲେ ଲକ୍ ଗତିକରଣ ପାଇଁ ଚେଷ୍ଟା କରାଯାଏ। `NULLS DISTINCT` ଡିଗ୍ରେଡେଡ୍ ଏଣ୍ଟ୍ରିରେ `Assertion::NotExist` ଯୋଡ଼ାଯାଏ ନାହିଁ, ଦୁରୂପଯୋଗ ବ୍ୟାକଫିଲ୍ ଏକାମତା ବିରୋଧକୁ ଭୁଲପରି ନିର୍ଦ୍ଧାରଣ କରେ ନାହିଁ।
