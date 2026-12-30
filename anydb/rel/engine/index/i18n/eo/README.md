# anydb_index

Duaarangaj indeksoj, konglomataj valoroj, vektoraj indeksoj kaj enreta retroplenado de anydb.

La ŝlosilvaloraj kodadoj strikte kongruas kun TiKV 9 `IndexScanExecutor`: unika konglomata indekso skribas `IndexValueForClusteredIndexVersion1`; ordinara indekso aldonas la manon ĉe la ŝlosila fino; `NULLS DISTINCT` kaj `NULLS NOT DISTINCT` de PostgreSQL havas determinitan semantikon. Partaj kaj esprimaj indeksoj estas loke kalkulitaj antaŭ skribo; la `INCLUDE`-kovraj kolumnoj konservas lokajn valorojn, kiujn `KvScan` dekodas, sen malsubigi al TiKV.

Vektoraj indeksoj provizas KV-adjacentajn tabelojn kaj `VectorFloat32`-binaran disponejon, zonigitajn laŭ Mode A `[0x04, scope]`, kaj subtenas serĉon per L2, kosinus kaj skalarprodukto. Enreta indekstokado uzas ŝtatemakinion `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; nur `Public` estas videbla al la optimumigilo.

## Uzado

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

  // Dekodi al ŝlosilaj kolumnoj, INCLUDE-kolumnoj kaj mano, sen bezono reveni al la tabelo.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfaco

### Ŝlosilo kaj valoro

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` fiksas ok bajtojn; `Common` (inkluzive de ĉiuj Mode A- tabeloj) uzas versian ĉefparton `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: laŭ `UNIQUE NULLS [NOT] DISTINCT` decidatas, ĉu aldoni manon kaj valoran markon; `IndexSpec::key_of` nur kodelas la ŝlosilon, por reuzo en forigo kaj kovra indekso.
- `IndexSpec` ĉe unua uzo kaŝmemoras la komunan ŝlosilan antaŭparton; posteaj eniroj kaj dekodado ne plu ripetegas la disponejon.
- `IndexSpec::decode`: restauras la ŝlosilajn kolumnojn, `INCLUDE`-kolumnojn kaj la manon.
- `supports_tikv_index_pushdown`: se ekzistas `INCLUDE`-kolumno, revenas `false`.

### Partaj kaj esprimaj indeksoj

- `ExprPlan`: kompilita per `compile_expr` el la bajtoj en la katalogo; reuzas la plat-IR-kaŭladon de `anydb_expr`.
- `Maintainer::on_update`: kiam la predikato ŝanĝiĝas inter `false/NULL <-> true`, nur aldoni aŭ forigi la koncernajn enirojn.

### Vektoraj indeksoj

- `KvHnsw`: ŝlosilintervaloj por adjacencareoj, vektorareoj, tombareoj kaj kunfandiĝa vico; la Mode A-sfero nature izolas.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: skribo, kunfando, tombego kaj serĉo; serĉo sur maldensa grafo plibonigas per limigita najbareco kaj ne degeneras al tuta vektor-skanado.
- `KvHnswIndex::with_logical_prefix`: anstataŭas la SQL-fizikan tabelan antaŭparton per la logika antaŭparto de la vokanto, por ke Valkey Search kaj aliaj ne-SIL-inĵenoj komunu la saman implementon en sendependa organizado kaj rekuprado-sfero.
- `KvHnswIndex::with_hnsw_params`: indikas la `M` kaj `EF_CONSTRUCTION` uzatajn ĉe unua skribo de la agorda reo.
- `UpperLayerCache`: nurlegi kaŝmemoro por adjacencareoj baze de `BoundedLru`; ĉe trafiko neniam pliligas tombareon, kunfando nur nevalidigas la skribitajn ŝlosilojn.

### Enreta retroplenado

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: laŭ stato decidas, ĉu mantenadi skribojn kaj forigojn.
- `write_reorg_batch`: skribas limigitan nombron de historiaj eniroj en unu TiKV-traĵo; ĉe unufaza commit kiu revenas `one_pc_commit_ts`, simple finiĝas sen aldoni `Commit`. Duĝefa commit prenas la pli grandan valoron de `min_commit_ts` kaj `tso`; malsukcesa commit provos ruli for la ŝlosilojn. `NULLS DISTINCT`-malklassigitaj eniroj ne plu havas `Assertion::NotExist`, do ripetata retroplenado ne misjuĝas unikecan konfenton.
