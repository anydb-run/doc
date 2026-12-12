# anydb_plpgsql

កម្មវិធីបកប្រែ PL/pgSQL របស់ PostgreSQL 19 កម្មវិធីបកស្រាយ និងម៉ាស៊ីនប្រព័ន្ធឡូបរងសម្រាប់កំហុស។

វាបកប្រែ `CREATE FUNCTION`、`CREATE PROCEDURE` និងប្លុក `DO` ដែលមិនមានឈ្មោះ ទៅជា IR ដែលមានសន្ទស្សន៍ ហើយដំណើរការវាលើហ្វូង `hio` ដែលវាស្ថិតក្នុងនោះ; រន្ធចង្វាក់ត្រូវបានដាក់លេខកំណត់នៅពេលបកប្រែ ហើយនៅពេលដំណើរការ វាត្រូវបានអានដោយផ្ទាល់តាមសន្ទស្សន៍របស់ `Vec<OwnedDatum>` ដោយមិនចាំបាច់ស្វែងរកឈ្មោះ។

## ការប្រើប្រាស់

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

  // មានកាស្សេមួយសម្រាប់គ្រប់គ្រាប់ស្មាត; បន្ទាប់ពីត្រូវគ្នា នឹងប្រើ IR ដែលបានបកប្រែរួចជាស្រេចដោយផ្ទាល់។
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ឧបករណ៍ដំណើរការពិតប្រាកដតភ្ជាប់ prepare/execute ទៅនឹងប្រព័ន្ធត្រាសាក់ស៊ីជីវិត និងឌីរ៉ិចទូរីរបស់ TiKV។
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

## សមត្ថភាព

- ប៉ារ៉ាម៉ែត្រ និងតម្លៃត្រឡប់៖ `IN`、`OUT`、`INOUT`、`VARIADIC`、`DEFAULT` ស្កាលែរ、`RETURNS TABLE`、`RETURNS SETOF`、`RETURN NEXT`、`RETURN QUERY`។
- លំហូរគ្រប់គ្រង៖ `DECLARE ... BEGIN ... END`、`IF/ELSIF/ELSE`、`CASE`、`LOOP`、`WHILE`、`FOR i IN ...`、`FOR rec IN SELECT ...`、`EXIT`/`CONTINUE`、`RAISE`、`EXECUTE ... USING` បែបឌីណាមិក។
- កំហុស៖ នៅពេលចូលក្នុងប្លុកដែលមាន `EXCEPTION` វានឹងដាក់ចំណុចរក្សាទុកដោយស្របតាមលំនាំ; បន្ទាប់ពីចាប់យកកំហុស វានឹងត្រឹមតែបកក្រោយការសរសេរ និងការចាប់អាជ្ញាបណ្ណបែបព្យាករណ៍ថ្មីក្នុងប្លុកនេះប៉ុណ្ណោះ ខណៈដែលប៉ារ៉ាម៉ែត្រមូលដ្ឋាននៅតែរក្សាទុក ហើយប្រព័ន្ធត្រាសាក់ស៊ីជីវិតអាចបន្តប្រើបាន (មិនចូល `25P02`) ព្រមទាំងបំពេញ `GET STACKED DIAGNOSTICS`។
- ការគ្រប់គ្រងប្រព័ន្ធត្រាសាក់ស៊ីជីវិត៖ មានតែ `CALL procedure()` កម្រិតកំពូលដែលមិនមែនជាអាតូមិកប៉ុណ្ណោះដែលអនុញ្ញាត `COMMIT`/`ROLLBACK`; ក្នុងប្រព័ន្ធត្រាសាក់ស៊ីជីវិតដែលបានបើកជាស្រាប់ អនុគមន៍ធម្មតា ត្រីហ្គឺ និងក្នុងប្លុក `EXCEPTION` នឹងត្រឡប់ `2D000`។ កាតាឡុក `FOR rec IN SELECT` ដែលឆ្លងកាត់ `COMMIT` ត្រូវបានបង្កើតជារូបវត្ថុរួចរាល់នៅពេលចូលក្នុងវដ្ត។
- ការវិភាគបញ្ចូលផ្ទាល់របស់ `LANGUAGE sql`៖ `InlineEligibility` ពិនិត្យមើលភាពប្រែប្រួល ការគណនាដដែលៗ ការតម្រូវ `STRICT` `SECURITY DEFINER` ការកំណត់កម្រិតអនុគមន៍ `SET` និងវដ្តការហៅឡើងវិញ។

## សេម៉ង់ទិក

