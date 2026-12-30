# Referencia de configuración de archivos

AnyDB utiliza configuración por directorio con [NestedText](https://nestedtext.org/) (`.nt`); todos los campos se validan en modo estricto al iniciar y cualquier error ortográfico o campo desconocido impide el arranque.

La prioridad de resolución del directorio de configuración es: línea de comandos `--conf-dir` > variable de entorno `ANYDB_CONF_DIR` > ruta predeterminada `/etc/anydb`.

El archivo `node.nt` en el directorio es obligatorio; los demás archivos `.nt` se colocan según necesidad para habilitar el rol correspondiente, también puede escribirse `enabled: false` explícitamente en el archivo para deshabilitarlo.

## Obligatorio: node.nt

`node.nt` define la identidad del nodo, direcciones de escucha, número de núcleos, seguridad de transporte, topología de consenso y parámetros compartidos de tiempo de ejecución.

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 127.0.0.1:9187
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

Campos comunes a nivel superior:

- `node_id`: identificador único del nodo dentro del clúster; `anydbd` requiere un entero no negativo, `anydb-compactd` también admite texto no vacío.
- `worker_core_cnt`: número de núcleos de trabajo.
- `pin_cpu_li`: opcional, lista de núcleos de CPU a fijar, separados por comas (p. ej. `"1,2,3,4"`).
- `data_dir`: directorio de persistencia local de datos y metadatos.
- `keyspace_prefix`: prefijo de aislamiento del espacio de claves lógico compartido por los distintos motores.
- `admin_listen`: dirección de escucha HTTP para administración y probes, expone `/livez`, `/healthz`, `/metrics` e interfaces de administración; en producción se recomienda vincular a una dirección de red interna o local.
- `admin_uds`: ruta del socket Unix local de administración (para comandos de inicialización y recuperación).
- `node_key`: ruta del archivo de clave de firma HMAC del nodo.
- `uds_dir`: directorio de sockets Unix del protocolo local.
- `peer_listen`: dirección principal de escucha QUIC entre nodos.
- `peer_listen_li`: opcional, lista de direcciones de escucha adicionales entre nodos (no puede estar vacía ni contener duplicados).
- `advertise_endpoint_li`: lista de puntos de conexión multiplanos que este nodo publica externamente (cada elemento admite `addr`, `net_class` opcional con valor `private` o `public`, `planes` opcional con valor `control` / `data` / `bulk` / `all`, `nic_group` opcional, `weight` opcional con valor predeterminado `100`); `endpoint_li` es un alias de versiones anteriores, ambos no pueden entrar en conflicto.
- `peer_endpoint_li`: cadena de direcciones de par de clúster separadas por comas.
- `shutdown_grace_ms`: ventana de espera para el drenaje durante un apagado elegante (milisegundos).
- `kv_enabled`: controla explícitamente si se habilita el rol KV cuando no se pasa `--roles`.
- `consensus_enabled`: controla explícitamente si se habilita el rol de consenso cuando no se pasa `--roles`.
- `kv_peer_li`: lista de direcciones de par KV para enrutamiento entre nodos.
- `obj_peer_li`: lista de direcciones de par de almacenamiento de objetos para enrutamiento entre nodos.

Campos de seguridad de transporte `tls` (heredables por cada módulo de protocolo y sobrescribibles según necesidad):

- `tls.mode`: nivel TLS, valores `disabled`, `allow` o `require`; el campo `tls_mode` a nivel superior es un alias, ambos no pueden entrar en conflicto.
- `tls.cert`: ruta del archivo de cadena de certificados PEM; el campo `tls_cert` a nivel superior es un alias.
- `tls.key`: ruta del archivo de clave privada PEM; el campo `tls_key` a nivel superior es un alias.
- `tls.peer_ca_cert`: ruta del archivo de CA para validar la cadena de certificados, utilizado para TLS bidireccional QUIC entre nodos.
- `tls.peer_cert`: ruta del archivo de cadena de certificados utilizado para la comunicación entre nodos.
- `tls.peer_key`: ruta del archivo de clave privada utilizado para la comunicación entre nodos.
- Los tres campos `peer_*` anteriores deben configurarse u omitirse todos a la vez; no es válido configurar solo una parte o dejarlos vacíos; cuando existan puntos de conexión anunciados alcanzables por la red pública y se active la validación, los tres son obligatorios.

Subsección de consenso y particionado `consensus`:

- `cluster_id`: identificador de clúster global único y no nulo.
- `seed_li`: lista de direcciones de nodos semilla utilizadas al iniciar o unirse al clúster.
- `witness_li`: lista de direcciones de nodos testigos (`node_id@ip:port` o `ip:port`).
- `consensus_peer_li`: lista de miembros del consenso (`node_id@ip:port`).
- `learner`: si se inicia como aprendiz no votante.
- `lease_ttl_ms`: duración de la licencia del nodo primario (milisegundos).
- `heartbeat_ms`: intervalo de latido de consenso (milisegundos).
- `election_timeout_ms`: tiempo de espera de la elección (milisegundos).
- `shard_count`: número de particiones durante la inicialización de arranque.
- `init_shard_li`: lista de números de partición que se asignan explícitamente al iniciar.

Otras subsecciones opcionales de tiempo de ejecución:

- `storage`: incluye `data_dir` y `peer_endpoint_li` separado por comas.
- `autoid`: ajuste de caché de identificadores autoincrementales, incluye `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: estrategia de persistencia de métricas y retención, incluye `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Almacenamiento de objetos: obj.nt

Define las rutas NVMe físicas locales, los pools de almacenamiento de código corrector iniciales y las direcciones de nodos de objetos remotos.

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
    weight: 100
    tier: standard
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

Descripción de campos:

- `enabled`: si se habilita el rol de almacenamiento de objetos; predeterminado en `true` cuando el archivo existe.
- `nvme_li`: lista de directorios NVMe físicos locales o dispositivos de bloques crudos; cada elemento incluye el campo obligatorio `path` y los opcionales `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` y `ec_m` deben escribirse en pareja o omitirse ambos; al omitirse heredan los parámetros geométricos del primer pool de almacenamiento).
- `pool_li`: lista de pools de almacenamiento iniciales; el nombre del pool no puede estar vacío ni repetirse, cada elemento incluye:
  - `name`: nombre del pool de almacenamiento.
  - `ec`: proporción de código corrector `K+M` (`K >= 1`, escritura directa en un solo nodo es `1+0`); por defecto se requiere `K + M <= 32`.
  - `allow_wide_ec`: si se permite código corrector de proporción amplia con más de 32 particiones (máximo `K + M <= 255`).
  - `stripe_byte`: Número de bytes por unidad de banda, debe ser mayor que `0`, valor predeterminado `65536`.
  - `weight`: Peso de programación de escritura, debe ser mayor que `0`, valor predeterminado `100`.
  - `tier`: Etiqueta de nivel de almacenamiento, no puede estar vacío, valor predeterminado `standard`.
