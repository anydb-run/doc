# anydb_plpgsql

El compilador, el intérprete y el motor de subtransacciones de excepción de PL/pgSQL en PostgreSQL 19.

Compila `CREATE FUNCTION`, `CREATE PROCEDURE` y bloques anónimos `DO` en una representación intermedia (IR) indexada; dicha IR se ejecuta en el reactor `hio` al que pertenece. Las ranuras de variables se numeran en tiempo de compilación y, durante la ejecución, se leen directamente por índice mediante `Vec<OwnedDatum>`, sin necesidad de búsqueda por nombre.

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

  // Un caché por núcleo; en caso de acierto, se reutiliza directamente el IR ya compilado.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// El ejecutor real conecta prepare/execute con las transacciones y el catálogo de TiKV.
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

## Características

- Parámetros y valores de retorno: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, escalares, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT` y `RETURN QUERY`.
- Control de flujo: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinámico.
- Manejo de excepciones: al entrar en un bloque con `EXCEPTION`, se empuja un punto de guardado implícito; tras la captura, solo se revierten las escrituras y los bloqueos pesimistas nuevos ejecutados dentro de ese bloque; las variables locales se conservan y la transacción permanece disponible (sin entrar en el estado `25P02`), y se rellenan los campos de `GET STACKED DIAGNOSTICS`.
- Control de transacciones: solo `CALL procedure()` no atómico en el nivel superior permite `COMMIT`/`ROLLBACK`; las transacciones explícitas, las funciones ordinarias, los disparadores y los bloques `EXCEPTION` devuelven `2D000`. Los cursores `FOR rec IN SELECT` que atraviesan un `COMMIT` se materializan al inicio del bucle.
- Análisis en línea de `LANGUAGE sql`: `InlineEligibility` comprueba la mutabilidad, la reevaluación, la compatibilidad con `STRICT`, `SECURITY DEFINER`, los `SET` a nivel de función y los ciclos de llamadas recursivas.

## Semántica

- `DECLARE ... CONSTANT` debe tener un valor inicial; las asignaciones a constantes se rechazan en tiempo de compilación; escribir `NULL` en una variable `NOT NULL` genera `22004`.
- `GET CURRENT DIAGNOSTICS` solo acepta `ROW_COUNT`; `GET STACKED DIAGNOSTICS` acepta campos de excepción y, si no hay ningún procesador activo, lanza `0Z002`.
- `AND` / `OR` aplican la lógica de tres valores de SQL para la evaluación de cortocircuito; por tanto, `false AND expr` no evalúa `expr`.
- Al entrar en un bloque, se reinician las ranuras de variables declaradas en él; en los bloques `DECLARE` dentro de un bucle, las variables quedan vacías al comienzo de cada iteración.
- La etiqueta `END` debe coincidir con la etiqueta del bloque o bucle en el que se encuentra; los bloques anidados deben terminar con un punto y coma.
- Las funciones `RETURNS SETOF record` con parámetros `OUT` devuelven filas mediante `RETURN NEXT;`; las funciones escalares con parámetros `OUT` devuelven la fila de salida cuando la ejecución llega al final.

## Diseño

`PlSqlHost` es un trait `!Send` sin sobrecarga; el llamador lo transmite mediante despacho estático dentro de un único núcleo. El intérprete solo pasa el texto SQL y los parámetros al host; las llamadas a funciones y las conversiones de tipo dentro de las expresiones también se realizan a través del host, por lo que esta capa no depende del catálogo ni de la E/S de tipos.

`LoweredRoutine` es un punto de entrada inmutable tras reducir la salida de la compilación a `anydb_sql_vm`: almacena el nombre de la rutina y el bloque de entrada de la máquina virtual compartida; `run` se ejecuta en el núcleo de llamada con la semántica de expresiones de PostgreSQL. La representación compilada puede seguir evolucionando, mientras que el llamador depende únicamente de esta única firma.

La profundidad de los puntos de guardado de `EXCEPTION` se expone mediante `PlSqlHost::savepoint_depth`; cuando la profundidad es mayor que cero, `TableStore` aplaza el `kv_flush` optimista para evitar que las claves ya persistidas no puedan eliminarse localmente.

El caché de funciones se indexa por OID o por el hash del texto fuente y mantiene una lista LRU mediante una lista enlazada intrusiva; la búsqueda, la promoción y la expulsión son todas `O(1)`.
