# anydb_runtime

Protokol-nezavisna skupinska izvršna okolina, dijeljena po jezgrama. Sučelja za PostgreSQL, MariaDB, Oracle i Valkey dijele ovaj sloj, čime se izbjegava da bilo koje sučelje ima povratnu ovisnost o drugom protokolskom paketu.

## Koji problem rješava

Svaka jezgra na računalnom čvoru mora parsirati Keyspace, otvoriti katalog, čitati organizaciju i upotrebu, pretplatiti se na promjene kataloga i napredovati sigurne točke GC-a. Ove mogućnosti nezavisne su od žičnog protokola; smještan unutar protokolskog paketa prisilio bi motore da budu međusobno ovisni.

Ovaj crate zadržava samo protokol-nezavisne dijelove:

- Parsiranje Keyspace-a za pet prikaza (`<prefix>_sys` i četiri `<prefix>_<engine>`)
- Katalog, organizacijska ravnina i agregacija upotrebe među motorima
- Uređeno pretplaćivanje na promjene kataloga i projekcija obestarenja između jezgri
- Registracija sigurnih točaka PD-a i napredovanje GC reda čekanja kataloga

## Način upotrebe

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Za stvarni klaster koristi se `CoreClusterRuntime::connect_real`, ostala sučelja ostaju nepromijenjena.

## Značajke

- Bez značajki: samo stvarni TiKV/PD put
- `mock`: omogućuje simulatore TiKV/PD unutar procesa, za testiranje i ispravljanje grešaka na jedinstvenom stroju
- `sql`: uključuje protokol-nezavisno SQL izvršno okruženje `SqlRuntimeEnv`, koje sučelja za SQL dijalekte mogu ponovno iskoristiti

`mock` ne ulazi u produkcijsku izgradnju; `sql` uvodi samo izvršni kontekst, dijalekt, tokenizaciju, particioniranje i ključeve n-torki, a ne uvodi nijedan protokolski parser.
