# anydb_runtime

Iga tuuma jaoks jagatav protokollist sõltumatu klasteri töökeskkond. PostgreSQLi, MariaDB, Oracle'i ja Valkey esmasilmad jagavad seda kihti, vältimaks, et ükski esmasilm sõltuks tagurpidi teisest protokollipakist.

## Millist probleemi see lahendab

Arvutussõlmis on iga tuuma jaoks vaja lahutada Keyspace'i, avada kataloogi, lugeda organisatsiooni ja koormust, tellida kataloogi muudatustele ning edasi liigutada GC turvalispunkti. Need võimekused on liini protokollist sõltumatud; protokollipakki paigutades sunnitaks mootoreid omavahel sõltuvusesse.

See crate hoiab ainult protokollist sõltumatud osad:

- Viie vaatega Keyspace'i lahutamine (`<prefix>_sys` ja neli `<prefix>_<engine>`)
- Kataloog, organisatsioonitasand ja mootoritevahelise koormuse kokkuvõte
- Järjestatud kataloogi muudatuste tellimine ja tuumadevaheline kehtetuks muudatuse projekteerimine
- PD turvalispunkti registreerimine ja kataloogi GC järjekorra edasiliigutamine

## Kasutusviis

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Tegelikes klasterites kasutatakse `CoreClusterRuntime::connect_real`, ülejäänud liidesed jäävad samaks.

## Funktsioonid

- Tühi funktsioon: ainult tegelik TiKV/PD teekond
- `mock`: lubab protsessisisese TiKV/PD simulaatori, testide ja üksikmasina silumise jaoks
- `sql`: lisab protokollist sõltumatu SQL töökeskkonna `SqlRuntimeEnv`, mida saavad taaskasutada SQL dialektide esmasilmad

`mock` puudub väljalaske ehituses; `sql` toob sisse ainult täitmiskonteksti, dialekti, tokeniseerimise, partitsiooni ja tupelviimase, mitte ühtegi protokollilahutit.
