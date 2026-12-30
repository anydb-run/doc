# anydb_runtime

Per-kern gedeelde, protocol-onafhankelijke cluster-runtime. De PostgreSQL-, MariaDB-, Oracle- en Valkey-frontends delen deze laag, zodat geen enkele frontend een omgekeerde afhankelijkheid van een ander protocolpakket krijgt.

## Wat lost het op

Elke kern op een berekeningsknoop moet Keyspaces ontleden, een directory openen, organisatie

Deze crate behoudt alleen het protocol-onafhankelijke deel:

- Keyspace-analyse via vijf weergaven (`<prefix>_sys` en vier `<prefix>_<engine>`)
- Catalogus, organisatievlak en samenvatting van het gebruik over engines heen
- Abonnementen op geordende cataloguswijzigingen en projectie van invalidatie over kernen heen
- Registratie van PD-veiligheidspunten en voortstuwing van de catalogus-GC-wachtrij

## Gebruikswijze

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Een echt cluster gebruikt `CoreClusterRuntime::connect_real`; de overige interfaces blijven identiek.

## Kenmerken

- Leeg kenmerk: alleen echte TiKV/PD-paden
- `mock`: schakelt een TiKV/PD-emulator binnen het proces in voor testen en debuggen op één machine
- `sql`: bevat een protocol-onafhankelijke SQL-runtimeomgeving `SqlRuntimeEnv` die door SQL-dialectfrontends kan worden hergebruikt

`mock` wordt niet opgenomen in release-builds; `sql` importeert alleen de uitvoeringscontext, dialecten, tokenisatie, partities en tupel-sleutels, en geen enkele protocolparser.
