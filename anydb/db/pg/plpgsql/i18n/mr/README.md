# anydb_plpgsql

PostgreSQL 19 मधील PL/pgSQL संकलक, व्याख्याता आणि अपवादी उप-व्यवहार इंजिन.

ते `CREATE FUNCTION`, `CREATE PROCEDURE` आणि गुप्त `DO` ब्लॉक यांना निर्देशांकित IR मध्ये संकलित करून त्यांच्या संबंधित `hio` रिअॅक्टरवर चालवते; चल-खाण्यांना संकलन-काळात क्रमांक दिला जातो आणि चालन-काळात थेट `Vec<OwnedDatum>` च्या निर्देशांकाद्वारे वाचले जातात, नाव-शोधणी केली जात नाही.

## वापर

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

  // प्रत्येक कोरसाठी एक कॅश; हिट झाल्यास संकलित IR थेट पुनर्वापरले जाते.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// वास्तविक अंमलबजावणीकर्ता prepare/execute ला TiKV व्यवहार आणि निर्देशिकेशी जोडतो.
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

## क्षमता

- पॅरामीटर आणि परतावे: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, स्केलर, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- नियंत्रण-प्रवाह: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, आणि गतिशील `EXECUTE ... USING`.
- अपवाद: `EXCEPTION` असलेल्या ब्लॉकमध्ये प्रवेश करताना एक गुप्त सेव्हपॉइंट पुश केला जातो; पकडल्यानंतर केवळ त्या ब्लॉकमधील लिखाणे आणि नवीन निराशावादी लॉक रोलबॅक होतात, स्थानिक चले जतन राहतात आणि व्यवहार पुन्हा वापरण्यायोग्य होतो (`25P02` मध्ये जात नाही), तसेच `GET STACKED DIAGNOSTICS` भरले जाते.
- व्यवहार-नियंत्रण: केवळ शीर्ष-स्तरीय, अणु-असलेल्या नसलेल्या `CALL procedure()` मध्येच `COMMIT`/`ROLLBACK` परवानगी आहे; स्पष्ट व्यवहार, सामान्य फंक्शन, ट्रिगर आणि `EXCEPTION` ब्लॉकमध्ये परत येताना `2D000` मिळते. `COMMIT` पार करणाऱ्या `FOR rec IN SELECT` कर्सरचे लूपमध्ये प्रवेश करतानाच भौतिकीकरण झालेले असते.
- `LANGUAGE sql` इनलाइन विश्लेषण: `InlineEligibility` स्थिरता, पुनरावृत्त मूल्यांकन, `STRICT` संरेखन, `SECURITY DEFINER`, फंक्शन-स्तरीय `SET` आणि पुनरावर्ती कॉल-चक्र तपासते.

## अर्थविज्ञान

- `DECLARE ... CONSTANT` ला सुरुवातीचे मूल्य देणे अनिवार्य आहे; स्थिरांकावर मूल्य-निर्धारण संकलन-काळातच नाकारले जाते; `NOT NULL` चलावर `NULL` लिहिल्यास `22004` त्रुटी मिळते.
- `GET CURRENT DIAGNOSTICS` केवळ `ROW_COUNT` स्वीकारते; `GET STACKED DIAGNOSTICS` अपवाद-क्षेत्रे स्वीकारते आणि सक्रिय प्रक्रियाकारक नसल्यास `0Z002` त्रुटी देते.
- `AND` / `OR` हे SQL च्या त्रिमूल्य तर्कानुसार शॉर्ट-सर्किट होतात; त्यामुळे `false AND expr` मध्ये `expr` चे मूल्यांकन होत नाही.
- ब्लॉकमध्ये प्रवेश करताना त्या ब्लॉकमध्ये घोषित केलेली खाणी रीसेट केली जातात; लूपमधील `DECLARE` ब्लॉक प्रत्येक पुनरावृत्तीत रिक्त चलांपासून सुरू होतो.
- `END` टॅग ब्लॉक किंवा लूपच्या टॅगशी जुळणे आवश्यक आहे आणि नेस्ट केलेल्या ब्लॉकचा शेवट सेमिकॉलनने होणे आवश्यक आहे.
- `OUT` पॅरामीटर असलेले `RETURNS SETOF record` फंक्शन `RETURN NEXT;` वापरून रांग परत करते; `OUT` पॅरामीटर असलेले स्केलर फंक्शन अंमलबजावणीच्या शेवटी आउटपुट रांग परत करते.

## रचना

`PlSqlHost` हे शून्य-खर्चाचे `!Send` trait आहे; कॉलर एकाच कोरमध्ये स्थैतिक वितरणाद्वारे ते पाठवतो. व्याख्याता केवळ SQL मजकूर आणि पॅरामीटर होस्टला देतो; अभिव्यक्तींमधील फंक्शन-कॉल आणि प्रकार-रूपांतरणेही होस्टद्वारेच होतात, त्यामुळे येथे निर्देशिका किंवा प्रकार-I/O वर अवलंबित्व नसते.

`LoweredRoutine` हे `anydb_sql_vm` मध्ये संकलित उत्पादनाचे स्थिर प्रवेशबिंदू आहे: ते रूटीनचे नाव आणि सामायिक व्हर्च्युअल मशीनचे प्रवेश-ब्लॉक जतन करते; `run` PostgreSQL अभिव्यक्ती-अर्थविज्ञानानुसार कॉलिंग कोरवर चालवतो. संकलित प्रतिनिधित्व पुढे विकसित होऊ शकते, तरी कॉलर केवळ याच स्वाक्षरीवर अवलंबून राहतो.

`EXCEPTION` च्या सेव्हपॉइंटची खोली `PlSqlHost::savepoint_depth` द्वारे उपलब्ध करून दिली जाते; खोली शून्यापेक्षा जास्त असल्यास `TableStore` आशावादी `kv_flush` लांबणीवर टाकते, जेणेकरून डिस्कवर लिहिलेले की स्थानिकरीत्या पॉप करता येणार नाही अशी स्थिती टाळली जाते.

फंक्शन कॅश OID किंवा स्रोत-मजकूर हॅशद्वारे निर्देशांकित होते आणि LRU राखण्यासाठी इन्सर्टिव्ह लिंक्ड लिस्ट वापरली जाते; शोध, प्राधान्य-उंचावणी आणि हटवणी ही सर्व `O(1)` असतात.
