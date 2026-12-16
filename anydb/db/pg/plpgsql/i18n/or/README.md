# anydb_plpgsql

PostgreSQL 19 ର PL/pgSQL କମ୍ପାଇଲର, ଅନ୍ତର୍ଭକ୍ଷେପକ, ଏବଂ exception sub-transaction ଇଞ୍ଜିନ୍।

ଏହା `CREATE FUNCTION`, `CREATE PROCEDURE`, ଏବଂ ଅନୁପନାମିତ `DO` blocks କୁ indexed IR ରେ compile କରେ, ଯାହା owning `hio` reactor ଉପରେ execute ହୁଏ; compile time ରେ variable slots କୁ number ଦିଆଯାଏ ଏବଂ runtime ରେ index ଦ୍ୱାରା ସିଧାସଳଖ `Vec<OwnedDatum>` ମାଧ୍ୟମରେ ପଢ଼ାଯାଏ, କୌଣସି name lookup ନହୁଏ।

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

  // ପ୍ରତ୍ୟେକ core ରେ ଗୋଟିଏ cache; hit ହେଲେ, compiled IR ସିଧାସଳଖ reuse ହୁଏ।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ବାସ୍ତବ executor prepare/execute କୁ TiKV transactions ଏବଂ catalog ସହ wire କରେ।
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

## ସମର୍ଥ୍ୟ

