# anydb_runtime

Runtime di cluster indipendente dal protocollo, condiviso per core. I frontend PostgreSQL, MariaDB, Oracle e Valkey condividono questo livello, evitando che un frontend dipenda in modo inverso da un altro pacchetto di protocollo.

## Problema che risolve

Ogni core di un nodo di calcolo deve analizzare il Keyspace, aprire il catalogo, leggere organizzazione e utilizzo, sottoscrivere modifiche al catalogo e avanzare i safe point del GC. Queste capacità sono indipendenti dal protocollo a livello wire; collocarle all'interno di un pacchetto di protocollo costringerebbe i motori a dipendere l'uno dall'altro.

Questo crate conserva solo le parti indipendenti dal protocollo:

- Analisi del Keyspace a cinque viste (`<prefix>_sys` e quattro istanze di `<prefix>_<engine>`)
- Catalogo, piano di organizzazione e aggregazione dell'utilizzo cross-engine
- Sottoscrizione ordinata delle modifiche al catalogo e proiettazione di invalidazione cross-core
- Registrazione dei safe point del PD e avanzamento della coda GC del catalogo

## Metodo d'uso

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Nei cluster reali si usa `CoreClusterRuntime::connect_real`; le restanti interfacce restano invariate.

## Feature

- Nessuna feature: solo percorso TiKV/PD reale
- `mock`: abilita un simulatore in-process di TiKV/PD, per test e debug su singola macchina
- `sql`: include l'ambiente runtime SQL indipendente dal protocollo `SqlRuntimeEnv`, riutilizzabile dai frontend dei dialetti SQL

`mock` non viene incluso nelle build di release; `sql` introduce solo contesto di esecuzione, dialetti, tokenizzazione, partizionamento e tuple key, senza introdurre alcun parser di protocollo.
