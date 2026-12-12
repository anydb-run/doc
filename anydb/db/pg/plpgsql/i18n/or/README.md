# anydb_plpgsql

PostgreSQL 19ର PL/pgSQL କମ୍ପାଇଲର୍, ଇଣ୍ଟରପ୍ରିଟର୍ ଏବଂ ଏକ୍ସେପ୍ସନ୍ ସବ୍‌ଟ୍ରାଞ୍ଜାକ୍ସନ୍ ଇଞ୍ଜିନ୍।

ଏହା `CREATE FUNCTION`, `CREATE PROCEDURE` ଏବଂ ନିରାକାର `DO` ବ୍ଲକ୍‌ଗୁଡ଼ିକୁ ଇଣ୍ଡେକ୍ସଯୁକ୍ତ IRରେ କମ୍ପାଇଲ୍ କରି ସେହି `hio` ରିଆକ୍ଟର୍‌ରେ ନିଷ୍ପାଦନ କରେ; ଭେରିଏବଲ୍ ସ୍ଲଟ୍‌ଗୁଡ଼ିକୁ କମ୍ପାଇଲ୍ ସମୟରେ ନମ୍ବର ଦିଆଯାଏ ଏବଂ ରନ୍‌ଟାଇମ୍‌ରେ ସିଧାସଳଖ `Vec<OwnedDatum>` ଇଣ୍ଡେକ୍ସ ମାଧ୍ୟମରେ ପଢ଼ାଯାଏ, ନାମ ଖୋଜାଯାଏ ନାହିଁ।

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

// ବାସ୍ତବ ଏକ୍ଜିକ୍ୟୁଟର୍ `prepare/execute`କୁ TiKV ଟ୍ରାଞ୍ଜାକ୍ସନ୍ ଏବଂ ଡିରେକ୍ଟୋରି ସହ ଯୋଡ଼େ।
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

## ସାମର୍ଥ୍ୟ

