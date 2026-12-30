# Funksioruntime ja laajennuspalvelut

Objektivaraston ja suhteellisen tietokannan pohjalle AnyDB on rakentanut samassa prosessissa serverless-funktioiden runtimein, hajautetut ajastetyöt sekä verkkosivustojen backendissä yleensä käytettävän viestinnän ja domainin perusinfrastruktuurin.

## Serverless-funktioiden runtime-kerros

Cloudflaren avoimen lähdekoodin [workerd](https://github.com/cloudflare/workerd) -moottori on integroitu serverless-funktioiden runtimeksi. Se tukee JavaScriptin ja WebAssemblyn suorittamista suoraan, joten agentit ja kehittäjät voivat sijoittaa liiketoimintalogiikan suoraan datan viereen.

- Suora yhteys tietokantaan, objektivarastoon ja sähköpostiin samassa prosessissa:

  Funktiot ajetaan AnyDB:n samassa palveluarkkitehtuurissa, ja sisäänrakennetut sitoumat antavat suoran pääsyn organisaation tietokantaan (luku-only tai luku-ja-kirjoitus), objektivarastoon ja sähköpostilähetykseen.

  Liiketoimintakoodi ei enää vaadi ulkoisten yhteydenmerkkijonojen ja kolmansien osien API-avaimien kokoamista, mikä poistaa lisäviiveen, joka syntyy ulkoisten verkon porttien ohi kulkevissa pyynnöissä.

  Samalla saatavilla salausavainhallinta, standardi `fetch`-pyyntö ja lähtevän liikenteen verkkostrategiakontrolli.

- Atomiset julkaisut ja transaktiotapahtumien laukaisut:

  Koodipaketit julkaistaan ja vaihdetaan atomisesti versioluettelon mukaisesti, ja deployauksen yhteydessä liitettyjen ajastettujen tehtävien asetukset synkronoidaan automaattisesti.

  Sisäänrakennettu tietokannan transaktiolähtepostilaatikon perustama tapahtumalaukaisumekanismi: liiketoiminnan kirjoittaessa tietokantaan laukaisutapahtuma rekisteröidään samassa transaktiossa, mikä varmistaa, että datan commitin ja funktion laukaisun välinen yhdenmukaisuus on tarkka. Toimitusvirheet toistetaan automaattisesti eksponentiaalisella takaiskuella.

- Monivuokraajaeristys ja resurssirajoitukset:

  Suoritetaan V8-eristysyksikössä, jolloin samanaikaisten instanssien määrä rajoitetaan suoritustyyppeittäin, ja yksittäiselle instanssille asetetaan muistiraja (oletus 64 Mt) sekä yhteen suoritukseen aikaraja (oletus 30 s), jotta virheelliset skriptit eivät kaada solmua.

## Ajastettujen tehtävien kerros

Hajautetun avain-arvo-pohjan päälle rakennettu yhtenäinen ajoituskerroso, jossa yksi moottori kattaa sekä tietokannan ajoitetut tehtävät että serverless-funktioiden ajoitettu herättäminen ilman erillistä ulkoista ajoituspäätettä.

- `pg_cron`-yhteensopivuus ja cross-palveluajointi:

  Tietokannan sisäinen `pg_cron` 1.6 -yhteensopivuus: ajoitetut ja kertaluonteiset tehtävät hallitaan standardilla SQL:llä, ja suoritushistoriaa voi kyselyttää.

  Sama ajoitusmoottori voi myös laukaista serverless-funktiota tapahtumavirtaa mukaan lukien suoraan aikataulun mukaisesti. Sopii esimerkiksi säännölliseen datapuhdistukseen, ajoituksiin perustuviin raporteihin ja agenttien ajoitettuun herättämiseen.

- Hajautettu uudelleentekojen estäminen ja itsekorjaus:

  Ajoitusolkeus tallennetaan pysyvästi hajautettuun avain-arvo-shard-pohjaan. Shardin epoch fence -mekanismi ja tehtävän vuokrasopimus (oletus 30 s) varmistavat, että suoritukset claimataan oikein.

  Jokainen erääntynyt tehtävä varataan vain kerran laillisesta primäärisolmusta samassa ajankohdassa. Jos suoritussolmu kaatuu kesken, vuokra raukeaa ja toinen solmu ottaa tehtävän automaattisesti. Tällöin ei jäädy suorittamatta eikä toisteta.

- Tapahtumapohjainen herätys ja samanaikaisuuskontrolli:

  Ajoitussilmukka nukkuu ja herää tarkasti varhaisimman erääntymisajan mukaisesti ja reagoi välittömästi, kun uusi tehtävä kirjoitetaan tai shardit vaihtuvat, jolloin vältetään korkean aaltorajan tyhjapyörähdyksen CPU-häviö. Samalla yhdelle solmulle asetetaan yläraja samanaikaisten suoritusten määrälle, ettei massalausaisuus kaada alavirtaan.

## Sähköposti, sertifikaatit ja domainresoluusio

Skenaariossa "käynnistä täydellinen verkkosivu yhdellä lauseella" voi tarvittaessa aktivoita täydentämään backendin yleisesti käytettyjen verkon ja viestinnän perusinfrastruktuurin, jaettuna samassa tallennus- ja monivuokraaja-oikeusjärjestelmässä:

- Sähköpostipalvelu: aktivoidaan tarpeen mukaan sekä sisäänpäin että ulospäin ja tukee serverless-funktioiden kanssa sähköpostin käsittelyä.
- Sertifikaattien automaattinen haku: hallinnoi, tallenna ja levitä domainien TLS-sertifikaatit keskitetysti, jotta monien domainien HTTPS-hallinnointi helpottuu.
- Autoritatiivinen domainresoluusio: sisäänrakennettu UDP/TCP -pohjainen autoritatiivinen DNS-palvelu, joka yhdessä tietokannan ja objektivaraston kanssa mahdollistaa loppupäähän saakka verkkosivuston hostauksen.

## Seuraavat vaiheet

- [Arkkitehtuurin yleiskuvaus](./overview.md): tarkastele kerrosluokitus, monivuokraaja-hallinnointi ja kerrosten välinen integrointi.
- [Kehitysympäristö](../deploy/dev.md): käynnistä nopeasti Dockerilla yhden solmun demo.
- [Konfiguraatiotiedostojen viite](../deploy/config.md): katso `worker.nt`, `cron.nt`, `mail.nt` ja `dns.nt` asetukset.
- [Funksioruntimen aktivointi ja deployaus](../fn/provision.md): julkaise funktioita, määritä ajoitukset ja hallitse avaimia.
- [Domainresoluusio](../dns/provision.md): autoritatiiviset alueet, rekordit ja dynaamisesti generoidut rekordit.
- [Sertifikaattien automaatio](../cert/provision.md): automaattinen myöntäminen, uudelleenvarmistus ja restartittoman kuuman latauksen tuki.
- [Sähköpostipalvelu](../mail/provision.md): aktivoi sähköpostipalvelu, domainin varmistus ja reititys-asetukset.
