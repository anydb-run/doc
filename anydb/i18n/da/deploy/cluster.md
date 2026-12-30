# Onlineklynge

Fra enkeltmaskine til onlineklynge – uden udskiftning af billeder eller tilførsel af eksterne koordinationskomponenter.

Det kræver blot, at man opretter et [NestedText](https://nestedtext.org/) konfigurationskatalog til hver vært og placerer det i `/etc/anydb`, hvorefter en symmetrisk højtilgængelig tre-node-klynge kan udrulles, eller evt. yderligere opdele i roller med adskilt lagring og beregning.

Online-miljøet understøtter to installationsmetoder: Download af Linux-binarier via GitHub Releases med systemd som servicehåndtering, eller direkte brug af det officielle Docker-billede til at køre en container.

## Installation af binarier (anbefalet til bar jern i produktion)

Følgende eksempel downloader den arkitekturspecifikke pakke fra GitHub Releases og verificerer SHA-256-resuméet. Erstat `VERSION` med den ønskede udgave (f.eks. `v0.1.0`) og `ARCH` med `x86_64` eller `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Pakken udpakkes samlet til underkataloget `anydb/`, for at undgå forurening af det aktuelle arbejdskatalog. Indre struktur:

- `anydb/anydbd`: Servicens hovedprogram
- `anydb/anydb`: Kommandolinjeklent og driftsværktøj
- `anydb/conf/`: Standard enkelt-node konfigurationskatalog (indeholder `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: systemd serviceenhedsskabelon
- `anydb/LICENSE`: Åben kilde licens

Installer binarier, konfigurationskatalog og systemd serviceenhed i systemstier og opret databasiskatalog:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

I produktion skal `ANYDB_POSTGRESQL_PASSWORD` konfigureres via `/etc/default/anydb` eller et systemd-overriderfil (`sudo systemctl edit anydb`), så adgangskode ikke hardkodes i enhedsfilen. Rotenantsadministratortoken for `adb1` hentes via `anydb init` efter første udrulning.

Se [Konfigurationsfilreferencen](./config.md) for felternes betydning og standardværdier.

## Port- og netværksplanlægning

Ud over de eksterne porte (`5432`, `9000`, `9187`) optager inter-node QUIC-kommunikation tre efterfølgende UDP-porte fra `peer_listen` (standard: `9200` til `9202`).

Åbn disse UDP-porte i klyngens interne firewall før udrulning.

`admin_listen` giver adgang til helhedstjek, overvågningsmetrikker og administrationsgrænseflader. I produktion skal den bindes til en intern eller localhost-adresse for at undgå direkte eksponering på det offentlige netværk.

## Scenarie 1: Symmetrisk højtilgængelig tre-node-klynge

Antag at tre interne værtmaskiner henholdsvis er `10.0.0.1` (node 1), `10.0.0.2` (node 2) og `10.0.0.3` (node 3), som sammen udgør en tre-replikats vidnekonkordance og en `2+1` udrydningskodeobjekt-pulje, der tolererer nedtid på én node uden data tabs eller serviceforstyrrelser.

Opret konfigurationskataloget `./conf` på node 1 og indsæt følgende fire filer:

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

Brug det samme katalog på node 2 og node 3, men ændr kun `node_id`, `admin_listen` og `peer_listen` i `node.nt` til henholdsvis node 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) og node 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

De tre værtmaskiner starter servicen på én af følgende måder.

Metode A: systemd på bar jern

Kopiér konfigurationen til `/etc/anydb`, indsæt databaseadgangskoden i `/etc/default/anydb` og start derefter:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Du kan også verificere startkommandoen direkte i forgrunden:

```sh
anydbd --conf-dir /etc/anydb
```

Metode B: Docker-container

På hver af de tre værtmaskiner monteres lokale konfigurations- og databasiskataloger, og containeren startes i host-netværksmode:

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

Når alle tre noder er i gang, verificeres nodernes klarhedstilstand og vidnekonkordancen:

Hent først administrationsadgangstjek fra den engangsrotenttenant `adb1`-token i nodens svar, og udfør derefter følgende administrationsgrænsefladeforespørgsler.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Ved skrift til port `5432` eller `9000` på en vilkårlig node udføres automatisk krydsnode-persistens via sharding-ruter og objelaget; på forretningsniveau er det tilstrækkeligt at forbinde en konventionel L4 loadbalancer for et fælles eksternt indgange.

## Scenarie 2: Rollen baseret opdeling til lager-adskilt klynge

Når forbrugs-udvekslingsvolumen fortsætter med at stige, kan statfuld lagring og statløs beregningsindgang udrulles separat, hvor hvert lag skaleres uafhængigt.

- Uafhængig statløs protokollgateway (f.eks. node 4 `10.0.0.4`):

  Deaktiver lokal lagring og konkordance i `node.nt`, behold kun rutinglisten der peger på bagklynge, og placer kun `pg.nt` eller `s3.nt` i konfigurationskataloget.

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

- Uafhængig asynkron kompaktionsnode:

  Konfigurér `compact.nt` på en lavpris-maskine og kør `anydbd --roles compact` eller dedikeret dæmon `anydb-compactd`.

  Flyt LSM-merge og affaldssamling ud af de online forespørgselsnoder.

- Tvær-datacenter mottillid TLS-hærdning:

  Ved tvær-internetnodekommunikation skal `peer_ca_cert`, `peer_cert` og `peer_key` konfigureres i `tls`-sektionen i `node.nt` for at aktivere mottillid QUIC-autentificering og kryptering mellem noderne.

- Linux bar NVMe-direkte skrivning:

  Produktionslagringsnoder kan deklarere rå blokdevice-sti i `nvme_li` under `obj.nt`.

  Ved første initialisering af en tom rå disk skal `--roles obj --init-raw-cluster <32 hexadecimale tegn klynge-id> --init-raw-device <hovednummer:slavenummer:byteantal>` eksplicit bekræfte enhedens identitet for at undgå tilfældig skrivning til systemdisken.

## Næste skridt

- [Initialisering og adgangsforvaltnings](./init.md): Gennemfør enhedlig initialisering af alle motorer på klynge-noder via `admin_uds` og `anydb init`.
- [PostgreSQL-provisionering og tilladelser](../pg/provision.md): Forbind databasen, forvalt multiorganisation-resurser, brug indbyggede udvidelser og forespørg brug.
- [Objektlagrings-provisionering og udrulning](../storage/provision.md): Hent adgangstog og læs/skriv objekter via AWS CLI eller SDK.
- [Objektlagringens onlineudvidelse og drift](../storage/ops.md): Forudtjek, varmudvidelse, vægtbaseret trafikstyring og elegant dræning.
- [Funktions-runtime provisionering og udrulning](../fn/provision.md): Udrul funktioner, forvalt nøgler og konfigurer triggere.
- [Konfigurationsfilreferencen](./config.md): Fulde dokumentation for alle `.nt`-konfigurationsfiler og miljøvariabler.
- [Arkitektur-oversigt](../arch/overview.md): Forstå lagdelt design, multi-tenant-governance og hvordan lagene integreres (se [Objektlag](../arch/storage.md) og [Relationel databaselag](../arch/db.md)).
