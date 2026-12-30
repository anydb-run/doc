# anydb_index

អាំងតិចស្ទង់ជាន់ទី 2 តម្លៃរួម អាំងតិចស្ទង់វិច្ចុក និងការបំពាក់ឡើងវិញដោយអនឡាញរបស់ anydb។

ការកូដអក្សរគន្លឹះ-តម្លៃត្រូវបានតម្រឹមតឹងរ៉ឹងជាមួយ TiKV 9 `IndexScanExecutor`៖ អាំងតិចស្ទង់រួមតែមួយសរសេរ `IndexValueForClusteredIndexVersion1` អាំងតិចស្ទង់ធម្មតាបន្ថែមអ័រហង់ទៅទីបញ្ចប់គន្លឹះ ហើយ `NULLS DISTINCT` ជាមួយ `NULLS NOT DISTINCT` របស់ PostgreSQL ទាំងពីរមានសេមន្តិកជាក់លាក់។ អាំងតិចស្ទង់ផ្នែក និងអាំងតិចស្ទង់សម្មតិកម្មត្រូវបានគណនាតម្លៃក្នុងម្តូរមុនពេលសរសេរ ឃ្លាំដែលគៀបរបស់ `INCLUDE` ត្រូវបានរក្សាទុកជាតម្លៃក្នុងម្តូរ ហើយ `KvScan` ដកកូដវាដោយមិនរុញចុះទៅ TiKV។

អាំងតិចស្ទង់វិច្ចុកផ្តល់តារាងជិត KV ជាមួយការរៀបចំអ៊ីនដាសេម `VectorFloat32` កាត់ផ្នែកតាម `[0x04, scope]` នៃ Mode A គាំទ្រការស្វែងរក L2 កូស៊ីន និងផលស្វែងក្នុង។ ការសាងសង់អាំងតិចស្ទង់ដោយអនឡាញប្រើម៉ាស៊ីនស្ថានភាព `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` មានតែ `Public` ប៉ុណ្ណោះដែលមានភាពច្បាស់លាស់សម្រាប់អ៊ូបទីមីស៊ែ។

## ការប្រើប្រាស់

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

  // ដកកូដត្រឡប់ទៅឃ្លាំគន្លឹះ ឃ្លាំ INCLUDE និងអ័រហង់ មិនចាំបាច់ត្រឡប់ទៅតារាងឡើយ។
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## អ៊ីនតែផេស

### គន្លឹះ និង តម្លៃ

- `index_key`៖ `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`។
- `Handle`៖ `Int` បាយ 8 ថេរ។ `Common` (រួមមានតារាង Mode A ទាំងអស់) ប្រើក្បាលមាន version `tail_len | 125 | 1 | 127 | u16_be(len)`។
- `IndexSpec::entry`៖ កំណត់តាម `UNIQUE NULLS [NOT] DISTINCT` ថាតើនឹងបន្ថែមអ័រហង់ និងសញ្ញាតម្លៃដែរឬទេ។ `IndexSpec::key_of` កូដតែគន្លឹះ សម្រាប់ការលុប និងអាំងតិចស្ទង់គៀបប្រើវិញ។
- `IndexSpec` ពេលប្រើដំបូងនឹងរក្សាទុកមុខគន្លឹះរួមនៅក្នុង cache។ ឯកតា និងការដកកូដបន្ទាប់មិនពិនិត្យការរៀបចំឡើងវិញទេ។
- `IndexSpec::decode`៖ កស្រត់ឡើងវិញឃ្លាំគន្លឹះ ឃ្លាំ `INCLUDE` និងអ័រហង់។
- `supports_tikv_index_pushdown`៖ បើមានឃ្លាំ `INCLUDE` ត្រលប់មកវិញជា `false`។

### អាំងតិចស្ទង់ផ្នែក និងអាំងតិចស្ទង់សម្មតិកម្ម

