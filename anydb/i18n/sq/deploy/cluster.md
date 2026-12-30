# Klusteri online

Nga një makinë e vetme drejt klusterit online, pa ndërruar imazhe ose pa futur komponente koordimari të jashtëm.

Mjafton të përgatitni një direktorë konfigurimi [NestedText](https://nestedtext.org/) për çdo host dhe ta vendosni në `/etc/anydb`, dhe do të vendosni një kluster simetrik me disponueshmëri të lartë me tre nyje, ose ta ndani më tej sipas rolit në arkitekturë me ndarje ruajtje-llogaritje.

Mjedesi online mbështet njëkohësisht dy mënyra instalimi: shkarkimi i paketës binare Linux nga GitHub Releases dhe dorëzimi te systemd, ose përdorimi i drejtpërdrejtë i imazhit zyrtar Docker për të ekzekutuar kontineret.

## Instalimi i binarëve (rekomandohet për bare metal online)

Shembulli më poshtë shkarkon arkivën për arkitekturën përkatëse nga GitHub Releases dhe e verifikon përvetësuesin SHA-256. Zëvendësoni `VERSION` me numrin e versionit të publikimit të synuar (p.sh. `v0.1.0`) dhe `ARCH` me `x86_64` ose `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Arkiva çahet në mënyrë të përgjithshme në nënndirektorin `anydb/`, duke shmangur ndotjen e direktorit aktual të punës. Struktura e brendshme është si më poshtë:

- `anydb/anydbd`：programi kryesor në anën e serverit
- `anydb/anydb`: klienti me komanda në terminal dhe mjetet e operacionit dhe mirëmbajtjes
- `anydb/conf/`: direktori i parazgjedhshëm i konfigurimit për një host (përmban `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: modeli i njësisë së shërbimit për systemd
- `anydb/LICENSE`: licensa me kod të hapur

Instaloni binarët, direktorin e konfigurimit dhe njësinë e shërbimit të systemd në shtegat e sistemit dhe krijoni direktorin e të dhënave:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Në mjedisin e prodhimit, vendosni `ANYDB_POSTGRESQL_PASSWORD` përmes `/etc/default/anydb` ose skedarit mbivendosës të systemd (`sudo systemctl edit anydb`), duke shmangur kodimin e fjalëkalimit me të forkuar në skedarin e njësisë; tokenin e administrimit të tenant kryesor `adb1` merrni pas vendosjes së parë përmes `anydb init`.

Kuptimi dhe vlerat e parazgjedhura të fushave të skedarëve të konfigurimit shihni në [Referencat e skedarëve të konfigurimit](./config.md).

## Planifikimi i portave dhe rrjetit

Përveç portave të jashta (`5432`, `9000`, `9187`), komunikimi QUIC midis nyjeve zë tre porta UDP në vazhdim që fillojnë nga `peer_listen` (parazgjedhur `9200` deri në `9202`).

Para vendosjes, hapni këto porta UDP në murin zjarrit të rrjetit të brendshëm të klusterit.

`admin_listen` ofron kontrollin e shëndetit, treguesit e monitorimit dhe ndërfaqet e administrimit; në mjedisin online lidhni atë me një adresë të brendshme ose lokale, duke shmangur ekspozimin e drejtpërdrejtë në internetin publik.

## Scenari 1: Kluster simetrik me disponueshmëri të lartë me tre nyje

Supozojmë se tre hostë në rrjetin e brendshëm janë `10.0.0.1` (nyja 1), `10.0.0.2` (nyja 2) dhe `10.0.0.3` (nyja 3) dhe së bashku formojnë një konsensus dëshmi me tri kopje dhe një rezervë objesh me kod korrigimi gabimesh `2+1`, që toleron rënien e një nyje pa humbje të të dhënave dhe pa ndërprerje të shërbimit.

Në nyjen 1, krijoni direktorin e konfigurimit `./conf` dhe shkruani katër skedarët më poshtë:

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

Në nyjet 2 dhe 3 përdorni të njëjtin direktor, duke ndryshuar vetëm `node_id`, `admin_listen` dhe `peer_listen` në `node.nt` përkatësisht për nyja 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) dhe nyja 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Tri hostë nisni shërbimin me një nga mënyrat më poshtë.

Mënyra A: Nisje me systemd në bare metal

Kopjoni konfigurimet në `/etc/anydb`, shkruani fjalëkalimin e bazës së të dhënave në `/etc/default/anydb` dhe pastaj nisni:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Mund ta verifikoni edhe komandën e nisjes në paraqitje:

```sh
anydbd --conf-dir /etc/anydb
```

