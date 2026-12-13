# AnyDB-säiliökuvausten rakentaminen ja julkaiseminen julkisilla palvelimilla

Tarjoaa AnyDB:lle moniarkkitehttuuriset säiliökuvausmääritelmät, peruspalvelujen määritykset sekä automaattiset käännös- ja julkaisutyökalut.

Kuvaus on pakattu minimaalisen dynaamisen ajonaikaisen pohjan päälle, pienentäen kokoa mutta säilyttäen kyvyn ladata ulkoisia laajennusmoduuleja dynaamisesti. Se on heti käyttövalmis yhdistettäväksi hajautettuun avainarvo-tallennusklusteriin ja tarjoaa yhteensopivien protokollien palveluja.

## Hakemistorakenne

- `.dockerignore`: Rakennusympäristön valkoluettelo, joka sallii vain ristikkäiskäännöstuotokset ja oletusmäärityshakemiston
- `Dockerfile`: Kevyt ajonaikakuvan määritelmä moniarkkitehtuuristen tuotteiden pakkaamista varten
- `Dockerfile.source`: Itsenäinen monivaiheinen lähdekoodin käännösmääritelmä ilman käänteiskääntämisympäristöä
- `dist.js`: Bun-pohjainen skripti moniarkkitehttuuriseen kääntämiseen, julkisen arkiston julkaisemiseen ja esittelysivun synkronointiin
- `conf/anydb.nt`: Kuvaan pakattu oletusmalli palvelinmäärityksille

## Säiliöklusterin nopea käynnistys

Päivittäinen käyttö, esittelyjen orkestrointi sekä hallintakonsolia sisältävä paikallinen yhden komennon kehitysympäristö on siirretty omaan alirepositorioonsa. Kloonaa suoraan tämä käyttöönotto-repositorio käynnistämistä varten:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Käynnistä kevyt esittelyklusteri (levittää automaattisesti ./data/pd:n ja ./data/tikv:n)
mkdir -p data/pd data/tikv
docker compose up -d

# Tai käytä yhden komennon kehitys- ja vianmääritysskriptiä käynnistääksesi täyden paikallisen ympäristön sisäänrakennetulla konsolilla
cd dev && ./up.js
```

Jos GitHubiin ei pääse käsiksi, kloonaukseen voi käyttää AtomGit-osoitetta: `https://atomgit.com/anydb/docker.git`. Lisätietoja hakemistoista ja vaihtoehdoista on [säiliön käyttöönotto-repositoriossa](https://github.com/anydb-run/docker).

## Kuvavalinta ja käännösstrategia

- Ajonaikaisena pohjana käytetään [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) -kuvan etuoikeudetonta muunnelmaa, joka sisältää vain vähimmäismäärän ajonaikaisia kirjastoja ja varmenteita, poistaa komentotulkitsijat ja pakettihallinnan, mutta säilyttää kyvyn ladata ulkoisia laajennuksia dynaamisesti
- Käännösvaiheessa käytetään täydellistä linkitysoptimointia, yhden käännysyksikön mallia, poikkeusten välitöntä keskeyttämistä sekä symbolien karsimista. Isäntäkoneella tuotetaan käänteiskäännöksellä kaksiarkkitehttuurinen suoritettava tiedosto, joka asennetaan suoraan peruskuvaan.
- Suorittimen ohjeistopohjan suhteen työpöytä- ja palvelinalustoilla vaaditaan AVX2- ja AES-ohjekokonaisuuksien tuki, kun taas sulautetuissa ja korkeatiheyksissä palvelinalustoissa vaaditaan laajennettujen salaus- ja vektoriohjeiden tuki.

## Käännä ja julkaise julkiseen verkkoon

### Ympäristövaatimukset

- Julkaisuskriptin suorittamiseen vaadittava Bun-suoritusympäristö
- Työkaluketjun määritys tietyn version nightly-Rust-kääntäjälle ja standardikirjaston lähdekoodikomponenteille
- Zig ja rakentamisen kääre ristikkäiskäännöstä eri arkkitehtuureille
- Konttimotorin ympäristö, jossa kohdeyleisen kuvasäilytyspaikan tunnistautuminen on jo suoritettu

### Yhden painalluksen julkaisuprosessi

Kun siirryt kuvan pakkaushakemistoon, voit suorittaa tarvittaessa esikatselun, julkisen julkaisun, pelkän esittelysivun päivityksen tai paikallisen yksiarkkitehttuurisen testauksen:

```bash
cd anydb/docker/anydb

# Esikatsele tunnistettu konteksti, säilytyspaikan nimi, versiotunnus ja suoritettavien komentojen järjestys
./dist.js --dry-run

# Käännä ristikkäisesti kahden arkkitehtuurin tuotteet, luo monen luettelon kuva, julkaise se julkisessa arkistossa ja synkronoi englanninkielinen esittelysivu
./dist.js

# Synkronoi vain arkiston englanninkielinen esittelysivu Docker Hubiin ilman kuvan kääntämistä tai julkaisemista
./dist.js --readme-only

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
- `--readme`: Määrittää eksplisiittisesti Docker Hub-arkiston esittelysivun päivitykseen käytettävän asiakirjan polun (oletuksena käytetään ensin käyttöönotto-repositorion juurihakemiston asiakirjaa; rajan ylittäessä palautetaan sisäänrakennettu pelkästään englanninkielinen lähdeasiakirja)
- `--readme-only`: Synkronoi ja päivitä vain Docker Hub-arkiston esittelysivu ohittaen kääntämisen ja kuvan julkaisemisen
- `--no-readme`: Ohita Docker Hub-arkiston esittelysivun synkronointi kuvan julkaisemisen jälkeen
- `--dry-run`: Tulosta vain analyysitulokset ja komennotoimeksianto; älä käynnistä varsinaista kääntämistä tai kuvan lähetystä

### Itsenäinen monivaiherakennus lähdekoodista

Jatkuvan integraation ympäristössä, jossa ristikkäiskääntäjiä ei ole esiasennettu, pakkaus ja julkaisu voidaan suorittaa pääkoodityötilan juurihakemistossa käyttämällä standardia monivaiheista määrittelytiedostoa:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
