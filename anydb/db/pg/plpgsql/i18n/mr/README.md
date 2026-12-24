# anydb_plpgsql

PostgreSQL 19 मधील PL/pgSQL संकलक, व्याख्याता आणि अपवाद उप-व्यवहार इंजिन.

हे `CREATE FUNCTION`, `CREATE PROCEDURE` आणि गुप्त `DO` ब्लॉक यांना सूचकांकित मध्यवर्ती निरूपणात (IR) संकलित करते; हे IR संबंधित `hio` प्रतिक्रियादात्यावर चालते. चल-स्लॉट संकलनवेळी क्रमांकित केले जातात आणि कार्यान्वयनवेळी `Vec<OwnedDatum>` वरून थेट सूचकांकानुसार वाचले जातात, त्यामुळे नाव-शोधाची गरज भासत नाही.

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

  // प्रत्येक कोअरसाठी एक कॅश; हिट झाल्यास आधीच संकलित IR थेट पुनर्वापरले जाते.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// प्रत्यक्ष कार्यान्वयनकर्ता prepare/execute ला TiKV व्यवहार आणि निर्देशिकेशी जोडतो.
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

## वैशिष्ट्ये

- पॅरामीटर आणि परतावे: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, स्केलर, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- कंट्रोल फ्लो: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamic `EXECUTE ... USING`.
- अपवाद-हाताळणी: `EXCEPTION` असलेल्या ब्लॉकमध्ये प्रवेश केल्यास एक गुप्त सेव्हपॉइंट पुश केले जाते; अपवाद पकडल्यानंतर केवळ त्या ब्लॉकमध्ये केलेली लेखन-कार्ये आणि नवीन निराशावादी लॉक्स रोलबॅक केले जातात. स्थानिक चलांची मूल्ये जतन राहतात, व्यवहार उपलब्ध राहतो (तो `25P02` स्थितीत जात नाही) आणि `GET STACKED DIAGNOSTICS` भरले जाते.
- व्यवहार-नियंत्रण: केवळ शीर्ष-स्तरीय, अणुनास `CALL procedure()` लाच `COMMIT`/`ROLLBACK` करण्याची परवानगी आहे; स्पष्ट व्यवहार, सामान्य फलन, ट्रिगर्स आणि `EXCEPTION` ब्लॉक्स सर्व `2D000` परत करतात. `COMMIT` पार करणाऱ्या `FOR rec IN SELECT` कर्सरचे प्रतिगमन चालू होताना मटेरियलाइज केले जाते.
- `LANGUAGE sql` इनलाइन विश्लेषण: `InlineEligibility` हे परिवर्तनशीलता, पुनरावृत्त मूल्यमापन, `STRICT` संरेखन, `SECURITY DEFINER`, फलन-स्तरीय `SET` आणि पुनरावर्ती कॉल-वृत्त तपासते.

## अर्थशास्त्र

- `DECLARE ... CONSTANT` ला सुरुवातीचे मूल्य असणे आवश्यक आहे; स्थिरांकांना मूल्य देणे संकलनवेळी नाकारले जाते; `NOT NULL` चलावर `NULL` लिहिल्यास `22004` उद्भवते.
- `GET CURRENT DIAGNOSTICS` केवळ `ROW_COUNT` स्वीकारते; `GET STACKED DIAGNOSTICS` अपवाद-क्षेत्रे स्वीकारते आणि सक्रिय हाताळक नसल्यास `0Z002` टाकते.
- `AND` / `OR` हे SQL च्या त्रिमूल्य तर्काप्रमाणे शॉर्ट-सर्किट मूल्यमापन करतात; त्यामुळे `false AND expr` मध्ये `expr` चे मूल्यमापन केले जात नाही.
- ब्लॉकमध्ये प्रवेश केल्यास त्यात घोषित केलेले चल-स्लॉट रीसेट केली जातात; लूपमधील `DECLARE` ब्लॉकची चले प्रत्येक पुनरावृत्तीच्या सुरुवातीला रिक्त असतात.
- `END` टॅग त्या ब्लॉक किंवा लूपच्या टॅगशी जुळणे आवश्यक आहे; नेस्टेड ब्लॉक्सचे उद्यापणे सेमीकॉलनने होणे आवश्यक आहे.
- `OUT` पॅरामीटर असलेले `RETURNS SETOF record` फलन `RETURN NEXT;` द्वारे ओळ परत करते; `OUT` पॅरामीटर असलेले स्केलर फलन कार्यान्वयन शेवटी पोहोचल्यास आउटपुट-ओळ परत करते.

## डिझाइन

`PlSqlHost` हे शून्य-खर्चाचे `!Send` trait आहे; कॉलर एकाच कोअरमध्ये स्थिर डिस्पॅचद्वारे ते हस्तांतरित करते. व्याख्याता केवळ SQL मजकूर आणि पॅरामीटर होस्टकडे पाठवतो; सूत्रांमधील फलन-कॉल्स आणि प्रकार-रूपांतरणेही होस्टद्वारे पूर्ण केली जातात. त्यामुळे ही पातळी निर्देशिका किंवा प्रकार I/O वर अवलंबून राहत नाही.

`LoweredRoutine` हे संकलित आउटपुट `anydb_sql_vm` मध्ये रिड्यूस केल्यानंतरचे स्थिर एंट्रीपॉइंट आहे: ते रूटीनचे नाव आणि सामायिक व्हर्च्युअल मशीनचा एंट्री ब्लॉक साठवते; `run` कॉलर कोअरवर PostgreSQL सूत्र-अर्थविज्ञानानुसार चालवले जाते। संकलित निरूपण पुढे विकसित होऊ शकते, मात्र कॉलर केवळ या एका सिग्नेचरवर अवलंबून राहतो।

`EXCEPTION` चा सेव्हपॉइंट-खोली `PlSqlHost::savepoint_depth` द्वारे उपलब्ध केली जाते; खोली शून्यापेक्षा जास्त असल्यास `TableStore` आशावादी `kv_flush` पुढे ढकलते, जेणेकरून आधीच स्थिर केलेल्या कीज स्थानिकरीत्या पॉप करता येण्यास अडथळा येणार नाही.

फलन-कॅश OID किंवा स्रोत-मजकूर हॅशद्वारे सूचकांकित केली जाते आणि इनव्हेसिव्ह लिंक्ड लिस्टद्वारे LRU यादी राखली जाते; शोध, प्रमोशन आणि बाहेर काढणे ही सर्व क्रिया `O(1)` वेळेत होतात.
