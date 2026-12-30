# anydb_index

anydb's sekundære indekser, klyngværdier, vektorindekser og online backfill.

Nøgle-værdi-kodning er i strikt overensstemmelse med TiKV 9's `IndexScanExecutor`: unike klyngede indekser skrives til `IndexValueForClusteredIndexVersion1`, almindelige indekser føjer håndtaget til nøgleens slutning, PostgreSQL's `NULLS DISTINCT` og `NULLS NOT DISTINCT` har begge defineret semantik. Delvise indekser og udtryksindekser evalueres lokalt før skrivning, `INCLUDE`-dækkende kolonner opbevares som lokale værdier og afkodes af `KvScan` i stedet for at blive pushet ned til TiKV.

Vektorindekser tilbyder KV-nabolister og `VectorFloat32`-binærlayout, partitioneret efter Mode A's `[0x04, scope]`, med understøttelse af L2, cosinus og indre-produkt-søgning. Online indeksoprettelse bruger tilstandsautomatens `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`, hvor kun `Public` er synlig for optimeren.

## Brug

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

  // Afkoder tilbage til nøglekolonner, INCLUDE-kolonner og håndtag, uden at skulle slå op i tabellen.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Grænseflade

### Nøgler og værdier

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` fast otte byte; `Common` (inklusive alle Mode A-tabeller) bruger versioneret header `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: beslutter ud fra `UNIQUE NULLS [NOT] DISTINCT`, om håndtag og værdimærkat skal tilføjes; `IndexSpec::key_of` koder kun nøglen, til genanvendelse ved sletning og dækkende indekser.
- `IndexSpec` cacherer den delte nøglepræfiks ved første brug, så efterfølgende poster og afkodning ikke gentager layoutvalidering.
- `IndexSpec::decode`: gendanner nøglekolonner, `INCLUDE`-kolonner og håndtag.
- `supports_tikv_index_pushdown`: returnerer `false`, når `INCLUDE`-kolonner er til stede.

### Delvise og udtryksindekser

- `ExprPlan`: compileres af `compile_expr` fra katalogets bytes, genanvender `anydb_expr`s flade IR-evaluering.
- `Maintainer::on_update`: når prædikaten skifter mellem `false/NULL` og `true`, tilføjes eller fjernes kun de tilsvarende poster.

### Vektorindekser

- `KvHnsw`: nøglespandır for naboposter, vektorposter, gravstenposter og køen til konsolidering; Mode A-scope'ene isolerer naturligt.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: skrivning, konsolidering, gravsten og søgning; søgning udfyldes på sparsede grafer med begrænsede naboer og degenererer ikke til fuld vektorscanning.
- `KvHnswIndex::with_logical_prefix`: erstatter SQL-fysisk tabelpræfiks med kaldendes logiske præfiks, så ikke-SQL-motorer som Valkey Search kan dele samme implementering tværs uafhængige organisering- og genopretningsdomæner.
- `KvHnswIndex::with_hnsw_params`: angiver `M` og `EF_CONSTRUCTION` ved første skrivning af konfigurationsrækken.
- `UpperLayerCache`: læsekrav-cache for naboposter baseret på `BoundedLru`; ved hit læses gravstenposter ikke yderligere, konsolidering invaliderer kun de omskrevne nøgler.

### Online backfill

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: afgør ud fra tilstanden, om skrivning og sletning skal vedligeholdes.
- `write_reorg_batch`：skriver et begrænset antal historiske poster i en enkelt TiKV-transaktion; når énfase-commit returnerer `one_pc_commit_ts`, afslutter processen direkte uden at udsende `Commit`. I tofase-commit tages den største værdi af `min_commit_ts` og `tso`, og ved et mislykket commit forsøges det at rulle låse tilbage. `NULLS DISTINCT`-nedsænkede poster får ikke længere vedlagt `Assertion::NotExist`, så gentagen backfill vil ikke fejlagtigt vurdere en entydighedskonflikt.
