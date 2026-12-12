# anydb_plpgsql

PostgreSQL 19 యొక్క PL/pgSQL కంపైలర్, ఇంటర్‌ప్రిటర్ మరియు ఎక్సెప్షన్ సబ్‌ట్రాన్సాక్షన్ ఇంజిన్.

ఇది `CREATE FUNCTION`, `CREATE PROCEDURE` మరియు నామరహిత `DO` బ్లాక్‌లను ఇండెక్స్‌తో కూడిన IRగా కంపైల్ చేసి, వాటి సంబంధిత `hio` రియాక్టర్‌పై నిర్వహిస్తుంది; వేరియబుల్ స్లాట్‌లకు కంపైల్ సమయంలోనే నంబర్‌లు కేటాయించబడతాయి, రన్‌టైమ్‌లో పేరు వెతకకుండా నేరుగా `Vec<OwnedDatum>` ఇండెక్స్ ద్వారా చదవబడతాయి.

## ఉపయోగం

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

  // ప్రతి కోర్‌కు ఒక క్యాష్; హిట్ అయినప్పుడు కంపైల్ చేసిన IRను నేరుగా పునఃఉపయోగిస్తుంది.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// వాస్తవ ఎగ్జిక్యూటర్ `prepare/execute`ను TiKV ట్రాన్సాక్షన్ మరియు డైరెక్టరీకి అనుసంధానిస్తుంది.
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

- పారామీటర్లు మరియు రిటర్న్‌లు: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, స్కేలర్‌లు, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- కంట్రోల్ ఫ్లో: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, డైనమిక్ `EXECUTE ... USING`.
- ఎక్సెప్షన్‌లు: `EXCEPTION` ఉన్న బ్లాక్‌లోకి ప్రవేశించినప్పుడు ఒక ఇంప్లిసిట్ సేవ్‌పాయింట్ పుష్ చేయబడుతుంది; పట్టుబడిన తర్వాత ఆ బ్లాక్‌లో చేసిన రాతలు మరియు కొత్త పెసిమిస్టిక్ లాక్‌లు మాత్రమే రోల్‌బ్యాక్ చేయబడతాయి, లోకల్ వేరియబుల్‌లు సంరక్షించబడతాయి, ట్రాన్సాక్షన్ మళ్లీ ఉపయోగించదగిన స్థితికి తిరిగివస్తుంది (`25P02` స్థితికి వెళ్లదు), అలాగే `GET STACKED DIAGNOSTICS` నింపబడుతుంది.
- ట్రాన్సాక్షన్ నియంత్రణ: అటామిక్ కాని టాప్-లెవల్ `CALL procedure()` మాత్రమే `COMMIT`/`ROLLBACK`కు అనుమతిస్తుంది; ఎక్స్‌ప్లిసిట్ ట్రాన్సాక్షన్‌లు, సాధారణ ఫంక్షన్‌లు, ట్రిగ్గర్‌లు మరియు `EXCEPTION` బ్లాక్‌లో రిటర్న్ చేసినప్పుడు `2D000` తిరిగివస్తుంది. `COMMIT`ను దాటే `FOR rec IN SELECT` కర్సర్, లూప్‌లోకి ప్రవేశించేటప్పుడు ఇప్పటికే మెటీరియలైజ్ చేయబడుతుంది.
- `LANGUAGE sql` ఇన్‌లైన్ విశ్లేషణ: `InlineEligibility` మ్యూటబిలిటీ, పునరావృత మూల్యాంకనం, `STRICT` అలైన్‌మెంట్, `SECURITY DEFINER`, ఫంక్షన్-లెవల్ `SET` మరియు రికర్సివ్ కాల్ లూప్‌లను తనిఖీ చేస్తుంది.

## సెమాంటిక్స్