- `ExprPlan`៖ ត្រូវបានបង្កើតដោយ `compile_expr` ពី bytes នៅក្នុង catalog ប្រើវិញការគណនាតម្លៃ IR រាបរបស់ `anydb_expr`។
- `Maintainer::on_update`៖ នៅពេលវាក្យប្រមូលប្តូររវាង `false/NULL <-> true` បង្កើត និងលុបតែឯកតាដែលត្រូវគ្នា។

### អាំងតិចស្ទង់វិច្ចុក

- `KvHnsw`៖ ព្រំដែនគន្លឹះសម្រាប់របៀងជិត របៀងវិច្ចុក របៀងក្តីវិលា និងជួរសម្រាប់រួមបញ្ចូល តំបន់ Mode A ដាច់ដោយធម្មជាតិ។
- `KvHnswIndex::put_node` `enqueue` `flush_delta` `mark_tombstone` `search`៖ សរសេរ រួមបញ្ចូល ក្តីវិលា និងស្វែងរក។ ការស្វែងរកនៅលើក្រាហ្វស្តើងប្រើជិតដែលមានព្រំដែនដើម្បីបំពេញ មិនធ្លាក់ចុះទៅជាការស្កេនវិច្ចុកពេញលេញទេ។
- `KvHnswIndex::with_logical_prefix`៖ ជំនួសមុខស្ម័គ្ររូបវន្តរបស់ SQL ដោយមុខស្ម័គ្រស្ម័គ្ររបស់អ្នកហៅ សម្រាប់ឱ្យម៉ាស៊ីនដែលមិនមែន SQL ដូចជា Valkey Search អាចប្រើរួមការអនុវត្តមួយនៅក្នុងតំបន់រៀបចំ និងទម្ងិរដាច់ដោយឡែក។
- `KvHnswIndex::with_hnsw_params`៖ កំណត់ `M` និង `EF_CONSTRUCTION` ដែលប្រើពេលសរសេររបៀងរៀបចំដំបូង។
- `UpperLayerCache`៖ cache អានតែរបៀងជិត ដើម្បីពី `BoundedLru`។ ពេលប្រគល់មិនអានរបៀងក្តីវិលាបន្ថែម ការរួមបញ្ចូលធ្វើឱ្យគន្លឹះដែលត្រូវបានកែសម្រួលបាត់បង់ភាពរក្សាទុកប៉ុណ្ណោះ។

### ការបំពាក់ឡើងវិញដោយអនឡាញ

- `IndexState`៖ `Absent` `DeleteOnly` `WriteOnly` `WriteReorg` `Public`។
- `Maintainer::on_insert` `on_delete` `backfill`៖ កំណត់តាមស្ថានភាពថាតើនឹងរក្សាសម្រាប់ការសរសេរ និងលុបដែរឬទេ។
- `write_reorg_batch`៖ សរសេរចំនួនឯកតាប្រវត្តិសាស្ត្រដែលមានព្រំដែននៅក្នុង transaction TiKV មួយ។ ពេលការផ្ទៀងផ្ទាត់មួយដំណាក់កាលត្រលប់មកវិញជា `one_pc_commit_ts` បញ្ចប់ភ្លាម មិនបញ្ជូន `Commit` បន្ថែមទេ។ ការផ្ទៀងផ្ទាត់ពីរដំណាក់កាលយកតម្លៃធំជាងរវាង `min_commit_ts` និង `tso` បើការផ្ទៀងផ្ទាត់មិនបានជោគជ័យ នឹងវិលត្រឡប់ lock ដោយចិត្តក្រៃលែង។ ឯកតាដែលធ្លាក់ចុះរបស់ `NULLS DISTINCT` មិនបន្ថែម `Assertion::NotExist` ទៀតហើយ ការបំពាក់ឡើងវិញធ្ងន់មិនបណ្តាលឱ្យកំហុសកំណត់ប៉ះពាល់តែមួយ។
