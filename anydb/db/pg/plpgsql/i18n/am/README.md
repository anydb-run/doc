# anydb_plpgsql

የPostgreSQL 19 PL/pgSQL ኮምፒለር፣ አንተርፕሬተር፣ እና የኤክሴፕሽን ቁልፍ-ትራንዛክሽን ኢንጂን።

ይህ `CREATE FUNCTION`፣ `CREATE PROCEDURE`፣ እና ጥቅስ አልባ `DO` ብሎኮችን ወደ ኢንደክሰድ IR ይቀይራል፣ ይህም በገብዎቹ `hio` ሪኤክተር ላይ ይሰራል፤ የለው ጠቋሚ ክፍተቶች በማጠቃለያ ጊዜ ቁጥር ይሰጣሉ እና በራንታይም በኢንዴክስ በቀጥታ በ`Vec<OwnedDatum>` ይነቃሉ፣ ስም ፍለጋ ሳይኖር።

## አጠቃቀም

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

  // ለእያንዳንዱ ኮር አንድ ካሺ፤ ካሺ ሲመጣ፣ የተጠበቀው IR በቀጥታ ይጠቀሙልታል።
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// እውነተኛው ኪኤክህውተር prepare/executeን ከTiKV ትራንዛክሽኖች እና ከካታሎግ ጋር ይያያዛል።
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

## ችሎታዎች

- ፓራሜተሮች እና መመለሻዎች፦ `IN`፣ `OUT`፣ `INOUT`፣ `VARIADIC`፣ `DEFAULT`፣ ስካላሮች፣ `RETURNS TABLE`፣ `RETURNS SETOF`፣ `RETURN NEXT`፣ `RETURN QUERY`።
- የቁልፍ ሽክሊፍት፦ `DECLARE ... BEGIN ... END`፣ `IF/ELSIF/ELSE`፣ `CASE`፣ `LOOP`፣ `WHILE`፣ `FOR i IN ...`፣ `FOR rec IN SELECT ...`፣ `EXIT`/`CONTINUE`፣ `RAISE`፣ ዳይናሚክ `EXECUTE ... USING`።
- ኤክሴፕሽኖች፦ ከ`EXCEPTION` ያለውን ብሎክ ሲገባ፣ ያልተገለጸ ሳቭፖይንት ይገባል፤ ከመያዝ በኋላ፣ በዚያ ብሎክ ውስጥ የተሰሩ መጻጸጎች እና አዳዲስ ፔሲሚስቲክ ሎኮች ብቻ ይመልሳሉ፣ የቦታ ላኪዎች ይጠብቃሉ፣ ትራንዛክሽኑ ተጠቃሚ ነው (በ`25P02` ውስጥ ሳይገባ)፣ እና `GET STACKED DIAGNOSTICS` ይሞላል።
- የግብር ወሰጣ ቁጥር፡ በመጀመሪያ ደረጃ (top-level) ያልተረጋገጠ (non-atomic) `CALL procedure()` ብቻ `COMMIT`/`ROLLBACK` ይፈቅዳል፤ በቀጥታ የተጠቀሙ ግባዎች፣ አመቻኛ ክፍተቶች፣ ጥቋሮች፣ እና `EXCEPTION` ቦታዎች `2D000` ይመልሳሉ። `COMMIT`ን ያሻገረ `FOR rec IN SELECT` ኩርሰር በሎፕ በመጀመሩ ጊዜ ይገኛል።
- `LANGUAGE sql` በግባ ውስጥ (inline) ትንቢት፡ `InlineEligibility` ውድቀት (volatility)፣ ደጋግሞ የሚገምታ (repeated evaluation)፣ `STRICT` አስተኳስ (alignment)፣ `SECURITY DEFINER`፣ ክፍተት ደረጃ `SET`፣ እና ወደ ራሱ የሚመለስ (recursive) ነጋጠ ዑደቶችን ይፈትሻል።

## ትርጉም