- Parameters ଏବଂ returns: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalars, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`।
- Control flow: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamic `EXECUTE ... USING`।
- Exceptions: `EXCEPTION` ଥିବା block ରେ ପ୍ରବେଶ କଲେ implicit savepoint push ହୁଏ; catch ପରେ, କେବଳ ସେହି block ରେ ହୋଇଥିବା writes ଏବଂ ନୂତନ pessimistic locks rollback ହୁଏ, local variables ରହେ, transaction ବ୍ୟବହାର ଯୋଗ୍ୟ ରହେ (`25P02` ରେ ପ୍ରବେଶ ନକରି), ଏବଂ `GET STACKED DIAGNOSTICS` populate ହୁଏ।
- ଟ୍ରାନ୍ସଆକ୍ସନ ନିୟନ୍ତ୍ରଣ: କେବଳ ଟପ-ଲେଭେଲ୍ ନନ୍-ଆଟମିକ୍ `CALL procedure()` `COMMIT`/`ROLLBACK` ଅନୁମତି ଦିଏ; ସ୍ପଷ୍ଟ ଟ୍ରାନ୍ସଆକ୍ସନ, ସାଧାରଣ ଫଙ୍କସନ, ଟ୍ରିଗର, ଏବଂ `EXCEPTION` ବ୍ଲକ୍‌ଗୁଡ଼ିକ `2D000` ରିଟର୍ନ୍ କରେ। ଏକ `FOR rec IN SELECT` କର୍ସର ଯେଉଁଟି `COMMIT` ପାରେ ଗତି କରେ, ସେଟି ଲୁପ୍ ଆରମ୍ଭ ହେବା ସମୟରେ ମ୍ୟାଟେରିଆଲାଇଜଡ୍ ହୁଏ।
- `LANGUAGE sql` ଇନଲାଇନ ବିଶ୍ଳେଷଣ: `InlineEligibility` ଭୋଲଟାଇଲିଟି, ପୁନରାବୃତ୍ତ ମୂଲ୍ୟାଙ୍କନ, `STRICT` ସମନ୍ୱୟ, `SECURITY DEFINER`, ଫଙ୍କସନ-ଲେଭେଲ୍ `SET`, ଏବଂ ରିକ୍ରୁସିଭ କଲ୍ ସାଇକଲ୍ ଯାଞ୍ଚ କରେ।

## ଅର୍ଥବିଦ୍ୟା

- `DECLARE ... CONSTANT` କୁ ଏକ ପ୍ରାରମ୍ଭିକ ମୂଲ୍ୟ ରହିବା ଆବଶ୍ୟକ; କନଷ୍ଟାଣ୍ଟକୁ ଆସାଇନମେଣ୍ଟ କମ୍ପାଇଲ୍ ଟାଇମ୍‌ରେ ପ୍ରତ୍ୟାଖ୍ୟାତ ହୁଏ; ଏକ `NOT NULL` ଭେରିଏବଲ୍‌କୁ `NULL` ଲେଖିଲେ `22004` ଉତ୍ପନ୍ନ ହୁଏ।
- `GET CURRENT DIAGNOSTICS` କେବଳ `ROW_COUNT` ଗ୍ରହଣ କରେ; `GET STACKED DIAGNOSTICS` ଏକ୍ସେପ୍ସନ ଫିଲ୍ଡ୍ ଗ୍ରହଣ କରେ ଏବଂ କୌଣସି ସକ୍ରିୟ ହ୍ୟାଣ୍ଡଲର ନ ଥିବେଲେ `0Z002` ଉତ୍ପନ୍ନ କରେ।
- `AND` / `OR` SQL ତ୍ରିମାନ ଲଜିକ୍ ଅନୁସାରେ ଶର୍ଟ-ସର୍କିଟ୍ କରେ, ତେଣୁ `false AND expr` ରେ `expr` କୁ ମୂଲ୍ୟାଙ୍କନ ନକରାଯାଏ।
- ଏକ ବ୍ଲକ୍‌କୁ ପ୍ରବେଶ କଲେ ସେଥିରେ ଘୋଷିତ ସ୍ଲଟ୍‌ଗୁଡ଼ିକ୍ ରିସେଟ୍ ହୁଏ; ଏକ ଲୁପ୍ ଭିତରେ ଥିବା `DECLARE` ବ୍ଲକ୍ ପ୍ରତି ଇଟେରେସନ୍‌ରେ ଖାଲି ଭେରିଏବଲ୍‌ସହ ଆରମ୍ଭ ହୁଏ।
- ଏକ `END` ଲେବଲ୍ ସେହି ବ୍ଲକ୍ କିମ୍ବା ଲୁପ୍‌ର ଲେବଲ୍ ସହ ମେଚ୍ କରିବା ଆବଶ୍ୟକ; ନେଷ୍ଟେଡ୍ ବ୍ଲକ୍‌ଗୁଡ଼ିକ ସେମିକୋଲନ୍‌ରେ ଶେଷ ହେବା ଆବଶ୍ୟକ।
- `OUT` ପାରାମିଟର ସହ ଏକ `RETURNS SETOF record` ଫଙ୍କସନ `RETURN NEXT;` ମାଧ୍ୟମରେ ଚାରି ପକାଇଥାଏ; `OUT` ପାରାମିଟର ସହ ଏକ ଶକ୍ଲାଲ୍ ଫଙ୍କସନ ଇକ୍ଜେକ୍ୟୁସନ୍ ଶେଷରେ ପହଞ୍ଚିଲେ ଆଉଟପୁଟ୍ ରୋ ରିଟର୍ନ୍ କରେ।

## ଡିଜାଇନ୍

`PlSqlHost` ଏକ ଜିରୋ-ଅଭରିହେଡ୍ `!Send` ଟ୍ରେଟ୍; କଲର୍‌ଗୁଡ଼ିକ ଏକ ଏକମାତ୍ର କୋର ଭିତରେ ସ୍ଟାଟିକ୍ ଡିସ୍ପାଚ୍ ମାଧ୍ୟମରେ ଏହା ପାସ୍ କରନ୍ତି। ଇଣ୍ଟରପ୍ରିଟର୍ କେବଳ SQL ଟେକ୍ସଟ୍ ଏବଂ ପାରାମିଟର୍‌ଗୁଡ଼ିକୁ ହୋଷ୍ଟକୁ ହାତ ଦିଏ, ଏବଂ ଏକ୍ସପରେସନରେ ଥିବା ଫଙ୍କସନ କଲ୍ ଏବଂ ଟାଇପ୍ କନଭର୍ସନ୍ ମଧ୍ୟ ହୋଷ୍ଟ ମାଧ୍ୟମରେ ଗତି କରେ, ତେଣୁ ଏହି ସ୍ତର କାଟାଲଗ୍ କିମ୍ବା ଟାଇପ୍ I/O ଉପରେ ନିର୍ଭରଶୀଳ ନୁହେଁ।

`LoweredRoutine` କମ୍ପାଇଲ୍ଡ ଆଉଟପୁଟ୍ କୁ `anydb_sql_vm` ଭିତରେ ଲୋୱର କରିବା ପରେ ଫ୍ରୋଜେନ୍ ଏଣ୍ଟ୍ରି ପଏଣ୍ଟ: ଏହା ରୁଟିନ୍ ନାମ ଏବଂ ସେୟାର୍ଡ ଭାର୍ଟୁଆଲ୍ ମାସିନ୍‌ର ଏଣ୍ଟ୍ରି ବ୍ଲକ୍ ସ୍ତୋର କରେ, ଏବଂ `run` କଲିଂ କୋରରେ PostgreSQL ଏକ୍ସପରେସନ ଅର୍ଥବିଦ୍ୟା ଅନୁସାରେ ଇକ୍ଜେକ୍ୟୁଟ୍ ହୁଏ। କମ୍ପାଇଲେସନ ରିପ୍ରେଜେଣ୍ଟେସନ ନିଜସ୍ୱ ଭାବେ ବିକାଶ କରାଇପାରେ, କିନ୍ତୁ କଲର୍‌ଗୁଡ଼ିକ କେବଳ ଏହି ଗୋଟିଏ ସିଗ୍ନେଚର ଉପରେ ନିର୍ଭର କରନ୍ତି।

`EXCEPTION` ପାଇଁ ସେଭପଏଣ୍ଟ ଡିପ୍ଥ `PlSqlHost::savepoint_depth` ମାଧ୍ୟମରେ ପ୍ରଦର୍ଶିତ ହୁଏ; ଯେତେବେଳେ ଡିପ୍ଥ ଶୂନ୍ୟଠାରୁ ଅଧିକ ହୁଏ, `TableStore` ପୂର୍ବରୁ ପେର୍ସିଷ୍ଟେଡ୍ କିଗୁଡ଼ିକୁ ସ୍ଥାନୀୟ ଭାବେ ପପ୍ କରିବୁନି ଏହାର ସମ୍ଭାବନା ରଖି ଅପ୍ଟିମିଷ୍ଟିକ୍ `kv_flush` କୁ ତାଲୁକ୍ କରେ।

ଫଙ୍କସନ କ୍ୟାଶ୍ OID କିମ୍ବା ସୋର୍ସ-ଟେକ୍ସଟ୍ ହାଶ୍ ଦ୍ୱାରା ଇଣ୍ଡେକ୍ସ ହୁଏ ଏବଂ ଇଣ୍ଟ୍ରୁସିଭ ଲିଙ୍କେଡ୍ ଲିଷ୍ଟ ମାଧ୍ୟମରେ ଏକ LRU ଲିଷ୍ଟ ବଜାୟ ରଖେ; ଲୁକଅପ୍, ପ୍ରୋମୋସନ, ଏବଂ ଇଭିକ୍ସନ ସବୁ `O(1)` ଅଟେ।
