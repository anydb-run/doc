<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Haz clic para probar la base de datos distribuida AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

En la era de la inteligencia artificial, los principales usuarios de las bases de datos están pasando de ser humanos a ser agentes.

Una conversación, una tarea, una generación de aplicación: las bases de datos se crean en cualquier momento y lugar, y crecen de forma continua.

Este nuevo modelo de base de datos ilimitada atraviesa por completo la arquitectura tradicional de bases de datos:

- La masiva cantidad de microbases de datos que no pueden soportar:

  Las bases de datos tradicionales asignan procesos, memoria compartida y pools de conexiones por instancia; incluso en reposo, consumen una gran cantidad de memoria.

  Ante la creación constante y el letargo prolongado de microbases de datos ilimitadas, el hardware resulta insuficiente y no da abasto.

- Alta complejidad operativa:

  A medida que los costos de desarrollo disminuyen continuamente, «construir un sitio web con una sola frase» se ha vuelto lo habitual.

  Configurar entornos y provisionar credenciales para los agentes se está convirtiendo en un nuevo costo operativo.

  Bases de datos, almacenamiento de objetos, dominios, certificados, correo electrónico y tareas programadas, entre muchas más.

  Múltiples servicios que operan de forma aislada, con un costo de mantenimiento elevado.

- Escalaridad limitada:

  Soluciones como [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) se construyen sobre SQLite y almacenamiento de objetos; aunque son ligeras al inicio, la capacidad máxima por base de datos es de solo 10 GB y las escrituras están limitadas a un punto serial.

  En cuanto la tráfico de una aplicación creada al momento se dispara y los datos aumentan de forma masiva, se topan rápidamente con el techo arquitectónico de capacidad y throughput.

Una nueva era requiere una nueva arquitectura.

AnyDB nació para ello: construido desde cero con Rust, es una base full-stack diseñada para la era de la inteligencia artificial y capaz de soportar bases de datos ilimitadas.

AnyDB = almacenamiento de objetos + base de datos + runtime de funciones sin servidor + tareas programadas + servidor de correo + solicitud automatizada de certificados + resolución de dominios + …

## Ventajas de la arquitectura

### Soporte para bases de datos y tablas ilimitadas

En las bases de datos tradicionales, crear una base o una tabla implica generar un nuevo directorio y varios archivos físicos en el sistema de archivos, además de copiar directorios del sistema, lo que consume varios MB de disco, una cantidad considerable de memoria y manejadores de archivos. Al llegar a decenas de miles, el nodo acaba colapsando.

En AnyDB, cada organización, base de datos y tabla no es más que un prefijo numérico ligero dentro de un espacio de claves unificado: no se crean archivos físicos ni se asignan procesos independientes o pools de memoria fijos.

Crear una organización o base de datos vacía solo añade alrededor de 1 KB de metadatos en disco; crear una tabla vacía, apenas unos cientos de bytes.

Los datos y los metadatos se cargan bajo demanda y se eliminan automáticamente cuando están inactivos: aunque en el clúster haya millones de bases de datos y tablas creadas por agentes inteligentes que permanezcan inactivas durante mucho tiempo, el consumo de memoria es prácticamente nulo cuando no hay solicitudes y la respuesta es inmediata cuando las hay.

### Una única base cubre toda la pila y reduce los costes operativos

Una única imagen integra todas las capacidades necesarias para el backend de un sitio web completo, y basta con activar las que se necesiten:

- Base de datos relacional distribuida (compatible con PostgreSQL, con búsqueda vectorial y de texto completo integradas)
- Lectura/escritura de claves y valores en Valkey, scripts Lua y réplicas de solo lectura (activación bajo demanda)
- Almacenamiento de objetos compatible con S3
- Entorno de ejecución de funciones sin servidor
- Tareas programadas distribuidas
- Servidor de correo electrónico
- Solicitud automatizada de certificados
- Resolución autoritativa de dominios

Ya no es necesario configurar repetidamente claves entre una docena de servicios en la nube. Para cada organización se pueden centralizar la autorización, los límites y la recuperación con un solo clic.

Al integrar el entorno de ejecución de funciones sin servidor, el motor de la base de datos y el almacenamiento de objetos en un mismo proceso, se elimina directamente el coste de la comunicación entre servicios, lo que supone una mejora notable del rendimiento:

