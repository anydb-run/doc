# Produktionskluster

Steget från enstapling till ett produktionskluster kräver ingen imagebyte och inga externa koordinatorer.

Det räcker att förbereda en [NestedText](https://nestedtext.org/) konfigurationskatalog för varje värd och placera den i `/etc/anydb` för att deploya ett symmetriskt högtilgänglighetskluster med tre noder, eller ytterligare dela upp efter roller till en arkitektur med åtskild lagring och beräkning.

Produktionsmiljön stöder samtidigt två installationsmetoder: ladda ner en Linux-binäripac från GitHub Releases och låt systemd hantera den, eller kör en container direkt med den officiella Docker-avbildningen.

## Installera binär (rekommenderas för produktionsnånmiljö)

Följande exempel laddar ner en komprimerad fil för respektive arkitektur från GitHub Releases och verifierar SHA-256-abstractet. Ersätt `VERSION` med målets releaseversionsnummer (t.ex. `v0.1.0`) och `ARCH` med `x86_64` eller `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Komprimerade filer packas alltid upp i `anydb/`-delkatalogen för att undvika att förorena den aktuella arbetskatalogen. Den inre strukturen ser ut så här:

- `anydb/anydbd`: huvudprogram för servern
- `anydb/anydb`: kommandoradsclient och driftverktyg
- `anydb/conf/`: standardkonfiguration för enstapling (innehåller `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: mall för systemd-tjänst
- `anydb/LICENSE`: öppen källkodslicens

Installera binären, konfigurationskatalogen och systemd-tjänsten i systemkatalogerna och skapa datakatalogen:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

I produktionsmiljön, ställ in `ANYDB_POSTGRESQL_PASSWORD` via `/etc/default/anydb` eller en systemd-åskriftsfil (`sudo systemctl edit anydb`) för att undvika att hårdkoda lösenordet i tjänstefilen; rot-tenantens `adb1` administrationstoken hämtas via `anydb init` efter första deploymenten.

Betydelse och standardvärden för konfigurationsfälten återfinns i [Konfigurationsreferens](./config.md).

## Portar och nätverksplanering

Utöver de externa portarna (`5432`, `9000`, `9187`) kommer inter-nod-QUIC-kommunikationen att ta i anspråk tre påföljande UDP-portar från och med `peer_listen` (standard: `9200` till `9202`).

Säkerställ innan deployment att denna uppsättning av UDP-portar är öppna i klusterintranätverks brandvägg.

`admin_listen` tillhandahåller hälsokontroll, monitoreringsindikatorer och administrationsgränssnitt; i produktionsmiljön bör det bindas till en inre nätverksadress eller loopback för att undvika direkt exponering mot publika nätverk.

## Scen 1: Tre-noders symmetriskt högtilgänglighetskluster

Anta att tre inre nätverksvärdar är `10.0.0.1` (nod 1), `10.0.0.2` (nod 2) respektive `10.0.0.3` (nod 3), som tillsammans bildar ett tre-replikor vittneskonsensus och en `2+1` felkorrigerande kodad objektpool, vilket tolererar en nods utfall utan datatapp eller tjänstbrott.

Skapa konfigurationskatalogen `./conf` på nod 1 och skriv följande fyra filer:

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

På nod 2 och nod 3 används samma katalog, men ändra endast `node_id`, `admin_listen` och `peer_listen` i `node.nt` till respektive nod 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) och nod 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Starta tjänsten på de tre värdarna enligt en av följande metoder.

Metod A: Starta via systemd på nånmiljö

Kopiera konfigurationen till `/etc/anydb`, skriv in databaslösenordet i `/etc/default/anydb` och starta:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Du kan också verifiera startkommandot direkt i förgrunden:

```sh
anydbd --conf-dir /etc/anydb
```

Metod B: Starta som Docker-container

Montera respektive lokal konfigurations- och datakatalog på de tre värdarna och starta containern i värdarnets nätverksläge:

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

När alla tre noder har startats, verifiera nodernas redo-status och vittneskonsensus-läget:

Hämta först administrationstoken från den engångs-rot-tenant `adb1` i nodsvaret, och kör sedan följande administrationsgränssnittskvorier.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

All skriven data till port `5432` eller `9000` på valfri nod hanteras härvid automatiskt via sharding-routing och objektlaget för inter-nod-persistentitet; på applikationssidan räcker det att koppla ett vanligt L4-lastbalanserare i frontänden för att erbjuda en enhetlig extern ingång.

## Scen 2: Kluster separerat efter roller med åtskild lagring och beräkning

När verksamhetens genomsnit fortsätter att öka kan lagring med tillstånd och beräkningsingång utan tillstånd deployas åtskilt, med oberoende skalning i respektive lager.

- Standalone-stateprotokollport (t.ex. nod 4 på `10.0.0.4`):

  Stäng av lokal lagring och konsensus i `node.nt`, behåll endast en routningslista som pekar mot bakendklustret, och placera endast `pg.nt` eller `s3.nt` i konfigurationskatalogen.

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

- Standalone asynkron compact-nod:

  Konfigurera `compact.nt` på en lågkostnadsmaskin och kör `anydbd --roles compact` eller den standalonedemonen `anydb-compactd`.

  Flytta LSM-sammanslagning och sophantering bort från online-kvürnoderna.

- Mumväg-TLS-förstärkning mellan datacenters:

  När noder kommunicerar över publika nätverk, måste `peer_ca_cert`, `peer_cert` och `peer_key` konfigureras i sin helhet i `node.nt`-s `tls`-sektion för att aktivera inter-nod-mumväg-QUIC-autentisering och kryptering.

- Linux raw NVMe direkt-skrivning:

  Produktionslagringsnoder kan deklarera en rå blockenhets-släg i `nvme_li` i `obj.nt`.

  Vid första initialisering av en tom rå disk, måste enhetsidentiteten explicit verifieras genom `--roles obj --init-raw-cluster <32-bitars hexadecimalt kluster-ID> --init-raw-device <huvud-enhetsnummer:sekundär-enhetsnummer:byteantal>` för att undvika att oavsiktligt skriva till systemdisken.

## Nästa steg

- [Initialisering och kreditivhantering](./init.md): Slutför enhetlig initialisering av alla motorer på klusternoderna via `admin_uds` och `anydb init`.
- [PostgreSQL-provisionering och behörigheter](../pg/provision.md): Anslut till databasen, hantera flerorganisationsresurser, använd inbyggda extension och kvärra användning.
- [Objektlagring provisionering och deployment](../storage/provision.md): Hämta åtkomstnycklar och läs/skriv objekt via AWS CLI eller SDK.
- [Objektlagring on-line expansion och drift](../storage/ops.md): Förkontroll, varm expansion, vikt-baserad trafikstyrning och elegant tömning.
- [Funktionstid provisionering och deployment](../fn/provision.md): Deploya funktioner, hantera nycklar och konfigurera utlösare.
- [Konfigurationsreferens](./config.md): Läs fullständig dokumentation för alla `.nt`-konfigurationsfiler och miljövariabler.
- [Översikt över arkitekturen](../arch/overview.md): Förstå den lagerbaserade arkitekturen, multitenantstyrning och integreringen mellan de olika lagren (se [Objektlagret](../arch/storage.md) och [Relationella databaselagret](../arch/db.md)).
