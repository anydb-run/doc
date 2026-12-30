# anydb_runtime

Execución do clúster independente do protocolo, compartida por núcleo. Os front-ends de PostgreSQL, MariaDB, Oracle e Valkey comparten esta capa, evitando que ningún front-end dependa inversamente do paquete de protocolo doutro.

## Que problema resolve

Cada núcleo dun nodo de computación precisa analizar o Keyspace, abrir o directorio, ler a organización e o uso, subscribirse aos cambios do directorio e avanzar os puntos de seguridade do GC. Estas capacidades son independentes do protocolo en liña; se se sitúan dentro do paquete de protocolo, obrigarían os motores a depender uns dos outros.

Este crate só conserva a parte independente do protocolo:

- Análise do Keyspace con cinco vistas (`<prefix>_sys` e catro `<prefix>_<engine>`)
- Directorio, plano organizativo e resumo do uso entre motores
- Subscrición ordenada dos cambios do directorio e proxección de invalidación entre núcleos
- Rexistro dos puntos de seguridade do PD e avance da cola de GC do directorio

## Modo de uso

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Os clústeres reais deben usar `CoreClusterRuntime::connect_real`; o resto das interfaces permanece igual.

## Funcionalidades

- Conxunto baleiro de funcionalidades: só as rutas reais de TiKV/PD
- `mock`: activa o simulador de TiKV/PD dentro do proceso, para probas e depuración nun só nodo
- `sql`: inclúe o `SqlRuntimeEnv`, un entorno de execución SQL independente do protocolo, reutilizable polos front-ends de dialectos SQL

`mock` non se inclúe nas compilacións de publicación; `sql` só introduce o contexto de execución, os dialectos, a tokenización, a partición e as claves de tupla, sen introducir ningún analizador de protocolo.
