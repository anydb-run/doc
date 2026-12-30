# Visión general de la arquitectura

AnyDB integra la conectividad de protocolos, el runtime de funciones, la base de datos relacional y el almacenamiento de objetos con códigos de eliminación en una misma base de proceso, pudiéndose dividir en nodos de rol con escalado independiente según sea necesario.

```mermaid
flowchart TD
  subgraph app["Runtime de funciones y servicios de extensión"]
    direction LR
    WEB["DNS / certificados / correo<br>Activación bajo demanda"]
    WK["Runtime de funciones<br>workerd integrado"]
    CRON["Tareas programadas<br>pg_cron / disparadores"]
  end

  subgraph db["Capa de base de datos e interfaces"]
    direction LR
    PG["Protocolo PostgreSQL<br>pgvector / búsqueda de texto completo"]
    KV["Claves-valor distribuido y transacciones<br>LSM / caché híbrida de dos niveles"]
    S3["Pasarela de objetos S3<br>9000"]
  end

  subgraph obj["Capa de almacenamiento de objetos"]
    direction LR
    OBJ[("Almacenamiento de objetos con códigos de eliminación<br>Compresión por niveles / escalado en caliente en línea")]
    CON["Consenso QuePaxa<br>Enrutamiento MementoHash"]
  end

  subgraph base["Motor de bajo nivel"]
    direction LR
    HIO["Runtime asíncrono hio<br>io_uring / fijación a núcleo / hibernación de conexiones"]
    DISK["Medio de almacenamiento<br>Directorio local / NVMe sin particionar en Linux"]
  end

  WEB --> WK
  CRON -. despertar .-> WK
  WK ==>|Lectura y escritura SQL| PG
  WK ==>|Lectura y escritura de objetos| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Miembro topológico .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navegación de documentación por capas

- [Capa de almacenamiento de objetos](./storage.md): compatible con el protocolo S3, códigos de eliminación, compresión por niveles, escalado en caliente, enrutamiento por consenso y escritura directa en disco.
- [Capa de base de datos relacional](./db.md): compatible con PostgreSQL, motor de claves-valor orientado al almacenamiento de objetos, caché de dos niveles, cómputo sin estado y transacciones distribuidas.
- [Runtime de funciones y servicios de extensión](./runtime.md): runtime de funciones `workerd` integrado, tareas programadas distribuidas, correo, certificados y resolución de nombres de dominio.

## Cómo se integran las capas

La segmentación por capas no implica múltiples conjuntos de microservicios que se reenvían entre sí. AnyDB integra todas las capacidades en un solo todo mediante dos mecanismos.

- Conexión directa en el mismo proceso y conmutación transparente entre nodos:

  En un despliegue en un solo nodo, cada capa se invoca directamente dentro del mismo proceso, sin la sobrecarga de serialización de red.

  Al distribuirse en varios equipos, la misma interfaz conmuta automáticamente a llamadas de red QUIC entre nodos (en intranet, sin cifrado por defecto + verificación CRC32C para reducir la sobrecarga; en internet, autenticación con cifrado TLS bidireccional), manteniendo la lógica de capa superior inalterada.

- Recorte bajo demanda y orquestación de roles por directorios:

  El servidor admite el recorte de módulos en tiempo de compilación según necesidad; en tiempo de ejecución, basta con colocar el archivo `.nt` correspondiente en el directorio de configuración para determinar el rol del nodo local.

  La misma imagen puede arrancar un nodo único con todas las funciones o dividirse en un nodo de almacenamiento puro, un nodo testigo de consenso, un nodo de fusión en segundo plano o una pasarela de protocolo sin estado.

## Gobernanza multitenante

Un mecanismo multitenante unificado atraviesa todos los protocolos, permitiendo a un gran volumen de organizaciones compartir de forma segura el mismo clúster.

- Aislamiento ligero: el espacio de datos y los permisos se aíslan por organización y base de datos; las organizaciones inactivas no consumen prácticamente hilos residentes ni memoria.
- Tiempo de espera y cuotas: se admiten cuatro niveles de límites de tiempo de espera (organización, base de datos, rol y sesión), con una restricción unificada de las cuotas de recursos de PostgreSQL y S3.
- Medición en tiempo real: se recopilan de forma continua los consumos de cómputo, lectura/escritura y almacenamiento por organización, facilitando la integración directa con la facturación y la distribución de costes.

## Siguiente paso

- [Capa de almacenamiento de objetos](./storage.md): profundizar en el diseño de la base de persistencia.
- [Capa de base de datos relacional](./db.md): profundizar en los mecanismos de transacciones distribuidas y caché.
- [Runtime de funciones y servicios de extensión](./runtime.md): profundizar en el runtime de funciones y las tareas programadas.
- [Entorno de desarrollo](../deploy/dev.md): arrancar rápidamente una instancia de un solo nodo en local con Docker.
