# anydb_plpgsql

PostgreSQL 19નું PL/pgSQL કમ્પાઇલર, ઇન્ટરપ્રિટર અને એક્સેપ્શન સબ-ટ્રાન્ઝેક્શન એન્જિન.

તે `CREATE FUNCTION`, `CREATE PROCEDURE` અને ગુમનામ `DO` બ્લોકોને ઇન્ડેક્સયુક્ત મધ્યવર્તી રજૂઆત (IR)માં કમ્પાઇલ કરે છે, જે IR તેના સંબંધિત `hio` રિએક્ટર પર ચાલે છે; ચલ સ્લોટ કમ્પાઇલ સમયે નંબરવાળા થાય છે અને રનટાઇમે `Vec<OwnedDatum>` દ્વારા સીધા ઇન્ડેક્સ મુજબ વાંચવામાં આવે છે, નામ શોધની જરૂર પડતી નથી.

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

  // દરેક કોર માટે એક કૅશ; હિટ થતાં કમ્પાઇલ થયેલ IRનો સીધો પુનઃઉપયોગ થાય છે.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// વાસ્તવિક એક્ઝિક્યુટર `prepare/execute`ને TiKV ટ્રાન્ઝેક્શન અને ડિરેક્ટરી સાથે જોડે છે.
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

## સુવિધાઓ

- પેરામીટર અને રિટર્ન મૂલ્યો: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, સ્કેલર, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- કંટ્રોલ ફ્લો: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ડાયનેમિક `EXECUTE ... USING`.
- એક્સેપ્શન સંભાળ: `EXCEPTION` ધરાવતા બ્લોકમાં પ્રવેશતાં અંતર્નિહિત સેવપોઇન્ટ પુશ થાય છે; પકડ્યા પછી, માત્ર તે બ્લોકમાં થયેલા લખાણ સંચાલનો અને નવા પેસિમિસ્ટિક લૉક્સ જ રોલબૅક થાય છે, સ્થાનિક ચલો જાળવી રાખવામાં આવે છે, ટ્રાન્ઝેક્શન ઉપલબ્ધ રહે છે (`25P02` સ્થિતિમાં નથી જતું), અને `GET STACKED DIAGNOSTICS` ભરવામાં આવે છે.
- ટ્રાન્ઝેક્શન નિયંત્રણ: માત્ર ટોચ-સ્તરના બિન-પરમાણુ `CALL procedure()`ને જ `COMMIT`/`ROLLBACK`ની મંજૂરી છે; સ્પષ્ટ ટ્રાન્ઝેક્શનો, સામાન્ય ફંક્શનો, ટ્રિગરો અને `EXCEPTION` બ્લોકો તમામ `2D000` પાછા આપે છે. `COMMIT`ને વટાવતા `FOR rec IN SELECT` કર્સર લૂપ શરૂ થતાં જ મેટેરિયલાઇઝ થાય છે.
- `LANGUAGE sql` ઇન્લાઇન વિશ્લેષણ: `InlineEligibility` વલિયતા, પુનરાવર્તિત મૂલ્યાંકન, `STRICT` સંરેખણ, `SECURITY DEFINER`, ફંક્શન-સ્તર `SET` અને પુનરાવર્તી કૉલ વર્તુળની તપાસ કરે છે.

## અર્થશાસ્ત્ર

