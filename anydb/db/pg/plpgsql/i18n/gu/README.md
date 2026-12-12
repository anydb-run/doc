# anydb_plpgsql

PostgreSQL 19 નું PL/pgSQL કમ્પાઇલર, ઇન્ટરપ્રિટર અને એક્સેપ્શન સબ-ટ્રાન્ઝેક્શન એન્જિન.

તે `CREATE FUNCTION`, `CREATE PROCEDURE` અને ગુમનામ `DO` બ્લોકોને ઇન્ડેક્સવાળા IRમાં કમ્પાઇલ કરે છે અને સંબંધિત `hio` રિએક્ટર પર અમલમાં મૂકે છે; વેરિએબલ સ્લોટ્સ કમ્પાઇલ સમયે નંબરવાળા હોય છે અને રનટાઇમમાં સીધા `Vec<OwnedDatum>` ઇન્ડેક્સ દ્વારા વાંચવામાં આવે છે, નામની શોધ થતી નથી.

## ઉપયોગ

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

  // દરેક કોર માટે એક કેશ; હિટ થયા પછી કમ્પાઇલ કરેલ IR સીધું પુનઃપ્રયોજાય છે.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// વાસ્તવિક એક્ઝિક્યુટર prepare/executeને TiKV ટ્રાન્ઝેક્શન અને ડિરેક્ટરી સાથે જોડે છે.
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

## ક્ષમતાઓ

- પેરામીટર અને રિટર્ન: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, સ્કેલર, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- કન્ટ્રોલ ફ્લો: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ડાયનેમિક `EXECUTE ... USING`।
- અપવાદ: `EXCEPTION` ધરાવતા બ્લોકમાં પ્રવેશતી વખતે અંતર્નિહિત સેવપોઇન્ટ દબાવવામાં આવે છે; પકડ્યા પછી માત્ર આ બ્લોકમાં કરાયેલા લેખનો અને નવા પેસિમિસ્ટિક લૉક રોલબૅક થાય છે, સ્થાનિક ચલો જાળવી રાખવામાં આવે છે અને ટ્રાન્ઝેક્શન ફરીથી ઉપયોગમાં લઈ શકાય છે (`25P02`માં પ્રવેશ્યા વિના), તેમજ `GET STACKED DIAGNOSTICS` ભરવામાં આવે છે।
- ટ્રાન્ઝેક્શન નિયંત્રણ: માત્ર ટોચના સ્તરના બિન-પરમાણુ `CALL procedure()`ને જ `COMMIT`/`ROLLBACK`ની મંજૂરી છે; સ્પષ્ટ ટ્રાન્ઝેક્શન, સામાન્ય ફંક્શન, ટ્રિગર અને `EXCEPTION` બ્લોકની અંદરથી પાછા ફરતી વખતે `2D000` મળે છે। `COMMIT`ને પાર કરતા `FOR rec IN SELECT` કર્સર લૂપમાં પ્રવેશતાં જ મેટેરિયલાઇઝ થઈ જાય છે।
- `LANGUAGE sql` ઇનલાઇન વિશ્લેષણ: `InlineEligibility` સ્થિરતા, પુનરાવર્તિત મૂલ્યાંકન, `STRICT` સંરેખણ, `SECURITY DEFINER`, ફંક્શન-સ્તરીય `SET` અને પુનરાવર્તી કૉલ ચક્રની તપાસ કરે છે।

## અર્થવિજ્ઞાન

