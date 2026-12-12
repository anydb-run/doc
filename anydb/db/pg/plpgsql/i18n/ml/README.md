# anydb_plpgsql

PostgreSQL 19-ലെ PL/pgSQL കമ്പൈലർ, ഇന്റർപ്രിറ്റർ, എക്സെപ്ഷൻ സബ്ട്രാൻസാക്ഷൻ എഞ്ചിൻ.

`CREATE FUNCTION`, `CREATE PROCEDURE`, നാമരഹിത `DO` ബ്ലോക്കുകൾ എന്നിവയെ ഇൻഡെക്സുള്ള IR ആയി കമ്പൈൽ ചെയ്ത്, അവയുടെ `hio` റിയാക്ടറിൽ നിർവഹിക്കുന്നു; വേരിയബിൾ സ്ലോട്ടുകൾക്ക് കമ്പൈൽ സമയത്ത് നമ്പർ നൽകുകയും റൺടൈമിൽ `Vec<OwnedDatum>` ഇൻഡെക്സ് ഉപയോഗിച്ച് നേരിട്ട് വായിക്കുകയും ചെയ്യുന്നു, പേര് അന്വേഷണം നടത്തുന്നില്ല.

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

  // ഓരോ കോറിനും ഒരു കാഷ്; ഹിറ്റ് ആയാൽ കമ്പൈൽ ചെയ്ത IR നേരിട്ട് പുനഃപ്രയോജ
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// യഥാർത്ഥ എക്സിക്യൂട്ടർ prepare/execute-യെ TiKV ട്രാൻസാക്ഷനുകളിലേക്കും കാറ്റലോഗിലേക്കും ബന്ധിപ്പിക്കുന്നു.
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

## കഴിവുകൾ

- പാരാമീറ്ററുകളും മടക്കവും: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, സ്കാലർ, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- നിയന്ത്രണ പ്രവാഹം: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ഡൈനാമിക് `EXECUTE ... USING`.
- എക്സസൻ: `EXCEPTION` ഉള്ള ബ്ലോക്കിലേക്ക് പ്രവേശിക്കുമ്പോൾ ഇംപ്ലിസിറ്റ് സേവ്പോയിന്റ് സ്റ്റാക്കുചെയ്യുന്നു; പിടിച്ചെടുത്തതിനുശേഷം ആ ബ്ലോക്കിലെ എഴുത്തുകളും പുതിയ പെസിമിസ്റ്റിക് ലോക്കുകളും മാത്രം ബാക്ക്‌അൗട്ട് ചെയ്യുന്നു, ലോക്കൽ വേരിയബളുകൾ സംരക്ഷിക്കപ്പെടുന്നു, ട്രാൻസാക്ഷൻ റിക്വേരി ചെയ്യാം (`25P02`-ലേക്ക് പ്രവേശിക്കുന്നില്ല), `GET STACKED DIAGNOSTICS` പൂരിപ്പിക്കുന്നു.
- ട്രാൻസാക്ഷൻ നിയന്ത്രണം: ടോപ്പ്-ലെവൽ നോൺ-ആറ്റോമിക് `CALL procedure()`-ലേക്ക് മാത്രം `COMMIT`/`ROLLBACK` അനുവദിച്ചിരിക്കുന്നു; എക്സ്‌പ്ലിസിറ്റ് ട്രാൻസാക്ഷനുകൾ, സാധാരണ ഫംഗ്ഷനുകൾ, ട്രിഗ്ഗറുകളും `EXCEPTION` ബ്ലോക്കുകൾക്കുള്ളിലും `2D000` തിരിച്ചുനൽകുന്നു. `COMMIT`-നെ പിടിച്ചുകൊണ്ടുപോകുന്ന `FOR rec IN SELECT` കേഴ്സർ ലൂപ്പിലേക്ക് പ്രവേശിക്കുമ്പോൾ മെറ്റീരിയലൈസ്ഡ് ആയിരിക്കും.
- `LANGUAGE sql` ഇൻലൈൻ വിശകലനം: `InlineEligibility` മോറിലിബിലിറ്റി, ഡുപ്ലിക്കേറ്റ് ഇവാലുവേഷൻ, `STRICT` അലൈൻമെന്റ്, `SECURITY DEFINER`, ഫംഗ്ഷൻ-ലെവൽ `SET` എന്നിവയും റിക്യർസീവ് കോൾ റിംഗുകളും പരിശോധിക്കുന്നു.

## സെമാന്തിക്സ്

