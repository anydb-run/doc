# Capa de almacenamiento de objetos

La capa de almacenamiento de objetos es la base de persistencia de todo el sistema. Su diseño de nodos entre pares permite alcanzar el consenso sin depender de servicios externos, almacena datos mediante código de eliminación y compresión transparente por niveles, y admite la ampliación en caliente en línea sin interrupción de servicio.

## Compatible con el protocolo S3

- Interfaces estándar listas para usar:

  Compatibilidad nativa con el protocolo S3, con autenticación por firma, carga por fragmentos, control de versiones, cifrado en el servidor, políticas de acceso, configuración de CORS y limpieza automática por ciclo de vida.

  Los clientes y herramientas S3 existentes en cualquier lenguaje pueden conectarse directamente sin modificaciones.

- Optimización unificada para objetos grandes y pequeños:

  Los objetos pequeños se agrupan automáticamente en paquetes antes de la escritura para evitar que una gran cantidad de archivos pequeños desborde el índice; los objetos grandes usan lectura y escritura por flujo sin cargar el archivo completo en memoria.

  Los buckets y la metadatos de los objetos reutilizan la capa de clave-valor distribuida; los bloques de datos reales se escriben directamente en la capa de almacenamiento de objetos.

## Almacenamiento con código de eliminación

- Configuración flexible según la escala del clúster:

  El código de eliminación divide un volumen de datos en `K` bloques de datos y calcula `M` bloques de verificación, para un total de `K+M` fragmentos distribuidos en distintos nodos o discos.

  Ya sean bloques de datos o de verificación los dañados, siempre que el número de fragmentos corruptos simultáneos no supere `M`, cualquier combinación de `K` fragmentos restantes permite reconstruir íntegramente los datos originales.

  Por ejemplo, `2+1` (3 fragmentos en total): si falla 1, los otros 2 bastan para la recuperación; `4+2` (6 fragmentos en total): incluso si fallan 2 simultáneamente, la recuperación es completa.

  En un nodo individual, la escritura es directa por defecto (`1+0`), sin redundancia adicional.

  A mayor número de nodos en el clúster, más bloques de datos sobre los que se distribuyen los bloques de verificación, lo que reduce el coste por unidad de almacenamiento efectivo.

  Un clúster pequeño de 3 nodos puede usar `2+1` con solo 1,5× el espacio, ahorrando un 50 % de discos frente a tres réplicas; con 6 o más discos se puede usar `4+2`, que tolera la falla simultánea de dos discos con el mismo factor 1,5×; en clústeres grandes con 10 o más discos, `8+2` o `16+4` requiere solo 1,25× el espacio, ahorrando más del 58 % de discos frente a tres réplicas.

- Omisión de discos lentos y lectura concurrente:

  El sistema monitoriza en tiempo real el estado de salud de cada disco y omite automáticamente los discos lentos o fallidos.

  Durante la lectura, se recuperan fragmentos de varios discos en paralelo; en cuanto se recogen `K` fragmentos, los datos completos se reensamblan de inmediato, sin que un solo disco lento degrade la respuesta global.

- Autoreparación en segundo plano y cesión automática de prioridad:

  En segundo plano se realizan revisiones periódicas para reparar fragmentos de datos corruptos o perdidos.

  Cuando se detecta un alto tráfico de lectura/escritura en producción, la tarea de autoreparación reduce automáticamente su velocidad para no competir por ancho de banda con la carga de trabajo.

## Compresión transparente por niveles

- Compresión por niveles de temperatura:

  En la capa inferior se integran `mzstd` (Zstandard) y LZ4, ambos implementados en Rust puro.

  Los datos cálidos usan compresión ultrarrápida para mantener la latencia; los datos templados y fríos emplean `mzstd` de alta relación de compresión con soporte de diccionario compartido. Para datos habituales como registros de base de datos, JSON, registros de actividad y texto, suele conseguirse un ahorro adicional del 50 % al 75 % del espacio.

- Omisión automática de datos incompresibles:

  Se identifican automáticamente formatos ya comprimidos como JPEG, PNG, WebP, MP4, GZIP y datos cifrados de alta entropía; si la compresión no ofrece beneficio, el dato se escribe tal cual sin desperdiciar CPU. Cuando el beneficio de compresión es mínimo, también se almacena el contenido original automáticamente.

