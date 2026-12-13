# AnyDB:n kontissa toteutettu käyttöönotto ja kuvien julkaisu

Tarjoamme AnyDB:lle moniarkkitehtuurisia konttikuvia, paikallisen esittelyorkestraatioklusterin sekä julkisen verkon julkaisutyökaluja.

Kuvat perustuvat minimaaliseen dynaamiseen ajonaikaympäristöön, joka yhdistää kompaktin koon ja ulkoisen laajennettavuuden. Ne ovat heti käyttövalmiita yhdistettäväksi TiKV-klustereihin PostgreSQL-, MariaDB- ja Valkey-protokollien palveluja varten.

## Hakemistorakenne

- `.dockerignore`: Käännösympäristön valkoluettelo, joka sallii vain käännöstuotteet ja oletusmäärityshakemiston
- `.env`: Esittelyorkestraation oletuskuvien tunnisteet sekä isäntäkoneen kartoitettavien porttien ympäristömuuttujat
- `Dockerfile`: Kevyt ajonaikakuvan määritelmä moniarkkitehtuuristen tuotteiden pakkaamista varten
- `Dockerfile.source`: Itsenäinen monivaiheinen lähdekoodin käännösmääritelmä ilman käänteiskääntämisympäristöä
- `dist.js`: Bun-pohjainen skripti moniarkkitehttuuriseen kääntämiseen ja julkiseen arkistoon lähettämiseen
- `docker-compose.yml`: Yhden solmun esittelyklusterin orkestraatiotiedosto, jossa kestoaineistohakemisto liitetään erikseen
- `conf/anydb.nt`: Kontin pääpalvelun määritysmallipohja, joka yhdistyy oletusarvoisesti samassa verkossa olevaan PD-solmuun
- `conf/pd.toml`: Yhden kopion PD-palvelun määritys
- `conf/tikv.toml`: TiKV-tallennuksen määritys, jossa toisen sukupolven käyttöliittymä ja TTL ovat käytössä

## Kuvavalinta ja käännösstrategia

- Ajonaikaperustana käytetään [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) -kuvan epäetuoikeutettua versiota, jossa säilytetään vain minimaaliset dynaamiset ajonaikakirjastot ja varmenteet, ja komentotulkki sekä pakettienhallinta on poistettu. Näin kokoa pienennetään, mutta dynaaminen ulkoisten PostgreSQL-laajennusten lataus on säilytetty.
- Käännösvaiheessa käytetään täydellistä linkitysoptimointia, yhden käännysyksikön mallia, poikkeusten välitöntä keskeyttämistä sekä symbolien karsimista. Isäntäkoneella tuotetaan käänteiskäännöksellä kaksiarkkitehttuurinen suoritettava tiedosto, joka asennetaan suoraan peruskuvaan.
- Suorittimen ohjeistopohjan suhteen työpöytä- ja palvelinalustoilla vaaditaan AVX2- ja AES-ohjekokonaisuuksien tuki, kun taas sulautetuissa ja korkeatiheyksissä palvelinalustoissa vaaditaan laajennettujen salaus- ja vektoriohjeiden tuki.

## Esittelyklusterin käynnistäminen

Seuraava orkestraatio käynnistää samanaikaisesti metatietojen ajoitusolmun, hajautetun avain-arvotallennusolmun sekä pääpalvelun ja liittää kestoaineistohakemiston suoraan isäntäkoneen työhakemistoon, jolloin levykirjoitukset on helppo tarkkailla ja tila säilyy kontin uudelleenrakennuksen jälkeen.

1. Luodaan isäntäkoneelle kestoaineiston liitoshakemisto ja käynnistetään klusteri taustaprosessina:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Isäntäkoneen ja kontin tietovolyymien kartoitus on seuraava:

- `./data/pd` liitetään ajoitusolmun `/pd-data`-hakemistoon, jotta kl
- `./data/tikv` liitetään tallennussolmuhun `/tikv-data`, ja sitä käytetään alustan avain–arvo- ja lokitietojen pitkäaikaiseen tallentamiseen

3. Tarkista klausterin terveydentila ja sisäänrakennetut seurantapisteet:

```bash
# Tarkista konttien suoritus- ja terveysseurannan tila
docker compose ps

# Suorita sisäänrakennettu diagnostiikkatyökalu ja tarkista metatietosolmun, tallennusmoottorin ja protokollakuunteluiden yhteyskyky
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Käytä hallintapääteen terveys- ja eläväisyysseurannan pisteitä
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Yhdistä eri protokollakuunteluportteihin luku- ja kirjoitusharjoittelua varten:

```bash
# Yhdistä PostgreSQL-protokollan porttiin
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Yhdistä MariaDB-protokollan porttiin
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Yhdistä Valkey-protokollan porttiin
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Tarkista pitkäaikaistallennushakemisto sekä pysäytä ja nollaa tiedot:

```bash
# Tarkista isäntäkoneelle liitetyn hakemiston pitkäaikaisesti tallennetut tiedostot
ls -lh data/tikv data/pd

# Pysäytä ja irrota vain kontti; säilytä isäntäkoneen levytiedot seuraavaa palautusta varten
docker compose down

# Tyhjennä paikallinen tietohakemisto, kun klausteri on alustettava kokonaan uudelleen
rm -rf data/pd data/tikv
```

Jos isäntäkoneella on käytössä erikseen nimetty daemonin konteksti, liitä `--context`-parametri tai vie vastaava ympäristömuuttuja ennen orkestraatiokomennon suorittamista.

## Käännä ja julkaise julkiseen verkkoon

### Ympäristövaatimukset

- Julkaisuskriptin suorittamiseen vaadittava Bun-suoritusympäristö
- Työkaluketjun määritys tietyn version nightly-Rust-kääntäjälle ja standardikirjaston lähdekoodikomponenteille
- Zig ja rakentamisen kääre ristikkäiskäännöstä eri arkkitehtuureille
- Konttimotorin ympäristö, jossa kohdeyleisen kuvasäilytyspaikan tunnistautuminen on jo suoritettu

### Yhden painalluksen julkaisuprosessi

Kun siirryt konttihakemistoon, voit tarvittaessa suorittaa esikatselun, varsinaisen julkisen lähetyksen tai paikallisen yhden arkkitehtuurin tarkistuksen:

```bash
cd anydb/docker/anydb

# Esikatsele tunnistettu konteksti, säilytyspaikan nimi, versiotunnus ja suoritettavien komentojen järjestys
./dist.js --dry-run

# Ristikkäiskäännä kaksiarvitehtuuriset tuotteet, luo sekamansetin kuva ja lähetä se julkiseen säilytyspaikkaan
./dist.js

# Rakenna vain paikallisesti nykyisen arkkitehtuurin kuva tarkistusta varten; älä lähetä sitä julkiseen verkkoon
./dist.js --no-push --platforms linux/arm64
```

Yleisten skriptivalintojen selitykset:

- `--image`: Korvaa kohdekuvasäilytyspaikan nimen; jos argumenttia ei ole annettu, luetaan ensin ympäristömuuttujaa tai kirjautuneen käyttäjän oletussäilytyspaikkaa
- `--tag`: Lisää määrätyn julkaisun kuvatunniste; oletusarvoisesti julkaistaan samanaikaisesti version tunniste, versio-ja-commit-yhteenveto-tunniste sekä oletusarvoinen uusin tunniste
- `--platforms`: Korvaa kohderakennusplatformien luettelon; oletusarvoisesti mukana yleiset henkilökohtaisten tietokoneiden ja pilvipalvelimien suoritinarkkitehtuurit
- `--glibc`: Korvaa kohdeperuskirjaston vähimmäisyleensopivuusversion liitteeksi
- `--context`: Määritä eksplisiittisesti konttimotorin kontekstin nimi; jos argumenttia ei ole annettu, elävät solmut havaitaan automaattisesti yksi kerrallaan
- `--builder`: Korvaa moniarkkitehttuurisen rakentajan instanssin nimen
- `--skip-build`: Ohita kääntäjän rakennusvaihe ja käytä suoraan paikallisessa kohdehakemistossa jo olevia julkaisutuotteita uudelleenpakkaukseen
- `--no-push`: Poista julkisen verkkoon lähettäminen käytöstä; yhden platformin rakennus tallennetaan suoraan paikalliseen kuvalainastoon
- `--dry-run`: Tulosta vain analyysitulokset ja komennotoimeksianto; älä käynnistä varsinaista kääntämistä tai kuvan lähetystä

### Itsenäinen monivaiherakennus lähdekoodista

Jatkuvan integraation ympäristössä, jossa ristikkäiskääntäjiä ei ole esiasennettu, voi suorittaa koodityöalueen juurihakemistossa standardin mukaisen monivaiheisen kuvaustiedoston pakkaamisen ja lähetyksen

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
