# anydb_plpgsql

PostgreSQL 19-இன் PL/pgSQL தொகுப்பி, விளக்கி மற்றும் பிழை உட்கார்டு இயந்திரம்.

இது `CREATE FUNCTION`, `CREATE PROCEDURE` மற்றும் மறையுள்ள `DO` block-களை இடுகைப்படுத்தப்பட்ட இடைநிலைக் குறிப்பீட்டாக (IR) தொகுக்கிறது; அந்த IR, இது சார்ந்த `hio` reactor-இல் இயங்குகிறது; மாறித் தளங்கள் தொகுப்பின்போது எண்மூலம் குறிக்கப்படுகின்றன, இயக்கக் காலத்தில் `Vec<OwnedDatum>` மூலம் நேரடியாக இடுகை அடிப்படையில் படிக்கப்படுகின்றன, பெயர் தேடல் தேவையில்லை.

## பயன்பாடு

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

  // ஒவ்வொரு காரன்க்கும் ஒரு கேஷ்; தவளும்போது தொகுக்கப்பட்ட IR-ஐ நேரடியாக மறுபயன்படுத்துகிறது.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// நடைமுறை செயலி prepare/execute ஐ TiKV பரிவர்த்தனைகள் மற்றும் கட்டுராயாவுடன் இணைக்கிறது.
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

## செயல்பாட்டு இயல்புகள்

- அளவுருக்கள் மற்றும் திரும்பும் மதிப்புகள்: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, அளவீடு, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- ஆட்சி ஓட்டம்: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, இயங்கிய `EXECUTE ... USING`.
- விதிவிலகை ஆலோசனை: `EXCEPTION` சேர்ந்த பகுதிக்குள் செல்லும்போது மறைவான சேமிப்புப் புள்ளியைத் தள்ளுக; பிடித்த பின், அந்தப் பகுதிக்குள் நடைபெற்ற எழுத்துச் செயல்கள் மற்றும் புதிய பீஸ்மிஸ்டிக் உருகளை மட்டுமே திருப்பிச் செயல்படுத்துக; உள்ளக மாறிகள் பராமரிக்கப்படுகின்றன, பரிவர்த்தனை கிடைக்கக்கூடியதாக இருக்கும் (`25P02` நிலைக்குச் செல்லாது), மேலும் `GET STACKED DIAGNOSTICS` நிரப்பப்படும்.
- பரிவர்த்தனைக் கட்டுப்பாடு: மேல்நிலை அணு அல்லாத `CALL procedure()` மட்டுமே `COMMIT`/`ROLLBACK` ஐ அனுமதிக்கிறது; இயல்பான பரிவர்த்தனைகள், சாதாரணச் செயல்பாடுகள், தூண்டுகோல்கள் மற்றும் `EXCEPTION` பகுதிகள் அனைத்தும் `2D000` ஐத் திருப்புகின்றன. `COMMIT` ஐக் கடக்கும் `FOR rec IN SELECT` குரூசர் சுழற்சி தொடக்கத்தில் உருவாக்கப்படுகிறது.
- `LANGUAGE sql` உள்ளமைவு பகுப்பாய்வு: `InlineEligibility` மாற்றத்தன்மை, மீள்மதிப்பீடு, `STRICT` சீரமைப்பு, `SECURITY DEFINER`, செயல்பாட்டு-நிலை `SET` மற்றும் மீள்அழைப்பு வளையங்களைச் சோதிக்கிறது.

## நுண்பொருள்

