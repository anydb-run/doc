# anydb_plpgsql

PostgreSQL 19-ലെ PL/pgSQL കമ്പൈലർ, ഇന്റർപ്രിറ്ററും എക്സെപ്ഷൻ സബ്ട്രാൻസാക്ഷൻ എഞ്ചിനും.

`CREATE FUNCTION`, `CREATE PROCEDURE` എന്നിവയും നാമരഹിത `DO` ബ്ലോക്കുകളും ഇത് ഇൻഡെക്സ് ചെയ്ത ഇടനില പ്രതിനിധാനമായി (IR) കമ്പൈൽ ചെയ്യുന്നു; ആ IR അതിന്റെ സ്വന്തം `hio` റിയാക്ടറിൽ പ്രവർത്തിക്കുന്നു. കമ്പൈൽ സമയത്ത് വേരിയബിൾ സ്ലോട്ടുകൾക്ക് നമ്പർ നൽകുന്നതിനാൽ, റൺടൈമിൽ പേര് തിരയാതെ `Vec<OwnedDatum>` ഉപയോഗിച്ച് ഇൻഡെക്സ് പ്രകാരം നേരിട്ട് വായിക്കാം.

## ഉപയോഗം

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

  // ഓരോ കോറിനും ഒരു കാഷ്; ഹിറ്റ് ആയാൽ കമ്പൈൽ ചെയ്ത IR നേരിട്ട് പുനഃപ്രയോജനപ്പെടുത്തും.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// യഥാർഥ എക്സിക്യൂട്ടർ prepare/execute എന്നിവ TiKV ട്രാൻസാക്ഷനും ഡയറക്ടറിയുമായി ബന്ധിപ്പിക്കും.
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

## സവിശേഷതകൾ

- പരാമീറ്ററുകളും മടക്കം മൂല്യങ്ങളും: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, സ്കെയ്ലർ, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- കൺട്രോൾ ഫ്ലോ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ഡൈനാമിക് `EXECUTE ... USING`.
- എക്സെപ്ഷൻ കൈകാര്യം: `EXCEPTION` ഉള്ള ബ്ലോക്കിൽ പ്രവേശിക്കുമ്പോൾ അന്തർലീന സേവ്‌പോയിന്റ് പുഷ് ചെയ്യും; പിടിച്ചെടുത്ത ശേഷം, ആ ബ്ലോക്കിനുള്ളിൽ നടപ്പാക്കിയ എഴുത്തുകളും പുതിയ പെസിമിസ്റ്റിക് ലോക്കളും മാത്രം റോൾബാക്ക് ചെയ്യും, ലോക്കൽ വേരിയബിളുകൾ സംരക്ഷിക്കപ്പെടുകയും ട്രാൻസാക്ഷൻ ഉപയോഗയോഗ്യമായി തുടരുകയും ചെയ്യും (`25P02` സ്ഥിതിയിലേക്ക് പോകില്ല), കൂടാതെ `GET STACKED DIAGNOSTICS` നിറയ്ക്കുകയും ചെയ്യും.
- ട്രാൻസാക്ഷൻ നിയന്ത്രണം: ടോപ്പ്-ലെവലിലെ അറ്റോമികമല്ലാത്ത `CALL procedure()` മാത്രമേ `COMMIT`/`ROLLBACK` അനുവദിക്കൂ; എക്സ്പ്ലിസിറ്റ് ട്രാൻസാക്ഷനുകളും സാധാരണ ഫങ്ഷനുകളും ട്രിഗറുകളും `EXCEPTION` ബ്ലോക്കുകളും എല്ലാം `2D000` തിരികെ നൽകും. `COMMIT`-നെ കടന്നുള്ള `FOR rec IN SELECT` കർസർ, ലൂപ്പ് തുടങ്ങുമ്പോൾ മെറ്റീരിയലൈസ് ചെയ്യപ്പെടും.
- `LANGUAGE sql` ഇൻലൈൻ വിശകലനം: `InlineEligibility` വൈവിധ്യം, ആവർത്തിത മൂല്യനിർണയം, `STRICT` അലൈൻമെന്റ്, `SECURITY DEFINER`, ഫങ്ഷൻ-ലെവൽ `SET` എന്നിവയും റിക്ഴുസീവ് കോൾ ചക്രങ്ങളും പരിശോധിക്കും.

## സെമന്തിക്സ്

