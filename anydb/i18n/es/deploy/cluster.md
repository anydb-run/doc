# Clúster en línea

Pase de un nodo único a un clúster en línea, sin necesidad de cambiar la imagen ni introducir componentes de coordinación externos.

Solo hay que preparar un directorio de configuración [NestedText](https://nestedtext.org/) para cada host y colocarlo en `/etc/anydb` para desplegar un clúster de alta disponibilidad simétrico de tres nodos, o avanzar hacia una arquitectura de separación de almacenamiento y cómputo por roles.

El entorno de producción admite simultáneamente dos métodos de instalación: descargar el paquete binario de Linux desde GitHub Releases y gestionarlo con systemd, o ejecutar contenedores con la imagen de Docker oficial.

## Instalación del binario (recomendado para bare metal en producción)

El siguiente ejemplo descarga el paquete de la arquitectura correspondiente desde GitHub Releases y verifica el resumen SHA-256. Sustituya `VERSION` por la versión de publicación objetivo (p. ej. `v0.1.0`) y `ARCH` por `x86_64` o `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

El paquete se descomprime uniformemente en el subdirectorio `anydb/` para evitar ensuciar el directorio de trabajo actual. La estructura interna es la siguiente:

- `anydb/anydbd`: programa principal del servidor
- `anydb/anydb`: cliente de línea de comandos y herramientas de operaciones
- `anydb/conf/`: directorio de configuración predeterminado para nodo único (incluye `node.nt`, `obj.nt`, `pg.nt` y `s3.nt`)
- `anydb/anydb.service`: plantilla de unidad de servicio de systemd
- `anydb/LICENSE`: licencia de código abierto

Instale el binario, el directorio de configuración y la unidad de servicio de systemd en las rutas del sistema y cree el directorio de datos:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

En producción, configure `ANYDB_POSTGRESQL_PASSWORD` a través de `/etc/default/anydb` o un archivo de cobertura de systemd (`sudo systemctl edit anydb`) para evitar codificar la contraseña directamente en el archivo de la unidad; el token de administración del inquilino raíz `adb1` se obtiene tras el primer despliegue mediante `anydb init`.

Para el significado y los valores predeterminados de cada campo de los archivos de configuración, consulte la [Referencia de configuración](./config.md).

## Planificación de puertos y red

Además de los puertos externos (`5432`, `9000`, `9187`), la comunicación QUIC entre nodos ocupa tres puertos UDP consecutivos a partir de `peer_listen` (por defecto, `9200` a `9202`).

Antes del despliegue, habilite esta serie de puertos UDP en el firewall de la red interna del clúster.

`admin_listen` ofrece comprobaciones de estado, métricas de monitoreo e interfaces de administración. En producción, vincúlelo a una dirección de red interna o localhost para evitar su exposición directa a Internet.

## Escenario 1: clúster de alta disponibilidad simétrico de tres nodos

Supongamos que tres hosts de red interna son `10.0.0.1` (nodo 1), `10.0.0.2` (nodo 2) y `10.0.0.3` (nodo 3), que juntos forman un consenso de testigos con tres réplicas y un pool de objetos de código de reparación `2+1`, tolerando la caída de un nodo sin pérdida de datos ni interrupción del servicio.

En el nodo 1, cree el directorio de configuración `./conf` y escriba los siguientes cuatro archivos:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 10.0.0.1:9187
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

En los nodos 2 y 3, use el mismo directorio y modifique solo `node_id`, `admin_listen` y `peer_listen` en `node.nt` para el nodo 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) y el nodo 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`), respectivamente.

Inicie el servicio en los tres hosts de cualquiera de las siguientes maneras.

Opción A: arranque con systemd en bare metal

Copie la configuración a `/etc/anydb`, escriba la contraseña de la base de datos en `/etc/default/anydb` y luego inicie:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

También puede verificar el comando de arranque directamente en primer plano:

```sh
anydbd --conf-dir /etc/anydb
```

Opción B: arranque con contenedor de Docker

En cada uno de los tres hosts, monte los directorios locales de configuración y datos, e inicie el contenedor en modo de red del host:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Tras iniciar los tres nodos, verifique el estado de preparación de los nodos y el estado del consenso de testigos:

Primero obtenga las credenciales de administración mediante el token de uso único del inquilino raíz `adb1` en la respuesta del nodo, y luego ejecute las siguientes consultas de la interfaz de administración.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

En este punto, cualquier escritura de datos en el puerto `5432` o `9000` de cualquier nodo se persistirá automáticamente entre nodos mediante el enrutamiento por fragmentos y la capa de objetos; del lado de la aplicación, basta con conectar un equilibrador de carga de capa 4 estándar en la parte frontal para ofrecer un punto de entrada unificado.

## Escenario 2: clúster de separación de almacenamiento y cómputo por roles

Cuando el throughput de negocio siga creciendo, puede desplegar por separado el almacenamiento con estado y la entrada de cómputo sin estado, con escalado independiente por capa.

- Puerta de enlace de protocolo sin estado independiente (por ejemplo, nodo 4 `10.0.0.4`):

  En `node.nt`, desactive el almacenamiento local y el consenso, mantenga solo la lista de enrutamiento que apunte al clúster de backend y coloque únicamente `pg.nt` o `s3.nt` en el directorio de configuración.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 10.0.0.4:9187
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

  Configure `compact.nt` en una máquina de bajo costo y ejecute `anydbd --roles compact` o el demonio independiente `anydb-compactd`.

  Desplace la fusión LSM y la recuperación de basura de los nodos de consulta en línea.

- Refuerzo TLS bidireccional entre centros de datos:

  Cuando los nodos se comuniquen a través de Internet, configure obligatoriamente `peer_ca_cert`, `peer_cert` y `peer_key` completos en la sección `tls` de `node.nt` para habilitar la autenticación y el cifrado QUIC bidireccionales entre nodos.

- Escritura directa en NVMe sin montar en Linux:

  Los nodos de almacenamiento en producción pueden declarar la ruta del dispositivo de bloque sin montar en `nvme_li` de `obj.nt`.

  Para inicializar por primera vez un disco sin formato, debe aprobar explícitamente la identidad del dispositivo mediante `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` para evitar una escritura accidental en el disco del sistema.

## Próximos pasos

- [Inicialización y gestión de credenciales](./init.md): realice la inicialización unificada de todos los motores en los nodos del clúster a través de `admin_uds` y `anydb init`.
- [Provisión y permisos de PostgreSQL](../pg/provision.md): conexión a la base de datos, gestión de recursos multiorganización, uso de extensiones integradas y consulta de consumo.
- [Provisión y despliegue de almacenamiento de objetos](../storage/provision.md): obtenga claves de acceso y lea/escriba objetos mediante AWS CLI o SDK.
- [Expansión en línea y operaciones de almacenamiento de objetos](../storage/ops.md): preverificación, expansión en caliente, enrutamiento por peso y vaciado elegante.
- [Provisión y despliegue del runtime de funciones](../fn/provision.md): despliegue de funciones, gestión de secretos y configuración de triggers.
- [Referencia de configuración](./config.md): consulte la documentación completa de todos los archivos de configuración `.nt` y las variables de entorno.
- [Visión general de la arquitectura](../arch/overview.md): comprender el diseño por capas, la gobernanza multitenant y los métodos de integración entre capas (véase [Capa de almacenamiento de objetos](../arch/storage.md) y [Capa de base de datos relacional](../arch/db.md)).