- `DECLARE ... CONSTANT` ஆரம்ப மதிப்பைக் கொண்டிருக்க வேண்டும்; நிலையான மாறிகளுக்கு மதிப்பு அளிப்பு தொகுப்பு நேரத்தில் நிராகரிக்கப்படுகிறது; `NOT NULL` மாறியில் `NULL` எழுதுவது `22004` ஐத் தூண்டுகிறது.
- `GET CURRENT DIAGNOSTICS` `ROW_COUNT` ஐ மட்டுமே ஏற்கிறது; `GET STACKED DIAGNOSTICS` விதிவிலகை புல்களை ஏற்கிறது, மேலும் செயலில் உள்ள கையாளர் இல்லாதபோது `0Z002` ஐ விற்கிறது.
- `AND` / `OR` SQL மூன்று-மதிப்பு நெறிப்படி குறுக்கு-மதிப்பீடு செய்கின்றன, எனவே `false AND expr` ஆனது `expr` ஐ மதிப்பிடாது.
- பகுதிக்குள் செல்லும்போது அது விளம்பித்த மாறி சுல்குகளை மீட்டமைக்கிறது; சுழற்சிகளில் உள்ள `DECLARE` பகுதிகள் ஒவ்வொரு இறுதிப்போக்கு தொடக்கத்திலும் மாறிகள் காலியாக இருக்கும்.
- `END` லேபிள் அதன் பகுதி அல்லது சுழற்சியின் லேபிளை ஒத்திருக்க வேண்டும்; உள்ளடக்கமான பகுதிகள் semicolon-ஆல் முடிய வேண்டும்.
- `OUT` அளவுருக்களைக் கொண்ட `RETURNS SETOF record` செயல்பாடுகள் `RETURN NEXT;` மூலம் வரிகளைத் திருப்புகின்றன; `OUT` அளவுருக்களைக் கொண்ட அளவீட்டு செயல்பாடுகள் இயக்கம் முடியும்போது வெளியீட்டு வரிகளைத் திருப்புகின்றன.

## வடிவமைப்பு

`PlSqlHost` பூஜ்ஜிய-செலவு `!Send` திரையாகும்; அழைப்பாளர்கள் தனி மையத்தில் நிலையான அனுப்புதல் மூலம் இதைச் சேர்க்கிறார்கள். விளக்கியாளர் SQL உரை மற்றும் அளவுருக்களை மட்டுமே களத்துக்கு அனுப்புகிறது; மதிப்பீட்டுருக்களில் உள்ள செயல்பாட்டு அழைப்புகள் மற்றும் வகை மாற்றங்களும் களத்தின் வழியாகவே நிறைவேற்றப்படுகின்றன, எனவே இந்த அடுக்கு கட்டுராயா அல்லது வகை I/O-யை நம்பாது.

`LoweredRoutine` தொகுப்பு வெளியீட்டை `anydb_sql_vm` இலே தாழ்வித்த பின்னரின் உறைமுக நுழைவழியாகும்: இது இயக்கப் பெயரையும் ஷேர் செய்யப்படும் விர்டுஅல் மையத்தின் நுழைவு தொகுப்பையும் சேமிக்கிறது; `run` அழைக்கும் மையத்தில் PostgreSQL மதிப்பீட்டுரு அர்த்தவியலில் இயக்கப்படுகிறது. தொகுப்புப் புலன் தொடர்ந்து வளவலக்கக்கூடும், ஆனால் அழைப்பாளர்கள் இந்தத் தனி எழுத்தரட்டை에만 சார்ந்திருக்கிறார்கள்.

`EXCEPTION` இன் சேமிப்புப் புள்ளி ஆழம் `PlSqlHost::savepoint_depth` மூலம் வெளியிடப்படுகிறது; ஆழம் பூஜ்ஜியத்தை விட அதிகமாக இருக்கும்போது, `TableStore` ஆவன்மையான `kv_flush` ஐ தாமதப்படுத்துகிறது, இது முன்பு கையாளப்பட்ட முறைகளை உள்ளடக்கத்தில் வெளியேற்ற முடியாத நிலையைத் தவிர்க்கும்.

செயல்பாட்டு நினைவகம் OID அல்லது ஆதிர உரையின் வர்த்தகை அடிப்படையில் குறிக்கப்படுகிறது, மேலும் புனைவு சங்கிலி பட்டியல் மூலம் LRU பட்டியல் பராமரிக்கப்படுகிறது; கண்டறிதல், உயர்த்தல் மற்றும் வெளியேற்றம் அனைத்தும் `O(1)` ஆகும்.