- `DECLARE ... CONSTANT`కు ప్రారంభ విలువ తప్పనిసరి; కాన్స్టెంట్‌కు విలువ కేటాయించడం కంపైల్ సమయంలోనే తిరస్కరించబడుతుంది; `NOT NULL` వేరియబుల్‌కు `NULL` రాసినప్పుడు `22004` తప్పు వస్తుంది.
- `GET CURRENT DIAGNOSTICS` `ROW_COUNT`ను మాత్రమే స్వీకరిస్తుంది; `GET STACKED DIAGNOSTICS` ఎక్సెప్షన్ ఫీల్డ్‌లను స్వీకరిస్తుంది, అలాగే కార్యనిర్వహణలో ఉన్న ప్రాసెసర్ లేనప్పుడు `0Z002` తప్పు వస్తుంది.
- `AND` / `OR` SQL థ్రీ-వాల్యూ లాజిక్ ప్రకారం షార్ట్-సర్క్యూట్ చేస్తాయి; అందువల్ల `false AND expr`లో `expr` మూల్యాంకనం చేయబడదు.
- బ్లాక్‌లోకి ప్రవేశించినప్పుడు ఆ బ్లాక్‌లో ప్రకటించిన స్లాట్‌లు రీసెట్ చేయబడతాయి; లూప్‌లోని `DECLARE` బ్లాక్ ప్రతి ఇటరేషన్‌లో ఖాళీ వేరియబుల్‌లతో ప్రారంభమవుతుంది.
- `END` ట్యాగ్ బ్లాక్ లేదా లూప్ ట్యాగ్‌తో సరిపోలాలి, నెస్టెడ్ బ్లాక్‌లు సెమీకాలన్‌తో ముగియాలి.
- `OUT` పారామీటర్లు ఉన్న `RETURNS SETOF record` ఫంక్షన్ `RETURN NEXT;` ద్వారా రోల్‌ను తిరిగివస్తుంది; `OUT` పారామీటర్లు ఉన్న స్కేలర్ ఫంక్షన్ అంతం వరకు నిర్వహించిన తర్వాత అవుట్‌పుట్ రోల్‌ను తిరిగివస్తుంది.

## డిజైన్

`PlSqlHost` అనేది జీరో-ఒవర్‌హెడ్ `!Send` ట్రెయిట్; కాల్ చేసే వైపు ఒకే కోర్‌లో స్టాటిక్ డిస్పాచ్ ద్వారా దీన్ని అందిస్తుంది. ఇంటర్‌ప్రిటర్ SQL టెక్స్ట్ మరియు పారామీటర్‌లను మాత్రమే హోస్ట్‌కు అప్పగిస్తుంది; ఎక్స్‌ప్రెషన్‌లోని ఫంక్షన్ కాల్‌లు మరియు టైప్ కన్వర్షన్‌లు కూడా హోస్ట్ ద్వారానే నిర్వహించబడతాయి. అందువల్ల ఇది డైరెక్టరీ లేదా టైప్ I/Oపై ఆధారపడదు.

`LoweredRoutine` అనేది కంపైల్ అవుట్‌పుట్‌ను `anydb_sql_vm`కు డైమెన్షన్‌లో తగ్గించిన ఫ్రోజెన్ ఎంట్రీ పాయింట్: ఇది రూటిన్ పేరు మరియు షేర్డ్ వర్చువల్ మెషీన్‌కు సంబంధించిన ఎంట్రీ బ్లాక్‌ను సేవ్ చేస్తుంది; `run` PostgreSQL ఎక్స్‌ప్రెషన్ సెమాంటిక్స్‌తో కాల్ చేసే కోర్‌పై నిర్వహించబడుతుంది. కంపైల్ రిప్రెజెంటేషన్ ఇంకా అభివృద్ధి చేయదగినది; కాల్ చేసే వైపు ఈ ఒక్క సిగ్నేచర్‌పైనే ఆధారపడుతుంది.

`EXCEPTION` సేవ్‌పాయింట్ లోతు `PlSqlHost::savepoint_depth` ద్వారా బయటకు అందించబడుతుంది; లోతు శూన్యం కంటే ఎక్కువగా ఉన్నప్పుడు `TableStore` ఆప్టిమిస్టిక్ `kv_flush`ను వాయిదా వేస్తుంది, తద్వారా ఇప్పటికే డిస్క్‌లో సేవ్ అయిన కీలు స్థానికంగా పాప్ చేయలేని పరిస్థితి ఏర్పడకుండా చూస్తుంది.

ఫంక్షన్ క్యాష్‌ను OID లేదా సోర్స్ టెక్స్ట్ హ్యాష్ ద్వారా ఇండెక్స్ చేస్తారు; ఇన్‌ట్రూసివ్ లింక్డ్ లిస్ట్ ద్వారా LRUను నిర్వహిస్తారు. వెతకడం, ఎలివేట్ చేయడం మరియు ఎవిక్ట్ చేయడం అన్నీ `O(1)` సమయంలో జరుగుతాయి.
