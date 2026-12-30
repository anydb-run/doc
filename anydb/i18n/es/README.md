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

  Ante microbases de datos ilimitadas que se crean al instante y permanecen inactivas durante largos períodos, el hardware y las facturas simplemente no cierran.

- Alta complejidad operativa:

  A medida que los costos de desarrollo disminuyen continuamente, «construir un sitio web con una sola frase» se ha vuelto lo habitual.

  Configurar entornos y provisionar credenciales para los agentes se está convirtiendo en un nuevo costo operativo.

  Bases de datos, almacenamiento de objetos, dominios, certificados, correo electrónico y tareas programadas, entre muchas más.

  Múltiples servicios que operan de forma aislada, con un costo de mantenimiento elevado.

- Escalaridad limitada:

  Soluciones como [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) se construyen sobre SQLite y almacenamiento de objetos; aunque son ligeras al inicio, la capacidad máxima por base de datos es de solo 10 GB y las escrituras están limitadas a un punto serial.

  En cuanto la tráfico de una aplicación creada al momento se dispara y los datos aumentan de forma masiva, se topan rápidamente con el techo arquitectónico de capacidad y throughput.

Una nueva era requiere una nueva arquitectura.

AnyDB nació para esto, construida desde cero sobre Rust.

## Arquitectura técnica

AnyDB = almacenamiento de objetos + base de datos + runtime de funciones sin servidor + tareas programadas + servidor de correo + solicitud automatizada de certificados + resolución de dominios + …

### Capa de almacenamiento de objetos

La capa de almacenamiento de objetos es el cimiento de persistencia de todo el sistema. Utiliza un diseño de nodos entre pares, establece consenso sin depender de servicios externos, almacena datos mediante codificación de corrección de errores y compresión transparente por capas, y admite expansión en caliente en línea sin interrupción del servicio.

#### Compatible con el protocolo S3

- Interfaces estándar listas para usar:

  Compatible de forma nativa con el protocolo S3, con autenticación por firma, carga multipart, control de versiones, cifrado del lado del servidor, políticas de acceso, configuración CORS y limpieza automática por caducidad de ciclo de vida.

  Los clientes y herramientas S3 existentes en cualquier lenguaje pueden conectarse directamente sin modificaciones.

- Optimización unificada para objetos grandes y pequeños:

  Los objetos pequeños se empaquetan y consolidan automáticamente antes de la escritura, evitando que una gran cantidad de archivos pequeños desborde el índice; los objetos grandes usan lectura y escritura en flujo, sin cachear el archivo completo en memoria.

  Los metadatos de cubos y objetos reutilizan la capa de valores clave distribuida; los bloques de datos reales se escriben directamente en la capa de almacenamiento de objetos.

#### Almacenamiento con codificación de corrección de errores

- Configuración flexible según el tamaño del clúster:

  La codificación de corrección de errores divide un conjunto de datos en `K` bloques de datos y calcula `M` bloques de paridad, generando en total `K+M` fragmentos distribuidos en distintos nodos o discos.

  Ya sean bloques de datos o de paridad los que se dañen, siempre que no se corrompan simultáneamente más de `M`, con cualquier `K` fragmentos restantes basta para reconstruir por completo los datos originales.

  Por ejemplo, `2+1` da un total de 3 copias: si se corrompe cualquiera de ellas, las otras 2 permiten la recuperación; `4+2` da 6 copias: si se corrompen simultáneamente 2 cualesquiera, aún se puede recuperar la totalidad.

  En un solo nodo, la escritura directa por defecto es (`1+0`), sin redundancia adicional.

  Cuantos más nodos tenga el clúster, más bloques de datos pueden repartir los bloques de paridad, reduciendo el costo de almacenamiento efectivo por unidad.

  Un clúster pequeño de 3 nodos puede configurarse con `2+1`, requiriendo solo 1,5 veces el espacio, un 50 % menos de discos que tres réplicas; con 6 discos o más, puede usarse `4+2`, tolerando simultáneamente la falla de dos discos con el mismo factor de 1,5; un clúster grande de 10 discos o más puede usar `8+2` o `16+4`, requiriendo solo 1,25 veces el espacio y ahorrando más del 58 % de discos frente a tres réplicas.

- Omisión de discos lentos y lectura concurrente:

  El sistema rastrea en tiempo real el estado de salud de cada disco y omite automáticamente los discos lentos o averiados.

  Al leer, varios discos aportan fragmentos en paralelo; en cuanto se reúnen `K` fragmentos, se reconstruye de inmediato el dato completo sin que un disco lento individual retrase la respuesta global.

- Autosanación en segundo plano y cesión automática de ancho de banda:

  En segundo plano se realiza una inspección periódica que detecta y repara fragmentos de datos dañados o ausentes.

  Al detectar actividad de lectura/escritura intensa en línea, la tarea de autosanación reduce automáticamente su velocidad para no competir con el ancho de banda de los negocios.

#### Compresión transparente por capas

- Compresión jerárquica según calidez de datos:

  La capa inferior integra implementaciones en Rust puro de `mzstd` (Zstandard) y LZ4.

  Los datos calientes usan compresión ultrarrápida para mantener la latencia; los datos tibios y fríos emplean `mzstd` de alta ratio y admiten diccionarios compartidos; para datos habituales como registros de base de datos, JSON, registros y texto, es posible ahorrar adicionalmente entre un 50 % y un 75 % de espacio.

- Omisión automática de datos incompresibles:

  Se identifican automáticamente formatos ya comprimidos como JPEG, PNG, WebP, MP4 y GZIP, así como datos cifrados de alta entropía; si la compresión no es posible, el dato se escribe tal cual en disco sin desperdiciar CPU; cuando el beneficio de compresión es mínimo, también se almacena el dato original automáticamente.