- `DECLARE ... CONSTANT` ត្រូវតែមានតម្លៃដំបូង; ការផ្តល់តម្លៃឱ្យថេរត្រូវបានបដិសេធនៅពេលបកប្រែ; ការសរសេរ `NULL` ទៅកាន់ប៉ារ៉ាម៉ែត្រ `NOT NULL` នឹងរាយកំហុស `22004`។
- `GET CURRENT DIAGNOSTICS` អាចទទួលបានតែ `ROW_COUNT` ប៉ុណ្ណោះ; `GET STACKED DIAGNOSTICS` អាចទទួលបានវាលកំហុស ហើយនៅពេលគ្មានអ្នកដោះស្រាយកំហុសដែលកំពុងដំណើរការ នឹងរាយកំហុស `0Z002`។
- `AND` / `OR` ប្រើការឈប់ឆាប់តាមតក្កវិជ្ជាតម្លៃបីរបស់ SQL ដូច្នេះ `false AND expr` នឹងមិនគណនា `expr` ទេ។
- នៅពេលចូលក្នុងប្លុក រន្ធចង្វាក់ដែលបានប្រកាសក្នុងប្លុកនោះត្រូវបានកំណត់ឡើងវិញ; ប្លុក `DECLARE` ដែលស្ថិតក្នុងវដ្តនឹងចាប់ផ្តើមពីប៉ារ៉ាម៉ែត្រទទេនៅគ្រប់វដ្ត។
- ស្លាក `END` ត្រូវតែត្រូវគ្នានឹងស្លាកប្លុក ឬស្លាកវដ្ត; ប្លុកដែលបញ្ចូលគ្នាត្រូវបញ្ចប់ដោយចំណុចក្បៀស។
- អនុគមន៍ `RETURNS SETOF record` ដែលមានប៉ារ៉ាម៉ែត្រ `OUT` ប្រើ `RETURN NEXT;` ដើម្បីត្រឡប់តាខ្សែ; អនុគមន៍ស្កាលែរដែលមានប៉ារ៉ាម៉ែត្រ `OUT` នឹងត្រឡប់តាខ្សែបញ្ចេញនៅពេលដំណើរការដល់ចុង។

## ការរចនា

`PlSqlHost` គឺជា trait `!Send` ដែលមិនបង្កចំណាយ ហើយភាគីហៅបញ្ជូនវាតាមរយៈការចែកចាយថេរក្នុងគ្រាប់ស្មាតតែមួយ។ កម្មវិធីបកស្រាយផ្ញើតែអត្ថបទ SQL និងប៉ារ៉ាម៉ែត្រទៅឱ្យម៉ាស៊ីនមេប៉ុណ្ណោះ; ការហៅអនុគមន៍ និងការបម្លែងប្រភេទក្នុងកន្សោយក៏ដំណើរការតាមរយៈម៉ាស៊ីនមេដែរ ដូច្នេះទីនេះមិនពឹងផ្អែកលើឌីរ៉ិចទូរី និង I/O ប្រភេទទេ។

`LoweredRoutine` គឺជាចំណុចចូលដែលត្រូវបានបង្រួមពីលទ្ធផលបកប្រែទៅជា `anydb_sql_vm`៖ វារក្សាទុកឈ្មោះរូបីន និងប្លុកចូលរបស់ម៉ាស៊ីននិម្មិតរួម; `run` ដំណើរការវាលើគ្រាប់ស្មាតដែលហៅ តាមសេម៉ង់ទិកកន្សោយរបស់ PostgreSQL។ ការតំណាងបកប្រែអាចបន្តវិវត្តបាន ខណៈដែលភាគីហៅពឹងផ្អែកតែលើការចុះហត្ថលេខានេះតែប៉ុណ្ណោះ។

ជម្រៅនៃចំណុចរក្សាទុករបស់ `EXCEPTION` ត្រូវបានបង្ហាញតាមរយៈ `PlSqlHost::savepoint_depth`; នៅពេលជម្រៅធំជាងសូន្យ `TableStore` នឹងពន្យារ `kv_flush` បែបព្យាករណ៍ ដើម្បីជៀសវាងមិនឱ្យគន្លឹះដែលបានសរសេរទៅថាសរួចហើយមិនអាចដកចេញតាមមូលដ្ឋានបាន។

កាស្សេអនុគមន៍ត្រូវបានដាក់សន្ទស្សន៍តាម OID ឬហាសរបស់អត្ថបទប្រភព ហើយប្រើបញ្ជីតភ្ជាប់បែបវាយប្រហារដើម្បីរក្សា LRU; ការស្វែងរក ការលើកឡើង និងការដកចេញសុទ្ធតែមានល្បឿន `O(1)`។
