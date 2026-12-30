# anydb_index

anydb-ren bigarren mailako indizeak, balio bildukorrak, indize bektorialeak eta lineako berriz betetzea.

Gako-balioen kodetzea zorrotz bat dator TiKV 9-ko `IndexScanExecutor`-rekin: indize bildukor bakarra `IndexValueForClusteredIndexVersion1`-era idazten da; indize arruntek hatzmarka gakoaren amaieran gehitzen dute, eta PostgreSQL-ren `NULLS DISTINCT` eta `NULLS NOT DISTINCT` aukerek esanahi zehatza dute. Indize partzialak eta adierazpen-indizeak tokian bertan ebaluatzen dira idatzi aurretik; `INCLUDE`-ren zutabe estaltzaileak tokiko balio gisa gordetzen dira, eta `KvScan`-ek deskodetzen ditu, TiKV-era ez baitira bidaltzen.

Indize bektorialeek KV-ko auzokidetasun-taula eta `VectorFloat32`-ren formatu binarioa eskaintzen dute; A moduko `[0x04, scope]` partizioa erabiltzen dute, eta L2, kosinua eta barne-biderkaduraren bilaketak onartzen dituzte. Indizeen sorkuntza linealak `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` egoera-makina erabiltzen du; soilik `Public` ikusgarria da optimizagilearentzat.

## Erabilera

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

  // Deskodetu gako-zutabeak, INCLUDE zutabeak eta hatzmarka, taulara itzuli beharrik gabe.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfazea

### Gakoak eta balioak

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int`-k zortzi byte finkoak ditu; `Common`-k (Mode A-ko taula guztiak barne) honako buru bertsionatua erabiltzen du: `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT` araberarik erabakitzen du hatzmarka eta balio-marka gehitu behar diren ala ez; `IndexSpec::key_of`-k gakoak bakarrik kodetzen ditu, ezabatze- eta gainditze-indizeek berrerabil ditzaten.
- `IndexSpec`-k gakoaren aurrizki partekatua cachetan gordetzen du lehen aldiz erabiltzean; ondorengo sarrera eta deskodetzeek ez dute formatuaren egiaztapena berriro egiten.
- `IndexSpec::decode`: gako-zutabeak, `INCLUDE` zutabeak eta hatzmarka berrezartzen ditu.
- `supports_tikv_index_pushdown`: `INCLUDE` zutabeak badaude, `false` itzultzen du.

### Indize partzialak eta adierazpen-indizeak

- `ExprPlan`: `compile_expr`-ek katalogoko byteetatik konpilatzen du, eta `anydb_expr`-ren IR laua berrerabiltzen du ebaluatzeko.
- `Maintainer::on_update`: baldintza `false/NULL <-> true` artean aldatzen denean, dagokion sarrera bakarrik gehitzen edo kentzen du.

### Indize bektorialeak

- `KvHnsw`: auzokideen errenkaden, bektoreen errenkaden, hilerri-errenkaden eta bateratzeko ilararen gako-tarteak; Mode A-ren eremuek berez isolatzen dituzte.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone` eta `search`: idazteko, bateratzeko, hilerriak jartzeko eta bilatzeko eragiketak; bilaketak auzokidetasun-grafo esparsoan auzo mugatua erabiltzen du osatzeko, eta ez da bektoreen eskaneatze oso batera degradatzen.
- `KvHnswIndex::with_logical_prefix`: deitzailearen aurrizki logikoa SQL-eko taula fisikoaren aurrizkiarekin ordezten du; Valkey Search bezalako SQL ez diren motorrek implementazio bera parteka dezakete antolamendu eta berrerospen-eremu independenteetan.
- `KvHnswIndex::with_hnsw_params`: lehen idazketarako konfigurazio-eremuan erabiliko diren `M` eta `EF_CONSTRUCTION` balioak zehazten ditu.
- `UpperLayerCache`: `BoundedLru`-n oinarritutako auzokideen errenkaden irakurketa soilik duen cachea; ukitu egiten denean, ez du hilerri-errenkadarik gehiago irakurtzen, eta bateratzeak aldatutako gakoak bakarrik desaktibatzen ditu.

### Lineako berriz betetzea

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg` eta `Public`.
- `Maintainer::on_insert`, `on_delete` eta `backfill`: egoeraren arabera erabakitzen dute idazketak eta ezabaketak mantendu behar diren ala ez.
- `write_reorg_batch`: TiKV transakzio batean historikoetako sarrera kopuru mugatu bat idazten du; lehen faseko commit-ak `one_pc_commit_ts` itzultzen badu, prozesua zuzenean amaitzen da, `Commit` gehigarririk bidali gabe. Bigarren faseko commit-ak `min_commit_ts` eta `tso` balioen arteko handiena hartzen du; commit-ak huts egiten badu, blokeoak ahalik eta gehien atzera egiten ditu. `NULLS DISTINCT` maila jaitsitako sarrerek ez dute `Assertion::NotExist` gehitzen; berriz betetze bikoitzek ez dute bakankotasun-kolapso faltsurik hautemango.
