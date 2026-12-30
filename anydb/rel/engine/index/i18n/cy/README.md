# anydb_index

Mynediadau ail-lefel, gwerthoedd clwstwr, mynediadau fector a phleni ar-lein anydb.

Mae codiad allwedd-gwerth yn cyd-fynd yn fanwl ag `IndexScanExecutor` TiKV 9: mae mynediad clwstwr unigryw yn cael ei ysgrifennu i `IndexValueForClusteredIndexVersion1`, mae mynediad arferol yn ychwanegu'r drin at ben ddiwedd yr allwedd, ac mae gan `NULLS DISTINCT` a `NULLS NOT DISTINCT` PostgreSQL ystyr pendant. Cyn eu hysgrifennu, mae mynediadau rhannol a mynediadau mynegiadau yn cael eu gwerthuso'n lleol; mae colofnau `INCLUDE` cwmpasol yn cael eu storio fel gwerthoedd lleol, a'u dehongli gan `KvScan` heb eu gwthio i lawr i TiKV.

Mae'r mynediad fector yn darparu tabl cyfagos KV a threfn binaraidd `VectorFloat32`, wedi'i rannu yn ôl `[0x04, scope]` o Fodd A, ac yn cefnogi chwiliadau L2, cosin a chynnyrch mewnol. Mae adeiladu mynediad ar-lein yn defnyddio peiriant statws `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`, ac dim ond pan fydd yn `Public` y mae'n weladwy i'r optimeiddiwr.

## Defnydd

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

  // Dehongli colofnau'r allwedd, colofnau `INCLUDE` a'r drin, heb fod angen dychwelyd i'r tabl.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Rhyngwyneb

### Allwedd a gwerth

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` wyth bait wedi'i sefydlogi; mae `Common` (sy'n cynnwys pob tabl Mode A) yn defnyddio'r pen fersiynol `tail_len | 125 | 1 | 127 | u16_be(len)`。
- `IndexSpec::entry`: Penderfynwch a yw'n ychwanegu'r ddelw a'r nodi gwerth yn ôl `UNIQUE NULLS [NOT] DISTINCT`; dim ond y allwedd y mae `IndexSpec::key_of` yn ei chodio, ar gyfer aildefnyddio mewn dileu a thablau mynediad drosi。
- `IndexSpec` yn storio rhagflaenydd allwedd cyffredin yn y storfa gofal am y tro cyntaf y caiff ei ddefnyddio; nid yw cofnodion a dadcodio dilynol yn gwirio'r drefn eto。
- `IndexSpec::decode`: Adfer colofnau allwedd, colofnau `INCLUDE` a'r ddelw。
- `supports_tikv_index_pushdown`: Pan fo colofnau `INCLUDE` yn bodoli, dychwelwch `false`。

### Mynediadau rhannol a mynediadau mynegiadau

- `ExprPlan`: Cynhyrchir gan `compile_expr` o ffeiliau baid yn y catalog, gan aildefnyddio gwerthusiad IR fflat `anydb_expr`。
- `Maintainer::on_update`: Pan fydd y rhagdybiaeth yn newid rhwng `false/NULL <-> true`, ychwanegwch neu ddilewch y cofnod cyfatebol yn unig。

### Mynediadau fector

- `KvHnsw`: Yr ystod allweddau ar gyfer rhesi cyfagos, rhesi fector, rhesi cloddiau a'r ciw i'w uno; mae cwmpas Mode A yn eu gwahanu'n naturiol。
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: Ysgrifennu, uno, cloddiau a chwiliadu; mae chwiliadu'n defnyddio cymdogaeth ffiniedig i gwblhau'r graff gwan, heb ddirywio'n sganio fector llawn。
- `KvHnswIndex::with_logical_prefix`: Disodli rhagflaenydd ffisegol y tabl SQL â rhagflaenydd rhesymegol y galw, er mwyn i beiriannau nad ydynt yn SQL fel Valkey Search rannu'r un gweithrediad mewn trefniadau a meysydd adferiad gwahanol。
- `KvHnswIndex::with_hnsw_params`: Pennwch `M` a `EF_CONSTRUCTION` a ddefnyddir wrth ysgrifennu'r rhes ffurfweddu gyntaf。
- `UpperLayerCache`: Storfa gofal darllen-unig ar gyfer rhesi cyfagos, yn seiliedig ar `BoundedLru`; pan fydd yn cyd-fynd, ni darlawnir rhesi cloddiau ychwanegol, ac mae uno'n anghyflawni dim ond yr allweddau a adnewyddwyd。

### Aileni ar-lein

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: Penderfynwch a yw'n cynnal ysgrifennu a dileu yn ôl y cyflwr。
- `write_reorg_batch`: Ysgrifennwch nifer ffiniedig o gofnodion hanesyddol mewn un trafodiad TiKV; pan fydd cam cyntaf y cyflwyno'n dychwelyd `one_pc_commit_ts`, gorffennwch yn syth heb anfon `Commit` ychwanegol. Ar gyfer cyflwyno dau gam, dewiswch y gwerth mwyaf rhwng `min_commit_ts` a `tso`; os methu'r cyflwyno, ceisiwch ddadwneud y cloiau. Nid yw cofnodion a ddirywiodd o `NULLS DISTINCT` yn ychwanegu `Assertion::NotExist` bellach, ac ni fydd ail-lenwi'n canfod gwrthdaro unigryw yn anghywir。
