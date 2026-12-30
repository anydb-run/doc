# Productiectluster

Van een enkele machine naar een productiectluster, zonder de images te vervangen of externe coördinatiecomponenten in te voeren.

Bereid voor elke host een [NestedText](https://nestedtext.org/) configuratiemap voor en plaats deze in `/etc/anydb`; zo kun je een symmetrisch cluster met drie knooppunten voor hoge beschikbaarheid implementeren of dit verder opsplitsen naar een architectuur met gescheiden opslag- en berekeningsrollen.

In productieomgevingen worden tegelijkertijd twee installatiemethoden ondersteund: download de Linux-binaire pakketten via GitHub Releases en laat ze door systemd beheren, of gebruik direct het officiële Docker-image om containers uit te voeren.

## Binaire installeren (aanbevolen voor producti-bare metal)

In het onderstaande voorbeeld wordt het archief voor de desbetreffende architectuur van GitHub Releases gedownload en wordt de SHA-256-verzameldigst geverifieerd. Vervang `VERSION` door het gewenste releaseversienummer (bijv. `v0.1.0`) en `ARCH` door `x86_64` of `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Het archief wordt uniform uitgepakt in de submap `anydb/`, zodat de huidige werkmapp niet wordt bevuild. De interne structuur is als volgt:

- `anydb/anydbd`: hoofdprogramma van de server
- `anydb/anydb`: commandline-client en operationele tool
- `anydb/conf/`: standaardconfiguratiemap voor een enkele machine (bevat `node.nt`, `obj.nt`, `pg.nt` en `s3.nt`)
- `anydb/anydb.service`: sjabloon voor een systemd-service-eenheid
- `anydb/LICENSE`: open-source-licentie

Installeer de binaire bestanden, de configuratiemap en de systemd-service-eenheid op de systeemlocaties en maak de datamap aan:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Stel in productieomgevingen `ANYDB_POSTGRESQL_PASSWORD` in via `/etc/default/anydb` of een systemd-overridebestand (`sudo systemctl edit anydb`), zodat het wachtwoord niet hardcoded in het eenheidsbestand komt. Het beheertoken voor de root-tenant `adb1` verkrijg je na de eerste implementatie via `anydb init`.

Zie voor de betekenis en standaardwaarden van de velden in elk configuratiebestand de [referentie voor configuratiebestanden](./config.md).

## Poort- en netwerkinrichting

Naast de externe poorten (`5432`, `9000`, `9187`) gebruikt QUIC-communicatie tussen knooppunten drie opeenvolgende UDP-poorten, beginnend bij `peer_listen` (standaard `9200` tot `9202`).

Open vóór de implementatie deze reeks UDP-poorten in de interne firewall van het cluster.

`admin_listen` biedt gezondheidscontroles, monitoringsindicatoren en beheerinterfaces. Bind in productieomgevingen een intern- of localhost-adres, zodat het niet rechtstreeks via het openbare internet bereikbaar is.

## Scenario 1: symmetrisch cluster met drie knooppunten voor hoge beschikbaarheid

Stel dat drie interne hosts respectievelijk `10.0.0.1` (knoop 1), `10.0.0.2` (knoop 2) en `10.0.0.3` (knoop 3) zijn. Samen vormen ze een getuigenconsensus met drie replicas en een objectpool met `2+1`-erasure code, die het uitvallen van één knoop toelaat zonder dataverlies of serviceonderbreking.

Maak op knoop 1 de configuratiemap `./conf` aan en schrijf de volgende vier bestanden:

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

Gebruik op knoop 2 en knoop 3 dezelfde map en wijzig alleen `node_id`, `admin_listen` en `peer_listen` in `node.nt` naar respectievelijk de waarden voor knoop 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) en knoop 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Start de service op de drie hosts met een van de onderstaande methoden.

Methode A: starten via systemd op bare metal

Kopieer de configuratie naar `/etc/anydb`, schrijf het databasewachtwoord in `/etc/default/anydb` en start de service:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Je kunt het opstartcommando ook direct in de voorgrond controleren:

```sh
anydbd --conf-dir /etc/anydb
```

Methode B: starten via een Docker-container

Koppel op elk van de drie hosts de lokale configuratie- en datamappen en start de container in host-netwerkmodus:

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

Wanneer alle drie de knopen zijn gestart, controleer de bereidheidstatus van de knopen en de status van de getuigenconsensus:

Haal eerst de beheeridentificatiegegevens op uit het eenmalige root-tenant `adb1`-token in de knooprespons en voer daarna de volgende beheerinterface-queries uit.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Wanneer je nu gegevens schrijft naar poort `5432` of `9000` van een willekeurige knoop, wordt de persistentie over knopen heen automatisch verzorgd via shadrouting en de objectlaag. Aan de toezijde volstaat een standaard L4-loadbalancer aan de voorzijde om een uniform extern toegangspunt te bieden.

## Scenario 2: cluster met gescheiden opslag- en berekening per rol

Wanneer de zakelijke doorvoer blijft groeien, kun je staatshoudende opslag en staatloze berekeningstoegangspunten apart implementeren, zodat elke laag onafhankelijk kan schalen.

- Onafhankelijk staatloos protocolgateway (bijv. knoop 4 `10.0.0.4`):

  Schakel in `node.nt` de lokale opslag en consensus uit, behoud alleen de routeringslijst die naar het achterliggende cluster wijst, en plaats alleen `pg.nt` of `s3.nt` in de configuratiemap.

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

- Onafhankelijke asynchrone compactieknoop:

  Configureer op een goedkope machine `compact.nt` en voer `anydbd --roles compact` of de onafhankelijke daemon `anydb-compactd` uit.

  Verplaats LSM-compactie en garbage collection van de online-queryknopen.

- Tweeweg-TLS tussen datacenters:

  Wanneer knopen via het openbare internet met elkaar communiceren, moet in de `tls`-sectie van `node.nt` een volledige `peer_ca_cert`, `peer_cert` en `peer_key` worden ingesteld, waarmee QUIC-tweeweg-authenticatie en -versleuteling tussen knooppunten wordt ingeschakeld.

- Directe schrijving naar rauwe NVMe op Linux:

  Productieopslagknopen kunnen in `nvme_li` van `obj.nt` het pad naar het rauwe blokapparaat declareren.

  Bij de eerste initialisatie van een blanco rauwe schijf moet de apparaatidentiteit expliciet worden bevestigd via `--roles obj --init-raw-cluster <32-hexadecimale-clusteridentificator> --init-raw-device <major:minor:aantal bytes>` om per ongeluk op de systeemdisk te schrijven te voorkomen.

## Volgende stappen

- [Initialisatie en beheer van inloggegevens](./init.md): voltooi op de clusterknopten via `admin_uds` en `anydb init` de uniforme initialisatie van alle engines.
- [PostgreSQL-inrichting en machtigingen](../pg/provision.md): verbind je met de database, beheer multi-organisatieresources, gebruik ingebouwde extensies en query's op verbruik.
- [Inrichting en implementatie van objectopslag](../storage/provision.md): verkrijg toegangskeys en lees en schrijf objecten via de AWS CLI of SDK.
- [Online-schaling en operatie van objectopslag](../storage/ops.md): pre-checks, hot scaling, gewichtsgebonden stuuringsregeling en gecontroleerde uitlegging.
- [Inrichting en implementatie van functionruntimes](../fn/provision.md): implementeer functies, beheer keys en configureer triggers.
- [Referentie voor configuratiebestanden](./config.md): raadpleeg de volledige documentatie van alle `.nt`-configuratiebestanden en omgevingsvariablen.
- [Architectuur-overzicht](../arch/overview.md): inzicht krijgen in de gelaagde architectuur, multi-tenant governance en de integratiewijze van de verschillende lagen (zie voor details [Objectopslaglaag](../arch/storage.md) en [Relationale databaselaag](../arch/db.md)).
