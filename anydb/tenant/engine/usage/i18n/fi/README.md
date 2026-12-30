# anydb_usage

Erilaisten organisaatioiden CPU-aika ja tallennustilan muutokset kirjoitetaan erämittaisina TiKV:aan. Etupyyntö luovuttaa vain lisäykset paikalliseen jonoon. PostgreSQL- ja Valkey-palvelut käyttävät `UsageReceiver::into_metered`-menetelmää, joka kirjoittaa vain laskutustarkkaustiedot ja toimituksen edistymisen. Kirjautumisroolit, verkkoliikenne, lukujärjestelyt ja muut diagnostiset mittarit säilytetään hallintapäätepään muistivaruissa.

## CPU:n kokoaminen käyttäjän mukaan

Kumuloi todelliset viereiden CPU-nanosekunnit organisaation, moottorin, tietokantainstanssin, UTC-tunnin ja tietokantakäyttäjätunnuksen mukaan. Useat yhteydet, roolit ja solmut, jotka käyttävät samaa käyttäjätunnusta, yhdistetään. Sama tunnus, mutta eri organisaatio, moottori tai tietokantainstanssi, käsitellään itsenäisesti. Pyynnöt ilman sidottua käyttäjätunnusta lasketaan erikseen. Järjestelmäpyynnöt ja omat hallintatietokannat eivät ole laskutuskohteita.

`TiKvUsageStore::cpu_usage` lukee yhden tietokannan kokonaiset tunnin välit `UsagePeriod`-mukaisesti, alku mukaan lukien, loppu ilman. Yhdellä avainalueen sivutuslukukerralla luetaan kaikkien käyttäjien kumuloidut nanosekunnit; paluuarvon `None`-arvo merkitsee kohdentamattomia käyttömääriä. Tietokannan kokonaissumma on kaikkien tarkkaustietojen summa, eikä erillistä tietokantakohtaista kopiota tallenneta tai laskuteta. Yksikkömuunnos tehdään vasta tulostettaessa: kaksi 500 nanosekunnin lausetta yhteensä 1 mikrosekunti.

`cpu_usage`, `storage_usage` ja `database_usage` ovat alustatason tarkistusrajapinnat, jotka käyttävät kutsujan antamat välit. Laskutuksen julkaisussa käytetään `confirmed_usage`-menetelmää, ja samalla vahvistetaan pysyvän edistymisen tila.

## Tietokannan kokonaistarkistus

`TiKvUsageStore::database_usage` lukee sekä CPU:n että tilavuuden samasta TiKV-snapshotista. CPU:sta luetaan vain annettu väli. Tilavuudessa luetaan kyseisen tietokannan muutoshistoria pidettäjän ja tunnin mukaan sivuittain; kausi alkanut edeltävät nettomuutokset palauttavat alkusaldon. Sivujen yli säilytetään vain nykyisen pidettäjän laskentatilat ja kootut käyttäjäarvot.

Esimerkiksi, jos edellisessä kuussa kirjoitettiin 24 tavua eikä tänä kuunana ensimmäisenä päivänä suoritettu toimia, koko vuorokauden aikana on silti 24 tavua·päivän käyttömäärää. Taustaluku laskee tämän ajan takaisinperustelematta, ja hiljaiseen tietokantaan ei tarvitse kirjoittaa tuntiukohtaista muistitietoa. Muutoshistoriaa käytetään myös alku saldojen palauttamiseen, ja se on säilytettävä täydellisenä ennen kuin siirrettävät merkinnät otetaan käyttöön.

Paluuarvo jakaa `Share`-arvot käyttäjätunnusten mukaan. CPU lasketaan suorittajalle, tilavuus pidettäjälle. Kohdentamattomat erotellaan erikseen. Lukukäyttöä ei kirjoiteta TiKV:aan; mitä enemmän muutoshistoriaa, sitä enemmän lukuja tarvitaan uudelleenlaskentaan.

## Päivitys

- `UsageCollector::flush_in` palauttaa ajan seuraavaan toimittamiseen. Rekisteröity kirjoittaja, joka on tyhjällä, odottaa seuraavaa UTC kokonaistuntia, eikä erillistä ajastinta käynnistetä jokaiselle organisaatiolle. Saman kokoajan kaikki organisaatiot jakavat yhden eräajon.
- PostgreSQL:n tarkkaustiedot ja kirjoitus-edistyminen sijaitsevat `<prefix>_pg`-avaintilassa, Valkeyn puolestaan `<prefix>_valkey`-avaintilassa. Jokaisen kohdeavaintilan muutokset järjestetään avaimen mukaan ja toimitetaan paloittain. Toistettaessa jo toimitettua erää suoritettuja paloita ohjataan. Toistoväli on määrätyn jakson ja 5 sekunnin pienempi, eikä uutta pyyntöä tarvita.
- Sekoitetussa asennuksessa PostgreSQL ja Valkey kokoavat kukin kaikkien työydinten käyttöä. Ne jakavat hallintapäätepään muistivarat, mutta kirjittavat toimituksen edistymisen itsenäisesti. Hallintapäätepään muistivarat on tarkoitettu vain havainnointiin eikä niitä saa kirjata uudelleen.