- `DECLARE ... CONSTANT`ને પ્રારંભિક મૂલ્ય હોવું જરૂરી છે; કોન્સ્ટન્ટને મૂલ્ય આપવાના પ્રયાસો કમ્પાઇલ સમયે નકારી કાઢવામાં આવે છે; `NOT NULL` ચલમાં `NULL` લખવાથી `22004` ટ્રિગર થાય છે.
- `GET CURRENT DIAGNOSTICS` માત્ર `ROW_COUNT` સ્વીકારે છે; `GET STACKED DIAGNOSTICS` એક્સેપ્શન ફિલ્ડ્સ સ્વીકારે છે અને કોઈ સક્રિય પ્રોસેસર ન હોય ત્યારે `0Z002` પાડે છે.
- `AND` / `OR` SQLના ત્રિ-મૂલ્ય તર્ક મુજબ શોર્ટ-સર્કિટ મૂલ્યાંકન કરે છે, તેથી `false AND expr`માં `expr`નું મૂલ્યાંકન થતું નથી.
- બ્લોકમાં પ્રવેશતાં તેના જાહેર કરાયેલા ચલ સ્લોટ્સ રીસેટ થાય છે; લૂપની અંદરના `DECLARE` બ્લોકના ચલો દરેક ઇટરેશનની શરૂઆતે ખાલી હોય છે.
- `END` ટૅગ તેના બ્લોક અથવા લૂપના ટૅગ સાથે મેળ ખાવો જોઈએ; નેસ્ટેડ બ્લોકો અંતે સેમિકોલન હોવા જોઈએ.
- `OUT` પેરામીટર ધરાવતું `RETURNS SETOF record` ફંક્શન `RETURN NEXT;` દ્વારા રો પાછા આપે છે; `OUT` પેરામીટર ધરાવતું સ્કેલર ફંક્શન એક્ઝિક્યુશન તેના અંતે પહોંચતાં આઉટપુટ રો પાછા આપે છે.

## ડિઝાઇન

`PlSqlHost` એ શૂન્ય-ઓવરહેડ ધરાવતું `!Send` ટ્રેટ છે; કૉલર એક જ કોરની અંદર સ્ટેટિક ડિસ્પેચ દ્વારા તેને પાસ કરે છે. ઇન્ટરપ્રિટર માત્ર SQL ટેક્સ્ટ અને પેરામીટર હોસ્ટને પાસ કરે છે; એક્સપ્રેશનમાં ફંક્શન કૉલ અને ટાઇપ કન્વર્ઝન પણ હોસ્ટ દ્વારા પૂર્ણ થાય છે, તેથી આ સ્તર ડિરેક્ટરી અથવા ટાઇપ I/O પર નિર્ભર રહેતું નથી.

`LoweredRoutine` એ કમ્પાઇલ આઉટપુટને `anydb_sql_vm` સુધી લોઅર કર્યા પછીનું ફ્રોઝન એન્ટ્રી પોઇન્ટ છે: તે રૂટીનનું નામ અને શેર્ડ વર્ચ્યુઅલ મશીનનું એન્ટ્રી બ્લોક સંગ્રહિત કરે છે, અને `run` કૉલ કરનાર કોર પર PostgreSQL એક્સપ્રેશન સેમેન્ટિક્સ મુજબ એક્ઝિક્યુટ થાય છે. કમ્પાઇલ રજૂઆત આગળ વધુ વિકસી શકે છે, જ્યારે કૉલર માત્ર આ એક જ સિગ્નેચર પર નિર્ભર રહે છે.

`EXCEPTION`ના સેવપોઇન્ટ ડીપ્થને `PlSqlHost::savepoint_depth` દ્વારા ઉપલબ્ધ કરાવવામાં આવે છે; ડીપ્થ શૂન્યથી વધુ હોય ત્યારે `TableStore` ઑપ્ટિમિસ્ટિક `kv_flush`ને મુલતવી રાખે છે, જેથી પહેલેથી પરસિસ્ટન્ટ કરાયેલી કીઓ સ્થાનિક રીતે પોપ કરી શકાય તેમ ન રહે.

ફંક્શન કૅશને OID અથવા સોર્સ ટેક્સ્ટ હેશ મુજબ ઇન્ડેક્સ કરવામાં આવે છે અને ઇન્વેસિવ લિંક્ડ લિસ્ટ દ્વારા LRU લિસ્ટ જાળવવામાં આવે છે; શોધ, અપગ્રેડ અને ઇવિક્શન તમામ `O(1)` છે.
