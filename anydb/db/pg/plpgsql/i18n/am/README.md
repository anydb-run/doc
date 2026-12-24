# anydb_plpgsql

የፖስትግሬስክል 19 የፕላ/ግፒኤስኪውል ኮምፒሌር፣ ኢንተርፕሪተር እና ኤክሴፕሽን ቁልፍ ገባነት ሞተር።

ይህ `CREATE FUNCTION`፣ `CREATE PROCEDURE` እና ማዕዘን-ያለ `DO` ብሎኮችን ወደ ቁጥር-ቆጣጠሪ መካከለኛ ድርጅት (IR) ይቀይራል፤ ይህ IR በራሱ `hio` ሪአክተር ላይ ይገዛል፤ የቫሪያብል ሱኮች በኮምፒል ጊዜ ቁጥር ይሰጣሉ፣ በራን-ጣይም ጊዜ በ `Vec<OwnedDatum>` በቀጥታ በቁጥር ይባሉ፣ የፊደል ፍልግት አያስፈልግም።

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

  // ለእያንዳንዱ ኮር አንድ ካሽ፤ ሲመጣ ቀጥታ የተቀየረ IR ይጠቀማል።
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ዋናው ኤክዚኩተር prepare/execute ን ከ TiKV ገባነት እና ካታሎግ ጋር ያገናዋል።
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

## ባህሪያት እና ሥራዎች

- ፓራሜትሮች እና የመመለሻ ዋጋዎች፡ `IN`፣ `OUT`፣ `INOUT`፣ `VARIADIC`፣ `DEFAULT`፣ ስካላር፣ `RETURNS TABLE`፣ `RETURNS SETOF`፣ `RETURN NEXT`፣ `RETURN QUERY`።
- የቁልፍ ሽክሊፍት፦ `DECLARE ... BEGIN ... END`፣ `IF/ELSIF/ELSE`፣ `CASE`፣ `LOOP`፣ `WHILE`፣ `FOR i IN ...`፣ `FOR rec IN SELECT ...`፣ `EXIT`/`CONTINUE`፣ `RAISE`፣ ዳይናሚክ `EXECUTE ... USING`።
- የኤክሴፕሽን ማስተዳደር፡ ወደ `EXCEPTION` ያለው ብሎክ ሲገባ ስቶ-ቅርብ ሰቭ-ፖይንት ይጠጋል፤ ከተጫነ በኋላ፣ በዚያ ብሎክ ውስጥ የተከናወኑ የግላ ማስግታ እና አዳዲስ ፔሲሚስቲክ ሎኮች ብቻ ይመልሳሉ፣ ሎካል ቫሪያብሎች ይቆያሉ፣ ገባነቱ በቀላሉ ይቀጥላል (በ `25P02` ሁኔታ ውስጥ አይገባም)፣ እና `GET STACKED DIAGNOSTICS` ይሞላል።
- የገባነት ቁጥጥር፡ ከላይኛው ደረጃ የሆነ ራስ-ገጽ ካልሆነ `CALL procedure()` ብቻ `COMMIT`/`ROLLBACK` ያቻላል፤ ግልጽ ገባነት፣ የተለመዱ ፈንክሽኖች፣ ትሪግረሮች እና `EXCEPTION` ብሎኮች በሁሉም `2D000` ይመልሳሉ። በ `COMMIT` መካከል የሚገኝ `FOR rec IN SELECT` ኪዩርስር በሎፕ መጀመሪያ ላይ ይገለጻል።
- `LANGUAGE sql` የሙቀት ትንትና፡ `InlineEligibility` የመላክነት፣ ዳግመ-ፍታ፣ `STRICT` ጣም፣ `SECURITY DEFINER`፣ የፈንክሽን ደረጃ `SET` እና ሪኩሲቭ ጥሪ ዴባ ይፈልጋል።

## ትርጉም