- `obj_peer_li`: Lista de direcciones de nodos de almacenamiento de objetos remotos adicionales.

## Protocolo PostgreSQL: pg.nt

Habilita la escucha del protocolo de línea de PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Descripción de los campos:

- `enabled`: Indica si se habilita la puerta de enlace PostgreSQL; si el archivo existe, el valor predeterminado es `true`.
- `plain_listen`: Dirección de escucha TCP sin cifrar.
- `tls_listen`: Dirección de escucha TLS independiente; al configurarse, exige que el modo TLS efectivo sea `allow` o `require` y que se cuenten con `cert` y `key`.
- `uds_dir`: Directorio de sockets Unix que reemplaza el definido en `node.nt`.
- `tls`: Sección de sobreescritura TLS independiente; hereda la configuración predeterminada de `tls` de `node.nt`.
- `default_org_timeout`: Límite predeterminado de tiempo de espera de instrucción (milisegundos).

## Puerta de enlace de almacenamiento de objetos S3: s3.nt

Habilita la puerta de enlace HTTP de almacenamiento de objetos compatible con S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Descripción de los campos:

- `enabled`: Indica si se habilita la puerta de enlace S3; si el archivo existe, el valor predeterminado es `true`.
- `listen`: Dirección de escucha HTTP de S3 (sinónimo de `plain_listen`; al configurar ambos a la vez, no deben entrar en conflicto).
- `plain_listen`: Dirección de escucha sin cifrar explícita.
- `virtual_host_domain_li`: Lista de dominos para el modo de anfitrión virtual; la puerta de enlace integrada actual admite un máximo de 1 dominio no vacío.

