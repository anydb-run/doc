# anydb_plpgsql

Compilatore, interprete e motore per sotto-transazioni di eccezione PL/pgSQL di PostgreSQL 19.

Compila `CREATE FUNCTION`, `CREATE PROCEDURE` e blocchi anonimi `DO` in IR indicizzati, eseguiti sul relativo reattore `hio`; gli slot delle variabili vengono numerati in fase di compilazione e a runtime letti direttamente per indice su `Vec<OwnedDatum>`, senza ricerca per nome.

## Utilizzo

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

  // Una cache per core; in caso di hit si riutilizza direttamente l'IR già compilato.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// L'esecutore reale collega prepare/execute alle transazioni e al catalogo di TiKV.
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

## Funzionalità

- Parametri e restituzioni: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`; tipi scalari, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Flusso di controllo: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinamico.
- Eccezioni: all'ingresso in un blocco con `EXCEPTION` viene spinto un punto di salvataggio implicito; dopo la cattura si annullano solo le scritture e i nuovi lock pessimistici del blocco corrente, le variabili locali sono conservate e la transazione resta utilizzabile (senza entrare in `25P02`), popolandosi `GET STACKED DIAGNOSTICS`.
- Controllo transazionale: solo le chiamate non atomiche di livello superiore a `CALL procedure()` consentono `COMMIT`/`ROLLBACK`; all'interno di transazioni esplicite, funzioni ordinarie, trigger e blocchi `EXCEPTION` viene restituito `2D000`. I cursori `FOR rec IN SELECT` che attraversano un `COMMIT` sono già materializzati al momento dell'ingresso nel ciclo.
- Analisi inline per `LANGUAGE sql`: `InlineEligibility` verifica volatilità, rivalutazione, coerenza con `STRICT`, `SECURITY DEFINER`, `SET` a livello di funzione e cicli di chiamata ricorsiva.

## Semantica

- `DECLARE ... CONSTANT` deve includere un valore iniziale; l'assegnazione a una costante è respinta in fase di compilazione; scrivere `NULL` in una variabile `NOT NULL` genera l'errore `22004`.
- `GET CURRENT DIAGNOSTICS` accetta solo `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accetta i campi di eccezione e, in assenza di un gestore attivo, genera l'errore `0Z002`.
- `AND` / `OR` applicano lo short-circuit secondo la logica a tre valori di SQL: pertanto `false AND expr` non valuta `expr`.
- All'ingresso in un blocco vengono azzerati gli slot dichiarati in quel blocco; un blocco `DECLARE` all'interno di un ciclo riparte da variabili vuote a ogni iterazione.
- L'etichetta `END` deve corrispondere a quella del blocco o del ciclo; i blocchi annidati devono terminare con un punto e virgola.
- Una funzione `RETURNS SETOF record` con parametri `OUT` restituisce le righe tramite `RETURN NEXT;`; una funzione scalare con parametri `OUT` restituisce le righe di output al termine dell'esecuzione.

## Progettazione

`PlSqlHost` è un trait `!Send` a costo nullo, passato dal chiamante tramite dispatch statico all'interno dello stesso core. L'interprete consegna all'host solo il testo SQL e i parametri; anche le chiamate a funzione e le conversioni di tipo all'interno delle espressioni passano attraverso l'host, pertanto qui non si dipende dal catalogo né dall'I/O dei tipi.

`LoweredRoutine` è l'entry point congelato che proietta il prodotto della compilazione su `anydb_sql_vm`: conserva il nome della routine e il blocco di ingresso della VM condivisa; `run` esegue sul core chiamante secondo la semantica delle espressioni PostgreSQL. La rappresentazione compilata può evolvere ulteriormente, ma il chiamante dipende unicamente da questa firma.

La profondità dei punti di salvataggio di `EXCEPTION` è esposta tramite `PlSqlHost::savepoint_depth`; `TableStore`, quando la profondità è maggiore di zero, rinvia l'`kv_flush` ottimistico per evitare che chiavi già scritte su disco non possano essere revocate localmente.

La cache delle funzioni è indicizzata per OID o per hash del testo sorgente; la politica LRU è mantenuta tramite una lista concatenata invasiva: ricerca, promozione ed espulsione sono tutte operazioni `O(1)`.
