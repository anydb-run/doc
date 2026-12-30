# anydb_runtime

Protokolno neodvisen skupinski runtime, deljen na vsako jedro. Sprednji deli PostgreSQL, MariaDB, Oracle in Valkey skupaj uporabljajo ta sloj, da noben sprednji del nima reverzne odvisnosti od paketov drugega protokola.

## Katero težavo rešuje

Vsako jedro na računalnem vozlišču mora analizirati Keyspace, odpreti imenik, prebrati organizacijo in porabo, naročiti se na spremembe imenika ter napredovati varnostne točke GC. Te zmogljivosti niso odvisne od kabelskega protokola; če bi jih umestili v notranjost paketov protokola, bi to prisililo motorje na medsebojno odvisnost.

Ta crate ohranja le protokolno neodvisne dele:

- Analiza Keyspacea s petimi pogledi (`<prefix>_sys` in štirje `<prefix>_<engine>`)
- Imenik, organizacijska raven in združena poraba med motorji
- Urejeno naročanje na spremembe imenika in projekcija neveljnosti med jedri
- Registracija varnostnih točk PD in napredovanje čakalne vrste GC imenika

## Način uporabe

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

V resničnem klasterju se uporabi `CoreClusterRuntime::connect_real`, ostali vmesniki ostanejo enaki.

## Značilnosti

- Prazna značilnost: samo poti resničnega TiKV/PD
- `mock`: omogoči emulator TiKV/PD znotraj procesa za testiranje in odpravljanje težav na posameznem računalniku
- `sql`: vključuje protokolno neodvisno okolje za izvajanje SQL `SqlRuntimeEnv`, ki ga lahko ponovno uporabljajo sprednji deli SQL dialektov

`mock` se ne vključi v objavljene gradnje; `sql` uvaja le kontekst izvajanja, dialekte, tokenizacijo, particioniranje in ključe n-razmerij, ne pa nobenega protokolnega analizatorja.