- Se eliminan los saltos de red y el coste de las puertas de enlace:

  En las arquitecturas tradicionales en la nube, que una función consulte una base de datos implica atravesar la red, realizar un handshake TLS y pasar por un proxy del pool de conexiones (normalmente entre 1 y 5 ms en el mismo centro de datos, y entre 10 y 30 ms si se cruza una región o se usa una puerta de enlace HTTP); si la función o la base de datos leen o escriben en el almacenamiento de objetos de la nube, además deben pasar por HTTPS, autenticación mediante firma y reenvío a través de la puerta de enlace (entre 10 y 50 ms por operación, con valores atípicos que suelen alcanzar entre 50 y 150 ms).

  Si una única solicitud de negocio incluye unas cuantas consultas a la base de datos y una o dos lecturas o escrituras de archivos, solo el ida y vuelta de la comunicación entre servicios puede consumir entre decenas y más de cien milisegundos.

- La conexión directa dentro del proceso acelera significativamente todo el recorrido:

  AnyDB integra en un mismo proceso el entorno de ejecución de funciones `workerd` embebido, el motor de la base de datos y el almacenamiento de objetos, y comparte el mismo bucle de eventos `hio`. Cuando una función accede a la base de datos, al almacenamiento de objetos o a los activadores de eventos del mismo nodo, lo hace directamente a través de canales internos, sin HTTP, sin handshakes de cifrado adicionales ni reenvío a través de puertas de enlace externas.

  Dentro del mismo nodo, una consulta a la base de datos o una lectura/escritura de objetos se reduce a entre 0,1 y 0,5 ms; incluso la comunicación entre nodos del clúster mediante conexiones directas QUIC internas solo tarda entre 0,5 y 2 ms.

  En comparación con las arquitecturas tradicionales compuestas por múltiples servicios, la latencia de cada comunicación de almacenamiento o consulta a la base de datos puede reducirse entre 10 y 50 veces. Para las interfaces típicas y las tareas de agentes inteligentes que, en una sola solicitud, consultan la base de datos, leen o escriben archivos y activan callbacks de forma consecutiva, la velocidad de respuesta de extremo a extremo suele aumentar entre 5 y 20 veces, y la latencia atípica bajo alta concurrencia también se reduce considerablemente.

### Reducción significativa del coste de almacenamiento

- Almacenamiento de objetos: códigos de borrado más compresión transparente por capas

  Frente a las tres réplicas tradicionales, que ocupan 3 veces el espacio en disco, los códigos de borrado solo requieren 1,5 veces (en clústeres pequeños, con `2+1` o `4+2`) o incluso 1,25 veces (en clústeres grandes, con `8+2` o `16+4`). Solo con la redundancia ya se ahorra entre un 50 % y más del 58 % del espacio.

  Si además se aplica la compresión transparente por capas `mzstd` y LZ4, implementada íntegramente en Rust, suele ser posible ahorrar entre un 50 % y un 75 % adicionales en registros, JSON y objetos de texto (los archivos de audio y vídeo ya comprimidos, así como las imágenes, se omiten automáticamente para no malgastar recursos de cálculo).

- Base de datos relacional: reducción drástica de costes frente a las tres réplicas tradicionales de PostgreSQL

  Una instalación tradicional de PostgreSQL con alta disponibilidad suele emplear una réplica primaria y dos secundarias, es decir, tres réplicas, y almacena tres copias completas de los datos de las tablas, los índices y los registros.

  Además, PostgreSQL solo activa por defecto la compresión de valores individuales (TOAST, mediante `pglz` o `lz4`) para campos grandes de más de 2 KB. En las tablas de negocio habituales, las numerosas filas pequeñas, los textos cortos y las páginas de índices prácticamente no se comprimen.

  AnyDB comprime por capas bloques de datos enteros de tablas e índices (usando LZ4 en la capa caliente y `mzstd`, que ofrece una mayor tasa de compresión y admite diccionarios compartidos, en las capas tibia y fría), y los almacena en disco según un código de borrado (1,5 o 1,25 veces el tamaño original). En segundo plano, solo es necesario realizar una única fusión.

  Gracias a la combinación de la tasa de compresión y los códigos de borrado, incluso cuando el negocio se basa principalmente en texto grande (y PostgreSQL ya ha activado la compresión TOAST), el uso total de disco suele representar solo entre un tercio y una quinta parte del de las tres réplicas tradicionales. Si predominan las filas pequeñas habituales y los índices múltiples, el uso de disco puede reducirse incluso a entre una quinta y una décima parte.

### Superación de los límites de una única base de datos y escalado horizontal fluido

- Inicio extremadamente ligero y escalado sin migración de bases de datos ante picos de carga:

  AnyDB se basa de forma nativa en un almacenamiento distribuido por fragmentos.

  Las microbases creadas sin complicaciones se expanden automáticamente entre fragmentos y nodos cuando el tráfico aumenta bruscamente, sin necesidad de detener el sistema para dividirlas ni de migrarlas entre motores distintos.

