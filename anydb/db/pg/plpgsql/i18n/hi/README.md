# anydb_plpgsql

PostgreSQL 19 का PL/pgSQL कंपाइलर, इंटरप्रेटर, और एक्ससेप्शन सब-ट्रांज़ैक्शन इंजन।

यह `CREATE FUNCTION`, `CREATE PROCEDURE`, और अनाम `DO` ब्लॉक इंडेक्स्ड IR में कम्पाइल करता है, जो स्वामी `hio` रिएक्टर पर चलता है; वेरिएबल स्लॉट कंपाइल टाइम पर नंबर किए जाते हैं और रनटाइम पर `Vec<OwnedDatum>` के ज़रिए सीधे इंडेक्स से पढ़े जाते हैं, बिना नाम खोजने के।

## उपयोग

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

  // प्रत्येक कोर के लिए एक कैश; हिट होने पर, कम्पाइल्ड IR सीधे पुनः प्रयोग किया जाता है।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// वास्तविक एग्ज़ीक्यूटर prepare/execute को TiKV ट्रांज़ैक्शन और कैटलॉग से जोड़ता है।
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

## क्षमताएँ

- पैरामीटर और रिटर्न: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, स्केलर, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`।
- कंट्रोल फ़्लो: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, डायनामिक `EXECUTE ... USING`।
- एक्ससेप्शन: `EXCEPTION` के साथ ब्लॉक में प्रवेश करने पर एक इम्प्लिसिट सेवपॉइंट पुश होता है; कैच के बाद, केवल उसी ब्लॉक में किए गए राइट्स और नए पेसिमिस्टिक लॉक्स रोल बैक किए जाते हैं, लोकल वेरिएबल सुरक्षित रहते हैं, ट्रांज़ैक्शन उपयुक्त रहता है (`25P02` में प्रवेश किए बिना), और `GET STACKED DIAGNOSTICS` भरा जाता है।
- लेन-देन नियंत्रण: केवल शीर्ष-स्तर की गैर-अणु `CALL procedure()` में `COMMIT`/`ROLLBACK` की अनुमति होती है; स्पष्ट लेन-देन, साधारण फ़ंक्शन, ट्रिगर, और `EXCEPTION` ब्लॉक `2D000` लौटाते हैं। `COMMIT` को पार करने वाली `FOR rec IN SELECT` कर्सर लूप की शुरुआत पर मटेरियलाइज़ की जाती है।
- `LANGUAGE sql` इनलाइन विश्लेषण: `InlineEligibility` वोलैटिलिटी, पुनरावृत्त मूल्यांकन, `STRICT` संरेखण, `SECURITY DEFINER`, फ़ंक्शन-स्तरीय `SET`, और पुनरावर्ती कॉल चक्र की जाँच करता है।

## सार्थकता

- `DECLARE ... CONSTANT` का एक प्रारंभिक मान होना अनिवार्य है; स्थिरांक के लिए असाइनमेंट संकलन-समय पर अस्वीकृत किया जाता है; `NOT NULL` चर में `NULL` लिखने पर `22004` उत्पन्न होता है।
- `GET CURRENT DIAGNOSTICS` केवल `ROW_COUNT` स्वीकार करता है; `GET STACKED DIAGNOSTICS` अपवाद क्षेत्र स्वीकार करता है और जब कोई सक्रिय हैंडलर न हो तो `0Z002` उत्पन्न करता है।
- `AND` / `OR` SQL त्रै-मानक तर्क के अनुसार शॉर्ट-सर्किट करते हैं, इसलिए `false AND expr` में `expr` का मूल्यांकन नहीं होता।
- ब्लॉक में प्रवेश करने पर उसमें घोषित स्लॉट रीसेट हो जाते हैं; लूप के अंदर `DECLARE` ब्लॉक हर पुनरावृत्ति पर खाली चरों के साथ शुरू होता है।
- `END` लेबल को अपने ब्लॉक या लूप के लेबल से मेल करना होगा; नेस्टेड ब्लॉक की अंत में सेमीकोलन से समापन होना अनिवार्य है।
- `OUT` पैरामीटरों वाला `RETURNS SETOF record` फ़ंक्शन `RETURN NEXT;` के जरिए पंक्तियाँ लौटाता है; `OUT` पैरामीटरों वाला स्केलर फ़ंक्शन तब आउटपुट पंक्ति लौटाता है जब निष्पादन अंत तक पहुँचता है।

## डिज़ाइन

`PlSqlHost` एक शून्य-ओवरहेड `!Send` ट्रेट है; कॉलर्स इसे एक ही कोर के भीतर स्टैटिक डिस्पैच के माध्यम से पार करते हैं। इंटरप्रिटर केवल SQL टेक्स्ट और पैरामीटर ही होस्ट को सौंपता है, और अभिव्यक्तियों में फ़ंक्शन कॉल तथा प्रकार रूपांतरण भी होस्ट के जरिए जाते हैं, इसलिए यह स्तर कैटलॉग या प्रकार I/O पर निर्भर नहीं करता।

`LoweredRoutine` संकलित आउटपुट को `anydb_sql_vm` में लोअर करने के बाद स्थिर प्रवेश बिंदु है: यह रूटिन का नाम और साझा वर्चुअल मशीन का प्रवेश ब्लॉक स्टोर करता है, और `run` कॉलिंग कोर पर PostgreSQL अभिव्यक्ति सार्थकता के साथ निष्पादित होता है। संकलन निरूपण जारी रहकर विकसित हो सकते हैं, जबकि कॉलर्स केवल इस एक सिग्नेचर पर निर्भर करते हैं।

`EXCEPTION` के लिए सेवपॉइंट गहराई `PlSqlHost::savepoint_depth` के माध्यम से उपलब्ध कराई गई है; जब गहराई शून्य से अधिक होती है, तो `TableStore` ऑप्टिमिस्टिक `kv_flush` को स्थगित करता है ताकि पहले से सहेजे गए की को स्थानीय रूप से खाली करना असंभव न हो जाए।

फ़ंक्शन कैश OID या स्रोत-टेक्स्ट हैश के जरिए इंडेक्स किया जाता है और intrusive लिंक्ड लिस्ट के माध्यम से LRU सूची बनाए रखता है; लुकअप, प्रमोशन, और इविक्शन सभी `O(1)` होते हैं।
