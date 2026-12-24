# anydb_store

Archiviazione delle righe e instradamento delle transazioni in anydb.

I dati di riga sono codificati nel formato TiKV Row Format v2 con verifica CRC32; `values` contiene il payload v2 senza etichette (interi in little-endian con larghezza minima, float con codifica comparabile a 8 byte, testo e vettori come byte grezzi), allineato a `write_v2_as_datum` di TiKV; i byte di verifica sono calcolati secondo le specifiche `i64_le`, `u64_le`, `u32_le(len) || raw` di `encode_for_checksum`. La verifica è ricalcolata direttamente sulla slice del payload originale; una proiezione parziale delle colonne non decodifica né copia colonne non richieste. In lettura la proiezione segue la maschera delle colonne e le colonne mancanti assumono automaticamente `ColumnMeta::default_val`, quindi `ADD COLUMN DEFAULT <costante>` non richiede la riscrittura delle righe esistenti.

Ogni chiave di lettura/scrittura della tabella condivisa in Mode A porta `_scope_id`; l'intervallo di scansione è vincolato a `[0x04 || scope, 0x04 || (scope + 1))`, impedendo letture incrociate tra organizzazioni.

Lo strato transazionale pilota in modo unificato le tre forme: pessimistica, ottimistica e a pipeline. Il blocco puntiforme su chiave singola utilizza `WakeUpModeForceLock`, il blocco batch su più chiavi utilizza `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` vengono mappati al lock condiviso di TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` vengono mappati al lock esclusivo; entrambi supportano `NOWAIT` e `SKIP LOCKED`.

`READ COMMITTED` abilita di default `RcCheckTs`: i conflitti vengono ritentati in modo limitato entro `TimeoutBudget`; la scansione paginata riapre l'intera scansione all'aggiornamento del timestamp, evitando che la stessa istruzione veda snapshot diversi tra pagine diverse.

`SAVEPOINT` salva nella sovrapposizione locale, in base alla profondità, le scritture, i `NOTIFY` e l'intensità del lock per ogni chiave. Il rollback della sotto-transazione rilascia solo i lock di riga aggiunti in questo livello; quando questo livello promuove un lock condiviso esterno a esclusivo, il rollback lo declassa a condiviso, lasciando invariato il lock esterno. I lock da rilasciare vengono deduplicati tramite un insieme hash; il costo del rollback è proporzionale al numero di lock in questo livello.

`SERIALIZABLE` esegue la validazione tramite `Mutation::Lock` sulle chiavi lette e sulla riga di versione `SYS_SSI_EPOCH` a livello di tabella, rifiutando le scritture concorrenti con skew al commit e restituendo `40001`. Sia i lock sul read-set che le pre-scritture sulla riga di epoca includono `DoConstraintCheck`, per evitare che TiKV 9 salti il controllo dei conflitti di versione. Quando si chiama direttamente `SqlTxn::scan*`, l'epoca viene registrata in base al prefisso dell'intervallo: le chiavi primarie senza segno o con handle condiviso e l'ambito di Mode A non sono distinguibili a livello di byte, pertanto vengono registrati contemporaneamente due epoche, una senza ambito e una con ambito candidato, per evitare che la scansione di Mode B ometta letture fantasma a livello di tabella. L'epoca per la stessa tabella o ambito viene letta una sola volta.

## Uso

Il seguente esempio abilita la feature `mock` per pilotare direttamente un cluster simulato in-process:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Le scritture restano nella sovrapposizione locale e vengono inserite in TiKV solo al commit.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interfacce

### Archiviazione righe

- `TableStore::new` associa la descrizione della tabella alle colonne della chiave primaria e convalida il numero della tabella fisica rispetto all'ambito di Mode A.
- `TableStore::row_key` e `row_range` rappresentano rispettivamente la chiave di riga e l'intervallo di riga con ambito.
- `TableStore::get`, `batch_get` e `scan` leggono in base alla maschera di colonne, completando le colonne mancanti con i valori predefiniti del catalogo; `batch_get` interroga prima lo strato di sovrapposizione transazionale, mentre le altre chiavi vengono unite in una singola lettura batch in snapshot, destinata a `BatchPointGet` e `IndexLookUp` per il back-table lookup.
- `TableStore::scan_index` scansiona l'indice secondario; in modalità `SERIALIZABLE` registra anche la versione del predicato a livello di tabella. Per gli intervalli di chiave, converte i punti finali `Included` / `Excluded` in confini di scansione semi-aperti.
- `TableStore::put_row`, `insert`, `update` e `delete` gestiscono la scrittura e il mantenimento degli indici secondari; `put_row` non mantiene gli indici; quando `tier_policy` rifiuta la scrittura, restituisce `Error::ReadOnlyTier` (`25006`). `insert` aggiunge `Assertion::NotExist` alla chiave primaria di riga e alle chiavi uniche non degradate a `NULL`; le inserzioni duplicate vengono rifiutate in fase di pre-scrittura. Eliminazione e aggiornamento riutilizzano la lunghezza della riga originale già letta; l'eliminazione decodifica solo le colonne necessarie per la chiave e i predicati; per l'eliminazione di indici di copertura si usa solo `IndexSpec::key_of` per costruire la chiave, quindi le colonne `INCLUDE` non devono entrare nella proiezione di eliminazione.
- `TableStore::prepare_backfill` genera specifiche di indice riutilizzabili per la creazione online di indici, da riutilizzare riga per riga durante il backfill DDL.
- `encode_row` e `decode_row` gestiscono la codifica e la decodifica di Row v2; rimuovono i tag dal payload e, per `decode_row`, ricalcolano il CRC32 del payload originale secondo le specifiche di TiKV.

### Transazioni

- `SqlTxn::begin_mock` e `begin_tikv` creano una transazione; `SqlTxnCfg` specifica il livello di isolamento, la modalità di concorrenza, `txn_source` e il budget di timeout. `begin_mock` viene compilato solo se la feature `mock` è abilitata; le build di produzione non includono per default un cluster simulato in-process.
- `SqlTxn::get`, `batch_get`, `scan`, `put` e `delete` gestiscono le operazioni di lettura e scrittura: per le letture puntiformi si consulta prima lo strato di sovrapposizione e poi lo snapshot di TiKV; `batch_get` inoltra alla lettura batch in snapshot solo le chiavi non presenti nello strato di sovrapposizione; la scansione legge in pagine e unisce le scritture locali, senza che le eliminazioni locali riducano il risultato al di sotto di `limit`; le scansioni su intervalli successive al flush in pipeline non sono supportate.
- `SqlTxn::lock_key_li` e `get_for_update` applicano il blocco in base a `LockStrength` e `LockWait`; `NoWait` restituisce `55P03`, mentre `SkipLocked` salta le chiavi in conflitto.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint` e `notify` gestiscono le scritture e i buffer di notifica delle sotto-transazioni; la profondità di base non registra log di annullamento per gli strati sovrapposti; `RELEASE` e `ROLLBACK TO` rimuovono direttamente le sotto-transazioni dal log e le integrano nel livello padre, senza clonare ogni singola chiave.
- `SqlTxn::flush_chunk`: abilita lo svuotamento in pipeline solo in assenza di lock pessimistici e savepoint; dopo lo svuotamento rifiuta `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: esegue la verifica SSI prima del commit; al rollback rilascia immediatamente tutti i lock. In TiKV reale, il set di letture puntuali `RcCheckTs` su `start_ts` individua in un'unica passata i commit concorrenti, senza richiedere un ulteriore timestamp a PD; l'emulatore interroga la tabella delle versioni locale.
- `SqlTxn::attach_schema_validator`: collega la prova del lease locale del nodo; se il lease è valido e la versione coincide, il commit salta la lettura della directory; in caso di scadenza o discrepanza di versione, si ripiega sulla verifica autorevole della barriera della directory.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: registra `UsageDelta` (byte delle righe, byte degli indici, numero di righe scritte) in base alla profondità del savepoint; `RELEASE` li unisce, `ROLLBACK TO` li scarta, e vengono compressi solo in `TxnOutcome.usage` al momento di `COMMIT`.

### Stato ed errori

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; dopo il fallimento è consentito solo il rollback, codice di errore `25P02`.
- `Error::sqlstate`: `40001` fallimento della serializzazione, `55P03` lock non disponibile, `57014` timeout dell'istruzione, `25P04` timeout della transazione, `25P03` timeout di inattività all'interno della transazione, `25006` stratificazione di sola lettura, `0A000` non supportato; gli errori di directory e indice incapsulati mantengono il proprio SQLSTATE, coerente con `to_pg_diag().sqlstate`.
