# anydb_runtime

Per-kern-gedeelde protokol-agnostiese klustertydperk. PostgreSQL-, MariaDB-, Oracle- en Valkey-voorsteëls deel hierdie laag, sodat geen voorsteël omgekeerd op 'n ander protokolpakket staatmaak nie.

## Watter probleem word hier opgelos?

Elke kern op 'n rekenknooppunt moet Keyspace ontleed, katalogusse oopmaak, organisasie- en gebruiksinligting lees, inteken op katalogusveranderinge en GC-veiligheidspunte vorder. Hierdie vermoëns is onafhanklik van die lynprotokol; as dit binne die protokolpakket geplaas word, sou dit enjins dwing om op mekaar te staatmaak.

Hierdie crate behou slegs die protokol-agnostiese dele:

- Vyf-aansig-Keyspace-ontleding (`<prefix>_sys` en vier `<prefix>_<engine>`)
- Katalogus, organisasievlak en oorkoepelende gebruiksaantekeninge tussen enjins
- Geordende intekening op katalogusveranderinge en kernoorhebbende ongeldigheidsprojeksie
- PD-veiligheidspuntregistrasie en vordering van die katalogus-GC-koeël

## Gebruikswyse

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Werklike klusters gebruik `CoreClusterRuntime::connect_real`; die oorblywende koppelvlakke bly dieselfde.

## Kenmerke

- Leë kenmerk: slegs werklike TiKV/PD-paaie
- `mock`: Aktiveer die prosesinterne TiKV/PD-simulator vir toetsing en enkelmasjien-ontfouting
- `sql`: Sluit die protokol-agnostiese SQL-uitvoeringsomgewing `SqlRuntimeEnv` in, wat SQL-dialek-voorsteëls kan hergebruik

`mock` word nie in vrystellingsboue ingesluit nie; `sql` bring slegs uitvoeringskonteks, dialekke, woordsegmentering, partisionering en tuple-sleutels in, maar geen protokolontleder nie.
