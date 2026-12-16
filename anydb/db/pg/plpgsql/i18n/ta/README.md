# anydb_plpgsql

PostgreSQL 19-இன் PL/pgSQL கோட்பேட்டு கரவிலை, கோட்பேட்டு விளக்கி, மற்றும் விதிவிலக்கு துணைவர்த்தக இயக்ககம்.

இது `CREATE FUNCTION`, `CREATE PROCEDURE` மற்றும் அநாமதேய `DO` தொகுப்புகளை இலக்கீட்டு IR ஆக்கம் செய்கிறது; அது உரிமையாளர் `hio` வினைக்களத்தில் இயங்குகிறது; மாறிலி இடங்கள் கோட்பேட்டு நேரத்தில் எண்ணிடப்பட்டு, இயக்க நேரத்தில் `Vec<OwnedDatum>` மூலம் இலக்கீட்டின் வழியாக நேரடியாக படிக்கப்படுகின்றன, பெயர் தேடல் இல்லாமல்.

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

  // ஒரு நெடுகடக்கத்திற்கு ஒரு காச்; இணைபொருள் நிகழ்வில், கோட்பேட்டு செய்த IR நேரடியாக மீண்டும் பயன்படுத்தப்படுகிறது.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// உண்மையான இயக்கி prepare/execute-ஐ TiKV வர்த்தகங்களுக்கும் மற்றும் விவரத்திற்கும் இணைக்கிறது.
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

## திறன்கள்

