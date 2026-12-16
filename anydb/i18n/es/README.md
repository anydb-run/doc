# AnyDB

AnyDB es una base de datos distribuida y multiprotocolo escrita íntegramente en Rust. Basada en el almacén clave-valor [TiKV](https://github.com/tikv/tikv) y en la programación sin bloqueo por núcleo, actualmente ofrece PostgreSQL (PG) y Valkey (Redis) como líneas principales, mientras refuerza de forma continua la base compartida de organización, catálogo, transacciones, índices y recolección de basura. MariaDB (MySQL) y Oracle (IvorySQL) conservan sus implementaciones y pruebas, pero están deshabilitadas por defecto y se han trasladado a la hoja de ruta.

Consolida múltiples protocolos sobre una única base de almacenamiento distribuido, multiinquilinato y medición, eliminando la necesidad de mantener clústeres separados para distintos motores. También admite un escalado horizontal fluido hasta la escala de decenas de millones y puede alojar millones de conexiones inactivas.

Además de funcionar como base de datos primaria independiente, AnyDB puede conectarse directamente como réplica de una base de datos primaria existente de PostgreSQL (PG) o Valkey (Redis) para copia de seguridad en sitio externo, descarga de análisis de solo lectura y migración incremental. Las mismas capacidades para MariaDB y Oracle permanecen en la hoja de ruta.

## Soporte de protocolos

PostgreSQL y Valkey están habilitados por defecto en el servidor y pueden recortarse selectivamente mediante banderas de características de Cargo. MariaDB y Oracle no forman parte del conjunto de características por defecto y requieren una activación explícita. Cada protocolo escucha en un puerto independiente y aísla su propio Keyspace mediante un prefijo configurable, lo que permite que un único clúster de TiKV aloje varias instancias de AnyDB sin interferencias.

| Protocolo | Puerto predeterminado | Banderas de características | Estado predeterminado | Alcance de compatibilidad y replicación |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Habilitado | Protocolo PostgreSQL 19 y replicación lógica bidireccional mediante `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Habilitado | Protocolo Valkey 9.2 (RESP2 por defecto, con actualización a RESP3 mediante `HELLO 3`), Lua 5.1/Function (RESP2 por defecto, con RESP3 habilitado mediante `setresp(3)`) y replicación `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Deshabilitado, hoja de ruta | Protocolo MariaDB 11.8 y replicación Binlog bidireccional |
| Oracle(IvorySQL) | `1521` | `oracle` | Deshabilitado, hoja de ruta | Semántica basada en [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocolo TNS y flujos de cambios lógicos |

Las pruebas de regresión de extremo a extremo que cubren la compatibilidad del flujo de trabajo principal con aplicaciones de código abierto y herramientas de administración están disponibles en [compat](https://atomgit.com/anydb/compat).

## Réplicas y copia de seguridad en sitio externo

Al incorporar el flujo de replicación nativo de cada protocolo, AnyDB puede sincronizar datos como réplica sin modificar las bases de datos primarias existentes ni el código de las aplicaciones:

- Copia de seguridad externa para la recuperación ante desastres: suscríbase a los cambios de una primaria de origen situada en otro centro de datos y almacénelos de forma persistente y centralizada en el mismo clúster de TiKV.
- Descarga de consultas de solo lectura y generación de informes: procese consultas de negocio de solo lectura, exportaciones estadísticas y extracciones de copias de seguridad para reducir la carga en la primaria de origen.
- Prevención de bucles bidireccionales y conmutación por fases: utilice identificadores de origen de las transacciones para evitar bucles de replicación, con compatibilidad para comparaciones de doble escritura y simulacros de conmutación durante la migración.

## Multitenencia y gobernanza

- Aislamiento de organizaciones y bases de datos: admite identificadores de organización `u64` e identificadores de base de datos `u64`. Una organización inactiva consume solo aproximadamente 1 KB de metadatos y no se le asignan subprocesos dedicados ni regiones vacías.
- Planificación y deshidratación de conexiones: implementa el anclaje por núcleo y bucles de eventos de red sin bloqueos mediante [hio](https://crates.io/crates/hio). El estado de las conexiones inactivas se puede deshidratar y dejar en reposo para mantener bajo control el consumo mínimo de memoria.
- Gobernanza de tiempos de espera en cuatro niveles: el menor valor distinto de cero entre los niveles de organización, base de datos, usuario y sesión se utiliza como límite de tiempo de espera, lo que impone restricciones uniformes a las consultas lentas y a las transacciones de larga duración.
- Medición del uso y asignación de costes: ofrece estadísticas en tiempo real sobre lecturas y escrituras, computación y uso del almacenamiento por organización, base de datos y usuario, lo que facilita la creación de un sistema de facturación para varias organizaciones.

## Contenedores a escala masiva y segmentación de palabras en chino

- Almacenamiento de cientos de millones de contenedores: los contenedores Hash, Set, ZSet, List, Stream y Bitmap de Valkey (Redis) se dividen en subclaves versionadas y se almacenan en TiKV. Los contenedores de gran tamaño se eliminan mediante un cambio de versión combinado con una limpieza asíncrona en segundo plano, mientras que la reactivación de las colas bloqueantes se basa en flujos de cambios y notificaciones entre núcleos.
- Segmentación de palabras en chino y búsqueda de texto completo: tanto la búsqueda de texto completo de SQL como Valkey Search utilizan [mcut](https://crates.io/crates/mcut) para la segmentación de palabras en chino y [lexf](https://crates.io/crates/lexf) para la normalización de las formas de las palabras con el fin de crear índices invertidos.

## Hoja de ruta: MariaDB y Oracle

El alcance de entrega visible para el usuario en esta fase incluye PostgreSQL, Valkey y la base compartida. Los protocolos, dialectos, vistas del sistema, replicación y suites de compatibilidad de MariaDB y Oracle permanecen en el repositorio y en el control de regresión, pero no forman parte de la distribución predeterminada:

- Las características predeterminadas de Cargo de `app/srv` y `app/embed` solo incluyen `pg`, `valkey`, `builtin_all` y `pg_abi`; compilar MariaDB u Oracle requiere explícitamente la característica `mariadb` u `oracle`.
- Las configuraciones de contenedores y de desarrollo local establecen por defecto `mariadb.enabled` y `oracle.enabled` en `false`; las configuraciones de integración dedicadas pueden volver a activarlos.
- Sus tarjetas de tarea se encuentran en `issue/next/`, agrupadas por suite de compatibilidad, administración, replicación, aplicaciones del ecosistema y rendimiento. La rama principal actual no asigna carriles concurrentes para ellas.
- `./test.sh` y `./sh/clippy.sh` siguen utilizando `--all-features`, por lo que las pruebas existentes para ambos motores continúan siendo un control de regresión, no un objetivo de aceptación actual.

Volver a activarlos requiere liquidar el backlog P0/P1 de PostgreSQL, Valkey y la base compartida, proporcionar al menos un camino reproducible de aceptación con aplicaciones reales y confirmar que no vuelvan a ocupar los caminos compartidos del ejecutor o del protocolo.

## Estructura de módulos

| Directorio | Responsabilidades |
| --- | --- |
| `core/` | Tipos agnósticos al protocolo, codificación aritmética, serialización de tuplas y evaluación vectorizada de expresiones |
| `codec/` | Codificación binaria y herramientas de generación de código |
| `kv/` | Capa de transporte gRPC de TiKV, control de flujo, manejadores de Keyspace y coordinación de transacciones |
| `engine/` | Metadatos del catálogo, AutoID, índices, almacenamiento transaccional, DDL en línea, particionamiento y búsqueda de texto completo |
| `pg/` | Protocolo de cable de PostgreSQL, entrada de red, SPI, replicación lógica y servidor |
| `sql/` | Análisis SQL, optimizador, generación de planes de ejecución, vistas del sistema, lenguajes procedimentales y disparadores |
| `plugin/` | Plugins de extensión integrados y adaptadores de compatibilidad con la ABI C de PG |
| `app/` | Entorno de ejecución embebido, demonio de servicio y herramientas de línea de comandos |
| `tests/` | Evaluaciones de compatibilidad del núcleo y casos de prueba de validación de extremo a extremo |

## Inicio rápido con contenedores

Clona el repositorio independiente [de implementación de contenedores de AnyDB](https://github.com/anydb-run/docker) para poner en marcha un clúster de demostración o un entorno de desarrollo local con una consola integrada en un solo clic:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clúster minimalista (persistencia de datos montada en ./data/pd y ./data/tikv)
./up.js

# O lanzar el entorno de desarrollo local de un clic con pgAdmin 4 y la consola de phpMyAdmin sin contraseña
./dev.js
```

En redes de China continental, puede usar la URL de AtomGit `https://atomgit.com/anydb/docker.git` en su lugar; consulte [docker](https://atomgit.com/anydb/docker) para obtener más información sobre las opciones y parámetros de configuración.

## Compilación y ejecución

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Los archivos de configuración utilizan el formato [NestedText](https://nestedtext.org/) y se analizan con [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: nombre del Keyspace de la API v2.
- `auto_create_keyspace`: si se debe crear automáticamente el Keyspace a través de PD en caso de que no exista.
- `worker_core_cnt`: número de núcleos de trabajo. Se asigna automáticamente un núcleo adicional de infraestructura para CDC y GC.
- `plain_listen`: dirección de escucha para los servicios sin cifrar.
- `admin_listen`: dirección de escucha para la interfaz de administración y las métricas de monitoreo.
- `default_org_timeout`: plantilla de tiempo de espera predeterminada para organizaciones recién creadas, en milisegundos (`0` significa sin límite).
- `tls_mode`: modo de seguridad de transporte; admite `disabled`, `allow` y `require`.
- `tikv.pd_endpoint_li`: lista de direcciones de nodos PD separadas por comas.

Véase [bench](https://atomgit.com/anydb/bench) para pruebas de estrés de rendimiento y resultados comparativos.
