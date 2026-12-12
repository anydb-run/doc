# anydb_plpgsql

Compilador, intérprete y motor de subtransacciones de excepción para PL/pgSQL en PostgreSQL 19.

Compila `CREATE FUNCTION`, `CREATE PROCEDURE` y bloques anónimos `DO` en IR indexado y lo ejecuta en el montón `hio` correspondiente; las ranuras de variable se numeran en tiempo de compilación y, en tiempo de ejecución, se leen directamente por índice sobre `Vec<OwnedDatum>` sin realizar búsquedas por nombre.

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

  // Un caché por núcleo; tras un acierto, se reutiliza directamente el IR ya compilado.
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

## Capacidades

- Parámetros y retornos: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, escalares, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Flujo de control: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinámico.
- Excepciones: al entrar en un bloque con `EXCEPTION`, se apila un punto de guardado implícito; tras la captura, solo se revierten las escrituras y los nuevos bloqueos pesimistas de ese bloque, las variables locales se conservan y la transacción queda disponible para continuar (sin entrar en `25P02`), además de rellenar `GET STACKED DIAGNOSTICS`.
- Control de transacciones: solo `CALL procedure()` no atómico en el nivel superior permite `COMMIT`/`ROLLBACK`; las transacciones explícitas, las funciones ordinarias, los disparadores y los bloques `EXCEPTION` devuelven `2D000`. Un cursor `FOR rec IN SELECT` que atraviesa un `COMMIT` ya se materializa al entrar en el bucle.
- Análisis en línea de `LANGUAGE sql`: `InlineEligibility` comprueba la volatilidad, la reevaluación, la compatibilidad con `STRICT`, `SECURITY DEFINER`, los `SET` a nivel de función y los ciclos de llamadas recursivas.

## Semántica

- `DECLARE ... CONSTANT` debe llevar un valor inicial; las asignaciones a constantes se rechazan en tiempo de compilación; escribir `NULL` en una variable `NOT NULL` genera `22004`.
- `GET CURRENT DIAGNOSTICS` solo acepta `ROW_COUNT`; `GET STACKED DIAGNOSTICS` acepta campos de excepción y, si no hay ningún manejador activo, genera `0Z002`.
- `AND` / `OR` aplican el cortocircuito de la lógica de tres valores de SQL; por tanto, `false AND expr` no evalúa `expr`.
- Al entrar en un bloque, se reinician las ranuras declaradas en él; los bloques `DECLARE` dentro de un bucle comienzan cada iteración con un conjunto de variables vacío.
- La etiqueta `END` debe coincidir con la etiqueta del bloque o del bucle, y los bloques anidados deben terminar con un punto y coma.
- Una función `RETURNS SETOF record` con parámetros `OUT` devuelve filas mediante `RETURN NEXT;`; una función escalar con parámetros `OUT` devuelve las filas de salida al llegar al final de su ejecución.

## Diseño

`PlSqlHost` es un trait `!Send` sin sobrecarga; el llamador lo pasa mediante despacho estático dentro del mismo núcleo. El intérprete solo entrega el texto SQL y los parámetros al host; las llamadas a funciones y las conversiones de tipo dentro de las expresiones también pasan por el host, por lo que aquí no se depende del catálogo ni de la E/S de tipos.

`LoweredRoutine` es el punto de entrada congelado en que el producto de compilación se reduce para `anydb_sql_vm`: guarda el nombre de la rutina y el bloque de entrada de la máquina virtual compartida, y `run` lo ejecuta en el núcleo de llamada siguiendo la semántica de expresiones de PostgreSQL. La representación compilada puede seguir evolucionando, mientras que el llamador solo depende de esta firma.

La profundidad de los puntos de guardado de `EXCEPTION` se expone mediante `PlSqlHost::savepoint_depth`; cuando esta profundidad es mayor que cero, `TableStore` pospone `kv_flush` optimista para evitar que las claves ya escritas en disco no puedan eliminarse localmente.

El caché de funciones se indexa por OID o por el hash del texto fuente y mantiene una lista enlazada intrusiva LRU; la búsqueda, la promoción y la expulsión son todas `O(1)`.