Mënyra B: Nisje me kontinerë Docker

Në secilin nga tre hostët, montoni direktorat lokale të konfigurimit dhe të dhënave dhe nisni kontinerin në mënyrë rrjetit të mpritur (host networking):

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

Pas nisjes së të tre nyjeve, verifikoni statusin e gatishmërisë së nyjeve dhe statusin e konsensusit të dëshmive:

Së pari, merrni kredencialet e administrimit nga tokeni i përkohshëm i tenant kryesor `adb1` në përgjigjen e nyjes, pastaj ekzekutoni këto kërkesa administrimi.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Tani çdo shkruarje të dhënash në portat `5432` ose `9000` të një nyjeje kryhet automatikisht ruajtje e vazhdueshme ndër-nje përmes routerit të shpifjeve dhe shtresës së objekteve; ana e biznesit vetëm lidh një balancer katër-shtresor konventional në front për të ofruar një hyrje të unifikuar për jashtë.

## Scenari 2: Ndarja sipas rolit në kluster me arkitekturë të ndarë ruajtje-llogaritje

Kur përpjekja e biznesit vazhdon të rritet, mund të ndajeni ruajtjen me gjendje nga hyrjet pa gjendje të llogaritjes dhe t'i vendosni ato veçmas, me shkallëzuarje të pavarur për çdo shtresë.

- Gateway i pavarur pa gjendje i protokolit (p.sh. nyja 4 `10.0.0.4`):

  Në `node.nt` çaktivizoni ruajtjen lokale dhe konsensusin, mbaeni vetëm listën e rrugëve drejt klusterit të prapshqitës dhe vendosni vetëm `pg.nt` ose `s3.nt` në direktorin e konfigurimit.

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

- Nyje e pavarur e kompaktimit asinkron:

  Në makina me kosto të ulët konfiguro `compact.nt`, ekzekutoni `anydbd --roles compact` ose demonin e pavarur `anydb-compactd`.

  Zbrazni bashkimin e LSM dhe ripërtëritjen e mbeturinave nga nyjet e pyetjeve online.

- Forcimi me TLS dydrejtësh midis dhomave të serverave:

  Kur nyjet komunikojnë mbrër internetit publik, duhet të konfigurohet segmenti `tls` në `node.nt` me `peer_ca_cert`, `peer_cert` dhe `peer_key` të plotë, duke aktivizuar autentifikimin dhe enkriptimin dydrejtësh QUIC midis nyjeve.

- Shkrim i drejtpërdrejtë në NVMe të shpifur në Linux:

  Nyjet e ruajtjes në prodhim mund të deklarojnë shtegun e pajisjes së shpifur me blloqe në `nvme_li` të `obj.nt`.

  Gjatë inicializimit të parë të një disku bosh, duhet të konfirmohet eksplicitisht identiteti i pajisjes me `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>`, duke shmangur shkruarjen gabim në diskun e sistemit.

## Hapat tjerë

- [Inicilizimi dhe administrimi i kredencialeve](./init.md): Në nyjet e klusterit përmes `admin_uds` dhe `anydb init`, përfundohet inisialisimi i unifikuar i të gjithë inxhinjërve.
- [Aktivizimi i PostgreSQL dhe lejet](../pg/provision.md): Lidhja me bazën e të dhënave, administrimi i burimeve për shumë organizata, përdorimi i zgjerimeve të brendshme dhe pyetjet e përdorimit.
- [Aktivizimi dhe vendosja e ruajtjes së objekteve](../storage/provision.md): Marrja e çelave të aksesit dhe lexim/shkrim objesh përmes AWS CLI ose SDK.
- [Shkallëzimi online dhe operacionet e ruajtjes së objekteve](../storage/ops.md): Parakontrolli, zgjerimi i ngrohtë, udhëzimi sipas peshës dhe zbrazja e butë.
- [Aktivizimi dhe vendosja e runtime-it të funksioneve](../fn/provision.md): Vendosja e funksioneve, administrimi i çelave dhe konfigurimi i trigger-eve.
- [Referencat e skedarëve të konfigurimit](./config.md): Përshkrimi i plotë i të gjithë skedarëve të konfigurimit `.nt` dhe variablave të mjedisit.
- [Përmbledhje e Arkitekturës](../arch/overview.md)：të kuptosh dizajnin me shtresa, administrimin me shumë qira dhe mënyrat e integrimit të çdo shtrese（shiko [Shtresa e Ruajtjes së Objekteve](../arch/storage.md) dhe [Shtresa e Bazesë së Të Dhënave me Raport](../arch/db.md)）。
