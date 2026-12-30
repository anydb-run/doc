# Runtime de funciones y servicios de extensión

Sobre la base de almacenamiento de objetos y base de datos relacional, AnyDB integra en el mismo proceso un runtime de funciones sin servidor, tareas programadas distribuidas y las infraestructuras de comunicación y nombres de dominio habituales en la parte trasera de un sitio web.

## Capa de runtime de funciones sin servidor

Integra el motor de código abierto de Cloudflare [workerd](https://github.com/cloudflare/workerd) como runtime de funciones sin servidor, permitiendo ejecutar directamente código JavaScript y WebAssembly, de modo que agentes y desarrolladores puedan desplegar la lógica de negocio justo al lado de los datos.

- Conexión directa en el mismo proceso a la base de datos, el almacenamiento de objetos y el correo:

  Las funciones se ejecutan dentro del mismo sistema de servicios de AnyDB y, mediante las integraciones incorporadas, pueden acceder directamente a la base de datos de la organización (solo lectura o lectura/escritura), a los cubos de almacenamiento de objetos y a la capacidad de envío de correo.

  El código de negocio ya no requiere ensamblar cadenas de conexión externas ni gestionar un montón de claves de API de terceros, y se elimina la latencia adicional al cruzar una pasarela de red externa.

  Se ofrece además gestión de claves de cifrado, peticiones estándar `fetch` y control de políticas de red de salida.

- Publicación atómica y disparo de eventos transaccionales:

  Los paquetes de código se publican y conmutan de forma atómica mediante manifiestos de versión; en el momento del despliegue se sincronizan automáticamente las configuraciones de tareas programadas asociadas.

  Incorpora un mecanismo de disparo de eventos basado en el buzón de salida transaccional de la base de datos: al escribir en la base de datos, el evento de disparo se registra dentro de la misma transacción, garantizando una consistencia estricta entre el commit de datos y la activación de la función; ante fallos de entrega, se reintenta automáticamente con retardo exponencial.

- Aislamiento multiinquilino y salvaguardas de recursos:

  Se ejecuta en un sandbox aislado de V8, con el número de instancias concurrentes controlado por núcleo y límites de memoria por instancia (64 MB por defecto) y tiempo de espera de ejecución (30 segundos por defecto), para evitar que un script anóm

## Capa de tareas programadas

Capa de programación unificada construida sobre la base de clave-valor distribuida, donde un solo motor cubre tanto las tareas periódicas de la base de datos como la activación programada de funciones serverless, sin necesidad de desplegar un sistema de programación externo por separado.

- Compatible con `pg_cron` y programación entre servicios:

  Compatibilidad nativa con `pg_cron` 1.6 dentro de la base de datos; las tareas periódicas y los programas de ejecución única se gestionan con SQL estándar y se puede consultar el historial de ejecuciones.

  El mismo motor de programación puede activar directamente funciones serverless o flujos de eventos según la planificación, ideal para la limpieza periódica de datos, la generación programada de informes agregados y la activación programada de agentes.

- Prevención distribuida de ejecuciones duplicadas y autorrecuperación ante fallos:

  El estado del scheduling se persiste en fragmentos de clave-valor distribuidos, combinado con barreras de época de fragmentación y arrendamientos de tarea (30 s por defecto) para reclamar la ejecución.

  Cada tarea vencida en un momento dado solo es reclamada una vez por el nodo primario legítimo; si el nodo de ejecución falla a mitad del proceso, otros nodos toman el relevo automáticamente tras la expiración del arrendamiento, de modo que no se omiten ejecuciones ni se producen duplicados.

- Activación por eventos y control de concurrencia:

  El bucle de programación se duerme y despierta con precisión según la hora de vencimiento más cercana, respondiendo de inmediato ante la escritura de nuevas tareas o la conmutación de fragmentos, evitando así el consumo de CPU por sondeos vacíos de alta frecuencia; al mismo tiempo se limita el número máximo de operaciones concurrentes por nodo para que una ráfaga de activaciones no colapse los servicios downstream.

## Correo electrónico, certificados y resolución de nombres de dominio

Pensado para el escenario de «publicar un sitio web completo con una sola frase», se activa bajo demanda para completar la infraestructura de red y comunicación habitual del backend de un sitio, compartiendo el mismo sistema de almacenamiento y permisos multitenant:

- Servicio de correo: activación bajo demanda de la recepción entrante y el envío saliente, con soporte para el procesamiento de correo en conjunto con funciones serverless.
- Solicitud automatizada de certificados: verificación centralizada, almacenamiento y distribución de certificados TLS de dominios, simplificando la operación HTTPS multi-dominio.
- Resolución de nombres de dominio autoritativa: servicio de resolución DNS autoritativa UDP/TCP integrado que, junto a la base de datos y el almacenamiento de objetos, permite completar el alojamiento del sitio en un solo lugar.

## Próximos pasos

- [Visión general de la arquitectura](./overview.md): repase la estructura por capas, la gobernanza multitenant y los mecanismos de integración entre capas.
- [Entorno de desarrollo](../deploy/dev.md): inicie rápidamente una experiencia de un solo nodo con Docker.
- [Referencia de archivos de configuración](../deploy/config.md): consulte la documentación de configuración de `worker.nt`, `cron.nt`, `mail.nt` y `dns.nt`.
- [Activación y despliegue del runtime de funciones](../fn/provision.md): publique funciones, configure expresiones programadas y gestione claves.
- [Resolución de nombres de dominio](../dns/provision.md): zonas autoritativas, registros y registros sintéticos dinámicos.
- [Automatización de certificados](../cert/provision.md): emisión y renovación automáticas con recarga en caliente sin reinicio.
- [Servicio de correo](../mail/provision.md): activación del servicio de correo, verificación de
