# anydb_ddl

Livello per DDL online e aggiornamento delle viste materializzate di anydb.

`DdlJob` viene distribuito in base a `hash64(org_id)` su più shard di `SYS_DDL_JOB`; le operazioni `CREATE`, `ALTER` e `DROP` di organizzazioni diverse utilizzano chiavi distinte, senza lock globali né righe critiche.

`TRUNCATE` e `DROP TABLE` scambiano solo il numero della tabella fisica o l'ambito all'interno di una transazione di catalogo, rimuovono la descrizione della tabella e inseriscono gli intervalli di righe e tutti gli intervalli degli indici vecchi nella coda GC. La distruzione degli intervalli è gestita dal `GcCoordinator` di ogni Keyspace: `unsafe_destroy_range` viene chiamato solo dopo che sia il punto di sicurezza GC dell'API PD v2 sia il punto di sicurezza del servizio hanno superato `drop_ts`; pertanto, il tempo impiegato in foreground non dipende dalla dimensione della tabella.

`CREATE INDEX` avanza attraverso quattro fasi: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. In `WriteOnly` si inizia a mantenere l'indice per le nuove scritture; durante `WriteReorg` si reintegrano le righe esistenti tramite transazioni delimitate; solo in `Public` l'indice diventa visibile all'ottimizzatore. I progressi di ogni fase vengono registrati in `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <costante>` aggiorna solo `ColumnMeta::default_val` e incrementa `table_version`; i lettori completano la colonna con il valore predefinito senza necessità di scansioni. I valori predefiniti variabili, come `random()` e le sequenze, vengono reintegrati in lotti delimitati.

`ALTER TABLE` riscrive solo la descrizione del catalogo e le mappature OID, vietando di modificare il numero della tabella fisica o l'ambito; per cambiare l'identità fisica è necessario utilizzare `TRUNCATE`.

Le tabelle in Mode A che condividono una Region utilizzano `StaleRead(target_ts)` con riscrittura delle differenze transazionali, senza congelare la Region; il flashback a livello di Region viene invocato solo per tabelle con identità fisica esclusiva, previa autorizzazione dell'amministratore e quando `target_ts >= gc_safe_point`.

Le viste materializzate supportano l'aggiornamento completo tramite scambio atomico della tabella e l'aggiornamento concorrente basato su chiavi uniche e join esterne. L'aggiornamento concorrente legge in pagine gli snapshot di entrambi i lati secondo la chiave unica e sottopone le differenze minime tramite transazioni delimitate, senza caricare alcun snapshot interamente in memoria. La manutenzione incrementale CDC accetta solo query algebricamente manutenibili e utilizza il lease `SYS_IVM_LEASE` per limitare a un unico scrittore gli aggiornamenti multi-nodo.

Tutte le scritture del catalogo vengono sottoposte nella stessa transazione del loro `commit_ts`; le modifiche strutturali e i DML osservati da CDC sono ordinati rigorosamente secondo la sequenza di commit.

## Utilizzo

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // I DDL della stessa organizzazione vengono eseguiti in serie; gli altri shard non ne risentono.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interfacce

### Code per shard

- `DdlQueue::new`, `shard_of`: distribuiscono i task in base all'organizzazione su shard fissi.
- `DdlQueue::submit`, `next`, `pending`, `complete`: scrivono, leggono e rimuovono i task all'interno di uno shard.
- `DdlQueue::try_lease`: acquisisce il lease di un singolo shard; shard diversi possono essere acquisiti contemporaneamente.

### Ricostruzione e recupero delle tabelle

- `DdlExecutor::truncate_table`: in Mode B assegna un nuovo numero di tabella fisica, in Mode A avanza l'ambito e restituisce i task GC corrispondenti agli intervalli vecchi.
- `DdlExecutor::drop_table`: rimuove la descrizione della tabella e le mappature OID, registrando tutti gli intervalli.
- `DdlExecutor::alter_table`: incrementa la versione della tabella e riscrive atomicamente la descrizione e le mappature OID; le modifiche all'identità fisica vengono rifiutate.
- `DdlExecutor::create_index`: crea l'indice online e restituisce la descrizione finale, il numero di righe reintegrate, `job_id` e lo shard; in caso di fallimento, il task viene contrassegnato come `Failed`, consentendo di riprendere le fasi già completate.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: al momento del commit di `DROP` o `TRUNCATE`, azzera il conteggio dei byte logici della tabella interessata, evitando al sistema di fatturazione di attendere la riconciliazione per drift.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: eliminano gli intervalli solo dopo che il punto di sicurezza ha superato `drop_ts`.
- `GcQueue::acquire_lease`: acquisisce o rinnova il lease tramite scrittura condizionale su righe del catalogo; in caso di contesa concorrente, solo un core ha successo, mentre i lease scaduti vengono barriati da un `lease_epoch` superiore.
- `prefix_next`, `table_range`: forniscono il limite superiore dell'intervallo senza overflow; quando è `i64::MAX`, termina con `b'u'`.

