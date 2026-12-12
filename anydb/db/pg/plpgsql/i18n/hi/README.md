# anydb_plpgsql

PostgreSQL 19 का PL/pgSQL संकलक, व्याख्याकर्ता और अपवाद उप-लेनदेन इंजन।

यह `CREATE FUNCTION`, `CREATE PROCEDURE` और अनाम `DO` ब्लॉक को सूचकांक-युक्त IR में संकलित करता है, संबंधित `hio` रिएक्टर पर निष्पादित करता है; चर स्लॉट संकलन-काल में क्रमांकित होते हैं, चालू-काल में सीधे `Vec<OwnedDatum>` सूचकांक से पठन होता है, नाम-अन्वेषण नहीं।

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

  // प्रति-कॉर एक कैश; हिट के बाद संकलित IR का सीधा पुनर्वापर।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// वास्तविक निष्पादक prepare/execute को TiKV लेनदेन और दिレクトरी से जोड़ता है।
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

- पैरामीटर एवं प्रतिवर्त: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, स्केलर, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`।
- नियंत्रण प्रवाह: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, गतिशील `EXECUTE ... USING`।
- अपवाद: `EXCEPTION` युक्त ब्लॉक में प्रवेश पर गुप्य सहेज-बिंदु स्टाक किया जाता है; पकड़ के बाद केवल इस ब्लॉक के लेखन और नए pessimistic लॉक रोलबैक होते हैं, स्थानीय चर सुरक्षित रहते हैं, लेनदेन पुनर्स्थापना उपलब्ध रहती है (`25P02` में प्रवेश नहीं), तथा `GET STACKED DIAGNOSTICS` भरा जाता है।
- लेनदेन नियंत्रण: केवल शीर्ष-स्तरीय, गैर-अणु `CALL procedure()` में `COMMIT`/`ROLLBACK` की अनुमति है; स्पष्ट लेनदेन, साधारण फ़ंक्शन, ट्रिगर और `EXCEPTION` ब्लॉक में `2D000` लौटता है। `COMMIT` पर पार होने वाला `FOR rec IN SELECT` कोर्स लूप में प्रवेश पर पहले से वस्तुवादीकृत हो चुका होता है।
- `LANGUAGE sql` इनलाइन विश्लेषण: `InlineEligibility` अस्थिरता, पुनरावृत्ति मूल्यांकन, `STRICT` संरेखण, `SECURITY DEFINER`, फ़ंक्शन-स्तरीय `SET` और पुनरावर्ती कॉल वृत्त की जाँच करता है।

## अर्थशास्त्र

- `DECLARE ... CONSTANT` में प्रारंभिक मान आवश्यक है; स्थिरांक को मान देने पर संकलन-काल में अस्वीकृति; `NOT NULL` चर में `NULL` लेखन पर `22004` रिपोर्ट होता है।
- `GET CURRENT DIAGNOSTICS` केवल `ROW_COUNT` स्वीकार करता है; `GET STACKED DIAGNOSTICS` अपवाद क्षेत्र स्वीकार करता है, और सक्रिय प्रोसेसर न होने पर `0Z002` रिपोर्ट होता है।
- `AND` / `OR` SQL त्रिसंकेतिक तर्क के अनुसार शॉर्ट-सर्किट करते हैं, अतः `false AND expr` में `expr` मूल्यांकित नहीं होता।
- ब्लॉक में प्रवेश पर उस ब्लॉक द्वारा घोषित स्लॉट पुनःस्थापित होते हैं, लूप के भीतर `DECLARE` ब्लॉक हर पुनरावृत्ति पर खाली चर से आरंभ होता है।
- `END` लेबल ब्लॉक या लूप लेबल से अनिवार्यतः संगत होना चाहिए, और नेस्टेड ब्लॉक सेमीकॉलन से समाप्त होना चाहिए।
- `OUT` पैरामीट युक्त `RETURNS SETOF record` फ़ंक्शन `RETURN NEXT;` द्वारा पंक्ति लौटाता है; `OUT` पैरामीट युक्त स्केलर फ़ंक्शन निष्पादन के अंत में आउटपुट पंक्ति लौटाता है।

## डिज़ाइन

`PlSqlHost` शून्य-ओवरहेड `!Send` ट्रैइट है, कॉलर इसे एकल-कॉर के भीतर स्थैतिक डिस्पैच से पारित करता है। व्याख्याकर्ता केवल SQL टेक्स्ट और पैरामीटर होस्ट को सौंपता है, अभिव्यक्ति में फ़ंक्शन कॉल और प्रकार-सत्यापन भी होस्ट से होते हैं, अतः यहाँ दिरेक्टरी और प्रकार I/O पर निर्भरता नहीं है।

`LoweredRoutine` संकलित उत्पाद का `anydb_sql_vm` में स्थिर प्रवेश-द्वार है: यह प्रौद्योगिकी नाम और साझा वर्चुअल मशीन का प्रवेश-ब्लॉक संचित करता है, `run` PostgreSQL अभिव्यक्ति अर्थशास्त्र के अनुरूप कॉलिंग कोर पर निष्पादित होता है। संकलन प्रस्तुति आगे विकसित हो सकती है, कॉलर केवल इस एक सिग्नेचर पर निर्भर करता है।

`EXCEPTION` का सहेज-बिंदु गहराई `PlSqlHost::savepoint_depth` द्वारा प्रकट होती है; `TableStore` गहराई शून्य से अधिक होने पर optimistic `kv_flush` को टालता है, ताकि डिस्क पर लिखी गई कुंजी स्थानीय रूप से पॉप न हो सके।

फ़ंक्शन कैश OID या स्रोत-टेक्स्ट हैश से सूचकांकित है, LRU रखरखाव के लिए इनवैज़िव लिस्ट का उपयोग होता है; खोज, प्रोत्साहन और हटाना—all `O(1)` में।