- Reducción de costos acumulada:

  La combinación de codificación de corrección de errores y compresión transparente, frente al esquema tradicional de tres réplicas sin compresión, reduce el uso de disco para texto y datos estructurados habituales a entre una cuarta y una octava parte del original.

#### Expansión en caliente en línea y retiro gradual

- Actualización en línea de un pool nuevo (por ejemplo, de `2+1` a `8+2`):

  El parámetro `K+M` de los pools de almacenamiento existentes queda fijado en disco; la expansión no requiere reformatear discos ni recalcular datos.

  Tras ampliar un clúster de tamaño reducido, basta con incorporar las nuevas máquinas en un pool nuevo con una proporción más amplia y eficiente en espacio (por ejemplo `8+2`); el sistema verifica previamente que todos los nodos nuevos estén en línea, que el número de discos coincida y que no haya conflictos de direcciones, y luego los pone en servicio de forma atómica, sin interrupción del servicio en todo el proceso.

  Cada nodo monitorea continuamente en segundo plano los cambios de topología del clúster; al agregar, eliminar o cambiar la dirección de un nodo, las conexiones se actualizan en caliente automáticamente, sin necesidad de reiniciar el servicio.

- Enrutamiento de nuevos datos por peso:

  Cada pool puede ajustar su peso de escritura de forma independiente. Tras poner un pool nuevo en línea, se incrementa su peso para que los datos nuevos fluyan automáticamente hacia el pool más eficiente en espacio, mientras que los datos antiguos permanecen en el pool original y continúan siendo legibles como siempre.

- Drenaje con límite de velocidad y retiro seguro de pools antiguos:

  Cuando sea necesario retirar un pool `2+1` antiguo o jubilar máquinas obsoletas, se establece el peso del pool en 0 para que entre en estado de drenaje.

  En segundo plano se traslada el dato antiguo al pool nuevo con límite de velocidad, con reanudación desde el punto de interrupción y verificación de contenido; el índice se conmuta y solo después se elimina el dato anterior; ante escrituras concurrentes se cede automáticamente, y una vez completado el trasvase el pool antiguo puede retirarse con seguridad o las máquinas reutilizarse.

#### Protocolo de consenso y enrutamiento consistente

- Consenso de testigos QuePaxa:

  Basado en [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) propio, gestiona la membresía del clúster, la pertenencia de fragmentos y la conmutación primario-secundario, sin depender de un clúster de metadatos independiente.

  En condiciones normales, un solo ida y vuelta de red confirma el commit; ante oscilaciones de red o fallos de nodo, la conmutación converge automáticamente para evitar el split brain.

- Enrutamiento consistente MementoHash:

  Basado en [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), distribuye los fragmentos de forma uniforme entre los nodos, sin necesidad de mantener un anillo pesado de nodos virtuales.

  Al agregar o retirar un nodo solo se migra la pequeña porción de datos afectada, evitando que la expansión provoque un traslado masivo de datos en todo el clúster.

#### Directorio local y escritura directa en disco crudo de Linux

Para desarrollo y despliegues ligeros, lectura y escritura directas en un directorio local, listas para usar de inmediato.

Los clústeres de producción en Linux pueden tomar directamente el control de discos sin particionar, omitiendo el sistema de archivos para reducir la sobrecarga adicional.

### Capa de base de datos relacional

Sobre la capa de almacenamiento de objetos, se construye una base de datos relacional distribuida con compatibilidad nativa con PostgreSQL, equilibrando la ligereza en un solo nodo con la capacidad de escalamiento horizontal.

#### Compatibilidad con PostgreSQL

- Compatibilidad nativa con el protocolo y el ecosistema:

  Compatibilidad directa con el protocolo de línea de PostgreSQL, permitiendo conexiones sin problemas mediante `psql` y los drivers existentes en cada lenguaje, sin necesidad de reescribir el código de negocio.

  Admite transacciones completas, optimización de consultas, alteraciones de tablas en línea y réplica lógica; además de funcionar como base de datos primaria independiente, puede suscribirse a flujos de réplica lógica existentes de PostgreSQL para copias de seguridad, desvío de solo lectura o migraciones progresivas.

