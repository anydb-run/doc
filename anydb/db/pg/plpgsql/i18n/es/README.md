# anydb_plpgsql

Compilador, intérprete y motor de subtransacciones de excepciones de PL/pgSQL para PostgreSQL 19.

Compila bloques `CREATE FUNCTION`, `CREATE PROCEDURE` y `DO` anónimos en IR indexado, que se ejecuta en el reactor `hio` propietario; los slots de variables se numeran en tiempo de compilación y se leen directamente por índice mediante `Vec<OwnedDatum>` en tiempo de ejecución, sin búsqueda por nombre.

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

  // Un caché por núcleo; en un acierto, el IR compilado se reutiliza directamente.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// El executor real conecta prepare/execute con las transacciones de TiKV y el catálogo.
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

- Parámetros y retornos: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, escalares, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Control de flujo: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinámico.
- Excepciones: al ingresar en un bloque con `EXCEPTION` se inserta un punto de guardado implícito; tras una captura, solo se revierten las escrituras y nuevos bloqueos pesimistas realizados en ese bloque, las variables locales se preservan, la transacción sigue siendo utilizable (sin entrar en `25P02`) y `GET STACKED DIAGNOSTICS` se completa.
- Control de transacciones: solo la instrucción no atómica de nivel superior `CALL procedure()` permite `COMMIT`/`ROLLBACK`; las transacciones explícitas, las funciones ordinarias, los disparadores y los bloques `EXCEPTION` devuelven `2D000`. Un cursor `FOR rec IN SELECT` que abarca un `COMMIT` se materializa al comenzar el bucle.
- Análisis en línea de `LANGUAGE sql`: `InlineEligibility` comprueba la volatilidad, la evaluación repetida, la alineación de `STRICT`, `SECURITY DEFINER`, el `SET` a nivel de función y los ciclos de llamadas recursivas.

## Semántica

- `DECLARE ... CONSTANT` debe tener un valor inicial; la asignación a una constante se rechaza en tiempo de compilación; escribir `NULL` en una variable `NOT NULL` emite `22004`.
- `GET CURRENT DIAGNOSTICS` solo acepta `ROW_COUNT`; `GET STACKED DIAGNOSTICS` acepta campos de excepción y emite `0Z002` cuando no existe un manejador activo.
- `AND` / `OR` se evalúan con corte de circuito según la lógica de tres valores de SQL, por lo que `false AND expr` no evalúa `expr`.
- Al entrar en un bloque se reinician los espacios que declaró; un bloque `DECLARE` dentro de un bucle comienza con variables vacías en cada iteración.
- Una etiqueta `END` debe coincidir con la etiqueta de su bloque o bucle; los bloques anidados deben terminar con un punto y coma.
- Una función `RETURNS SETOF record` con parámetros `OUT` devuelve filas mediante `RETURN NEXT;`; una función escalar con parámetros `OUT` devuelve la fila de salida cuando la ejecución alcanza el final.

## Diseño

`PlSqlHost` es un rasgo `!Send` sin coste adicional; los llamadores lo pasan mediante despacho estático dentro de un solo núcleo. El intérprete solo transfiere texto SQL y parámetros al host, y las llamadas a funciones y las conversiones de tipo en expresiones también pasan por el host, por lo que esta capa no depende de catálogos ni de E/S de tipos.

`LoweredRoutine` es el punto de entrada inmutable tras reducir la salida compilada a `anydb_sql_vm`: almacena el nombre de la rutina y el bloque de entrada de la máquina virtual compartida, y `run` se ejecuta en el núcleo llamante con semántica de expresiones de PostgreSQL. La representación de compilación puede seguir evolucionando, mientras que los llamadores dependen únicamente de esta firma.

La profundidad del punto de guardado para `EXCEPTION` se expone mediante `PlSqlHost::savepoint_depth`; cuando la profundidad es mayor que cero, `TableStore` retrasa el `kv_flush` optimista para evitar que las claves ya persistidas no puedan extraerse localmente.

La caché de funciones se indexa por OID o hash del texto fuente y mantiene una lista LRU mediante una lista enlazada intrusiva; las búsquedas, las promociones y las expulsiones son todas `O(1)`.
