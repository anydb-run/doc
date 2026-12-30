# anydb_runtime

Runtime de clúster protocol-independent compartit per nucli. Els frontends de PostgreSQL, MariaDB, Oracle i Valkey comparteixen aquest cap i eviten que cap frontend tingui una dependència inversa cap a un altre paquet de protocol.

## Quin problema resol

Cada nucli d'un node de càlcul ha d'analitzar el Keyspace, obrir el catalog, llegir l'organització i l'ús, subscribir-se als canvis del catalog i avançar els punts segurs de GC. Aquestes capacitats són independents del protocol de xarxa; col·locades dins d'un paquet de protocol, obligarien els motors a dependre entre ells.

Aquest crate només conserva la part protocol-independent:

- Anàlisi de Keyspace amb cinc vistes (`<prefix>_sys` i quatre `<prefix>_<engine>`)
- Catalog, pla organitzativa i agregació d'ús entre motors
- Subscripció ordenada de canvis del catalog i projecció d'invalidació entre nuclis
- Registre de punts segurs de PD i avençament de la cua de GC del catalog

## Mètode d'ús

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Per a clústers reals, utilitzar `CoreClusterRuntime::connect_real`; la resta d'interfaces és coherent.

## Característiques

- Característica buida: només el camí real TiKV/PD
- `mock`: habilita el simulador de TiKV/PD dins del procés, per a proves i depuració en un sol node
- `sql`: inclou l'entorn d'execució SQL protocol-independent `SqlRuntimeEnv`, per a la reutilització per part dels frontends de dialectes SQL

`mock` no s'inclou en cap construcció de publicació; `sql` només introdueix el context d'execució, el dialecte, la tokenització, la partició i les claus de tuple, sense introduir cap analitzador de protocol.
