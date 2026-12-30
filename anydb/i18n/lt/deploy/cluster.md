# Produkcijos klasteris

Perėjimas nuo vieno serverio prie produkcijos klasterio — be vaizdų keitimo ar išorinių koordinavimo komponentų įvedimo.

Tereikia kiekvienam serveriui paruošti [NestedText](https://nestedtext.org/) konfigūracijos katalogą ir jį įdėti į `/etc/anydb`, kad galėtumėte išdiegti trijų mazgų simetrišką aukšto pasiekiamumo klasterį arba toliau suskaidyti pagal vaidmenis į atskirą laikymo ir skaičiavimo architektūrą.

Produkcijos aplinka palaiko du diegimo būdus: atsisiųsti Linux binarinius paketus per GitHub Releases ir pavesti valdymui systemd, arba tiesiogiai naudoti oficialų Docker vaizdą konteineriui paleisti.

## Binarinio failo diegimas (rekomenduojama fiziniam serveriui)

Pateiktyje pavyzdyje iš GitHub Releases atsisiunčiama atitinkamos architektyro suspaustas archyvas ir patikrinama SHA-256 santrauka; pakeiskite `VERSION` į norimą leidimo versijos numerį (pvz., `v0.1.0`), o `ARCH` pakeiskite į `x86_64` arba `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Spaustas archyvas vienodai išpakuojamas į `anydb/` pokatalogą, kad būtų išvengta esamo darbo katalogo teršimo; vidinė struktūra:

- `anydb/anydbd`: serverio pagrindinė programa
- `anydb/anydb`: komandinės eilutės klientas ir eksploatavimo įrankiai
- `anydb/conf/`: numatytasis vieno serverio konfigūracijos katalogas (su `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: systemd paslaugos elemento šablonas
- `anydb/LICENSE`: atvirojo kodo licencija

Įdiekite binarinį failą, konfigūracijos katalogą ir systemd paslaugos elementą sistemos keliuose, ir sukurkite duomenų katalogą:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Produkcijos aplinkoje nustatykite `ANYDB_POSTGRESQL_PASSWORD` per `/etc/default/anydb` arba systemd perrašymo failą (`sudo systemctl edit anydb`), kad išvengtumėte slaptažodžio kietai įkodavimo į elemento failą; šakninio nuomininko `adb1` administravimo žetoną gauti po pirmojo diegimo per `anydb init`.

Kiekvieno konfigūracijos failo laukų reikšmes ir numatytąsias reikšmes žr. [Konfigūracijos failų referencinis žodynas](./config.md).

## Prievadų ir tinklo planas

Be išorinių prievadų (`5432`, `9000`, `9187`), tarpmazginis QUIC ryšys užima tris paeili eisiančius UDP prievadus, pradedant nuo `peer_listen` (numatyta `9200` iki `9202`).

Prieš diegiant klasterio vidinio tinklo ugniakare atidarykite šiuos UDP prievadus.

`admin_listen` teikia sveikatos patikras, stebėjimo matavimus ir valdymo sąsajas; produkcijos aplinkoje prisirkite vidinio tinklo arba vietinį adresą, kad išvengtumėte tiesioginio viešojo tinklo prieigos.

## Scenarijus 1: Trijų mazgų simetriškas aukšto pasiekiamumo klasteris

Tarkime, kad trys vidinio tinklo serveriai yra atitinkamai `10.0.0.1` (mazgas 1), `10.0.0.2` (mazgas 2), `10.0.0.3` (mazgas 3), kurie kartu sudaro trijų kopijų liudijo konsensusą ir `2+1` klaidų korekcijos kodo objekto baseiną, toleruojant vieno mazgo gedimą be duomenų praradimo ar paslaugos nutrūkimo.

Mazge 1 sukūrkite konfigūracijos katalogą `./conf` ir įrašykite šiuos keturis failus:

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

Mazguose 2 ir 3 naudokite tą patį katalogą, keisdami tik `node.nt` failo `node_id`, `admin_listen` ir `peer_listen` atitinkamai mazgams 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) ir 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Paslauga paleidžiama bet kuriu iš šių būdų ant trijų serverių.

Būdas A: Fizinio serverio systemd paleidimas

Konfigūraciją nukopijuokite į `/etc/anydb`, į `/etc/default/anydb` įrašykite duomenų bazės slaptažodį ir paleiskite:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Taip pat galima tiesiogiai pirmame fone patikrinti paleidimo komandą:

