# anydb_runtime

Protokolově nezávislý běhový rámec clusteru sdílený mezi jádry. Frontendy PostgreSQL, MariaDB, Oracle a Valkey sdílejí tuto vrstvu, takže žádný frontend není zpětně závislý na balíčku jiného protokolu.

## Jaký problém řeší

Každé jádro výpočetního uzlu musí analyzovat Keyspace, otevírat adresáře, načítat organizaci a využití, odebírat změny adresářů a posouvat bezpečnostní body GC. Tyto schopnosti nezávisí na linkovém protokolu; umístění do balíčku protokolu by donutilo jednotlivé enginy vzájemně na sobě záviset.

Tento crate zachovává pouze protokolově nezávislou část:

- Analýza Keyspace podle pěti pohledů (`<prefix>_sys` a čtyři `<prefix>_<engine>`)
- Adresáře, organizační rovina a souhrnné využití mezi enginy
- Seřazené odběry změn adresářů a invalidační projekce mezi jádry
- Registrace bezpečnostních bodů PD a posouvání fronty GC adresářů

## Způsob použití

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Skutečný cluster používá `CoreClusterRuntime::connect_real`, ostatní rozhraní zůstávají stejná.

## Funkcionality

- Prázdná funkcionality: pouze skutečné cesty TiKV/PD
- `mock`: zapíná emulátor TiKV/PD v rámci procesu pro testování a ladění na jednom stroji
- `sql`: přidává protokolově nezávislé prostředí pro spuštění SQL `SqlRuntimeEnv`, které mohou frontendy jednotlivých SQL dialektů znovu využít

`mock` se nezahrnuje do vydávaných sestavení; `sql` zavádí pouze kontext provádění, dialekty, tokenizaci, partice a tuple klíče, nikoli žádný analyzátor protokolů.
