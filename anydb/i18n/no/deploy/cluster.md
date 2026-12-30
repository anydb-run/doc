# Produksjonskluster

Fra stasjonær maskin til produksjonskluster – uten å bytte image eller innføre eksterne koordineringskomponenter.

Du trenger bare å forberede en [NestedText](https://nestedtext.org/) konfigurasjonsmappe for hver vertsmaskin og plassere den i `/etc/anydb` for å utplassere et symmetrisk tre-node kluster med høy tilgjengelighet, eller ytterligere dele opp i roller med separasjon av lagring og beregning.

Produksjonsmiljøet støtter to installasjonsmetoder: last ned Linux-binærpakker fra GitHub Releases og overlat dem til systemd, eller kjør kontAINER direkte med offisielle Docker Images.

## Installer binær (anbefales for produksjon på bare metal)

Følgende eksempel laster ned komprimert pakke for gjeldende arkitektur fra GitHub Releases og verifiserer SHA-256-sammendrag. Erstatt `VERSION` med målutgave (f.eks. `v0.1.0`) og `ARCH` med `x86_64` eller `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Pakken dekompresseres samlet i `anydb/`-undermappen for å unngå å forurene gjeldende arbeidsmappe. Intern struktur:

- `anydb/anydbd`: Serverens hovedprogram
- `anydb/anydb`: Kommandolinjeklent og driftsverktøy
- `anydb/conf/`: Standard konfigurasjonsmappe for stasjonær (inneholder `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: systemd-tjeneenhetssmal
- `anydb/LICENSE`: Åpen kildekodelisens

Installer binær, konfigurasjonsmappe og systemd-tjeneenhet til systemstier, og opprett datamappe:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

I produksjon skal `ANYDB_POSTGRESQL_PASSWORD` settes via `/etc/default/anydb` eller systemd-override-fil (`sudo systemctl edit anydb`), for å unngå å kode fast passord i enhetsfilen. Rottenanten `adb1` sitt administrasjonstokn skal hentes via `anydb init` etter første utplassering.

Betydning og standardverdier for felt i de enkelte konfigurasjonsfiler finnes i [Konfigurasjonsreferanse](./config.md).

## Port- og nettverksplanlegging

Foruten eksterne porter (`5432`, `9000`, `9187`) vil QUIC-kommunikasjon mellom noder opptre tre påfølgende UDP-porter fra `peer_listen` (standard `9200` til `9202`).

Før utplassering må du åpne disse UDP-portene i klusterets interne brannmur.

`admin_listen` tilbyr helsekontroll, overvåkningsmetrikk og administrasjonsgrensesnitt. I produksjon skal den bindes til en intern eller lokal adresse – unngå å ekponere direkte mot internett.

## Scenario 1: Symmetrisk tre-node kluster med høy tilgjengelighet

Anta at de tre interne vertsmaskinene er henholdsvis `10.0.0.1` (node 1), `10.0.0.2` (node 2) og `10.0.0.3` (node 3). De danner sammen en vitneskapskonsensus med tre replikasjer og en `2+1`-feilrettingskodet objektpool, som tåler nedetid på én node uten datatap eller tjenestestans.

Opprett konfigurasjonsmappe `./conf` på node 1 og skriv inn følgende fire filer:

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

Bruk samme mappe på node 2 og node 3, men endre `node_id`, `admin_listen` og `peer_listen` i `node.nt` til henholdsvis node 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) og node 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Start tjenesten på alle tre vertsmaskiner med én av følgende metoder.

Metode A: systemd på bare metal

Kopier konfigurasjonen til `/etc/anydb`, skriv inn databasenpassord i `/etc/default/anydb` og start:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Du kan også verifisere startkommandoen i forgrunnen:

```sh
anydbd --conf-dir /etc/anydb
```

Metode B: Docker-kontainer

Monter lokale konfigurasjons- og datamapper på hver av de tre vertsmaskinene, og start kontaineren i host-nettverksmodus:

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

Når alle tre noder er i gang, verifiser noderedskapssstatus og vitneskapskonsensusstatus:

Hent administrasjonspålogging fra ett-gangs rottenant-token `adb1` i noderesponsen, før du kjører følgende administrasjonsgrensesnittskjeringer.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Data skrevet til port `5432` eller `9000` på noen som helst node vil automatisk persisteres tvers over noder via sharding og objektlag. Forretningslaget kan kople et vanlig lag-4 lastbalanser foran for å gi et enkelt eksternt inngangspunkt.

## Scenario 2: Rullet skilt kluster med separasjon av lagring og beregning

Når forretningsgjennomputten øker, kan du separere statisk lagring fra stateless beregningsinngang og skalere hvert lag uavhengig av de andre.

- Uavhengig stateless protokollgate (f.eks. node 4 `10.0.0.4`):

  Deaktiver lokal lagring og konsensus i `node.nt`, behold kun ruteslisten som peker til backend-klusteret, og plasser bare `pg.nt` eller `s3.nt` i konfigurasjonsmappen.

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

- Uavhengig asynkron kompakt-node:

  Konfigurer `compact.nt` på lavkost-maskiner, kjør `anydbd --roles compact` eller den uavhengige daemon `anydb-compactd`.

  Flytt LSM-samling og søppelopprydding vekk fra online-spøringsnodene.

- Toveisk TLS-forsterking mellom datasentre:

  Når noder kommuniserer over offentlig nett, må du konfigurere fullstendig `peer_ca_cert`, `peer_cert` og `peer_key` i `tls`-seksjonen i `node.nt` for å aktivere toveisk QUIC-autentisering og kryptering mellom noder.

- Direkte skriving til ubehandlet NVMe på Linux:

  Produksjonslagringsnoder kan deklarere ubehandlede blokkdevicestier i `nvme_li` i `obj.nt`.

  Ved første initialisering av en tom ubehandlet disk, må du eksplisitt godkjenne enhetsidentiteten via `--roles obj --init-raw-cluster <32-sifret heksadesimalt kluster-ID> --init-raw-device <major:minor:byteantall>` for å unngå å skrive på feil systemdisk.

## Neste steg

- [Initialisering og påloggingadministrasjon](./init.md): fullfør enhetlig initialisering av alle motorer på klusternodene via `admin_uds` og `anydb init`.
- [PostgreSQL-provisjonering og tillatelser](../pg/provision.md): koble til databasen, administrer flerorganisasjonsressurser, bruk innebygde utvidelser og forespør bruksdata.
- [Objektlagring – provisjonering og utplassering](../storage/provision.md): opprett tilgangsnøkkler og les/skriv objekter via AWS CLI eller SDK.
- [Objektlagring – online skalering og drift](../storage/ops.md): forhåndskontroll, varm skalering, vektbasert trafikkstyring og elegant tømming.
- [Funksjonsruntime – provisjonering og utplassering](../fn/provision.md): utplasser funksjoner, administrer nøkler og konfigurer utløserer.
- [Konfigurasjonsreferanse](./config.md): fullstendig dokumentasjon for alle `.nt`-konfigurasjonsfiler og miljøvariabler.
- [Arkitekturoversikt](../arch/overview.md): Gi deg et innblikk i lagdelt design, multi-tenant-styring og integrasjon mellom lagene (se [Objektlagringslag](../arch/storage.md) og [Relasjonsdatabaselag](../arch/db.md) for detaljer).