- Capa de cálculo sin estado:

  Todos los datos persistentes se almacenan en la capa de almacenamiento de objetos, mientras que los nodos de cálculo conservan localmente únicamente una caché de aceleración que puede eliminarse en cualquier momento.

  Los nodos de cálculo pueden aumentarse o reducirse en cualquier momento según el tráfico. Incluso si fallan inesperadamente, no es necesario rescatar su disco local: cuando expire el arrendamiento (15 segundos por defecto, aunque se puede configurar), otros nodos asumirán automáticamente el servicio, sin perder ninguna transacción ya confirmada.

- Permite ampliar el sistema en caliente:

  Tanto los nodos de almacenamiento como los pools de almacenamiento admiten la expansión en línea en todo momento, sin necesidad de detener el servicio, migrar bases de datos ni reconstruir los datos existentes.

  Por ejemplo, si en la fase inicial se crea un pool de almacenamiento `2+1` con 3 máquinas, al añadir nuevas máquinas a medida que crecen los datos se puede montar directamente un nuevo pool con la proporción más económica `8+2`. Basta con aumentar la ponderación del nuevo pool para que los datos nuevos fluyan automáticamente hacia él.

  Cuando sea necesario retirar una máquina antigua, basta con reducir a 0 la ponderación del pool antiguo. El sistema reducirá automáticamente la velocidad y migrará los datos antiguos al nuevo pool, dejando paso a las lecturas y escrituras en línea; una vez vaciado, el pool antiguo podrá retirarse con seguridad.

- Desacoplamiento entre la consolidación en segundo plano y las consultas en línea:

  La fusión de datos y la recolección de basura, que consumen mucho disco, pueden ejecutarse de forma asíncrona en máquinas independientes y de bajo coste, sin competir por los recursos de cálculo ni por el ancho de banda del disco de las consultas en línea, lo que garantiza una latencia estable bajo alta concurrencia.

### Entorno de ejecución propio y suspensión de conexiones

