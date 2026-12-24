# anydb_plpgsql

PostgreSQL 19 को PL/pgSQL कम्पाइलर, इंटरप्रेटर र एक्सेप्सन सब-ट्रान्जेक्सन इन्जिन।

यसले `CREATE FUNCTION`, `CREATE PROCEDURE` र अनाम `DO` ब्लकहरूलाई इन्डेक्स गरिएको मध्यवर्ती निरूपण (IR) मा कम्पाइल गर्छ, जुन सम्बन्धित `hio` रिएक्टरमा चल्छ; कम्पाइल समयमै भेरिएबल स्लटहरूलाई नम्बर दिइन्छ र रनटाइममा `Vec<OwnedDatum>` मार्फत सिधै इन्डेक्सअनुसार पढिन्छ, नाम खोज्नुपर्दैन।

## प्रयोग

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

  // प्रत्येक कोरका लागि एउटा क्यास; हिट भएमा पहिले नै कम्पाइल गरिएको IR सिधै पुनःप्रयोग गरिन्छ।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// वास्तविक एक्जिक्युटरले prepare/execute लाई TiKV ट्रान्जेक्सन र डायरेक्टरीसँग जोड्छ।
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

## सुविधाहरू

- प्यारामिटर र रिटर्न मानहरू: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, स्केलर, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`।
- नियन्त्रण प्रवाह: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, गतिशील `EXECUTE ... USING`।
- एक्सेप्सन ह्यान्डलिङ: `EXCEPTION` भएको ब्लकमा प्रवेश गर्दा गुप्त सेभपोइन्ट पुस गरिन्छ; क्याच भएपछि त्यस ब्लकभित्र गरिएका लेखन कार्यहरू र नयाँ पेसिमिस्टिक लकहरू मात्र रोलब्याक गरिन्छन्, स्थानीय भेरिएबलहरू जोगिइरहन्छन् र ट्रान्जेक्सन प्रयोगयोग्य अवस्थामा रहन्छ (`25P02` अवस्थामा जाँदैन), साथै `GET STACKED DIAGNOSTICS` भरिन्छ।
- ट्रान्जेक्सन नियन्त्रण: केवल टप-लेभलको गैर-एटोमिक `CALL procedure()` ले `COMMIT`/`ROLLBACK` गर्न पाउँछ; एक्सप्लिसिट ट्रान्जेक्सन, सामान्य फङ्सन, ट्रिगर र `EXCEPTION` ब्लकहरूले `2D000` फर्काउँछन्। `COMMIT` पार गर्ने `FOR rec IN SELECT` कर्सरलाई लूप सुरु हुँदा मेटरियलाइज गरिन्छ।
- `LANGUAGE sql` इनलाइन विश्लेषण: `InlineEligibility` ले परिवर्तनशीलता, दोहोरो मूल्याङ्कन, `STRICT` संरेखण, `SECURITY DEFINER`, फङ्सन-स्तरीय `SET` र पुनरावर्ती कलको चक्र जाँच गर्छ।

## अर्थशास्त्र

- `DECLARE ... CONSTANT` ले अनिवार्य रूपमा प्रारम्भिक मान हुनुपर्छ; स्थिराङ्कलाई मान असाइन गर्ने प्रयास कम्पाइल समयमै अस्वीकार गरिन्छ; `NOT NULL` भेरिएबलमा `NULL` लेख्दा `22004` ट्रिगर हुन्छ।
- `GET CURRENT DIAGNOSTICS` ले केवल `ROW_COUNT` स्वीकार गर्छ; `GET STACKED DIAGNOSTICS` ले एक्सेप्सन फिल्डहरू स्वीकार गर्छ र सक्रिय प्रोसेसर नभएमा `0Z002` पन्छाउँछ।
- `AND` / `OR` ले SQL को तीन-मानी तर्कअनुसार शर्ट-सर्किट मूल्याङ्कन गर्छन्, त्यसैले `false AND expr` ले `expr` को मूल्याङ्कन गर्दैन।
- ब्लकमा प्रवेश गर्दा त्यसले घोषणा गरेका भेरिएबल स्लटहरू रिसेट हुन्छन्; लूपभित्रको `DECLARE` ब्लकका भेरिएबलहरू प्रत्येक इटरेसनको सुरुमा खाली हुन्छन्।
- `END` ट्याग आफ्नो ब्लक वा लूपको ट्यागसँग मेल खानुपर्छ; नेस्टेड ब्लकहरू सिमिकोलनले समाप्त हुनुपर्छ।
- `OUT` प्यारामिटर भएको `RETURNS SETOF record` फङ्सनले `RETURN NEXT;` मार्फत रहरू फर्काउँछ; `OUT` प्यारामिटर भएको स्केलर फङ्सनले निष्पादन अन्त्यमा पुग्दा आउटपुट रहरू फर्काउँछ।

## डिजाइन

`PlSqlHost` शून्य-ओभरहेडको `!Send` ट्रेट हो; कलरले एउटै कोरभित्र स्ट्याटिक डिस्प्याच मार्फत यसलाई पास गर्छ। इंटरप्रेटरले होस्टलाई केवल SQL टेक्स्ट र प्यारामिटरहरू पास गर्छ; एक्सप्रेसनमा रहेका फङ्सन कल र टाइप कन्भर्सनहरू पनि होस्टमार्फतै सम्पन्न हुन्छन्, त्यसैले यो तह डायरेक्टरी वा टाइप I/O मा निर्भर हुँदैन।

`LoweredRoutine` कम्पाइल आउटपुटलाई `anydb_sql_vm` मा लोअर गरेपछि बनेको फ्रिज गरिएको इन्ट्री पोइन्ट हो: यसले रुटिनको नाम र सेयर भर्चुअल मेसिनको इन्ट्री ब्लक सञ्चय गर्छ, र `run` ले कल गरिएको कोरमा PostgreSQL एक्सप्रेसन सिमान्टिक्सअनुसार निष्पादन गर्छ। कम्पाइल निरूपणले विकास जारी राख्न सक्छ, जबकि कलरले केवल यही एउटा सिग्नेचरमा निर्भर हुन्छ।

`EXCEPTION` को सेभपोइन्ट डेप्थ `PlSqlHost::savepoint_depth` मार्फत उपलब्ध गराइन्छ; डेप्थ शून्यभन्दा बढी हुँदा `TableStore` ले पहिले नै पर्सिस्ट गरिएका कुञ्जीहरू स्थानीय रूपमा पोप गर्न नसकिने अवस्था नआओस् भनेर आशावादी `kv_flush` ढिलो गर्छ।

फङ्सन क्यासलाई OID वा सोर्स टेक्स्ट ह्याशअनुसार इन्डेक्स गरिन्छ र इन्ट्रुसिभ लिङ्क्ड लिस्टमार्फत LRU सूची कायम राखिन्छ; खोज, प्रमोशन र इभिक्सन सबै `O(1)` हुन्।