- `DECLARE ... CONSTANT`માં પ્રારંભિક મૂલ્ય હોવું જરૂરી છે; કોન્સ્ટન્ટને મૂલ્ય આપવાનો પ્રયાસ કમ્પાઇલ સમયે નકારી કાઢવામાં આવે છે; `NOT NULL` ચલમાં `NULL` લખતાં `22004` ત્રુટિ મળે છે।
- `GET CURRENT DIAGNOSTICS` માત્ર `ROW_COUNT` સ્વીકારે છે; `GET STACKED DIAGNOSTICS` અપવાદ-સંબંધિત ફિલ્ડો સ્વીકારે છે અને કોઈ સક્રિય હેન્ડલર ન હોય ત્યારે `0Z002` ત્રુટિ આપે છે।
- `AND` / `OR` SQLના ત્રણ-મૂલ્ય તર્ક મુજબ શોર્ટ-સર્કિટ થાય છે, તેથી `false AND expr`માં `expr`નું મૂલ્યાંકન થતું નથી।
- બ્લોકમાં પ્રવેશતી વખતે આ બ્લોકમાં જાહેર કરાયેલા સ્લોટ રીસેટ થાય છે; લૂપની અંદરના `DECLARE` બ્લોક દરેક ઇટરેશનમાં ખાલી ચલોથી શરૂઆત કરે છે।
- `END` ટૅગ બ્લોક અથવા લૂપના ટૅગ સાથે સુસંગત હોવો જોઈએ અને નેસ્ટેડ બ્લોકને અંતે સેમિકોલન હોવું જરૂરી છે।
- `OUT` પેરામીટર ધરાવતા `RETURNS SETOF record` ફંક્શન `RETURN NEXT;` વડે રો પાછા કરે છે; `OUT` પેરામીટર ધરાવતા સ્કેલર ફંક્શન અંત સુધી નિષ્પાદિત થાય પછી આઉટપુટ રો પાછા કરે છે।

## ડિઝાઇન

`PlSqlHost` એ શૂન્ય-ખર્ચવાળું `!Send` ટ્રેટ છે; કૉલ કરનાર એક જ કોરની અંદર સ્ટેટિક ડિસ્પેચ દ્વારા ઇનપુટ આપે છે। ઇન્ટરપ્રિટર માત્ર SQL ટેક્સ્ટ અને પેરામીટર હોસ્ટને સોંપે છે; એક્સપ્રેશનમાંના ફંક્શન કૉલ અને ટાઇપ કન્વર્ઝન પણ હોસ્ટ દ્વારા સંભાળવામાં આવે છે, તેથી અહીં ડિરેક્ટરી અને ટાઇપ I/O પર નિર્ભરતા નથી।

`LoweredRoutine` કમ્પાઇલ થયેલા પરિણામને `anydb_sql_vm` સુધી ઘટાડતું ફ્રોઝન એન્ટ્રી પોઇન્ટ છે: તે રૂટીનનું નામ અને શેર્ડ વર્ચ્યુઅલ મશીનનું એન્ટ્રી બ્લોક સાચવે છે, અને `run` PostgreSQLના એક્સપ્રેશન સેમેન્ટિક્સ અનુસાર કૉલ કરનારા કોર પર નિષ્પાદિત થાય છે। કમ્પાઇલ થયેલું રૂપ આગળ વધી શકે છે, જ્યારે કૉલ કરનાર માત્ર આ એક સિગ્નેચર પર નિર્ભર રહે છે।

`EXCEPTION`ના સેવપોઇન્ટની ઊંડાઈ `PlSqlHost::savepoint_depth` દ્વારા ઉપલબ્ધ કરાવવામાં આવે છે; ઊંડાઈ શૂન્યથી વધુ હોય ત્યારે `TableStore` ઑપ્ટિમિસ્ટિક `kv_flush` મુલતવી રાખે છે, જેથી ડિસ્ક પર લખાઈ ચૂકેલી કીઓ સ્થાનિક રીતે હટાવી ન શકાય તેવી સ્થિતિ ટાળી શકાય।

ફંક્શન કૅશ OID અથવા સોર્સ ટેક્સ્ટ હેશ દ્વારા ઇન્ડેક્સ કરાય છે અને ઇન્વેસિવ લિન્ક્ડ લિસ્ટ વડે LRU જાળવે છે; શોધ, પ્રાથમિકતા વધારવી અને બહાર કાઢવાની ક્રિયાઓ તમામ `O(1)` છે।
