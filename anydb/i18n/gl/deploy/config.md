# Referencia do ficheiro de configuración

AnyDB emprega [NestedText](https://nestedtext.org/) (`.nt`) en formato de director

A prioridade de resolución do directorio de configuración é: liña de comandos `--conf-dir` > variable de contorno `ANYDB_CONF_DIR` > ruta predeterminada `/etc/anydb`.

O ficheiro `node.nt` dentro do directorio é obrigatorio; os demais ficheiros `.nt` pódense colocar segundo as necesidades para activar os roles correspondentes, e tamén se pode escribir explicitamente `enabled: false` no ficheiro para desactivalos.

## Obrigatorio: node.nt

`node.nt` define a identidade do nodo, o enderezo de escoita, o número de núcleos, a seguridade do transporte, a topoloxía de consenso e os parámetros compartidos de execución.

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

Campos comúns de nivel superior:

- `node_id`: identificador único do nodo dentro do cluster; `anydbd` require un enteiro non negativo, e `anydb-compactd` tamén admite texto non baleiro.
- `worker_core_cnt`: número de núcleos de traballo.
- `pin_cpu_li`: opcional, lista de vinculación de núcleos de CPU separada por comas (por exemplo, `"1,2,3,4"`).
- `data_dir`: directorio local de almacenamento de datos e metadatos.
- `keyspace_prefix`: prefixo de illamento do espazo de claves lóxico compartido polos motores.
- `admin_listen`: enderezo de escoita HTTP de administración e sondas, que ofrece `/livez`, `/healthz`, `/metrics` e interfaces de administración; en contornos de produción recoméndase vincular a un enderezo de rede interna ou local.
- `admin_uds`: ruta do socket Unix de administración local (usado polos comandos de inicialización e recuperación).
- `node_key`: ruta do ficheiro da chave de sinatura HMAC do nodo.
- `uds_dir`: directorio dos sockets Unix do protocolo local.
- `peer_listen`: enderezo de escoita principal QUIC entre nodos.
- `peer_listen_li`: opcional, lista de enderezos de escoita adicionais entre nodos (non pode estar baleira nin con duplicados).
- `advertise_endpoint_li`: lista de puntos de extremo multiplano que este nodo anuncia ao exterior (cada elemento admite `addr`, opcionalmente `net_class` con valor `private` ou `public`, opcionalmente `planes` con valor `control` / `data` / `bulk` / `all`, opcionalmente `nic_group`, e opcionalmente `weight` con valor predeterminado `100`); `endpoint_li` é un alias heredado e ambos non poden entrar en conflito.
- `peer_endpoint_li`: cadea de enderezos de pares do cluster separada por comas.
- `shutdown_grace_ms`: xanela de espera para o drenaxe nun apagado ordenado (milisegundos).
- `kv_enabled`: cando non se pasa `--roles`, controla explicitamente se se activa o rol KV.
- `consensus_enabled`: cando non se pasa `--roles`, controla explicitamente se se activa o rol de consenso.
- `kv_peer_li`: lista de enderezos de pares KV usada para o enrutamento entre nodos.
- `obj_peer_li`: lista de enderezos de pares de almacenamento de obxectos usada para o enrutamento entre nodos.

Campos de seguridade do transporte `tls` (poden ser herdados polos módulos de protocolo e sobrescritos segundo as necesidades):

- `tls.mode`: nivel de TLS, con valores `disabled`, `allow` ou `require`; `tls_mode` de nivel superior é un alias e ambos non poden entrar en conflito.
- `tls.cert`: ruta do ficheiro da cadea de certificados PEM; `tls_cert` de nivel superior é un alias.
- `tls.key`: ruta do ficheiro da chave privada PEM; `tls_key` de nivel superior é un alias.
- `tls.peer_ca_cert`: ruta do ficheiro da CA para validar a cadea de certificados, usada no TLS mutuo QUIC entre nodos.
- `tls.peer_cert`: ruta do ficheiro da cadea de certificados usada pola comunicación entre nodos deste nodo.
- `tls.peer_key`: ruta do ficheiro da chave privada usada pola comunicación entre nodos deste nodo.
- Os tres elementos `peer_*` anteriores deben configurarse todos á vez ou omitirse todos á vez; non se permite configurar só algúns campos nin deixalos baleiros; cando existen puntos de extremo anunciados accesibles desde a Internet pública e a validación está activada, os tres son obrigatorios.

Subsección de consenso e fragmentación `consensus`:

- `cluster_id`: identificador de cluster global único e distinto de cero.
- `seed_li`: lista de enderezos de nodos semente usada ao iniciar ou unirse ao cluster.
- `witness_li`: lista de enderezos de nodos testemuña (`node_id@ip:port` ou `ip:port`).
- `consensus_peer_li`: lista de membros do consenso (`node_id@ip:port`).
- `learner`: se se inicia como aprendiz sen voto.
- `lease_ttl_ms`: duración da concesión do nodo principal (milisegundos).
- `heartbeat_ms`: intervalo de latexo do consenso (milisegundos).
- `election_timeout_ms`: tempo de espera da elección (milisegundos).
- `shard_count`: número de fragmentos na inicialización de arranque.
- `init_shard_li`: lista de números de fragmentos aloxados explicitamente ao iniciar.

Outras subseccións opcionais de execución:

- `storage`: contén `data_dir` e `peer_endpoint_li` separado por comas.
- `autoid`: axuste da caché de números autoincrementais, que contén `max_entry`, `min_step`, `max_step`, `max_step_i32` e `ttl_ms`.
- `usage`: política de volcado a disco e retención da medición, que contén `flush_interval_ms`, `hourly_retention_day` e `daily_retention_month`.

## Almacenamento de obxectos: obj.nt

Define as rutas locais de NVMe físico, o conxunto inicial de almacenamento con codificación de borrado e os enderezos dos nodos remotos de obxectos.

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

Descrición dos campos:

- `enabled`: se se activa o rol de almacenamento de obxectos; cando o ficheiro existe, o valor predeterminado é `true`.
- `nvme_li`: lista de directorios NVMe físicos locais ou dispositivos de bloque en bruto; cada elemento contén `path` obrigatorio e, opcionalmente, `io_budget_cost`, `ec_k` e `ec_m` (`ec_k` e `ec_m` deben indicarse en parella ou omitirse á vez; se se omiten, herdan os parámetros xeométricos do primeiro conxunto de almacenamento).
- `pool_li`: lista inicial de conxuntos de almacenamento; o nome do conxunto non pode estar baleiro nin repetirse, e cada elemento contén:
  - `name`: nome do conxunto de almacenamento.
  - `ec`: proporción de codificación de borrado `K+M` (`K >= 1`; escritura directa nunha soa máquina como `1+0`); por defecto requírese `K + M <= 32`.
  - `allow_wide_ec`: se se permite a codificación de borrado de proporción ampla con máis de 32 fragmentos (máximo `K + M <= 255`).
  - `stripe_byte`: número de bytes por unidade de franxa, debe ser maior que `0`,
  - `weight`: peso de axuste de escritura, debe ser maior que `0`, valor predeterminado `100`.
  - `tier`: etiqueta de estratificación de almacenamento, non pode estar baleira, valor predeterminado `standard`.
- `obj_peer_li`: lista de enderezos de nodos adicionais de almacenamento de obxectos remoto.

## Protocolo PostgreSQL: pg.nt

Activar a escucha do protocolo de liña de PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Descrición dos campos:

- `enabled`: se se activa a pasarela PostgreSQL, cando o arquivo existe o valor predeterminado é `true`.
- `plain_listen`: enderezo de escucha TCP en texto plano.
- `tls_listen`: enderezo de escucha TLS independente; unha vez configurado, require que o modo TLS válido sexa `allow` ou `require` e que conte cunha `cert` e cunha `key`.
- `uds_dir`: directorio de socket Unix que anula o definido en `node.nt`.
- `tls`: sección de anulación TLS independente, herda a configuración predeterminada de `tls` de `node.nt`.
- `default_org_timeout`: límite predeterminado de tempo de espera para instrucións (en milisegundos).

## Pasarela de almacenamento de obxectos S3: s3.nt

Activar a pasarela HTTP de almacenamento de obxectos compatible con S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Descrición dos campos:

- `enabled`: se se activa a pasarela S3, cando o arquivo existe o valor predeterminado é `true`.
- `listen`: enderezo de escucha HTTP de S3 (alias de `plain_listen`; non deben entrar en conflito cando se configuran ambos).
- `plain_listen`: enderezo de escucha en texto plano explícito.
- `virtual_host_domain_li`: lista de dominios no modo de aloamento virtual; a pasarela embebida actual admite como moi 1 dominio non baleiro.

Os seguintes campos están definidos no modelo de configuración, pero a pasarela S3 embebida actual aínda non os soporta; se se introduce un valor non baleiro, será rexeitado no arranque: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (subelementos que inclúen `name`, `pool`, `ec`, `allow_wide_ec`).

## Compaxamento en segundo plano: compact.nt

Activar o papel de fusión LSM en segundo plano sen estado e recollida de ficheiros illados.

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

Descrición dos campos:

- `enabled`: se se activa o papel de compaxamento, cando o arquivo existe o valor predeterminado é `true`.
- `work_dir`: opcional, directorio temporal local para a ordenación de compaxamento sub (non pode estar baleiro se se rechea).
- `poll_ms`: intervalo de consulta de tarefas (en milisegundos), debe ser maior que `0`, valor predeterminado `1000`.
- `heartbeat_ms`: intervalo de latido do arrendamento (en milisegundos), debe ser maior que `0`, valor predeterminado `2000`.
- `lease_timeout_ms`: tempo de caducidade do arrendamento (en milisegundos), debe ser estritamente maior que `heartbeat_ms`, valor predeterminado `10000`.
- `gc_grace_ms`: período de gracia para a recollida segura de SST expiradas (en milisegundos), debe ser maior que `0`, valor predeterminado `60000`.
- `max_job_cnt`: número máximo de tarefas de compaxamento en paralelo por roda, debe ser maior que `0`, valor predeterminado `4`.
- `bottommost_level`: nivel LSM máis baixo obxectivo do compaxamento, debe ser maior que `0`, valor predeterminado `6`.

## Temporal de execución de funcións sen servidor: worker.nt

Configurar as restricións de recursos para instancias illadas de funcións sen servidor.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Descrición dos campos:

- `enabled`: se se activa o temporal de execución de funcións, cando o arquivo existe o valor predeterminado é `true`.
- `max_workers`: número máximo de instancias en paralelo por núcleo, debe ser maior que `0`, valor predeterminado `8`.
- `mem_limit_mb`: límite de memoria por instancia (en MiB), debe ser maior que `0`, valor predeterminado `64`.
- `timeout_ms`: límite de tempo de espera por execución (en milisegundos), debe ser maior que `0`, valor predeterminado `30000`.

## Tareas programadas: cron.nt

Configurar os parámetros do bucle de axuste de tarefas programadas distribuídas.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Descrición dos campos:

- `enabled`: se se activa o axustador programado, cando o arquivo existe o valor predeterminado é `true`.
- `tick_ms`: paso de verificación do bucle de axuste (en milisegundos), debe ser maior que `0`, valor predeterminado `1000`.
- `max_concurrent`: número máximo de tarefas dispoñadas en paralelo por instancia, debe ser maior que `0`, valor predeterminado `16`.

## Resolución autoritativa de nomes de dominio: dns.nt

Activar o servizo de resolución autoritativa de nomes de dominio UDP/TCP integrado.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Descrición dos campos:

- `enabled`: se se activa o servizo de resolución de nomes de dominio, cando o arquivo existe o valor predeterminado é `true`.
- `listen_addr`: enderezo IP de escucha.
- `listen_port`: porto de escucha.
- `max_udp_payload`: número máximo de bytes da carga útil de resposta UDP.
- `rrl_per_sec`: límite de taxa de resposta (por segundo).
- `cache_max_byte`: límite de memoria da caché (en bytes).
- `soa_mname`: nome do servidor de nomes principal de SOA.
- `soa_rname`: dominio do correo do administrador de SOA.
- `soa_serial`: número de serie de SOA.
- `soa_refresh`: intervalo de actualización de SOA (en segundos).
- `soa_retry`: intervalo de reintento de SOA (en segundos).
- `soa_expire`: tempo de caducidade de SOA (en segundos).
- `soa_minimum`: tempo de vida mínimo da caché negativa de SOA (en segundos).
- `root_base`: prefijo de referencia do dominio raíz.

## Servizo de correo: mail.nt

Activar a recepción de correo entrante, o envío de correo saliente e a interfaz HTTP de reenvío.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Descrición dos campos:

- `enabled`: se se activa o servizo de correo, cando o arquivo existe o valor predeterminado é `true`.
- `hostname`: nome do host de correo anunciado cara ao exterior.
- `port_li`: portos de escucha, admite unha soa cadea de texto ou unha lista de cadeas (alias de `ports`), cada elemento debe ser un número de porto válido.
- `max_msg_byte`: número máximo de bytes dun único mensaje de correo.
- `auth_cache_ttl_ms`: tempo de validez da caché de autenticación (en milisegundos).
- `auth_cache_max_byte`: límite da caché de autenticación (en bytes).
- `outbound_concurrency`: número máximo de entregas saíntes en paralelo.
- `tls_cert_path`: ruta do certificado TLS do servizo de correo.
- `tls_key_path`: ruta da clave privada TLS do servizo de correo.
- `tls_enabled`: se se activa TLS (cadea booleana).
- `mem_budget_byte`: límite do orzamento de memoria (en bytes).
- `max_received_hops`: límite máximo de saltos de `Received`.
- `strict_dmarc_temp_err`: Indica se os erros temporais de DMARC se tratan en modo estrito (cadea booleana).
- `fbl_local_parts`: Lista de enderezos locais do bucle de retroalimentación (admítese unha cadea individual ou unha lista de cadeas).
- `trusted_fbl_domains`: Lista de dominios de bucle de retroalimentación de confianza (admítese unha cadea individual ou unha lista de cadeas).
- `bucket_resource_id`: Número de recurso asociado ao cubo de almacenamento.
- `forward_http_listen`: Enderezo de escoita do servizo de reenvío HTTP (debe ser un enderezo de socket válido).
- `forward_http_trust_proxy`: Indica se o reenvío HTTP confía nas cabeceiras do proxie inverso (cadea booleana).
- `public_base_url`: URL raíz de acceso externo (debe comezar por `http://` ou `https://`).

## Variábeis de entorno comúns

- `ANYDB_CONF_DIR`: Especifica a ruta do directorio de configuración; aplícase cando non se pasa `--conf-dir` pola liña de comandos, e lésase de `/etc/anydb` por defecto cando non está definida.
- `ANYDB_POSTGRESQL_PASSWORD`: Establece a contrasina do superusuario pred
- A interface HTTP de xestión xa non le a variable de entorno do token estático; usa o token `adb1` emitido por `anydb init` ou `anydb recover-root` e pásao mediante `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