```sh
anydbd --conf-dir /etc/anydb
```

Būdas B: Docker konteinerio paleidimas

Ant trijų serverių atskirai prijunkite vietinius konfigūracijos ir duomenų katalogus, konteinerį paleiskite šeimininko tinklo režimu:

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

Visiems trims mazgams paleidus, patikrinkite mazgų paregimo būseną ir liudijo konsensuso būseną:

Iš mazgo atsakymo vienkartiniu šakninio nuomininko `adb1` žetonu gauti administravimo kredencialus, tada vykdykite šiuos administravimo sąsajos užklausas.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Rašant duomenis į bet kurio mazgo `5432` arba `9000` prievadą, tarpmazginis užsakymas automatiškai atliekamas per fragmentavimo maršrutinizavimą ir objektų sluoksnį; verslo pusėje priekyje pakanka prijungti įprastą keturtojo lygio išteklių balansuotoją, kad būtų pateikiamas vieningas išorinis įėjimas.

## Scenarijus 2: Pagal vaidmenis suskaidytas laikymo ir skaičiavimo atskyrimas

Kai verslo naša toliau auga, galima būsenos laikymą ir be būsenos skaičiavimo įėjimą išdiegti atskirai, kiekvienam sluoksniui nepriklausomai keičiant talpą.

- Atskiras be būsenos protokolo vartai (pvz., mazgas 4 `10.0.0.4`):

  Faile `node.nt` išjunkite vietinį laikymą ir konsensusą, palikite tik maršrutų sąrašą, nukreiptą į galinį klasterį, ir konfigūracijos kataloge įdėkite tik `pg.nt` arba `s3.nt`.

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

- Atskiras asinchroninis suplotinimo mazgas:

  Žemo kainos mašinoje sukonfigūruokite `compact.nt`, paleidžiama `anydbd --roles compact` arba atskiras fona procesas `anydb-compactd`.

  LSM sujungimą ir šlamšto surinkimą perkelti iš tiesioginių užklausų mazgų.

- Tarp duomenų centrų dvi krypties TLS sustiprinimas:

  Mazgams bendraujant per viešąjį tinklą, privaloma `node.nt` failo `tls` skyriuje sukonfigūruoti pilnus `peer_ca_cert`, `peer_cert` ir `peer_key`, norint įgyvendinti tarpmazginį dvi krypties QUIC patikrinimą ir šifravimą.

- Linux neapdoroto NVMe tiesioginis užrašymas:

  Produkcijos duomenų saugyklos mazgai gali deklaruoti neapdoroto blokinio įrenginio kelią `obj.nt` failo `nvme_li` lauke.

  Pirmą kartą inicijuojant tuščią neapdorotą diską, privaloma per `--roles obj --init-raw-cluster <32 skaitmenų šešimtaikų klasterio identifikatorius> --init-raw-device <pagrindinis:antrinis:baitynas>` aiškiai patvirtinti įrenginio tapatybę, kad išvengtumėte atsitiktinio sistemos disko užrašymo.

## Toliau

- [Inicijavimas ir kredencialų valdymas](./init.md): klasterio mazguose per `admin_uds` ir `anydb init` užbaigti visų variklių vieningas inicijavimas.
- [PostgreSQL suteikimas ir leidimai](../pg/provision.md): prisijungti prie duomenų bazės, valdyti daugelio organizacijų išteklius, naudoti įterptus plėtinius ir užklausos naudojimą.
- [Objektų saugyklos suteikimas ir diegimas](../storage/provision.md): gauti prieigos raktus ir skaityti/rašyti objektus per AWS CLI arba SDK.
- [Objektų saugyklos tiesioginis didinimas ir eksploatavimas](../storage/ops.md): prevakinimas, karštasis didinimas, svorio srauto valdymas ir gražus ištuštinimas.
- [Funkcijų vykdytojo suteikimas ir diegimas](../fn/provision.md): funkcijų diegimas, raktų valdymas ir trigerių konfigūravimas.
- [Konfigūracijos failų referencinis žodynas](./config.md): išsamus visų `.nt` konfigūracijos failų ir aplinkos kintamųjų aprašymas.
- [Architektūros apžvalga](../arch/overview.md): susipažinkite su sluoksnių projektavimu, daugiabučio valdymu ir sluoksnių integravimo būdais (žr. [Objektų saugyklos sluoksnis](../arch/storage.md) ir [Reliacinių duomenų bazės sluoksnis](../arch/db.md)).
