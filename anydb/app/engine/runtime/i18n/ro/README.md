# anydb_runtime

Runtime de cluster independent de protocol, partajat pe nucleu. Front-end-urile PostgreSQL, MariaDB, Oracle și Valkey folosesc această strată, evitând ca un front-end să aibă dependențe inversate către un alt pachet de protocol.

## Ce problemă rezolvă

Fiecare nucleu de pe un nod de calcul trebuie să parseze Keyspace, să deschidă directorii, să citească organizația și utilizarea, să se aboneze la modificările directorului și să avanseze punctele de siguranță GC. Aceste capacități sunt independente de protocolul pe fir; plasarea lor în interiorul unui pachet de protocol ar impune interdependențe dintre motorii.

Acest crate păstrează doar partea independentă de protocol:

- Analiza Keyspace-ului în cinci vederi (`<prefix>_sys` și cele patru `<prefix>_<engine>`)
- Agregarea utilizării pe director, pe planul de organizație și pe motoare
- Abonarea ordonată la modificările directorului și proiecția invalidărilor între nuclee
- Înregistrarea punctelor de siguranță PD și avansarea cozii GC a directorului

## Mod de utilizare

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Pentru clusterele reale, se folosește `CoreClusterRuntime::connect_real`; restul interfeței rămâne neschimbat.

## Funcții

- Fără funcții: doar calea reală TiKV/PD
- `mock`: activează simulatorul in-process TiKV/PD, pentru testare și depanare pe un singur nod
- `sql`: include mediul de rulare SQL independent de protocol `SqlRuntimeEnv`, pentru a fi reutilizat de front-end-urile în dialecte SQL

`mock` nu intră în build-ul de producție; `sql` introduce doar contextul de execuție, dialectul, tokenizarea, partiția și cheile de tuplu, fără niciun analizor de protocol.
