# anydb_index

Sekundära index, klustrade värden, vektorindex och onlineåterfyllning i anydb.

Nyckel-värde-kodningen följer strikt TiKV 9:s `IndexScanExecutor`: unika klustrade index skrivs som `IndexValueForClusteredIndexVersion1`, medan vanliga index lägger handtaget i slutet av nyckeln. PostgreSQL:s `NULLS DISTINCT` och `NULLS NOT DISTINCT` har båda en fastställd semantik. Delvisa index och uttrycksindex utvärderas lokalt innan inskrivning, och `INCLUDE`-kolumner lagras som lokala värden som avkodas av `KvScan` utan att pushas ner till TiKV.

Vektorindex tillhandahåller en KV-grannliststruktur och ett binärt layoutformat för `VectorFloat32`, partitionerad enligt Mode A:s `[0x04, scope]`, med stöd för L2-, cosinus- och inre produkt-sökning. Onlinebyggning av index använder tillståndsmaskinen `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`, där endast `Public` är synlig för optimeraren.

## Användning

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

  // Avkoda nyckelkolumner, INCLUDE-kolumner och handtag utan att behöva slå upp tabellen igen.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Gränssnitt

### Nyckel och värde

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` med fasta åtta byte; `Common` (som inkluderar alla Mode A-tabeller) använder en versionsstyrd rubrik `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: avgör baserat på `UNIQUE NULLS [NOT] DISTINCT` om handtaget och värdemarkeringen ska läggas till; `IndexSpec::key_of` kodar endast nyckeln, avsedd för radering och återanvändning i överskrivande index.
- `IndexSpec` cachar den delade nyckelprefixen vid första användningen; efterföljande poster och avkodning validerar inte layouten på nytt.
- `IndexSpec::decode`: återställer nyckelkolumner, `INCLUDE`-kolumner och handtag.
- `supports_tikv_index_pushdown`: returnerar `false` om `INCLUDE`-kolumner finns.

### Delvisa index och uttrycksindex

- `ExprPlan`: kompileras från byter i katalogen via `compile_expr` och återanvänder den platta IR-utvärderingen från `anydb_expr`.
- `Maintainer::on_update`: när predikatet växlar mellan `false/NULL <-> true` läggs endast motsvarande poster till eller tas bort.

### Vektorindex

- `KvHnsw`: nyckelintervall för grannposter, vektorposter, tombstone-poster och kön för poster som ska slås samman; Mode A-domäner isoleras naturligt.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: för inskrivning, sammanslagning, tombstone-markering och sökning; sökningen kompletterar med ett begränsat grannskap på den glesa grafen och degraderas inte till en fullständig vektorskanning.
- `KvHnswIndex::with_logical_prefix`: ersätter SQL-tabellens fysiska prefix med anroparens logiska prefix, så att Valkey Search och andra icke-SQL-motorer kan dela samma implementering inom separata organisations- och återvinningsdomäner.
- `KvHnswIndex::with_hnsw_params`: anger `M` och `EF_CONSTRUCTION` som används när konfigurationsposten skrivs för första gången.
- `UpperLayerCache`: en skrivskyddad cache för grannposter baserad på `BoundedLru`; vid träff läses inga extra tombstone-poster, och sammanslagning ogiltigförklarar endast de nycklar som skrivits om.

### Onlineåterfyllning

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: avgör baserat på tillståndet om inskrivningar och raderingar ska underhållas.
- `write_reorg_batch`: skriver ett begränsat antal historiska poster inom en TiKV-transaktion. Om enfas-committen returnerar `one_pc_commit_ts` avslutas operationen direkt utan att skicka en kompletterande `Commit`. Vid tvåfas-committ väljs det största värdet av `min_commit_ts` och `tso`; om committen misslyckas försöker systemet återkalla låsen. `NULLS DISTINCT`-nedgraderade poster bifogas inte längre med `Assertion::NotExist`, så upprepad återfyllning orsakar inte felaktiga unikhetskonflikter.
