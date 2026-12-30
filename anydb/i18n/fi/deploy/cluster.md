# Tuotantoklusteri

Siirry yksittäisestä koneesta tuotantoklusteriin ilman kuvan vaihtamista tai ulkoisten koordinointikomponenttien käyttöönottoa.

Riittää, että jokaiselle isännälle luodaan [NestedText](https://nestedtext.org/) -konfiguraatiokansio ja sijoitetaan se polulle `/etc/anydb`, jolloin voidaan asettaa kolmen solmun symmetrinen korkean käytettävyyden klusteri tai edelleen jakaa arkkitehtuuri roolien mukaan erilliseen tallennus- ja laskentakerrokseen.

Tuotantoympäristössä tuetaan kahta asennustapaa: Linux-binaarifilin lataaminen GitHubin julkaisuista ja sen hallitseminen systemdillä tai virallisen Docker-kuvan suoraan käyttäminen konttien ajamiseen.

## Binaarin asennus (suositellaan tuotannon bare-metallelle)

Seuraava esimerkki ladataan vastaavan arkkitehtuurin pakkaus GitHubin julkaisuista ja vahvistetaan SHA-256-tiivistelmä. Korvaa `VERSION` kohteena olevaan julkaisunumeroon (esim. `v0.1.0`) ja `ARCH` arvoon `x86_64` tai `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Pakkaus puristetaan yksimittaisesti hakemistoon `anydb/` välttääksesi nykyisen työhakemiston saastumisen. Sisäinen rakenne on seuraava:

- `anydb/anydbd`: Palvelimen pääohjelma
- `anydb/anydb`: Komennonrivasi asiakas ja operointityökalu
- `anydb/conf/`: Oletus-yksikkökonfiguraatiokansio (sisältää `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: systemd-palvelinyksytymalli
- `anydb/LICENSE`: Avoimen lähdekoodin lisenssi

Asenna binaari, konfiguraatiokansio ja systemd-palvelinyksitys järjestelmän poluille ja luo datahakemisto:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Tuotantoympäristössä aseta `ANYDB_POSTGRESQL_PASSWORD`-muuttuja joko polulla `/etc/default/anydb` tai systemd-yläsikirjauksella (`sudo systemctl edit anydb`), jotta salasanaa ei hardkoodattaisi yksytym tiedostoon; juurivuokraajan `adb1`-hallintamerkki hankitaan komennolla `anydb init` ensimmäisen asennuksen jälkeen.

Konfiguraatiotiedostojen kenttien merkitykset ja oletusarvot löytyvät artikkelista [Konfiguraatiotiedoston viite](./config.md).

## Portit ja verkkosuunnittelu

Ulkoisporttien (`5432`, `9000`, `9187`) lisäksi solmujen välisessä QUIC-viestinnässä käytetään kolmea peräkkäistä UDP-porttia, joista `peer_listen` lähtökohtana (oletuksena `9200`–`9202`).

Anna tämä UDP-porttiryhmä läpi klusterin sisäverkon palomuurissa ennen asennusta.

`admin_listen` tarjoaa terveydentarkistukset, valvontaindikaattorit ja hallintaliittymät; tuotantoympäristössä sitoi se sisäverkon tai paikallisen osoitteen välttääksesi suoraa julkista altistumista.

## Aikayksilö 1: Kolmen solmun symmetrinen korkean käytettävyyden klusteri

Oletetaan, että kolme sisäverkon isäntää ovat `10.0.0.1` (solmu 1), `10.0.0.2` (solmu 2) ja `10.0.0.3` (solmu 3), jotka yhdessä muodostavat kolmen kopion todistajapohjaisen konsensusmekanismin ja `2+1` erasure-koodauksen objektipoolin, jolla kestetään yksittäisen solmun lakkaaminen ilman datan menettämistä tai palvelun keskeytymistä。

Luo solmulle 1 konfiguraatiokansio `./conf` ja kirjoita siihen seuraavat neljä tiedostoa:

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

Käytä samoja kansioita solmullä 2 ja 3, muuttaen vain `node.nt`-tiedostossa `node_id`-, `admin_listen`- ja `peer_listen`-arvot solmulle 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) ja solmulle 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Käynnistä palvelu millä tahansa seuraavista tavoista kaikilla isännillä:

Tapa A: Bare metal -systemd-käynnitys

Kopioi konfiguraatio polulle `/etc/anydb`, kirjoita tietokannan salasana polulle `/etc/default/anydb` ja käynnistä:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Voit myös vahvistaa käynnistykomennot suoraan etäalueella:

