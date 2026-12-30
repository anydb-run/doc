# Capa de base de datos relacional

Sobre la capa de almacenamiento de objetos, se construye una base de datos relacional distribuida compatible de forma nativa con PostgreSQL, que equilibra la ligereza en un solo nodo con la capacidad de escalado horizontal.

## Compatibilidad con PostgreSQL

- Compatibilidad nativa con el protocolo y el ecosistema:

  Compatible directamente con el protocolo de línea de PostgreSQL, permite conectarse sin problemas mediante `psql` y los controladores existentes de diversos lenguajes, sin necesidad de modificar el código de negocio.

  Admite transacciones completas, optimización de consultas, modificación en línea de tablas y replicación lógica; además de funcionar como base de datos maestra independiente, también puede suscribirse a flujos de replicación lógica de PostgreSQL existentes para realizar copias de seguridad, derivar tráfico de solo lectura o llevar a cabo migraciones suaves.

- Plugins integrados listos para usar:

  Hemos reescrito en Rust los siguientes plugins habituales de PostgreSQL y los hemos integrado directamente en el motor, sin necesidad de instalar bibliotecas dinámicas externas. Basta con ejecutar `CREATE EXTENSION` para activarlos:

  - [pgvector](https://github.com/pgvector/pgvector): almacenamiento de vectores y búsqueda por similitud, utilizado para la memoria de agentes inteligentes y la búsqueda semántica.
  - [pg_cron](https://github.com/citusdata/pg_cron): tareas programadas integradas en la base de datos que ejecutan SQL periódicamente mediante la sintaxis estándar de Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): coincidencia aproximada de texto y búsqueda por similitud basadas en trigramas.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): funciones habituales de cifrado y descifrado, como hash, cifrado y resúmenes criptográficos.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): genera identificadores únicos globales (UUID) en varios formatos estándar.
  - [citext](https://www.postgresql.org/docs/current/citext.html): tipo de cadena que ignora mayúsculas y minúsculas, habitualmente utilizado para direcciones de correo electrónico y nombres de usuario.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): elimina los acentos de caracteres multilingües para facilitar la búsqueda unificada.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): calcula la distancia de edición y la similitud fonética entre cadenas.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): almacena colecciones ligeras de pares clave-valor dentro de una única columna.

  Además, el motor admite de forma nativa la búsqueda de texto completo en chino y otros idiomas, y proporciona una capa de compatibilidad para extensiones nativas en C, lo que permite cargar plugins externos de PostgreSQL según sea necesario.

## Motor clave-valor construido sobre almacenamiento de objetos

- Motor distribuido orientado al almacenamiento de objetos (véase [SlateDB](https://github.com/slatedb/slatedb)):

  Las bases de datos tradicionales escriben tablas e índices directamente en un conjunto de archivos locales, lo que limita su capacidad por el tamaño de un solo nodo y el número de descriptores de archivo.

  Siguiendo el enfoque de [SlateDB](https://github.com/slatedb/slatedb), AnyDB construye directamente un motor LSM distribuido sobre la capa de almacenamiento de objetos: las escrituras se registran primero en un registro de escritura anticipada y, tras volcarse en disco, generan archivos de datos inmutables y ordenados junto con un manifiesto de versiones, todo lo cual se almacena en la capa de almacenamiento de objetos.

  En comparación con las bases de datos distribuidas tradicionales con tres réplicas —que almacenan tres copias de los datos y las fusionan repetidamente por separado—, al residir directamente en el almacenamiento de objetos se heredan de forma natural las ventajas del código de borrado de errores y la compresión transparente, lo que reduce el espacio en disco en más de la mitad y elimina el gasto adicional de escritura y recursos computacionales provocado por la fusión repetida de múltiples réplicas.

  La fusión de archivos de datos y la recuperación de espacio en segundo plano solo deben ejecutarse una vez; además, pueden delegarse al proceso independiente `anydb-compactd`, desplegado en máquinas económicas, para que se completen de forma asíncrona sin competir por la CPU ni el ancho de banda del disco de las consultas en línea.

- Integración del almacenamiento de objetos y el motor de base de datos para eliminar el coste de las llamadas remotas:

  En las soluciones habituales del mercado que combinan una base de datos con almacenamiento de objetos en la nube, cada escritura de un registro en disco o recuperación de datos fríos debe realizar una llamada HTTPS a un servicio S3 externo. Tras la resolución DNS, el handshake de cifrado, la autenticación mediante firma y el reenvío a través de la puerta de enlace, una sola solicitud suele tardar entre 10 y 50 milisegundos, con valores atípicos que alcanzan con frecuencia entre 50 y más de 150 milisegundos; las escrituras de alta frecuencia, además, generan costes considerables por llamadas a la API.

  AnyDB integra el almacenamiento de objetos y el motor de base de datos en un único sistema, eliminando por completo la ruta de la puerta de enlace externa de S3:

  En un nodo individual o en un nodo que combine almacenamiento y computación, el motor de la base de datos llama directamente a la capa de almacenamiento de objetos dentro del mismo proceso, sin coste de serialización de red y utilizando directamente las operaciones de lectura y escritura locales NVMe; una ida y vuelta completa se sitúa habitualmente entre 0,1 y 0,5 milisegundos.

  En un clúster de varios nodos, incluso cuando las lecturas y escrituras se realizan entre máquinas distintas, los nodos se comunican directamente mediante conexiones binarias persistentes y ligeras QUIC (en la red interna se permite por defecto la transmisión directa sin cifrado, con verificación CRC32C, y se activa opcionalmente el cifrado y la autenticación TLS bidireccionales cuando se accede por Internet); en una red de área local, el tiempo de ida y vuelta suele oscilar entre 0,5 y 2 milisegundos.

  Según las estimaciones generales, en comparación con una arquitectura que utiliza almacenamiento de objetos en la nube externo, AnyDB puede reducir entre 10 y 50 veces la latencia en las dos rutas principales —la sincronización y escritura en disco de los registros de transacciones y la recuperación de datos fríos para las consultas—, pasando de decenas de milisegundos a menos de un milisegundo o a entre 1 y 2 milisegundos; al mismo tiempo, elimina por completo los costes por solicitud del almacenamiento de objetos externo.

  En pruebas reales con YCSB en un sistema de 8 núcleos, la latencia mediana de las consultas puntuales SQL de extremo a extremo fue de aproximadamente 0,13 milisegundos, mientras que la latencia mediana bajo una carga mixta de lectura y escritura fue de cerca de 0,86 milisegundos; la respuesta general se aproxima al nivel de una base de datos local.

## Caché híbrido de dos niveles y lectura en frío bajo demanda

- Caché híbrido de dos niveles con memoria y disco local (véase [foyer](https://github.com/foyer-rs/foyer)):

  Para combinar el bajo coste y la capacidad prácticamente ilimitada del almacenamiento de objetos con la baja latencia propia de una base de datos local, el motor implementa, siguiendo el enfoque de [foyer](https://github.com/foyer-rs/foyer), un caché híbrido de dos niveles sin bloqueos por núcleo.

  El primer nivel utiliza un caché `S3-FIFO` en memoria, mientras que el segundo emplea un caché en un disco de área NVMe local. Un filtro de frecuencia permite almacenar en disco únicamente los bloques de datos de acceso recurrente, evitando que los escaneos ocasionales de tablas grandes vacíen el caché caliente.

  Las solicitudes concurrentes para recuperar el mismo bloque de datos se fusionan y eliminan automáticamente, lo que previene el colapso del caché provocado por la pérdida simultánea de datos populares.

- Lectura en frío granular y bajo demanda:

  Cuando una consulta en frío no encuentra los datos en el caché, no es necesario descargar el archivo de datos completo.

  Las consultas puntuales extraen con precisión el bloque de datos predeterminado de 16 KB (ajustable entre 4 KB y 64 KB); al leer por primera vez el final de un archivo frío, se recuperan de una sola vez el índice y los filtros en bloques de 64 KB.

  Los escaneos de rango, por su parte, fusionan automáticamente los bloques adyacentes en lecturas continuas de hasta 1 MB, equilibrando la latencia de arranque en frío con el rendimiento secuencial.

## Computación sin estado y garantías de persistencia

- La capa de cómputo es sin estado, lo que permite escalar y reducir recursos en cualquier momento, sin preocuparse por fallos:

  La puerta de enlace SQL, encargada de las conexiones y la ejecución de consultas, es completamente sin estado y no almacena ningún dato persistente localmente, por lo que se pueden añadir o eliminar nodos en cualquier momento según el tráfico.

  Los nodos de cómputo de clave-valor que gestionan la lectura y escritura de fragmentos tampoco dependen de discos locales para guardar datos de autoridad: los búferes de escritura en memoria y las cachés de dos niveles son solo capas de aceleración que pueden descartarse en cualquier momento; los nodos gestionan los fragmentos únicamente mediante servicios de exclusión con arrendamiento.

  Si cualquier nodo de cómputo se apaga inesperadamente, se finaliza o se desconecta directamente, no es necesario realizar ninguna intervención manual ni copiar datos del disco local.

  Cuando el arrendamiento del nodo antiguo expira (por defecto, a los 15 segundos, aunque se puede configurar según las necesidades) o este se apaga de forma controlada para transferir la responsabilidad, los demás nodos del clúster asumen automáticamente el fragmento: primero, incrementan atómicamente el número de época en la capa de almacenamiento de objetos para establecer una barrera y rechazar directamente las escrituras retardadas que el nodo antiguo pudiera haber dejado pendientes, evitando así la división del clúster; después, leen la lista más reciente del almacenamiento de objetos y vuelven a aplicar los registros no sincronizados con el disco, lo que permite restablecer rápidamente el servicio.

- Garantía de persistencia (cero pérdida de transacciones ya confirmadas):

  Todas las confirmaciones de transacciones de la base de datos relacional —ya sean dentro de un único fragmento o entre varios fragmentos— deben seguir obligatoriamente la ruta de confirmación en grupo sincronizada: los registros de escritura previa de varias transacciones concurrentes se agrupan y solo se devuelve al cliente una confirmación de éxito después de que se haya garantizado su escritura persistente en la capa de almacenamiento de objetos y se haya recibido la correspondiente confirmación.

  En un clúster de varios nodos, los registros se almacenan de forma redundante en varias máquinas a nivel subyacente; siempre que el cliente reciba una confirmación de éxito de `COMMIT`, los datos ya confirmados no se perderán en absoluto (cero pérdida de datos), incluso si el nodo de cómputo se apaga al milisegundo siguiente; las transacciones no confirmadas, por su parte, se revierten automáticamente tras la recuperación del fallo.

  El motor de clave-valor subyacente también ofrece un modo opcional de escritura en lote asíncrona, destinado a escenarios de caché que pueden tolerar la pérdida de datos durante ventanas de tiempo muy breves y buscan un rendimiento máximo; las transacciones SQL estándar, en cambio, garantizan por defecto una escritura síncrona estricta.

## Implementación de transacciones distribuidas

- Sincronización sin servidor central e instantáneas multiversión:

  AnyDB no depende de un servidor centralizado de sincronización temporal, lo que evita cuellos de botella en un único punto y los viajes de ida y vuelta adicionales necesarios para obtener la marca de tiempo entre nodos.

  Cada nodo utiliza un reloj lógico híbrido (HLC) para generar marcas de tiempo de versión globalmente crecientes y monótonas; todos los datos se almacenan en múltiples versiones mediante la concatenación de la clave y la marca de tiempo, y las solicitudes de lectura acceden directamente a la instantánea correspondiente, de modo que las lecturas y las escrituras no se bloquean mutuamente.

- Búfer de escritura local y puntos de guardado ligeros:

  Las modificaciones realizadas durante la ejecución de una transacción se almacenan primero en una capa de cobertura local y no contaminan el almacenamiento subyacente hasta su confirmación.

  Los `SAVEPOINT` anidados y las reversiones parciales solo deshacen las claves modificadas por la subtransacción correspondiente; el coste es proporcional a los cambios de dicha subtransacción, lo que resulta adecuado para lógicas de negocio complejas y el manejo de excepciones.

- Ruta rápida sin coordinación para fragmentos únicos:

  La gran mayoría de las transacciones que afectan a una única base de datos o a un único fragmento no necesitan iniciar el complejo proceso de confirmación en dos fases.

  Si todas las modificaciones de una transacción pertenecen al mismo fragmento, el motor verifica de forma secuencial los conflictos de escritura y las condiciones previas dentro de ese fragmento; mediante una única escritura síncrona en grupo en el registro, la transacción se hace efectiva de forma atómica, sin necesidad de registrar estados adicionales de transacción ni de asumir costes de coordinación entre nodos.

- Confirmación en dos fases opcional para múltiples fragmentos:

  Cuando una transacción modifica simultáneamente varios fragmentos, se actualiza automáticamente a una confirmación en dos fases que utiliza la clave primaria como único punto de confirmación atómica:

  Primera fase (preparación): se escriben simultáneamente en todos los fragmentos participantes bloqueos de intención persistentes (que registran la posición de la clave primaria y su tiempo de expiración) y registros pendientes, y se sincronizan con el disco; si algún fragmento detecta un conflicto, interrumpe inmediatamente el proceso y elimina los bloqueos de intención.

  Segunda fase (confirmación atómica de la clave primaria): se escribe el estado confirmado y la marca de tiempo de confirmación en el fragmento que contiene la clave primaria, y se sincroniza con el disco. Una vez que este paso se completa con éxito, toda la transacción distribuida se considera efectiva de forma atómica; incluso si el nodo de coordinación falla en ese momento, las solicitudes posteriores que encuentren bloqueos de intención pendientes consultarán automáticamente el estado de la clave primaria para completar la confirmación o eliminar los bloqueos caducados.

  Tercera fase (efectividad en los fragmentos secundarios): se convierten simultáneamente los bloqueos de intención de los demás fragmentos participantes en versiones de datos oficiales y se eliminan los registros de bloqueo.

- Niveles de aislamiento completos y bloqueo pesimista de filas:

  Ofrece soporte nativo para los estándares de PostgreSQL `READ COMMITTED` (por defecto, cada sentencia lee la instantánea más reciente de datos ya confirmados), `REPEATABLE READ` (aislamiento mediante instantáneas a nivel de transacción) y `SERIALIZABLE` distribuido (que verifica el conjunto de lectura y la época de los predicados durante la confirmación para evitar desviaciones en las escrituras).

  También admite el bloqueo pesimista de filas mediante `SELECT ... FOR UPDATE` y `FOR SHARE`; las actualizaciones de filas calientes con alta contención se encolan directamente para adquirir el bloqueo, evitando así el desgaste de reintentos optimistas.

## Bases de datos y tablas ilimitadas

En PostgreSQL nativo, cada vez que se crea una base de datos o una tabla, se deben crear nuevos directorios y varios archivos físicos en el sistema de archivos, además de copiar los directorios del sistema; esto ocupa varios megabytes de disco, una cantidad considerable de memoria residente y descriptores de archivos, y crear decenas de miles de ellos puede colapsar el nodo.

En AnyDB, cada organización, base de datos y tabla no es más que un prefijo numerado y ligero dentro de un espacio de claves unificado y ordenado; todos los datos de filas, índices y directorios del sistema se almacenan mediante una codificación unificada de clave-valor.

La creación de bases de datos y tablas no genera archivos físicos ni asigna procesos independientes ni pools de memoria fijos: crear una organización o una base de datos vacía solo añade aproximadamente 1 KB de metadatos al disco; crear una tabla vacía solo añade unos cientos de bytes de metadatos de estructura de tabla.

Los metadatos y los bloques de datos se cargan bajo demanda durante la ejecución y se eliminan automáticamente cuando están inactivos. Incluso si en el clúster hay millones de bases de datos y tablas creadas por agentes inteligentes y permanecen inactivas durante largos períodos, el consumo de memoria es prácticamente nulo cuando no hay solicitudes; en cuanto llega una, la respuesta es inmediata, y ante un pico de actividad, el mismo mecanismo de fragmentación subyacente escala horizontalmente de forma automática.

## Planificación futura

Posteriormente, se ampliará la misma base para admitir los protocolos de Valkey, MariaDB y Oracle.

Esto no consiste simplemente en agrupar varias bases de datos en un único proceso, sino que se fundamenta en un diseño subyacente desacoplado:

- Desacoplamiento entre protocolos y ejecución del almacenamiento:

  El almacenamiento de objetos, el sistema de clave-valor para transacciones distribuidas, los índices, la búsqueda de texto completo, así como los planes y ejecutores de consultas SQL genéricos, están todos desacoplados de los protocolos específicos de cada base de datos.

  Para incorporar un nuevo protocolo de base de datos, solo es necesario implementar la adaptación correspondiente al protocolo de red y al dialecto sintáctico, reutilizando directamente el núcleo de almacenamiento y ejecución ya validado.

- Aislamiento unificado multitenant y del espacio de claves:

  La escucha de red, el aislamiento entre organizaciones, la verificación de permisos y la medición del uso en tiempo real se abstraen desde el diseño inicial según el tipo de motor; los distintos protocolos almacenan sus datos bajo prefijos de espacio de claves independientes, sin interferir entre sí.

  Cuando en el futuro se habiliten varios protocolos de base de datos, seguirá siendo necesario mantener un único clúster de almacenamiento y un único sistema de operaciones y mantenimiento, sin necesidad de desplegar y realizar copias de seguridad por separado para cada base de datos.

## Siguiente paso

- [Entorno de ejecución de funciones y servicios de extensión](./runtime.md): conozca las funciones sin servidor dentro del mismo proceso, las tareas programadas y la infraestructura del backend web.
- [Provisionamiento y permisos de PostgreSQL](../pg/provision.md): cree organizaciones, bases de datos y roles, y habilite las extensiones integradas.
- [Conexión y uso diario](../pg/usage.md): utilice `psql`, controladores de lenguajes, búsqueda vectorial, tareas programadas y consultas de facturación.
- [Clúster en producción](../deploy/cluster.md): despliegue un clúster de alta disponibilidad de tres nodos o uno con separación de cómputo y almacenamiento.