- அளவுகோல்கள் மற்றும் பதிப்புகள்: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, தனிமங்கள், `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- ஆட்சி ஓட்டம்: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, இயங்கிய `EXECUTE ... USING`.
- விதிவிலக்குகள்: `EXCEPTION` உடன் ஒரு தொகுப்பில் செல்வது ஒரு உள்ளார்ந்த சேமிப்புப்புள்ளியைத் தள்ளுகிறது; அகற்றலின் பின், அந்தத் தொகுப்பில் செய்யப்பட்ட எழுத்துகள் மற்றும் புதிய குருடகவலைப் பூட்டுகள் மட்டுமே பின்னோக்கம் தள்ளப்படுகின்றன, உள்ளூர் மாறிலிகள் காக்கப்படுகின்றன, வர்த்தகம் பயன்படுத்தக்கூடியதாகவே இருக்கும் (`25P02`-ஐ அடையாத வகையில்), மற்றும் `GET STACKED DIAGNOSTICS` நிரப்பப்படுகிறது.
- பரிவர்த்தனைக் கட்டுப்பாடு: மேல்நிலையிலுள்ள அணுமையற்ற `CALL procedure()` மட்டுமே `COMMIT`/`ROLLBACK` ஐ அனுமதிக்கும்; தெளிவான பரிவர்த்தனைகள், சாதாரண செயல்பாடுகள், தூண்டிகள், மற்றும் `EXCEPTION` தொகுப்புகள் `2D000` திருப்பித் தரும். `COMMIT` ஐ தாண்டும் `FOR rec IN SELECT` கர்சர், சுற்று தொடங்கும்போது உருவாக்கப்படும்.
- `LANGUAGE sql` இணை-பகுப்பாய்வு: `InlineEligibility` அலைவுத்தன்மை, மீள் மதிப்பீடு, `STRICT` பொருத்தம், `SECURITY DEFINER`, செயல்பாடு-நிலை `SET`, மற்றும் மீள் அழைப்பு சுழற்சிகளை ஆராய்கிறது.

## நுண்பொருள்

- `DECLARE ... CONSTANT` ஆரம்ப மதிப்பு இருக்க வேண்டும்; மாறிலிக்கு ஒதுக்கல் கட்டமைப்பு நேரத்தில் நிராகரிக்கப்படும்; `NOT NULL` சார்பிக்கு `NULL` எழுதும்போது `22004` தூண்டப்படுகிறது.
- `GET CURRENT DIAGNOSTICS` `ROW_COUNT` மட்டுமே ஏற்கும்; `GET STACKED DIAGNOSTICS` விதிவிலக்கு புலங்களை ஏற்கிறது, செயல்பாட்டில் உள்ள கையாளி இல்லாதபோது `0Z002` தூண்டப்படுகிறது.
- `AND` / `OR` SQL முப்பெருநிலைத் தர்க்கப்படி முன்கூட்டியே முடிவுசெய்யப்படுகின்றன, எனவே `false AND expr` ஆனது `expr` ஐ மதிப்பிடாது.
- ஒரு தொகுப்பினுள் நுழைதல் அதனால் விளக்கப்பட்ட இடங்களை மீட்டமைக்கும்; ஒரு சுற்றினுள்ள `DECLARE` தொகுப்பு ஒவ்வொரு மடலிலும் வெற்று சார்புகளுடன் தொடங்கும்.
- ஒரு `END` அடையாளம், அதன் தொகுப்பு அல்லது சுற்றின் அடையாளத்தோடு பொருந்த வேண்டும்; குவிந்த தொகுப்புகள் அரைப் புள்ளியால் முடிய வேண்டும்.
- `OUT` அளவுருவுகளுடன் கூடிய `RETURNS SETOF record` செயல்பாடு, `RETURN NEXT;` மூலம் வரிகளைத் திருப்பித் தரும்; `OUT` அளவுருவுகளுடன் கூடிய தனி மதிப்பு செயல்பாடு, இயக்கம் முடிவுக்கு அடைந்தபோது வெளியீட்டு வரியைத் திருப்பித் தரும்.

## வடிவமைப்பு

`PlSqlHost` பூஜ்ஜிய-செலவு `!Send` பண்பு; அழைப்பாளர்கள் ஒரே மையத்திற்குள் நிலையான வழிசெலுத்தல் மூலம் அதைக் கடத்தும். விளக்கி SQL உரை மற்றும் அளவுருக்களை மட்டுமே ஹோஸ்டுக்கு வழங்குகிறது; வெளிப்பாடுகளில் செயல்பாட்டு அழைப்புகளும் வகை மாற்றங்களும் ஹோஸ்டு வழியாகவே செல்கின்றன, எனவே இந்த அடுக்கு கேட்டலாக்குகள் அல்லது வகை உள்ளீடு/வெளியீட்டின் மீது சார்புற்றிருக்காது.

`LoweredRoutine` கோப்பிள் செய்யப்பட்ட வெளியீட்டை `anydb_sql_vm` உள் நகர்த்திய பின் நிலைநிறுத்தப்பட்ட நுழைவு புள்ளி: அது செயல்முறை பெயரையும் பங்கிடுபட்டுள்ள மெய்நிகர் இயக்கரின் நுழைவு தொகுப்பையும் சேமிக்கிறது; `run` அழைக்கும் மையத்தில் PostgreSQL வெளிப்பாட்டு நுண்பொருள் கொண்டு இயங்குகிறது. கோப்பிள் குறிப்புரு தொடர்ந்து வளர முடியும், ஆனால் அழைப்பாளர்கள் இந்த ஒரே குறிப்பீட்டின் மீது மட்டுமே சார்புடையிருப்பர்.

`EXCEPTION` க்கான சேமிப்புப் புள்ளி ஆழம் `PlSqlHost::savepoint_depth` மூலம் வெளிப்படுத்தப்படுகிறது; ஆழம் பூஜ்ஜியத்தை விட அதிகமாக இருந்தால், `TableStore` optimistic `kv_flush` ஐ தள்ளிவைக்கிறது, ஏற்கனவே நிரந்தரமாக்கப்பட்ட கீகளை உள்ளூரில் நீக்குவதைத் தடுக்க.

செயல்பாட்டு நினைவூட்டல், OID அல்லது மூல-உரை ஹாஷ் மூலம் குறியீட்டுப்படுத்தப்பட்டுள்ளது; அகரணைவு இணை-குத்துப் பட்டியல் மூலம் LRU பட்டியலைப் பராமரிக்கிறது; தேடல், மேம்படுத்தல், மற்றும் நீக்கம் ஆகியவை அனைத்தும் `O(1)`.
