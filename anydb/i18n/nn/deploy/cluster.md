# Produksjonskluster

Frå éin maskin til produksjonskluster – utan å skifte bilete eller innføyre eksterne koordineringskomponentar.

Det tilreiks å forberede ei [NestedText](https://nestedtext.org/) konfigurasjonsmappe for kvar maskin og plassere han i `/etc/anydb`, for å setje opp eit symmetrisk HA-kluster med tre noder, eller å skilje arkitekturen vidare i laging og utrekning etter rolle.

Produksjonsmiljøet støttar to installasjonsmetodar: Laste ned Linux-binarfret frå GitHub Releases og la systemd handtere tenesta, eller køyre container direkte frå offisielle Docker-bilet.

## Installere binarar (anbefalt for produksjon på bar maskin)

Følgjande døme lastar inn den komprimerte fila for gjeldande arkitektur frå GitHub Releases og verifierer SHA-256-sammendraget. Bytt ut `VERSION` med ønskt versjonsnummer (til dømes `v0.1.0`) og `ARCH` med `x86_64` eller `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Den komprimerte fila blir alltid utpakka til `anydb/`-undermappen, for å unngå å skade gjeldande arbeidsmappe. Intern struktur:

- `anydb/anydbd`: hovudprogram for tenarestasjonen
- `anydb/anydb`: kommandolinjeklent og driftsverktøy
- `anydb/conf/`: standard konfigurasjonsmappe for éin maskin (inkluderer `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: systemd tenestemal
- `anydb/LICENSE`: open source-lisens

Installer binarar, konfigurasjonsmappe og systemd-teneste i systemstiar, og opprett datamappen:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

I produksjon bør ein setje `ANYDB_POSTGRESQL_PASSWORD` via `/etc/default/anydb` eller ein systemd-overrskriving (`sudo systemctl edit anydb`), for å unngå hardkodet passord i tenestefila. Administrasjonstokket for rottenant `adb1` hentast etter fyrste utplassering via `anydb init`.

Merking og standardverdiar for felta i konfigurasjonsfilane finst i [Konfigurasjonsreferanse](./config.md).

## Portar og nettverksplanlegging

I tillegg til dei eksterne portane (`5432`, `9000`, `9187`) brukar QUIC-kommunikasjon mellom nodane tre etterfølgjande UDP-portar som startar ved `peer_listen` (standard `9200` til `9202`).

Løyv denne gruppa av UDP-portar i brannmuren på klusteret si interne nettverk før utplassering.

`admin_listen` gir helsekontroll, overvåkingsmetrikk og administrasjonsgrensesnitt. I produksjon bør ein binde til internnett eller lokaladresse og unngå direkte eksponering mot internett.

## Scenario 1: Symmetrisk HA-kluster med tre noder

Setje at dei tre internvertene er `10.0.0.1` (node 1), `10.0.0.2` (node 2) og `10.0.0.3` (node 3). Dei utgjer saman ein vitne-konsensus med tre kopiar og ein `2+1` feiletalende kodingsobjektpool, som tolar utslating av éin node utan datatap eller tenestestopp.

Opprett konfigurasjonsmappen `./conf` på node 1 og skriv inn desse fire filene:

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

Bruk same mappe på node 2 og node 3, og endre berre `node_id`, `admin_listen` og `peer_listen` i `node.nt` – til `2`, `10.0.0.2:9187`, `10.0.0.2:9200` for node 2 og til `3`, `10.0.0.3:9187`, `10.0.0.3:9200` for node 3.

Start tenesta på alle tre vertene med éin av følgjande metodar:

Metode A: Systemd-start på bar maskin

Kopier konfigurasjonen til `/etc/anydb`, skriv databasepassordet i `/etc/default/anydb` og start:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Ein kan òg verifisere startkommando direkte i forgrunnen:

```sh
anydbd --conf-dir /etc/anydb
```

Metode B: Start via Docker-container

Monter lokale konfigurasjons- og datamappar på kvar av dei tre vertene, og start containera i host-nettverksmodus:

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

Når alle tre nodane er starta, verifiser nodestatus og vitne-konsensusstatus:

Hent fyrst administrasjonskredensialiane frå engangsrottenantet `adb1`-tokket i nodresponsen, og køyr deretter følgjande administrasjonsgrensesittspørjingar.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Når ein skriv data til port `5432` eller `9000` på kva som helst node, handterast spredding og persistering mellom nodane automatisk via sharding-routing og objektlaget. Frå forretningsidan er det berre nødvendig å kople til ein vanleg fire-lags lastbalansør for å gje eit samla inngangspunkt mot eksterne brukarar.

## Scenario 2: Rollebasert kluster med skiljing av laging og utrekning

Når forretningsgjennomstrøyminga held på å aukast, kan ein plassere laging med tilstand og utrekning utan tilstand for seg sjølv, slik at kvar lag kan skalerast uavhengig.

- Uavhengig statisk-laust protokollgatev (til dømes node 4 `10.0.0.4`):

  Slå av lokal laging og konsensus i `node.nt`, hald berre rutelisten som peikar mot bakgrunnsklusteret, og plasser berre `pg.nt` eller `s3.nt` i konfigurasjonsmappen.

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

- Uavhengig asynkron kompakteringsnode:

  Konfigurer `compact.nt` på ein lågkostnadsmaskin og køyr `anydbd --roles compact` eller den uavhengige daemonen `anydb-compactd`.

  Fjern LSM-samanslåing og søppelsamling frå online-query-nodane.

- To-vegs TLS-styrking over datasentar:

  Når nodar kommuniserer over internett, må ein konfigurere `peer_ca_cert`, `peer_cert` og `peer_key` i `tls`-delen av `node.nt`, for å aktivere to-vegs autentisering og kryptering mellom nodane via QUIC.

- Direkte skriving til bar NVMe på Linux:

  Produksjonslagingsnodar kan deklarere stien til bar blokkutstyr i `nvme_li` i `obj.nt`.

  Ved fyrste initialisering av tom bar disk, må ein bruke `--roles obj --init-raw-cluster <32-sifres heksadesimal klusteridentifikator> --init-raw-device <hovudutstyrsnr:sekundærutstyrsnr:byteantal>` for å eksplisitt godkjenne utstyrsidentiteten, for å unngå feilskriving til systemdiska.

## Næste steg

- [Initiering og kredensialhanskering](./init.md): Fullfør samla initiering av alle motorar på klusternodane via `admin_uds` og `anydb init`.
- [PostgreSQL – oppsetjing og tilgangar](../pg/provision.md): Kople til databasen, forvalte ressursar for fleire organisasjonar, bruke innebygde utvidingar og spurdje bruksdata.
- [Objektlaging – oppsetjing og deploy](../storage/provision.md): Hente tilgangsnøkkel og lese/skrive objekt via AWS CLI eller SDK.
- [Objektlaging – online-utviding og drift](../storage/ops.md): Førehandskontroll, varm skalering, vektfordeling og mjuk drenering.
- [Funksjonskjering – oppsetjing og deploy](../fn/provision.md): Deploy funksjonar, forvalte nøklar og konfigurere utløysarar.
- [Konfigurasjonsreferanse](./config.md): Sjå fullstendige skildringar av alle `.nt`-konfigurasjonsfiler og miljøvariablar.
- [Arkitekturoversikt](../arch/overview.md): Forstå lagdelt utforming, styring av flernytteargjeld og korleis laga heng saman (sjå [objektlagringslag](../arch/storage.md) og [relasjonsdatabaselag](../arch/db.md)).
