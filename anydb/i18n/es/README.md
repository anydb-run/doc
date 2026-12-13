# AnyDB

AnyDB es un banco de datos distribuido multiprotocolo escrito en Rust puro, construido sobre el almacenamiento de claves y valores de [TiKV](https://github.com/tikv/tikv) y la planificación sin bloqueo por núcleo, compatible de forma nativa con cuatro protocolos: PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) y Valkey(Redis).

Converge múltiples protocolos sobre una misma base de almacenamiento distribuido, multitenant y de medición, evitando el mantenimiento de clústeres separados para cada motor; al mismo tiempo, admite una escala horizontal progresiva por debajo de la escala de diez millones y la gestión de millones de conexiones inactivas.

Además de funcionar como base de datos principal independiente, AnyDB también puede montarse directamente como réplica de un servidor principal PostgreSQL(PG), MariaDB(MySQL), Oracle o Valkey(Redis) existente, para respaldos geográficos, desviación de consultas de solo lectura y migración progresiva.

## Soporte de protocolos

El servidor habilita todos los protocolos de forma predeterminada; puede recortarlos según necesidad mediante los interruptores de características de Cargo; cada protocolo escucha en un puerto independiente y aísla su propio Keyspace mediante prefijos configurables, por lo que un solo clúster de TiKV puede albergar múltiples instancias de AnyDB que no interfieren entre sí.

| Protocolo | Puerto predeterminado | Interruptor de característica | Alcance de compatibilidad y replicación |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Protocolo PostgreSQL 19 y replicación lógica bidireccional con `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Protocolo MariaDB 11.8 y replicación bidireccional de Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Semánticas de referencia a [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocolo TNS y flujo de cambios lógicos |
| Valkey(Redis) | `6379` | `valkey` | Protocolo Valkey 9.2 (RESP2 predeterminado, admite `HELLO 3` para actualizar a RESP3), Lua 5.1/Function (RESP2 predeterminado, admite `setresp(3)` para habilitar RESP3) y replicación `PSYNC2`/AOF |

Las pruebas de regresión end-to-end de compatibilidad del flujo principal con aplicaciones de código abierto y herramientas de administración están en [compat](https://atomgit.com/anydb/compat).

## Réplicas y respaldos geográficos

Mediante la integración con los flujos de replicación nativos de cada protocolo, AnyDB puede sincronizar datos como réplica sin modificar la base principal ni el código de aplicación existentes:

- Respaldo de contingencia geográfica: suscripción a los cambios del servidor principal upstream entre centros de datos, con persistencia centralizada en el mismo clúster de TiKV.
- Desviación de solo lectura y reportes: absorbe consultas de solo lectura de negocio, exportaciones estadísticas y extracción de respaldos, aliviando la carga del servidor principal.
- Prevención bidireccional de bucles y conmutación progresiva: identificación de origen de transacción para evitar replicación en bucle; admite comparación de escritura dual durante la migración y ensayos de conmutación.

## Multitenant y gobernanza

- Aislamiento de tenants y bases de datos: soporta identificadores de tenant a nivel `u64` y de base de datos a nivel `u64`; un tenant inactivo ocupa solo ~1 KB de metadatos, sin asignar hilos independientes ni Regions vacíos.
- Planificación de conexiones y deshidratación: basado en [hio](https://crates.io/crates/hio), implementa enlazado por núcleo y bucle de eventos de red sin bloqueo; el estado de conexiones inactivas puede deshidratarse y estacionarse para controlar la memoria base.
- Gobernanza de tiempo de espera en cuatro niveles: se toma el menor valor no nulo entre tenant, base de datos, usuario y sesión como límite de tiempo de espera, unificando las restricciones sobre consultas lentas y transacciones largas.
- Facturación de uso: estadísticas en tiempo real de lecturas, escrituras, cómputo y almacenamiento por tenant, por base de datos y por usuario, facilitando la construcción de un sistema de facturación multitenant.

## Contenedores masivos y tokenización en chino

- Almacenamiento de contenedores a escala de cientos de millones: Hash, Set, ZSet, List, Stream y Bitmap bajo Valkey(Redis) se almacenan en TiKV mediante subclaves versionadas; la eliminación de contenedores grandes se realiza mediante conmutación de versión con limpieza asíncrona en segundo plano; las colas de bloqueo se reactivan mediante flujos de cambios y notificaciones inter-núcleo.
- Tokenización en chino y búsqueda a texto completo: la búsqueda a texto completo SQL y la búsqueda Valkey comparten la tokenización en chino de [mcut](https://crates.io/crates/mcut) y la unificación lematizada de [lexf](https://crates.io/crates/lexf) para construir índices invertidos.

## Estructura de módulos

| Directorio | Responsabilidad |
| --- | --- |
| `core/` | Tipos independientes de protocolo, codificación aritmética, serialización de tuplas y evaluación vectorizada de expresiones |
| `codec/` | Codificación binaria y herramientas de generación de código |
| `kv/` | Capa de transporte gRPC de TiKV, control de flujo, manejadores de Keyspace y coordinación de transacciones |
| `engine/` | Metadatos de directorio, AutoID, índices, almacenamiento transaccional, DDL en línea, particionamiento y búsqueda a texto completo |
| `pg/` | Protocolo en línea de PostgreSQL, acceso de red, SPI, replicación lógica y servidor |
| `sql/` | Análisis SQL, optimizador, generación de planes de ejecución, vistas de sistema, lenguaje de procedimientos y disparadores |
| `plugin/` | Extensiones integradas y adaptación de compatibilidad con la ABI de C de PG |
| `app/` | Tiempo de ejecución integrado, proceso de supervisión de servicios y herramientas de línea de comandos |
| `tests/` | Casos de evaluación de compatibilidad del núcleo y verificación end-to-end |

## Inicio rápido del contenedor

Clona el repositorio independiente [de implementación de contenedores AnyDB](https://github.com/anydb-run/docker) para probar con un solo clic el clúster de demostración o el entorno de desarrollo local con consola integrada:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clúster de demostración mínimo (con persistencia de datos montada en ./data/pd y ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# O inicia el entorno de desarrollo local con un solo clic y consola pgAdmin sin contraseña
cd dev && ./up.js
```

En redes chinas, puedes usar la dirección de AtomGit `https://atomgit.com/anydb/docker.git`; para más configuraciones y descripciones de parámetros, consulta [docker](https://atomgit.com/anydb/docker).

## Construcción y ejecución

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

El archivo de configuración utiliza el formato [NestedText](https://nestedtext.org/) (parseado por [serde_nt](https://crates.io/crates/serde_nt)):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: nombre de Keyspace de la API v2.
- `auto_create_keyspace`: si se crea automáticamente el Keyspace mediante PD cuando falta.
- `worker_core_cnt`: número de núcleos de trabajo; se asigna automáticamente 1 núcleo de infraestructura adicional para CDC y GC.
- `plain_listen`: dirección de escucha del servicio en texto plano.
- `admin_listen`: dirección de escucha del panel de administración y métricas de monitoreo.
- `default_tenant_timeout`: plantilla de tiempo de espera predeterminado para nuevos tenants (ms, `0` indica sin límite).
- `tls_mode`: modo de seguridad de transporte; admite `disabled`, `allow` y `require`.
- `tikv.pd_endpoint_li`: lista de direcciones de nodos PD separadas por comas.

Los resultados de pruebas de rendimiento y comparaciones están en [bench](https://atomgit.com/anydb/bench).
