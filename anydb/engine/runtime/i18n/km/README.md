# anydb_runtime

Runtime ក្លុសមិនពាក់ព័ន្ធនឹង protocol ដែលរួមចែកគ្នាមួយមុខ core។ ផ្នែក frontend របស់ PostgreSQL, MariaDB, Oracle និង Valkey រួមប្រើ layer នេះ ដើម្បីជៀសវាង frontend ណាមួយ reverse dependency ទៅកញ្ចប់ protocol មួយទៀត។

## វាដោះស្រាយបញ្ហាអ្វី?

គ្រប់ core នៃ compute node មួយ ត្រូវ parse Keyspace, បើក catalog, អាន organization និង usage, ចុះឈ្មោះទទួល catalog changes, និង advance GC safe point។ សមត្ថភាពទាំងនេះមិនពាក់ព័ន្ធនឹង wire protocol ទេ ដូច្នេះ បើដាក់នៅក្នុងកញ្ចប់ protocol នឹងបង្ខំឱ្យ engine មួយទទួល dependency ទៅ engine មួយទៀត។

Crate នេះរក្សាតែផ្នែកមិនពាក់ព័ន្ធនឹង protocol៖

- Five-view Keyspace parsing (`<prefix>_sys` និង `<prefix>_<engine>` ចំនួន ៤)
- Catalog, organizational plane និង cross-engine usage aggregation
- ការទទួល catalog changes ជាលំដាប់ និង cross-core invalidation projection
- PD safe point registration និង catalog GC queue advancement

## របៀបប្រើប្រាស់

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

ក្លុសពិត ប្តូរមកប្រើ `CoreClusterRuntime::connect_real` រីឯ interfaces ផ្សេងៗ រក្សាដូចដើម។

## លក្ខណៈ

- គ្មាន features៖ ផ្លូវ TiKV/PD ពិតប្រាកដតែប៉ុណ្ណោះ
- `mock`៖ បើក in-process TiKV/PD simulator សម្រាប់ testing និង single-node debugging
- `sql`៖ រួមបញ្ចូល protocol-agnostic SQL runtime environment `SqlRuntimeEnv` សម្រាប់ SQL dialect frontend យកមកប្រើឡើងវិញ

`mock` នឹងមិនចូលទៅក្នុង release build; `sql` រួមបញ្ចូល execution context, dialect, tokenization, partitioning និង tuple key ប៉ុន្តែមិនរួមបញ្ចូល protocol parser ទេ។