- `DECLARE ... CONSTANT`-ന് ഒരു പ്രാരംഭ മൂല്യം നിർബന്ധമാണ്; കോൺസ്റ്റന്റുകൾക്ക് മൂല്യം നൽകുന്നത് കമ്പൈൽ സമയത്ത് നിരസിക്കും; `NOT NULL` വേരിയബിളിൽ `NULL` എഴുതുന്നത് `22004` ഉണ്ടാക്കും.
- `GET CURRENT DIAGNOSTICS`-ന് `ROW_COUNT` മാത്രമേ സ്വീകരിക്കാനാകൂ; `GET STACKED DIAGNOSTICS` എക്സെപ്ഷൻ ഫീൽഡുകൾ സ്വീകരിക്കും, സജീവ പ്രോസസർ ഇല്ലെങ്കിൽ `0Z002` പുറപ്പെടുവിക്കും.
- `AND` / `OR` എന്നിവ SQL-ന്റെ ത്രിമൂല്യ ലോജിക് പിന്തുടർന്ന് ഷോർട്ട്-സർക്യൂട്ട് മൂല്യനിർണയം നടത്തുന്നതിനാൽ, `false AND expr` എന്നത് `expr`-ന് മൂല്യം നിർണയിക്കില്ല.
- ബ്ലോക്കിൽ പ്രവേശിക്കുമ്പോൾ അതിൽ പ്രഖ്യാപിച്ച വേരിയബിൾ സ്ലോട്ടുകൾ റീസെറ്റ് ചെയ്യും; ലൂപ്പിനുള്ളിലെ `DECLARE` ബ്ലോക്കിലെ വേരിയബിളുകൾ ഓരോ ഇറ്ററേഷനും തുടങ്ങുമ്പോൾ ശൂന്യമായിരിക്കും.
- `END` ടാഗ് അത് സ്ഥിതിചെയ്യുന്ന ബ്ലോക്കിന്റെയോ ലൂപ്പിന്റെയോ ടാഗുമായി പൊരുത്തപ്പെടണം; നെസ്റ്റഡ് ബ്ലോക്കുകൾ സെമികോളൺ ഉപയോഗിച്ച് അവസാനിപ്പിക്കണം.
- `OUT` പരാമീറ്ററുകളുള്ള `RETURNS SETOF record` ഫങ്ഷൻ `RETURN NEXT;` വഴി റോക്കുകൾ തിരികെ നൽകും; `OUT` പരാമീറ്ററുകളുള്ള സ്കെയ്ലർ ഫങ്ഷൻ പ്രവർത്തനം അവസാനിക്കുമ്പോൾ ഔട്ട്പുട്ട് റോ തിരികെ നൽകും.

## ഡിസൈൻ

`PlSqlHost` എന്നത് ഷൂൻ-ഓവർഹെഡുള്ള `!Send` ട്രെയിറ്റാണ്; കോളർ ഒരൊറ്റ കോറിനുള്ളിൽ സ്റ്റാറ്റിക് ഡിസ്പാച്ച് വഴി ഇത് കൈമാറും. ഇന്റർപ്രിറ്റർ SQL ടെക്സ്റ്റും പരാമീറ്ററുകളും മാത്രമാണ് ഹോസ്റ്റിലേക്ക് കൈമാറുന്നത്; എക്സ്പ്രഷനുകളിലെ ഫങ്ഷൻ കോളുകളും ടൈപ്പ് കൺവേർഷനുകളും ഹോസ്റ്റിലൂടെ തന്നെ പൂർത്തിയാക്കുന്നതിനാൽ, ഈ പാളിക്ക് ഡയറക്ടറിയോ ടൈപ്പ് I/Oയോ ആവശ്യമില്ല.

`LoweredRoutine` എന്നത് കമ്പൈൽ ഔട്ട്പുട്ട് `anydb_sql_vm`-ലേക്ക് ലോയർ ചെയ്ത ശേഷമുള്ള ഫ്രോസൺ എൻട്രി പോയിന്റാണ്: ഇത് റൂട്ടീനിന്റെ പേരും ഷെയർഡ് വെർച്വൽ മെഷീനിന്റെ എൻട്രി ബ്ലോക്കും സൂക്ഷിക്കുന്നു; `run` കോളിംഗ് കോറിൽ PostgreSQL എക്സ്പ്രഷൻ സെമാന്റിക്സ് അനുസരിച്ച് പ്രവർത്തിക്കുന്നു. കമ്പൈൽ പ്രതിനിധാനം തുടർന്നും വികസിപ്പിക്കാവുന്നതാണ്, കോളർ ഈ ഒരൊറ്റ സിഗ്നേച്ചർ മാത്രം ആശ്രയിക്കുന്നു.

`EXCEPTION`-ന്റെ സേവ്‌പോയിന്റ് ആഴം `PlSqlHost::savepoint_depth` വഴി ലഭ്യമാക്കുന്നു; ആഴം പൂജ്യത്തിൽ കൂടുമ്പോൾ, അൽറെഡി പെർസിസ്റ്റ് ചെയ്ത കീകൾക്ക് ലോക്കലായി പോപ്പ് ചെയ്യാനാകാതിരിക്കാൻ `TableStore` ഓപ്റ്റിമിസ്റ്റിക് `kv_flush` വൈകിപ്പിക്കും.

ഫങ്ഷൻ കാഷ് OID അല്ലെങ്കിൽ സോഴ്‌സ് ടെക്സ്റ്റ് ഹാഷ് അനുസരിച്ച് ഇൻഡെക്സ് ചെയ്യപ്പെടുകയും ഇൻട്രൂസീവ് ലിങ്ക്ഡ് ലിസ്റ്റ് ഉപയോഗിച്ച് LRU ലിസ്റ്റ് നിലനിർത്തപ്പെടുകയും ചെയ്യുന്നു; ലുക്ക്അപ്പ്, പ്രമോഷൻ, എവിക്കട് എന്നിവയെല്ലാം `O(1)` ആണ്.
