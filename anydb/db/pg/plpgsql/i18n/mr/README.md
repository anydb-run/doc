# anydb_plpgsql

PostgreSQL 19 चा PL/pgSQL कम्पाइलर, इंटरप्रिटर आणि अपवाद सब-ट्रान्झॅक्शन इंजिन.

हे `CREATE FUNCTION`, `CREATE PROCEDURE` आणि anonymous `DO` ब्लॉक्स indexed IR मध्ये कम्पाइल करते, जी owning `hio` reactor वर चालते; variable slots compile टाइमवर क्रमांकित केल्या जातात आणि runtime वर `Vec<OwnedDatum>` द्वारे index वरून थेट वाचल्या जातात, name lookup नुक्कसा नाही.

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

  // प्रति core एक cache; hit झाल्यास compiled IR थेट पुनर्वापरला जातो.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// खरा executor prepare/execute ला TiKV transactions आणि catalog शी जोडतो.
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

- पॅरामीटर्स आणि returns: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalars, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- कंट्रोल फ्लो: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamic `EXECUTE ... USING`.
- अपवाद: `EXCEPTION` असलेल्या block मध्ये प्रवेश केल्यास implicit savepoint push होतो; catch नंतर, त्या block मध्ये केलेले फक्त writes आणि नवीन pessimistic locks रोलबॅक होतात, local variables जपल्या जातात, transaction वापरण्यायोग्य राहतो (`25P02` मध्ये प्रवेश न करता), आणि `GET STACKED DIAGNOSTICS` populate केले जाते.
- लेहकट नियंत्रण: केवळ टॉप-लेव्हल नॉन-अटॉमिक `CALL procedure()` मध्ये `COMMIT`/`ROLLBACK` परवानगी असते; स्पष्ट लेहकट, साधे फंक्शन, ट्रिगर आणि `EXCEPTION` ब्लॉक `2D000` परतवतात. `FOR rec IN SELECT` कर्सर जो `COMMIT` व्याप्तीत असतो, तो लूप सुरू होताना मॅटेरियलाइज होतो.
- `LANGUAGE sql` इनलाइन विश्लेषण: `InlineEligibility` व्हॉलाटिलिटी, पुनरावृत्त मूल्यमापन, `STRICT` जुळणी, `SECURITY DEFINER`, फंक्शन-स्तर `SET`, आणि पुनरुत्पादक कॉल चक्रे तपासते.

## अर्थशास्त्र

- `DECLARE ... CONSTANT` ला प्रारंभिक मूल्य असणे आवश्यक आहे; कॉन्स्टंटला किंमत देणे संकलन वेळी नाकारले जाते; `NOT NULL` चलाला `NULL` लिहिण्यास `22004` उद्भटते.
- `GET CURRENT DIAGNOSTICS` फक्त `ROW_COUNT` स्वीकारतो; `GET STACKED DIAGNOSTICS` अपवाद फील्ड स्वीकारतो आणि सक्रिय हँडलर नसल्यास `0Z002` उद्भटवतो.
- `AND` / `OR` SQL त्रि-मूल्य तर्कानुसार शॉर्ट-सर्किट करतात, म्हणून `false AND expr` हे `expr` मूल्यांकन करत नाही.
- ब्लॉकमध्ये प्रवेश केल्यावर त्याने घोषित केलेले स्लॉट रीसेट होतात; लूपमधील `DECLARE` ब्लॉक प्रत्येक पुनरावृत्तीवर रिकाम्या चलसह सुरू होतो.
- `END` लेबल त्याच्या ब्लॉक किंवा लूपच्या लेबलशी जुळणे आवश्यक आहे; निलंबित ब्लॉक सेमीकोलनने संपणे आवश्यक आहे.
- `OUT` पॅरामेटर्ससह `RETURNS SETOF record` फंक्शन `RETURN NEXT;` द्वारे ओळी परतवतो; `OUT` पॅरामेटर्ससह स्केलर फंक्शन कार्यरत अंताला पोहोचल्यास आउटपुट ओळ परतवतो.

## डिझाइन

`PlSqlHost` ही शून्य-ओव्हरहेड `!Send` ट्रेट आहे; कॉलर्स एकाच कोअरमध्ये स्टॅटिक डिस्पॅच द्वारे ती पाठवतात. इंटरप्रीटर फक्त SQL मजकूर आणि पॅरामेटर्स होस्टकडे देतो, तसेच अभिव्यक्तींमधील फंक्शन कॉल आणि प्रकार रूपांतरे देखील होस्टद्वारे जातात, त्यामुळे हा थरा केटॅलॉग किंवा प्रकार I/O वर अवलंबून नसतो.

`LoweredRoutine` हा `anydb_sql_vm` मध्ये संकलित आउटपुट लोवर केल्यानंतर स्थिरीकृत प्रवेश बिंदू आहे: तो रूटीन नाव आणि सामायिक विरटुअल मशीनचा प्रवेश ब्लॉक साठवतो, आणि `run` कॉल करणाऱ्या कोअरवर PostgreSQL अभिव्यक्ती अर्थशास्त्रासह चालतो. संकलन प्रतिनिधित्व पुढे विकसित होऊ शकते, परंतु कॉलर्स फक्त या एका सग्नचर वर अवलंबून असतात.

`EXCEPTION` साठी सेव्हपॉइंट खोली `PlSqlHost::savepoint_depth` द्वारे दर्शविली जाते; खोली शून्यापेक्षा जास्त असल्यास, `TableStore` ऑप्टिमिस्टिक `kv_flush` मुलते, जेणेकरून आधीच टिकवलेली की स्थानिकपणे पॉप करणे अशक्य होऊ नये.

फंक्शन कॅश OID किंवा स्रोत-मजकूर हॅशने सूचकांकित होते आणि इंट्र्यूसिव्ह लिंक्ड लिस्टद्वारे LRU यादी सांभाळते; शोध, प्रमोशन आणि निष्क्रियता सर्व `O(1)` आहेत.
