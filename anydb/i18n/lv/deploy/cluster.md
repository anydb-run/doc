# Tiešsaistes klasteris

Pārejot no vienas mašinas uz tiešsaistes klasteri, nav nepieciešams mainīt attēlus vai ieviest ārējus saskaņošanas komponentus.

Vienkārši katram serverim sagatavojiet vienu [NestedText](https://nestedtext.org/) konfigurācijas katalogu un novietojiet to `/etc/anydb`, lai izvietotu trīs mezglu simetrisku augstās pieejamības klasteri, vai tālāk sadalītu pēc lomām ar atsevišķu uzglabāšanas un aprēķinu arhitektūru.

Tiešsaistes vide vienlaikus atbalsta divas uzstādošās metodes: lejupielādējiet Linux bināro failu no GitHub Releases un uztveriet to ar systemd, vai tieši izmantojiet oficiālo Docker attēlu konteinera palašanai.

## Binārā faila uzstādīšana (ieteicams tiešsaistes bezservera videi)

Šeit dotais piemērs lejupielādē atbilstošās arhitektūras kompresēto archīvu no GitHub Releases un pārbauda SHA-256 rezekšnu; lūdzu, aizstājiet `VERSION` ar mērķa versijas numuru (piem., `v0.1.0`) un `ARCH` ar `x86_64` vai `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Koprsaspiešamais archīvs tiek atspiešts `anydb/`apakškatalogā, lai netraucētu pašreizējo darba katalogu; iekšējā struktūra ir šāda:

- `anydb/anydbd`: servera galvenā programma
- `anydb/anydb`: komandrinda klients un administrācijas rīki
- `anydb/conf/`: noklusējuma vienas mašinas konfigurācijas katalogs (ietver `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: systemd servisa vienības šablons
- `anydb/LICENSE`: atvērtā avota licence

Uzstādiet bināro failu, konfigurācijas katalogu un systemd servisa vienību sistēmas ceļos un izveidojiet datu katalogu:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Produkcijas vidē iestatiet `ANYDB_POSTGRESQL_PASSWORD` caur `/etc/default/anydb` vai systemd pārklājuma failu (`sudo systemctl edit anydb`), lai izvairītos no paroles iekodēšanas vienības failā; saknes tenanta `adb1` administrācijas tokenis ir jāiegūst pēc sākotnējā izvietojuma ar `anydb init`.

Katra konfigurācijas faila lauku nozīme un noklusējuma vērtības skatīt [Konfigurācijas faila atsauce](./config.md).

## Portu un tīkla plānošana

Papildus ārējiem portiem (`5432`, `9000`, `9187`), mezglu starp QUIC komunikācija aizņem trīs secīgus UDP portus sākot no `peer_listen` (noklusējumā `9200` līdz `9202`).

Pirms izvietojuma atveriet šos UDP portus klastera iekšējā tīkla ugunsmūrī.

`admin_listen` nodrošina veselības pārbaudes, monitoringa metrikas un administrācijas saskarni; tiešsaistes vidē piesaistiet to iekšējam tīklam vai vietējam adresai, lai izvairītos no tiešas publiskā tīkla piekļūšanas.

## Scenārijs 1: trīs mezglu simetriska augstās pieejamības klasteri

Pieņemsim, ka trīs iekšējās tīkla mašīnas ir `10.0.0.1` (mezgls 1), `10.0.0.2` (mezgls 2), `10.0.0.3` (mezgls 3), kopā veidojot trīs repliku kvoruma konsensusu un `2+1` kļūdu izlabojošā koda objektu baseinu, tolerējot viena mezgla atteikušanos bez datu zudumiem un pakalpojuma pārtraukumiem.

Mezglā 1 izveidojiet konfigurācijas katalogu `./conf` un ierakstiet šādus četrus failus:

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

Mezglā 2 un 3 izmantojiet to pašu katalogu, tikai `node.nt` failā mainiet `node_id`, `admin_listen` un `peer_listen` attiecīgi uz mezglā 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) un mezglā 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Trīs mašīnās uzsāciet pakalpojumus kādā no šādām metodēm.

Metode A: bezservera sistēmā ar systemd

Pārkopējiet konfigurāciju uz `/etc/anydb`, ierakstiet datu bāzes paroli `/etc/default/anydb` un uzsāciet pakalpojumu:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Varat arī tieši priekšplānā pārbaudīt uzsākošo komandu:

```sh
anydbd --conf-dir /etc/anydb
```

