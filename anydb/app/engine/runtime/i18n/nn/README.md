# anydb_runtime

Per-kjernedelt, protokoll-uavhengig kluster-runtime. PostgreSQL-, MariaDB-, Oracle- og Valkey-frontendar deler dette laget, slik at ingen front-end får omvendt avhengigheit på ein annan protokollpakke.

## Kva problem løyser det

Kvar beregningsknute må per kjerne tolke Keyspace, opne katalogen, lese organisering og bruk, abonnere på katalogendringar, og fremme GC-sikringspunkt. Desse evnene er uavhengige av lineprotokollen, og plasseringa dei inne i protokollpakka ville tvinga dei ulike engine til å bli gjensidig avhengige.

Denne crate inneheld berre dei protokoll-uavhengige delane:

- Fem-uutsikt Keyspace-tolking (`<prefix>_sys` og fire `<prefix>_<engine>`)
- Katalog, organiseringseplane og tværengine-samling av bruk
- Ordna katalogendringsabonnement og tværkjern-invalideringsprojeksjon
- PD-sikringspunktregistrering og katalog GC-køframgang

## Brukeslik

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Ekte cluster bruker i staden `CoreClusterRuntime::connect_real`; øvrig API er uendra.

## Eigenskapar

- Tom eigenskap: berre ekte TiKV/PD-sti
- `mock`: aktiverer prosessinterne TiKV/PD-simulatorar, til test og enkelmaskinfeiring
- `sql`: medtek ein protokoll-uavhengig SQL-runtimeomgjevnad `SqlRuntimeEnv`, for gjenbruk hos SQL-dialektfrontendar

`mock` kjem ikkje med i utgjevingssamansetninga; `sql` berre innførar utførande kontekst, dialekt, tokenisering, partisjon og tuple-nyklar, og innfører ingen protokollanalysator.
