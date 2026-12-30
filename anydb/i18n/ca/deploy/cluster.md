# Cluster en producció

De passar d'una màquina única a un cluster en producció, sense canviar imatges ni introduir components de coordinació externs.

Només cal preparar un directori de configuració [NestedText](https://nestedtext.org/) per a cada host i col·locar-lo a `/etc/anydb` per desplegar un cluster simètric de alta disponibilitat de tres nodes, o bé dividir-lo per rols en una arquitectura de separació entre emmagatzematge i computació.

L'entorn de producció suporta simultàniament dos mètodes d'instal·lació: descarregar el paquet binari de Linux des de GitHub Releases i gestionar-lo amb systemd, o bé executar contenidors directament amb la imatge oficial de Docker.

## Instal·lació del binari (recomanat per a bare metal en producció)

El següent exemple descarrega el paquet comprimit de l'arquitectura corresponent des de GitHub Releases i verifica el resum SHA-256. Substitiuu `VERSION` pel número de versió de la publicació objectiu (p. ex. `v0.1.0`) i `ARCH` per `x86_64` o `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

El paquet comprimit s'extrau uniformement al subdirectori `anydb/` per evitar contaminar el directori de treball actual. L'estructura interna és la següent:

- `anydb/anydbd`: programa principal del servei
- `anydb/anydb`: client de línia d'ordres i eines d'operacions
- `anydb/conf/`: directori de configuració predeterminat per a màquina única (inclou `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: plantilla d'unitat de servei de systemd
- `anydb/LICENSE`: llicència de codi obert

Instal·leu el binari, el directori de configuració i l'unitat de servei de systemd als camins del sistema i creeu el directori de dades:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

A l'entorn de producció, configureu `ANYDB_POSTGRESQL_PASSWORD` mitjançant `/etc/default/anydb` o un fitxer d'adjudicació de systemd (`sudo systemctl edit anydb`) per evitar codificar la contrasenya directament a l'arxiu d'unitat; obteniu el token d'administració de l'inquilí arrel `adb1` mitjançant `anydb init` després del primer desplegament.

Per a la significació i els valors predeterminats de cada camp dels fitxers de configuració, consulteu [Referència de fitxers de configuració](./config.md).

## Planificació de ports i xarxa

A més dels ports externs (`5432`, `9000`, `9187`), la comunicació QUIC entre nodes ocuparà tres ports UDP consecutius a partir de `peer_listen` (per defecte, de `9200` a `9202`).

Abans del desplegament, obriu aquests ports UDP al firewall de la xarxa interna del cluster.

`admin_listen` ofereix comprovacions d'estat, mètriques de monitoratge i interfícies d'administració. A l'entorn de producció, lligueu-lo a una adreça de xarxa interna o local per evitar la seva exposició directa a Internet.

## Escenari 1: Cluster simètric de alta disponibilitat de tres nodes

Suposem que els tres hosts de la xarxa interna són `10.0.0.1` (node 1), `10.0.0.2` (node 2) i `10.0.0.3` (node 3), que junts formen un consens de testimonis de tres còpies i una pool d'objectes amb codi de corregició d'errors `2+1`, tolerant a la caiguda d'un node sense pèrdua de dades ni interrupció del servei.

Creeu el directori de configuració `./conf` al node 1 i escriviu-hi els quatre fitxers següents:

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

Als nodes 2 i 3, utilitzeu el mateix directori, modificant només el `node_id`, `admin_listen` i `peer_listen` a `node.nt` perquè siguin els del node 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) i els del node 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Inicieu el servei als tres hosts mitjançant qualsevol dels mètodes següents.

Mètode A: inici amb systemd en bare metal

Copieu la configuració a `/etc/anydb`, escriviu la contrasenya de la base de dades a `/etc/default/anydb` i inicieu:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

També podeu validar l'ordre d'inici directament en primer pla:

```sh
anydbd --conf-dir /etc/anydb
```

Mètode B: inici amb contenidors de Docker

Muntgeu als tres hosts els directoris locals de configuració i dades, i inicieu els contenidors en mode de xarxa de l'hostiu:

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

Un cop iniciats els tres nodes, verifiqueu l'estat de disponibilitat dels nodes i l'estat del consens de testimonis:

Obteniu primer les credencials d'administració des del token d'un sol ús de l'inquilí arrel `adb1` a la resposta del node, i després executeu les consultes de la interfície d'administració següents.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

En aquest punt, qualsevol escriptura de dades als ports `5432` o `9000` de qualsevol node es persistirà automàticament entre nodes mitjançant la ruta per fragments i la capada d'objectes; al costat de negocis, n'hi ha prou amb connectar un equilibrador de càrrega de capa 4 convencional al front per oferir un punt d'accés unificat extern.

## Escenari 2: Cluster separat per rols amb emmagatzematge i computació independents

Quan el rendiment de negoci continua creixent, es pot desplegar l'emmagatzematge amb estat i el punt d'entrada de computació sense estat per separat, amb escalat i retrocés independents per a cada capada.

- Passarel·la de protocol sense estat independent (per exemple, node 4 `10.0.0.4`):

  A `node.nt`, desactiveu l'emmagatzematge local i el consens, mantingueu només la llista de rutes cap al cluster de retro i col·loqueu al directori de configuració únicament `pg.nt` o `s3.nt`.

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

- Node de compactació asíncrona independent:

  Configureu `compact.nt` en un equip de cost reduït i executeu `anydbd --roles compact` o el demoní independent `anydb-compactd`.

  Moueu la fusió LSM i la recollida de residus fora dels nodes de consulta en línia.

- Reforç TLS bidireccional entre centres de dades:

  Quan els nodes comuniquen a través d'Internet, cal configurar la secció `tls` de `node.nt` amb `peer_ca_cert`, `peer_cert` i `peer_key` complets, per activar l'autenticació i el xifratge QUIC bidireccionals entre nodes.

- Escriptura directa NVMe en cru a Linux:

  Els nodes d'emmagatzematge de producció poden declarar el camí del dispositiu de blocs en cru a `nvme_li` dins d'`obj.nt`.

  A la primera inicialització d'un disc en cru buit, cal aprovar explícitament la identitat del dispositiu mitjançant `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` per evitar escriure accidentalment al disc del sistema.

## Passos següents

- [Inicialització i gestió de credencials](./init.md): completeu la inicialització unificada de tots els motors als nodes del cluster mitjançant `admin_uds` i `anydb init`.
- [Provisionament i permisos de PostgreSQL](../pg/provision.md): connecteu-vos a la base de dades, gestioneu recursos de múltiples organitzacions, utilitzeu les extensions integrades i consulteu l'ús.
- [Provisionament i desplegament de l'emmagatzematge d'objectes](../storage/provision.md): obteneu les claus d'accés i llegiu i escriviu objectes mitjançant AWS CLI o SDK.
- [Ampliació en línia i operació de l'emmagatzematge d'objectes](../storage/ops.md): precomprovacions, ampliació en calent, redirigiment per pes i buidatge gradual.
- [Provisionament i desplegament del runtime de funcions](../fn/provision.md): desplegueu funcions, gestioneu claus i configureu desencadernaments.
- [Referència de fitxers de configuració](./config.md): consulteu la documentació completa de tots els fitxers de configuració `.nt` i les variables d'entorn.
- [Resum de l'arquitectura](../arch/overview.md): entendre el disseny per a capes, la governança de multitenants i la integració de cada capa (vegeu [Capa d'emmagatzematge d'objectes](../arch/storage.md) i [Capa de base de dades relacional](../arch/db.md)).