Kun jono on täynnä, PostgreSQL yrittää uudelleen ennen seuraavaa mittausjaksoa. Jos jono on edelleen täynnä, uudet lauseet hylätään, jotta upotettu kutsuja ei odottaisi oman jononsa tyhjentämistä samassa tehtävässä. Valkey säilyttaa vanhan kohdistuksen kun tunniste tai tietokanta vaihtuu, ja toimittaa vasta kun jonossa on tilaa. Odotusaikaa ei lasketa CPU:hun. Jos pysyvän tallennuksen epäonnistuminen ja kirjoittamattomat CPU-tarkkaustiedot saavuttavat rajan, kokoaja keskeyttää uuden tiedon hionon jonosta ja toimittaa alkuperäisen erän uudelleen. PostgreSQL:n pysäytyksessä `finish_input`-menetelmällä luetaan jonon jäljellä oleva tieto loppuun, ja viimeinen erä toimitetaan. Erän toisto käsittää vain palautettavat merkinnät, eikä se palauta prosessin poikkeuksellisen lopetuksen yhteydessä toimittamat muistitiedot.

## Kirjoitetaan vain muuttunut tallennuskäyttö

Jokainen prosessi kumuloi paikallista tilavuuden muutosta itsenäisesti. CPU toimittetaan oletusmäärätiedolla minuutin välein erämittaisesti. Kun tallennustilan nettomuutos saavuttaa 128 MB, toimitus tapahtuu minuutin rajalla. Muut muutokset odottavat seuraavaa UTC kokonaistuntia. Muuttamattomalle tietokannalle ei luoda merkintää. Normaalipäivitys, eksplisiittinen päivitys ja tilavuus paine voivat aikaistaa toimitusta.

## Usean solmun deduplikaatio

Deduplikaatio koskee vain saman erän toistoja. Kaksi solmua käyttää kukin 5 millisekuntia, ja luvut yhdistetään 10 millisekuntiin vaikka arvo on sama. Jos kaksi solmua lisää kukin 80 MB, muutokset pysyvät paikallisina odottamaan kokonaistuntia, eikä solmujen välistä kyselyä käynnistetä 128 MB rajan arvioimiseksi.

Kaksi solmua lisää kukin 128 MB, ja yhteismuutos on 256 MB. TiKV lukee toimituksen edistymisen ja muutokset rivit samassa transaktioperäytönä ja kirjoittaa yhdistyksen atomaarisesti. Aikakatkaisun toisto käyttää alkuperäistä erän tunnistetta. Toimitettuja paloita ohjataan, ja ristiriitaiset palat luetaan uudelleen. Jokaisella kirjoittajalla on itsenäinen solmun tunnus, ja yksi liiketoimintamuutos luovutetaan vain yhdelle kirjoittajalle.

- Paikallinen arvio käyttää istunnan välittämää nettomuutosta ja kirjaa sen kokoajan hetkeksi tuntiin. PostgreSQL:sta lasketaan väliaikaisesti rividata, ja indeksen poisto puuttuu alkuperäisen arvon kokonaistietoa. Valkeyn merkkijonon korvauksessa nettomuutos lasketaan kirjoitustapahtumassa luettuna vanhan pituuden mukaan, ja samannimisten avainten eräsäädössä lasketaan vain viimeinen arvo. Kohdentamaton tilavuus esitetään erikseen. Istunten ilmoitusten edeltävästi kumouneita muutoksia ei voi palauttaa.
- Kun jokainen muutos on saatavilla, käytä `StorageBatch::record`-menetelmää siirtääksesi pidettäjän, toimituksen hetken ja ennen/ jälkeen muutoksen tavukerrat. Kutsu `advance`-menetelmä lähde vahvistaman minuutin mukaan ja sen jälkeen kokoajan `flush`-menetelmä. Saman muutoserän kohdalla valitaan vain yksi lähde.
- `TiKvUsageStore::storage_usage` palauttaa kausi loppu tilavuuden ja kumuloidut tavumillisekunnit alku tilavuuden ja vahvistettujen kokonaistuntien perusteella. Kysely ohittaa hiljaiset jaksot ja laskee suoraan saldosta ja välistä. Jos tilavuutta lisätään 100 MB ja 30 minuutissa se tyhjennetään, ja molemmat muutokset on ilmoitettu, lasku on 50 MB·tuntia.

## Täydellisyyden tarkistus

