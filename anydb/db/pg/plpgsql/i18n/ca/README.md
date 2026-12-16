# anydb_plpgsql

Compilador, interpretador i motor de subtransaccions d'excepcions de PL/pgSQL de PostgreSQL 19.

Compila els blocs `CREATE FUNCTION`, `CREATE PROCEDURE` i els blocs `DO` anònims en IR indexada, que s'executa al reactiv `hio` propietari; els emplazaments de variables es numeren en temps de compilació i es llegeixen directament per índex mitjançant `Vec<OwnedDatum>` en temps d'execució, sense cerca de noms.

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

  // Una memòria cau per nucli; en cas de coincidència, la IR compilada es reutilitza directament.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// L'executor real connecta prepare/execute amb les transaccions de TiKV i el catàleg.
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
- Flux de control: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, execució dinàmica amb `EXECUTE ... USING`.
- Excepcions: entrar en un bloc amb `EXCEPTION` empeny un punt de conservació implícit; després d'una captura, només s'inverteixen les escriptures i els nous bloquejos pessimistes fets en aquell bloc, les variables locals es conserven, la transacció continua sent utilitzable (sense entrar en `25P02`) i s'omple `GET STACKED DIAGNOSTICS`.
- Control de transaccions: només l'ordre `CALL procedure()` de més alt nivell no atòmica permet `COMMIT`/`ROLLBACK`; les transaccions explícites, les funcions ordinàries, els triggers i els blocs `EXCEPTION` retornen `2D000`. Un cursor `FOR rec IN SELECT` que abasta un `COMMIT` es materialitza quan comença el bucle.
- Anàlisi en línia de `LANGUAGE sql`: `InlineEligibility` comprova la volatilitat, l'avaluació repetida, l'alineació de `STRICT`, `SECURITY DEFINER`, `SET` a nivell de funció i els cicles de crida recursiva.

## Semàntica

- `DECLARE ... CONSTANT` ha de tenir un valor inicial; l'assignació a una constant es rebutja en temps de compilació; escriure `NULL` en una variable `NOT NULL` genera l'error `22004`.
- `GET CURRENT DIAGNOSTICS` només accepta `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accepta els camps d'excepcions i genera l'error `0Z002` quan no hi ha cap gestor actiu.
- `AND` / `OR` fan una avaluació per curt-circuit segons la lògica de tres valors de SQL, de manera que `false AND expr` no avaluació `expr`.
- Entrar en un bloc reinicia els slots que va declarar; un bloc `DECLARE` dins d'un bucle comença amb variables buides en cada iteració.
- L'etiqueta `END` ha de coincidir amb l'etiqueta del seu bloc o bucle; els blocs imbricats han de finalitzar amb un punt i coma.
- Una funció `RETURNS SETOF record` amb paràmetres `OUT` retorna files mitjançant `RETURN NEXT;`; una funció escalar amb paràmetres `OUT` retorna la fila de sortida quan l'execució arriba al final.

## Disseny

`PlSqlHost` és un trait `!Send` sense sobrecàrrega; els cridants el passen mitjançant despaitxament estàtic dins d'un sol nucli. L'interpretador només lliura el text SQL i els paràmetres a l'amfitrió, i les crides de funcions i les conversions de tipus en les expressions també passen per l'amfitrió, de manera que aquesta capa no depèn dels catàlegs ni de l'E/S de tipus.

`LoweredRoutine` és el punt d'entrada congelat després de baixar la sortida compilada a `anydb_sql_vm`: emmagatzema el nom de la rutina i el bloc d'entrada de la màquina virtual compartida, i `run` s'executa al nucli que la crida amb la semàntica d'expressions de PostgreSQL. La representació de la compilació pot continuar evolucionant, mentre que els cridants només depenen d'aquesta única signatura.

La profunditat del punt de conservació per a `EXCEPTION` s'exposa mitjançant `PlSqlHost::savepoint_depth`; quan la profunditat és superior a zero, `TableStore` difereix el `kv_flush` optimista per evitar que les claus ja persistides esdevinguin impossibles d'extreure localment.

La memòria cau de funcions s'indexa per OID o per empremta hash del text font i manté una llista LRU mitjançant una llista lligada intrusiva; les cerques, les promocions i les eviccions són totes `O(1)`.
