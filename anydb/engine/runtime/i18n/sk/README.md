# anydb_runtime

Protokolovo nezávislý klasterový runtime zdieľaný pre každé jadro. Frontendy PostgreSQL, MariaDB, Oracle a Valkey spoločne využívajú túto vrstvu, aby sa žiadny frontend nedostal do nepriamej závislosti od iného protokolového balíka.

## Aký problém rieši

Každé jadro výpočtového uzla musí analyzovať Keyspace, otvoriť adresáre, načítať organizáciu a využitie, odoberať zmeny adresárov a posúvať bezpečnostné body GC. Tieto schopnosti nezávisia od linkového protokolu; umiestnenie dovnútra protokolového balíka by prinútilo jednotlivé enginy navzájom na seba závisieť.

Tento crate zachováva iba protokolovo nezávislú časť:

- Analýza Keyspace pomocou piatich pohľadov (`<prefix>_sys` a štyri `<prefix>_<engine>`)
- Adresáre, organizačná rovina a súhrnné využitie medzi enginmi
- Usporiadané odberanie zmien adresárov a projekcie neplatnosti medzi jadrami
- Registrácia bezpečnostných bodov PD a posúvanie frontu GC adresárov

## Spôsob použitia

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Skutočné klasterové prostredia používajú `CoreClusterRuntime::connect_real`; ostatné rozhrania zostávajú rovnaké.

## Funkcie

- Bez funkcií: iba skutočná cesta TiKV/PD
- `mock`: aktivuje simulátor TiKV/PD v procese, určený na testovanie a ladenie na jednom stroji
- `sql`: poskytuje protokolovo nezávislé prostredie na vykonávanie SQL `SqlRuntimeEnv` pre opätovné použitie frontendmi jednotlivých dialektov SQL

`mock` sa nezahrnie do vydávanej zostavy; `sql` zavádza iba kontext vykonávania, dialekt, tokenizáciu, partície a kľúče n-tíc, bez akéhokoľvek analyzátora protokolu.