- ପାରାମିଟର୍ ଏବଂ ରିଟର୍ନ: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, ସ୍କାଲାର୍, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`।
- ନିୟନ୍ତ୍ରଣ ପ୍ରବାହ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ଡାଇନାମିକ୍ `EXECUTE ... USING`।
- ଏକ୍ସେପ୍ସନ୍: `EXCEPTION` ଥିବା ବ୍ଲକ୍‌ରେ ପ୍ରବେଶ କଲେ ଏକ ଗୁପ୍ତ ସେଭପଏଣ୍ଟ୍ ଷ୍ଟାକ୍‌ରେ ପୁଶ୍ କରାଯାଏ; କ୍ୟାଚ୍ ହେବା ପରେ କେବଳ ସେହି ବ୍ଲକ୍‌ରେ କରାଯାଇଥିବା ଲେଖା ଏବଂ ନୂଆ ପେସିମିଷ୍ଟିକ୍ ଲକ୍‌ଗୁଡ଼ିକୁ ରୋଲ୍‌ବ୍ୟାକ୍ କରାଯାଏ, ସ୍ଥାନୀୟ ଭେରିଏବଲ୍‌ଗୁଡ଼ିକ ଅକ୍ଷୁଣ୍ଣ ରହେ, ଟ୍ରାଞ୍ଜାକ୍ସନ୍ ପୁନରୁଦ୍ଧାର ପରେ ବ୍ୟବହାରଯୋଗ୍ୟ ରହେ (`25P02`କୁ ପ୍ରବେଶ କରେ ନାହିଁ), ଏବଂ `GET STACKED DIAGNOSTICS` ପୂରଣ କରାଯାଏ।
- ଟ୍ରାଞ୍ଜାକ୍ସନ୍ ନିୟନ୍ତ୍ରଣ: କେବଳ ଶୀର୍ଷ ସ୍ତରର ଅଣ-ଆଟମିକ୍ `CALL procedure()`କୁ `COMMIT`/`ROLLBACK` କରିବାକୁ ଅନୁମତି ମିଳେ; ସ୍ପଷ୍ଟ ଟ୍ରାଞ୍ଜାକ୍ସନ୍, ସାଧାରଣ ଫଙ୍କସନ୍, ଟ୍ରିଗର୍ ଏବଂ `EXCEPTION` ବ୍ଲକ୍‌ରୁ ଫେରିଲେ `2D000` ଫେରାଯାଏ। `COMMIT`କୁ ଅତିକ୍ରମ କରୁଥିବା `FOR rec IN SELECT` କର୍ସର୍‌ଟି ଲୁପ୍‌ରେ ପ୍ରବେଶ କରିବା ବେଳେ ହିଁ ମେଟେରିଆଲାଇଜ୍ ହୋଇଯାଏ।
- `LANGUAGE sql` ଇନ୍‌ଲାଇନ୍ ବିଶ୍ଳେଷଣ: `InlineEligibility` ପରିବର୍ତ୍ତନଶୀଳତା, ପୁନରାବୃତ୍ତି ଗଣନା, `STRICT` ସମନ୍ୱୟ, `SECURITY DEFINER`, ଫଙ୍କସନ୍-ସ୍ତରୀୟ `SET` ଏବଂ ରିକର୍ସିଭ୍ କଲ୍ ଚକ୍ର ଯାଞ୍ଚ କରେ।

## ସିମାଣ୍ଟିକ୍ସ

- `DECLARE ... CONSTANT` ସହିତ ଆରମ୍ଭିକ ମୂଲ୍ୟ ରହିବା ଅନିବାର୍ଯ୍ୟ; କନ୍‌ଷ୍ଟାଣ୍ଟ୍‌କୁ ମୂଲ୍ୟ ନିର୍ଦ୍ଦେଶ କରିବା କମ୍ପାଇଲ୍ ସମୟରେ ପ୍ରତ୍ୟାଖ୍ୟାନ ହୁଏ; `NOT NULL` ଭେରିଏବଲ୍‌କୁ `NULL` ଲେଖିଲେ `22004` ତ୍ରୁଟି ମିଳେ।
- `GET CURRENT DIAGNOSTICS` କେବଳ `ROW_COUNT` ଗ୍ରହଣ କରେ; `GET STACKED DIAGNOSTICS` ଏକ୍ସେପ୍ସନ୍ ଫିଲ୍ଡଗୁଡ଼ିକୁ ଗ୍ରହଣ କରେ, ଏବଂ କୌଣସି ସକ୍ରିୟ ପ୍ରୋସେସର୍ ନଥିଲେ `0Z002` ତ୍ରୁଟି ମିଳେ।
- `AND` / `OR` SQLର ତିନି-ମୂଲ୍ୟ ଲଜିକ୍ ଅନୁସାରେ ଶର୍ଟ-ସର୍କିଟ୍ କରେ, ତେଣୁ `false AND expr`ରେ `expr`କୁ ମୂଲ୍ୟାୟନ କରାଯାଏ ନାହିଁ।
- ବ୍ଲକ୍‌ରେ ପ୍ରବେଶ କଲେ ସେହି ବ୍ଲକ୍‌ରେ ଘୋଷଣା କରାଯାଇଥିବା ସ୍ଲଟ୍‌ଗୁଡ଼ିକୁ ରିସେଟ୍ କରାଯାଏ; ଲୁପ୍‌ରେ ଥିବା `DECLARE` ବ୍ଲକ୍ ପ୍ରତ୍ୟେକ ଇଟରେସନ୍‌ରେ ଖାଲି ଭେରିଏବଲ୍‌ରୁ ଆରମ୍ଭ ହୁଏ।
- `END` ଟ୍ୟାଗ୍ ବ୍ଲକ୍ କିମ୍ବା ଲୁପ୍‌ର ଟ୍ୟାଗ୍ ସହ ସମାନ ହେବା ଆବଶ୍ୟକ, ଏବଂ ନେଷ୍ଟ୍ କରାଯାଇଥିବା ବ୍ଲକ୍‌ଗୁଡ଼ିକୁ ସେମିକୋଲନ୍‌ରେ ଶେଷ କରିବା ଆବଶ୍ୟକ।
- `OUT` ପାରାମିଟର୍ ଥିବା `RETURNS SETOF record` ଫଙ୍କସନ୍ `RETURN NEXT;` ବ୍ୟବହାର କରି ରୋ୍‌ଗୁଡ଼ିକୁ ଫେରାଏ; `OUT` ପାରାମିଟର୍ ଥିବା ସ୍କାଲାର୍ ଫଙ୍କସନ୍ ନିଷ୍ପାଦନ ଶେଷରେ ଆଉଟ୍‌ପୁଟ୍ ରୋ୍‌ଟି ଫେରାଏ।

## ଡିଜାଇନ୍

`PlSqlHost` ହେଉଛି ଶୂନ୍ୟ-ଖର୍ଚ୍ଚର `!Send` ଟ୍ରେଟ୍; କଲ୍ କରୁଥିବା ପକ୍ଷ ଏକକ କୋର୍‌ରେ ଷ୍ଟାଟିକ୍ ଡିସ୍‌ପ୍ୟାଚ୍ ମାଧ୍ୟମରେ ଏହାକୁ ପଠାଏ। ଇଣ୍ଟରପ୍ରିଟର୍ କେବଳ SQL ଟେକ୍ସ୍ଟ ଏବଂ ପାରାମିଟର୍‌ଗୁଡ଼ିକୁ ହୋଷ୍ଟ୍‌କୁ ଦିଏ; ଏକ୍ସପ୍ରେସନ୍‌ରେ ଥିବା ଫଙ୍କସନ୍ କଲ୍ ଏବଂ ଟାଇପ୍ କନ୍‌ଭର୍ସନ୍ ମଧ୍ୟ ହୋଷ୍ଟ୍ ମାଧ୍ୟମରେ ଚାଲେ, ତେଣୁ ଏଠାରେ ଡିରେକ୍ଟୋରି କିମ୍ବା ଟାଇପ୍ I/O ଉପରେ ନିର୍ଭରତା ନାହିଁ।

`LoweredRoutine` ହେଉଛି କମ୍ପାଇଲ୍ ଫଳାଫଳକୁ `anydb_sql_vm`କୁ ଡିମେନ୍ସନ୍ କରିଥିବା ଏକ ଫ୍ରୋଜେନ୍ ଏଣ୍ଟ୍ରି ପଏଣ୍ଟ୍: ଏହା ରୁଟିନ୍‌ର ନାମ ଏବଂ ସେୟାର୍ଡ ଭର୍ଚୁଆଲ୍ ମେସିନ୍‌ର ଏଣ୍ଟ୍ରି ବ୍ଲକ୍ ସଂରକ୍ଷଣ କରେ, ଏବଂ `run` PostgreSQL ଏକ୍ସପ୍ରେସନ୍ ସିମାଣ୍ଟିକ୍ସ ଅନୁସାରେ କଲ୍ କରୁଥିବା କୋର୍‌ରେ ନିଷ୍ପାଦନ କରେ। କମ୍ପାଇଲ୍ ପ୍ରତିନିଧିତ୍ୱକୁ ଆଗକୁ ବିକଶିତ କରାଯାଇପାରେ; କଲ୍ କରୁଥିବା ପକ୍ଷ କେବଳ ଏହି ସିଗ୍ନେଚର୍‌ ଉପରେ ନିର୍ଭର କରେ।

`EXCEPTION`ର ସେଭପଏଣ୍ଟ୍ ଗଭୀରତାକୁ `PlSqlHost::savepoint_depth` ମାଧ୍ୟମରେ ଉପଲବ୍ଧ କରାଯାଏ; ଗଭୀରତା ଶୂନ୍ୟଠାରୁ ଅଧିକ ହେଲେ `TableStore` ଓପ୍ଟିମିଷ୍ଟିକ୍ `kv_flush`କୁ ସ୍ଥଗିତ ରଖେ, ଯାହାଦ୍ୱାରା ଡିସ୍କରେ ଲେଖାଯାଇଥିବା କିଗୁଡ଼ିକୁ ସ୍ଥାନୀୟ ଭାବେ ପୁଲ୍ ଆଉଟ୍ କରିହେବ ନାହିଁ ବୋଲି ପରିସ୍ଥିତି ଏଡ଼ାଇଯାଏ।

ଫଙ୍କସନ୍ କ୍ୟାଶ୍‌କୁ OID କିମ୍ବା ସୋର୍ସ ଟେକ୍ସ୍ଟ ହ୍ୟାଶ୍‌ରେ ଇଣ୍ଡେକ୍ସ କରାଯାଏ ଏବଂ ଇନ୍‌ଟ୍ରୁସିଭ୍ ଲିଙ୍କ୍ଡ ଲିଷ୍ଟ୍ ବ୍ୟବହାର କରି LRU ରକ୍ଷା କରାଯାଏ; ଖୋଜା, ପ୍ରାଥମିକତା ବୃଦ୍ଧି ଏବଂ ଏକ୍ସଲୁସନ୍ ସମସ୍ତେ `O(1)`।