### Colonne e ripristino

- `DdlExecutor::add_column`: i valori predefiniti costanti vengono scritti direttamente nel catalogo; i valori predefiniti variabili restituiscono un `BackfillJob`.
- `DdlExecutor::run_backfill`: suddivide i task di scansione lungo la cache locale della Region e riscrive le righe esistenti a lotti; le richieste includono `not_fill_cache` e la sorgente `internal_ddl`. In caso di conflitti di scrittura, il lotto viene ridotto e il tentativo viene ripetuto; tra i cicli si cede volontariamente lo scheduler, e l'intero processo è vincolato da `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: esegue una scansione con `StaleRead` seguita da riscrittura delle differenze; le righe e tutti gli indici secondari vengono ripristinati nella stessa transazione, senza congelare la Region.
- `DdlExecutor::flashback_isolated`: dopo aver verificato l'autorizzazione dell'amministratore e il punto di sicurezza, chiama `RegionFlashbackHook`.
- `load_table`: legge la descrizione più recente della tabella tramite la chiave dell'oggetto di catalogo.

### Viste materializzate e manutenzione incrementale

- `MatView`: contiene l'identificativo della vista, il nome, la tabella fisica visibile, l'algebra di aggiornamento monotona, lo stato di compilazione e l'elenco degli indici univoci candidati; `MatView::new` crea una vista già compilata, mentre `MatView::new_without_data` ne crea una non compilata.
- `UniqueIndex`, `UniqueIndexSpec`: descrivono l'indice univoco necessario per l'aggiornamento concorrente; solo gli indici univoci semplici, validi, non parziali, non differiti e non espressivi, basati su colonne, possono essere utilizzati per il matching delle differenze.
- `validate_concurrent`: rifiuta l'aggiornamento concorrente per viste non compilate o prive di un indice univoco idoneo, restituendo `55000`.
- `refresh_full`: scambia atomicamente `phys_table_id`, affida gli intervalli della tabella vecchia a `DestroyHost` per il recupero differito e incrementa l'algebra di aggiornamento.
- `refresh_concurrently`: legge in pagine i nuovi e vecchi snapshot in base a una chiave univoca e committe le differenze minime tramite transazioni delimitate; `begin_refresh` occupa prima la barriera di refresh a livello di vista, un secondo refresh concorrente riceve direttamente `RefreshEpochChanged`, in caso di fallimento a metà si rilascia la barriera e si contrassegna la vista come bisognosa di un ricaricamento completo, evitando che la tabella visibile rimanga in uno stato di refresh parziale non contrassegnato.
- `MatViewHost`: componente host che gestisce il cambio di tabella, il timestamp di lettura condiviso, la scansione degli snapshot in pagine, l'applicazione delle differenze in una singola transazione, l'occupazione e il rilascio in caso di fallimento della barriera di refresh; l'applicazione delle differenze deve verificare `expected_phys_table_id` e `expected_refresh_epoch`.
- `ViewShape`, `action_for`: determinano se una query ammette manutenzione incrementale; il filtraggio e la proiezione su una singola tabella, le join interne delimitate su chiavi primarie ed esterne e `COUNT`/`SUM`/`AVG` generano un `Delta`, negli altri casi si ricorre a un refresh completo.
- `ivm_lease_key`: il lease per la manutenzione incrementale risiede in `SYS_IVM_LEASE`, con chiave composta da organizzazione, database e vista.
- `acquire`, `renew`, `mark_applied`, `release`: mantengono il lease tramite operazioni di confronto e scrittura; `acquire` rifiuta i sentinel con proprietario nullo (restituisce `22023`), i lease scaduti vengono acquisiti da un epoch superiore e i vecchi scrittori vengono bloccati dalla barriera alla successiva scrittura.