- Plugins integrados listos para usar:

  Hemos reescrito en Rust los siguientes plugins de PostgreSQL ampliamente utilizados, integrándolos directamente en el motor, sin necesidad de instalar bibliotecas dinámicas externas; basta con ejecutar `CREATE EXTENSION` para habilitarlos:

  - [pgvector](https://github.com/pgvector/pgvector): almacenamiento vectorial y búsqueda por similitud, utilizado para memoria de agentes y búsqueda semántica.
  - [pg_cron](https://github.com/citusdata/pg_cron): tareas programadas integradas en la base de datos que ejecutan SQL de forma periódica mediante la sintaxis estándar de Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): coincidencia difusa de texto y búsqueda por similitud basadas en trigramas.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): funciones comunes de cifrado y descifrado como hash, encriptación y resúmenes criptográficos.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): generación de identificadores únicos universales (UUID) en varios formatos estándar.
  - [citext](https://www.postgresql.org/docs/current/citext.html): tipo de cadena de texto insensible a mayúsculas y minúsculas, comúnmente utilizado para correos electrónicos y nombres de usuario.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): eliminación de signos diacríticos en caracteres de múltiples idiomas, facilitando la búsqueda unificada.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): cálculo de la distancia de edición entre cadenas y similitud fonética.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): almacenamiento de conjuntos ligeros de pares clave-valor en una sola columna.

  Además, el motor ofrece soporte nativo para búsqueda de texto completo en chino y multilingüe, y proporciona simultáneamente una capa de compatibilidad nativa para extensiones en C, permitiendo cargar plugins externos de PostgreSQL según sea necesario.

#### Motor clave-valor construido sobre almacenamiento de objetos

- Motor distribuido orientado a almacenamiento de objetos (con referencia a [SlateDB](https://github.com/slatedb/slatedb)):

  Las bases de datos tradicionales escriben tablas e índices directamente como un conjunto de archivos locales, limitadas por la capacidad del nodo y el número de descriptores de archivo.

  AnyDB, tomando como referencia el enfoque de [SlateDB](https://github.com/slatedb/slatedb), construye un motor LSM distribuido directamente sobre la capa de almacenamiento de objetos: las escrituras primero se registran en un journal de escritura previa (WAL), y una vez que los datos se sincronizan en disco, se forman archivos de datos inmutables y ordenados junto con un manifiesto de versiones, todo almacenado en la capa de objetos.

  En comparación con bases de datos distribuidas tradicionales de tres réplicas (datos almacenados en tres copias, cada una realizando su propia compactación repetitiva), el almacenamiento directo en la capa de objetos hereda de forma nativa las ventajas de la codificación de paridad y la compresión transparente, reduciendo la ocupación de disco en más de la mitad y eliminando la escritura y el consumo de cómputa adicionales derivados de la compactación repetida entre réplicas.

  La compactación y recolección de basura de archivos de datos en segundo plano solo necesita ejecutarse una vez, y puede delegarse en un proceso independiente `anydb-compactd` desplegado en máquinas de bajo coste para completarse de forma asíncrona, sin competir por CPU ni ancho de banda de disco con las consultas en línea.

- Fusión del almacenamiento de objetos con el motor de base de datos, eliminando la sobrecarga de llamadas remotas:

  Las soluciones comunes del mercado de «base de datos + almacenamiento de objetos en la nube» requieren, en cada escritura de journal o recuperación de datos fríos, una llamada HTTPS a un servicio S3 externo, pasando por resolución de nombre de dominio, negociación de cifrado, autenticación por firma y reenvío por gateway, con un tiempo típico de 10 a 50 ms por solicitud; las colas largas frecuentemente alcanzan 50 a 150 ms o más, y las escrituras de alta frecuencia generan cargos significativos por llamadas a la API.

  AnyDB integra el almacenamiento de objetos y el motor de base de datos en un solo sistema, eliminando por completo la cadena de puertas de enlace S3 externas:

  En nodos de un solo servidor o con almacenamiento y cómputa co-localizados, el motor de base de datos invoca directamente la capa de objetos dentro del mismo proceso, con cero sobrecarga de serialización de red y lecturas/escrituras directas sobre NVMe local, con un tiempo de ida y vuelta del orden de 0,1 a 0,5 ms.

  En clústeres de varios nodos, incluso en lecturas/escrituras entre máquinas, los nodos se comunican mediante conexiones persistentes binarias QUIC ligeras y directas (por defecto, transferencia directa sin cifrado en la red interna con verificación CRC32C; autenticación mutua TLS habilitada bajo demanda para tráfico sobre Internet público), con un tiempo de ida y vuelta en LAN típicamente entre 0,5 y 2 ms.

  En estimación global, en comparación con arquitecturas que usan almacenamiento de objetos en la nube externo, AnyDB reduce la latencia entre 10 y 50 veces en las dos rutas críticas de escritura síncrona del journal de transacciones y recuperación de datos fríos (de decenas de milisegundos a sub-miliseundos o 1 a 2 ms), eliminando por completo las tarifas por solicitud al almacenamiento de objetos externo.

  En pruebas de referencia YCSB con 8 núcleos, la latencia mediana de consultas puntuales SQL de extremo a extremo es de aproximadamente 0,13 ms, la latencia mediana en cargas mixtas de lectura y escritura es de aproximadamente 0,86 ms, y la respuesta global se aproxima al nivel de una base de datos local.

#### Caché híbrida de dos niveles y lectura fría bajo demanda

- Caché híbrida de dos niveles en memoria y disco local (con referencia a [foyer](https://github.com/foyer-rs/foyer)):

  Para combinar el bajo coste y la capacidad ilimitada del almacenamiento de objetos con la baja latencia propia de una base de datos local, el motor implementa una caché híbrida de dos niveles sin bloqueo por núcleo, tomando como referencia [foyer](https://github.com/foyer-rs/foyer).

  El primer nivel utiliza una caché `S3-FIFO` en memoria; el segundo nivel, caché en NVMe local con particionamiento por zonas; y mediante un filtro de frecuencia solo permite que los bloques de datos de alto acceso se escriban en disco, evitando que barridos ocasionales de tablas grandes descarguen la caché caliente.

  Las solicitudes concurrentes de recuperación del mismo bloque de datos se fusionan y deduplican automáticamente, evitando que la invalidación de datos calientes provoque un colapso de caché.

- Lectura fría de grano fino bajo demanda:

  Cuando una consulta fría no encuentra el dato en caché, no es necesario descargar el archivo completo.

  Las consultas puntuales recuperan rangos precisos en bloques de datos de 16 KB por defecto (configurables entre 4 KB y 64 KB); al leer la cola de un archivo frío por primera vez, el índice y los filtros se recuperan en una sola transferencia de 64 KB.

  Las operaciones de escaneo por rango fusionan automáticamente los bloques adyacentes en lecturas contiguas de hasta 1 MB, equilibrando la latencia de arranque en frío y el rendimiento de lectura secuencial.

#### Garantías de computación sin estado y persistencia

- La capa de computación es completamente sin estado, permite escalar en cualquier momento y tolera caídas sin sobrecarga:

  La puerta de enlace SQL, encargada de las conexiones y la ejecución de consultas, es completamente sin estado: no almacena ningún dato persistente localmente y se pueden añadir o eliminar nodos en cualquier momento según el tráfico.

  Los nodos de computación clave-valor que gestionan las lecturas y escrituras de las particiones tampoco dependen del disco local para almacenar datos de autoridad: los búferes de escritura en memoria y las cachés de dos niveles son simplemente capas de aceleración que pueden descartarse en cualquier momento; los nodos acceden a las particiones únicamente mediante derechos de exclusión con arrendamiento.

  Si cualquier nodo de computación sufre un apagón inesperado, se interrumpe su proceso o se desconecta directamente, no es necesaria ninguna intervención manual ni copia del disco local.

  Cómo el arrendamiento del nodo anterior expira (15 segundos por defecto, configurable según las necesidades) o el nodo se detiene voluntariamente para transferir su carga, los demás nodos del clúster asumen automáticamente la partición: primero se incrementa de forma atómica el número de época en la capa de almacenamiento de objetos para establecer una barrera y se rechazan directamente las escrituras retardadas que el nodo antiguo pudiera haber dejado pendientes, evitando así la escisión del clúster; a continuación, se lee la lista más reciente desde el almacenamiento de objetos y se vuelven a aplicar los registros aún no volcados al disco, lo que permite restablecer el servicio rápidamente.

- Garantías de persistencia (cero pérdida de datos de transacciones confirmadas):

  Todas las confirmaciones de transacciones en la base de datos relacional, ya sean dentro de una sola partición o entre varias, deben seguir obligatoriamente la ruta de confirmación en grupo sincronizada: los registros de escritura previa de varias transacciones concurrentes se agrupan por lotes y solo se devuelve al cliente la confirmación de éxito una vez que se ha garantizado la escritura persistente en la capa de almacenamiento de objetos y se ha recibido la confirmación correspondiente.

  En un clúster multinodo, los registros se almacenan con redundancia en varios equipos a nivel subyacente; mientras el cliente reciba la confirmación de éxito de `COMMIT`, los datos ya confirmados no se perderán en absoluto (cero pérdida de datos), incluso si el nodo de computación se apaga al milisegundo siguiente; las transacciones no confirmadas se revierten automáticamente tras la recuperación del fallo.

  El motor clave-valor subyacente también conserva un modo opcional de volcado por lotes asíncrono, destinado a escenarios de caché que pueden tolerar la pérdida de datos durante ventanas muy breves y buscan el máximo rendimiento; las transacciones SQL estándar, por defecto, garantizan estrictamente el volcado sincrónico.

#### Implementación de transacciones distribuidas

- Sincronización sin centro y instantáneas multiversión:

  AnyDB no depende de un servidor de sincronización horaria centralizado independiente, lo que evita el cuello de botella de un único punto y los viajes de ida y vuelta adicionales necesarios para obtener marcas de tiempo entre nodos.

  Cada nodo utiliza un reloj lógico híbrido (HLC) para generar marcas de tiempo de versión globalmente crecientes de forma monótona; todos los datos se almacenan en múltiples versiones mediante la combinación de clave y marca de tiempo, de modo que las solicitudes de lectura acceden directamente a la instantánea correspondiente sin bloquear las escrituras ni viceversa.

- Búfer de escritura local y puntos de guardado ligeros:

  Las modificaciones realizadas durante la ejecución de una transacción se almacenan primero en un búfer local de superposición, sin afectar al almacenamiento subyacente hasta la confirmación.

  Los `SAVEPOINT` anidados y las reversiones parciales solo deshacen las claves modificadas por la subtransacción correspondiente; su coste es proporcional a la cantidad de cambios de dicha subtransacción, lo que resulta adecuado para lógicas de negocio complejas y gestión de excepciones.

- Ruta rápida sin coordinación para una sola partición:

  La gran mayoría de las transacciones que operan en una sola base de datos o partición no necesitan iniciar un complejo proceso de confirmación en dos fases.

  Si durante la confirmación todas las modificaciones pertenecen a la misma partición, el motor comprueba en serie los conflictos de escritura y las condiciones previas dentro de esa partición y las aplica de forma atómica mediante un único volcado sincronizado del registro; no se registran estados de transacción adicionales ni se generan costes de coordinación entre nodos.

- Confirmación en dos fases opcional para múltiples particiones:

  Cuando una transacción modifica simultáneamente varias particiones, se eleva automáticamente a una confirmación en dos fases que utiliza la clave primaria como único punto de confirmación atómica:

  Primera fase (preparación): se escriben simultáneamente en todas las particiones participantes bloqueos de intención persistentes —que registran la posición de la clave primaria y su tiempo de expiración— y registros pendientes, y se vuelcan de forma sincronizada; si alguna partición detecta un conflicto, interrumpe inmediatamente el proceso y elimina los bloqueos de intención.

  Segunda fase (confirmación atómica de la clave primaria): se escribe el estado confirmado y la marca de tiempo de confirmación en la partición que contiene la clave primaria, y se vuelca de forma sincronizada. Una vez completado este paso con éxito, la transacción distribuida se considera efectuada de forma atómica; incluso si el nodo coordinador falla en ese momento, las solicitudes posteriores que encuentren bloqueos de intención pendientes consultarán automáticamente el estado de la clave primaria para completar la confirmación o eliminar los bloqueos caducados.

  Tercera fase (efectividad en las particiones secundarias): se convierten simultáneamente los bloqueos de intención de las demás particiones participantes en versiones de datos definitivas y se eliminan los registros de bloqueo.

- Niveles de aislamiento completos y bloqueo pesimista de filas:

  Soporta de forma nativa los niveles estándar de PostgreSQL `READ COMMITTED` (por defecto, cada sentencia lee la instantánea más reciente de datos ya confirmados), `REPEATABLE READ` (aislamiento mediante instantáneas a nivel de transacción) y `SERIALIZABLE` distribuido (que comprueba el conjunto de lectura y la época de los predicados durante la confirmación para evitar sesgos en las escrituras).

  También admite el bloqueo pesimista de filas mediante `SELECT ... FOR UPDATE` y `FOR SHARE`; las actualizaciones de filas calientes con alta contención se encolan directamente para adquirir el bloqueo, evitando los giros en vacío de los reintentos optimistas.

#### Bases de datos y tablas ilimitadas

En PostgreSQL nativo, cada vez que se crea una base de datos o una tabla, se deben generar nuevos directorios y varios archivos físicos en el sistema de archivos, además de copiar los directorios del sistema, lo que ocupa varios megabytes de disco, una cantidad considerable de memoria residente y descriptores de archivo; crear decenas de miles de ellos acaba sobrecargando el nodo.

En AnyDB, cada organización, base de datos y tabla no es más que un prefijo numerado y ligero dentro de un espacio de claves unificado y ordenado; todos los datos de las filas, los índices y los directorios del sistema se almacenan mediante una codificación unificada de clave-valor.

La creación de bases de datos y tablas no genera archivos físicos ni asigna procesos independientes o pools de memoria fijos: crear una organización o base de datos vacía solo añade aproximadamente 1 KB de metadatos al disco; crear una tabla vacía solo añade unos cientos de bytes de metadatos de estructura.

Los metadatos y los bloques de datos se cargan bajo demanda durante la ejecución y se eliminan automáticamente cuando están inactivos. Incluso si en el clúster hay millones de bases de datos y tablas creadas por agentes inteligentes que permanecen inactivas durante largos períodos, el consumo de memoria es prácticamente nulo cuando no hay solicitudes; en cuanto llega una, la respuesta es inmediata y, ante un pico de actividad, el mismo mecanismo de particionamiento subyacente escala horizontalmente de forma automática.

#### Planificación a largo plazo

En el futuro se ampliará la misma base para admitir el soporte de los protocolos de Valkey, MariaDB y Oracle.

Esto no consiste simplemente en agrupar varias bases de datos en un único proceso, sino que se deriva del diseño desacoplado de la capa subyacente:

- Desacoplamiento entre protocolos y ejecución del almacenamiento:

  El almacenamiento de objetos, el motor clave-valor para transacciones distribuidas, los índices, la búsqueda de texto completo, así como los planes y ejecutores de consultas SQL genéricos, están todos desacoplados de los protocolos de red específicos de cada base de datos.

  Para integrar un nuevo protocolo de base de datos, solo es necesario implementar la adaptación correspondiente al protocolo de red y al dialecto sintáctico, reutilizando directamente el núcleo de almacenamiento y ejecución ya validado.

- Aislamiento multitenant y del espacio de claves unificado:

  La escucha de red, el aislamiento entre organizaciones, la verificación de permisos y la medición del uso en tiempo real se abstraen desde el diseño inicial según el tipo de motor; los distintos protocolos almacenan sus datos bajo prefijos de espacio de claves independientes, sin interferir entre sí.

  Cundo en el futuro se habiliten varios protocolos de base de datos, seguirá siendo necesario mantener un único clúster de almacenamiento y un único sistema de operaciones y mantenimiento, sin necesidad de desplegar y realizar copias de seguridad por separado para cada base de datos.

### Capa de tiempo de ejecución para funciones sin servidor

Integra el motor de código abierto de Cloudflare [workerd](https://github.com/cloudflare/workerd) como tiempo de ejecución para funciones sin servidor, lo que permite ejecutar directamente código JavaScript y WebAssembly y facilita que los agentes inteligentes y los desarrolladores desplieguen su lógica de negocio junto a los datos.

- Conexión directa a la base de datos, el almacenamiento de objetos y el correo desde el mismo proceso:

  Las funciones se ejecutan dentro del mismo ecosistema de servicios de AnyDB y, mediante vinculaciones integradas, pueden acceder directamente a la base de datos de su organización —en modo de solo lectura o lectura-escritura—, a los buckets de almacenamiento de objetos y a la capacidad de envío de correos.

  El código de negocio ya no necesita componer cadenas de conexión externas ni gestionar un gran número de claves de API de terceros, y además se elimina la latencia adicional asociada a las pasarelas de redes externas.

  También proporciona gestión de claves de cifrado, solicitudes `fetch` estándar y control de las políticas de red saliente.

- Publicación atómica y activación de eventos transaccionales:

  Los paquetes de código se publican y conmutan de forma atómica mediante una lista de versiones; durante el despliegue, se sincronizan automáticamente las configuraciones de las tareas programadas asociadas.

  Incluye un mecanismo integrado de activación de eventos basado en una bandeja de salida transaccional de la base de datos: al mismo tiempo que el negocio escribe en la base de datos, registra el evento a activar dentro de la misma transacción, garantizando una consistencia estricta entre la confirmación de los datos y la activación de la función; si el envío falla, se reintentan automáticamente con retroceso exponencial.

- Aislamiento multitenant y salvaguardas de recursos:

  Se ejecuta en un entorno de aislamiento V8, controla el número de instancias concurrentes por núcleo y limita la memoria por instancia (64 MB por defecto) y el tiempo máximo de ejecución por llamada (30 segundos por defecto) para evitar que scripts anómalos colapsen el nodo.

### Capa de tareas programadas

Capa de planificación unificada construida sobre una base distribuida de clave-valor. Un único motor gestiona tanto las tareas periódicas de la base de datos como la activación programada de funciones sin servidor, sin necesidad de desplegar un sistema de planificación externo por separado.

- Compatible con `pg_cron` y con la planificación entre servicios:

  Ofrece compatibilidad nativa con `pg_cron` 1.6 dentro de la base de datos. Permite gestionar tareas periódicas y programadas de una sola vez mediante SQL estándar, además de consultar el historial de ejecuciones.

  El mismo motor de planificación también puede activar directamente funciones sin servidor o flujos de eventos según un horario, lo que resulta adecuado para la limpieza periódica de datos, la generación programada de informes y la activación periódica de agentes inteligentes.

- Prevención distribuida de ejecuciones duplicadas y autorreparación ante fallos:

  El estado de la planificación se almacena de forma persistente en fragmentos distribuidos de clave-valor y se combina con barreras de época de fragmentación y arrendamientos de tareas (30 segundos por defecto) para asignar su ejecución.

  Cada tarea cuyo arrendamiento expire solo será reclamada una vez por el nodo principal válido en el mismo instante. Si el nodo de ejecución falla a mitad del proceso, los demás nodos la asumen automáticamente al expirar el arrendamiento, sin omitir ni ejecutar repetidamente la tarea.

- Activación basada en eventos y control de concurrencia:

  El bucle de planificación entra en suspensión y se reanuda con precisión según la fecha de vencimiento más próxima. Responde de inmediato cuando se añaden nuevas tareas o se produce un cambio de fragmentación, evitando el consumo de CPU derivado de sondeos frecuentes e infructuosos. Asimismo, limita el número máximo de concurrentes por máquina para impedir que las activaciones concentradas colapsen los servicios posteriores.

### Correo electrónico, certificados y resolución de dominios

Orientado a escenarios de «puesta en marcha de un sitio web completo con una sola línea», se activa bajo demanda para completar la infraestructura de red y comunicaciones habitual en el backend de un sitio web, compartiendo el mismo almacenamiento y el mismo sistema de permisos multitenante:

- Servicio de correo electrónico: permite activar bajo demanda la recepción y el envío de correos, además de integrarse con funciones sin servidor para su procesamiento.
- Solicitudes automatizadas de certificados: centraliza la validación, el almacenamiento y la emisión de certificados TLS para dominios, simplificando el mantenimiento de HTTPS en múltiples dominios.
- Resolución autoritativa de dominios: incorpora un servicio integrado de resolución autoritativa de dominios mediante UDP/TCP que, junto con la base de datos y el almacenamiento de objetos, permite alojar un sitio web de forma integral.

### Capa de gobernanza multitenante

Un mecanismo unificado de multitenancia se extiende a todos los protocolos, permitiendo que un gran número de organizaciones compartan de forma segura el mismo clúster.

- Aislamiento ligero:

  Aísla los espacios de datos y los permisos por organización y base de datos. Las organizaciones inactivas apenas consumen hilos residentes ni memoria.

- Límites de tiempo y cuotas:

  Admite límites de tiempo en cuatro niveles —organización, base de datos, rol y sesión— y aplica de forma unificada las cuotas de recursos a PostgreSQL y S3.

- Medición en tiempo real:

  Registra de forma continua el consumo de computación, lectura, escritura y almacenamiento por organización, lo que facilita la integración directa con la facturación y el reparto de costes.

### Cómo se integran las distintas capas

La división en capas no implica múltiples microservicios reenviando solicitudes entre sí. AnyDB integra todas las capacidades en un único conjunto mediante dos mecanismos.

- Conexión directa dentro del mismo proceso y conmutación transparente entre nodos:

  En un despliegue de una sola máquina, las distintas capas se llaman directamente dentro del mismo proceso, sin sobrecarga de serialización de red.

  Al distribuirlo en varias máquinas, el mismo conjunto de interfaces cambia automáticamente a llamadas de red QUIC entre nodos: en la red interna se desactiva por defecto el cifrado y se emplea CRC32C para reducir la sobrecarga, mientras que en conexiones públicas se activan el cifrado y la autenticación TLS mutuos, sin modificar la lógica de nivel superior.

- Recorte bajo demanda y orquestación de roles mediante un sistema de directorios:

  El servidor permite recortar los módulos en tiempo de compilación según las necesidades. En tiempo de ejecución, basta con colocar el archivo `.nt` correspondiente en el directorio de configuración para definir el rol de la máquina.

  Con la misma imagen se puede iniciar un nodo único con todas las capacidades o dividirlo en nodos de almacenamiento puro, nodos testigos de consenso, nodos de consolidación en segundo plano o puertas de enlace de protocolo sin estado.

## Ventajas de la arquitectura

### Microbases de alta densidad y consumo mínimo en inactividad

- Ruido de fondo extremadamente bajo por núcleo:

  La capa inferior se basa en un entorno de ejecución monohilo por núcleo desarrollado internamente [hio](https://atomgit.com/anydb/hio). La memoria residente por núcleo es inferior a 64 KB y la planificación intra-núcleo no emplea bloqueos.

  En una comparación realizada en 11 máquinas reales de distintas plataformas y 103 escenarios de referencia, superó en un 40 % de media a los entornos de ejecución asíncronos de Rust más habituales.

- Un gran número de conexiones inactivas apenas ocupa memoria:

  En pruebas sobre Linux, 20 000 conexiones TCP inactivas ocuparon solo 311,2 KiB de memoria heap, lo que equivale a 15 bytes por conexión (véase [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Las sesiones inactivas durante un periodo prolongado se deshidratan y entran automáticamente en suspensión, devolviendo la memoria física ociosa al sistema operativo.

- Las microbases inactivas no dejan procesos residentes:

  Las organizaciones y las bases de datos se aíslan de forma ligera dentro del mismo espacio de claves. No se asignan procesos independientes ni bloques de memoria fijos a las bases de datos inactivas, lo que permite que una sola máquina albergue un gran número de bases de datos en suspensión.

### Reducción significativa del coste de almacenamiento

- Códigos de borrado junto con compresión transparente:

  Los códigos de borrado ya reducen el espacio en disco entre un 50 % y más de un 58 % en comparación con las réplicas triples tradicionales. Al añadirles la compresión transparente por capas de `mzstd` y LZ4, el espacio real ocupado en disco por datos estructurados y de texto puede reducirse a entre una cuarta y una octava parte del de las réplicas triples tradicionales sin comprimir.

- Eliminación de las facturas de almacenamiento de objetos externo:

  Los datos se almacenan directamente en los discos propios, lo que elimina las tarifas por solicitud y por tráfico de salida del almacenamiento de objetos en la nube contratado externamente.

### Superación de los límites de una única base de datos y escalado horizontal fluido

- Inicio extremadamente ligero y escalado sin migración de bases de datos ante picos de carga:

  A diferencia de las soluciones basadas en una única base de datos, limitada a 10 GB y con escritura centralizada, AnyDB se fundamenta de forma nativa en un almacenamiento distribuido por fragmentos.

  Las microbases creadas sin complicaciones se expanden automáticamente entre fragmentos y nodos cuando el tráfico aumenta bruscamente, sin necesidad de detener el sistema para dividirlas ni de migrarlas entre motores distintos.

- Desacoplamiento entre la consolidación en segundo plano y las consultas en línea:

  Las operaciones intensivas en disco, como la consolidación y la recuperación de datos, pueden ejecutarse en máquinas independientes y de bajo coste, garantizando una latencia estable en las consultas bajo alta concurrencia.

### Una única base cubre toda la pila y reduce los costes operativos

- Adiós a la combinación de múltiples servicios externos:

  Una sola imagen alberga de forma unificada una base de datos —con búsqueda vectorial y de texto completo—, almacenamiento de objetos S3 y, activados bajo demanda, resolución de dominios, solicitudes automatizadas de certificados, correo electrónico, tareas programadas y un entorno de ejecución de funciones sin servidor.

  Ya no es necesario configurar repetidamente claves entre una docena de servicios en la nube. Para cada organización se pueden centralizar la autorización, los límites y la recuperación con un solo clic.

- Protección nativa y medición según el consumo:

  El control de tiempo en cuatro niveles, las cuotas de recursos y la medición del consumo en tiempo real abarcan todos los protocolos. Esto permite tanto bloquear las tareas que se salen de control como facturar directamente según el consumo real.

## Tutorial de desarrollo en una sola máquina

La imagen oficial está disponible en [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`). Ofrece arquitecturas Linux AMD64 y ARM64 y se construye sobre `distroless` sin privilegios.

La imagen incluye el servidor `anydbd`, el cliente `anydb` y una configuración predeterminada de nodo único. Al iniciarse, activa el almacenamiento de objetos, PostgreSQL, la puerta de enlace S3 y las interfaces de gestión y monitorización.

### Inicio con un solo comando

Descargue la imagen e inicie una instancia de nodo único con un volumen persistente. Sustituya la contraseña por la suya:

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

Los puertos locales expuestos por defecto son los siguientes:

- `127.0.0.1:5432`: punto de acceso al protocolo PostgreSQL. Tanto el nombre de usuario como el de la base de datos predeterminados son `anydb`.
- `127.0.0.1:9000`: punto de acceso al almacenamiento de objetos S3. La verificación de firmas SigV4 está activada por defecto.
- `127.0.0.1:9187`: punto de acceso a la gestión operativa. Ofrece los endpoints `/livez` para detección de actividad, `/healthz` para comprobación de estado y `/metrics` para métricas de monitorización.

Si desea montar directamente los datos en un directorio del host, se recomienda pasar el mismo `--user` que el usuario actual para evitar problemas de permisos de escritura en contenedores sin privilegios (cuyo UID predeterminado es `65532`):

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Comprobación del estado de salud del nodo

Confirme que el nodo está listo y consulte la salida de métricas:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

También puede ejecutar directamente la instrucción de diagnóstico integrada en la imagen para verificar el stack de protocolo de PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Conectar a la base de datos y verificar la persistencia

La imagen incluye el cliente `anydb`; incluso si el host no tiene `psql` instalado, puede crear tablas y ejecutar consultas directamente:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Si el equipo local tiene `psql` o un controlador de PostgreSQL de cualquier lenguaje, conecte de la forma estándar:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Reinicie el contenedor y confirme que los datos se han persistido en el almacenamiento de segmentos de objetos subyacente:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Probar la gestión multiorganización y la puerta de enlace S3

Use el cliente integrado para crear una organización y ver la lista de organizaciones:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Compruebe el puerto de la puerta de enlace S3 en el mismo nodo. El acceso anónimo a la ruta raíz devolverá `403 AccessDenied` según la norma S3, lo que indica que la cadena de autenticación está operativa:

```sh
curl -i http://127.0.0.1:9000/
```

Una vez emitida una clave de acceso para la organización, puede apuntar el endpoint de cualquier SDK o herramienta de línea de comandos compatible con S3 a `http://127.0.0.1:9000` para leer y escribir objetos en la misma instancia.

### Orquestar el entorno de desarrollo local con Compose

Para el desarrollo local a largo plazo se recomienda usar `compose.yaml` para gestionar contraseñas, volúmenes de datos y comprobaciones de estado:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Inicie el servicio y espere a que las comprobaciones de estado se superen:

```sh
docker compose up -d --wait
docker compose ps
```

Si necesita una orquestación de un solo paso con una consola web sin contraseña (pgAdmin 4, DbGate, etc.) o un entorno de referencia con PostgreSQL nativo, puede usar directamente el [repositorio de despliegue en contenedores](https://github.com/anydb-run/docker) (espejo para China: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Guía de despliegue en clúster

Para pasar de un nodo individual a un clúster, no es necesario cambiar la imagen ni incorporar componentes externos de coordinación.

Basta con preparar un directorio de configuración [NestedText](https://nestedtext.org/) en cada host y montarlo en `/etc/anydb` para levantar un clúster de alta disponibilidad de tres nodos, o bien dividirlo aún más en una arquitectura de separación entre almacenamiento y cómputo.

### Planificación de puertos y red

Además de los puertos externos (`5432`, `9000`, `9187`), la comunicación QUIC entre nodos ocupa tres puertos UDP consecutivos a partir de `peer_listen` (por defecto, de `9200` a `9202`).

Antes del despliegue, asegúrese de habilitar estos puertos UDP en el firewall de la red interna del clúster.

### Escenario 1: Clúster de alta disponibilidad simétrico de tres nodos

Supongamos tres hosts internos `10.0.0.1` (nodo 1), `10.0.0.2` (nodo 2) y `10.0.0.3` (nodo 3) que, en conjunto, forman un consenso de testigos con tres réplicas y un pool de objetos con código de borrado de paridad `2+1`, tolerando la caída de un solo nodo sin pérdida de datos ni interrupción del servicio.

Cree el directorio de configuración `./conf` en el nodo 1 e introduzca los siguientes cuatro archivos:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

En los nodos 2 y 3, use el mismo directorio; solo cambie `node_id` y `peer_listen` en `node.nt` a `2` / `10.0.0.2:9200` y `3` / `10.0.0.3:9200` respectivamente.

En cada uno de los tres hosts, monte los directorios locales de configuración y de datos, e inicie los contenedores en modo de red de host:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Una vez iniciados los tres nodos, verifique el estado de preparación y los miembros del consenso de testigos:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

En este punto, cualquier escritura de datos en el puerto `5432` o `9000` de cualquier nodo se persistirá automáticamente entre nodos mediante el enrutamiento por fragmentos y la capa de objetos; en el lado de la aplicación, basta con colocar un equilibrador de carga a nivel 4 estándar en el frente para ofrecer un punto de acceso unificado.

### Escenario 2: Clúster separado por rol (almacenamiento y cómputo)

Cualquiera que sea el aumento continuo del rendimiento, puede separar el almacenamiento con estado y la entrada de cómputo sin estado para desplegarlos de forma independiente y escalar cada capa por separado.

- Puerta de enlace de protocolo sin estado independiente (por ejemplo, nodo 4 `10.0.0.4`):

  En `node.nt`, desactive el almacenamiento local y el consenso, mantenga solo la lista de rutas que apunte al clúster backend y coloque únicamente `pg.nt` o `s3.nt` en el directorio de configuración.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Nodo de compactación asíncrona independiente:

  Configure `compact.nt` en una máquina de bajo costo y ejecute `anydbd --roles compact` o el proceso residente independiente `anydb-compactd`.

  Mueva la fusión LSM y la recolección de basura fuera de los nodos de consulta en línea.

- Refuerzo con TLS mutuo entre centros de datos:

  Cuando los nodos se comunican a través de la red pública, debe configurar la sección `tls` de `node.nt` con `peer_ca_cert`, `peer_cert` y `peer_key` completos, habilitando la autenticación y el cifrado QUIC mutuos entre nodos.

- Escritura directa sobre NVMe sin formato en Linux:

  Los nodos de almacenamiento en producción pueden declarar la ruta del dispositivo de bloque sin formato en `nvme_li` de `obj.nt`.

  Al inicializar por primera vez un disco sin formato, debe validar explícitamente la identidad del dispositivo mediante `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` para evitar una escritura accidental en el disco de sistema.

### Consulta rápida de opciones de configuración

Descripción de los campos habituales de `node.nt`:

- `node_id`: Número de nodo único dentro del clúster.
- `worker_core_cnt`: Número de núcleos de trabajo. El sistema asocia un bucle de eventos independiente a cada núcleo de trabajo y reserva núcleos adicionales de infraestructura para la recolección en segundo plano y el flujo de cambios.
- `pin_cpu_li`: Lista opcional de núcleos de CPU para fijación (por ejemplo, `1,2,3,4`), utilizada para el aislamiento entre núcleos en entornos de producción.
- `keyspace_prefix`: Prefijo lógico del espacio de claves compartido por todos los motores.
- `data_dir`: Ruta de persistencia local para los segmentos de objetos y los metadatos del directorio.
- `admin_listen`: Dirección de escucha para las comprobaciones de estado, las métricas de monitoreo y la interfaz de administración.
- `peer_listen`: Dirección de escucha del canal QUIC interno entre nodos.
- `consensus`: Identificador del clúster `cluster_id`, miembros del consenso `consensus_peer_li`, direcciones de semilla `seed_li`, lista de testigos `witness_li` y número de fragmentos inicial `shard_count`.
- `tls`: Configuración de seguridad de transporte entre cliente y nodo, que incluye `mode` (`disabled`, `allow`, `require`), `cert`, `key` y, para la autenticación mutua entre nodos, `peer_ca_cert`, `peer_cert` y `peer_key`.
- Archivos de rol opcionales: en el mismo directorio puede agregar o quitar `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` y `mail.nt` según sea necesario.

## Compilar desde el código fuente

Si desea recortar el tamaño del binario por rol o participar en el desarrollo del núcleo, inicie y compile en el directorio raíz del repositorio principal:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Ejemplo de compilación independiente por combinación de roles:

```sh
# Compilar solo la base de almacenamiento (objetos, clave-valor, consenso y compactación)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Compilar solo la puerta de enlace de PostgreSQL y S3
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Para la verificación del espacio de trabajo de repositorio único, la ejecución de pruebas por módulos y las instrucciones de construcción sin conexión, consulta [Construcción y pruebas con repositorio único](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repositorios relacionados y lecturas complementarias

- [Imágenes oficiales de Docker Hub](https://hub.docker.com/r/anydb/anydb): imágenes preconstruidas para las arquitecturas Linux AMD64 y ARM64.
- [Orquestación de contenedores y entorno de desarrollo con un solo clic](https://github.com/anydb-run/docker): orquestación de desarrollo en una sola máquina y con doble base de datos, entorno de referencia con PostgreSQL nativo y consola web.
- [Suite de pruebas de compatibilidad](https://atomgit.com/anydb/compat): validación de compatibilidad de extremo a extremo para controladores reales y aplicaciones de código abierto.
- [Espacio de trabajo de evaluación de rendimiento](https://atomgit.com/anydb/bench): pruebas de referencia con YCSB, TPC-H y cargas de trabajo mixtas de almacenamiento de objetos.
