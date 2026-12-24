# anydb_runtime

Per kärna delat, från protokoll oberoende klustruntid. PostgreSQL-, MariaDB-, Oracle- och Valkey-frontends delar detta lager för att undvika att någon frontend har ett bakåtberoende mot ett annat protokollpaket.

## Vad det löser

En beräkningsnod kräver per kärna att Keyspace ska analyseras, kataloger ska öppnas, organisation och användning ska läsas, katalogändringar ska prenumereras på och GC-säkerhetspunkter ska framskrivas. Dessa funktioner är oberoende av kabelprotokoll; att placera dem inuti protokollpaketet skulle tvinga motorerna att bero på varandra.

Detta crate behåller endast protokollberoende fria delar:

- Analys av Keyspace i fem vyer (`<prefix>_sys` samt fyra `<prefix>_<engine>`)
- Katalog, organisationsplan och användningssammanställning över motorer
- Ordnad prenumeration av katalogändringar och interkärninvalidieringsprojektioner
- Registrering av PD-säkerhetspunkter och framskrivning av katalog-GC-köer

## Användning

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Använd `CoreClusterRuntime::connect_real` i ett riktigt kluster; övriga gränssnitt är desamma.

## Egenskaper

- Inga egenskaper: endast riktiga TiKV/PD-spår
- `mock`: Aktiverar in-process TiKV/PD-simuleringar för tester och enskild noddubblering
- `sql`: Inkluderar protokollberoende fri SQL-runtidsmiljö `SqlRuntimeEnv` för återanvändning i SQL-dialektfrontend

`mock` ingår inte i distributionsbuildar; `sql` introducerar endast exekveringskontext, dialekt, tokenisering, partitionering och tupelnycklar, utan att inkludera protokollanalysörer.
