# anydb_index

Индекси дараҷаи дуюм, қиматҳои кластерӣ, индекси векторӣ ва пуркунии онлайнӣ барои anydb.

Кодкунии калиду қимат ба `IndexScanExecutor`-и TiKV 9 қатъиян мутобиқ аст: индекси ягонаи кластерӣ ба `IndexValueForClusteredIndexVersion1` навишта мешавад; индекси оддӣ ҳандлро ба охири калима илова мекунад; ҳар ду `NULLS DISTINCT` ва `NULLS NOT DISTINCT`-и PostgreSQL маънои муайян доранд. Индекси қисмӣ ва индекси ифода пеш аз навиштан дар маҳал ҳисоб карда мешаванд; сутунҳои фарогирии `INCLUDE` ҳамчун қиматҳои маҳаллӣ нигоҳ дошта шуда, тавассути `KvScan` декод карда мешаванд ва ба TiKV фиристода намешаванд.

Индекси векторӣ ҷадвали ҳамсоягии KV ва тарҳи байнарӣи `VectorFloat32`-ро пешниҳод мекунад; тибқи Mode A бо `[0x04, scope]` ба қисмҳо ҷудо шуда, ҷустуҷӯи L2, косинусӣ ва ҳосили дохлӣро дастгирӣ мекунад. Сохтани индекси онлайнӣ аз автомати ҳолатии `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` истифода мебарад ва танҳо `Public` барои оптимизатор намоён аст.

## Истифода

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

  // Сутунҳои калимӣ, сутунҳои INCLUDE ва ҳандлро декод кардан, бе баргаштан ба ҷадвал.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Интерфейс

### Калима ва қимат

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int`-и собити ҳаштбайта; `Common` (ки ҳамаи ҷадвалҳои Mode A-ро дар бар мегирад) сари версиядоршударо истифода мебарад: `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: вобаста ба `UNIQUE NULLS [NOT] DISTINCT` муайян мекунад, ки оё ҳандл ва нишони қимат илова карда мешаванд; `IndexSpec::key_of` танҳо калимаро код мекунад ва барои истифодаи такрорӣ дар ҳазф ва индекси фарогир пешбинӣ шудааст.
- `IndexSpec` ҳангоми истиноди аввал пешаи умумии калидро кеш мекунад, оёёнкорҳои оянда ва декод дубора тарҳро тафтиш намекунанд.
- `IndexSpec::decode`: сутуни калид, сутуни `INCLUDE` ва дастакро барқарор мекунад.
- `supports_tikv_index_pushdown`: вақте сутуни `INCLUDE` вуҷуд дошта бошад, `false` бармегардонад.

### Индекси қисмӣ ва индекси ибора

- `ExprPlan`: тавассути `compile_expr` аз байтҳои каталог компил мешавад, арзёбии IR-и ҳамвори `anydb_expr`-ро истифода мекунад.
- `Maintainer::on_update`: вақте пешнаво байни `false/NULL <-> true` тағйир ёбад, танҳо оёёнкори мувофиқро илова ё ҳазф мекунад.

### Индекси векторӣ

- `KvHnsw`: фосилаи калидҳои сатҳи ҳамсоя, сатҳи векторӣ, сатҳи қабор ва навбати ҳамворкунӣ; соҳаи Mode A ба таври табиӣ ҷудо шудааст.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: навиштан, ҳамворкунӣ, қабор ва ҷустуҷӯ; ҷустуҷӯ дар графи кушод бо минтақаи маҳдуди ҳамсоягӣ пур мешавад, ба сканри пурраи векторӣ дигаргирӣ намеёбад.
- `KvHnswIndex::with_logical_prefix`: пешаи мантиқии равишкунандаро бо пешаи ҷисмии ядвали SQL иваз мекунад, то муҳаррикҳои ғайр-SQL монанд Valkey Search дар соҳаҳои мустақили ташкил ва барқароркунӣ як имкониятро иштирок мекунад.
- `KvHnswIndex::with_hnsw_params`: `M` ва `EF_CONSTRUCTION`-ро муайян мекунад, ки ҳангоми навишти аввалин сатҳи танзимот истифода мешаванд.
- `UpperLayerCache`: кешкунии танҳо-хонандагӣи сатҳи ҳамсоя бар асоси `BoundedLru`; ҳангоми задан сатҳи қабор бенови иловагӣ хонда намешавад, ҳамворкунӣ танҳо калидҳои ислоҳшударо ғайрисолим мекунад.

### Пуркунии дубораи онлайн

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: вобаста ба ҳолат ҳалли навиштан ва ҳазф карданро мекунад.
- `write_reorg_batch`: дар як TRANSACTION-и TiKV миқдори маҳдуди оёёнкорҳои таърихӣ нависанда; агар commit-и якмарҳалагӣ `one_pc_commit_ts`-ро баргардонад, бевосита анҷом меёбад ва `Commit`-ро иловагӣ иҷро намекунад. Commit-и ду-марҳалагӣ қимати баландтарро аз `min_commit_ts` ва `tso` мегирад, дар сурати нокомии commit кӯшиш мекунад қалфҳоро баргардонад. Оёёнкорҳои тадмини `NULLS DISTINCT` дигар `Assertion::NotExist`-ро илова намекунанд, пуркунии такрорӣ хатои муноқишаи ягонагиро ҳукм намекунад.
