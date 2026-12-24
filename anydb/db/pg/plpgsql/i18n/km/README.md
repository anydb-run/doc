# anydb_plpgsql

កម្មវិធីកុំព្យូទ័រ និងមេកានិចបកស្រាយ PL/pgSQL សម្រាប់ PostgreSQL 19 ក៏ដូចជាមេកានិចលក់កម្រិតបន្តិចសម្រាប់ការកំហុស។

វាបកស្រាយ `CREATE FUNCTION`、`CREATE PROCEDURE` និងប្លុក `DO` ដែលមិនមានឈ្មោះ ទៅជាតំណាងកណ្ដាលដែលមានសន្ទស្សន៍ (IR) ហើយ IR នេះដំណើរការនៅលើរ៉ិយ៉ាក់ `hio` ដែលវាស្ថិតក្រោម។ ទីតាំងបម្រុងបម្រើរបស់អថេរត្រូវបានកំណត់លេខនៅពេលបកស្រាយ ហើយនៅពេលដំណើរការ វាត្រូវបានអានដោយផ្ទាល់តាមសន្ទស្សន៍តាមរយៈ `Vec<OwnedDatum>` ដោយមិនចាំបាច់ស្វែងរកតាមឈ្មោះ។

## របៀបប្រើ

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

  // មានកាស្សេមួយសម្រាប់គ្រីបនីយកម្មនីមួយៗ។ នៅពេលដែលរកឃើញ វានឹងប្រើ IR ដែលបានបកស្រាយរួចជាស្រេចដោយផ្ទាល់។
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ឧបករណ៍ប្រតិបត្តិពិតប្រាកដនឹងភ្ជាប់ prepare/execute ទៅនឹងប្រព័ន្ធដែក់ និងឌីរ៉ិចទូរីរបស់ TiKV។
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

## លក្ខណៈពិសេស

