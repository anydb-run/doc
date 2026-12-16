# anydb_plpgsql

PostgreSQL 19 యొక్క PL/pgSQL కంపైలర్, ఇంటర్ప్రీటర్, మరియు exception sub-transaction ఇంజిన్.

ఇది `CREATE FUNCTION`, `CREATE PROCEDURE`, మరియు అనామ్య `DO` బ్లాక్‌లను indexed IR గా కంపైల్ చేస్తుంది; అది proprietary `hio` రీయాక్టర్‌పై అమలు అవుతుంది; వేరియబుల్ స్లాట్‌లు compile-time వద్ద సంఖ్యలు సూచించబడతాయి మరియు runtime వద్ద `Vec<OwnedDatum>` ద్వారా index ద్వారా నేరుగా చదవబడతాయి, name lookup లేకుండా.

## వినియోగం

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

  // కోర్‌కు ఒక క్యాష్; hit వచ్చినప్పుడు, కంపైల్ చేసిన IR నేరుగా పునర్వినియోగం చేయబడుతుంది.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// నిజమైన executor prepare/executeని TiKV transactions మరియు catalogకి అనుసంధానం చేస్తుంది.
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

## సామర్థ్యాలు

- పరామితులు మరియు రిటర్న్స్: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, స్కేలర్లు, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Control flow: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamic `EXECUTE ... USING`.
- Exceptions: `EXCEPTION` తో ఒక బ్లాక్‌కు ప్రవేశించినప్పుడు ఒక implicit savepoint push చేయబడుతుంది; catch తర్వాత, ఆ బ్లాక్‌లో జరిగిన writes మరియు కొత్త pessimistic locks మాత్రమే rollback చేయబడతాయి, local variables పరిపాలనలో ఉంటాయి, transaction usable గా ఉంటుంది (`25P02` లోకి వెళ్లకుండా), మరియు `GET STACKED DIAGNOSTICS` నింపబడుతుంది.
- లావాదావీ నియంత్రణ: శీర్షాస్థాయి, అటామిక్ కాని `CALL procedure()` మాత్రమే `COMMIT`/`ROLLBACK` ని అనుమతించుతుంది; ప్రత్యక్ష లావాదావీలు, సాధారణ ఫంక్షన్‌లు, ట్రిగ్‌గర్లు, మరియు `EXCEPTION` బ్లాక్‌లు `2D000` ను తిరిగి ఇస్తాయి. `COMMIT` ని దాటిన `FOR rec IN SELECT` కర్సర్, లూప్ ప్రారంభమైనప్పుడు మెటీరియలైజ్ అవుతుంది.
- `LANGUAGE sql` ఇన్‌లైన్ విశ్లేషణ: `InlineEligibility` వోలటైలిటీ, పునరావృత మూల్యాంకనం, `STRICT` సరిహరింపజేతం, `SECURITY DEFINER`, ఫంక్షన్-స్థాయి `SET`, మరియు వ్యతిరిక్త కాల్ వృత్తాలను తనిఖీ చేస్తుంది.

## అర్థవ్యాఖ్యానం

