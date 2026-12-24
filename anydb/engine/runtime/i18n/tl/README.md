# anydb_runtime

Protocol-agnostic na cluster runtime na ibinabahagi sa bawat core. Pinagsasaluhan ng mga PostgreSQL, MariaDB, Oracle, at Valkey frontend ang layer na ito upang maiwasan na ang isang frontend ay maging reverse-dependent sa ibang protocol package.

## Anong problema ang nilulutas nito

Kailangang i-parse ng bawat core sa isang compute node ang Keyspace, buksan ang directory, basahin ang organisasyon at usage, mag-subscribe sa mga pagbabago sa directory, at isulong ang mga GC safety point. Ang mga kakayahang ito ay hindi nauugnay sa wire protocol; kung ilalagay sa loob ng protocol package, pipilitin nito ang mga engine na maging mutually dependent.

Pinapanatili lamang ng crate na ito ang mga bahaging protocol-agnostic:

- Limang view na Keyspace parsing (`<prefix>_sys` at apat na `<prefix>_<engine>`)
- Directory, organizational plane, at cross-engine na aggregation ng usage
- Ordered na subscription sa mga pagbabago sa directory at cross-core invalidation projection
- Pagpaparehistro ng PD safety point at pagsulong sa directory GC queue

## Paraan ng paggamit

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Para sa aktwal na cluster, gamitin ang `CoreClusterRuntime::connect_real`; ang mga ibang interface ay nananatiling magkakapareho.

## Mga feature

- Walang feature: para lamang sa aktwal na TiKV/PD path
- `mock`: I-enable ang in-process na TiKV/PD simulator para sa testing at single-node debugging
- `sql`: May kasamang protocol-agnostic na SQL runtime environment na `SqlRuntimeEnv` para sa paggamit ng mga SQL dialect frontend

Hindi isasama ang `mock` sa release build; ang `sql` ay nagdadala lamang ng execution context, dialect, tokenization, partitioning, at tuple key, nang hindi nagdadala ng anumang protocol parser.