Jokainen moottorin solmu käyttää yhtä riviä toimituksen edistymiselle. Palvelun käynnistyessä `register_writer`-menetelmä rekisteröi tämän prosessin aikaleiman TiKV:oon. Työydin ottaa liiketoimintapyyntöjä vastaan rekisteröinnin jälkeen. Erän järjestysnumerot nousevat avainkohtaan per eräavaintilaan, ja toiston yhteydessä ei riipu muiden moottorien käsittelyjärjestyksestä. Pyörivän julkaisun aikana jokaiselle samanaikaiselle kirjoittajalle tarvitaan itsenäinen solmun tunnus.

Jokaisella UTC kokonaistunnilla `flush_metered` käsittelee ensin jonossa olevat tiedot, ja edistyminen päivitetään vasta kun kaikki palat on toimitettu. Vaikka solmulla ei olisi käyttöä, päivitetään vain tämä rivi. Kokoaja vahvistaa toimittamien lisäysten perusteella. CPU, joka toimittaa vasta kirjanpidon sulkeuman jälkeen, sijoitetaan sulkeumatta tuntiin, ja tilavuuden arvio kirjaantaa kokoajan hetken mukaan. Ei-toimitettuja tai kumouneita muutoksia ei voi palauttaa.

`source_progress` palauttaa solmun tunnuksen ja tilan. Tunti on yläraja, joka ei sisälly vahvistettuun väliteen.

- `Starting`-tila merkitsee, että solmun tunnus on rekisteröity ja kyseisen moottorin solmujen vahvistusaikoja tarkistetaan. Tässä vaiheessa käyttömäärää ei voi kirjoittaa. Jos tarkistus epäonnistuu, samalla solmun tunnusta voi yrittää uudelleen, eikä perusteettomia auki jääneitä jaksoja synny.
- `Active`-tila merkitsee, että kirjoitus on sallittu. Kun solmun yhteys katkeaa, edistyminen pysähtyy viimeisen vahvistuksen kohdalle.
- `Closed` tarkoittaa, että sammutuksen toimitus on tehty. Jos kirjoittavia päitä on vielä jäljellä, suljettuja solmuja ei tarvitse odottaa. Kun kaikki solmut on suljettu, luettavissa on enintään viimeksi vahvistettu kokonainen tunti.
- `Gap` tarkoittaa poikkeustilanteessa tapahtunutta hallinnan siirtymistä, sammutuksen jälkeistä tyhjentämättömyyttä tai kapasiteettitietojen katoamista. Keruuta voidaan jatkaa myöhemmin, mutta uudelleenkäynnistys ei poista aukkoa automaattisesti.
- `Unknown` tarkoittaa, että rekisteröimättömiä kirjoituksia on olemassa. Jos rekisteröintitietoja ei ole lainkaan tai lähde on tuntematon, vahvistusta ei hyväksytä.

`confirmed_usage` lukee samassa TiKV-tilannekuvakaappauksessa kyseisen moottorin kaikki solmut sekä yhden tietokannan käyttöasteen. Vahvistusajaksi otetaan aktiivisten solmujen ja raportointia puuttuvien solmujen pienin arvo. Rekisteröinnissä olevat solmut voivat ainoastaan rajoittaa tätä ajankohtaa, eivät yksin todistaa käyttömäärän olevan nolla. Yhden solmun aukko estää saman moottorin kaikkia organisaatioita julkaisemasta myöhempyjä aikavälejä. Virheenvaihdossa tarkista ensin solmunumero, ajankohta ja alkuperäiset erittelyt, säilytä toimituksen eteneminen ja keskeytä kyseisten aikavälien laskutus. Aukon korjaus ja uudenvahvistus eivät ole vielä kytketty toisiinsa.

Toimituksen etenemisen binäärimuotoa muutettiin tässä. Prototyyppivaiheen yhteistoiminnassa käytettiin tyhjää testin avainavaruutta. Vanhan muodon lukeminen tuottaa virheen, joten vanhoja erikoiskäsittelyitä ei voi suoraan uudelleentoistaa edistysrivejä poistamalla.

Välittämättömät muistidatavat, usean solmun samaa tapahtumaa toistuvasti kerääminen sekä uudelleenkäynnistyksen jälkeen uudella eränumerolla toisto vaativat ylävastuutason kalibroinnin. Arvioitu dataa ei suoraan laskuteta.

## Lukuesimerkki

`examples/read_cpu.rs` esittelee luotettavan taustaprosessin lukemista vahvistetulta väliltä. Esimerkki lukee vain olemassa olevaa avaintilaa ja ei luo resursseja. Laskutuspuolen käyttäjien tulee tehdä kyselyt valtuutetun lukuvaltaisen laskutusrakenneliittymän kautta eikä jakaa TiKV-todennusaineistoja.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Vastauksessa ensin luetellaan `source`-alkuiset solmujen edistystiedot, ja jokainen seuraava rivi sisältää tietokannankäyttäjän tunnuksen ja CPU-nanossekunnit. Käyttäjätunnus nolla tarkoittaa, ettei ole luokiteltu. Tunnin numero alkaa Unix-ajan alusta; esimerkin vahvistusaika on korvattava lähteen todellisesti raportoimalla loppurajoitteella.