- `DECLARE ... CONSTANT` కు ప్రారంభ విలువ ఉండవలసి ఉంటుంది; స్థిరాంకానికి కేటాయింపు కంపైల్ సమయంలో అంగీకరించబడదు; `NOT NULL` చలరానికి `NULL` ను రాయడం `22004` ని లేవుస్తుంది.
- `GET CURRENT DIAGNOSTICS` `ROW_COUNT` ని మాత్రమే అంగీకరిస్తుంది; `GET STACKED DIAGNOSTICS` ఎక్స్‌సెప్షన్ ఫీల్డులను అంగీకరిస్తుంది మరియు యాక్టివ్ హ్యాండ్లర్ లేనప్పుడు `0Z002` ని లేవుస్తుంది.
- `AND` / `OR` SQL త్రి-మేధ్య సంకేతికం ప్రకారం శోర్ట్-సర్క్యూట్ అవుతాయి, కాబట్టి `false AND expr` లో `expr` మూల్యాంకనం కాదు.
- ఒక బ్లాక్‌లోకి ప్రవేశించడం దాని ప్రకటించిన స్లాట్‌లను రీసెట్ చేస్తుంది; లూప్ లోపల ఉన్న `DECLARE` బ్లాక్ ప్రతి ఇటరేషన్‌లో ఖాళీ చలరాల్‌తో ప్రారంభమవుతుంది.
- `END` లేబుల్ దాని బ్లాక్ లేదా లూప్ లేబుల్‌తో సరిపోలాలి; నెస్టెడ్ బ్లాక్‌లు సెమీకాలోన్‌తో ముగియాలి.
- `OUT` పారామితులు ఉన్న `RETURNS SETOF record` ఫంక్షన్ `RETURN NEXT;` ద్వారా వరుసలను తిరిగి ఇస్తుంది; `OUT` పారామితులు ఉన్న స్కాలర్ ఫంక్షన్ ఎగ్జిక్యూషన్ చివరికి చేరినప్పుడు అవుట్‌పుట్ వరుసను తిరిగి ఇస్తుంది.

## రూపకల్పన

`PlSqlHost` ఒక జీరో-ఒవర్హెడ్ `!Send` ట్రెయిట్; కాల్‌ర్లు దీన్ని ఒకే కోర్‌లో స్టాటిక్ డిస్పాచ్ ద్వారా పంపిస్తారు. ఇంటర్ప్రీటర్ హోస్ట్‌కు SQL టెక్స్ట్ మరియు పారామితులను మాత్రమే అందిస్తుంది, మరియు సమాసాలలోని ఫంక్షన్ కాల్‌లు మరియు టైప్ పరివర్తనలు కూడా హోస్ట్ ద్వారా వెళ్తాయి, కాబట్టి ఈ స్థరం కేటలాగ్‌లు లేదా టైప్ I/O పై ఆధారపడదు.

`LoweredRoutine` కంపైల్ చేసిన అవుట్‌పుట్‌ను `anydb_sql_vm` లోకి తగ్గించిన తర్వాత స్థిరపరిచిన ఎంట్రీ పాయింట్: ఇది రూటిన్ పేరు మరియు పంచుకోబడే విర్చువల్ మ్యాషీన్‌స్ ఎంట్రీ బ్లాక్‌ను నిల్వ చేస్తుంది, మరియు `run` పోస్ట్‌గ్రెస్ SQL సమాస అర్థాలతో కాల్ చేసే కోర్‌లో అమలు అవుతుంది. కంపైలేషన్ ప్రాతినిధ్యం కొనసాగుతూ మారుతుంది, అయితే కాల్‌ర్లు ఈ ఒకే సిగ్నేచర్‌పై మాత్రమే ఆధారపడతాయి.

`EXCEPTION` కోసం సేవ్‌పాయింట్ లోతు `PlSqlHost::savepoint_depth` ద్వారా ప్రదర్శించబడుతుంది; లోతు సున్నా కంటే ఎక్కువగా ఉన్నప్పుడు, `TableStore` ఇప్పటికే నిల్వ చేయబడిన కీలను స్థానికంగా పాప్ చేయడం అసాధ్యం అయ్యేలా నివారించడానికి ఆప్టిమిస్టిక్ `kv_flush` ని వాయికా చేస్తుంది.

ఫంక్షన్ కేష్ OID లేదా మూల-టెక్స్ట్ హాష్ ద్వారా ఇండెక్స్ చేయబడుతుంది మరియు ఇంట్రుసివ్ లింక్డ్ లిస్ట్ ద్వారా ఒక LRU లిస్ట్ ని నిర్వహిస్తుంది; లుక్‌అప్‌లు, ప్రమోషన్‌లు, మరియు ఎవిక్షన్‌లు అన్నీ `O(1)` గా ఉంటాయి.
