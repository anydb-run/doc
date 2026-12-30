# Produkčný klyaster

Prechod zo samostatného stroja do produkčného klyastera bez potreby výmeny imageov ani zavádzania externých súradiačích zložiek.

Stačí pre každý host pripraviť konfiguračný adresár [NestedText](https://nestedtext.org/) a umiestniť ho do `/etc/anydb`, a je možné nasadiť triuzlový symetrický klyaster vysokej dostupnosti alebo ďalej rozdeliť architektúru na separáciu úložiska a výpočtu podľa rolí.

Produkčné prostredie podporuje súčasne dva spôsoby inštalácie: stiahnutie Linuxového binárneho balíka cez GitHub Releases s prevádzkovaním cez systemd alebo priame spustenie kontajnera z oficiálneho Docker image.

## Inštalácia binárneho balíka (odporúčané pre holé stroje v produkcii)

Nasledujúci príklad stiahne komprimovaný archív pre danú architektúru z GitHub Releases a overí SHA-256 digest; nahraďte `VERSION` cieľovou verziou vydania (napr. `v0.1.0`) a `ARCH` hodnotou `x86_64` alebo `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Archív sa jednotne rozbalí do podadresára `anydb/`, aby sa neznečistil aktuálny pracujúci adresár; vnútorná štruktúra vyzerá takto:

- `anydb/anydbd`: hlavný program serverovej strany
- `anydb/anydb`: príkazový klient a prevádzkové nástroje
- `anydb/conf/`: predvolený konfiguračný adresár pre samostatný stroj (obsahuje `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: predloha service unit pre systemd
- `anydb/LICENSE`: open-source licencia

Nainštalujte binárny balík, konfiguračný adresár a systemd service unit do systémových ciest a vytvorte dátový adresár:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

V produkcii nastavte `ANYDB_POSTGRESQL_PASSWORD` prostredníctvom `/etc/default/anydb` alebo systemd override súboru (`sudo systemctl edit anydb`), aby ste sa vyhli zakódovaniu hesla do súboru unit; administratívny token koreňového prenášača `adb1` získajte po prvom nasadení cez `anydb init`.

Význam a predvolené hodnoty polí jednotlivých konfiguračných súborov nájdete v [Referencii konfiguračných súborov](./config.md).

## Planovanie portov a siete

Okrem vonkajších portov (`5432`, `9000`, `9187`) bude medzuuzlová QUIC komunikácia obsadzovať tri po sebe idúce UDP porty začínajúc od `peer_listen` (predvolane `9200` až `9202`).

Pred nasadením povoľte túto skupinu UDP portov v firewalli vnútornej siete klyastera.

`admin_listen` poskytuje health checky, monitorovacie metriky a správcovské rozhranie; v produkcii viažte na interný alebo lokálny adres a vyhnete sa priamej expozícii do verejnej siete.

## Scénar 1: Triuzlový symetrický klyaster vysokej dostupnosti

Za predpokladu, že tri interné hosty sú `10.0.0.1` (uzol 1), `10.0.0.2` (uzol 2), `10.0.0.3` (uzol 3), spoločne tvoria trojkópiový svedecký konsenzus a `2+1` erorovací kód objektového poolu, pričom znesú výpadok jedného uzla bez straty dát ani prerušenia služby.

Na uzle 1 vytvorte konfiguračný adresár `./conf` a zapíšte nasledujúce štyri súbory:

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

Na uzle 2 a 3 použite rovnaký adresár, pričom v `node.nt` upravte `node_id`, `admin_listen` a `peer_listen` pre uzol 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) a uzol 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Službu spustíte na všetkých troch hostoch jedným z nasledujúcich spôsobov.

Spôsob A: štart cez systemd na holom hardvéri

Skopírujte konfiguráciu do `/etc/anydb`, zapíšte databázové heslo do `/etc/default/anydb` a spustite:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Môžete tiež priamo v popredí overiť príkaz na spustenie:

```sh
anydbd --conf-dir /etc/anydb
```

Spôsob B: štart cez Docker kontajner

