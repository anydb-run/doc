# anydb_plpgsql

Compilador, intérprete e motor de subtransaccións de excepcións de PL/pgSQL de PostgreSQL 19.

Compila bloques `CREATE FUNCTION`, `CREATE PROCEDURE` e `DO` anónimos nun IR indexado, que se executa no reactor `hio` propietario; os slot de variables son numerados en tempo de compilación e léense directamente por índice vía `Vec<OwnedDatum>` en tempo de execución, sen busca por nome.

## Uso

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

  // Unha caché por núcleo; nunha coincidencia, o IR compilado reútase directamente.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// O executor real conecta prepare/execute coas transaccións de TiKV e co catálogo.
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

## Capacidades

- Parámetros e retornos: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, escalares, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Fluxo de control: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinámica.
- Excepcións: ao entrar nun bloque con `EXCEPTION`, púxase un punto de salvamento implícito; despois de capturar a excepción, só se anulan as escrituras e os novos bloqueos pesimistas feitos nese bloque, consérvanse as variables locais, a transacción permanece usable (sen entrar en `25P02`) e `GET STACKED DIAGNOSTICS` queda poboado.
- Control de transaccións: só o `CALL procedure()` de nivel superior non atómico permite `COMMIT`/`ROLLBACK`; as transaccións explícitas, as funcións ordinarias, os disparadores e os bloques `EXCEPTION` devolven `2D000`. Un cursor `FOR rec IN SELECT` que abrangue un `COMMIT` materialízase cando comeza o bucle.
- Análise en liña de `LANGUAGE sql`: `InlineEligibility` comproba a volatilidade, a avalación reiterada, o axuste de `STRICT`, `SECURITY DEFINER`, o `SET` a nivel de función e os ciclos de chamada recursiva.

## Semántica

- `DECLARE ... CONSTANT` ten que ter un valor inicial; a asignación a unha constante rexeitase en tempo de compilación; escribir `NULL` nunha variable `NOT NULL` xera `22004`.
- `GET CURRENT DIAGNOSTICS` acepta só `ROW_COUNT`; `GET STACKED DIAGNOSTICS` acepta campos de excepción e xera `0Z002` cando non existe un manexador activo.
- `AND` / `OR` aplican cortocircuíto segundo a lóxica de tres valores de SQL, de modo que `false AND expr` non avala `expr`.
- Entrar nun bloque restablece os slots que declarou; un bloque `DECLARE` dentro dun bucle comeza con variables baleiras en cada iteración.
- Unha etiqueta `END` ten que coincidir coa etiqueta do seu bloque ou bucle; os bloques aninados teñen que rematar cun punto e coma.
- Unha función `RETURNS SETOF record` con parámetros `OUT` devolve filas mediante `RETURN NEXT;`; unha función escalar con parámetros `OUT` devolve a fila de saída cando a execución chega ao final.

## Deseño

`PlSqlHost` é un trait de sobrecarga nula `!Send`; os chamadores pásano mediante despacho estático nun único núcleo. O interpretador só lle pasa ao anfitrión texto SQL e parámetros, e as chamadas a funcións e as conversións de tipo en expresións tamén pasan polo anfitrión, polo que esta capa non depende de catálogos nin de E/S de tipos.

`LoweredRoutine` é o punto de entrada conxelado despois de baixar a saída compilada a `anydb_sql_vm`: garda o nome da rutina e o bloque de entrada da máquina virtual compartida, e `run` execútase no núcleo chamador cunha semántica de expresións de PostgreSQL. A representación da compilación pode seguir evolucionando, mentres que os chamadores só dependen desta única sinatura.

A profundidade do punto de salvamento para `EXCEPTION` expóñese mediante `PlSqlHost::savepoint_depth`; cando a profundidade é maior que cero, `TableStore` adela o `kv_flush` optimista para evitar que as chaves xa persistidas sexan imposibles de retirar a nivel local.

A caché de funcións está indexada por OID ou hash do texto de orixe e mantén unha lista LRU mediante unha lista enlazada intrusiva; as buscas, promocións e expulsións son todas `O(1)`.
