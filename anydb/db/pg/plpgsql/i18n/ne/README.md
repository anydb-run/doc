# anydb_plpgsql

PostgreSQL 19 को PL/pgSQL कम्पाइलर, इंटरप्रेटर र एक्सेप्सन सबट्रांजेक्सन इन्जिन।

यसले `CREATE FUNCTION`, `CREATE PROCEDURE` र अनाम `DO` ब्लकहरूलाई इन्डेक्सयुक्त IR मा कम्पाइल गरी सम्बन्धित `hio` रिएक्टरमा निष्पादन गर्छ; भेरिएबल स्लटहरू कम्पाइल समयमै नम्बरित हुन्छन् र रनटाइममा `Vec<OwnedDatum>` को इन्डेक्स प्रयोग गरी प्रत्यक्ष पढिन्छन्, नाम खोजी गरिँदैन।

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

  // प्रत्येक कोरका लागि एउटा क्यास; हिट भएपछि पहिले नै कम्पाइल गरिएको IR सिधै पुनःप्रयोग गरिन्छ।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// वास्तविक एक्जिक्युटरले prepare/execute लाई TiKV ट्रांजेक्सन र डायरेक्टरीसँग जोड्छ।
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
- नियन्त्रण प्रवाह: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, र गतिशील `EXECUTE ... USING`।
- एक्सेप्सन: `EXCEPTION` भएको ब्लकमा प्रवेश गर्दा गुप्त सेभपोइन्ट थपिन्छ; क्याच भएपछि त्यस ब्लकले गरेका लेखन र नयाँ पेसिमिस्टिक लकहरू मात्र रोलब्याक गरिन्छन्, स्थानीय भेरिएबलहरू कायम रहन्छन् र ट्रांजेक्सन पुनः प्रयोगयोग्य हुन्छ (`25P02` मा प्रवेश गर्दैन), साथै `GET STACKED DIAGNOSTICS` भरिन्छ।
- ट्रांजेक्सन नियन्त्रण: केवल शीर्षस्तरको गैर-एटोमिक `CALL procedure()` ले `COMMIT`/`ROLLBACK` गर्न पाउँछ; स्पष्ट ट्रांजेक्सन, सामान्य फङ्सन, ट्रिगर र `EXCEPTION` ब्लकभित्र फर्कँदा `2D000` फर्काइन्छ। `COMMIT` पारि रहेको `FOR rec IN SELECT` कर्सर लूपमा प्रवेश गर्दा नै भौतिकीकृत हुन्छ।
- `LANGUAGE sql` इनलाइन विश्लेषण: `InlineEligibility` ले परिवर्तनशीलता, दोहोरो मूल्याङ्कन, `STRICT` संरेखण, `SECURITY DEFINER`, फङ्सन-स्तरीय `SET` र पुनरावर्ती कलको चक्र जाँच गर्छ।

## अर्थविज्ञान

- `DECLARE ... CONSTANT` सँग अनिवार्य रूपमा प्रारम्भिक मान हुनुपर्छ; स्थिराङ्कमा मान असाइन गर्ने प्रयास कम्पाइल समयमै अस्वीकार गरिन्छ; `NOT NULL` भेरिएबलमा `NULL` लेख्दा `22004` त्रुटि आउँछ।
- `GET CURRENT DIAGNOSTICS` ले केवल `ROW_COUNT` स्वीकार गर्छ; `GET STACKED DIAGNOSTICS` ले एक्सेप्सन क्षेत्रहरू स्वीकार गर्छ, र सक्रिय प्रोसेसर नभए `0Z002` त्रुटि फर्काउँछ।
- `AND` / `OR` ले SQL को तीन-मानीय तर्कअनुसार शर्ट-सर्किट गर्छन्, त्यसैले `false AND expr` मा `expr` को मूल्याङ्कन हुँदैन।
- ब्लकमा प्रवेश गर्दा त्यस ब्लकले घोषणा गरेका स्लटहरू रिसेट हुन्छन्; लूपभित्रको `DECLARE` ब्लक प्रत्येक इटरेसनमा खाली भेरिएबलहरूबाट सुरु हुन्छ।
- `END` ट्याग ब्लक वा लूपको ट्यागसँग मेल खानुपर्छ, र नेस्टेड ब्लकहरू अन्त्यमा सेमिकोलन हुनुपर्छ।
- `OUT` प्यारामिटर भएको `RETURNS SETOF record` फङ्सनले `RETURN NEXT;` प्रयोग गरी पङ्क्ति फर्काउँछ; `OUT` प्यारामिटर भएको स्केलर फङ्सनले निष्पादन अन्त्यमा आउटपुट पङ्क्ति फर्काउँछ।

## डिजाइन

`PlSqlHost` शून्य-ओभरहेडको `!Send` ट्रेट हो, जसलाई कलरले एउटै कोरभित्र स्ट्याटिक डिस्प्याचमार्फत पास गर्छ। इंटरप्रेटरले SQL टेक्स्ट र प्यारामिटरहरू मात्र होस्टलाई दिन्छ; एक्सप्रेसनभित्रका फङ्सन कल र टाइप कन्भर्सन पनि होस्टमार्फतै चल्छन्, त्यसैले यो डायरेक्टरी वा टाइप I/O मा निर्भर हुँदैन।

`LoweredRoutine` कम्पाइल आउटपुटलाई `anydb_sql_vm` मा घटाएर तयार पारिएको फ्रिज गरिएको इन्ट्री पोइन्ट हो: यसले रुटिनको नाम र साझा भर्चुअल मेसिनको इन्ट्री ब्लक सञ्चय गर्छ, र `run` ले PostgreSQL एक्सप्रेसन सिमान्टिक्सअनुसार कल गरिएको कोरमा निष्पादन गर्छ। कम्पाइलेसनलाई भविष्यमा अझ विकसित गर्न सकिन्छ, तर कलरले केवल यही सिग्नेचरमा निर्भर रहन्छ।

`EXCEPTION` को सेभपोइन्ट डेप्थ `PlSqlHost::savepoint_depth` मार्फत उपलब्ध गराइन्छ; डेप्थ शून्यभन्दा बढी हुँदा `TableStore` ले आशावादी `kv_flush` स्थगित गर्छ, ताकि पहिले नै डिस्कमा लेखिएका कुञ्जीहरू स्थानीय रूपमा हटाउन नसकिने अवस्था नआओस्।

फङ्सन क्यासलाई OID वा सोर्स टेक्स्ट ह्याशका आधारमा इन्डेक्स गरिन्छ र इन्ट्रुसिभ लिङ्क्ड लिस्ट प्रयोग गरी LRU कायम राखिन्छ; खोज, प्रायोरिटी बढाउने र एभिक्ट गर्ने सबै कार्य `O(1)` मा हुन्छन्।
