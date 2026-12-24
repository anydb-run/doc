# anydb_index

Secundaire indexen, clusteringwaarden, vectorindexen en online terugvullen van anydb.

De codering van sleutel-waardeparen is strikt afgestemd op TiKV 9 `IndexScanExecutor`: unieke clusteringindexen worden geschreven naar `IndexValueForClusteredIndexVersion1`, terwijl bij gewone indexen de handle aan het einde van de sleutel wordt toegevoegd. Zowel `NULLS DISTINCT` als `NULLS NOT DISTINCT` van PostgreSQL hebben een welgedefinieerde semantiek. Partiële indexen en expressie-indexen worden lokaal geëvalueerd vóór het schrijven; `INCLUDE`-kolommen worden als lokale waarden opgeslagen en door `KvScan` gedecodeerd, zonder naar TiKV te worden doorgeschuift.

Vectorindexen bieden een KV-buurlijst en een binaire lay-out voor `VectorFloat32`. Ze worden gepartitioneerd volgens `[0x04, scope]` van Mode A en ondersteunen L2-, cosinus- en inwendig-productzoekingen. Bij online indexaanmaak wordt de toestandsmachine `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` gebruikt; alleen `Public` is zichtbaar voor de optimizer.

## Gebruik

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

  // Decodeer terug naar sleutelkolommen, INCLUDE-kolommen en de handle, zonder terugverwijzing naar de tabel.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interface

### Sleutels en waarden

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: een vaste acht bytes voor `Int`; `Common` (inclusief alle Mode A-tabellen) gebruikt de versieheader `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: bepaalt op basis van `UNIQUE NULLS [NOT] DISTINCT` of de handle en het waardeteken worden toegevoegd; `IndexSpec::key_of` codeert alleen de sleutel, voor hergebruik bij verwijderen en overschrijven van indexen.
- `IndexSpec` cachel bij het eerste gebruik de gedeelde sleutelprefix, zodat latere vermeldingen en decoderingen de lay-out niet opnieuw hoeven te controleren.
- `IndexSpec::decode`: herstelt de sleutelkolommen, `INCLUDE`-kolommen en de handle.
- `supports_tikv_index_pushdown`: geeft `false` terug indien `INCLUDE`-kolommen aanwezig zijn.

### Partiële indexen en expressie-indexen

- `ExprPlan`: wordt door `compile_expr` gecompileerd vanuit de bytes in de catalogus en hergebruikt de platte IR-evaluatie van `anydb_expr`.
- `Maintainer::on_update`: wanneer de predicaat tussen `false/NULL <-> true` wisselt, worden alleen de corresponderende vermeldingen toegevoegd of verwijderd.

### Vectorindexen

- `KvHnsw`: sleutelbereiken voor adjacentierijen, vectorrijen, tombstonerijen en de wachtrij voor samenvoegen; de scope van modus A is van nature geïsoleerd.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: schrijven, samenvoegen, tombstonen en zoeken; zoeken op dunne grafen wordt voltooit via een begrensd naburheidsgebied en degenereert niet tot een volledige vectorscan.
- `KvHnswIndex::with_logical_prefix`: vervangt de fysieke SQL-tabelprefix door het logische prefix van de aanroeper, zodat niet-SQL-engine's zoals Valkey Search dezelfde implementatie kunnen delen binnen onafhankelijke ordenings- en herstelbereiken.
- `KvHnswIndex::with_hnsw_params`: specificeert de `M` en `EF_CONSTRUCTION` die worden gebruikt bij het schrijven van de eerste configuratierij.
- `UpperLayerCache`: alleen-lezen cache voor adjacentierijen op basis van `BoundedLru`; bij een hit wordt geen extra tombstonerij gelezen, samenvoegen deactiveert uitsluitend de geschreven sleutels.

### Online backfill

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: beslist op basis van de status of schrijven en verwijderen worden onderhouden.
- `write_reorg_batch`: schrijft een beperkt aantal historische items in één TiKV-transactie; bij eenphasecommit wordt `one_pc_commit_ts` teruggegeven en eindigt de operatie direct zonder een `Commit` na te sturen. Twee-fasecommit neemt de grotere waarde van `min_commit_ts` en `tso`; bij mislukken van de commit worden sloten zo mogelijk teruggedraaid. `NULLS DISTINCT`-gedemoveerde items hechten geen `Assertion::NotExist` meer toe, dubbele backfill geeft niet langer ten onrechte een unicity-conflict.