- `DECLARE ... CONSTANT` መጀመሪያ ዋጋ ሊኖረው ይገባል፤ ወደ ቋሚ (constant) መለዋወጥ በምርጫ ጊዜ (compile time) ይነጻል፤ `NULL` ወደ `NOT NULL` ተለዋዋጭ ሲጻፍ `22004` ይነሳል።
- `GET CURRENT DIAGNOSTICS` `ROW_COUNT` ብቻ ይቀበላል፤ `GET STACKED DIAGNOSTICS` ግጭት (exception) መስኮችን ይቀበላል እና የሚሰራ ሠሪ (active handler) ሲሌ `0Z002` ይነሳል።
- `AND` / `OR` በSQL ሦስት-ቁልፍ ውሎጂክ (three-valued logic) መሠረት ጭረት (short-circuit) ያደርጋሉ፣ ስለዚህ `false AND expr` `expr`ን አይገምታም።
- በቦታ (block) ውስጥ ለመግባት ለእሱ የተገለጹ ቦታዎችን ዳግም ይጀምራል፤ በሎፕ ውስጥ ያለ `DECLARE` ቦታ በእያንዳንዱ ዙር (iteration) ባዶ ተለዋዋጮች ይጀምራል።
- `END` ምልክት (label) ከቦታው ወይም ከሎፕ ምልክት ጋር ማይገጥም ይገባል፤ በራስ ውስጥ ያሉ (nested) ቦታዎች በነጥብ-መስመር (semicolon) መደር መግባጀ።
- `OUT` መለዋወጫዎች (parameters) ያሉት `RETURNS SETOF record` ክፍተት በ`RETURN NEXT;` በኩል ረድቦችን ይመልሳል፤ `OUT` መለዋወጫዎች ያሉት አንድ ረድፍ (scalar) ክፍተት ኦፕሬሽን ማብጠሙ ሲያደርስ ውጤት ረድፍን ይመልሳል።

## ቅርጫት

`PlSqlHost` ዜሮ-ማስ (zero-overhead) `!Send` ባህሪ (trait) ነው፤ ጠቋሮች (callers) በአንድ ኮር ውስጥ በጠንካራ ድስፍች (static dispatch) ያስቀምጣሉ። አብነተኛው (interpreter) SQL ጽሕፈት እና መለዋወጫዎች ብቻ ወደ ገበፊ (host) ያስቀምጣል፤ ክፍተት ጥሪዎች እና በመግለጫዎች ውስጥ ያሉ ምርጫ ለውጦችም በገበፊ ይሄዳሉ፣ ስለዚህ እነዚህ ደረጃ (layer) ካታሎጎች (catalogs) ወይም ምርጫ I/O አይመሰከርም።

`LoweredRoutine` የተጠቀመ ውጤት (compiled output) ወደ `anydb_sql_vm` ሲቀንስ (lowering) ከፍተኛ ከተጠቀመ ውጤት የተቋቋመ (frozen) መግቢያ ነው፡ የክፍተት ስም እና የተጋራ ፊርማል ማሽን (shared virtual machine) መግቢያ ቦታ ያቀዳል፤ `run` በጠቋሪ ኮር ላይ በPostgreSQL መግለጫ ትርጉም ይሰራል። የምርጫ ይዘት (compilation representation) ወደፊት ሊሻሻል ይችላል፣ ጠቋሮችም ከእነዚህ አንድ ምልክት (signature) ብቻ ነው የሚመሰከሩት።

`EXCEPTION` ለውጫዊ (savepoint) ጥልቀት በ`PlSqlHost::savepoint_depth` ይታያል፤ ጥልቀቱ ከዜሮ ሲታብደው፣ `TableStore` ኢጂፕቴሚስቲክ (optimistic) `kv_flush`ን ይዘግዳል፣ ዋናነት ያገኙ (already-persisted) ቁልፎች (keys) በአካባቢ (locally) ሊገዙ (pop) እንዳይቻሉ ለማስወገድ።

የክፍተት ጌጥ (cache) በOID ወይም በምንጭ ጽሕፈት hash ይገልጻል እና በintrusive linked list በኩል LRU ዝርዝር ያስቀምጣል፤ ፍለጋ (lookups)፣ ፈጠንኛ (promotions)፣ እና ማስወገድ (evictions) ሁሉም `O(1)` ናቸው።
