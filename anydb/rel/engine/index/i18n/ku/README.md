# anydb_index

Indeksa duyemîn, nirxên klasterî, indeksa vektorî û tijîkirina serhêl a anydb.

Kodkirina key-value bi awayekî hişk bi `IndexScanExecutor` ya TiKV 9 re li hev tê: ji bo indeksa klasterî ya yekta `IndexValueForClusteredIndexVersion1` tê nivîsandin; di indeksên asayî de handle li dawiya key tê zêdekirin; `NULLS DISTINCT` û `NULLS NOT DISTINCT` yên PostgreSQL her du jî wateyên diyarkirî hene. Indeksên beşî û indeksên ekspresyonî berî nivîsandinê li herêmî tên nirxandin; stûnên ku `INCLUDE` digire di nav nirxên herêmî de tên hilanîn û ji aliyê `KvScan` ve tên dekodekirin, ne ku ji bo TiKV bên şandin.

Indeksa vektorî tabloya cîranatiyê ya KV û rêzkirina bînarî ya `VectorFloat32` pêşkêş dike; li gorî Mode A bi `[0x04, scope]` tê parçekirin û piştgirî dide lêgerîna L2, kosînus û berheva hundirîn. Avakirina serhêl makîneya rewşê ya `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` bi kar tîne; tenê `Public` ji bo optimîzekerê dîtinbar e.

## Bikaranîn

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

  // Stûnên keyê, stûnên INCLUDE û handle dekode bikin, bêyî vegerandina tabloyê.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Navgîn

### Key û nirx

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` bi heşt byteyên sabît; `Common` (ku hemû tabloyên Mode A dihewîne) sernavê guhêrbar ê `tail_len | 125 | 1 | 127 | u16_be(len)` bi kar tîne.
- `IndexSpec::entry`: li gorî `UNIQUE NULLS [NOT] DISTINCT` biryar dide ka handle û nîşana nirxê bên zêdekirin an na; `IndexSpec::key_of` tenê key kod dike, ji bo ji nû ve bikaranîna indeksên jêbirin û sernivîsandinê.
- `IndexSpec` di bikaranîna yekem de pêşpêşiya keyê ya hevpar depokirî dike; di ketinên paşîn û dekodekirinê de êdî şêweyê dubare nake.
- `IndexSpec::decode`: stûnên keyê, stûnên `INCLUDE` û handle ji nû ve çê dike.
- `supports_tikv_index_pushdown`: dema stûnên `INCLUDE` hebin `false` vedigerîne.

### Indeksên beşî û indeksên ekspresyonî

- `ExprPlan`: ji aliyê `compile_expr` ve ji byteyên di peldankê de tê kompîlekirin û nirxandina IR-a rastkirî ya `anydb_expr` ji nû ve bi kar tîne.
- `Maintainer::on_update`: dema predicate di navbera `false/NULL <-> true` de diguhere, tenê ketinên têkildar tên zêdekirin an jêbirin.

### Indeksa vektorî

- `KvHnsw`: navberên keyê yên rêzên cîranatiyê, rêzên vektorî, rêzên qabarê û rêza li bendê ya ji bo yekkirinê; domainên Mode A bi xwezayî ji hev tên veqetandin.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: nivîsandin, yekkirin, qabar û lêgerîn; lêgerîn li ser grafê belengaz bi qada cîranatiyê ya sînordarkirî tê temamkirin û bi tu awayî nabe skanekî vektorî yê tam.
- `KvHnswIndex::with_logical_prefix`: pêşpêşiya mantiqî ya bangker pêşpêşiya fizîkî ya tabloya SQL diguherîne, da ku motorên ne-SQL ên wekî Valkey Search di organîzasyon û domainên veqetandî de heman pêkanînê hevpar bikar bînin.
- `KvHnswIndex::with_hnsw_params`: `M` û `EF_CONSTRUCTION` ku di nivîsandina yekem a rêza konfîgurasyonê de tên bikaranîn destnîşan dike.
- `UpperLayerCache`: pêşbîrka tenê-xwendinê ya rêzên cîranatiyê ya li ser `BoundedLru` ava bûye; dema tê dîtin, rêzên qabarê yên zêde nayên xwendin û yekkirin tenê keyên hatine guhertin betal dike.

### Tijîkirina serhêl

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: li gorî rewşê biryar didin ka nivîsandin û jêbirin bên parastin an na.
- `write_reorg_batch`: di nav transekseyoneke TiKV de hejmareke sînordarkirî ya ketinên dîrokî dinivîse; di qonaxa yekem de dema `one_pc_commit_ts` tê vegerandin, pêvajoyê rasterast bi dawî dike û `Commit`-eke temamker nayê şandin. Di qonaxa duemîn de nirxa mezintir a `min_commit_ts` û `tso` tê hilbijartin; heke şandin têk biçe, bi heta ku kilît tên vegerandin. Ketinên ku ji ber `NULLS DISTINCT` hatine daxistin êdî `Assertion::NotExist` pê re nayên zêdekirin; tijîkirina dubare jî bi xeletî wekî nakokiya yekdîtiyê nayê nirxandin.
