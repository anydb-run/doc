# anydb_plpgsql

PostgreSQL 19 ની PL/pgSQL કંપાઇલર, ઇન્ટરપ્રીટર અને એક્સેપ્શન સબ-ટ્રાન્ઝેક્શન એન્જિન.

આ `CREATE FUNCTION`, `CREATE PROCEDURE` અને અનામ `DO` બ્લોક્સને ઇન્ડેક્સેડ IR માં કન્વર્ટ કરે છે, જે owner `hio` રીએક્ટર પર ચલાવાય છે; વેરિયબલ સ્લોટ્સ કોંપાઇલ ટાઇમ પર નંબરિંગ થાય છે અને રનટાઇમ પર `Vec<OwnedDatum>` દ્વારા સીધા ઇન્ડેક્સ વડે વાંચાય છે, કોઈ નામ લૂકઅપ વગર.

## વપરાશ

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

  // પ્રતિ કોર એક કેશ; હિટ પર, કંપાઇલ્ડ IR સીધું ફરી વપરાય છે.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// વાસ્તવિક એક્સિક્યુટર prepare/execute ને TiKV ટ્રાન્ઝેક્શન્સ અને કેટાલોગ સાથે જોડે છે.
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

- પેરામીટર્સ અને રિટર્ન્સ: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, સ્કેલર્સ, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- કંટ્રોલ ફ્લો: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ડાયનેમિક `EXECUTE ... USING`.
- એક્સેપ્શન્સ: `EXCEPTION` સાથે બ્લોકમાં પ્રવેશવાથી એક implicit savepoint push થાય છે; catch પછી, ફક્ત તે બ્લોકમાં થયેલ writes અને નવી pessimistic locks rollback થાય છે, local variables preserve થાય છે, transaction ઉપયોગી રહે છે (`25P02` માં પ્રવેશ્યા વિના), અને `GET STACKED DIAGNOSTICS` ભરાય છે.
- Transaction management: માત્ર ટોપ-લેવલ non-atomic `CALL procedure()` માં `COMMIT`/`ROLLBACK` માનેવામાં આવે છે; explicit transactions, સામાન્ય functions, triggers, અને `EXCEPTION` blocks માં `2D000` પરત થાય છે. `COMMIT` ને પાર કરતો `FOR rec IN SELECT` cursor, loop શરૂ થતાં materialize થાય છે.
- `LANGUAGE sql` inline analysis: `InlineEligibility` volatility, repeated evaluation, `STRICT` alignment, `SECURITY DEFINER`, function-level `SET`, અને recursive call cycles તપાસે છે.

## અર્થશાસ્ત્ર

- `DECLARE ... CONSTANT` માં પ્રારંભિક મૂલ્ય હોવું જરૂરી છે; constant માં value assign કરવા compile-time પર નકારવામાં આવે છે; `NOT NULL` variable માં `NULL` લખવાથી `22004` ઉંપડે છે.
- `GET CURRENT DIAGNOSTICS` માત્ર `ROW_COUNT` સ્વીકારે છે; `GET STACKED DIAGNOSTICS` exception fields સ્વીકારે છે અને કોઈ active handler ન હોય ત્યારે `0Z002` ઉંપડે છે.
- SQL three-valued logic પ્રમાણે `AND` / `OR` short-circuit થાય છે, તેથી `false AND expr` માં `expr` ની evaluation થતી નથી.
- Block માં પ્રવેશવાથી તે દ્વારા declared થયેલા slots reset થાય છે; loop ની અંદરનો `DECLARE` block દર iteration માં ખાલી variables સાથે શરૂ થાય છે.
- `END` label તેના block અથવા loop ની label સાથે મેચ થવી જરૂરી છે; nested blocks semicolon સાથે સમાપ્ત થવા જ જોઈએ.
- `OUT` parameters વાળો `RETURNS SETOF record` function rows ને `RETURN NEXT;` દ્વારા પરત કરે છે; `OUT` parameters વાળો scalar function, execution અંત સુધી પહોંચે ત્યારે output row પરત કરે છે.

## ડિઝાઇન

`PlSqlHost` zero-overhead `!Send` trait છે; callers તેને single core માં static dispatch દ્વારા પસાર કરે છે. Interpreter host પર માત્ર SQL text અને parameters hand કરે છે, અને expressions માં function calls અને type conversions પણ host દ્વારા જ ચાલે છે, તેથી આ layer catalogs કે type I/O પર આધાર રાખતું નથી.

`LoweredRoutine` compiled output ને `anydb_sql_vm` માં lower કર્યા બાદ frozen entry point છે: તે routine ના નામ અને shared virtual machine ના entry block ને store કરે છે, અને `run` calling core પર PostgreSQL expression semantics સાથે ચાલે છે. Compilation representation આગળ વધી શકે છે, જ્યારે callers માત્ર આ એક signature પર આધાર રાખે છે.

`EXCEPTION` માટેનું savepoint depth `PlSqlHost::savepoint_depth` દ્વારા expose થાય છે; depth શૂન્યથી વધુ હોય ત્યારે, `TableStore` optimistic `kv_flush` ને defer કરે છે જેથી already-persisted keys ને locally pop કરવા અશક્ય ન બને.

Function cache OID અથવા source-text hash દ્વારા indexed છે અને intrusive linked list દ્વારા LRU list maintain કરે છે; lookups, promotions, અને evictions બધા `O(1)` છે.
