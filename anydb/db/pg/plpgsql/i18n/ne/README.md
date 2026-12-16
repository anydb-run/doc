# anydb_plpgsql

पोस्टग्रिस्क्विअल १९ को PL/pgSQL क्याम्पाइलर, इन्टरप्रेटर, र अपवाद उप-ट्रान्जेक्सन इञ्जन।

यसले `CREATE FUNCTION`, `CREATE PROCEDURE`, र नामविहीन `DO` ब्लकहरूलाई इन्डेक्स गरिएको IR मा रूपान्तरण गर्छ, जुन स्वामित्व भएको `hio` रियाक्टरमा चल्छ; चर स्लटहरू क्याम्पाइल समयमा संख्याङ्कित गरिन्छन् र रनटाइममा `Vec<OwnedDatum>` मार्फत सिधै इन्डेक्सबाट पढिन्छन्, नाम खोज नगरी।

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

  // कोर प्रति एउटा क्याश; हट भएकोमा, संकलित IR सिधै पुनः प्रयोग गरिन्छ।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// वास्तविक निष्पादकले prepare/execute लाई TiKV ट्रान्जेक्सन र क्याटलॉगसँग जोड्छ।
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

## क्षमताहरू

- प्यारामिटर र रिटर्न: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, स्केलर, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`।
- नियन्त्रण प्रवाह: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, गतिशील `EXECUTE ... USING`।
- अपवादहरू: `EXCEPTION` सहितको ब्लकमा प्रवेश गर्दा एउटा implicit सेभपोइन्ट धकेलिन्छ; catch पछि, त्यो ब्लकमा गरिएका लेखन र नयाँ पेसिमिस्टिक लकहरू मात्र roll back हुन्छन्, स्थानीय चरहरू सुरक्षित रहन्छन्, ट्रान्जेक्सन प्रयोगयोग्य रहन्छ (`25P02` मा प्रवेश नगरी), र `GET STACKED DIAGNOSTICS` भरिन्छ।
- लेन-देन नियन्त्रण: मात्र शिरो-स्तरीय गैर-परमाणु `CALL procedure()` ले `COMMIT`/`ROLLBACK` को अनुमति दिन्छ; स्पष्ट लेन-देन, साधारण फंक्सन, ट्रिगर, र `EXCEPTION` ब्लक `2D000` फिर्ता गर्छन्। `COMMIT` लाँघ्ने `FOR rec IN SELECT` कर्सर लुप सुरु हुँदा materialized हुन्छ।
- `LANGUAGE sql` इनलाइन विश्लेषण: `InlineEligibility` ले भोल्याटिलिटी, पुनरावृत्त मूल्याङ्कन, `STRICT` मेल, `SECURITY DEFINER`, फंक्सन-स्तरीय `SET`, र पुनरावृत्तिको कोल चक्रहरू जाँच गर्छ।

## अर्थशास्त्र

- `DECLARE ... CONSTANT` को प्रारम्भिक मान हुनुपर्छ; स्थिरांकमा मान प्रतिस्थापन कम्पाइल समयमा अस्वीकार गरिन्छ; `NOT NULL` चरमा `NULL` लेख्दा `22004` उत्पन्न हुन्छ।
- `GET CURRENT DIAGNOSTICS` ले मात्र `ROW_COUNT` स्वीकार गर्छ; `GET STACKED DIAGNOSTICS` ले exception फील्डहरू स्वीकार गर्छ र सक्रिय handler उपस्थित नभएको अवस्थामा `0Z002` उत्पन्न हुन्छ।
- `AND` / `OR` SQL त्रिमूलक तर्कअनुसार short-circuit गर्छन्, त्यसैले `false AND expr` ले `expr` को मूल्याङ्कन गर्दैन।
- ब्लकमा प्रवेश गर्दा जसले घोषणा गरेको slots reset हुन्छ; लुप भित्रको `DECLARE` ब्लक प्रत्येक पुनरावृत्तिमा खाली चरहरूसँग सुरु हुन्छ।
- `END` लेबल जसको ब्लक वा लुपको लेबलसँग मेल खानुपर्छ; नेस्टेड ब्लकहरू सेमीकलनले टुङ्ग्याउनुपर्छ।
- `OUT` प्यारामिटरहरूसहितको `RETURNS SETOF record` फंक्सन `RETURN NEXT;` मार्फत पङ्क्तिहरू फिर्ता गर्छ; `OUT` प्यारामिटरहरूसहितको स्केलर फंक्सन कार्यसञ्चालन अन्त्यमा पुग्दा आउटपुट पङ्क्ति फिर्ता गर्छ।

## डिजाइन

`PlSqlHost` शून्य-ओभरहेड `!Send` trait हो; कलरहरूले एकल कोरभित्र static dispatch मार्फत यसलाई पास गर्छन्। इन्टरप्रेटरले मात्र SQL पाठ र प्यारामिटरहरू host लाई हस्तान्तरण गर्छ, र अभिव्यक्तिमा फंक्सन कोल र प्रकार रूपान्तरणहरू समेत host मार्फित हुन्छन्, त्यसैले यो स्तर catalogs वा प्रकार I/O मा निर्भर हुँदैन।

`LoweredRoutine` कम्पाइल्ड आउटपुटलाई `anydb_sql_vm` मा lowered गरिएपछिको स्थिर entry point हो: यसले routine नाम र साझा बर्चुअल मेशिनको entry block भण्डारण गर्छ, र `run` कल गर्दिएको कोरमा PostgreSQL अभिव्यक्ति संज्ञासहित सञ्चालन हुन्छ। कम्पाइलेशन प्रतिनिधित्व निरन्तर विकसित हुन सक्छ, जबकि कलरहरू मात्र यो एकै signature मा निर्भर गर्छन्।

`EXCEPTION` को savepoint गहिराइ `PlSqlHost::savepoint_depth` मार्फत उपलब्ध गराइएको छ; गहिराइ शून्य भन्दा बढी हुँदा `TableStore` ले optimistic `kv_flush` स्थगित गर्छ ताकि पहिले नै persist भएका keys लाई स्थानीय रूपमा pop गर्न असम्भव नहोसिन्।

फंक्सन क्यास OID वा स्रोत-पाठ hash ले index गरिएको छ र intrusive linked list मार्फत LRU सूची ब्यबस्थापन गर्छ; lookups, promotions, र evictions सबै `O(1)` हुन्छन्।
