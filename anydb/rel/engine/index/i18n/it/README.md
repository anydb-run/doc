# anydb_index

Indici secondari, valori clusterizzati, indici vettoriali e backfill online di anydb.

La codifica chiave-valore è rigorosamente allineata a `IndexScanExecutor` di TiKV 9: gli indici univoci clusterizzati scrivono `IndexValueForClusteredIndexVersion1`, gli indici normali aggiungono il gestore alla fine della chiave; `NULLS DISTINCT` e `NULLS NOT DISTINCT` di PostgreSQL hanno entrambi una semantica determinata. Gli indici parziali e gli indici espressivi vengono valutati localmente prima della scrittura; le colonne di copertura `INCLUDE` vengono salvate come valori locali, decodificati da `KvScan` senza pushdown a TiKV.

Gli indici vettoriali forniscono una tabella di adiacenza KV e un layout binario `VectorFloat32`, partizionati secondo `[0x04, scope]` di Mode A, con supporto per ricerche L2, coseno e prodotto scalare. La creazione online degli indici utilizza la macchina a stati `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; solo `Public` è visibile all'ottimizzatore.

## Utilizzo

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // Decodifica le colonne chiave, le colonne INCLUDE e il gestore, senza bisogno di tornare alla tabella.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfaccia

### Chiavi e valori

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` a otto byte fissi; `Common` (incluse tutte le tabelle Mode A) utilizza un'intestazione versionizzata `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: in base a `UNIQUE NULLS [NOT] DISTINCT`, decide se aggiungere il gestore e il marcatore del valore; `IndexSpec::key_of` codifica solo la chiave, per il riutilizzo in cancellazioni e indici di copertura.
- Al primo utilizzo, `IndexSpec` mette in cache il prefisso di chiave condiviso; le voci successive e la decodifica non rieseguono la validazione del layout.
- `IndexSpec::decode`: ripristina le colonne chiave, le colonne `INCLUDE` e il gestore.
- `supports_tikv_index_pushdown`: restituisce `false` in presenza di colonne `INCLUDE`.

### Indici parziali e indici espressivi

- `ExprPlan`: compilato da `compile_expr` dai byte presenti nel catalogo, riutilizza la valutazione dell'IR piatto di `anydb_expr`.
- `Maintainer::on_update`: quando il predicato cambia tra `false/NULL <-> true`, aggiunge o rimuove solo le voci corrispondenti.

### Indici vettoriali

- `KvHnsw`: intervalli di chiave per righe di adiacenza, righe vettoriali, righe di tombstone e code di merge pendenti; gli scope di Mode A sono naturalmente isolati.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: scrittura, merge, tombstone e ricerca; la ricerca su grafi sparsi completa con vicini delimitati senza degenerare in una scansione vettoriale completa.
- `KvHnswIndex::with_logical_prefix`: sostituisce il prefisso fisico SQL con il prefisso logico del chiamante, consentendo a motori non SQL come Valkey Search di condividere la stessa implementazione in domini di organizzazione e recupero indipendenti.
- `KvHnswIndex::with_hnsw_params`: specifica i valori `M` ed `EF_CONSTRUCTION` utilizzati alla prima scrittura della riga di configurazione.
- `UpperLayerCache`: cache in sola lettura delle righe di adiacenza basata su `BoundedLru`; in caso di hit non legge ulteriormente le righe di tombstone, e il merge invalida solo le chiavi riscritte.

### Backfill online

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: in base allo stato, decidono se mantenere la gestione di scritture e cancellazioni.
- `write_reorg_batch`: scrive un numero limitato di voci storiche in una transazione TiKV; quando il commit in una fase restituisce `one_pc_commit_ts`, termina direttamente senza emettere `Commit`. Il commit in due fasi adotta il maggiore tra `min_commit_ts` e `tso`; in caso di fallimento del commit tenta di rollare indietro i lock. Le voci degradate `NULLS DISTINCT` non aggiungono più `Assertion::NotExist`, evitando falsi positivi di conflitti di unicità nel backfill ripetuto.
