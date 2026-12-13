# anydb_plpgsql

የ PostgreSQL 19 PL/pgSQL ኮምፓይለር፣ ተተርጓሚ እና የስህተት ንዑስ-ትራንዘክሽን ኢንጂን።

ይህ `CREATE FUNCTION`፣ `CREATE PROCEDURE` እና ስም የሌላቸውን `DO` ብሎኮች ወደ ቁጥር ያለው IR ይቀይራል፣ በመሰረታዊው `hio` ሪአክተር ላይም ያስፈጻል፤ የቫሪያብል ስሎቶች በኮምፓይል ጊዜ ቁጥር ይሰጣቸዋል፣ በሩንታይም ደግሞ ስም በማግኘት ሳይሆን በቀጥታ በ `Vec<OwnedDatum>` ኢንዴክስ ይነበባሉ።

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

  // ለእያንዳንዱ ኮር አንድ ካሽ፤ ሲገኝ የተኮምፓይለው IR በቀጥታ ዳግም ይጠቀማል።
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// እውነተኛው አፈጻጸሚ prepare/executeን ወደ TiKV ትራንዘክሽን እና ዳይሬክቶሪ ያገናኛል።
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

- መለኪያዎች እና መመለሻ፦ `IN`፣ `OUT`፣ `INOUT`፣ `VARIADIC`፣ `DEFAULT`፣ ስኬላር፣ `RETURNS TABLE`፣ `RETURNS SETOF`፣ `RETURN NEXT`፣ `RETURN QUERY`።
- የቁጥጥር ፍሰት፦ `DECLARE ... BEGIN ... END`፣ `IF/ELSIF/ELSE`፣ `CASE`፣ `LOOP`፣ `WHILE`፣ `FOR i IN ...`፣ `FOR rec IN SELECT ...`፣ `EXIT`/`CONTINUE`፣ `RAISE`፣ ዳይናሚክ `EXECUTE ... USING`።
- ስህተት፦ `EXCEPTION` ያለውን ብሎክ ሲገባ ስውር የማስቀመጫ ነጥብ ይጫናል፤ ከተያዘ በኋላ የዚህ ብሎክ ብቻ ግብይቶችን እና አዳዲስ ፔሲሚስቲክ ሎኮችን ይመልሳል፣ የአካባቢ ቫሪያብሎች ይቆያሉ፣ ትራንዘክሽን መጠበቅ ይቻላል (`25P02` ላይ አይገባም)፣ `GET STACKED DIAGNOSTICS`ንም ይሙላል።
- የትራንዘክሽን ቁጥጥር፦ በከፍተኛ ደረጃ ያለው አቶሚክ ያልሆነ `CALL procedure()` ብቻ `COMMIT`/`ROLLBACK`ን ይፈቅዳል፤ ግልጽ ትራንዘክሽኖች፣ መደበኛ ፈንክሽኖች፣ ትሪገሮች እና `EXCEPTION` ብሎኮች ውስጥ `2D000` ይመልሳሉ። `COMMIT`ን የሚያቋርጥ `FOR rec IN SELECT` ኩርሰር ወደ ምህዋሩ ሲገባ ይገነባል።
- `LANGUAGE sql` የውስጥ ትንተና፦ `InlineEligibility` የለውጥነትን፣ ደጋግሞ ስሌትን፣ `STRICT` ማጣጣሚያን፣ `SECURITY DEFINER`ን፣ በፈንክሽን ደረጃ ያለውን `SET` እና የደጋጋሚ ጥሪ ዑደትን ይመረምራል።

## ምንጭ

- `DECLARE ... CONSTANT` የመጀመሪያ እሴት መኖር አለበት፤ ለቋሚ ዋጋ የሚደረግ ማዕደን በኮምፓይል ጊዜ ይጸወዋል፤ ወደ `NOT NULL` ቫሪያብል `NULL` መጻፍ `22004`ን ይገልጻል።
- `GET CURRENT DIAGNOSTICS` `ROW_COUNT`ን ብቻ ይቀበላል፤ `GET STACKED DIAGNOSTICS` የስህተት መስኮችን ይቀበላል፣ እንዲሁም የሚሠራ ማስተናገድ ሳይኖር `0Z002` ይገልጻል።
- `AND` / `OR` በSQL ሦስት-እሴት ሎጂክ ማጭበርበር ይፈጽማሉ፤ ስለዚህ `false AND expr` ሲሆን `expr`ን አይሰላም።
- ብሎክ ሲገባ በዚያ ብሎክ የተገለጹትን ስሎቶች ይጠራቀማል፤ በምህዋር ውስጥ ያለው `DECLARE` ብሎክ በእያንዳንዱ ምህዋር ከባዶ ቫሪያብሎች ይጀምራል።
- `END` መለያው ከብሎኩ ወይም ከምህዋሩ መለያ ጋር መስማማት አለበት፤ የተወላለፉ ብሎኮችም በነጥብ-ኮማ መጨረስ አለባቸው።
- `OUT` መለኪያ ያለው `RETURNS SETOF record` ፈንክሽን `RETURN NEXT;` በመጠቀም ረዳት ይመልሳል፤ `OUT` መለኪያ ያለው ስኬላር ፈንክሽን ደግሞ ስርአቱ ሲያልቅ የውጤትን ረዳት ይመልሳል።

## ንድፍ

`PlSqlHost` ዜሮ-ወጪ `!Send` ትሬት ነው፤ ጥሪው በአንድ ኮር ውስጥ በስታቲክ ዲስፓች ይላካል። ተተርጓሚው SQL ጽሑፍን እና መለኪያዎችን ብቻ ለአስተናጋጁ ይሰጣል፤ በመግለጫዎች ውስጥ ያሉ የፈንክሽን ጥሪዎች እና የዓይነት ሽግግሮችም በአስተናጋጁ ይሠራሉ፤ ስለዚህ እዚህ ዳይሬክቶሪ ወይም የዓይነት I/O ላይ አይመረኮዝም።

`LoweredRoutine` የኮምፓይል ውጤት ወደ `anydb_sql_vm` የተቀነሰ ቀዝቃዝ መግቢያ ነው፤ የፈንክሽኑን ስም እና የጋራ ምናባዊ ማሽን መግቢያ ብሎክ ይቀምጣል፣ `run` ደግሞ በPostgreSQL የመግለጫ ምንጭ ላይ በጥሪው ኮር ይስራል። የኮምፓይል ውክልናው ወደፊት ሊራዘም ይችላል፤ ጥሪው ግን በዚህ ምልክት ብቻ ይመረኮዛል።

`EXCEPTION` የማስቀመጫ ነጥብ ጥልቀት በ `PlSqlHost::savepoint_depth` ይገለጻል፤ `TableStore` ጥልቀቱ ከዜሮ በላይ ሲሆን ኦፕቲሚስቲክ `kv_flush`ን ይጠብቃል፤ ድስት ላይ የተጻፉ ቁልፎች በአካባቢው ሊወገዱ እንዳይችሉ ይከላከላል።

የፈንክሽን ካሹ በOID ወይም በምንጭ ጽሑፍ ሃሽ ይከፋፈላል፤ LRUን ለማስተዳደር የሚገባበትን የተጠማዘዘ ዝርዝር ይጠቀማል፤ ማግኘት፣ ማሳደግ እና ማስወገድ ሁሉም `O(1)` ናቸው።
