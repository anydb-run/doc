# anydb_runtime

Runtime klastra niezależny od protokołu, współdzielony między rdzeniami. Frontendy PostgreSQL, MariaDB, Oracle i Valkey korzystają z tej wspólnej warstwy, dzięki czemu żaden frontend nie ma odwrotnej zależności do pakietu protokołu innego.

## Jakiego problemu to dotyczy

Każde jądro węzła obliczeniowego musi parsować Keyspace, otwierać katalog, odczytywać organizację i użycie, subskrybować zmiany katalogu oraz przesuwać bezpieczny punkt GC. Te możliwości są niezależne od protokołu sieciowego; umieszczenie ich wewnątrz pakietu protokołu zmusiłoby silniki do wzajemnych zależności.

Ten crate zawiera wyłącznie części niezależne od protokołu:

- Analiza Keyspace w pięciu widokach (`<prefix>_sys` oraz cztery `<prefix>_<engine>`)
- Katalog, płaszczyzna organizacji i agregacja użycia między silnikami
- Subskrypcja uporządkowanych zmian katalogu i międzyrdzeniowa projekcja unieważnień
- Rejestracja bezpiecznego punktu PD i przesuwanie kolejki GC katalogu

## Sposób użycia

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

W rzeczywistym klastrze należy użyć `CoreClusterRuntime::connect_real`; pozostałe interfejsy są zgodne.

## Funkcje

- Pusty zestaw funkcji: tylko rzeczywista ścieżka TiKV/PD
- `mock`: aktywuje symulator TiKV/PD wewnątrz procesu, służący do testów i debugowania na pojedynczym komputerze
- `sql`: dołącza środowisko uruchomieniowe SQL niezależne od protokołu `SqlRuntimeEnv`, do ponownego użycia przez frontendy dialektów SQL

`mock` nie trafia do budowy wydania; `sql` wprowadza wyłącznie kontekst wykonania, dialekty, tokenizację, partycjonowanie oraz klucze krotki, nie wprowadzając żadnych parserów protokołu.
