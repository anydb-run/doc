# anydb_index

Indicii secundari, valorile de clusterizare, indicii vectoriali și reumplerea online în anydb.

Codificarea cheie-valoare este strict aliniată la `IndexScanExecutor` din TiKV 9: indicii unici de clusterizare se scriu în `IndexValueForClusteredIndexVersion1`, indicii obișnuiți adaugă handle-ul la sfârșitul cheii, iar `NULLS DISTINCT` și `NULLS NOT DISTINCT` din PostgreSQL au ambele semantică definită. Indicii parțiali și indicii pe expresii se evaluează local înainte de scriere; coloanele acoperite prin `INCLUDE` se stochează ca valori locale și sunt decodate de `KvScan`, fără pushdown către TiKV.

Indicii vectoriali oferă o listă de adiacență KV și un layout binar `VectorFloat32`, partiționați conform `[0x04, scope]` din Mode A, cu suport pentru căutare L2, cosinus și produs scalar. Construirea online a indicilor folosește mașina de stări `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; doar starea `Public` este vizibilă pentru optimizator.

## Utilizare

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

  // Decodare înapoi a coloanelor cheie, a coloanelor INCLUDE și a handle-ului, fără revenire la tabel.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfețe

### Chei și valori

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` fix, opt octeți; `Common` (inclusiv toate tabelele Mode A) utilizează un antet versiunat `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: decide, în funcție de `UNIQUE NULLS [NOT] DISTINCT`, dacă se adaugă handle-ul și markerul valorii; `IndexSpec::key_of` codifică doar cheia, pentru reutilizare la ștergere și indici de acoperire.
- La prima utilizare, `IndexSpec` cachează prefixul comun al cheilor; intrările și decodarea ulterioare nu mai validează layout-ul.
- `IndexSpec::decode`: reconstituie coloanele cheie, coloanele `INCLUDE` și handle-ul.
- `supports_tikv_index_pushdown`: returnează `false` când există coloane `INCLUDE`.

### Indici parțiali și indici pe expresii

- `ExprPlan`: compilat de `compile_expr` din biții stocați în director, reutilizând evaluarea IR aplatizată din `anydb_expr`.
- `Maintainer::on_update`: când predicatul se schimbă între `false/NULL <-> true`, se adaugă sau se șterge doar intrarea corespunzătoare.

### Indici vectoriali

- `KvHnsw`: intervale de chei pentru rândurile de adiacență, rândurile vectoriale, rândurile tombstone și coada de fuziune; domeniul Mode A asigură izolarea naturală.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: scriere, fuziune, tombstone și căutare; căutarea completează pe un graf rar cu o vecinătate mărginită, fără a degenera într-o scanare completă a vectorilor.
- `KvHnswIndex::with_logical_prefix`: înlocuiește prefixul fizic al tabelului SQL cu prefixul logic al apelantului, permițând motoarelor non-SQL, precum Valkey Search, să partajeze aceeași implementare în domenii de organizare și reciclare separate.
- `KvHnswIndex::with_hnsw_params`: specifică valorile `M` și `EF_CONSTRUCTION` utilizate la scrierea primei linii de configurare.
- `UpperLayerCache`: cache read-only pentru rândurile de adiacență, bazat pe `BoundedLru`; la un hit nu se citesc suplimentar rânduri tombstone, iar fuziunea invalidează doar cheile modificate.

### Reumplere online

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: decid în funcție de stare dacă se mențin operațiile de scriere și ștergere.
- `write_reorg_batch`: scrie într-o singură tranzacție TiKV un număr mărginit de intrări istorice; dacă commit-ul în una fază returnează `one_pc_commit_ts`, procesul se încheie direct, fără trimiterea unui `Commit` suplimentar. Pentru commit-ul în două faze, se ia valoarea mai mare dintre `min_commit_ts` și `tso`; în caz de eșec al commit-ului, se încearcă eliberarea blocărilor. Intrările degradate din `NULLS DISTINCT` nu mai includ `Assertion::NotExist`, astfel încât reumplerea duplicată nu va genera eronat un conflict de unicitate.
