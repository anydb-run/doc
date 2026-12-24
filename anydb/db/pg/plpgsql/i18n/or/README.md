# anydb_plpgsql

PostgreSQL 19 ର PL/pgSQL କମ୍ପାଇଲର୍, ଇଣ୍ଟରପ୍ରିଟର୍ ଏବଂ ଏକ୍ସେପ୍ସନ୍ ସବ୍‌ଟ୍ରାଞ୍ଜାକ୍ସନ୍ ଇଞ୍ଜିନ୍।

ଏହା `CREATE FUNCTION`, `CREATE PROCEDURE` ଏବଂ ନିରାକାର `DO` ବ୍ଲକ୍‌ଗୁଡ଼ିକୁ ଇଣ୍ଡେକ୍ସିତ ମଧ୍ୟବର୍ତ୍ତୀ ପ୍ରତିନିଧିତ୍ୱ (IR)ରେ କମ୍ପାଇଲ୍ କରେ; ଏହି IR ସମ୍ପୃକ୍ତ `hio` ରିଆକ୍ଟର୍‌ରେ ଚାଲେ। ଚଳକ ସ୍ଲଟ୍‌ଗୁଡ଼ିକୁ କମ୍ପାଇଲ୍ ସମୟରେ ସଂଖ୍ୟାୟିତ କରାଯାଏ ଏବଂ ରନ୍‌ଟାଇମ୍‌ରେ `Vec<OwnedDatum>` ମାଧ୍ୟମରେ ସିଧାସଳଖ ଇଣ୍ଡେକ୍ସ ଅନୁସାରେ ପଢ଼ାଯାଏ, ନାମ ଖୋଜିବାର ଆବଶ୍ୟକତା ନଥାଏ।

## ବ୍ୟବହାର

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // ପ୍ରତ୍ୟେକ କୋର୍ ପାଇଁ ଗୋଟିଏ କ୍ୟାଶ୍; ହିଟ୍ ହେଲେ ପୂର୍ବରୁ କମ୍ପାଇଲ୍ ହୋଇଥିବା IRକୁ ସିଧାସଳଖ ପୁନଃବ୍ୟବହାର କରାଯାଏ।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ପ୍ରକୃତ ଏକ୍ଜିକ୍ୟୁଟର୍ `prepare/execute`କୁ TiKV ଟ୍ରାଞ୍ଜାକ୍ସନ୍ ଏବଂ ଡିରେକ୍ଟୋରି ସହ ଯୋଡ଼େ।
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## ବୈଶିଷ୍ଟ୍ୟ

