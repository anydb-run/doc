# anydb_index

Hliðvísar, samsett gildi, vísir á vigrum og nýfyllsla í raðtíma í anydb.

Lykil- og gildauðritun er í nákvæmri samræmi við `IndexScanExecutor` í TiKV 9; einlu samsett vísir skráðist sem `IndexValueForClusteredIndexVersion1`, venjulegur vísir setur handfang við lykilinn, og bæði `NULLS DISTINCT` og `NULLS NOT DISTINCT` í PostgreSQL hafa ákvarðaða merkingu. Hlutvísar og jafnaðavísar eru ákvörðuð staðbundin áður en skráð er; `INCLUDE`-lokunarsýni geymast sem staðbundin gildi sem `KvScan` afkóðar án endurleiðingar til TiKV.

Vísir á vigrum veita lykil-gilda nágrannataflu og `VectorFloat32` tvíundaruppbyggingu, skiptir í hluta með `[0x04, scope]` í A-haftype, og styður L2, cosínus og innri margfalda leit. Rásfærslu vísargerð notar `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` stillunarvél; aðeins `Public` er sýnilegur fyrir endurbætara.

## Notkun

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

  // Afkóðar lykil-, `INCLUDE`- og handfangsútgjörðir, án þess að þurfa að fara aftur að borðinu.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Samtök

### Lyklar og gildi

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` fastir átta bátnir; `Common` (með öllum borðum í A-haftype) notar útgáfunúmeraðan höfuð `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: ákvarðar eftir `UNIQUE NULLS [NOT] DISTINCT` hvort handfangur skal setjast og hvaða gildamerkjur; `IndexSpec::key_of` kóðar aðeins lykilinn, til endurnotunar í eyðingu og lokunarvísun.
- `IndexSpec` geymir samning lykilbyrjun þegar fyrst notað er; eftirfarandi færslur og afköðun sannreyma ekki uppbygginguna aftur.
- `IndexSpec::decode`: endurheimtir lykil-, `INCLUDE`- og handfangsútgjörðir.
- `supports_tikv_index_pushdown`: skilar `false` þegar `INCLUDE`-sýni eru til staðar.

### Hlutvísar og jafnaðavísar

- `ExprPlan`: kóðað með `compile_expr` úr bæti í skrár; notar flat IR-gagnvinnslu `anydb_expr`.
- `Maintainer::on_update`: þegar spáir breytist á milli `false/NULL <-> true`, eru aðeins samsvarandi færslur bættar við eða fjarlægðar.

### Vísir á vigrum

- `KvHnsw`: lykilbil nágrannarasa, vigurrasa, grafsteinsrása og bíðandi samsetningaröðra; A-haftype svið er sjálfkraft sértakið.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: skráning, samsetning, grafsteinnir og leit; leit á þunnum grafi nýtir takmarkaðan nágrannaskilyrði til að fylla út og verður ekki að fullri vigrasíóun.
- `KvHnswIndex::with_logical_prefix`: skiptir lógískum fyrirpósti kallarans um fyrir líkamlegan SQL-borðarfyrirpóst, sem gerir Valkey Search og öðrum ó-SML-vélum kleift að deila sömu upplýsingaflutningi í sjálfstæðum skipulagi og endurnýtingarsviði.
- `KvHnswIndex::with_hnsw_params`: skilgreinir `M` og `EF_CONSTRUCTION` sem notuð eru við fyrstu skráningu stillingarborðs.
- `UpperLayerCache`: aðeins-læs geymsla á nágrannaröðum byggð á `BoundedLru`; við treffingu er ekki lesið grafsteinsrað aftur, og samsetning ógildir aðeins lyklana sem breytt var.

### Nýfyllsla í raðtíma

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: ákvarðar eftir stöðu hvort skráningar og eyðingar áframhalda.
- `write_reorg_batch`: skrir takmarkaðan fjölda fornfærslu í einni TiKV atvinnu; ef einafasa staðfesting skilar `one_pc_commit_ts` er lokið beint án þess að senda `Commit`. Tvíþátta staðfesting tekur stærra gildið af `min_commit_ts` og `tso`; ef staðfesting mistekst verða lók endurkölluð eins og mögulegt er. `NULLS DISTINCT`-lækkunarfærslur fá ekki lengra viðbúið `Assertion::NotExist`, og endurtekin fyllsla veldur ekki villum um einvöruhamtöfund.
