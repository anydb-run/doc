# Suhteellisen tietokannan kerros

Objektistokerroksen päälle rakennetaan natiivi, PostgreSQL-yhteensopiva hajautettu suhteellinen tietokanta, joka yhdistää yhden koneen keveyden ja vaakasuuntaan skaalautuvuuden.

## PostgreSQL-yhteensopivuus

- Natiivi protokolla- ja ekosysteemiyhteensopivuus:

  Yhteensopiva suoraan PostgreSQL-kaapeliprotokollan kanssa: `psql`-työkalulla ja kielten olemassa olevilla ohjaimilla muodostetaan saumaton yhteys ilman liiketoimintakoodin muuttamista.

  Tukee täydellisiä transaktioita, kyselyoptimointia, taulujen muuttamista verkossa ja loogista kopiointia. Sen lisäksi, että se toimii itsenäisenä päätietokantana, sillä voi tilata olemassa olevan PostgreSQL-tietokannan loogisen kopiointivirran varmuuskopiointia, lukuun rajattua hajautusta tai sujuvaa siirtoa varten.

- Valmiina mukana olevat sisäänrakennetut lisäosat:

  Olemme kirjoittaneet seuraavat yleiset PostgreSQL-lisäosat uudelleen Rust-kielellä ja sisällyttäneet ne suoraan moottoriin. Ulkoisia dynaamisia kirjastoja ei tarvitse asentaa; lisäosan voi ottaa käyttöön komennolla `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): Vektorien tallennus ja samankaltaisuushaku, jota käytetään älyagenttien muistiin ja semanttiseen hakuun.
  - [pg_cron](https://github.com/citusdata/pg_cron): Tietokannan sisäänrakennetut ajoitetut tehtävät, jotka suorittavat SQL-komentoja säännöllisesti standardin Cron-kielen mukaisesti.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Trigrammeihin perustuva epätarkka tekstihaku ja samankaltaisuushaku.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Yleiset salaus- ja salaustietojen käsittelytoiminnot, kuten hajautusfunktiot, salaus ja salasanatiivistykset.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Monia standardimuotoja tukevien globaalisti yksikäsitteisten UUID-tunnisteiden generointi.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Isojen ja pienten kirjainten erotuksen huomioimaton merkkijonotyyppi, jota käytetään usein sähköpostiosoitteisiin ja käyttäjänimiin.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Monikielisten merkkien aksenttien poistaminen yhtenäisen haun mahdollistamiseksi.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Merkkijonojen editointietäisyyden ja ääntämysten samankaltaisuuden laskeminen.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Kevyiden avain-arvo-pareja kokoelmien tallentaminen yhteen sarakkeeseen.

  Lisäksi moottori tukee natiivia kiinankielistä ja monikielistä täystekstihakua sekä tarjoaa natiivin C-laajennusten yhteensopivuuskerroksen, jonka avulla ulkoisia PostgreSQL-lisäosia voidaan ladata tarpeen mukaan.

## Objektistoon rakennettu avain-arvomoottori

- Hajautettu objektitallennukseen suunnattu moottori (ks. [SlateDB](https://github.com/slatedb/slatedb)):

  Perinteiset tietokannat kirjoittavat taulut ja indeksit suoraan joukoksi paikallisia tiedostoja, jolloin niitä rajoittavat yhden koneen tallennuskapasiteetti ja tiedostokäsittelyjen määrä.

  AnyDB noudattaa [SlateDB](https://github.com/slatedb/slatedb) -ajattelutapaa ja rakentaa hajautetun LSM-moottorin suoraan objektistokerroksen päälle: kirjoitukset tallennetaan ensin esikirjoituslokiin, ja levytyhjennyksen jälkeen data muodostaa muuttumattomia järjestyksessä olevia datatiedostoja sekä versioluetteloita, jotka tallennetaan kokonaisuudessaan objektistokerrokseen.

  Perinteisiin kolmen kopion hajautettuihin tietokantoihin verrattuna (joissa data tallennetaan kolmeen kopioon ja ne yhdistetään kukin erikseen) suoraan objektistokerrokseen rakennettu ratkaisu perii luontevasti virhekorjauskoodauksen ja läpinäkyvän pakkaamisen edut. Levynkäyttö pienenee yli puolella, ja useiden kopioiden päällekkäisestä yhdistelystä aiheutuva ylimääräinen kirjoitustaakka ja laskentatehokkuuden hukka poistuu.

  Taustalla tapahtuvat datatiedostojen yhdistelyt ja roskienkeruu suoritetaan vain kerran, ja ne voidaan siirtää erilliselle `anydb-compactd`-prosessille, joka sijoitetaan edulliselle koneelle ja suorittaa tehtävän epäsynkronisesti ilman, että se vie resursseja verkossa suoritettavilta kyselyiltä.

- Objektitallennuksen ja tietokannan moottorin yhdistäminen poistaa etäkäyntien kuorman:

  Yleisissä »tietokanta plus pilveen perustuva objektitallennus« -ratkaisuissa jokainen lokin levyttämisen tai kylmän datan palautuksen yhteydessä suoritetaan HTTPS-käynti ulkoiseen S3-palveluun. Verkkotunnusratkaisun, salausyhteyden muodostamisen, allekirjoitustodennuksen ja portaaliedustuksen vuoksi yksittäinen pyyntö kestää yleensä 10–50 ms, ja pitkän hännän viive yltää usein yli 50–150 ms:n. Tiheät kirjoitukset aiheuttavat lisäksi huomattavia rajapintakäyntien laskutuskustannuksia.

  AnyDB yhdistää objektitallennuksen ja tietokannan moottorin yhdeksi järjestelmäksi, jolloin ulkoisen S3-portaalin ketju ohitetaan kokonaan:

  Yksittäisellä koneella tai laskenta- ja tallennusresurssit yhdistävällä solmulla tietokannan moottori kutsuu objektitallennuskerrosta suoraan samassa prosessissa. Verkkosekventointikustannuksia ei synny, ja tiedostot luetaan ja kirjoitetaan suoraan paikallisella NVMe-laitteistolla, jolloin yksittäinen meno-paluu kestää 0,1–0,5 ms.

  Monisolmuisessa klusterissa solmut kommunikoivat koneiden välillä suoraan kevyellä QUIC-binäärisellä pitkäaikaisella yhteydellä (sisäverkossa käytetään oletusarvoisesti salaamatonta suoraa siirtoa CRC32C-tarkistuksella, ja julkisen verkon yli siirrossa otetaan tarpeen mukaan käyttöön kaksisuuntainen TLS-salaus ja -todennus). Lähiverkossa meno-paluu kestää yleensä 0,5–2 ms.

  Kokonaisarvion mukaan ulkoiseen pilveen perustuvaan objektitallennukseen verrattuna AnyDB lyhentää transaktiologien synkronoinnin ja tallennuksen sekä kylmien kyselyiden datan palautuksen kahta keskeistä polkua tavallisesti 10–50-kertaisesti (kymmenistä millisekunteista alle millisekuntiin tai 1–2 ms:aan) ja poistaa samalla kokonaan ulkoisen objektitallennuksen pyyntökohtaiset kustannukset.

  8-ydintä käyttävässä YCSB-virtuaalitestissä SQL-pistehaun mediaaniviive oli noin 0,13 ms ja luku- ja kirjoituskuormituksen sekoitetun median viive noin 0,86 ms. Kokonaisvastausaika vastaa lähes paikallisen tietokannan tasoa.

## Kaksitasoinen hybridivälimuisti ja tarpeen mukaan tapahtuva kylmäluenta

- Muistin ja paikallisen levyn kaksitasoinen hybridivälimuisti (ks. [foyer](https://github.com/foyer-rs/foyer)):

  Jotta yhdistettäisiin objektitallennuksen alhaiset kustannukset ja rajaton kapasiteetti sekä paikallisen tietokannan matala viive, moottori toteuttaa [foyer](https://github.com/foyer-rs/foyer) -ratkaisun mukaisesti jokaiselle ydinsäululle lukitusvapaan kaksitasoisen hybridivälimuistin.

  Ensimmäisenä tasona käytetään muistissa olevaa `S3-FIFO`-välimuistia ja toisena tasona paikallista NVMe-aluelevyn välimuistia. Taajuussuodatin varmistaa, että vain toistuvasti käytetyt kuumat datalohkot tallennetaan levylle, jotta satunnaiset laajat tauluskannat eivät tyhjennä kuumaa välimuistia.

  Samalle datalohkolle kohdistuvat samanaikaiset verkkopalautuspyynnöt yhdistetään ja poistetaan automaattisesti päällekkäisinä, jotta kuumien tietojen vanheneminen ei aiheuttaisi välimuistin läpimurtoa.

- Hienojuksinen tarpeen mukaan tapahtuva kylmäluenta:

  Kun kylmä kysely ei osu välimuistiin, koko datatiedostoa ei tarvitse ladata.

  Pistehaussa data haetaan tarkasti oletusarvoisen 16 KB:n datalohkon (säädettävissä 4–64 KB) mukaiselta alueelta. Kun kylmää tiedostoa luetaan ensimmäistä kertaa sen lopusta, indeksi ja suodatin haetaan yhdessä 64 KB:n lohkona.

  Aluehauissa vierekkäiset lohkot yhdistetään automaattisesti enintään 1 MB:n jatkuviksi lukuoperaatioiksi, mikä tasapainottaa kylmän käynnistyksen viivettä ja sekventiaalisen läpimenoisuuden.

## Tilaton laskenta ja pysyvyyden varmistaminen

- Laskentakerros on tilaton, joten sen kapasiteettia voidaan kasvattaa tai pienentää milloin tahansa, ja solmujen katoaminen ei aiheuta lisäkuormaa:

  Yhteyksistä ja kyselyjen suorittamisesta vastaava SQL-portti on täysin tilaton eikä se säilytä paikallisesti mitään pysyvää tietoa, joten solmuja voidaan lisätä tai poistaa liikenteen mukaan.

  Fragmenttien luku- ja kirjoitustoimintaa hoitavat avain-arvo-laskentasolmut eivät myöskään ole riippuvaisia paikallislevyltä tallennetusta autoritatiivisesta tiedosta: muistissa toimivat kirjoituspuskurit ja kaksitasoinen välimuisti ovat vain milloin tahansa hylättävissä olevia nopeutuskertoja, ja solmut hallitsevat fragmentteja ainoastaan vuokraan perustuvien yksinoikeuspalvelujen kautta.

  Jos jokin laskentasolmu sammuu odottamatta, se tapetaan tai poistetaan verkosta, sitä ei tarvitse pelastaa manuaalisesti eikä sen paikallislevyä kopioida.

  Kun vanhan solmun vuokra päättyy (oletusarvoisesti 15 sekunnin kuluttua, mutta arvo voidaan määrittää tarpeen mukaan) tai se luovuttaa vastuunsa aktiivisesti sammutettaessa, muut klusterin solmut ottavat fragmentin automaattisesti haltuunsa: ensin objektitallennuskerroksessa lisätään epoch-luku atomisesti ja asetetaan suojaraja, mikä estää suoraan vanhaan solmuun mahdollisesti jääneet viivästyneet kirjoitukset ja ehkäisee aivohalvaustilanteen; tämän jälkeen objektitallennuksesta luetaan uusinta luetteloa ja toistetaan levylle kirjoittamatta jääneet lokit, jolloin palvelu voidaan palauttaa nopeasti.

- Pysyvyyden tae (vahvistetut transaktiot eivät katoa):

  Kaikki relaatiotietokantojen transaktioiden vahvistukset – olivatpa ne yhden fragmentin sisällä tai fragmenttien välisiä – ohjataan pakollisesti synkronisen ryhmävahvistuksen kautta: useiden samanaikaisten transaktioiden esikirjoitetut lokit yhdistetään eriksi, ja vasta kun ne on tallennettu pysyvästi objektitallennuskerrokseen ja vahvistus vastaanotettu, asiakkaalle ilmoitetaan transaktion onnistuneesta vahvistuksesta.

  Monisolmuisten klusterien lokit tallennetaan alustason kautta useille koneille redundanteisti. Kunhan asiakas on vastaanottanut onnistuneen `COMMIT`-vastauksen, vahvistetut tiedot eivät katoa missään tapauksessa, vaikka laskentasolmu sammuisi seuraavalla millisekunnilla (nolla tietojen menetystä); vahvistamattomat transaktiot puolestaan kääntyvät automaattisesti takaisin vikojen korjaamisen jälkeen.

  Alustason avain-arvo-moottori tarjoaa myös valinnaisen asynkronisen erätallennustilan, jota välimuistintyyppiset käyttötapaukset voivat käyttää tarpeen mukaan, jos ne sietävät erittäin lyhyiden aikajaksojen tietojenmenetystä ja tavoittelevat maksimaalista läpäisykykyä. Vakiomukaiset SQL-transaktiot takaavat kuitenkin oletusarvoisesti tiukasti synkronisen tallennuksen.

## Hajautettujen transaktioiden toteutus

- Keskittämätön ajanluovutus ja moniversioiset näkymät:

  AnyDB ei ole riippuvainen erillisestä keskitetystä ajanluovutuspalvelimesta, mikä poistaa keskitetyn yksittäisen suorituskykypullonkaulan ja solmujen välisen aikaleiman hakemiseen liittyvän ylimääräisen meno-tuloprosessin.

  Jokainen solmu käyttää yhdistettyä logiikkakelloa (HLC) luodakseen globaalisti kasvavia versioaikaleimoja. Kaikki tieto tallennetaan moniversioisesti avaimen ja aikaleiman perusteella, ja lukukyselyt lukevat suoraan vastaavan näkymäversion, joten luku- ja kirjoitustoiminnot eivät estä toisiaan.

- Paikalliset kirjoituspuskurit ja kevyet tallennuspisteet:

  Transaktion suorituksen aikana tehdyt muutukset puskuroidaan ensin paikalliseen päällyskerrokseen, eivätkä ne saastuta alustavan tallennuskerroksen tietoja ennen vahvistusta.

  Sisäkköiset `SAVEPOINT`-kyselyt ja osittaiset peruutukset kumoavat vain kyseisen alitransaktion muuttamat avaimet; kuormitus on suoraan verrannollinen alitransaktion tekemiin muutoksiin, mikä soveltuu hyvin monimutkaiseen liikelogiikkaan ja virheenkäsittelyyn.

- Yhden fragmentin nopea polku ilman koordinointia:

  Valtaosa yhden tietokannan tai yhden fragmentin transaktioista ei tarvitse monimutkaista kaksivaiheista vahvistusta.

  Jos vahvistuksen hetkellä kaikki muutokset kuuluvat samalle fragmentille, moottori tarkistaa fragmentin sisällä kirjoitusristiriidat ja esiehtojen täyttyminen sarjaisesti; transaktio astuu atomisesti voimaan yhden synkronisen ryhmävahvistuksen avulla lokitallennukseen, ilman ylimääräisiä transaktiotilarekistereitä tai solmujen välistä koordinointikuormitusta.

- Fragmenttien välinen kaksivaiheinen vahvistus tarpeen mukaan:

  Kun yksi transaktio muuttaa samanaikaisesti useita fragmentteja, se päivitetään automaattisesti kaksivaiheiseksi vahvistukseksi, jossa pääavain toimii ainoana atomisena vahvistuspisteenä:

  Ensimmäinen vaihe (valmistelu): kaikkiin osallistuviin fragmentteihin kirjoitetaan samanaikaisesti pysyvät aikeenlukot (joihin tallennetaan pääavaimen sijainti ja vanhenemisaika) sekä odottavat tietueet, ja ne tallennetaan synkronisesti levylle; jos jokin fragmentti havaitsee ristiriidan, prosessi keskeytetään välittömästi ja aikeenlukot poistetaan.

  Toinen vaihe (pääavaimen atominen vahvistus): pääavaimen fragmenttiin kirjoitetaan vahvistettu tila ja vahvistusaikaleima, ja ne tallennetaan synkronisesti levylle. Kun tämä vaihe onnistuu, koko hajautettu transaktio on atomisesti astunut voimaan; vaikka koordinoiva solmu kaatuisi tässä vaiheessa, myöhemmin jääneet aikeenlukot havaitsevat automaattisesti pääavaimen tilan ja jatkavat vahvistamista tai poistavat vanhentuneet lukot.

  Kolmas vaihe (muiden fragmenttien päivitys): muiden osallistuvien fragmenttien aikeenlukot muutetaan samanaikaisesti virallisiksi tietoversioiksi ja lukorekisterit poistetaan.

- Täydelliset eristystasot ja pessimistiset rivilukot:

  Järjestelmä tukee natiivisti PostgreSQL-standardin `READ COMMITTED`-tasoa (oletusarvo, joka lause lukee uusimman vahvistetun näkymän), `REPEATABLE READ`-tasoa (transaktiotason näkymäeristys) sekä hajautettua `SERIALIZABLE`-tasoa (joka vahvistaa vahvistuksen yhteydessä luetun joukon ja predikaattien epoch-arvon estääkseen kirjoitusväännön).

  Se tukee myös `SELECT ... FOR UPDATE`- ja `FOR SHARE`-kyselyjä pessimistisillä rivilukoilla; suuren kilpailun kohteina olevien rivien päivitykset joutuvat suoraan jonoon odottamaan lukkoa, mikä ehkäisee optimistisen uudelleenkokeilun turhaa pyörimistä.

## Rajattomat tietokannat ja rajattomat taulukot

Natiivissa PostgreSQL:ssä jokaisen uuden tietokannan tai taulukon luominen edellyttää uuden hakemiston ja useiden fyysisten tiedostojen luomista tiedostojärjestelmään sekä järjestelmäkatalogien kopioimista; tämä vie useita megatavuja levytilaa sekä huomattavia kiinteitä muisti- ja tiedostodeskriptoriresursseja, ja kymmenientuhansien tietokantojen tai taulukoiden luominen voi romahduttaa solmun.

AnyDB:ssä jokainen organisaatio, tietokanta ja taulukko on vain kevyt, numeroitu etuliite yhtenäisessä ja järjestyksessä olevassa avainavaruudessa; kaikki rivitiedot, indeksit ja järjestelmäkatalogit tallennetaan yhtenäisen avain-arvo-koodauksen avulla.

Tietokantojen ja taulukoiden luonti ei luo fyysisiä tiedostoja eikä varaa erillisiä prosesseja tai kiinteitä muistipoolia: tyhjän organisaation tai tietokannan luonti lisää levylle vain noin 1 kt:n verran metatietoa, ja tyhjän taulukon luonti vain muutaman sadan tavun taulukkorakenteen metatietoa.

Suoritusajan metatiedot ja tietolohkot ladataan tarpeen mukaan ja poistetaan automaattisesti, kun ne ovat vapaana. Vaikka klusterissa olisi miljoonia älyagenttien luomia tietokantoja ja taulukoita, jotka pysyvät pitkään lepotilassa, niiden muistikuorma on pyyntöjen puuttuessa lähes nolla; pyynnöt käsitellään välittömästi, ja liikkeen äkillisen kasvun yhteydessä sama alustason fragmentointimekanismi skaalaa järjestelmää automaattisesti vaakasuunnassa.

## Pitkän aikavälin suunnitelmat

Jatkossa samalle alustalle laajennetaan Valkey-, MariaDB- ja Oracle-protokollien tuki.

Kyse ei ole yksinkertaisesti useiden tietokantojen pakkaamisesta samaan prosessiin, vaan ratkaisu perustuu alustavan tason irralliseen suunnitteluun:

- Protokollien ja tallennuksen suorituksen irrottaminen:

  Objektitallennus, hajautettujen transaktioiden avain-arvomekanismi, indeksit, täystekstihaku sekä yleiset SQL-kyselysuunnittelijat ja -suorittimet on irrotettu kaikista tietokantojen protokollakohtaisista toteutuksista.

  Uuden tietokantaprotokollan lisääminen edellyttää ainoastaan vastaavan verkkoprotokollan ja kieli-idioomin mukaisen sovitteen toteuttamista, sillä todistetusti toimiva tallennus- ja suoritusydin voidaan käyttää suoraan uudelleen.

- Yhtenäinen monen vuokraajan tuki ja avainavaruuden eristys:

  Verkkokuuntelu, organisaatioiden eristys, käyttöoikeuksien tarkistus ja reaaliaikainen käytön laskutus on alusta asti abstrahoitu moottorityypin mukaan; eri protokollat tallentavat tietonsa erillisiin avainavaruuden etuliitteisiin eivätkä häiritse toisiaan.

  Kun tulevaisuudessa otetaan käyttöön useita tietokantaprotokollia, ylläpidettävänä pysyy edelleen vain yksi tallennusklusteri ja yksi ylläpitojärjestelmä; jokaiselle tietokantatyypille ei tarvitse määrittää erillistä käyttöönottoa eikä varmuuskopiointia.

## Seuraava askel

- [Toiminta-aika ja laajennuspalvelut](./runtime.md): Tutustu samaan prosessiin integroituihin palvelinattomiin funktioihin, ajoitettuihin tehtäviin ja verkkosivustojen taustainfrastruktuuriin.
- [PostgreSQL:n käyttöönotto ja käyttöoikeudet](../pg/provision.md): Luo organisaatioita, tietokantoja ja käyttäjärooleja sekä ota sisäänrakennetut laajennukset käyttöön.
- [Yhteydet ja päivittäinen käyttö](../pg/usage.md): Käytä `psql`-työkalua, kielidrivereitä, vektorihakuja, ajoitettuja tehtäviä ja laskutustietojen tarkastelua.
- [Verkkotason klusteri](../deploy/cluster.md): Ota käyttöön kolmen solmun korkean käytettävyyden klusteri tai erilliseen laskenta- ja tallennuskerrokseen perustuva klusteri.