- ପାରାମିଟର୍ ଏବଂ ଫେରତ ମୂଲ୍ୟ: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, ସ୍କାଲାର୍, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`।
- ନିୟନ୍ତ୍ରଣ ପ୍ରବାହ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ଡାଇନାମିକ୍ `EXECUTE ... USING`।
- ଏକ୍ସେପ୍ସନ୍ ପରିଚାଳନା: `EXCEPTION` ଥିବା ବ୍ଲକ୍‌ରେ ପ୍ରବେଶ କରିବାବେଳେ ଏକ ଅନ୍ତର୍ନିହିତ ସେଭପଏଣ୍ଟ୍ ପୁଶ୍ କରାଯାଏ; କ୍ୟାଚ୍ ହେବା ପରେ କେବଳ ସେହି ବ୍ଲକ୍‌ରେ ସମ୍ପନ୍ନ ଲେଖା କାର୍ଯ୍ୟ ଏବଂ ନୂଆ ପେସିମିଷ୍ଟିକ୍ ଲକ୍‌ଗୁଡ଼ିକୁ ରୋଲ୍‌ବ୍ୟାକ୍ କରାଯାଏ। ସ୍ଥାନୀୟ ଚଳକଗୁଡ଼ିକ ଅକ୍ଷୁଣ୍ଣ ରହେ, ଟ୍ରାଞ୍ଜାକ୍ସନ୍ ବ୍ୟବହାରଯୋଗ୍ୟ ରହେ (ଏହା `25P02` ସ୍ଥିତିକୁ ଯାଏ ନାହିଁ), ଏବଂ `GET STACKED DIAGNOSTICS` ପୂରଣ କରାଯାଏ।
- ଟ୍ରାଞ୍ଜାକ୍ସନ୍ ନିୟନ୍ତ୍ରଣ: କେବଳ ଶୀର୍ଷ ସ୍ତରର ଅଣ-ଆଟମିକ୍ `CALL procedure()`କୁ `COMMIT`/`ROLLBACK` କରିବାର ଅନୁମତି ଅଛି; ସ୍ପଷ୍ଟ ଟ୍ରାଞ୍ଜାକ୍ସନ୍, ସାଧାରଣ ଫଙ୍କସନ୍, ଟ୍ରିଗର୍ ଏବଂ `EXCEPTION` ବ୍ଲକ୍ ସମସ୍ତେ `2D000` ଫେରାଅନ୍ତି। `COMMIT`କୁ ଅତିକ୍ରମ କରୁଥିବା `FOR rec IN SELECT` କର୍ସର୍‌ଗୁଡ଼ିକ ଲୁପ୍ ଆରମ୍ଭରେ ମେଟେରିଆଲାଇଜ୍ ହୁଅନ୍ତି।
- `LANGUAGE sql` ଇନ୍‌ଲାଇନ୍ ବିଶ୍ଳେଷଣ: `InlineEligibility` ପରିବର୍ତ୍ତନଶୀଳତା, ପୁନରାବୃତ୍ତି ଗଣନା, `STRICT` ସମନ୍ୱୟ, `SECURITY DEFINER`, ଫଙ୍କସନ୍-ସ୍ତରୀୟ `SET` ଏବଂ ପୁନରାବୃତ୍ତି କଲ୍ ଚକ୍ରକୁ ଯାଞ୍ଚ କରେ।

## ଅର୍ଥବିଦ୍ୟା

- `DECLARE ... CONSTANT`ରେ ଅବଶ୍ୟ ପ୍ରାରମ୍ଭିକ ମୂଲ୍ୟ ଥିବା ଆବଶ୍ୟକ; କନ୍‌ଷ୍ଟାଣ୍ଟ୍‌କୁ ମୂଲ୍ୟ ନିର୍ଦ୍ଦେଶ କରିବା କମ୍ପାଇଲ୍ ସମୟରେ ପ୍ରତ୍ୟାଖ୍ୟାନ ହୁଏ; `NOT NULL` ଚଳକକୁ `NULL` ଲେଖିଲେ `22004` ଟ୍ରିଗର୍ ହୁଏ।
- `GET CURRENT DIAGNOSTICS` କେବଳ `ROW_COUNT` ଗ୍ରହଣ କରେ; `GET STACKED DIAGNOSTICS` ଏକ୍ସେପ୍ସନ୍ ଫିଲ୍ଡଗୁଡ଼ିକୁ ଗ୍ରହଣ କରେ ଏବଂ କୌଣସି ସକ୍ରିୟ ପ୍ରୋସେସର୍ ନଥିଲେ `0Z002` ପ୍ୟାକ୍ କରେ।
- `AND` / `OR` SQLର ତ୍ରିମୂଲ୍ୟ ଯୁକ୍ତି ଅନୁସାରେ ଶର୍ଟ-ସର୍କିଟ୍ ଗଣନା କରେ; ତେଣୁ `false AND expr`ରେ `expr`କୁ ଗଣନା କରାଯାଏ ନାହିଁ।
- ବ୍ଲକ୍‌ରେ ପ୍ରବେଶ କରିବାବେଳେ ସେଠାରେ ଘୋଷଣା କରାଯାଇଥିବା ଚଳକ ସ୍ଲଟ୍‌ଗୁଡ଼ିକ ରିସେଟ୍ ହୁଏ; ଲୁପ୍‌ରେ ଥିବା `DECLARE` ବ୍ଲକ୍‌ର ଚଳକଗୁଡ଼ିକ ପ୍ରତ୍ୟେକ ଇଟରେସନ୍ ଆରମ୍ଭରେ ଖାଲି ଥାଏ।
- `END` ଲେବଲ୍‌ଟି ନିଜ ବ୍ଲକ୍ କିମ୍ବା ଲୁପ୍‌ର ଲେବଲ୍ ସହ ମେଳ ଖାଇବା ଆବଶ୍ୟକ; ନେଷ୍ଟ୍ କରାଯାଇଥିବା ବ୍ଲକ୍‌ଗୁଡ଼ିକୁ ଅବଶ୍ୟ ସେମିକୋଲନ୍‌ରେ ଶେଷ କରିବାକୁ ପଡ଼େ।
- `OUT` ପାରାମିଟର୍ ଥିବା `RETURNS SETOF record` ଫଙ୍କସନ୍ `RETURN NEXT;` ମାଧ୍ୟମରେ ରୋ୍‌ଗୁଡ଼ିକ ଫେରାଏ; `OUT` ପାରାମିଟର୍ ଥିବା ସ୍କାଲାର୍ ଫଙ୍କସନ୍ ନିଷ୍ପାଦନ ଶେଷରେ ଔଟପୁଟ୍ ରୋ୍‌ଟି ଫେରାଏ।

## ଡିଜାଇନ୍

`PlSqlHost` ହେଉଛି ଶୂନ୍ୟ-ଖର୍ଚ୍ଚର `!Send` ଟ୍ରେଟ୍; କଲ୍‌କର୍ତ୍ତା ଏକକ କୋର୍‌ରେ ଷ୍ଟାଟିକ୍ ଡିସ୍ପାଚ୍ ମାଧ୍ୟମରେ ଏହାକୁ ପାସ୍ କରେ। ଇଣ୍ଟରପ୍ରିଟର୍ କେବଳ SQL ଟେକ୍ସଟ୍ ଏବଂ ପାରାମିଟର୍‌ଗୁଡ଼ିକୁ ହୋଷ୍ଟ୍‌କୁ ପାସ୍ କରେ; ଏକ୍ସପ୍ରେସନ୍‌ରେ ଥିବା ଫଙ୍କସନ୍ କଲ୍ ଏବଂ ଟାଇପ୍ କନ୍‌ଭର୍ସନ୍ ମଧ୍ୟ ହୋଷ୍ଟ୍ ମାଧ୍ୟମରେ ସମ୍ପନ୍ନ ହୁଏ। ତେଣୁ ଏହି ସ୍ତରଟି ଡିରେକ୍ଟୋରି କିମ୍ବା ଟାଇପ୍ I/O ଉପରେ ନିର୍ଭର କରେ ନାହିଁ।

`LoweredRoutine` ହେଉଛି କମ୍ପାଇଲ୍ ଡାଟାକୁ `anydb_sql_vm`ରେ ଲୋଅର୍ କରିବା ପରେ ମିଳୁଥିବା ଫ୍ରୋଜେନ୍ ଏଣ୍ଟ୍ରି ପଏଣ୍ଟ୍: ଏହା ରୁଟିନ୍‌ର ନାମ ଏବଂ ସେୟାର୍ଡ ଭର୍ଚୁଆଲ୍ ମେସିନ୍‌ର ଏଣ୍ଟ୍ରି ବ୍ଲକ୍ ସଂରକ୍ଷଣ କରେ; `run` କଲ୍ କରାଯାଇଥିବା କୋର୍‌ରେ PostgreSQL ଏକ୍ସପ୍ରେସନ୍ ସେମାଣ୍ଟିକ୍ସ ଅନୁସାରେ ନିଷ୍ପାଦନ ହୁଏ। କମ୍ପାଇଲ୍ ପ୍ରତିନିଧିତ୍ୱ ଆଗକୁ ବିକଶିତ ହୋଇପାରେ, କିନ୍ତୁ କଲ୍‌କର୍ତ୍ତା କେବଳ ଏହି ଏକକ ସିଗ୍ନେଚର୍‌କୁ ନିର୍ଭର କରେ।

`EXCEPTION`ର ସେଭପଏଣ୍ଟ୍ ଗଭୀରତାକୁ `PlSqlHost::savepoint_depth` ମାଧ୍ୟମରେ ଉପଲବ୍ଧ କରାଯାଏ; ଗଭୀରତା ଶୂନ୍ୟଠାରୁ ଅଧିକ ହେଲେ `TableStore` ଓପ୍ଟିମିଷ୍ଟିକ୍ `kv_flush`କୁ ବିଳମ୍ବିତ କରେ, ଯାହାଦ୍ୱାରା ପର୍ସିଷ୍ଟେଣ୍ଟ୍ ହୋଇଥିବା କୀଗୁଡ଼ିକୁ ସ୍ଥାନୀୟ ଭାବେ ପପ୍ କରିହେବ ନାହିଁ।

ଫଙ୍କସନ୍ କ୍ୟାଶ୍ OID କିମ୍ବା ସୋର୍ସ ଟେକ୍ସଟ୍ ହ୍ୟାଶ୍ ଅନୁସାରେ ଇଣ୍ଡେକ୍ସିତ ହୁଏ ଏବଂ ଇନ୍‌ଟ୍ରୁସିଭ୍ ଲିଙ୍କ୍ଡ ଲିଷ୍ଟ୍ ମାଧ୍ୟମରେ LRU ଲିଷ୍ଟ୍ ରକ୍ଷା କରେ; ଖୋଜ, ପ୍ରମୋଟ୍ ଏବଂ ଇଭିକ୍ଟ୍ ସମସ୍ତେ `O(1)`।
