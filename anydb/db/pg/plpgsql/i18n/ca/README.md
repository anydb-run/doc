# anydb_plpgsql

Compilador, intèrpret i motor de subsaccions d'excepcions de PL/pgSQL per a PostgreSQL 19.

Compila `CREATE FUNCTION`, `CREATE PROCEDURE` i els blocs anònims `DO` en IR indexat, que s'executa al reactor `hio` corresponent; les ranures de variables se numeren en temps de compilació i, en temps d'execució, es llegeixen directament per índex amb `Vec<OwnedDatum>`, sense cerca per nom.

## Ús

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

  // Un cau per nucli; després d'un encert, es reutilitza directament l'IR ja compilat.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// L'executor real connecta prepare/execute a les transaccions i al catàleg de TiKV.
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

## Capacitats

- Paràmetres i retorn: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, escalars, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Flux de control: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinàmic.
- Excepcions: en entrar en un bloc amb `EXCEPTION`, s'apila un punt de guardat implícit; després de capturar, només es revoca l'escriptura i els bloquejos pessimistes nous d'aquest bloc, les variables locals es conserven i la transacció torna a estar disponible (sense entrar en `25P02`), i es completa `GET STACKED DIAGNOSTICS`.
- Control de transaccions: només un `CALL procedure()` no atòmic al nivell superior permet `COMMIT`/`ROLLBACK`; dins d'una transacció explícita, una funció ordinària, un desencadenador o un bloc `EXCEPTION` es retorna `2D000`. Els cursors de `FOR rec IN SELECT` que travessen un `COMMIT` ja queden materialitzats en entrar al bucle.
- Anàlisi en línia de `LANGUAGE sql`: `InlineEligibility` comprova la mutabilitat, la reavaluació, l'alineació `STRICT`, `SECURITY DEFINER`, els `SET` a nivell de funció i els bucles de crides recursives.

## Semàntica

- `DECLARE ... CONSTANT` ha d'incloure un valor inicial; les assignacions a constants es rebutgen en temps de compilació; escriure `NULL` en una variable `NOT NULL` genera `22004`.
- `GET CURRENT DIAGNOSTICS` només accepta `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accepta camps d'excepció i, si no hi ha cap processador actiu, genera `0Z002`.
- `AND` / `OR` fan curtcircuit segons la lògica de tres valors de SQL; per tant, `false AND expr` no avalua `expr`.
- En entrar en un bloc, es reinicialitzen les ranures declarades en aquest bloc; cada iteració d'un bloc `DECLARE` dins d'un bucle comença amb variables buides.
- L'etiqueta `END` ha de coincidir amb l'etiqueta del bloc o del bucle, i els blocs anidats s'han de tancar amb un punt i coma.
- Una funció `RETURNS SETOF record` amb paràmetres `OUT` retorna files mitjançant `RETURN NEXT;`; una funció escalar amb paràmetres `OUT` retorna la fila de sortida en arribar al final de l'execució.

## Disseny

`PlSqlHost` és un trait `!Send` sense sobrecàrrega; el cridant el transmet mitjançant distribució estàtica dins d'un únic nucli. L'intèrpret només lliura el text SQL i els paràmetres a l'amfitrió; les crides a funcions i les conversions de tipus dins de les expressions també passen per l'amfitrió, de manera que aquí no es depèn del catàleg ni de la E/S de tipus.

`LoweredRoutine` és l'entrada congelada en què es redueix el producte de la compilació per a `anydb_sql_vm`: conserva el nom de la rutina i el bloc d'entrada de la màquina virtual compartida, i `run` l'executa al nucli cridant amb la semàntica d'expressions de PostgreSQL. La representació compilada pot continuar evolucionant; el cridant només depèn d'aquesta signatura.

La profunditat del punt de guardat de `EXCEPTION` s'exposa mitjançant `PlSqlHost::savepoint_depth`; quan aquesta profunditat és superior a zero, `TableStore` ajorna `kv_flush` optimista per evitar que les claus ja persistides a disc no es puguin desfer localment.

El cau de funcions s'indexa per OID o per la hash del text font i fa servir una llista enllaçada intrusiva per mantenir LRU; la cerca, la promoció i l'expulsió són totes `O(1)`.
