# anydb_index

Второстепенни индекси, кластеризирани вредности, векторски индекси и онлајн пополнување во anydb.

Клучно-вредносното кодирање е строго усогласено со TiKV 9 `IndexScanExecutor`: уникатниот кластериран индекс се запишува во `IndexValueForClusteredIndexVersion1`, обичните индекси ја додаваат рачката на крајот на клучот, а PostgreSQL-овите `NULLS DISTINCT` и `NULLS NOT DISTINCT` имаат дефинирана семантика. Пделните и изразните индекси се локално пресметуваат пред запишување; `INCLUDE` покривните колони се чуват како локални вредности и се декодираат од `KvScan` без да се обидуваат кон TiKV.

Векторскиот индекс обезбедува KV-адржана табела и бинарна распоредба на `VectorFloat32`, партиционирана според Mode A со `[0x04, scope]`, со поддршка за L2, косинусово и скаларно множење. Онлајната изградба на индекс користи машината на состојби `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`, при што само `Public` е видлива за оптимизерот.

## Користење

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

  // Декодирање на клучните колони, INCLUDE колони и рачка, без повраток на табелата.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Интерфејс

### Клуч и вредност

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` е фиксно осум-бајтно; `Common` (содржи сите Mode A табели) користи верзионирано заглавие `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: според `UNIQUE NULLS [NOT] DISTINCT` одлучува дали ќе се додаде рачка и вредносна ознака; `IndexSpec::key_of` кодира само клучот, за повторна употреба во бришење и покривни индекси.
- При прва употреба, `IndexSpec` кешира заеднички клучен префикс; понатамошните елементи и декодирањето повторно не ја проверуваат структурата.
- `IndexSpec::decode`: враќа клучни колони, `INCLUDE` колони и рачка.
- `supports_tikv_index_pushdown`: враќа `false` кога постои `INCLUDE` колона.

### Пделни и изразни индекси

- `ExprPlan`: се компилира со `compile_expr` од бајти во каталогот, со повторно користење на равно IR изразување на `anydb_expr`.
- `Maintainer::on_update`: кога предикатот се менува во `false/NULL <-> true`, се додаваат или отстрануваат само соодветните елементи.

### Векторски индекси

- `KvHnsw`: клучни интервали за соседни редови, векторски редови, надгробни редови и редија за спојување; опсегот на Mode A е природно изолиран.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: запишување, спојување, надгробни ознаки и пребарување; пребарувањето на ретка графа се пополнува со ограничен соседен простор, без да деградира во целосен векторски скен.
- `KvHnswIndex::with_logical_prefix`: го заменува SQL физичкиот табелен префикс со логичкиот префикс на повикот, за Valkey Search и други не-SQL двигатели да ја споделат истата имплементација во независни организациони и рекуперативни домени.
- `KvHnswIndex::with_hnsw_params`: ги наведува `M` и `EF_CONSTRUCTION` користени при прво запишување на конфигурациски ред.
- `UpperLayerCache`: само-читај кеш за соседни редови врз основа на `BoundedLru`; при погодок не се читаат дополнително надгробни редови, спојувањето го невалидира само преписаните клучеви.

### Онлајн пополнување

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: според состојбата одлучува дали да се одржуваат запишувања и бришења.
- `write_reorg_batch`: запишува ограникуван број историски елементи во една TiKV трансакција; при еднoфазен commit што враќа `one_pc_commit_ts`, завршува директно без дополнително `Commit`. Двофазниот commit ја зема поголемата вредност од `min_commit_ts` и `tso`; при неуспешен commit се прави обид за отповикање на заклучоците. Демотираните елементи за `NULLS DISTINCT` повеќе не носат `Assertion::NotExist`; повторното пополнување не дава лажно детектирање на уникатен конфликт.
