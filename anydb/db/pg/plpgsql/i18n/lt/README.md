# anydb_plpgsql

PostgreSQL 19 PL/pgSQL kompiliatorius, interpretatorius ir išimčių padsandėlių variklis.

Jis kompiliuoja `CREATE FUNCTION`, `CREATE PROCEDURE` ir anoniškus `DO` blokus į indeksuotą IR, kuris vykdomas savininko `hio` reaktoriuje; kintamųjų vienetų numeriai priskiriami kompiliavimo metu, o vykdymo metu jie skaitomi tiesiog pagal indeksą per `Vec<OwnedDatum>`, be pavadinimo paieškos.

## Naudojimas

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

  // Viena kešė šerdžiai; esant atitikimui, sukompiluotas IR naudojamas tiesiogiai.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Tikrasis vykdytojas sujungia prepare/execute su TiKV sandėliais ir katalogu.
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

## Galimybės

- Parametrai ir grąžinamos reikšmės: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarinės reikšmės, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Valdymo srautas: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinaminis `EXECUTE ... USING`.
- Išimtys: įeinant bloką su `EXCEPTION` įtraukiama slapti saugomoji taška; po sugavimo atšaukiamos tik to bloke atlikti įrašai ir nauji pesimistiniai raktai, vietiniai kintamieji išlieka, sandėlis lieka naudojamas (neperėjus į `25P02`), o `GET STACKED DIAGNOSTICS` yra pripildomas.
- Transakcijų valdymas: tik aukščiausio lygio neatominiams `CALL procedure()` leidžiama `COMMIT`/`ROLLBACK`; eksplizitinės transakcijos, įprastos funkcijos, triggeriai ir `EXCEPTION` blokai grąžina `2D000`. `FOR rec IN SELECT`ursorys, apimantis `COMMIT`, materializuojamas, kai prasideda ciklas.
- `LANGUAGE sql` tiesioginė analizė: `InlineEligibility` tikrina nepastovumą, kartotinį vertinimą, `STRICT` atitikimą, `SECURITY DEFINER`, funkcijos lygio `SET` bei rekursyvius kvėsimų ciklus.

## Semantika

- `DECLARE ... CONSTANT` turi turėti pradinę reikšmę; priskyrimas konstantai atmetamas kompiliavimo metu; rašant `NULL` į `NOT NULL` kintamąjį sukeliamas `22004`.
- `GET CURRENT DIAGNOSTICS` priima tik `ROW_COUNT`; `GET STACKED DIAGNOSTICS` priima išimties laukus ir sukelia `0Z002`, kai nėra aktyvaus apdorotojo.
- `AND` / `OR` trumpina pagal SQL trijų reikšmių logiką, todėl `false AND expr` nevertina `expr`.
- Įėjus į bloką, atstatomi jame paskelbti laukai; `DECLARE` blokas ciklo viduje kiekvieno iteracijos metu prasideda tuščiais kintamaisiais.
- `END` etiketė turi atitikti jo bloko ar ciklo etiketę; įdėtieji blokai turi baigti kableliu.
- `RETURNS SETOF record` funkcija su `OUT` parametrais grąžina eilutes per `RETURN NEXT;`; skaliarinė funkcija su `OUT` parametrais grąžina išėjimo eilutę, kai vykdymas pasiekia pabaigą.

## Dizainas

`PlSqlHost` yra be papildomų sąnaudų `!Send` požymis; kviečiantys perduoda jį statiniu paleidimu vienoje šerdyje. Interpretatorius į šeimininką perduoda tik SQL tekstą ir parametrus, o funkcijų kvėsimai bei tipių konversijos reiškiniuose taip pat vyksta per šeimininką, todėl šis sluoksnis nepriklauso nuo katalogų ar tipų duomenų srauto.

`LoweredRoutine` yra užšalęs įėjimo taškas po kompiliuoto rezultato transformacijos į `anydb_sql_vm`: jame saomas procedūros vardas ir bendros virtualiosios mašinos įėjimo blokas, o `run` vykdomas kviečiojoje šerdyje su PostgreSQL reiškinių semantika. Kompiliavimo atstovavimas gali toliau tobulėti, o kviečiantys remiasi tik šia viena signatūra.

Išimties išsaugojimo taško gylis pateikiamas per `PlSqlHost::savepoint_depth`; kai gylis didesnis už nulį, `TableStore` atideda optimistinį `kv_flush`, kad išvengtų situacijos, kai jau išsaugoti raktai nebūtų galima lokaliai nuimti.

Funkcijų talpykla indeksuojama pagal OID arba šaltinio teksto laidą ir laiko LRU sąrašą per įterptinį ryšiuo sąrašą; paieškos, aukštinimai ir pašalinimai yra `O(1)`.
