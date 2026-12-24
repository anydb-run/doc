# anydb_index

Clàran-innse dàrna ìre, luachan cruinneachaidh, clàran-innse vectar agus làn-lìonadh air-loidhne anydb.

Tha an còdachadh iuchair-luach co-ionann gu teann ri TiKV 9 `IndexScanExecutor`: tha clàr-innse cruinneachaidh sònraichte a' sgrìobhadh gu `IndexValueForClusteredIndexVersion1`; aig clàran-innse àbhaisteach, cuirtear an làimhseachair ris an deireadh iuchrach; tha brìgh dhealbhach aig `NULLS DISTINCT` agus `NULLS NOT DISTINCT` ann an PostgreSQL. Luachaidh tèar a' chlàr-innse pàirt agus an clàr-innse abairt an abairt ionadail mus tèid a sgrìobhadh; stòrasar colbhan còmhdaichte le `INCLUDE` mar luachan ionadail, agus nì `KvScan` an dì-chòdachadh gun a bhith ga chur sìos gu TiKV.

Tha clàran

## Cleachdadh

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

  // Dhì-dhèantaich e colanan euchail, colanan INCLUDE is earrainn, gun dhiòthail a' dhol air ais don chlàr.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Eadar-aghaidh

### Euchail is luach

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` ochd bhaitean seasmhach; bidh `Common` (a' toirt a-steach gach clàr Mode A) a' cleachdadh cinn tùs `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: a' deimhead a bheil earrainn is comharra luach a leudaich a rèir `UNIQUE NULLS [NOT] DISTINCT`; `IndexSpec::key_of` a' còdadh an euchail a-mhàin, airson a chleachdadh a-rithist le sguabadh is innseach còmhdach.
- `IndexSpec` a' cur toiseach-euchail eucail roinn ann am putan nuair a thathar ga chleachdadh an toiseach; chan eil earrainnean is dhì-dhèantadh an dèidh sin a' dearbhadh a' chumaidh a-rithist.
- `IndexSpec::decode`: a' till colanan euchail, colanan `INCLUDE` is earrainn.
- `supports_tikv_index_pushdown`: a' tilleadh `false` ma tha colann `INCLUDE` ann.

### Innseach pàirteach is innseach abhartais

- `ExprPlan`: air a chompàil le `compile_expr` bho bhaitean san roimh-chlàr, a' cleachdadh a-rithist luachadh IR flassach `anydb_expr`.
- `Maintainer::on_update`: nuair a bidh am binn ag atharrachadh eadar `false/NULL <-> true`, chan eil ach earrainn an cois a' cur ris no a' toir air falbh.

### Innseach beactair

- `KvHnsw`: raointean euchail do roinnean coimseach, roinnean beactair, roinnean maise is cuairt aghaidh-chur a chèile; tha sgop Mode A na dhìoladh nàdarra.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: sgrìobhadh, a' cur a chèile, maise is lorg; bidh an lorg a' cur ri raon cuingealaichte air graf sgaoileach, chan eil e a' dol air ais gu sganadh beactair slàinte.
- `KvHnswIndex::with_logical_prefix`: ag ath-thighinn toiseach-euchail loidsgeach an neach-cuir an àite toiseach-euchail clàr fiosaigeach SQL, gus Valkey Search is einnseanan nach e SQL a chleachdadh aon chumail ann raointean eagraachaidh is faighinn air falbh eileag.
- `KvHnswIndex::with_hnsw_params`: a' sònrachadh `M` is `EF_CONSTRUCTION` a thathar a' cleachdadh aig a' chiad sgrìobhadh roinnean sònrachaidh.
- `UpperLayerCache`: putan leughadh-a-mhàin air roinnean coimseach stèidhichte air `BoundedLru`; nuair a bhithear a' lorg, chan eil roinnean maise a' leughadh a bharrachd, chan eil an cur a chèile ach a' cur às do chumhachd eucail a chaidh ath-sgrìobhadh.

### Cur air ais san loidhne

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: a' toirt co-dhùnadh a rèir staid, a bheil sgrìobhadh is sguabadh air an cumail.
- `write_reorg_batch`: a' sgrìobhadh àireamh chuingealaichte de bheachdan eachdraidh ann an aon ghnìomh TiKV; ma thilleadh aon-ghnìomh `one_pc_commit_ts`, tha e a' crìochnachadh gu dìreach, gun `Commit` a bharrachd. Ma tha e dà-ghnìomh, bheir e an luach as motha eadar `min_commit_ts` is `tso`; ma fhaillig an cur an àite, bheir e a' bheagan a th' ann airson na glasan a thilleadh. Chan eil earrainn `NULLS DISTINCT` air a sguirteadh a' cur `Assertion::NotExist` a bharrachd, agus chan eil cur air ais a-rithist a' cur a-mach còmhstri uaineach a mheas gu mearacht.
