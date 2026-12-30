# anydb_runtime

Katram kodolam kopīgs, protokoliem neatkarīgs klastera izpildes vides slānis. PostgreSQL, MariaDB, Oracle un Valkey priekšgali koplieto šo slāni, lai neviena priekšgala neizveidotu apgrieztu atkarību no cita protokola pakotnes.

## Kādu problēmu tā atrisina

Katrā aprēķina mezglā katrai kodolei ir jāparsē Keyspace, jāatver katalogs, jālasa organizācijas un lietošanas dati, jāabonē kataloga izmaiņas un jāvirza GC drošie punkti. Šīs funkcijas nav saistītas ar shemas protokolu; ja tās tiktu ievietotas protokola pakotnes iekšienē, tas piespiestu dzinus izveidot savstarpējas atkarības.

Šajā crate tiek saglabātas tikai protokoliem neatkarīgās daļas:

- Piecu skatu Keyspace parsēšana (`<prefix>_sys` un četri `<prefix>_<engine>`)
- Kataloga, organizācijas plaknes un starpdzinu lietošanas apkopojums
- Kārtotā kataloga izmaiņu abonēšana un starpkodolu nederīguma projekcija
- PD drošo punktu reģistrēšana un kataloga GC rindas virzīšana

## Lietošanas veids

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Reālam klasterim izmanto `CoreClusterRuntime::connect_real`; pārējās saskarnes ir identiskas.

## Īpašības

- Bez aktivizētām īpašībām: pieejami tikai reālie TiKV/PD ceļi
- `mock`: aktivizē procesa iekšpuses TiKV/PD simulatoru testēšanai un viena mezgla atkļūdošanai
- `sql`: iekļauj protokoliem neatkarīgu SQL izpildes vidi `SqlRuntimeEnv`, ko var atkārtoti izmantot SQL dialektu priekšgali

`mock` netiek iekļauts izdevuma kompilācijā; `sql` ievieto tikai izpildes kontekstu, dialektu, vārdus sadalītāju, partīcijas un tupļo atslēgas, neieviešot nevienu protokola analizatoru.