```sh
anydbd --conf-dir /etc/anydb
```

Tapa B: Docker-kontin käynnitys

Liitä jokaiselle isännälle paikalliset konfiguraatio- ja datahakemistot ja käynnistä kontit isäntäkoneen verkko-tilassa:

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

Kun kaikki kolme solmua on käynnistetty, vahvista solmujen valmiustila ja todistajapohjaisen konsensusmekanismin tila:

Hanki ensin hallintautuudot kertakäyttöisestä juurivuokraajan `adb1`-merkistä solmujen vastauksista ja suorita sitten seuraavat hallintaliittymän kyselyt.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Tällöin data, joka kirjoitetaan minkä tahansa solmun porttiin `5432` tai `9000`, siirtyy automaattisesti solmujen välille jakoreitityksen ja objektitason kautta; liiketoiminnan puolella riittää, että etupäässä liitetään tavallinen L4-kuormanjakaaja yhdenmukaista ulkoista porttia varten.

## Aikayksilö 2: Roolien mukaan jako erilliseen tallennus- ja laskentaklusteriin

Kun liiketoiminnan läpimeno jatkaa kasvuaan, tilallinen tallennus ja tilaton laskentakaulu voidaan asettaa erikseen, jolloin jokainen taso skaalautuu itsenäisesti.

- Erillinen tilaton pöytöliittymä (esim. solmu 4 `10.0.0.4`):

  Poista `node.nt`-tiedostosta paikallinen tallennus ja konsensusmekanismi, jätä vain takapäyn klusteriin osoittava reitityslista, ja sijoita konfiguraatiokansioon ainoastaan `pg.nt` tai `s3.nt`.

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

- Erillinen asynkroninen tiivistyssolmu:

  Konfiguroi `compact.nt` matalakustannus koneelle ja aja `anydbd --roles compact` tai erillinen daemon `anydb-compactd`.

  Siirrä LSM-yhdistäminen ja roska-ahdistus pois online-kyselysolmista.

- Laitoksien välinen kaksisuuntainen TLS-vahvistus:

  Kun solmut välittävät julkista verkkoa yli, `node.nt`-tiedoston `tls`-osioon on määriteltävä täydet `peer_ca_cert`, `peer_cert` ja `peer_key` -arvot, jotta solmujen välinen kaksisuuntainen QUIC-todennus ja salaus aktivoituvat.

- Linux: Raaka NVMe-suora kirjoitus:

  Tuotannon tallennussolmullä voidaan määrittää raakaa lohkolaitetta vastaava polku `obj.nt`-tiedoston `nvme_li`-kentässä.

  Ensimmäistä tyhjää raakalevyä alustettaessa laitteiston identiteetti on vahvistettava komennolla `--roles obj --init-raw-cluster <32-heksadesimaalinen klusteritunnus> --init-raw-device <päälaite:toiselaite:tahtit>`, välttääksesi virheellisen kirjoituksen järjestelmälevylle.

## Seuraavat vaiheet

- [Alustus ja todennustietojen hallinta](./init.md): Suorita kaikkien moottorien yhdensuuntainen alustus klusterin solmujen kautta komennoin `admin_uds` ja `anydb init`.
- [PostgreSQLin aktivoiminen ja oikeudet](../pg/provision.md): Yhdistä tietokantaan, hallitse monijärjestöresursseja, käytä sisäänrakennettuja laajennuksia ja hae käyttötilastoja.
- [Objektitallennuksen aktivoiminen ja asennus](../storage/provision.md): Hae pääsyavaimet ja lue tai kirjoita objekteja AWS CLI- tai SDK-työkaluin.
- [Objektitallennuksen online-laajennus ja operointi](../storage/ops.md): Ennakotarkistus, kuuma laajennus, painotusohjaus ja pehmeä tyhjennys.
- [Funktioruntimin aktivoiminen ja asennus](../fn/provision.md): Asenna funktiot, hallitse avaimia ja konfiguroi laukaisimet.
- [Konfiguraatiotiedoston viite](./config.md): Tutustu kaikkien `.nt`-konfiguraatiotiedostojen ja ympäristömuuttujien täysiin ohjeisiin.
- [Arkitehtuurin yleiskatsaus](../arch/overview.md): Tutustu kerrostettuun suunnitteluun, monivuokralaishallintaan ja tapoihin, joilla eri kerrokset integroidaan (ks. [Objektivarastokerros](../arch/storage.md) ja [Relaatiotietokantakerros](../arch/db.md))
