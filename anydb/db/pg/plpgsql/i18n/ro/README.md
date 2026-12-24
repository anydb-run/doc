# anydb_plpgsql

Compilatorul, interpretorul și motorul de subtranzacții pentru excepții din PL/pgSQL al PostgreSQL 19.

Acesta compilează `CREATE FUNCTION`, `CREATE PROCEDURE` și blocurile anonime `DO` într-o reprezentare intermediară indexată (IR), care rulează pe reactorul `hio` aferent; sloturile de variabile sunt numerotate la compilare și, la rulare, sunt citite direct prin index folosind `Vec<OwnedDatum>`, fără căutare după nume.

## Utilizare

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

  // Un cache pentru fiecare nucleu; la o lovitură, IR-ul deja compilat este reutilizat direct.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Executorul real leagă prepare/execute de tranzacțiile și directorul TiKV.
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

## Caracteristici

- Parametri și valori returnate: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalare, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Flux de control: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinamic.
- Gestionarea excepțiilor: la intrarea într-un bloc cu `EXCEPTION` se adaugă un punct de salvare implicit; după capturare, se anulează doar operațiile de scriere și noile blocări pesimiste efectuate în interiorul acelui bloc, variabilele locale sunt păstrate, tranzacția rămâne disponibilă (fără a intra în starea `25P02`) și se completează `GET STACKED DIAGNOSTICS`.
- Controlul tranzacțiilor: doar `CALL procedure()` la nivel superior, neatomic, permite `COMMIT`/`ROLLBACK`; tranzacțiile explicite, funcțiile obișnuite, declanșatoarele și blocurile `EXCEPTION` returnează toate `2D000`. Un cursor `FOR rec IN SELECT` care traversează un `COMMIT` este materializat la începutul buclei.
- Analiză inline pentru `LANGUAGE sql`: `InlineEligibility` verifică mutabilitatea, reevaluarea, alinierea `STRICT`, `SECURITY DEFINER`, `SET` la nivel de funcție și buclele de apeluri recursive.

## Semantica

- `DECLARE ... CONSTANT` trebuie să aibă o valoare inițială; atribuirea unei valori unei constante este respinsă la compilare; scrierea `NULL` într-o variabilă `NOT NULL` declanșează `22004`.
- `GET CURRENT DIAGNOSTICS` acceptă doar `ROW_COUNT`; `GET STACKED DIAGNOSTICS` acceptă câmpuri de excepție și, în absența unui handler activ, aruncă `0Z002`.
- `AND` / `OR` respectă logica trivalentă a SQL pentru evaluarea scurtă, astfel încât `false AND expr` nu evaluează `expr`.
- La intrarea într-un bloc, sloturile de variabile declarate în acesta sunt resetate; într-un bloc `DECLARE` aflat într-o buclă, variabilele sunt goale la începutul fiecărei iterații.
- Eticheta `END` trebuie să corespundă etichetei blocului sau buclei în care se află; blocurile imbricate trebuie să se termine cu punct și virgulă.
- O funcție `RETURNS SETOF record` cu parametri `OUT` returnează rânduri prin `RETURN NEXT;`; o funcție scalară cu parametri `OUT` returnează rândul de ieșire la sfârșitul execuției.

## Proiectare

`PlSqlHost` este un trait `!Send` fără costuri suplimentare; apelantul îl transmite prin dispatch static în cadrul aceluiași nucleu. Interpretorul transmite gazdei doar textul SQL și parametrii; apelurile de funcții și conversiile de tip din expresii sunt, de asemenea, realizate prin intermediul gazdei, astfel încât acest strat nu depinde de director sau de I/O de tipuri.

`LoweredRoutine` este un punct de intrare înghețat, obținut prin reducerea rezultatului compilării la `anydb_sql_vm`: stochează numele rutinei și blocul de intrare al mașinii virtuale partajate, iar `run` îl execută pe nucleul de apelare folosind semantica expresiilor PostgreSQL. Reprezentarea compilată poate continua să evolueze, în timp ce apelantul se bazează doar pe această singură semnătură.

Adâncimea punctelor de salvare ale `EXCEPTION` este expusă prin `PlSqlHost::savepoint_depth`; atunci când adâncimea este mai mare decât zero, `TableStore` amână `kv_flush` optimist, pentru a evita ca cheile deja persistate să nu mai poată fi eliminate local.

Cache-ul de funcții este indexat după OID sau după hash-ul textului sursă și menține o listă LRU printr-o listă înlănțuită intruzivă; căutarea, promovarea și eliminarea sunt toate `O(1)`.
