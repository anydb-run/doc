# anydb_plpgsql

PostgreSQL 19 का PL/pgSQL कंपाइलर, इंटरप्रेटर और एक्सेप्शन सब-ट्रांजेक्शन इंजन।

यह `CREATE FUNCTION`, `CREATE PROCEDURE` और गुमनाम `DO` ब्लॉक को इंडेक्स्ड इंटरमीडिएट रिप्रेजेंटेशन (IR) में कंपाइल करता है, जो संबंधित `hio` रिएक्टर पर चलता है; वेरिएबल स्लॉट कंपाइल-टाइम पर नंबरित किए जाते हैं और रनटाइम पर `Vec<OwnedDatum>` के माध्यम से सीधे इंडेक्स से पढ़े जाते हैं, जिससे नाम खोजने की आवश्यकता नहीं होती।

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

  // प्रत्येक कोर के लिए एक कैश; हिट होने पर पहले से कंपाइल किया हुआ IR सीधे पुन: उपयोग किया जाता है।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// वास्तविक एक्ज़ीक्यूटर `prepare/execute` को TiKV ट्रांजेक्शन और कैटालॉग से जोड़ता है।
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

## कार्यक्षमता

- पैरामीटर और रिटर्न वैल्यू: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, स्केलर, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`।
- कंट्रोल फ़्लो: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, डायनामिक `EXECUTE ... USING`।
- एक्सेप्शन हैंडलिंग: `EXCEPTION` वाले ब्लॉक में प्रवेश करते समय एक इम्प्लिसिट सेवपॉइंट पुश किया जाता है; कैच के बाद, केवल उसी ब्लॉक में किए गए राइट ऑपरेशन और नए पेसिमिस्टिक लॉक को रोलबैक किया जाता है, लोकल वेरिएबल्स संरक्षित रहते हैं, ट्रांजेक्शन उपलब्ध बना रहता है (`25P02` स्थिति में नहीं जाता), और `GET STACKED DIAGNOSTICS` भरा जाता है।
- ट्रांजेक्शन कंट्रोल: केवल टॉप-लेवल नॉन-एटॉमिक `CALL procedure()` ही `COMMIT`/`ROLLBACK` की अनुमति देता है; एक्सप्लिसिट ट्रांजेक्शन, सामान्य फ़ंक्शन, ट्रिगर और `EXCEPTION` ब्लॉक सभी `2D000` लौटाते हैं। `COMMIT` के पार `FOR rec IN SELECT` कर्सर लूप की शुरुआत में मैटेरियलाइज़ किया जाता है।
- `LANGUAGE sql` इनलाइन विश्लेषण: `InlineEligibility` वोलैटिलिटी, डुप्लिकेट इवैल्यूएशन, `STRICT` अलाइनमेंट, `SECURITY DEFINER`, फ़ंक्शन-लेवल `SET` और रिकर्सिव कॉल लूप की जाँच करता है।

## सार्थकता

- `DECLARE ... CONSTANT` का इनिशियल वैल्यू होना आवश्यक है; कॉन्स्टेंट को असाइनमेंट कंपाइल-टाइम पर अस्वीकृत किया जाता है; `NOT NULL` वेरिएबल में `NULL` लिखने पर `22004` ट्रिगर होता है।
- `GET CURRENT DIAGNOSTICS` केवल `ROW_COUNT` स्वीकार करता है; `GET STACKED DIAGNOSTICS` एक्सेप्शन फ़ील्ड स्वीकार करता है, और जब कोई एक्टिव हैंडलर न हो तो `0Z002` थ्रो करता है।
- `AND` / `OR` SQL के थ्री-वैल्यू लॉजिक के अनुसार शॉर्ट-सर्किट इवैल्यूएशन करते हैं, इसलिए `false AND expr` में `expr` का मूल्यांकन नहीं किया जाता है।
- ब्लॉक में प्रवेश करते समय उसके घोषित वेरिएबल स्लॉट रीसेट किए जाते हैं; लूप के अंदर `DECLARE` ब्लॉक के वेरिएबल प्रत्येक इटरेशन की शुरुआत में खाली होते हैं।
- `END` टैग को उस ब्लॉक या लूप के टैग से मेल खाना चाहिए जिसमें वह स्थित है; नेस्टेड ब्लॉक को सेमीकोलन से समाप्त करना आवश्यक है।
- `OUT` पैरामीटर वाले `RETURNS SETOF record` फ़ंक्शन `RETURN NEXT;` के माध्यम से रो लौटाता है; `OUT` पैरामीटर वाले स्केलर फ़ंक्शन निष्पादन के अंत तक पहुँचने पर आउटपुट रो लौटाता है।

## डिज़ाइन

`PlSqlHost` एक ज़ीरो-ओवरहेड `!Send` ट्रेट है; कॉलर इसे एक ही कोर के अंदर स्टैटिक डिस्पैच के माध्यम से पास करता है। इंटरप्रेटर केवल SQL टेक्स्ट और पैरामीटर होस्ट को पास करता है, और एक्सप्रेशन में फ़ंक्शन कॉल और टाइप कन्वर्जन भी होस्ट के माध्यम से पूरे होते हैं, इसलिए यह लेयर कैटालॉग या टाइप I/O पर निर्भर नहीं करती।

`LoweredRoutine` कंपाइल आउटपुट को `anydb_sql_vm` तक लोअर करने के बाद का एक फ़्रोज़न एंट्री पॉइंट है: यह रूटीन का नाम और शेयर्ड वर्चुअल मशीन का एंट्री ब्लॉक स्टोर करता है, और `run` कॉलिंग कोर पर PostgreSQL एक्सप्रेशन सेमेंटिक्स के साथ निष्पादित होता है। कंपाइल रिप्रेजेंटेशन आगे विकसित हो सकता है, जबकि कॉलर केवल इस एकल सिग्नेचर पर निर्भर करता है।

`EXCEPTION` का सेवपॉइंट डेप्थ `PlSqlHost::savepoint_depth` के माध्यम से एक्सपोज़ किया जाता है; जब डेप्थ शून्य से अधिक होती है, तो `TableStore` ऑप्टिमिस्टिक `kv_flush` को डिले कर देता है, ताकि पहले से पर्सिस्ट की गई कीज़ को लोकली पॉप करना असंभव न हो जाए।

फ़ंक्शन कैश OID या सोर्स टेक्स्ट हैश के आधार पर इंडेक्स किया जाता है, और इनवेसिव लिंक्ड लिस्ट के माध्यम से LRU लिस्ट बनाए रखता है; खोज, प्रमोशन और एग्ज़ॉल का समय `O(1)` होता है।