- Entorno de ejecución asíncrono y biblioteca de red propios:

  La capa inferior se basa en [hio](https://atomgit.com/anydb/hio), desarrollado internamente, que integra por completo la planificación asíncrona, la E/S de archivos y las pilas de red TCP, UDP, TLS, HTTP y QUIC. En Linux, activa por defecto `io_uring` y es compatible automáticamente con `epoll`.

  Emplea una arquitectura de un solo hilo por núcleo, en la que cada hilo de trabajo está vinculado a un núcleo de CPU concreto. Cada núcleo dispone de su propio bucle de eventos y pool de memoria, lo que elimina la contención por bloqueos entre núcleos y los cambios de contexto en las rutas críticas.

  En una comparación realizada en 11 máquinas reales de distintas plataformas y 103 escenarios de referencia, superó en un 40 % de media a los entornos de ejecución asíncronos de Rust más habituales.

- Un gran número de conexiones inactivas apenas ocupa memoria:

  En pruebas sobre Linux, 20 000 conexiones TCP inactivas ocupan solo 311,2 KiB de memoria heap, lo que equivale a 15 bytes por conexión.

  En cuanto una conexión queda inactiva, el sistema libera su caché de lectura y escritura y su contexto de ejecución, y solo conserva una marca mínima que escucha en el puerto, sin seguir consumiendo memoria en vano.

  Si una conexión permanece inactiva durante mucho tiempo, su estado de sesión se empaqueta de forma centralizada; la memoria física liberada se reorganiza periódicamente y se devuelve al sistema operativo.

  En cuanto el cliente envía una nueva solicitud, el sistema reactiva la conexión y restaura el estado al instante, sin que la aplicación lo perciba.

## Prueba rápida

Inicia con un único comando de Docker una instancia de un solo nodo con volúmenes persistentes (sustituye la contraseña por la tuya):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Para más información sobre el desarrollo local, las comprobaciones de estado y la orquestación con Compose, consulta [Entorno de desarrollo](./deploy/dev.md); para la instalación de binarios en máquinas bare metal de producción y la creación de clústeres de alta disponibilidad, consulta [Clústeres en producción](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` solo se utiliza para establecer la contraseña predeterminada de PostgreSQL; si necesita inicializar también las claves de acceso del almacenamiento de objetos S3, consulte [Inicialización y gestión de credenciales](./deploy/init.md).

## Navegación de la documentación

- [Visión general de la arquitectura](./arch/overview.md): posicionamiento por capas de la pila completa, gobernanza multitenant y mecanismos de integración de todas las capas en el mismo proceso.
- [Capa de almacenamiento de objetos](./arch/storage.md): compatibilidad con el protocolo S3, código de borrado, compresión por capas, expansión en caliente, enrutamiento por consenso y escritura directa en disco sin formatear.
- [Capa de base de datos relacional](./arch/db.md): compatibilidad con PostgreSQL, motor de clave-valor para almacenamiento orientado a objetos, caché de dos niveles, computación sin estado y transacciones distribuidas.
- [Entorno de ejecución de funciones y servicios de extensión](./arch/runtime.md): entorno de ejecución de funciones `workerd` integrado, tareas programadas distribuidas, correo electrónico, certificados y resolución de nombres de dominio.
- [Entorno de desarrollo](./deploy/dev.md): inicio rápido en un solo nodo con Docker, verificación de persistencia, gestión de múltiples organizaciones y orquestación con Compose.
- [Clúster en producción](./deploy/cluster.md): paquete de instalación binario para Linux y despliegue con systemd, alta disponibilidad en tres nodos y clúster con separación de almacenamiento y computación.
- [Inicialización y gestión de credenciales](./deploy/init.md): contraseña para un solo nodo, inicialización de todos los motores (PostgreSQL y claves de S3) y recuperación del administrador raíz.
- [División de funciones y tokens en el plano de control](./deploy/control.md): división de funciones entre la base de datos y la interfaz HTTP, autorización nativa de roles y modelo unificado de tokens.
- [Activación y permisos de PostgreSQL](./pg/provision.md): gestión de múltiples organizaciones y bases de datos, autorización de roles y extensiones integradas.
- [Activación y autorización de Valkey](./valkey/provision.md), que incluye [conexión y lectura/escritura](./valkey/usage.md), [ejecución de scripts Lua](./valkey/lua.md), [réplicas de solo lectura](./valkey/replica.md) y [consulta de uso](./valkey/metering.md).
- [Activación y despliegue del almacenamiento de objetos](./storage/provision.md): pools de almacenamiento, claves de acceso, conexión de clientes y expansión en línea.
- [Activación y despliegue del entorno de ejecución de funciones](./fn/provision.md): publicación de funciones, llamadas de disparadores y vinculación dentro del proceso.
- [Referencia de archivos de configuración](./deploy/config.md): descripción completa de `node.nt`, los archivos `.nt` de cada rol opcional y las variables de entorno.
- [Resolución de nombres de dominio](./dns/provision.md): zonas y registros autoritativos, generación dinámica de registros de correo electrónico.
- [Automatización de certificados](./cert/provision.md): emisión y renovación automáticas mediante ACME, carga en caliente y distribución a múltiples extremos.
- [Servicio de correo electrónico](./mail/provision.md): activación de dominios de correo electrónico, DKIM, reenvío de rutas y cuentas de envío.

## Compilar desde el código fuente

Si necesita reducir el tamaño del binario según el rol o participar en el desarrollo del núcleo, puede clonar directamente el repositorio de código abierto `anydb` para compilarlo (instale previamente la cadena de herramientas de Rust y [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Obtener una versión bloqueada de workerd independiente (necesaria para resolver las dependencias del espacio de trabajo de la aplicación)
./sync.js

# Compilar el servidor (anydbd) y la herramienta de línea de comandos (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

La compilación predeterminada ya incluye PostgreSQL, S3, almacenamiento de objetos, clave-valor distribuido, consenso, tareas programadas, resolución de nombres de dominio y capacidades de correo electrónico, por lo que no es necesario instalar Bazel. Si también desea incluir el entorno de ejecución de funciones sin servidor (`workerd`), instale Bazel y active la característica `worker_workerd`.

Ejemplo de compilación independiente por combinación de roles:

```sh
# Compilar solo la base de almacenamiento (objetos, clave-valor, consenso y compactación)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Compilar solo la puerta de enlace de PostgreSQL y S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Si desea participar en el desarrollo y ejecutar la suite de pruebas, ejecute `./init.sh` para instalar los scripts de desarrollo compartidos y, a continuación, ejecute `./test.sh`; antes de compilar, también puede usar `./sync.js --dry-run` para realizar una comprobación previa del directorio del espacio de trabajo. Para obtener más información sobre la validación del espacio de trabajo, las pruebas por módulos y la compilación sin conexión, consulte [Compilación y pruebas en un único repositorio](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repositorios relacionados y lecturas complementarias

- [Imágenes oficiales de Docker Hub](https://hub.docker.com/r/anydb/anydb): imágenes preconstruidas para las arquitecturas Linux AMD64 y ARM64.
- [Orquestación de contenedores y entorno de desarrollo con un solo clic](https://github.com/anydb-run/docker): orquestación de desarrollo en una sola máquina y con doble base de datos, entorno de referencia con PostgreSQL nativo y consola web.
- [Suite de pruebas de compatibilidad](https://atomgit.com/anydb/compat): validación de compatibilidad de extremo a extremo para controladores reales y aplicaciones de código abierto.
- [Espacio de trabajo de evaluación de rendimiento](https://atomgit.com/anydb/bench): pruebas de referencia con YCSB, TPC-H y cargas de trabajo mixtas de almacenamiento de objetos.
