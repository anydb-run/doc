<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/es/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/es/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/es/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/es/mobile.24.svg" width="100%" alt="Haz clic para probar AnyDB, base de datos distribuida de multiprotocolo" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB es una base de datos distribuida y multiprotocolo escrita íntegramente en Rust. Se basa en [TiKV](https://github.com/tikv/tikv) y en la clave

Integra múltiples protocolos sobre una base unificada de almacenamiento distribuido, multitenencia y medición del consumo, sin necesidad de mantener clústeres independientes para cada motor. Admite un escalado horizontal fluido, puede alcanzar decenas de millones de nodos y gestionar millones de conexiones inactivas.

Además de funcionar como base de datos principal independiente, AnyDB puede montarse directamente como réplica de una base de datos principal existente de PostgreSQL (PG) o Valkey (Redis) para realizar copias de seguridad geográficas, descargar cargas de trabajo analíticas de solo lectura y efectuar migraciones incrementales. Las capacidades equivalentes para MariaDB y Oracle todavía están en la hoja de ruta.

## Soporte de protocolos

PostgreSQL y Valkey están habilitados por defecto en el servidor y pueden personalizarse según las necesidades mediante banderas de características de Cargo. MariaDB y Oracle no forman parte del conjunto de características predeterminado y deben habilitarse explícitamente. Cada protocolo escucha en un puerto independiente y aísla su propio espacio de claves mediante un prefijo configurable, lo que permite que un único clúster de TiKV aloje varias instancias de AnyDB sin interferencias mutuas.