- ប៉ារ៉ាម៉ែត្រ និងតម្លៃត្រឡប់៖ `IN`、`OUT`、`INOUT`、`VARIADIC`、`DEFAULT`、ស្កាលែរ、`RETURNS TABLE`、`RETURNS SETOF`、`RETURN NEXT`、`RETURN QUERY`។
- ការគ្រប់គ្រងលំហូរ៖ `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, សកម្ម `EXECUTE ... USING`។
- ការគ្រប់គ្រងកំហុស៖ នៅពេលចូលទៅក្នុងប្លុកដែលមាន `EXCEPTION` ចំណុចរក្សាទុកដោយស្វ័យប្រវត្តិមួយត្រូវបានបញ្ជូនទៅ។ បន្ទាប់ពីចាប់យក មានតែប្រតិបត្តិករសរសេរ និងការចាក់សោបែបព្យាករណ៍ថ្មីដែលបានអនុវត្តនៅក្នុងប្លុកនោះប៉ុណ្ណោះដែលត្រូវបានដកថយ ខណៈដែលអថេរមូលដ្ឋានត្រូវបានរក្សាទុក ប្រព័ន្ធដែក់នៅតែអាចប្រើបាន (មិនចូលទៅក្នុងស្ថានភាព `25P02` ទេ) ព្រមទាំងបំពេញ `GET STACKED DIAGNOSTICS`។
- ការគ្រប់គ្រងប្រព័ន្ធដែក់៖ មានតែ `CALL procedure()` កម្រិតកំពូលដែលមិនមែនជាប្រតិបត្តិករអាតូមិកប៉ុណ្ណោះដែលអាចប្រើ `COMMIT`/`ROLLBACK` បាន។ ប្រព័ន្ធដែក់ដែលបានកំណត់យ៉ាងច្បាស់ អនុគមន៍ធម្មតា ត្រីហ្គឺ និងប្លុក `EXCEPTION` សុទ្ធតែត្រឡប់ `2D000`។ កាឌូ `FOR rec IN SELECT` ដែលឆ្លងកាត់ `COMMIT` ត្រូវបានបង្កើតជាវត្ថុនៅពេលចាប់ផ្ដើមវដ្ត។
- ការវិភាគបញ្ចូលផ្ទាល់របស់ `LANGUAGE sql`៖ `InlineEligibility` ពិនិត្យមើលភាពប្រែប្រួល ការគណនាដដែលៗ ការតម្រឹម `STRICT` ការកំណត់ `SECURITY DEFINER` ការកំណត់កម្រិតអនុគមន៍ `SET` និងរង្វង់ការហៅដោយខ្លួនឯង។

## ភាពមានន័យ

- `DECLARE ... CONSTANT` ត្រូវតែមានតម្លៃចាប់ផ្ដើម ការផ្ដល់តម្លៃឱ្យថេរត្រូវបានបដិសេធនៅពេលបកស្រាយ ហើយការសរសេរ `NULL` ទៅកាន់អថេរ `NOT NULL` នឹងបង្កឱ្យមានកំហុស `22004`។
- `GET CURRENT DIAGNOSTICS` អាចទទួលបានតែ `ROW_COUNT` ប៉ុណ្ណោះ ខណៈដែល `GET STACKED DIAGNOSTICS` អាចទទួលបានវាលកំហុស ហើយបញ្ចេញ `0Z002` នៅពេលគ្មានអ្នកដំណើរការដែលកំពុងសកម្ម។
- `AND` / `OR` អនុវត្តការគណនាបញ្ចប់ឆាប់តាមតក្កវិជ្ជាតម្លៃបីរបស់ SQL ដូច្នេះ `false AND expr` មិនគណនា `expr` ទេ។
- នៅពេលចូលទៅក្នុងប្លុក ទីតាំងបម្រុងបម្រើរបស់អថេរដែលបានប្រកាសនៅក្នុងប្លុកនោះត្រូវបានកំណត់ឡើងវិញ ប្លុក `DECLARE` ដែលស្ថិតនៅក្នុងវដ្តមានអថេរទទេនៅពេលចាប់ផ្ដើមវដ្តនីមួយៗ។
- ស្លាក `END` ត្រូវតែត្រូវគ្នានឹងស្លាករបស់ប្លុក ឬវដ្តដែលវាស្ថិតនៅ ហើយប្លុកដែលបញ្ចូលគ្នាត្រូវបញ្ចប់ដោយចំណុចក្បៀស។
- អនុគមន៍ `RETURNS SETOF record` ដែលមានប៉ារ៉ាម៉ែត្រ `OUT` ត្រឡប់តាមរយៈ `RETURN NEXT;` ខណៈដែលអនុគមន៍ស្កាលែរដែលមានប៉ារ៉ាម៉ែត្រ `OUT` ត្រឡប់តាមរយៈបន្ទាត់ទិន្នន័យបញ្ចេញនៅពេលការអនុវត្តទៅដល់ចុង។

## ការរចនា

`PlSqlHost` គឺជា trait `!Send` ដែលមិនបង្កចំណាយទេ ហើយភាគីហៅប្រើការចែកចាយថេរនៅក្នុងគ្រីបនីយកម្មតែមួយដើម្បីបញ្ជូនវា។ កម្មវិធីបកស្រាយបញ្ជូនតែអត្ថបទ SQL និងប៉ារ៉ាម៉ែត្រទៅកាន់ម៉ាស៊ីនមេប៉ុណ្ណោះ ខណៈដែលការហៅអនុគមន៍ និងការបម្លែងប្រភេទនៅក្នុងកន្សោយក៏ត្រូវបានអនុវត្តតាមរយៈម៉ាស៊ីនមេផងដែរ ដូច្នេះស្រទាប់នេះមិនពឹងផ្អែកលើឌីរ៉ិចទូរី ឬ I/O ប្រភេទទេ។

`LoweredRoutine` គឺជាចំណុចចូលដែលត្រូវបានផ្ដាច់រឹង បន្ទាប់ពីលទ្ធផលបកស្រាយត្រូវបានបន្ថយទៅជា `anydb_sql_vm`៖ វាផ្ទុកឈ្មោះរូបីន និងប្លុកចូលរបស់ម៉ាស៊ីននិម្មិតរួម ហើយ `run` អនុវត្តវាតាមតក្កវិជ្ជាកន្សោយរបស់ PostgreSQL នៅលើគ្រីបនីយកម្មដែលត្រូវបានហៅ។ តំណាងបកស្រាយអាចបន្តវិវត្តបាន ខណៈដែលភាគីហៅពឹងផ្អែកតែលើការប្រកាសតែមួយនេះប៉ុណ្ណោះ។

ជម្រៅនៃចំណុចរក្សាទុករបស់ `EXCEPTION` ត្រូវបានបង្ហាញតាមរយៈ `PlSqlHost::savepoint_depth`។ នៅពេលជម្រៅធំជាងសូន្យ `TableStore` ពន្យារពេល `kv_flush` បែបព្យាករណ៍ ដើម្បីជៀសវាងមិនឱ្យគន្លឹះដែលបានរក្សាទុកជាអចិន្ត្រៃយ៍មិនអាចត្រូវបានដកចេញនៅក្នុងម៉ាស៊ីនមេ។

កាស្សអនុគមន៍ត្រូវបានដាក់សន្ទស្សន៍តាម OID ឬហាសរបស់អត្ថបទប្រភព ហើយរក្សាបញ្ជី LRU តាមរយៈបញ្ជីតភ្ជាប់បែបវាយបញ្ចូល។ ការស្វែងរក ការលើកឡើង និងការដកចេញសុទ្ធតែមានល្បឿន `O(1)`។
