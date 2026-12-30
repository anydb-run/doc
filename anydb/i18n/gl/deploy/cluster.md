# Cluster en liña

Da máquina única ao cluster en liña, sen cambiar imaxes nin introducir compoñentes de coordinación externos.

Basta con preparar un directorio de configuración [NestedText](https://nestedtext.org/) para cada host e colocalo en `/etc/anydb`, e xa se pode despregar un cluster simétrico de alta dispoñibilidade de tres nós, ou ben dividir por papeis nunha arquitectura de separación entre almacenamento e cómputo.

En liña son compatibles dous métodos de instalación: descargar o paquete binario de Linux desde GitHub Releases e xestionalo con systemd, ou ben executar contedores directamente coa imaxe oficial de Docker.

## Instalación do binario (recomendado en liña sobre hardware nú)

O seguinte exemplo descarga desde GitHub Releases o arquivo comprimido da arquitectura correspondente e verifica o resumo SHA-256; substitue `VERSION` polo número de versión de publicación obxectivo (p. ex. `v0.1.0`) e `ARCH` por `x86_64` ou `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

O arquivo comprimido descomprímase sempre no subdirectorio `anydb/`, evitando contaminar o directorio de traballo actual; a estrutura interna é a seguinte:

- `anydb/anydbd`: programa principal do lado servidor
- `anydb/anydb`: cliente de liña de ordes e ferramentas de administración
- `anydb/conf/`: directorio de configuración predeterminado para máquina única (inclúe `node.nt`, `obj.nt`, `pg.nt` e `s3.nt`)
- `anydb/anydb.service`: plantilla de unidade de servizo de systemd
- `anydb/LICENSE`: licenza de código aberto

Instala o binario, o directorio de configuración e a unidade de servizo de systemd nas rutas do sistema, e crea o directorio de datos:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

En entornos de produción establece `ANYDB_POSTGRESQL_PASSWORD` mediante `/etc/default/anydb` ou un ficheiro de sobreecritura de systemd (`sudo systemctl edit anydb`), evitando codificar a contrasena no ficheiro da unidade; o token de xestión do inquilino raíz `adb1` obtense despois do primeiro despliegue a través de `anydb init`.

Para o significado e os valores predeterminados dos campos de cada ficheiro de configuración, consulta a [referencia de ficheiros de configuración](./config.md).

## Planificación de portos e rede

Ademais dos portos de saída (`5432`, `9000`, `9187`), a comunicación QUIC entre nós ocupa tres portos UDP consecutivos a partir de `peer_listen` (por defecto, do `9200` ao `9202`).

Antes do despliegue, permite este grupo de portos UDP no muro de contén da rede interna do cluster.

`admin_listen` ofrece comprobacións de saúde, métricas de monitorización e interfaces de xestión; en liña, vincúlao a un enderezo interno ou local para evitar a exposición directa na rede pública.

## Escenario 1: cluster simétrico de alta dispoñibilidade de tres nós

Supoñase tres hosts na rede interna cos enderezos `10.0.0.1` (nó 1), `10.0.0.2` (nó 2) e `10.0.0.3` (nó 3), que xunto forman un consenso de testemuños con tres réplicas e un grupo de obxectos con código de borrado `2+1`, tolerando a caída dun só nó sen perda de datos nin interrupción do servizo.

No nó 1, crea o directorio de configuración `./conf` e escribe os seguintes catro ficheiros:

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

Nos nós 2 e 3, usa o mesmo directorio, cambiando en `node.nt` os valores de `node_id`, `admin_listen` e `peer_listen` para o nó 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) e para o nó 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Arranca o servizo en cada un dos tres hosts mediante calquera dos seguintes métodos.

Método A: arranque en hardware nú con systemd

Copia a configuración a `/etc/anydb`, escribe a contrasena da base de datos en `/etc/default/anydb` e arranca:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Tamén se pode verificar o comando de arranque directamente en primeiro plano:

```sh
anydbd --conf-dir /etc/anydb
```

Método B: arranque en contedor de Docker

En cada un dos tres hosts, monta os directorios locais de configuración e datos e arranca o contedor en modo de rede do anfitrión:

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

Cando os tres nós estean en marcha, verifica o estado de listaxe dos nós e o estado do consenso de testemuños:

Antes, obtén as credenciais de xestión a partir do token de un só uso do inquilino raíz `adb1` presente na resposta do nó, e despois executa as seguintes consultas de interface de xestión.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Neste punto, os datos escritos en calquera porta `5432` ou `9000` de calquera nó persistense automaticamente entre nós a través do enrutado por fragmentos e a capa de obxectos; no lado de negocio, basta con engadir un equilibrador de carga de capa 4 habitual na parte frontal para ofrecer unha entrada única cara ao exterior.

## Escenario 2: cluster con separación de almacenamento e cómputo por papeis

Cando o débito de negocio segue a crecer, pode despregar de forma separada o almacenamento con estado e as entradas de cómputo sen estado, escalando cada capa de xeito independente.

- Porta de protocolo sen estado independente (por exemplo, nó 4 `10.0.0.4`):

  En `node.nt` desactiva o almacenamento local e o consenso, deixa só a lista de enrutado cara ao cluster de backend, e coloca exclusivamente `pg.nt` ou `s3.nt` no directorio de configuración.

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

- Nó de compactación asíncrona independente:

  Configura `compact.nt` nun equipo de baixo custo e executa `anydbd --roles compact` ou o proceso demonio independente `anydb-compactd`.

  Move a fusión LSM e a recollida de lixo fóra dos nós de consulta en liña.

- Reforzo con TLS bidireccional entre centros de datos:

  Cando os nós se comuniquen a través da rede pública, é obrigatorio configurar no segmento `tls` de `node.nt` os campos `peer_ca_cert`, `peer_cert` e `peer_key` completos, activando así a autenticación e o cifrado QUIC bidireccionais entre nós.

- Escrita directa en NVMe en bruto en Linux:

  Os nós de almacenamento en produción poden declarar a ruta dun dispositivo de bloques en bruto no campo `nvme_li` de `obj.nt`.

  Na primeira inicialización dun disco en bruto en branco, é preciso usar `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` para verificar explicitamente a identidade do dispositivo e evitar escribir por erro no disco do sistema.

## Seguintes pasos

- [Inicialización e xestión de credenciais](./init.md): executa a inicialización unificada de todo o motor en cada nó do cluster a través de `admin_uds` e `anydb init`.
- [Activación e permisos de PostgreSQL](../pg/provision.md): conexión á base de datos, xestión de recursos multiorganización, uso de extensións integradas e consulta de consumo.
- [Activación e despliegue de almacenamento de obxectos](../storage/provision.md): obtén as chaves de acceso e lê e escribe obxectos a través da CLI de AWS ou de SDKs.
- [Expansión en liña e operación de almacenamento de obxectos](../storage/ops.md): comprobacións previas, expansión en quente, derivación de tráfico por peso e baleirado en orde.
- [Activación e despliegue do tempo de execución de funcións](../fn/provision.md): desprega funcións, xestiona chaves e configura disparadores.
- [Referencia de ficheiros de configuración](./config.md): consulta a documentación completa de todos os ficheiros de configuración `.nt` e das variables de entorno.
- [Vista xeral da arquitectura](../arch/overview.md): coñecer o deseño en capas, a gobernanza multiinquilino e as formas de integración das distintas capas (consulte [Capa de almacenamento de obxectos](../arch/storage.md) e [Capa de base de datos relacional](../arch/db.md)).