Los siguientes campos se han incluido en la definición del modelo de configuración, pero la puerta de enlace S3 integrada actual aún no los admite; al iniciar, si se introducen valores no vacíos, serán rechazados: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (subelementos: `name`, `pool`, `ec`, `allow_wide_ec`).

## Compactación en segundo plano: compact.nt

Habilita el rol de fusión LSM en segundo plano sin estado y recuperación de archivos huérfanos.

```nt
enabled: true
work_dir: /var/lib/anydb/compact
poll_ms: 1000
heartbeat_ms: 2000
lease_timeout_ms: 10000
gc_grace_ms: 60000
max_job_cnt: 4
bottommost_level: 6
```

Descripción de los campos:

- `enabled`: Indica si se habilita el rol de compactación; si el archivo existe, el valor predeterminado es `true`.
- `work_dir`: Opcional. Directorio temporal local para el ordenamiento de subcompactación (no puede estar vacío si se especifica).
- `poll_ms`: Intervalo de sondeo de tareas (milisegundos), debe ser mayor que `0`, valor predeterminado `1000`.
- `heartbeat_ms`: Intervalo de latido de alquiler (milisegundos), debe ser mayor que `0`, valor predeterminado `2000`.
- `lease_timeout_ms`: Tiempo de expiración del alquiler (milisegundos), debe ser estrictamente mayor que `heartbeat_ms`, valor predeterminado `10000`.
- `gc_grace_ms`: Período de gracia para la recuperación segura de archivos SST caducados (milisegundos), debe ser mayor que `0`, valor predeterminado `60000`.
- `max_job_cnt`: Número máximo de tareas de compactación concurrentes por ciclo, debe ser mayor que `0`, valor predeterminado `4`.
- `bottommost_level`: Nivel LSM más bajo como objetivo de compactación, debe ser mayor que `0`, valor predeterminado `6`.

## Tiempo de ejecución de funciones sin servidor: worker.nt

Configura los límites de recursos para las instancias aisladas de funciones sin servidor.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Descripción de los campos:

- `enabled`: Indica si se habilita el tiempo de ejecución de funciones; si el archivo existe, el valor predeterminado es `true`.
- `max_workers`: Número máximo de instancias concurrentes por núcleo, debe ser mayor que `0`, valor predeterminado `8`.
- `mem_limit_mb`: Límite de memoria por instancia (MiB), debe ser mayor que `0`, valor predeterminado `64`.
- `timeout_ms`: Límite de tiempo de espera por ejecución (milisegundos), debe ser mayor que `0`, valor predeterminado `30000`.

## Tareas programadas: cron.nt

Configura los parámetros del ciclo de programación de tareas distribuidas.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Descripción de los campos:

- `enabled`: Indica si se habilita el programador de tareas; si el archivo existe, el valor predeterminado es `true`.
- `tick_ms`: Paso de verificación del ciclo de programación (milisegundos), debe ser mayor que `0`, valor predeterminado `1000`.
- `max_concurrent`: Número máximo de tareas concurrentes activadas por instancia, debe ser mayor que `0`, valor predeterminado `16`.

