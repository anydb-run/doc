# anydb_plpgsql

Compilatore, interprete e motore per sotto-transazioni di eccezione PL/pgSQL per PostgreSQL 19.

Compila `CREATE FUNCTION`, `CREATE PROCEDURE` e i blocchi anonimi `DO` in una rappresentazione intermedia (IR) indicizzata, eseguita sul relativo reattore `hio`; gli slot delle variabili vengono numerati in fase di compilazione e, durante l'esecuzione, letti direttamente per indice tramite `Vec<OwnedDatum>`, senza ricerca per nome.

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

  // Un cache per core; in caso di hit si riutilizza direttamente l'IR già compilato.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// L'esecutore effettivo collega prepare/execute alle transazioni e al catalogo di TiKV.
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

## Caratteristiche

- Parametri e valori di ritorno: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalari, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Controllo del flusso: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinamico.
- Gestione delle eccezioni: all'ingresso in un blocco con `EXCEPTION` viene inserito un salvataggio implicito; dopo la cattura, vengono annullate solo le scritture eseguite e i nuovi lock pessimistici all'interno di quel blocco, le variabili locali vengono conservate, la transazione rimane utilizzabile (senza entrare nello stato `25P02`) e `GET STACKED DIAGNOSTICS` viene popolato.
- Controllo delle transazioni: solo le chiamate non atomiche di livello superiore a `CALL procedure()` consentono `COMMIT`/`ROLLBACK`; transazioni esplicite, funzioni ordinarie, trigger e blocchi `EXCEPTION` restituiscono tutti `2D000`. I cursori `FOR rec IN SELECT` che attraversano un `COMMIT` vengono materializzati all'inizio del ciclo.
- Analisi inline per `LANGUAGE sql`: `InlineEligibility` verifica volatilità, rivalutazione, allineamento `STRICT`, `SECURITY DEFINER`, `SET` a livello di funzione e cicli di chiamata ricorsiva.

## Semantica

- `DECLARE ... CONSTANT` deve avere un valore iniziale; l'assegnazione a una costante viene rifiutata in fase di compilazione; scrivere `NULL` in una variabile `NOT NULL` genera `22004`.
- `GET CURRENT DIAGNOSTICS` accetta solo `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accetta i campi di eccezione e, in assenza di un gestore attivo, genera `0Z002`.
- `AND` / `OR` seguono la logica a tre valori di SQL per la valutazione short-circuit; pertanto `false AND expr` non valuta `expr`.
- All'ingresso in un blocco, gli slot delle variabili da esso dichiarate vengono resettati; i blocchi `DECLARE` all'interno di un ciclo hanno le variabili vuote all'inizio di ogni iterazione.
- L'etichetta `END` deve corrispondere a quella del blocco o del ciclo di appartenenza; i blocchi annidati devono terminare con un punto e virgola.
- Una funzione `RETURNS SETOF record` con parametri `OUT` restituisce righe tramite `RETURN NEXT;`; una funzione scalare con parametri `OUT` restituisce le righe di output quando l'esecuzione raggiunge la fine.

## Progettazione

`PlSqlHost` è un trait `!Send` a costo zero; il chiamante lo passa tramite dispatch statico all'interno di un singolo core. L'interprete trasmette all'host solo il testo SQL e i parametri; anche le chiamate a funzione e le conversioni di tipo presenti nelle espressioni vengono effettuate tramite l'host, quindi questo livello non dipende dal catalogo né dall'I/O dei tipi.

`LoweredRoutine` è un punto di ingresso congelato, ottenuto riducendo l'output della compilazione a `anydb_sql_vm`: memorizza il nome della routine e il blocco di ingresso della VM condivisa, e `run` esegue sul core chiamante secondo la semantica delle espressioni PostgreSQL. La rappresentazione compilata può continuare a evolversi, mentre il chiamante dipende esclusivamente da questa singola firma.

La profondità del salvataggio di `EXCEPTION` è esposta tramite `PlSqlHost::savepoint_depth`; quando la profondità è maggiore di zero, `TableStore` rimanda il `kv_flush` ottimistico per evitare che le chiavi già persistite non possano essere rimosse localmente.

La cache delle funzioni è indicizzata per OID o per hash del testo sorgente e mantiene una lista LRU tramite una lista collegata invasiva; ricerca, promozione ed espulsione sono tutte operazioni `O(1)`.
