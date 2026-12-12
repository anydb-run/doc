# anydb_plpgsql

O compilador, o intérprete e o motor de subtransaccións de excepcións de PL/pgSQL en PostgreSQL 19.

Compila `CREATE FUNCTION`, `CREATE PROCEDURE` e os bloques anónimos `DO` en IR indexado, que se executa no correspondente montón `hio`; as ranuras de variables numéranse en tempo de compilación e, durante a execución, léense directamente por índice mediante `Vec<OwnedDatum>`, sen realizar buscas por nome.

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

  // Unha caché por núcleo; tras unha coincidencia, reutilízase directamente o IR xa compilado.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// O executor real conecta prepare/execute coas transaccións e o catálogo de TiKV.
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

- Parámetros e retornos: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, escalares, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT` e `RETURN QUERY`.
- Fluxo de control: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE` e `EXECUTE ... USING` dinámico.
- Excepcións: ao entrar nun bloque con `EXCEPTION`, insírese un punto de gardado implícito; tras capturar a excepción, só se revogan as escrituras e os novos bloqueos pesimistas dese bloque, as variables locais consérvanse e a transacción volve estar dispoñible (sen entrar en `25P02`), ademais de completar `GET STACKED DIAGNOSTICS`.
- Control de transaccións: só `CALL procedure()` non atómico no nivel superior permite `COMMIT`/`ROLLBACK`; as transaccións explícitas, as funcións normais, os disparadores e o retorno dentro dun bloque `EXCEPTION` devolven `2D000`. Os cursores `FOR rec IN SELECT` que atravesan un `COMMIT` xa se materializan ao entrar no bucle.
- Análise inline de `LANGUAGE sql`: `InlineEligibility` comprueba a mutabilidade, a reevaluación, a compatibilidade con `STRICT`, `SECURITY DEFINER`, os `SET` a nivel de función e os ciclos de chamada recursiva.

## Semántica

- `DECLARE ... CONSTANT` debe levar un valor inicial; as asignacións a constantes rexeítanse en tempo de compilación; escribir `NULL` nunha variable `NOT NULL` provoca `22004`.
- `GET CURRENT DIAGNOSTICS` só acepta `ROW_COUNT`; `GET STACKED DIAGNOSTICS` acepta campos de excepción e, se non hai ningún procesador activo, provoca `0Z002`.
- `AND` / `OR` aplican o curto-circuíto da lóxica de tres valores de SQL; por iso, `false AND expr` non evalúa `expr`.
- Ao entrar nun bloque, restáñanse as ranuras declaradas nese bloque; os bloques `DECLARE` dentro dun bucle comezan con variables baleiras en cada iteración.
- A etiqueta `END` debe coincidir coa etiqueta do bloque ou do bucle, e os bloques anidados deben rematar con punto e coma.
- As funcións `RETURNS SETOF record` con parámetros `OUT` devolven filas mediante `RETURN NEXT;`; as funcións escalares con parámetros `OUT` devolven a fila de saída ao chegar ao final da execución.

## Deseño

`PlSqlHost` é un trait `!Send` sen sobrecarga, que o chamante transmite mediante despacho estático dentro dun único núcleo. O intérprete só lle pasa ao host o texto SQL e os parámetros; as chamadas a funcións e as conversións de tipo das expresións tamén pasan polo host, polo que aquí non se depende do catálogo nin da E/S de tipos.

`LoweredRoutine` é a entrada conxelada na que o produto da compilación se reduce a `anydb_sql_vm`: garda o nome da rutina e o bloque de entrada da máquina virtual compartida, e `run` execútase no núcleo de chamada coa semántica de expresións de PostgreSQL. A representación de compilación pode evolucionar, mentres que o chamante só depende desta sinatura.

A profundidade dos puntos de gardado de `EXCEPTION` expónse mediante `PlSqlHost::savepoint_depth`; cando esta profundidade é maior ca cero, `TableStore` adía `kv_flush` optimista para evitar que as claves xa escritas en disco non poidan eliminarse localmente.

A caché de funcións indexase por OID ou por hash do texto orixinal e mantén unha lista enlazada intrusiva LRU; a busca, a promoción e a expulsión son todas `O(1)`.
