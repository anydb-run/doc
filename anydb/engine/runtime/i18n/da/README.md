# anydb_runtime

Klustr-runtime uafhængig af protokel, del pr. core. Frontendene for PostgreSQL, MariaDB, Oracle og Valkey deler lagget, så ingen frontend har omvendt afhængighed af en anden protokelpakke.

## Hvad løser det

Hver core på en beregningsknude skal fortolke Keyspace, åbne kataloger, læse organisation og forbrug, abonnere på katalogændringer og fremme GC-sikre punkter. Disse evner er uafhængige af ledningsprotokollen; at placere dem i en protokelpakke ville tvinge motorerne til at være gensidigt afhængige.

Crate'et bevarer kun de protokouafhængige dele:

- Fem-udsigt Keyspace-fortolkning (`<prefix>_sys` og fire `<prefix>_<engine>`)
- Kataloger, organisationsplan og tværmotor-forbrugssamling
- Rækkefølge-baseret abonnement på katalogændringer og tværker-invalidationsprojektion
- Registrering af PD-sikre punkter og fremdrivning af katalog-GC-kø

## Anvendelse

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Brug `CoreClusterRuntime::connect_real` i ægte klustrer; de øvrige interfaces er uændrede.

## Funktioner

- Ingen features: kun ægte TiKV/PD-sti
- `mock`: aktiverer en in-proces TiKV/PD-simulator til test og single-node-fejlfinding
- `sql`: medfølger et protokouafhængigt SQL-køringsmiljø `SqlRuntimeEnv` til genbrug i SQL-dialekt-frontend

`mock` indgår ikke i release-byg; `sql` introducerer kun kørselstekst, dialekt, tokenisering, partition og tuple-nøgle – ingen protokol-parserer.
