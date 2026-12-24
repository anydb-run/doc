# anydb_runtime

Hər nüvənin paylaşdığı protokoldan asılı olmayan klaster çalışma zamanı. PostgreSQL, MariaDB, Oracle və Valkey frontendləri bu qatdan birlikdə istifadə edir ki, heç bir frontend digər protokol paketinə əks asılılıq yaratmasın.

## Bu hansı problemi həll edir?

Hər hesablama düyününün hər nüvəsi Keyspace-i təhlil etməli, kataloqu açmalı, təşkilatı və istifadəni oxumalı, kataloq dəyişikliklərinə abunə olmalı və GC təhlükəsizlik nöqtələrini irəli aparmalıdır. Bu imkanlar xətt protokollarından asılı deyil; onların protokol paketinin daxilində yerləşdirilməsi mühərrikləri bir-birinə qarşı asılı etməyə məcbur edər.

Bu crate yalnız protokoldan asılı olmayan hissələri saxlayır:

- Beş görünüşlü Keyspace təhlili (`<prefix>_sys` və dörd `<prefix>_<engine>`)
- Kataloq, təşkilat planı və mühərriklərarası istifadənin ümumiləşdirilməsi
- Sıralanmış kataloq dəyişikliklərinə abunəlik və nüvələrarası etibarsızlaşdırma proyeksiyası
- PD təhlükəsizlik nöqtələrinin qeydiyyatı və kataloq GC növbəsinin irəli aparılması

## İstifadə qaydası

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Real klasterlər `CoreClusterRuntime::connect_real`-ə keçir, qalan interfeyslər isə eyni qalır.

## Xüsusiyyətlər

- Boş xüsusiyyət: yalnız real TiKV/PD yolları
- `mock`: testlər və tək maşında istintaq üçün prosesdaxili TiKV/PD emulyatorunu aktivləşdirir
- `sql`: SQL dialekt frontendlərinin təkrar istifadəsi üçün protokoldan asılı olmayan SQL icra mühiti `SqlRuntimeEnv`-i əlavə edir

`mock` buraxılış toplamasına daxil edilmir; `sql` yalnız icra kontekstini, dialektləri, sözbölməni, bölmələndirməni və demet açarlarını daxil edir, heç bir protokol təhlilçisini daxil etmir.
