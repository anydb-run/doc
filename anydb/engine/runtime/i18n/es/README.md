# anydb_runtime

Runtime de clúster independiente del protocolo, compartido por núcleo. Los frontales de PostgreSQL, MariaDB, Oracle y Valkey comparten esta capa, evitando que ningún frontal dependa a la inversa de otro paquete de protocolo.

## Qué problema resuelve

Cada núcleo de un nodo de computación debe analizar el Keyspace, abrir directorios, leer organización y uso, suscribirse a cambios de directorio y avanzar los puntos de seguridad de GC. Estas capacidades son ajenas al protocolo de línea; situarlas dentro del paquete de protocolo obligaría a los motores a depender entre sí.

Este crate solo conserva las partes independientes del protocolo:

- Análisis de Keyspace en cinco vistas (`<prefix>_sys` y cuatro `<prefix>_<engine>`)
- Directorios, plano organizativo y agregación de uso entre motores
- Suscripción ordenada a cambios de directorio y proyección de invalidación entre núcleos
- Registro de puntos de seguridad de PD y avance de la cola de GC de directorios

## Modo de uso

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

En clústeres reales, cambie a `CoreClusterRuntime::connect_real`; el resto de las interfaces permanece igual.

## Características

- Característica vacía: solo rutas reales de TiKV/PD
- `mock`: habilita un simulador de TiKV/PD en el proceso, para pruebas y depuración en una sola máquina
- `sql`: incluye el entorno de ejecución SQL independiente del protocolo `SqlRuntimeEnv`, para reutilización por frontales de dialectos SQL

`mock` no se incluye en las compilaciones de lanzamiento; `sql` solo introduce el contexto de ejecución, dialectos, tokenización, particionamiento y claves de tupla, sin introducir ningún analizador de protocolos.