Metode B: Docker konteinera palaišana

Katras trīs mašīnās pievienojiet lokālo konfigurācijas un datu katalogu un palaišiet konteineru saimnieka tīkla režīmā:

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

Pēc visu trīs mezglu palaišanas, pārbaudiet mezglu gatavības un kvoruma konsensusa stāvokli:

Vispirms no mezgla atbildes izmantojiet vienas reizes saknes tenanta `adb1` tokeni, lai iegūtu administrācijas pieteikumus, tad izpildiet šādus administrācijas saskarnes vaicājumus.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Šajā brīdī, rakstot datus uz jebkura mezgla `5432` vai `9000` portu, tie automātiski tiks saglabāti starp mezgliem caur šārnu maršrutēšanu un objektu slāni; biznesas pusē, pievienojot standarta četrslāņu slodzes līderu priekšpusē, var piedāvāt vienotu izeju.

## Scenārijs 2: sadalīšana pēc lomām ar atsevišķu uzglabāšanas un aprēķinu klasteri

Kad biznesas caurlaidspēja turpina augt, var atsevišķi izvietot stāvokļa uzglabāšanas un bezstāvokļa aprēķinu ieņēmumu slāņus, katru no tiem neatkarīgi mērojot.

- Atsevišķi bezstāvokļa protokola vārti (piemēram, mezgls 4 `10.0.0.4`):

  Slēdziet lokālo uzglabāšanu un konsensusu `node.nt` failā, atstājiet tikai maršruta sarakstu, kas norāda uz aizmugures klasteri, un konfigurācijas katalogā novietojiet tikai `pg.nt` vai `s3.nt`.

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

- Atsevišķi asinhronās kompakšanas mezgli:

  Zemām izmaksu mašīnās iestatiet `compact.nt` un palaišiet `anydbd --roles compact` vai atsevišķo daemonu `anydb-compactd`.

  Pārceliet LSM saplūšanu un atkritu apstrādi ārpus tiešsaistes vaicājumu mezgliem.

- Starpservisu divvirzienu TLS pastiprinājums:

  Kad mezgli komunikē pa publisko tīklam, `node.nt` faila `tls` sadaļā ir jāiestata pilns `peer_ca_cert`, `peer_cert` un `peer_key`, lai aktivizētu mezglu starp QUIC divvirzienu autentifikāciju un šifrēšanu.

- Linux kruto NVMe tiešraikstīšana:

  Produkcijas uzglabāšanas mezgli `obj.nt` faila `nvme_li` laukā var deklarēt kruto bloku ierīces ceļu.

  Pirmajā reizē inicializējot tukšu kruto disku, ar `--roles obj --init-raw-cluster <32 sešpadsmitiekas ciparu klastera identifikators> --init-raw-device <galvenā ierīce:apakšierīce:baiti>` ir jāapstiprina ierīces identitāte, lai izvairītos no kļūdaina rakstīšanas sistēmas diskam.

## Nākamie soļi

- [Inicializācija un pieteikumu pārvaldība](./init.md): klastera mezglos, izmantojot `admin_uds` un `anydb init`, pabeidziet visu motoru vienoto inicializāciju.
- [PostgreSQL izveide un tiesības](../pg/provision.md): savienojiet ar datu bāzi, pārvaldiet daudzu organizāciju resursus, izmantojiet iebūvētos paplašinājumus un piekļūstiet izmantošanas datiem.
- [Objektu uzglabāšanas izveide un izvietojums](../storage/provision.md): iegūstiet piekļuves atslēgas un lasiet/rakstiet objektus ar AWS CLI vai SDK.
- [Objektu uzglabāšanas tiešsaistes paplašināšana un administrācija](../storage/ops.md): iepriekšējās pārbaudes, karotā paplašināšana, svara balstīta trafika pārliešana un mīksta iztukšošanās.
- [Funkciju runtime izveide un izvietojums](../fn/provision.md): izvietojiet funkcijas, pārvaldiet atslēgas un iestatiet trigerus.
- [Konfigurācijas faila atsauce](./config.md): apskatiet visu `.nt` konfigurācijas failu un apkārtējās vides mainīgo pilno aprakstu.
- [Arhitektūras pārskats](../arch/overview.md)：Izpratiet slāņu arhitektūru, daudztenanta pārvaldību un integrācijas veidus starp slāņiem（skatīt arī [objektu krātuves slānis](../arch/storage.md) un [attiecību datubāzu slānis](../arch/db.md)）。
