# anydb_plpgsql

El compilador, l'intèrpretador i el motor de subsuccions d'excepcions de PL/pgSQL de PostgreSQL 19.

Compila `CREATE FUNCTION`, `CREATE PROCEDURE` i els blocs anònims `DO` en una representació intermèdia (IR) indexada, que s'executa al reactor `hio` corresponent; les ranures de variables s'assignen durant la compilació i, en temps d'execució, es llegeixen directament per índex mitjançant `Vec<OwnedDatum>`, sense necessitat de cerca per nom.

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

  // Un cau per nucli; en cas d'encert, es reutilitza directament l'IR ja compilada.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// L'executor real connecta prepare/execute amb les transaccions i el catàleg de TiKV.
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

## Característiques

- Paràmetres i valors de retorn: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, escalars, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Flux de control: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, execució dinàmica amb `EXECUTE ... USING`.
- Gestió d'excepcions: en entrar en un bloc amb `EXCEPTION`, s'afegeix un punt de preservació implícit; després de capturar l'excepció, només es retrocedeixen les escriptures i els bloquejos pessimistes nous executats dins d'aquest bloc; les variables locals es conserven, la transacció roman disponible (no entra en l'estat `25P02`) i es completa `GET STACKED DIAGNOSTICS`.
- Control de transaccions: només les crides no atòmiques de nivell superior a `CALL procedure()` permeten `COMMIT`/`ROLLBACK`; les transaccions explícites, les funcions ordinàries, els desencadenadors i els blocs `EXCEPTION` retornen `2D000`. Els cursor `FOR rec IN SELECT` que travessen un `COMMIT` es materialitzen al començament de cada iteració.
- Anàlisi en línia de `LANGUAGE sql`: `InlineEligibility` comprova la mutabilitat, la reavaluació, l'alineació `STRICT`, `SECURITY DEFINER`, els `SET` a nivell de funció i els cicles de crides recursives.

## Semàntica

- `DECLARE ... CONSTANT` ha de tenir un valor inicial; les assignacions a constants es rebutgen durant la compilació; escriure `NULL` en una variable `NOT NULL` desencadena `22004`.
- `GET CURRENT DIAGNOSTICS` només accepta `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accepta camps d'excepció i, si no hi ha cap processador actiu, llança `0Z002`.
- `AND` / `OR` segueixen la lògica de tres valors de SQL per a l'avaluació per curtcircuit; per tant, `false AND expr` no avalua `expr`.
- En entrar en un bloc, es resetegen les ranures de variables declarades en ell; en un bloc `DECLARE` dins d'un bucle, les variables queden buides al començament de cada iteració.
- L'etiqueta `END` ha de coincidir amb l'etiqueta del bloc o del bucle on es troba; els blocs anidats s'han de tancar amb un punt i coma.
- Una funció `RETURNS SETOF record` amb paràmetres `OUT` retorna files mitjançant `RETURN NEXT;`; una funció escalar amb paràmetres `OUT` retorna la fila de sortida quan l'execució arriba al final.

## Disseny

`PlSqlHost` és un trait `!Send` sense sobrecost; el cridant el transmet mitjançant despatx estàtic dins d'un únic nucli. L'intèrpretador només passa el text SQL i els paràmetres a l'amfitrió; les crides de funcions i les conversions de tipus dins de les expressions també es fan a través de l'amfitrió, de manera que aquesta capa no depèn del catàleg ni de l'E/S de tipus.

`LoweredRoutine` és un punt d'entrada congelat que redueix el resultat de la compilació a `anydb_sql_vm`: emmagatzema el nom de la rutina i el bloc d'entrada de la màquina virtual compartida, i `run` s'executa al nucli cridant amb la semàntica d'expressions de PostgreSQL. La representació compilada pot continuar evolucionant, mentre que el cridant només depèn d'aquesta signatura única.

La profunditat dels punts de preservació d'`EXCEPTION` s'exposa mitjançant `PlSqlHost::savepoint_depth`; quan la profunditat és superior a zero, `TableStore` ajorna `kv_flush` optimista per evitar que les claus ja persistides no es puguin desfer localment.

El cau de funcions s'indexa per OID o per la funció hash del text font i manté una llista LRU mitjançant una llista enllaçada intrusiva; la cerca, l'elevació i l'expulsió són totes `O(1)`.
