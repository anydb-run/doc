# Toote cluster

Üleminek ühekohaliselt masinalt toote clusterile, ilma piltide vahetamata ega väliste koordineerimiskomponentide lisamiseta.

Piisab, kui iga müraksikule ette valmistada üks [NestedText](https://nestedtext.org/) konfiguratsioonikaust ja asetada see asukohta `/etc/anydb`, et luua kolme sõlme sümmeetriline kõrge saadavusega cluster või jagada see rollide järgi salvestuse ja arvutuse eraldatud arhitektuuriks.

Toote keskkond toetab kahte paigaldusviisi: Linux binaaripakendi allalaadimine GitHub Releases-est ja andmine systemd haldusse, või ametliku Docker pildi otsene kasutamine kontaineri käitamiseks.

## Binaari paigaldamine (soovitamine toorel tootmasinal)

Allpool toodud näidis laadib GitHub Releases-est vastava arhitektuuri pakendi ning kontrollib SHA-256 digitaalahjali; asendage `VERSION` sihtversiooniga (nt `v0.1.0`) ja `ARCH` väärtusega `x86_64` või `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Pakend lahutatakse ühtse `anydb/` alakausta, et mitte praegust töökorda määrida; sisemine struktuur on järgmine:

- `anydb/anydbd` – serveri peamine programm
- `anydb/anydb` – käsureaklient ja hooldustööriistad
- `anydb/conf/` – vaikimisi ühekohalise konfiguratsioonikaust (sisaldab `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service` – systemd teenuse ühiku mall
- `anydb/LICENSE` – avatud allika litsents

Paigaldage binaarid, konfiguratsioonikaust ja systemd teenuse ühik süsteemiasukohtadele ning looge andmete kaust:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Tootmiskeskkonnas seadke `ANYDB_POSTGRESQL_PASSWORD` läbi `/etc/default/anydb` või systemd ülekirjeldusfaili (`sudo systemctl edit anydb`), vältides parooli otse ühiku faili kodeerimist; juhttenant `adb1` haldustokeni saadakse esmasel paigaldusel läbi `anydb init`.

Iga konfiguratsioonifaili väljade tähendust ja vaikimisi väärtusi leiate [konfiguratsioonifailide viitekäsiraamatust](./config.md).

## Portide ja võrgu planeerimine

Lisaks välisportidele (`5432`, `9000`, `9187`) hõivavad sõlmedevahelised QUIC-suhtlused kolm järjestikust UDP portit, alates `peer_listen`-ist (vaikimisi `9200` kuni `9202`).

Paigaldamisel veenduge, et clusteri sisevõrgu tulemüüris oleks see UDP portide rühm avatud.

`admin_listen` pakub tervisekontrolli, jälgimismääreid ja haldusliideseid; tootesekeskkonnas seotage see sisevõrgu või kohaliku adressile, vältides otse avalikuks internetti.

## Stsenaarium 1: Kolme sõlme sümmeetriline kõrge saadavusega cluster

Eeldame, et kolm sisevõrgu müraksikest on vastavalt `10.0.0.1` (sõlm 1), `10.0.0.2` (sõlm 2) ja `10.0.0.3` (sõlm 3), kes koos moodustavad kolmekopistuse tunnistuskokkuleppe ning `2+1` kustutuskoodi objektpagis, taludes ühe sõlme väljalangemist andmete kaotamata ja teenuse katkemata.

Looge sõlme 1 jaoks konfiguratsioonikaust `./conf` ja kirjutage sinna järgmised neli faili:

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

Sõlmetel 2 ja 3 kasutage sama kausta, muutes ainult `node.nt`-is `node_id`, `admin_listen` ja `peer_listen` väärtused sõlme 2 jaoks (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) ja sõlme 3 jaoks (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Käivitage teenus kolmel müraksiksel ühe allpool toodud meetodiga.

Võimalus A: Toorel masinal systemd käivitamine

Kopeerige konfiguratsioon asukohta `/etc/anydb` ja kirjutage andmebaasi parool asukohta `/etc/default/anydb`, seejärel käivitage:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Käivituskäsku on võimalik ka esiplaanis kontrollida:

```sh
anydbd --conf-dir /etc/anydb
```

Võimalus B: Docker kontaineri käivitamine

Kolmel müraksiksel minge lokaalne konfiguratsioon ja andmete kaust, käivitage kontainer peremärgi võrgurežiimis:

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

Kõik kolm sõlme käivitub, kontrollige sõlmevalmisust ja tunnistuskokkuleppe seisukorda:

Alustage ühekordse juhttenant `adb1` tokeniga haldustunnistuste saamiseks, seejärel teostage järgmised haldusliidse päringud.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Nüüd, kirjutades andmeid mis tahes sõlme `5432` või `9000` portile, edastatakse need automaatselt shardi routingu ja objektipagisi kaudu sõlmede vahel; äri poolel on piisav lisada tavapärane neljanda taseme koormusjaotaja, et pakkuda ühtseid välislülite.

## Stsenaarium 2: Rollide järgi jagatud salvestus-arvutuslahati cluster

Kui läbitulemus kasvab jätkuvalt, on võimalik salvestus olekuga ja arvutus olekuta sisemärgi eraldada, iga kihk laienemisvõime omavahel sõltumatu.

- Sõltumatu olekuta protokollivärav (nt sõlm 4 `10.0.0.4`):

  Suletage `node.nt`-is lokaalset salvestust ja kokkuleppet, jättes ainult tagaklasteri suunaliste tee nimekiri, ja asetage konfiguratsioonikausta ainult `pg.nt` või `s3.nt`.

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

- Sõltumatu asünkroonse tihenduse sõlme:

  Madala maksa müraksiksel seadke `compact.nt` ja käivitage `anydbd --roles compact` või eraldi talvine teenus `anydb-compactd`.

  Viige LSM koonduamise ja prügi koristamise väljapoole online päringusõlmedelt.

- Sümmekeskuste vaheline kahesuunaline TLS tugevdus:

  Sõlmedevaheline üldise internetti suhtlus nõuab, et `node.nt` `tls` jaos oleksid täielikud `peer_ca_cert`, `peer_cert` ja `peer_key`, kasutades sõlmedevahelist kahesuunalist QUIC autentsust ja krüptimist.

- Linux toore NVMe otsene kirjutamine:

  Tootmiskeskkonna salvestussõlmed võivad `obj.nt` `nvme_li` osas teavitada toore ploki seadme teekonda.

  Esimene algatamine tühi toore kett nõuab, et `--roles obj --init-raw-cluster <32-sambaline kuupülitabeli clusteri identifikaator> --init-raw-device <peaseadme number: alaseadme number: baaside arv>` oleks selgitatud seadme identiteet, vältimaks ekslikku kirjutamist süsteemikettale.

## Järgmine samm

- [Algatamine ja ühendusandmete haldus](./init.md): klastri sõlmedel `admin_uds` ja `anydb init` kaudu täieliku üheoleku algatamine.
- [PostgreSQL avamine ja volitused](../pg/provision.md): ühendage andmebaas, haldage mitmeorganisatsiooni ressurse, kasutage sisseehitatud laiendusi ja päringute kasutust.
- [Objektide salvestuse avamine ja paigaldamine](../storage/provision.md): saage ligipääsukoodid ja looge/kirjutage objekte AWS CLI või SDK kaudu.
- [Objektide salvestuse online laiendamine ja hooldus](../storage/ops.md): esmaltkontroll, kuum laiendamine, kaaluga liiklussuunamine ja graatsiline tühjendamine.
- [Funktsioonide ajakirjutuse avamine ja paigaldamine](../fn/provision.md): paigaldage funktsioone, haldage võtmeid ja seadke tsitegerid.
- [Konfiguratsioonifailide viitekäsiraamat](./config.md): leiate kõik `.nt` konfiguratsioonifailide ja keskkonnavariantide täielikud selgitused.
- [Arhitektuuri ülevaade](../arch/overview.md): kihistatud disain, multitenantide haldus ja integreerimise viisid eri kihtidel (vt [objektide salvestuskiht](../arch/storage.md) ja [suhtandbaasi kiht](../arch/db.md)).
