# anydb_index

Innéacsanna seachtracha, luachanna comhthráthaithe, innéacsanna veicteora agus fillteach ar líne in anydb.

Tá códecadh eochair-luach go docht comhchomhair le TiKV 9 `IndexScanExecutor`: scríobhtar innéacs comhthráthaithe uathúil go `IndexValueForClusteredIndexVersion1`; i ngnáth-innéacs, cuirtear an láimhseáil ag deireadh na h-eochrach; tá brí chinnte ag baint le `NULLS DISTINCT` agus `NULLS NOT DISTINCT` in PostgreSQL. Ríomhtar innéacsanna páirteacha agus innéacsanna slonn go háitiúil sula n-éiríonn an scríobh; stóráiltear colúin chloíche `INCLUDE` mar luachanna áitiúla agus déanann `KvScan` iad a dhíchódú gan iad a phasctadh síos chuig TiKV.

Soláthraíonn innéacsanna veicteora tábla comharsanachta KV agus leagan amach déach `VectorFloat32`; déantar páirteáil de réir `[0x04, scope]` i Modh A, agus tacaítear le cuardach L2, cosán agus táirge inmheánach. Úsáideann tógáil ar líne an mheaisín-staid `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; ní fheictear ach `Public` don bhfeabhsaitheoir.

## Úsáid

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

  // Díchódaíonn ar ais chuig colúin eochrach, colúin `INCLUDE` agus an láimhseáil, gan gá le filleadh ar an tábla.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Comhéadan

### Eochracha agus luachanna

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: is 8 bhlíathair seasta é `Int`; úsáideann `Common` (lena n-áirítear gach tábla Modh A) ceann eagránaithe `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: cinntear de réir `UNIQUE NULLS [NOT] DISTINCT` an gcuirtear an láimhseáil agus marc luach leis; ní chódúnn `IndexSpec::key_of` ach an eochair, chun í a úsáid le haghaidh scriosa agus clódhú innéacs.
- Nuair a úsáidtear `IndexSpec` den chéad uair, cuirtear réamhábhar eochrach comhroinnte i mbuaf; ní dhéanann iontrálacha ina dhiaidh sin ná díchódaithe an leagan amach a sheiceáil arís.
- `IndexSpec::decode`: dhéanann sé colúin eochrach, colúin `INCLUDE` agus an láimhseáil a aisghabháil.
- `supports_tikv_index_pushdown`: tarraingíonn sé `false` nuair a bhíonn colúin `INCLUDE` ann.

### Innéacsanna páirteacha agus innéacsanna slonn

- `ExprPlan`: déanann `compile_expr` é a chompileáil ó bhaitheanna sa chatalóg, agus athúsáidtear luacháil IR leathaithe `anydb_expr`.
- `Maintainer::on_update`: nuair a athraíonn an coinníoll idir `false/NULL <-> true`, ní dhéantar ach na hiontrálacha comhfhreagracha a chur leis nó a scriosadh.

### Innéacsanna veicteora

- `KvHnsw`: réimsí eochrach do shraitheanna comharsanachta, sraitheanna veicteora, sraitheanna leac-clibe agus an scuaine le haghaidh comhcheangail; scarann raon Modh A iad go nádúrtha.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: scríobh, comhcheangal, leac-clibe agus cuardach; comhcheangaileann an cuardach ar ghráaf caol trí ghaileas teoranta, gan an scanadh veicteora iomlán a dhéanamh.
- `KvHnswIndex::with_logical_prefix`: cuireann sé réamhábhar loighciúil an ghlaoiteora in áit réamhábhar fisiciúil an tábla SQL, ionas gur féidir an chur i bhfeidhm chéanna a roinnt ag inneall neamh-SQL amhail Valkey Search i réimsí eagraíochta agus athchúrsála ar leith.
- `KvHnswIndex::with_hnsw_params`: sonraíonn sé `M` agus `EF_CONSTRUCTION` a úsáidtear nuair a scríobhtar an líne chumraíochta den chéad uair.
- `UpperLayerCache`: buaf léite-amháin do shraitheanna comharsanachta bunaithe ar `BoundedLru`; nuair a bhíonn buaite ann, ní léitear aon shraith leac-clibe bhreise, agus ní dhéanann an comhcheangal ach an eochair a athscríobhadh a dhíchumhachtú.

### Fillteach ar líne

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: cinntear de réir na staid an gcaithfear scríobh agus scriosadh a chothabháil.
- `write_reorg_batch`: scríobhtar méid teoranta d'iontrálacha stairiúla i ngníomh TiKV amháin; má thugann an chéad chéim `one_pc_commit_ts` ar ais, críochnaítear go díreach é gan `Commit` a sheoladh. I gcás dhá chéim, tógtar an luach is mó idir `min_commit_ts` agus `tso`; mura n-éiríonn leis an gcur chun iompair, déantar iarracht na glasanna a aisghabháil. Ní chuirtear `Assertion::NotExist` le hiontrálacha a d'íslíodh ó `NULLS DISTINCT`, agus ní dhéanann fillteach arís comhrac uathúlachta mícheart.