| Protocolo | Puerto predeterminado | Bandera de característica | Estado predeterminado | Compatibilidad y alcance de la replicación |
| --- | --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | Habilitado | Protocolo de PostgreSQL 19 y replicación lógica bidireccional basada en `pgoutput` |
| Valkey (Redis) | `6379` | `valkey` | Habilitado | Protocolo de Valkey 9.2 (RESP2 por defecto, actualizable a RESP3 mediante `HELLO 3`), Lua 5.1/funciones (RESP2 por defecto, RESP3 habilitable mediante `setresp(3)`) y replicación `PSYNC2`/AOF |
| MariaDB (MySQL) | `3306` | `mariadb` | Deshabilitado, en la hoja de ruta | Protocolo de MariaDB 13.2 y replicación binlog bidireccional |
| Oracle (IvorySQL) | `1521` | `oracle` | Deshabilitado, en la hoja de ruta | Semántica basada en [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocolo TNS y flujo de cambios lógicos |

Pruebas de regresión de extremo a extremo que cubren la compatibilidad con los flujos de trabajo principales de aplicaciones de código abierto y herramientas de gestión; para más información, consulte [compat](https://atomgit.com/anydb/compat).

## Réplicas y copias de seguridad geográficas

Mediante la ingestión de los flujos de replicación nativos de cada protocolo, AnyDB puede sincronizar datos como réplica sin necesidad de modificar la base de datos principal existente ni el código de las aplicaciones:

- Copias de seguridad para la recuperación ante desastres geográficas: suscríbase a los cambios de una base de datos principal upstream situada en otro centro de datos y persista dichos cambios de forma centralizada en el mismo clúster de TiKV.
- Desvío de cargas de solo lectura y de generación de informes: gestione las consultas de negocio de solo lectura, las exportaciones estadísticas y las extracciones de copias de seguridad para reducir la carga sobre la base de datos principal de origen.
- Prevención de bucles de replicación bidireccionales y transiciones por fases: utilice identificadores de origen de transacciones para evitar bucles de replicación y admita la comparación de escrituras duales y los ensayos de transición durante la migración.

## Multitenant y gobernanza

- Aislamiento de organizaciones y bases de datos: admite identificadores de organización y de base de datos de tipo `u64`. Las organizaciones inactivas solo consumen aproximadamente 1 KB de metadatos y no reciben hilos dedicados ni regiones vacías.
- Programación de conexiones y deshidratación del estado: aproveche [hio](https://crates.io/crates/hio) para la vinculación por núcleo y un bucle de eventos de red sin bloqueos. El estado de las conexiones inactivas puede deshidratarse y suspenderse para mantener la memoria base dentro de límites razonables.
- Gestión de tiempos de espera de cuatro niveles: utilice el valor no nulo más pequeño entre los niveles de organización, base de datos, usuario y sesión como límite máximo de tiempo de espera, y aplique restricciones uniformes a las consultas lentas y a las transacciones prolongadas.
- Medición del consumo y reparto de costes: recopile en tiempo real estadísticas sobre el consumo de lectura, escritura, computación y almacenamiento por organización, base de datos y usuario, lo que facilita la creación de sistemas de facturación multitenencia.

## Contenedores a gran escala y segmentación de texto chino

- Almacenamiento de cientos de millones de contenedores: los contenedores Hash, Set, ZSet, List, Stream y Bitmap de Valkey (Redis) se dividen en subclaves con versión y se almacenan en TiKV. Los contenedores grandes se eliminan mediante el cambio de versión combinado con una limpieza asíncrona en segundo plano, mientras que la activación de las colas de bloqueo se impulsa mediante flujos de cambios y notificaciones entre núcleos.
- Segmentación de texto chino y búsqueda de texto completo: tanto la búsqueda de texto completo en SQL como Valkey Search utilizan [mcut](https://crates.io/crates/mcut) para segmentar el texto chino y [lexf](https://crates.io/crates/lexf) para normalizar las formas de las palabras y construir índices invertidos.

## Hoja de ruta: MariaDB y Oracle

En esta fase, el alcance de la entrega orientada al usuario incluye PostgreSQL, Valkey y los componentes básicos compartidos. El protocolo, el dialecto, las vistas del sistema, la replicación y el conjunto de compatibilidad de MariaDB y Oracle siguen presentes en el repositorio y en los controles de regresión, pero no se incluyen en las versiones predeterminadas:

- Las características predeterminadas de Cargo para `app/srv` y `app/embed` solo incluyen `pg`, `valkey`, `builtin_all` y `pg_abi`; para compilar MariaDB u Oracle es necesario habilitar explícitamente las características `mariadb` u `oracle`.
- La configuración de contenedores y de desarrollo local establece por defecto `mariadb.enabled` y `oracle.enabled` en `false`; las configuraciones de integración específicas pueden volver a habilitarlos.
- Las tarjetas de tareas relacionadas se encuentran en el directorio `issue/next/` y están agrupadas por categorías: conjunto de compatibilidad, gestión, replicación, aplicaciones del ecosistema y rendimiento. La rama principal actual aún no les ha asignado canales de desarrollo paralelos.
- `./test.sh` y `./sh/clippy.sh` siguen utilizando `--all-features`, por lo que las pruebas existentes para ambos motores continúan funcionando como controles de regresión, no como objetivos de aceptación actuales.

Para volver a habilitarlos, primero es necesario completar las tareas pendientes P0/P1 de PostgreSQL, Valkey y los componentes básicos compartidos, proporcionar al menos un caso de aceptación reproducible procedente de una aplicación real y confirmar que no volverán a ocupar los ejecutores compartidos ni las rutas de protocolo.

## Estructura de módulos

| Directorio | Responsabilidad |
| --- | --- |
| `core/` | Tipos independientes del protocolo, codificación y decodificación de tramas, codificación aritmética, serialización de tuplas, estructuras básicas de búsqueda de texto completo y evaluación vectorizada de expresiones |
| `net/` | Primitivas de red compartidas entre protocolos y ensamblaje de escuchadores |
| `kv/` | Capa de transporte gRPC de TiKV, coprocesadores, control de tráfico, manejadores de Keyspace y coordinación de transacciones |
| `engine/` | Metadatos de directorio, AutoID, índices, almacenamiento de transacciones, DDL en línea, particiones, búsqueda de texto completo, directorios de organización, medición del consumo y captura de cambios |
| `sql/` | dialectos SQL, representación intermedia, optimización de planes, ejecutor, máquina virtual y disparadores |
| `db/pg/` | protocolo de PostgreSQL, análisis, vinculación, acceso de red, motor, vistas del sistema y replicación lógica |
| `db/valkey/` | protocolo de Valkey, almacenamiento, servidor, replicación, colas, Lua, JSON y búsqueda |
| `db/mariadb/`、`db/oracle/` | protocolos e implementaciones de MariaDB y Oracle incluidos en la hoja de ruta |
| `plugin/` | complementos de extensión integrados y adaptadores compatibles con la ABI C de PG |
| `app/` | entorno de ejecución embebido, demonios de servicio, interfaz de administración y herramientas de línea de comandos |
| `dev/` | sustitutos de prueba y entornos de ejecución auxiliares para desarrollo |
| `tests/` | casos de prueba para la evaluación de compatibilidad del núcleo y la validación de extremo a extremo |

## Inicio rápido con contenedores

Clona el repositorio independiente de [despliegue de contenedores de AnyDB](https://github.com/anydb-run/docker) para iniciar con un solo clic un clúster de demostración o un entorno de desarrollo local con consola integrada:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clúster mínimo del núcleo (con persistencia de datos montada en ./data/pd y ./data/tikv)
./up.js

# O inicia el entorno de desarrollo local con un solo clic, que incluye consolas de pgAdmin 4 y phpMyAdmin sin contraseña
./dev.js
```

Para redes de China continental, puedes sustituirlo por la dirección de AtomGit `https://atomgit.com/anydb/docker.git`. Para obtener más información sobre las opciones de configuración y los parámetros, consulta [docker](https://atomgit.com/anydb/docker).

## Construcción y ejecución

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Ejecutar pruebas

Ejecuta `./test.sh` en el directorio raíz del repositorio para activar todas las funciones, ejecutar las pruebas habituales y resumir los fallos. Durante el desarrollo, utiliza `-p` para seleccionar paquetes y `--test` para seleccionar grupos de pruebas, evitando compilar pruebas no relacionadas. Al final puedes añadir fragmentos de nombres de casos de prueba.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Los casos de prueba de permisos, comandos, red, canalizaciones y almacenamiento de Valkey se encuentran en `access`, `command`, `network`, `pipeline` y `storage`, respectivamente. Añade los casos nuevos al directorio correspondiente y registra el módulo en `main.rs`. Las pruebas que necesiten un asignador global independiente deben compilarse por separado.

La interfaz de administración dispone de un espacio de trabajo independiente. Ejecuta `./app/admin/test.sh` para comprobar los permisos locales y la lectura y escritura de métricas de uso. Al añadir `--all` también se pueden validar un clúster real, los grupos de computación y el proceso de facturación; previamente es necesario compilar `anydbd`.

### Configuración

El archivo de configuración utiliza el formato [NestedText](https://nestedtext.org/) y es analizado por [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: prefijo del espacio de claves de la API v2 compartido por todos los motores.
- `node_id`: identificador único a nivel global del nodo de computación.
- `auto_create_keyspace`: indica si se debe crear automáticamente el espacio de claves mediante PD cuando no exista.
- `worker_core_cnt`: número de núcleos de trabajo. El sistema asignará automáticamente un núcleo adicional para infraestructura, destinado a CDC y GC.
- `admin_listen`: dirección de escucha de la interfaz de administración y las métricas de supervisión.
- `default_org_timeout`: plantilla de tiempo de espera predeterminada para las organizaciones recién creadas, en milisegundos (`0` indica sin límite).
- `tls_mode`: modo de seguridad de transporte; admite `disabled`, `allow` y `require`. Los dos últimos requieren configurar simultáneamente `tls_cert` y `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: secciones de configuración independientes para cada motor. `enabled` controla si se activa la escucha, y `plain_listen` configura la dirección de escucha en texto plano.
- `valkey.inline_value_max_byte`: límite máximo para almacenar valores de forma incrustada; si se supera, se almacenan en rutas fragmentadas.
- `tikv.pd_endpoint_li`: lista separada por comas de las direcciones de los nodos de PD.

## Publicación precompilada y compilación multiplataforma

Cada vez que se envía la etiqueta `pg-v*`, el flujo de trabajo compila en paralelo en un contenedor Linux los paquetes de publicación de los seis objetivos para Linux, macOS y Windows (MSVC) (`anydb.pg-<os>-<arch>.tar.zst` y `SHA256SUMS.txt`) y los publica en GitHub Releases.

Flujo de construcción, verificación y publicación con un solo paso en local:

```bash
# Compilación cruzada local con Docker y verificación de todos los objetivos (usa por defecto la fuente de imagen ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Vista previa o ejecución de la publicación con un solo paso (actualiza VERSION, hace commit, crea la etiqueta y envía a GitHub mediante SSH)
./dist.js --dry-run
./dist.js
```

Para más información sobre las variables de entorno por capas (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), las actualizaciones programadas de imágenes y los guiones del flujo de trabajo, consulte [Publicación multiplataforma e integración continua](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Para obtener información sobre las pruebas de estrés de rendimiento y los resultados comparativos, consulta [bench](https://atomgit.com/anydb/bench).
