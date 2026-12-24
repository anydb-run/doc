# anydb_partition

Livello di partizionamento dichiarativo di anydb.

`RANGE`, `LIST`, `HASH` e il sottopartizionamento a più livelli condividono una singola directory di partizioni. Ogni partizione dispone di un `phys_table_id` indipendente; `DROP PARTITION` richiede solo la distruzione di un intervallo fisico, con tempi di esecuzione indipendenti dal numero di righe storiche.

Il pruning delle partizioni non dipende da `TypePartitionTableScan`, non ancora implementato in TiKV: il pianificatore prima effettua il pruning in base ai predicati, quindi espande le partizioni interessate in un `Append` a concorrenza limitata. Il routing per intervallo è una ricerca binaria su confini contigui, il routing per elenco è una ricerca su una tupla normalizzata, mentre il routing per hash è una ricerca tramite modulo.

Per gli `UPDATE` inter-partizione, quando le tabelle fisiche di origine e destinazione differiscono, il commit in una fase è vietato e si utilizza uniformemente una transazione Percolator. Per l'aggiornamento delle viste materializzate e la manutenzione incrementale di CDC, si veda `anydb_ddl`.

## Utilizzo

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // Quando viene interessata una sola partizione, viene eseguito un solo scan; anche quando ne vengono interessate decine di migliaia, la finestra non supera comunque il budget.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interfacce

### Directory di partizioni

- `SchemeCfg`, `PartitionScheme::new`: dichiarano la chiave di partizionamento, la strategia e l'identità della tabella radice; durante la costruzione vengono verificate l'ampiezza dei confini, il tipo e le sovrapposizioni.
- `PartitionMeta`: nome della partizione, numero della tabella logica, numero della tabella fisica, eventuale sovrascrittura di `TierPolicy` e stato del ciclo di vita.
- `PartitionDirectory::route`: instrada verso le partizioni foglia in base alla chiave di partizionamento di ciascun livello, per l'uso in `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: effettua il pruning in base a `PartPred` e restituisce un elenco di partizioni foglia ordinate per intervallo; le partizioni `Detached` vengono escluse automaticamente.
- `PartitionDirectory::attach`, `create_default`: prima di aggiungere una nuova partizione, scansionano le righe esistenti nella partizione `DEFAULT` e rifiutano l'operazione se queste interessano il nuovo confine o una partizione esplicita.
- `PartitionDirectory::set_tier_policy`: sovrascrive la strategia a livello di tabella per singola partizione; le partizioni `Hash` non consentono il tiering automatico basato sugli intervalli.
- `begin_detach`, `poll_detach`, `drop_partition`: rimozione in due fasi; prima si rifiutano le nuove scritture e si attende che le transazioni vecchie su quella partizione e su ogni tabella fisica foglia del relativo sottoalbero terminino, quindi si distruggono tali tabelle fisiche. In caso di errore, le operazioni possono essere richiamate.
- `PartitionDirectory::publication_identity`: quando `publish_via_partition_root` è true, il numero della tabella logica corrisponde a quello della tabella radice, mentre il numero della tabella fisica punta sempre alla partizione foglia.

### Fanout e arresto anticipato ordinato

- `FanoutBudget`: incapsula la finestra adattiva di `kv/flow`; `max_in_flight` determina il limite massimo di concorrenza per singola finestra.
- `AppendPlan::execute`: sottopone gli scan per finestra; il chiamante li esegue in concorrenza all'interno della finestra. Il numero di finestre cresce linearmente con il numero di partizioni, mantenendo limitato il numero di scan simultanei.
- `AppendPlan::execute_stream`: ogni pagina completata viene consegnata al chiamante per il consumo, senza conservare le righe delle partizioni storiche. Se la callback restituisce `ControlFlow::Break`, l'esecuzione si interrompe immediatamente, senza scansionare le partizioni successive; inoltre, all'inizio di ogni finestra viene verificato il budget dell'istruzione.
- `OrderedAppendPlan`: quando `ORDER BY` inizia con l'intera chiave di partizionamento per intervallo e non sono presenti predicati di filtro residui, esegue la scansione in ordine di partizione e si arresta anticipatamente. Le partizioni predefinite, le strategie non basate su intervalli o le ordinazioni non allineate fanno automaticamente tornare a un normale `Append`. Se le pagine brevi non vengono esaurite, la situazione viene considerata una violazione da parte del chiamante.

### Spostamento di righe tra partizioni

- `MovePlan`: percorsi di origine e destinazione, chiavi di partizionamento a due livelli, righe vecchia e nuova e relativi elementi di indice, vincoli di unicità da riesaminare.
- `move_row`: blocca la vecchia riga e ne verifica che i valori corrispondano a quelli previsti dal piano; elimina la vecchia riga e gli indici, verifica i confini di destinazione e i vincoli di unicità, quindi inserisce la nuova riga e gli indici. Segue l'ordine di PostgreSQL per attivare `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` e `RETURNING`; l'evento `BEFORE UPDATE` trasporta sia i valori OLD che NEW. In caso di discrepanza nei valori bloccati, restituisce `40001` per evitare lo spostamento di righe già modificate da transazioni concorrenti.
- Quando le tabelle fisiche di origine e destinazione differiscono, `MoveTxnReq::forbid_one_pc` è sempre true; il backend restituisce comunque un errore in caso di tentativo di commit in una fase.
- `MoveHost`: chiamante `!Send` per il blocco all'interno della transazione, la lettura e la scrittura di righe e indici, il controllo di unicità e l'attivazione dei trigger.