- `DECLARE ... CONSTANT`-ന് അനുബന്ധ ഇനീഷ്യൽ വാല്യു ആവശ്യമാണ്; കോൺസ്റ്റന്റിന് ഏറ്റെടുക്കൽ കമ്പൈലേഷൻ ഘട്ടത്തിൽ നിരസിക്കപ്പെടുന്നു; `NOT NULL` വേരിയബിളിലേക്ക് `NULL` എഴുതിയാൽ `22004` റിപ്പോർട്ട് ചെയ്യുന്നു.
- `GET CURRENT DIAGNOSTICS` `ROW_COUNT` മാത്രം അംഗീകരിക്കുന്നു; `GET STACKED DIAGNOSTICS` എക്സെപ്ഷൻ ഫീൽഡുകൾ അംഗീകരിക്കുന്നു, പ്രവർത്തനക്ഷമമായ ഹാൻഡ്ലർ ഇല്ലെങ്കിൽ `0Z002` റിപ്പോർട്ട് ചെയ്യുന്നു.
- `AND` / `OR` SQL ട്രൈ-വാല്യു ലോജിക്കിന്റെ ശോർട്ട്-സർക്കിറ്റ് പ്രകാരം പ്രവർത്തിക്കുന്നു, അതിനാൽ `false AND expr`-ൽ `expr` ഇവാലുവേറ്റ് ചെയ്തില്ല.
- ബ്ലോക്കിലേക്ക് പ്രവേശിക്കുമ്പോൾ ആ ബ്ലോക്ക് പ്രഖ്യാപിച്ച സ്ലോട്ടുകൾ റീസെറ്റ് ചെയ്യുന്നു, ലൂപ്പിനുള്ളിലെ `DECLARE` ബ്ലോക്ക് ഓരോ ഇടറേഷനും ശൂന്യമായ വേരിയബിളുകളോടെ ആരംഭിക്കുന്നു.
- `END` ലേബൽ ബ്ലോക്ക് അല്ലെങ്കിൽ ലൂപ്പ് ലേബലുമായി യോജിക്കണം, നെസ്റ്റഡ് ബ്ലോക്കുകൾ സെമികോളനുമായി അവസാനിപ്പിക്കണം.
- `OUT` പാരാമീറ്ററുകളോടുകൂടിയ `RETURNS SETOF record` ഫംഗ്ഷൻ `RETURN NEXT;` ഉപയോഗിച്ച് റോക്കുകൾ തിരിച്ചുനൽകുന്നു; `OUT` പാരാമീറ്ററുകളോടുകൂടിയ സ്കാലർ ഫംഗ്ഷൻ എക്സിക്യൂഷൻ അവസാനിക്കുമ്പോൾ ഔട്ട്പുട്ട് റോ തിരിച്ചുനൽകുന്നു.

## ഡിസൈൻ

`PlSqlHost` ട്രൂ-ഓവർഹെഡ് `!Send` ട്രെയിറ്റ് ആണ്, കോളർ ഏക കോറിനുള്ളിൽ സ്റ്റാറ്റിക് ഡിസ്പാച്ച് വഴി പാസ് ചെയ്യുന്നു. ഇന്റർപ്രെറ്റർ SQL ടെക്സ്റ്റും പാരാമീറ്ററുകളും ഹോസ്റ്റിന് മാത്രം കൈമാറുന്നു, എക്സ്പ്രഷനുകളിലെ ഫംഗ്ഷൻ കോളുകളും ടൈപ്പ് കോൺവേർഷനുകളും ഹോസ്റ്റ് വഴിയേ പോകുന്നു, അതിനാൽ ഇവിടെ ഡയറക്ടറി അല്ലെങ്കിൽ ടൈപ്പ് I/O-യിൽ ആധാരപ്പെട്ടിരിക്കുന്നില്ല.

`LoweredRoutine` കംപൈൽ ഓൺപുട്ടിനെ `anydb_sql_vm`-ലേക്ക് റഡ്യൂസ് ചെയ്ത ഫ്രീസ്ഡ് എൻട്രിപോയിന്റ് ആണ്: ഇത് റൂട്ടിൻ നാമത്തെയും ഷെയർഡ് വർച്വൽ മെഷീനിന്റെ എൻട്രി ബ്ലോക്കും സേവ് ചെയ്യുന്നു, `run` PostgreSQL എക്സ്പ്രഷൻ സെമാന്തിക്സ് പ്രകാരം കോളിംഗ് കോറിൽ എക്സിക്യൂട്ട് ചെയ്യുന്നു. കംപൈലേഷൻ റെപ്രസെന്റേഷൻ പുരോഗമിക്കാം, കോളർ ഈ ഒറ്റ സൈഗ്നേച്ചിനായേ ആധാരപ്പെടുന്നു.

`EXCEPTION`-ന്റെ സേവ്‌പോയിന്റ് ഡിപ്പ്ത്ത് `PlSqlHost::savepoint_depth` വഴി എക്സ്പോസ് ചെയ്യുന്നു; ഡിപ്പ്ത്ത് പൂജ്യത്തേക്കാൾ കൂടുതലാണെങ്കിൽ `TableStore` ഓപ്റ്റിമിസ്റ്റിക് `kv_flush` വൈകിക്കുന്നു, ഡിസ്ക്കിൽ പതിച്ച കീകളെ ലോക്കലിയിൽ പപ്പ് ചെയ്യാൻ കഴിയില്ലെന്ന് തടയുന്നു.

ഫംഗ്ഷൻ ക്യാഷ് OID അല്ലെങ്കിൽ സോഴ്സ് ടെക്സ്റ്റ് ഹാഷിൽ ഇൻഡക്സ് ചെയ്യുന്നു, ഇൻട്രൂസിവ് ലിസ്റ്റുകൾ ഉപയോഗിച്ച് LRU മെയിന്റൈൻ ചെയ്യുന്നു, ലൂക്ക്അപ്പ്, പ്രമോഷൻ, ഇവാക്ടേഷൻ എന്നിവയെല്ലാം `O(1)` ആണ്.