Na každom z troch hostov pripojte lokálny konfiguračný a dátový adresár a spustite kontajner v sieti hostovacej (host network mode):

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

Po spustení všetkých troch uzlov overte stav pripravenosti uzlov a stav svedeckého konsenzu:

Najprv z jednorazového tokenu koreňového prenášača `adb1` v odpovedi uzla získajte administratívne poverovacie údaje, potom vykonajte nasledujúce správcovské rozhraní dotazy.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

V tomto bode zápis dát do portu `5432` alebo `9000` ľubovoľného uzla sa automaticky pretrvalí medziuzlove prostredníctvom smerovania štiel a objektovej vrstvy; na obchodnej strane stačí pripojiť bežný load balancer štvrtej vrstvy pre jednotný vonkajší vstup.

## Scénar 2: Klyaster separácie úložiska a výpočtu podľa rolí

Ak sa obchodný prechodový výkon ďalej zvyšuje, možno štatové úložisko a bežštátový výpočtový vstup rozdeliť do samostatného nasadenia, pričom jednotlivé vrstvy sa dajú nezávislo škálovať.

- Samostatná bežštátová protokolová brána (napr. uzol 4 `10.0.0.4`):

  V `node.nt` vypnite lokálne úložisko a konsenzus, ponechajte len zoznam trás smerujúcich do zadnej klyasterovej časti a do konfiguračného adresára umiestnite len `pg.nt` alebo `s3.nt`.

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

- Samostatný asynchrónny kompakčný uzol:

  Na lacnejšom stroji skonfigurujte `compact.nt`, spustite `anydbd --roles compact` alebo samostatný démon `anydb-compactd`.

  Presuňte LSM kompaktovanie a zber odpadu z online dopytových uzlov.

- Obojsmerné TLS posilnenie medzi dátovými centrami:

  Pri medzuuzlovej komunikácii cez verejné siete je nutné v sekcii `tls` v `node.nt` konfigurovať úplné `peer_ca_cert`, `peer_cert` a `peer_key`, aby sa zapol obojsmerné overenie a šifrovanie QUIC medzi uzlami.

- Priamy zápis na holé NVMe pod Linuxom:

  Produkčné úložiskové uzly môžu v `nvme_li` v `obj.nt` deklarováť cestu k holému blokovému zariadeniu.

  Prvotná inicializácia prázdneho holého disku vyžaduje explicitné potvrdenie identity zariadenia cez `--roles obj --init-raw-cluster <32hexidentifikátor_klyastera> --init-raw-device <hlavné_číslo:podčíslo:počet_bajtov>`, aby sa zabránilo omylenému zápisu na systémový disk.

## Ďalšie kroky

- [Inicializácia a správa poverovacích údajov](./init.md): Jednotná inicializácia celého engine na klyasterových uzloch cez `admin_uds` a `anydb init`.
- [Prepojenie a práva PostgreSQL](../pg/provision.md): Pripojenie k databázke, správa viacorganizizačných zdrojov, použitie zabudovaných rozšírení a dotazovanie na používanie.
- [Aktivácia a nasadenie objektového úložiska](../storage/provision.md): Získanie prístupových kľúčov a čítanie/zápis objektov cez AWS CLI alebo SDK.
- [Online rozširovanie a prevádzka objektového úložiska](../storage/ops.md): Predbežná kontrola, horúce rozširovanie, závažnostné smerovanie a plynulé vyprázdnenie.
- [Aktivácia a nasadenie funkčného runtime](../fn/provision.md): Nasadenie funkcií, správa kľúčov a konfigurácia spúšťačov.
- [Referencia konfiguračných súborov](./config.md): Úplný popis všetkých `.nt` konfiguračných súborov a environmentálnych premenných.
- [Prehľad architektúry](../arch/overview.md): Zoznámte sa s vrstveným dizajnom, riadením multi-tenancy a spôsobmi integrácie jednotlivých vrstiev (viac v [Vrstva objektového úložiska](../arch/storage.md) a [Vrstva relačnej databázy](../arch/db.md)).