- Reducción adicional de costos:

  La combinación de código de eliminación y compresión transparente reduce, frente a un esquema tradicional de tres réplicas sin compresión, el uso de disco para texto y datos estructurados habituales a un cuarto o un octavo del espacio original.

## Ampliación en caliente y retiro elegante

- Ampliación en línea de nuevos pools (p. ej., de `2+1` a `8+2`):

  La proporción `K+M` ya fijada en los pools existentes queda bloqueada en disco; la ampliación no requiere reescribir ni recalcular datos en los discos antiguos.

  Al escalar un clúster de tamaño reducido, basta con organizar las nuevas máquinas en un nuevo pool con una proporción más eficiente (p. ej., `8+2`). Tras una preverificación del sistema que confirme que todos los nuevos nodos están en línea, el número de discos coincide y no hay conflictos de direcciones, el pool se activa de forma atómica, todo sin interrupción de servicio.

  Cada nodo monitorea en segundo plano los cambios en la topología del clúster y actualiza las conexiones en caliente automáticamente al añadir, eliminar o reasignar direcciones de nodos, sin necesidad de reiniciar el servicio.

- Redirección de datos nuevos por peso:

  Cada pool puede ajustar su peso de escritura de forma independiente. Tras poner en línea un nuevo pool y elevar su peso, los datos nuevos fluyen automáticamente al pool más eficiente; los datos antiguos permanecen en su pool original y se leen con normalidad.

- Drenado con límite de velocidad y retiro seguro de pools antiguos:

  Cuando se necesita retirar un pool `2+1` antiguo o dar de baja equipos obsoletos, basta con establecer el peso del pool en 0 para que entre en estado de drenado.

  En segundo plano se migra la información antigua al nuevo pool con límite de velocidad, con soporte de reanudación desde el último punto de control y verificación de contenido; tras conmutar el índice se eliminan los datos antiguos. Ante escrituras concurrentes, la migración cede el paso automáticamente. Una vez vaciado, el pool antiguo puede retirarse con seguridad o los equipos antiguos recuperarse.

## Protocolo de consenso y enrutamiento coherente

- Consenso de testigos QuePaxa:

  Con base en [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io), desarrollado internamente, gestiona los miembros del clúster, la asignación de fragmentos y el conmutado primario/secundario, sin depender de un clúster de metadatos independiente.

  En condiciones normales, una sola ida y vuelta de red basta para confirmar el envío; ante oscilaciones de red o fallos de nodo, el sistema conmuta automáticamente hacia la convergencia para evitar el split cerebral (brain split).

- Enrutamiento coherente MementoHash:

  Con base en [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), los fragmentos se mapean de forma uniforme a los distintos nodos, sin necesidad de mantener un anillo de nodos virtuales voluminoso.

  Al añadir o retirar un nodo, solo se migra la pequeña porción de datos afectada, evitando que la ampliación provoque una migración masiva de datos en todo el clúster.

## Directorios locales y escritura directa a disco desnudo en Linux

Para desarrollo y despliegues ligeros, la lectura y escritura se realizan directamente sobre directorios locales, listos para usar de inmediato.

Los clústeres de producción en Linux pueden asumir el control directo de discos desnudos, eludiendo el sistema de archivos para reducir la sobrecarga adicional.

## Próximos pasos

- [Capa de base de datos relacional](./db.md): el motor de clave-valor distribuido construido sobre el almacenamiento de objetos, la caché de dos niveles y la implementación compatible con PostgreSQL.
- [Activación y despliegue del almacenamiento de objetos](../storage/provision.md): configuración de pools de almacenamiento y claves de acceso.
- [Lectura, escritura y conexión de clientes](../storage/usage.md): uso de AWS CLI y SDK para leer y escribir objetos.
- [Ampliación en línea y operaciones](../storage/ops.md): preverificación, montaje de nuevos pools, redirección por peso y drenado de pools antiguos.
- [Referencia de archivos de configuración](../deploy/config.md): descripción completa de las opciones de `obj.nt` y `s3.nt`.