- `DECLARE ... CONSTANT` መጀመሪያዊ ዋጋ ግዴታ አለው፤ ለኮንስታንት ማዘዝ በኮምፒል ጊዜ ይከላከላል፤ ወደ `NOT NULL` ቫሪያብል `NULL` መጻጠር `22004` ይነሳል።
- `GET CURRENT DIAGNOSTICS` `ROW_COUNT` ብቻ ይቀበላል፤ `GET STACKED DIAGNOSTICS` የኤክሴፕሽን ሃብቶችን ይቀበላል፣ እና ሲሆነ ንቁ ፕሮሰሰር ከሌለ `0Z002` ያነሳል።
- `AND` / `OR` በ SQL ሶስት-ሜዳ ሎጂክ በመከተል ማጭሪያ ፍታ ያደርጋሉ፣ ስለዚህ `false AND expr` `expr` አይፈትሽም።
- ወደ ብሎክ ሲገባ የተገለጸው ቫሪያብል ሱኮች ይገለባጭላሉ፤ በሎፕ ውስጥ `DECLARE` ብሎክ በእያንዳንዱ ኢተሬሽን መጀመሪያ ላይ ቫሪያብሎች ባዶ ናቸው።
- `END` ላብል ከያለው ብሎክ ወይም ሎፕ ላብል ጋር መጣጣም አለበት፤ የተጋገቡ ብሎኮች በነጠላ ምልክት መጨረስ አለባቸው።
- `OUT` ፓራሜተር ያላቸው `RETURNS SETOF record` ፈንክሽን በ `RETURN NEXT;` ስድስታ ይመልሳል፤ `OUT` ፓራሜተር ያላቸው ስካላር ፈንክሽን በስርዓቱ መጨረሻ ሲደርስ ውጤት ስድስታ ይመልሳል።

## ቅርጫት

`PlSqlHost` ዜሮ-ስሜዝ `!Send` ትሬት ነው፤ ጥሪ-ሠራሹ በአንድ ኮር ውስጥ በስታቲክ ስፓርስ ያሳድራል። ኢንተርፕሪተሩ SQL ጽሑፋትን እና ፓራሜትሮችን ብቻ ወደ ሹጭ ያስተላልፋል፣ በአዝማሚያ ውስጥ የፈንክሽን ጥሪ እና የትፍጥር ለውጥም በሹጭ ይጠናቀቃሉ፣ ስለዚህ ይህ ሥር ከካታሎግ ወይም ከትፍጥር I/O ጋር አይጣራም።

`LoweredRoutine` የኮምፒል ውጤት ወደ `anydb_sql_vm` ሲቀነስ የተረገገ ግቢያ ነጥብ ነው፡ የሮቴን ስምንና የተጋራ ፍቹ-ሜሽን ግቢያ ብሎክን ይቆጥራል፣ `run` በጥሪ-ሠራሽ ኮር ላይ በፖስትግሬስክል አዝማሚያ ስማንቲክስ ይገዛል። የኮምፒል ድርጅት ለመፍጠን ይቀጥላል፣ ጥሪ-ሠራሹ ይህን አንድ ፊርማ ብቻ ይጠቀማል።

`EXCEPTION` የሰቭ-ፖይንት ጥልቀት በ `PlSqlHost::savepoint_depth` ይገልጻል፤ ጥልቀቱ ከሜሮ ሲሆን፣ `TableStore` ኦፕቲሚስቲክ `kv_flush` ያዘግዋል፣ በተጠቅለው ቁልፍ በአካባቢያዊ ላይ እንደማይሳል ክትትል ያደርጋል።

የፈንክሽን ካሽ በ OID ወይም በሙነ ቁጥር ስያሚ ጋር ይቆጥራል፣ LRU ዝርዝርንም በየቀመጥ ሾክ-ሊስት ያሰላል፤ ፍልግት፣ ማቀናበር እና ማስወግዳት ሁሉም `O(1)` ናቸው።
