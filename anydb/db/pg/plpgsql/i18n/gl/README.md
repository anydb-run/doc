# anydb_plpgsql

O compilador, o intérprete e o motor de subtransaccións de excepcións de PL/pgSQL en PostgreSQL 19.

Compila `CREATE FUNCTION`, `CREATE PROCEDURE` e os bloques anónimos `DO` nunha representación intermedia (IR) indexada, que se executa no reactor `hio` correspondente; os espazos das variables numéranse durante a compilación e, en tempo de execución, léense directamente por índice mediante `Vec<OwnedDatum>`, sen necesidade de buscar por nome.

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

  // Unha caché por núcleo; cando hai acerto, reutilízase directamente a IR xa compilada.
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

## Características

- Parámetros e valores de retorno: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, escalares, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT` e `RETURN QUERY`.
- Fluxo de control: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinámica.
- Xestión de excepcións: ao entrar nun bloque con `EXCEPTION`, insírese un punto de gardado implícito; tras capturar a excepción, só se revogan as escrituras e os novos bloqueos pesimistas executados dentro dese bloque, mentres se conservan as variables locais e a transacción permanece dispoñible (sen entrar no estado `25P02`), ademais de completar `GET STACKED DIAGNOSTICS`.
- Control de transaccións: só as chamadas non atómicas de nivel superior a `CALL procedure()` permiten `COMMIT`/`ROLLBACK`; as transaccións explícitas, as funcións normais, os disparadores e os bloques `EXCEPTION` devolven todos `2D000`. Os cursores `FOR rec IN SELECT` que atravesan un `COMMIT` matérianse ao comezo de cada iteración.
- Análise inline de `LANGUAGE sql`: `InlineEligibility` comprueba a mutabilidade, a reevaluación, a compatibilidade con `STRICT`, `SECURITY DEFINER`, os `SET` a nivel de función e os ciclos de chamada recursiva.

## Semántica

- `DECLARE ... CONSTANT` debe ter un valor inicial; as asignacións a constantes rexeítanse durante a compilación; escribir `NULL` nunha variable `NOT NULL` provoca `22004`.
- `GET CURRENT DIAGNOSTICS` só acepta `ROW_COUNT`; `GET STACKED DIAGNOSTICS` acepta campos de excepción e, se non hai ningún procesador activo, lanza `0Z002`.
- `AND` / `OR` seguen a lóxica de tres valores de SQL para a avaliación por curto-circuito; por tanto, `false AND expr` non avalia `expr`.
- Ao entrar nun bloque, restáñanse os espazos das variables declaradas nel; nun bloque `DECLARE` dentro dun bucle, as variables baleíranse ao comezo de cada iteración.
- A etiqueta `END` debe coincidir coa do bloque ou bucle no que se atopa; os bloques anidados deben rematar con punto e coma.
- As funcións con parámetros `OUT` e `RETURNS SETOF record` devolven filas mediante `RETURN NEXT;`; as funcións escalares con parámetros `OUT` devolven a fila de saídas cando a execución chega ao final.

## Deseño

`PlSqlHost` é un trait `!Send` sen sobrecarga; o chamador pásao mediante despacho estático dentro dun mesmo núcleo. O intérprete só lle pasa ao host o texto SQL e os parámetros; as chamadas a funcións e as conversións de tipo das expresións tamén se realizan a través do host, polo que esta capa non depende do catálogo nin da E/S de tipos.

`LoweredRoutine` é un punto de entrada conxelado que reduce a saída da compilación a `anydb_sql_vm`: almacena o nome da rutina e o bloque de entrada da máquina virtual compartida, e `run` execútase no núcleo de chamada coa semántica de expresións de PostgreSQL. A representación compilada pode seguir evolucionando, mentres que o chamador depende unicamente desta sinatura única.

A profundidade dos puntos de gardado de `EXCEPTION` expónse mediante `PlSqlHost::savepoint_depth`; cando esta profundidade é maior ca cero, `TableStore` adía o `kv_flush` optimista para evitar que as claves xa persistidas non poidan eliminarse localmente.

A caché de funcións indexase por OID ou por hash do texto orixinal e mantén unha lista LRU mediante unha ligazón intrusiva; a busca, a promoción e a expulsión son todas `O(1)`.