## Resolución de nombres de dominio autoritativa: dns.nt

Habilita el servicio de resolución de nombres de dominio autoritativo UDP/TCP integrado.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Descripción de los campos:

- `enabled`: Indica si se habilita el servicio de resolución de nombres de dominio; si el archivo existe, el valor predeterminado es `true`.
- `listen_addr`: Dirección IP de escucha.
- `listen_port`: Puerto de escucha.
- `max_udp_payload`: Número máximo de bytes de la carga útil de respuesta UDP.
- `rrl_per_sec`: Limitación de tasa de respuesta (por segundo).
- `cache_max_byte`: Límite de memoria de caché (bytes).
- `soa_mname`: Nombre del servidor de nombres principal de la SOA.
- `soa_rname`: Dominio del correo electrónico del administrador de la SOA.
- `soa_serial`: Número de serie de la SOA.
- `soa_refresh`: Intervalo de actualización de la SOA (segundos).
- `soa_retry`: Intervalo de reintento de la SOA (segundos).
- `soa_expire`: Tiempo de expiración de la SOA (segundos).
- `soa_minimum`: Tiempo de vida mínimo de la caché negativa de la SOA (segundos).
- `root_base`: Prefijo base del dominio raíz.

## Servicio de correo electrónico: mail.nt

Habilita las interfaces HTTP de recepción entrante, envío saliente y reenvío.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Descripción de los campos:

- `enabled`: Indica si se habilita el servicio de correo electrónico; si el archivo existe, el valor predeterminado es `true`.
- `hostname`: Nombre de host de correo publicado externamente.
- `port_li`: Puerto de escucha; admite una sola cadena o una lista de cadenas (sinónimo: `ports`); cada elemento debe ser un número de puerto válido.
- `max_msg_byte`: Número máximo de bytes por mensaje de correo.
- `auth_cache_ttl_ms`: Duración de validez de la caché de autenticación (milisegundos).
- `auth_cache_max_byte`: Límite de la caché de autenticación (bytes).
- `outbound_concurrency`: Número máximo de entregas concurrentes salientes.
- `tls_cert_path`: Ruta del certificado TLS del servicio de correo.
- `tls_key_path`: Ruta de la clave privada TLS del servicio de correo.
- `tls_enabled`: Indica si se habilita TLS (cadena booleana).
- `mem_budget_byte`: Límite de presupuesto de memoria (bytes).
- `max_received_hops`: Límite máximo de saltos `Received`.
- `strict_dmarc_temp_err`: Si los errores temporales de DMARC se tratan en modo estricto (cadena booleana).
- `fbl_local_parts`: Lista de direcciones locales del bucle de retroalimentación (admite una sola cadena o una lista de cadenas).
- `trusted_fbl_domains`: Lista de dominios de bucle de retroalimentación de confianza (admite una sola cadena o una lista de cadenas).
- `bucket_resource_id`: Identificador de recurso del cubo de almacenamiento asociado.
- `forward_http_listen`: Dirección de escucha del servicio de reenvío HTTP (debe ser una dirección de socket válida).
- `forward_http_trust_proxy`: Si el reenvío HTTP confía en las cabeceras de proxy inverso (cadena booleana).
- `public_base_url`: URL raíz de acceso externo (debe comenzar con `http://` o `https://`).

## Variables de entorno comunes

- `ANYDB_CONF_DIR`: Especifica la ruta del directorio de configuración; tiene efecto si no se pasa `--conf-dir` en la línea de comandos; si no está definida, se lee por defecto `/etc/anydb`.
- `ANYDB_POSTGRESQL_PASSWORD`: Establece la contraseña del superusuario predeterminado de PostgreSQL.
- La interfaz HTTP de administración ya no lee variables de entorno de token estático; utilice un token `adb1` emitido por `anydb init` o `anydb recover-root`, pasándolo mediante `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
