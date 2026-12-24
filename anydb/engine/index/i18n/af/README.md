# anydb_index

anydb se sekondêre indekse, klusterwaardes, vektorindekse en aanlyn-terugvulling.

Sleutel-waarde-kodering is streng op TiKV 9 se `IndexScanExecutor` afgestem: unieke klusterindekse word na `IndexValueForClusteredIndexVersion1` geskryf, gewone indekse voeg die handvat aan die sleutieleinde by, en PostgreSQL se `NULLS DISTINCT` sowel as `NULLS NOT DISTINCT` het albei bepalende semantiek. Gedeeltelike en uitdrukkingsindekse word plaaslik geëvalueer voordat geskryf word; `INCLUDE`-dekkingkolomme word as plaaslike waardes gestoor en deur `KvScan` ontsluit, sonder om na TiKV af gedruk te word.

Vektorindekse bied 'n KV-aangrensendelyste en die `VectorFloat32`-binêre indeling, met partisionering volgens Mode A se `[0x04, scope]`, en ondersteun L2-, kosinus- en inproduksoektogte. Aanlyn indekbou gebruik die `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`-toestandsmasjien; slegs `Public` is vir die optimeerder sigbaar.

## Gebruik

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

  // Ontsluit sleutelkolomme, INCLUDE-kolomme en handvate, sonder om na die tabel terug te gaan.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Koppelvlak

### Sleutels en waardes

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` met 'n vaste agt grepe; `Common` (wat alle Mode A-tabelle insluit) gebruik die weergawehoofstuk `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: Beslis volgens `UNIQUE NULLS [NOT] DISTINCT` of die handvat en waardeteken bygevoeg moet word; `IndexSpec::key_of` kodeer slegs die sleutel, vir hergebruik deur verwyderings- en oorskrywingsindekse.
- `IndexSpec` kas die gedeelde sleutelprefiks by eerste gebruik; daaropvolgende inskrywings en ontsluitings verifieer die indeling nie weer nie.
- `IndexSpec::decode`: Herstel sleutelkolomme, `INCLUDE`-kolomme en handvate.
- `supports_tikv_index_pushdown`: Gee `false` terug wanneer `INCLUDE`-kolomme voorkom.

### Gedeeltelike indekse en uitdrukkingsindekse

- `ExprPlan`: Word deur `compile_expr` uit die byte in die katalogus gekompileer en hergebruik die plat IR-uitvoering van `anydb_expr`.
- `Maintainer::on_update`: Wanneer die predikaat tussen `false/NULL <-> true` verander, word slegs die ooreenstemmende inskrywings bygevoeg of verwyder.

### Vektorindekse

- `KvHnsw`: Sleutelintervalle vir aangrensende rye, vektorrye, grafsteenrye en die wagry vir samesmelting; Mode A se domeine verseker natuurlike isolasie.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: Skryf, samesmelting, grafstene en soektogte; soektogte vul 'n beperkte buur op 'n skaarse graf aan en verval nie tot 'n volledige vektorskandering nie.
- `KvHnswIndex::with_logical_prefix`: Vervang die SQL-fisiese tabelprefiks met die aanroeper se logiese prefiks, sodat Valkey Search en ander nie-SQL-enjins dieselfde implementering in afsonderlike organisasie- en herwinningsdomeine kan deel.
- `KvHnswIndex::with_hnsw_params`: Spesifiseer die `M` en `EF_CONSTRUCTION` wat tydens die eerste skryf van die konfigurasiery gebruik word.
- `UpperLayerCache`: 'n Slegs-leeskas vir aangrensende rye gebaseer op `BoundedLru`; by 'n tref word geen ekstra grafsteenrye gelees nie, en samesmelting invalideer slegs die herskrewe sleutels.

### Aanlyn-terugvulling

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: Beslis volgens die toestand of skryf- en verwyderingsoperasies onderhou moet word.
- `write_reorg_batch`: Skryf binne een TiKV-transaksie 'n beperkte aantal historiese inskrywings; wanneer eenfase-indiening `one_pc_commit_ts` teruggee, eindig dit direk sonder om 'n `Commit` na te stuur. Twéefase-indiening neem die grootste van `min_commit_ts` en `tso`; indien die indiening misluk, word die slot sover moontlik teruggerol. `NULLS DISTINCT`-afgedankte inskrywings dra nie langer `Assertion::NotExist` nie, en herhaalde terugvulling veroorsaak nie 'n verkeerde opvatting van 'n unieke konflik nie.
