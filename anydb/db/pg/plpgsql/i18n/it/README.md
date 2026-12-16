# anydb_plpgsql

Compilatore, interprete e motore di sub-transazioni eccezionali PL/pgSQL di PostgreSQL 19.

Compila blocchi `CREATE FUNCTION`, `CREATE PROCEDURE` e `DO` anonimi in IR indicizzato, eseguito sul reattore `hio` di proprietà; gli slot delle variabili vengono numerati in fase di compilazione e letti direttamente per indice tramite `Vec<OwnedDatum>` in fase di esecuzione, senza ricerca per nome.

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

  // Un cache per core; in caso di hit, l'IR compilato viene riutilizzato direttamente.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// L'esecutore reale collega prepare/execute a transazioni TiKV e al catalogo.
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

- Parametri e restituzioni: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalari, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Controllo del flusso: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinamico.
- Eccezioni: l'ingresso in un blocco con `EXCEPTION` spinge un savepoint implicito; dopo una cattura, vengono annullati solo gli scritti e i nuovi lock pessimistici effettuati in quel blocco, le variabili locali vengono conservate, la transazione resta utilizzabile (senza innescare `25P02`) e `GET STACKED DIAGNOSTICS` viene compilato.
- Controllo delle transazioni: solo la chiamata di livello superiore non atomica `CALL procedure()` consente `COMMIT`/`ROLLBACK`; transazioni esplicite, funzioni ordinarie, trigger e blocchi `EXCEPTION` restituiscono `2D000`. Un cursore `FOR rec IN SELECT` che attraversa un `COMMIT` viene materializzato all'inizio del ciclo.
- Analisi inline di `LANGUAGE sql`: `InlineEligibility` verifica volatilità, valutazione ripetuta, allineamento `STRICT`, `SECURITY DEFINER`, `SET` a livello di funzione e cicli di chiamata ricorsiva.

## Semantica

- `DECLARE ... CONSTANT` deve avere un valore iniziale; l'assegnazione a una costante viene rifiutata in fase di compilazione; la scrittura di `NULL` in una variabile `NOT NULL` solleva `22004`.
- `GET CURRENT DIAGNOSTICS` accetta solo `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accetta i campi dell'eccezione e solleva `0Z002` quando non esiste un gestore attivo.
- `AND` / `OR` valutano con cortocircuito secondo la logica a tre valori SQL, quindi `false AND expr` non valuta `expr`.
- L'ingresso in un blocco resetta le slot dichiarate; un blocco `DECLARE` all'interno di un ciclo inizia con variabili vuote ad ogni iterazione.
- Un'etichetta `END` deve corrispondere all'etichetta del proprio blocco o ciclo; i blocchi annidati devono terminare con un punto e virgola.
- Una funzione `RETURNS SETOF record` con parametri `OUT` restituisce righe tramite `RETURN NEXT;`; una funzione scalare con parametri `OUT` restituisce la riga di output quando l'esecuzione raggiunge la fine.

## Progettazione

`PlSqlHost` è un trait `!Send` a sovraccarico zero; i chiamanti lo passano tramite dispatch statico all'interno di una singola core. L'interprete passa al host solo il testo SQL e i parametri, e le chiamate di funzione e le conversioni di tipo nelle espressioni passano anch'esse tramite il host, per cui questo livello non dipende da cataloghi né da I/O dei tipi.

`LoweredRoutine` è il punto di ingresso congelato dopo il lowering dell'output compilato in `anydb_sql_vm`: conserva il nome della routine e il blocco di ingresso della macchina virtuale condivisa, e `run` viene eseguito sulla core richiedente con la semantica delle espressioni PostgreSQL. La rappresentazione della compilazione può continuare a evolversi, mentre i chiamanti dipendono solo da questa singola firma.

La profondità di savepoint per `EXCEPTION` è esposta tramite `PlSqlHost::savepoint_depth`; quando la profondità è maggiore di zero, `TableStore` differisce il `kv_flush` ottimistico per evitare di rendere le chiavi già persistenti impossibili da pop localmente.

La cache delle funzioni è indicizzata per OID o hash del testo sorgente e mantiene un elenco LRU tramite una lista a catene intrusive; le ricerche, le promozioni e le espulsioni sono tutte `O(1)`.
