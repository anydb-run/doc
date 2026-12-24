# anydb_index

Sekundærindeksar, klusterverdier, vektorindeksar og online-tilbakefylling i anydb.

Nøkkel-verdi-koding er strengt i samsvar med TiKV 9 `IndexScanExecutor`: unike klusterindeks skriv `IndexValueForClusteredIndexVersion1`, vanlege indeks legg hankelen til nøkkelslauken, PostgreSQL si `NULLS DISTINCT` og `NULLS NOT DISTINCT` har begge deterministisk semantikk. Delvise indeks og uttrykksindeks blir evaluerast lokalt før skriving, `INCLUDE`-dekningssøyler lagrast som lokale verdiar og blir dekoderast av `KvScan` i staden for å pushast ned til TiKV.

Vektorindeks tilbyr KV-naboliste og `VectorFloat32`-binærlagn, partisert etter Mode A sin `[0x04, scope]`, med støtte for L2, cosinus og indre produkt-henting. Online-indeksbygging bruker `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`-tilstandsautomat, og berre `Public` er synleg for optimaliseraren.

## Bruk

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

  // Dekodering tilbake til nøkkelsøyler, INCLUDE-søyler og hankelen, utan tabellhenting.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfasar

### Nøkkelar og verdiar

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` faste åtte byte; `Common` (inkludert alle Mode A-tabellar) bruker versjonert hode `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: bestemmer om hankelen skal leggast til og om verdimerke skal brukast, basert på `UNIQUE NULLS [NOT] DISTINCT`; `IndexSpec::key_of` koder berre nøkkelen, for gjenbruk ved sletting og dekningsindeks.
- `IndexSpec` kasher den delte nøkkelprefikset ved første bruk; seinare element og dekoding validerer ikkje layouten på nytt.
- `IndexSpec::decode`: gjenopprettar nøkkelsøyler, `INCLUDE`-søyler og hankelen.
- `supports_tikv_index_pushdown`: returnerer `false` når det finst `INCLUDE`-søyler.

### Delvise og uttrykksindeksar

- `ExprPlan`: blir kompilerast frå bytekode i katalogen av `compile_expr`, gjenbrukar den flate IR-evalueringa frå `anydb_expr`.
- `Maintainer::on_update`: når predikatet endrar seg mellom `false/NULL <-> true`, berre tilføying og sletting av tilsvarende element.

### Vektorindeks

- `KvHnsw`: nøkkelsområde for naboregler, vektoregler, gravreglar og samansmeltingskø; Mode A-område er naturleg isolert.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: skriving, samlag, gravmerking og henting; henting på tynne grafar blir komplettert med avgrensa nabolag og degraderast ikkje til full vektorsøk.
- `KvHnswIndex::with_logical_prefix`: erstattar det fysiske SQL-tabellprefikset med kallar sine logiske prefiks, slik at ikkje-SQL-motorar som Valkey Search kan dele den same implementasjonen med eigne organisering- og gjenhavingsområde.
- `KvHnswIndex::with_hnsw_params`: spesifiserer `M` og `EF_CONSTRUCTION` som brukast når konfigurasjonsregelen skrivast ved første skriving.
- `UpperLayerCache`: berre-lesande kach for naboregler basert på `BoundedLru`; ved treff blir gravreglar ikkje lesne ekstra, samlag gjer berre skrivne nøkkelar ugyldige.

### Online-tilbakefylling

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: avgjerer basert på tilstanda om skriving og sletting skal vedlikast.
- `write_reorg_batch`: skriv ein avgrensa mengd historiske element i éin TiKV-transaksjon; ved énfase-kommitt returnerer `one_pc_commit_ts` og sluttar direkte utan å sende `Commit`. Twåfase-kommitt tek den største av `min_commit_ts` og `tso`, og ved kommitten feilast blir låsar rulla tilbake så langt mogleg. `NULLS DISTINCT`-nedgraderings-element får ikkje lenger `Assertion::NotExist` påsett, og doble tilbakefylling gjev ikkje feilaktig unik kollisjon.
