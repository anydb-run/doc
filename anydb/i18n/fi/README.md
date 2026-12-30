<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Kokeile AnyDB-jakotietokantaa" />
    </picture>
  </a>
</p>

# AnyDB

Tekoälyn aikakaudella tietokantojen pääkäyttäjät siirtyvät ihmisistä agen-teihin.

Yksi keskustelu, yksi tehtävä, yksi sovelluksen generointi – tietokantoja luodaan milloin ja missä vain, ja ne kasvavat jatkuvasti.

Tällainen uusi malli rajattomista tietokannoista rikkoo perinteisen tietokantoarkkitehtuurin suoraan:

- Mikrotietokantojen valtavat määrät:

  Perinteiset tietokannat allokoivat prosessit, yhteismuistin ja yhteyspoolit instanssikohtaisesti, ja ne vievät runsaasti muistia myös ollessaan tyhjässä ajossa.

  Kun mikrotietokantoja luodaan jatkuvasti ja ne nukkuvat pitkään, laitteistokustannukset ja laskut eivät tasaa.

- Ylläpidon korkeaa monimutkaisuutta:

  Kehityskustannusten lasken myötä "yhdellä lauseella tehdyn verkkosivun" luominen on muuttunut arkipäiväksi.

  Agenttien ympäristöjen rakentaminen ja avainten konfigurointi muuttuu uudeksi ylläpitokustannukseksi.

  Tietokantaa, objektivarastoa, domain-nimien hallintaa, todistuksia, sähköpostia ja ajoitettuja tehtäviä – niin ja niin.

  Monet palvelut toimivat itsenäisesti, mikä nostaa ylläpitokustannuksia.

- Skaalautuvuuden rajoitukset:

  [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/)-tyyppiset ratkaisut perustuvat SQLiteen ja objektivarastoon; ne ovat kevyitä käynnistyessään, mutta yksittäisen tietokannan kapasiteettia on rajattu 10 GB:aan, ja kirjoittaminen on sitoutettu yksipisteeseen sarjassa.

  Heti kun jokin hetkessä luotu sovellus kokee liikenteen tai datan räjähdyskasvun, se törmää nopeasti arkkitehtuuriin rajattuun kapasiteetin ja läpimenoasteen kattoon.

Uusi aikakausi vaatii uuden arkkitehtuurin.

AnyDB on luotu juuri tähän tarkoitukseen, rakennettu Rustista alusta.

## Tekninen arkkitehtuuri

AnyDB = objektivarasto + tietokanta + serverless-funktioruntime + ajoitetut tehtävät + sähköpostipalvelin + todistuksen automaattinen haku + domain-nimien ratkaiseminen + …

### Objektivarastokerros

Objektivarastokerros on koko järjestelmän pysyvän varastamisen perusta. Se perustuu vertaistason muotoon, muodostaa konsensusin ilman ulkopuolisia palveluja, säilyttää dataa häviökoodauksen ja kerrostetun läpinäkyvän paketin avulla ja tukee online-käytössä tapahtuvaa kuuman laajentumisen ilman käyttökatkoksia.

#### S3-protokollan yhteensopivuus

- Valtiotason rajapinta käytettävissä heti:

  Ulkoisesti natiivisti yhteensopiva S3-protokollan kanssa; tukee allekirjoitusautentikaatiota, palatena siirtoa, versiointia, palvelintason salausta, pääsypolitiikoita, cross-domain-asetuksia ja elinkaaren automaattista vanhentumista.

  Olemassa olevat S3-asiakasohjelmat ja työkalut eri kielillä toimivat suoraan ilman muutoksia.

- Pienten ja suurten objektien yhdessä optimointi:

  Pienet objektit pakataan ja yhdistetään automaattisesti kirjoitusta ennen, jotta valtavat määrät pieniä tiedostoja eivät riko indeksirakennetta; suuret objektit käsitellään streamauksena, jolloin koko tiedostoa ei tallenneta muistiin.

  Säiliöt ja objektien metatiedot hyödyntävät jakautunutta avainarvokerrosta, ja varsinaiset datalohkot kirjoitetaan suoraan objektivarastokerrokseen.

#### Erasure coding -varasto

- Joustava konfigurointi klusterikoon mukaan:

  Erasure coding jakaa tiedon `K` datalohkoon ja laskee `M` tarkistuslohkkoa, yhteensä `K+M` palasta, jotka tallennetaan hajautettuna eri solmuille tai kiintolevyille.

  Riippumatta siitä, onko vaurioitunut lohkko data- vai tarkistuslohkko, niin kauan kuin samanaikaisesti vaurioituneita on enintään `M` kappaletta, alkuperäinen data voidaan rekonstruoida täydellisesti mistä tahansa jäljellä olevista `K` palasta.

  Esimerkiksi `2+1` (yhteensä 3 palaa) -konfiguraatiossa yhden palan menetettyään data voidaan palauttaa jäljelle jääneistä kahdesta; `4+2` (yhteensä 6 palaa) -konfiguraatiossa kahden palan samanaikainen menetys silti mahdollistaa täydellisen palautumisen.

  Yksittäiselle koneelle oletus on suorakirjoitus (`1+0`), ei ylimääräistä redundanssia.

  Mitä enemmän klusterissa on solmuja, sitä useammalle datalohkolle tarkistuslohkot voi jakaa, mikä laskee yksikkökiintolevyn varastointikustannusta.

  3 solmun pieni klusteri voi käyttää `2+1`, joka vaatii vain 1,5-kertaisen tilan ja säästää 50 % kiintolevyjä verrattuna kolmeen kopiaan; 6 kiintolevyä tai enemmän voi käyttää `4+2`, joka sallii samalla 1,5-kertaisella tilaa kahta samanaikaista kiintolevyn vaurioitumista; 10 kiintolevyä tai enemmän voi käyttää `8+2` tai `16+4`, vaatii vain 1,25-kertaisen tilan ja säästää yli 58 % kiintolevyjä verrattuna kolmeen kopiaan.

- Hitaat kiintolevyt ohitetaan ja lukeminen tapahtuu samanaikaisesti:

  Järjestelmä seuraa jokaisen kiintolevyn terveydentilaa reaaliajassa ja ohittaa automaattisesti hitaat tai vialliset kiintolevyt.

  Luettaessa useista kiintolevyistä haetaan samanaikaisesti; kun `K` palaa on kasattu, täydellinen data rekonstruoidaan välittömästi, ja yksittäinen hidas kiintolevy ei hidasta koko vastausta.

- Taustatyöskentelyn itsesanehtyminen ja automaattinen luovutus:

  Taustatyöskentelys tekee säännöllisiä tarkastuksia ja korjaa vaurioituneet tai puuttuvat datapalat.

  Kun online-luku- ja kirjoitustoiminto on vilkas, itsesanehtymistehtävät auttaa hitaammaksi, jotta ne eivät varaa liikennevirtaa.

#### Kerrostettu läpinäkyvä pakkaus

- Käytöstä riippuva pakkaus:

  Perustasolla on integroitu puhtaasti Rustilla toteutetut `mzstd` (Zstandard) ja LZ4.

  Kuuma data käsitellään ultra-nopealla paketilla minimoida viivettä; lämpimä ja kylmä data käsitellään korkealla kompressiolla `mzstd` ja tukevat yhteistä sanastoa; perustietokantarekordeille, JSON-datalle, loggille ja tekstille voi säästää lisää 50–75 % tilaa.

- Pakkausttomat datat ohitetaan automaattisesti:

  Pakatut muodot kuten JPEG, PNG, WebP, MP4, GZIP ja salaattu high-entropy data tunnistetaan automaattisesti; jos dataa ei voi pakata, se kirjoitetaan suoraan alkuperäisessä muodossaan, eivätkä CPU-sykkejä haasteta; jos pakkaus tukee vain minimiparannuksen, alkuperäinen data säilytetään automaattisesti.

- Yhdessä toimiva kustannusten lasku:

  Erasure coding yhdessä läpinäkyvän paketin kanssa vähentää perinteiseen epapattuun kolmen kopioita -malliin verrattuna yleiselle tekstille ja rakenteiselle datalle kiintolevyn käyttöä jopa neljäsosaan tai kahdeksasosaan.

#### Online kuuma laajennus ja hienovarainen poisto

- Uuden poolin online-kehitys (esim. `2+1` → `8+2`):

  Olemassa olevien varastopoolien `K+M` on kiinnitetty kiinnitettynä, ja laajennus ei vaadi vanhojen kiintolevyten tyhjästyttämistä ja datan uudelleenlaskemista.

  Kun klusteria laajennetaan pienemmästä skaalasta, riittää lisätä uudet koneet säästävämmälle suhteelle (esim. `8+2`) konfiguroituna uudeksi pooliksi; järjestelmä predeterminoi, että kaikki uudet solmut ovat online, kiintolevyten määrä matchaa eikä osoitteissa ole konflikteja, ja pooli voi ottaa toimintaan atomisesti, jatkuvasti ilman käyttökatkoksia.

  Joka solmu seuraa taustalla klusterin topologian muutoksia, ja solmujen lisääminen tai poistaminen tai osoitteiden vaihdon yhteydessä yhteydet refreshautetaan automaattisesti, ei tarvitse käynnistää palvelua uudelleen.

- Uuden datan ohjaus painon mukaan:

  Jokainen pooli voi itsenäisesti säätää kirjoituspainonsa. Kun uusi pooli on online, nostetaan paino, ja uusi data ohjautuu automaattisesti säästävämmälle poolille; vanha data säilyy vanhassa poolissa ja lukee normaalisti.

- Nopeatuen tyhjennys ja vanhan poolin turvallinen eläke:

  Kun vanha `2+1` pooli tai vanhat koneet halutaan poistaa, asetetaan vanhan poolin paino 0:aan, jolloin se siirtyy tyhjenmiseen.

  Taustatyöskentelys siirtää vanhaa dataa uuteen pooliin nopeuslimitoidusti, tuki checkpoint-jatkaminen ja sisältövalidointi; indeksit siirretään, ja vanha data poistetaan; samanaikaisen kirjoituksen tapauksessa ohitetaan automaattisesti, ja kun tyhjennys on valmis, vanha pooli tai vanha kone voidaan turvallisesti poistaa tai palauttaa.

#### Konsensusprotokollat ja konsistentti reititys

- QuePaxa-witnessin konsensus:

  Perustuu itsenaiseen [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io), joka hallitsee klusterin jäseniä, palojen omistajuutta ja master-standby-kaikkia ilman erillistä metadata-klusteria.

  Normaalissa tilassa yksi verkko-Round Trip voi vahvistaa commit; verkkojitteriä tai solmuvirheitä tapahtuessa, konsensus konvergoituu automaattisesti, jotta ei synny split-brainiä.

- MementoHash-konsistentti reititys:

  Perustuu [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), joka kartaa palat tasaisesti kaikkiin solmuihin ilman painavia virtuaalisolmurengas.

  Uuden solmun lisääminen tai poistaminen siirtää vain sen pieni osuus datasta, välttää laajennuksen aiheuttamaa data siirtoa koko verkossa.

#### Paikallinen kansio ja Linuxin raw kiintolevyn suorakirjoitus

Kehityksessä ja kevyessä asennuksessa suoraan paikallisen kansion luku ja kirjoitus, valmiina käytettäväksi.

Linux-tuotantoklusterit voivat ottaa paljaat kovalevyt haltuunsa suoraan, ohittaen tiedostojärjestelmän ja vähentäen ylimääräistä overheadiä.

### Relaatiotietokantakerros

Objektivarauksen kerroksen päälle rakennettu jakautunut relaatiotietokanta, joka on natiivisti PostgreSQL-yhteensopiva ja yhdistää yksikkoneen kevyen suorituskyvyn vaakasuoran skaalautuvuuden.

#### PostgreSQL-yhteensopivuus

- Natiivin protokollan ja ekosysteemin yhteensopivuus:

  Suora yhteensopivuus PostgreSQLin linjaprotokollan kanssa: `psql`:llä ja olemassa olevilla kielikohtaisilla drivereillä voidaan yhdistää saumattomasti ilman liiketoimintakoodin uudelleenkirjoittamista.

  Tukee täydet transaktiot, kyselyoptimoinnin, online-kaaviovaihdot ja loogisen replikaation; voi toimia itsenäisenä pääkantanä tai tilata olemassa olevan PostgreSQL-loogisen replikaatiovirran varauksiin, read-only-virtaukseen tai sujuvaan migraatioon.

- Valmiit sisäänrakennetut laajennukset:

  Olemme kirjoittaneet seuraavat yleiset PostgreSQL-laajennukset uudelleen Rustiin ja sijoittaneet ne suoraan moottoriin – ei vaadi ulkoisia dynaamisia kirjastoja, aktivointi tapahtuu ajamalla `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): vektorivarastointi ja samankaltaisuushaku, jota käytetään agenttien muistiin ja semanttiseen hakuun.
  - [pg_cron](https://github.com/citusdata/pg_cron): tietokantaan sisäänrakennetut ajoitetut tehtävät, jotka ajetaan säännöllisesti SQL-kyselyitä standardin Cron-syntaksilla.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): trigrammien perusteella tehtävä tekstin sumuinen osuma ja samankaltaisuushaku.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): yleiset kryptograafiset funktiot, kuten hajautus, kryptaus ja salasanatiivistykset.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): monen muotoisten standardien mukaisien globaalien yksilöllisten tunnisteiden (UUID) generointi.
  - [citext](https://www.postgresql.org/docs/current/citext.html): kirjainkokoa ei huomioiva merkkijono, jota käytetään usein sähköpostiosoitteissa ja käyttäjänimissä.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): poistaa useiden kielten merkkien aksentit, mikä helpottaa yhdenmukaista hakuun.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): lasketaan merkkijonojen muokkausetäisyys ja ääntämysten samankaltaisuus.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): tallentaa kevyet avain–arvo-parit yhteen sarakkeeseen.

  Lisäksi moottori tukee natiivisesti kiinan kielen ja monikielistä täystekstinhakua, ja tarjoaa natiivin C-laajennuksen yhteensopivuuskerroksen, jolla voidaan ladata ulkoisia PostgreSQL-laajennuksia tarpeen mukaan.

#### Avain–arvo-moottori objektivarauksen päällä

- Objektivaraukseen perustuva jakautunut moottori (ks. [SlateDB](https://github.com/slatedb/slatedb)):

  Perinteiset tietokannat kirjoittavat taulut ja indekset suoraan paikallisiksi tiedostoiksi, jotka ovat rajoittuneita yksikkoneen kapasiteettiin ja tiedostokahvojen määrään.

  AnyDB seuraa [SlateDB](https://github.com/slatedb/slatedb):n lähestymistapaa ja rakentaa jakautuneen LSM-moottorin suoraan objektivarauksen kerroksen päälle: kirjoitukset tallennetaan ensin etukäteispäivityspäiväkirjaan, ja datan tallennettua levylle muodostuu muuttumattomia jäsenneltyjä datatiedostoja ja versiomaniifestteja, jotka kaikki siirretään objektivaraukseen.

  Verratuna perinteisiin kolmikopioisiin jakautuneisiin tietokantoihin (jotka tallentavat tiedot kolmena kopiona ja jokainen suorittaa yhdistämisen erikseen), suoraan objektivaraukseen tallennus perii luonnostaan virhekorjauskoodauksen ja läpinäkyvän kompression edut: kovalevytilasta säästetään yli puolet ja poistetaan monikopio-yhdistämisestä aiheutuva ylimääräinen kirjoittaminen ja laskentahukka.

  Taustalle jäävä datatiedostojen yhdistäminen ja rosanpoisto suoritetaan vain kerran, ja se voidaan siirtää erilliseen prosessiin `anydb-compactd`, joka asennetaan edulliselle koneelle ja ajaa asynkronisesti ilman online-kyselyjen CPU- ja levykaistan varastamista.

- Objektivarauksen ja tietokantamoottorin fuusio poistaa etäkuulutuksen kulut:

  Markkinoilla yleinen «tietokanta + pilveen objektivarauksen» ratkaisu: jokainen logintallennus tai kylmän datan nouto kulkee HTTPS-yhteydellä ulkoiseen S3-palveluun, joka vaatii domainin ratkaisun, salauksen kättelyn, allekirjoituksen ja luottamusvarmistuksen sekä gatewayn reitityksen. Yksittäinen pyyntö kestää tyypillisesti 10–50 ms, ja pitkän hännän pituus ylittää usein 50–150 ms. Tiheät kirjoitukset tuottavat myös huomattavat API-kutsun kustannukset.

  AnyDB sulattaa objektivarauksen ja tietokantamoottorin yhteen järjestelmään, ohittaen täysin ulkoisen S3-gateway-ketjun:

  Yksikkoneella tai tallennusta ja laskentaa yhdistävillä solmuilla tietokantamoottori kutsuu suoraan objektivarauksen kerrosta samassa prosessissa, ilman verkkosarjoituksen overheadiä, käyttäen suoraa paikallista NVMe-lukua ja kirjoitusta – yksittäinen kysely–vastaus on 0,1–0,5 ms luokkaa.

  Monisolmuisessa klusterissa, vaikka luku ja kirjoitus olisivat eri koneilla, solmut välillä käyttää kevyet QUIC-binäärisata pitkät suorat yhteydet (lisäverkollossa oletus on salaamaton suora siirto CRC32C-tarkistuksella, ja julkisella verkolla kahdensuuntainen TLS-salaus aktivoituu tarvittaessa). Likeyhteydessä yksittäinen kysely–vastaus on tyypillisesti 0,5–2 ms.

  Arvioitu kokonaistulos: verrattuna ulkoisen pilveen objektivarauksen arkkitehtuuriin, AnyDB laskee viiveen tyypillisesti 10–50-kertaiseksi (kymmenistä millisekunteista sub-millisekuntiin tai 1–2 ms) kahdella keskeisellä polulla – transaktiologi synkronisoi ja kylmien kyselyjen palautus – ja poistaa täysin ulkoisen objektivarauksen per-pyyntö-kustannukset.

  8-ydین YCSB-benchmarkissa mittaustulokset: lopullinen SQL-pistehaku mediana-viive on n. 0,13 ms, luku–kirjoitus-seka kuormituksessa mediana-viive on n. 0,86 ms, ja kokonaisviive on lähes paikallisen tietokannan tasoa.

#### Kaksitasoinen hybridi-cache ja tarpeenmukainen kylmä luku

- Muisti + paikallinen levy: kaksitasoinen hybridi-cache (ks. [foyer](https://github.com/foyer-rs/foyer)):

  Jotta saataisiin sekä objektivarauksen matala hinta ja rajaton kapasiteetti että paikallisen tietokannan matala viive, moottori toteuttaa ydintä kohden lukelottoman kaksitasoisen hybridicachen [foyer](https://github.com/foyer-rs/foyer):n lähestymistavalla.

  Ensimmäinen taso käyttää muistissa olevaa `S3-FIFO`-cachea, toinen taso käyttää paikallista NVMe-aluelevy-cachea, ja taajusfiltraattori varmistaa, että vain toistuvasti käydyt kuuma datanpalat pääsevät levylle, mikä estää harvinaiset laajojen taulujen skannaukset tyhjentämästä kuumaa cachea.

  Samalle datablokille tulevat samanaikaiset back-end-kyselyt sulautetaan automaattisesti ja poistetaan duplikaatit, jotta kuuman cacheen epämääräinen osuma ei aiheuta cachen läpimurtoa.

- Tarkka tarpeenmukainen kylmä luku:

  Kun kylmä kysely ei osumaa cacheen, ei tarvitse ladata koko datatiedostoa.

  Pistehaku hakee oletusarvoisesti 16 KB:n datablokin (säädettävissä 4 KB–64 KB) tarkalla alueella, ja kun kylmän tiedoston loppu luetaan ensimmäistä kertaa, indeksi ja suodatin haetaan yhdessä 64 KB:n blockilla.

  Alueen skannaaminen yhdistää vierekkäiset lohkot automaattisesti enintään 1 Mt:n jatkuviksi lukuoperaatioiksi, mikä tasapainottaa kylmäkäynnistyksen viivettä ja sekventiaalista läpäisykykyä.

#### Tilattoman laskennan ja kestävyyden varmistaminen

- Laskentakerros on tilaton, joten kapasiteettia voidaan skaalata milloin tahansa eikä solmun kaatumisesta aiheudu taakkaa:

  Yhteyksistä ja kyselyjen suorittamisesta vastaava SQL-portti on täysin tilaton, eikä se säilytä paikallisesti mitään pysyvää dataa. Solmuja voidaan lisätä tai poistaa liikenteen mukaan milloin tahansa.

  Myös fragmenttien luku- ja kirjoitustoiminnoista vastaavat avain-arvo-laskentasolmut eivät ole riippuvaisia paikallisesta levystä auktoritatiivisen datan säilyttämisessä: muistissa toimivat kirjoituspuskurit ja kaksitasoinen välimuisti ovat vain milloin tahansa hylättävissä olevia nopeutuskertoja. Solmut hallitsevat fragmentteja ainoastaan vuokraan perustuvien yksinoikeuspalvelujen kautta.

  Jos jokin laskentasolmu sammuu odottamatta, se lopetetaan väkisin tai poistetaan verkosta, sitä ei tarvitse pelastaa manuaalisesti eikä paikallista levyä tarvitse kopioida.

  Kun vanhan solmun vuokra päättyy (oletusarvoisesti 15 sekunnin kuluttua, mutta arvo voidaan määrittää tarpeen mukaan) tai se luovuttaa tehtävänsä aktiivisen sammutuksen yhteydessä, muut klusterin solmut ottavat fragmentin automaattisesti haltuunsa: ensin objektiliitäntäkerroksessa nostetaan aito este atomisesti lisäämällä aikaleimaa, mikä torjuu suoraan vanhalle solmulle mahdollisesti jääneet viivästyneet kirjoitukset ja estää split-brain-tilanteen; tämän jälkeen objektiliitäntäkerroksesta luetaan uusinta luetteloa ja toistetaan levylle kirjoittamatta jääneet lokit, jolloin palvelu voidaan palauttaa nopeasti.

- Kestävyyden varmistaminen (vahvistetut transaktiot eivät katoa):

  Kaikki relaatiotietokannan transaktioiden vahvistukset – olivatpa ne yhden fragmentin tai fragmenttien välisiä – ohjataan pakollisesti synkronisen ryhmävahvistuksen kautta: useiden samanaikaisten transaktioiden ennakointilokit (WAL) tallennetaan yhdessä erinä, ja asiakkaalle voidaan ilmoittaa vahvistuksen onnistumisesta vasta sen jälkeen, kun ne on tallennettu objektiliitäntäkerrokseen ja vahvistus vastaanotettu.

  Monisolmuisessa klusterissa lokit tallennetaan alustan tarjoaman useiden koneiden välisten redundanssien kautta. Kunhan asiakas on vastaanottanut `COMMIT`-toiminnon onnistumisilmoituksen, vahvistettu data ei katoa missään tapauksessa, vaikka laskentasolmu sammuisi seuraavalla millisekunnilla (nolla datan menetystä). Vahvistamattomat transaktiot puolestaan kääntyvät automaattisesti takaisin vikojen palautumisen jälkeen.

  Alustan avain-arvo-moottori tarjoaa lisäksi valinnaisen epäsynkronisen erätallennustilan, jota voidaan käyttää tarpeen mukaan välimuistintyyppisissä skenaarioissa, joissa erittäin lyhytaikainen datan menetys on hyväksyttävää ja tavoitteena on maksimoida läpäisykyky. Vakiomukaiset SQL-transaktiot takaavat oletusarvoisesti tiukasti synkronisen tallennuksen.

#### Jakautuneiden transaktioiden toteutus

- Keskittymätön aikastandardointi ja moniversioinen pikakuva:

  AnyDB ei ole riippuvainen erillisestä keskittyneestä aikastandardointipalvelimesta, mikä poistaa keskittyneen yksittäisen suorituskykypullonkaulan ja solmujen välisen aikaleiman hakemiseen liittyvän ylimääräisen menopaluuviiveen.

  Jokainen solmu käyttää seka-logiikkakelloja (HLC) luodakseen globaalisti monotonisesti kasvavia version aikaleimoja. Kaikki data tallennetaan useina versioina avaimen ja aikaleiman perusteella, ja lukupyynnöt lukevat suoraan vastaavan pikakuvan version, joten luku- ja kirjoitustoiminnot eivät estä toisiaan.

- Paikallinen kirjoituspuskuri ja kevyet tallennuspisteet:

  Transaktion suorituksen aikana tehdyt muutukset puskuroidaan ensin paikalliseen päällyskerrokseen, eivätkä ne saastuta alustavaa tallennusta ennen vahvistusta.

  Sisäkkäiset `SAVEPOINT`-käskyt ja osittaiset peruutukset kumoavat vain kyseisen alitransaktion muuttamat avaimet. Kuormitus on suoraan verrannollinen alitransaktion muutosten määrään, mikä soveltuu monimutkaiseen liikelogiikkaan ja virheenkäsittelyyn.

- Yhden fragmentin nopea polku ilman koordinointia:

  Valtaosa yhden tietokannan tai yhden fragmentin transaktioista ei tarvitse monimutkaista kaksivaiheista vahvistusta.

  Jos kaikki muutokset kohdistuvat samalle fragmentille vahvistuksen yhteydessä, moottori tarkistaa fragmentin sisällä kirjoitusten ristiriidat ja esiehtot sekvenssissä. Yhdellä synkronisella ryhmävahvistuksella lokit kirjoitetaan ja toimenpide astuu atomisesti voimaan ilman ylimääräisiä transaktiotilarekistereitä tai solmujen välistä koordinointikuormaa.

- Fragmenttien välinen kaksivaiheinen vahvistus tarpeen mukaan:

  Kun yksi transaktio muuttaa samanaikaisesti useita fragmentteja, se päivitetään automaattisesti kaksivaiheiseksi vahvistukseksi, jossa pääavain toimii ainoana atomisena vahvistuspisteenä:

  Ensimmäinen vaihe (valmistelu): kaikkiin osallistuviin fragmentteihin kirjoitetaan samanaikaisesti kestävät aikomuslukot (joihin tallennetaan pääavaimen sijainti ja vanhenemisaika) sekä odottavat merkinnät, ja ne tallennetaan synkronisesti levylle. Jos jokin fragmentti havaitsee ristiriidan, prosessi keskeytetään välittömästi ja aikomuslukot poistetaan.

  Toinen vaihe (pääavaimen atominen vahvistus): pääavaimen fragmenttiin kirjoitetaan vahvistettu tila ja vahvistuksen aikaleima, ja ne tallennetaan synkronisesti levylle. Kun tämä vaihe onnistuu, koko jakautunut transaktio katsotaan astuneen atomisesti voimaan. Vaikka koordinoiva solmu kaatuisi tässä vaiheessa, jäljelle jääneitä aikomuslukkoja tarkastelevat myöhemmät pyynnöt selvittävät automaattisesti pääavaimen tilan, vievät vahvistuksen eteenpäin tai poistavat vanhentuneet lukot.

  Kolmas vaihe (muiden fragmenttien voimaantulo): muiden osallistuvien fragmenttien aikomuslukot muutetaan samanaikaisesti virallisiksi dataversioiksi, ja lukorekisterit poistetaan.

- Täydellinen eristystaso ja pessimistiset rivilukot:

  Alkuperäinen tuki kattaa PostgreSQL-standardin `READ COMMITTED` (oletusarvo, jokainen lause lukee uusimman vahvistetun pikakuvan), `REPEATABLE READ` (transaktiotason pikakuvieristys) sekä jakautuneen `SERIALIZABLE` (vahvistuksen yhteydessä tarkistetaan luettujen tietojen joukko ja predikaattien aikaleima, jotta kirjoitusten vinoutuminen estetään).

  Samalla tuetaan pessimistisiä rivilukkoja `SELECT ... FOR UPDATE`- ja `FOR SHARE`-kyselyillä. Suuren kilpailun kohteena olevien rivien päivitykset joutuvat suoraan jonoon odottamaan lukkoa, mikä estää optimistisen uudelleenkokeilun turhaa pyörimistä.

#### Rajattomat tietokannat ja rajattomat taulukot

Alkuperäisessä PostgreSQL:ssä jokaisen uuden tietokannan tai taulukon luominen edellyttää uuden hakemiston ja useiden fyysisten tiedostojen luomista tiedostojärjestelmään sekä järjestelmähakemistojen kopioimista. Tämä vie useita megatavuja levytilaa sekä huomattavan määrän pysyvää muistia ja tiedostokäsittelyjä, ja kymmenientuhansien tietokantojen tai taulukoiden luominen voi romahduttaa solmun.

AnyDB:ssä jokainen organisaatio, tietokanta ja taulukko on vain kevyt numeroitu etuliite yhtenäisessä, järjestyksessä olevassa avainavaruudessa. Kaikki rividata, indeksit ja järjestelmähakemistot tallennetaan yhtenäisenä avain-arvo-koodauksena.

Tietokannan tai taulukon luominen ei luo fyysisiä tiedostoja eikä varaa erillistä prosessia tai kiinteää muistipoolia. Tyhjän organisaation tai tietokannan luominen lisää levylle vain noin 1 kt metatietoa, ja tyhjän taulukon luominen vain muutaman sadan tavun taulukkorakenteen metatietoa.

Suoritusajan metatiedot ja datalohkot ladataan tarpeen mukaan, ja vapaana olevat tiedot poistetaan automaattisesti. Vaikka klusterissa olisi miljoonia älyagenttien luomia tietokantoja ja taulukoita, jotka pysyvät pitkään lepotilassa, muistikuorma on pyyntöjen puuttuessa lähes nolla. Pyyntö saapuessaan palvelu vastaa välittömästi, ja liikkeen äkillisen kasvun yhteydessä sama alustan fragmenttimekanismi skaalaa kapasiteettia horisontaalisesti automaattisesti.

#### Pitkän aikavälin suunnitelmat

Jatkossa samalle alustalle laajennetaan Valkey-, MariaDB- ja Oracle-protokollien tuki.

Kyse ei ole yksinkertaisesti useiden tietokantojen pakkaamisesta samaan prosessiin, vaan ratkaisu perustuu alustavan tason irrotettuun suunnitteluun:

- Protokollat ja tallennuksen suorittaminen irrotetaan toisistaan:

  Objektiliitäntäkerros, jakautuneiden transaktioiden avain-arvo-osuus, indeksit, täystekstihaun komponentit sekä yleiset SQL-kyselysuunnitelmat ja -suorittimet ovat kaikki irrallaan tietyn tietokannan linjaprotokollasta.

  Uuden tietokantaprotokollan lisääminen edellyttää ainoastaan vastaavan verkkoprotokollan ja kieliopillisen variantin toteuttamista; muuten voidaan hyödyntää suoraan jo testattua tallennus- ja suoritusytintä.

- Yhtenäinen monen vuokraajan eristys ja avainavaruuden erottelu:

  Verkkokuuntelu, organisaatioiden eristys, käyttöoikeuksien tarkistus ja reaaliaikainen käytön laskutus on alusta asti abstrahoitu moottorityypin mukaan. Eri protokollat tallentavat dataa erillisten avainavaruuden etuliitteiden alla eivätkä häiritse toisiaan.

  Kun tulevaisuudessa otetaan käyttöön useita tietokantaprotokollia, ylläpidettävänä pysyy edelleen vain yksi tallennusklusteri ja yksi ylläpitojärjestelmä. Jokaiselle tietokannalle ei tarvitse määrittää erillistä käyttöönottoa eikä varmuuskopiointia.

### Palvelimeton funktion suoritusympäristö

Cloudflaren avoimen lähdekoodin moottori [workerd](https://github.com/cloudflare/workerd) integroidaan palvelimeton funktion suoritusympäristöksi. Se tukee JavaScript- ja WebAssembly-koodin suorittamista suoraan, jolloin älyagentit ja kehittäjät voivat ottaa liikelogiikan käyttöön suoraan datan yhteyteen.

- Suora yhteys tietokantaan, objektiliitäntään ja sähköpostiin samassa prosessissa:

  Funktio toimii AnyDB:n samassa palvelujärjestelmässä, ja sisäänrakennettujen sidosten avulla se voi käyttää suoraan oman organisaationsa tietokantaa (joko vain-luku- tai luku-/kirjoitustilassa), objektiliitäntäkonttia sekä sähköpostin lähetysominaisuuksia.

  Liikelogiikan ei enää tarvitse koota ulkoisia yhteysmerkkijonoja ja lukuisia kolmansien osapuolten rajapintakoodeja, mikä poistaa myös ulkoverkon porttien kautta kulkevan ylimääräisen viiveen.

  Samalla tarjotaan salausavainten hallinta, standardin mukaiset `fetch`-pyynnöt sekä lähtevien verkkoyhteyksien käyttöpolitiikan hallinta.

- Atominen julkaisu ja transaktioiden käynnistämät tapahtumat:

  Koodipaketti julkaistaan ja vaihdetaan atomisesti versionumerolla luodun luettelon avulla, ja käyttöönoton yhteydessä siihen liittyvät ajoitetut tehtävät päivitetään automaattisesti.

  Sisäänrakennettu tietokannan transaktioiden lähetyslaatikkoon perustuva tapahtumien käynnistysmekanismi rekisteröi käynnistystapahtuman samassa transaktiossa, jossa data kirjoitetaan tietokantaan. Näin datan vahvistaminen ja funktion käynnistyminen pysyvät tiukasti yhtenevinä, ja epäonnistuneet toimitukset yritetään uudelleen eksponentiaalisen viiveen mukaisesti.

- Monen vuokraajan eristys ja resurssien rajoittaminen:

  Toimii V8:n eristetyssä hiekkalaatikossa, hallitsee samanaikaisten instanssien määrän ydin kerralla ja asettaa rajan yksittäisen instanssin muistille (oletusarvoisesti 64 Mt) sekä yhden suorituksen aikakatkaisulle (oletusarvoisesti 30 s), jotta poikkeukselliset skriptit eivät kaataisi solmua.

### Ajoitustehtäväkerros

Jakautuneen avain–arvo-alustan varaan rakennettu yhtenäinen ajoituskerros, jossa yksi moottori kattaa sekä tietokantojen periodiset tehtävät että palveluttomien funktioiden ajoitetut herätteet, joten ulkoista ajoitusjärjestelmää ei tarvitse asentaa erikseen.

- Yhteensopiva `pg_cron`-järjestelmän ja palvelujen välisen ajoituksen kanssa:

  Tietokannan sisäinen natiivi yhteensopivuus `pg_cron` 1.6:n kanssa: standardilla SQL:llä hallitaan periodisia ja kertaluonteisia ajoitettuja tehtäviä sekä tarkastellaan niiden suoritushistoriaa.

  Sama ajoitusmoottori voi suunnitelmassa käynnistää suoraan palveluttomia funktioita tai tapahtumavirtoja, mikä soveltuu esimerkiksi datan säännölliseen siivoukseen, raporttien ajoitettuun koostamiseen ja tekoälyagenttien ajoitettuun herättämiseen.

- Jakautunut päällekkäisten suoritusten estäminen ja vikojen korjautuminen:

  Ajoitustila tallennetaan pysyvänä jakautuneen avain–arvon osiin, ja suorituksen omistajuus määritetään osien aikavallien ja tehtävän vuokra-ajan (oletusarvoisesti 30 s) perusteella.

  Jokainen erääntynyt tehtävä omistetaan yhdellä hetkellä vain kerran pätevän pääsolmun toimesta. Jos suorittava solmu kaatuu kesken, toinen solmu ottaa tehtävän automaattisesti hoitoonsa vuokra-ajan päätyttyä, joten tehtäviä ei jää suorittamatta eikä niitä suoriteta päällekkäin.

- Tapahtumapohjainen herätys ja samanaikaisuuden hallinta:

  Ajoitussilmukka nukkuu ja herää täsmälleen lähimmän erääntymisajan mukaan. Uusien tehtävien kirjoittaminen tai osien vaihtuminen käynnistää välittömän reagoinnin, mikä välttää CPU:n kulutuksen tiheästä turhasta kyselyloopista. Samalla yksittäisen solmun enimmäissamanaikaisuus rajataan, jotta keskittyneet käynnistykset eivät kaataisi alavirtaan olevia palveluja.

### Sähköposti, varmenteet ja verkkotunnusten nimitulkinta

Suunniteltu skenaarioon, jossa koko verkkosivusto otetaan käyttöön yhdellä lauseella: verkko- ja viestintäinfrastruktuuri otetaan käyttöön tarpeen mukaan, ja jaetaan samat tallennus- ja monivuokraajan käyttöoikeusjärjestelmät:

- Sähköpostipalvelu: sisään- ja lähtevän postin käsittely otetaan käyttöön tarpeen mukaan, ja sähköpostit voidaan käsitellä yhdessä palveluttomien funktioiden kanssa.
- Varmennetietojen automaattinen hankinta: verkkotunnusten TLS-varmenteet tarkistetaan, tallennetaan ja jaetaan keskitetysti, mikä yksinkertaistaa useiden verkkotunnusten HTTPS-ylläpitoa.
- Valtuutettu verkkotunnusten nimitulkinta: sisäänrakennettu UDP- ja TCP-pohjainen valtuutettu nimitulkintapalvelu mahdollistaa sivuston majoituksen yhdessä ratkaisussa yhdessä tietokannan ja objektitallennuksen kanssa.

### Monivuokraajan hallintakerros

Yhtenäinen monivuokraajamekanismi kattaa kaikki protokollat ja mahdollistaa valtavan määrän organisaatioiden turvallisen jakamisen samalla klusterilla.

- Kevyt eristys:

  Organisaatiot ja tietokannat eristetään toisistaan tietotilassa ja käyttöoikeuksissa. Vapaana olevat organisaatiot eivät käytä juuri lainkaan pysyviä säikeitä tai muistia.

- Aikakatkaisut ja kiintiöt:

  Tuki neljän tason aikakatkaisuille organisaatio-, tietokanta-, rooli- ja istuntatasolla, sekä PostgreSQLin ja S3:n resurssikiintiöiden yhtenäinen rajoitus.

- Reaaliaikainen mittaus:

  Laskenta-, luku-, kirjoitus- ja tallennuskäyttöä seurataan jatkuvasti organisaatioittain, mikä helpottaa suoraan laskutukseen ja kustannusten jakamiseen integroitumista.

### Miten kerrokset integroidaan

Kerrostaminen ei tarkoita useiden mikropalvelujen välistä viestintää. AnyDB yhdistää kaikki toiminnot yhdeksi kokonaisuudeksi kahden mekanismin avulla.

- Saman prosessin suorat yhteydet ja solmujen välinen läpinäkyvä vaihtaminen:

  Yhden koneen käyttöönotossa kerrokset kutsuvat toisiaan suoraan samassa prosessissa ilman verkon serialisointikustannuksia.

  Kun järjestelmä jaetaan useille koneille, sama käyttöliittymä vaihtaa automaattisesti solmujen välisten QUIC-verkkokutsujen käyttöön (sisäverkossa oletusarvoisesti salaamaton yhteys + CRC32C-tarkistus kustannusten pienentämiseksi, julkisen verkon yli kaksisuuntainen TLS-salaus ja -todennus). Ylemmän tason logiikka säilyy ennallaan.

- Tarpeenmukainen rajaus ja hakemistopohjainen roolien orkestointi:

  Palvelin tukee moduulien käännösaikaisen rajauksen tarpeen mukaan. Suoritusajassa riittää, että konfiguraatiohakemistoon sijoitetaan vastaava `.nt`-tiedosto, jolla määritetään kyseisen koneen rooli.

  Samalla mielikuvalla voidaan käynnistää joko kaikkitoimintojen yhden solmun instanssi tai jakaa sen pelkäksi tallennussolmuksi, konsensusvahvistussolmuksi, taustalla toimivaksi yhdistelysolmuksi tai tilattomaksi protokollaväliaukoksi.

## Arkkitehtuurin edut

### Tiheästi pakatut mikrotietokannat ja erittäin vähäinen joutokäyntikustannus

- Yhden ytimen erittäin matala peruskulutus:

  Alustana toimii itse kehitetty ydin kohtainen yksisäikeinen suoritusympäristö [hio](https://atomgit.com/anydb/hio). Yhden ytimen pysyvä muistikulutus on alle 64 kt, ja ytimen sisäinen ajoitus on lukkoton.

  11 eri alustalla toimivassa fyysisessä laitteessa tehdyssä 103 vertailukokeessa suorituskyky oli keskimäärin ×1,4 parempi kuin yleisimmissä Rust-pohjaisissa asynkronisissa suoritusympäristöissä.

- Valtava määrä vapaana olevia yhteyksiä ei käytä juuri lainkaan muistia:

  Linuxissa 20 000 vapaana olevaa TCP-yhteyttä käytti testissä vain 311,2 KiB:n kestimuistia, mikä vastaa 15 tavua yhteyttä kohti (ks. [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Pitkään vapaana olevat istunnot kuivataan ja asetetaan automaattisesti lepotilaan, jolloin vapaa fyysinen muisti palautetaan käyttöjärjestelmälle.

- Vapaana olevat mikrotietokannat eivät pidä yllä pysyviä prosesseja:

  Organisaatiot ja tietokannat eristetään kevyesti samassa avaintilassa. Vapaana oleville tietokannoille ei varata erillisiä prosesseja tai kiinteitä muistialueita, joten yhdellä koneella voidaan ylläpitää valtava määrä lepotilassa olevia tietokantoja.

### Tallennuskustannusten merkittävä lasku

- Poistokoodin yhdistäminen läpinäkyvään pakkaamiseen:

  Poistokoodi säästää jo perinteiseen kolmen kopion ratkaisuun verrattuna 50–58 % tai enemmän kiintolevytilaa. Kun siihen yhdistetään `mzstd`- ja LZ4-pohjainen kerros läpinäkyvä pakkaus, strukturoitujen ja tekstipohjaisten tietojen todellinen levykäyttö voi laskea neljäsosaan tai kahdeksasosaan perinteisen pakkaamattoman kolmen kopion ratkaisun tasosta.

- Ulkoinen objektitallennuslasku jää pois:

  Tiedot tallennetaan suoraan omille kiintolevyille, joten ulkoisesta pilviobjektitallennuksesta aiheutuvat pyyntö- ja lähtevän datan kulutuksen maksut jäävät pois.

### Yhden tietokannan ylärajan ylitys ja sujuva vaakasuuntainen skaalaus

- Erityisen kevyt alku, eikä tietokannan siirtoa tarvita datamäärän räjähdysmäisessä kasvamisessa:

  Toisin kuin yhden tietokannan ratkaisut, jotka rajoittuvat 10 Gt:aan ja yksipisteisen kirjoittamisen, AnyDB perustuu luontaisesti jakautuneeseen ositustallennukseen.

  Helposti luodut mikrotietokannat laajenevat automaattisesti osien ja solmujen yli liikenteen kasvaessa, eikä palvelua tarvitse sammuttaa tietokantojen jakamiseen tai moottorin vaihtamiseen.

- Taustalla toimiva yhdistely ja verkkokyselyjen erottaminen:

  Suurta levykäyttöä aiheuttava tietojen yhdistely ja talteenotto voidaan siirtää erillisille edullisille koneille, mikä pitää korkean samanaikaisuuden aikana kyselyviiveen vakaana.

### Yksi alusta kattaa koko pinon ja pienentää ylläpitokustannuksia

- Useiden ulkoisten palvelujen yhdistely jää historiaan:

  Yksi mielikuva tarjoaa yhdessä tietokannan (mukaan lukien vektorihaku ja kokotekstihaku), S3-objektitallennuksen sekä tarpeen mukaan käytettävät verkkotunnusten nimitulkinnan, varmenteen automaattisen hankinnan, sähköpostin, ajoitustehtävät ja palveluttomien funktioiden suoritusympäristön.

  Avaimia ei tarvitse enää määrittää toistuvasti yli kymmeneen ulkoiseen pilvipalveluun. Yhden organisaation ympärille voidaan määrittää yhtenäisesti käyttöoikeudet, rajoitukset ja yhden napsautuksen palautus.

- Natiivi suojaus ja käytön mukaan laskutettavuus:

  Neljän tason aikakatkaisut, resurssikiintiöt ja reaaliaikainen käytön mittaus kattavat kaikki protokollat. Ne estävät hallitsemattomat tehtävät ja mahdollistavat suoran laskutuksen todellisen käytön perusteella.

## Yhden koneen kehitysohje

Virallinen mielikuva julkaistaan [Docker Hubissa](https://hub.docker.com/r/anydb/anydb) nimellä `anydb/anydb`. Se on saatavilla Linux AMD64- ja ARM64-arkkitehtuureille ja se on koottu ei-etuoikeutetusta `distroless`-ympäristöstä.

Mielikuva sisältää palvelinohjelman `anydbd`, asiakasohjelman `anydb` sekä oletusarvoisen yhden solmun konfiguraation. Käynnistyksen yhteydessä otetaan käyttöön objektitallennus, PostgreSQL, S3-väliauka ja hallinta- sekä valvontaliittymät.

### Käynnistä yhdellä komennolla

Hae mielikuva ja käynnistä pysyvän tilavaran sisältävä yhden solmun instanssi. Korvaa salasanat omillasi:

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Oletusarvoisesti avoimet paikalliset portit ovat seuraavat:

- `127.0.0.1:5432`: PostgreSQL-protokollan päätepiste. Oletuskäyttäjänimi ja -tietokanta ovat molemmat `anydb`.
- `127.0.0.1:9000`: S3-objektitallennuksen päätepiste. SigV4-allekirjoitusten tarkistus on oletusarvoisesti käytössä.
- `127.0.0.1:9187`: Ylläpidon hallintapäätepiste, joka tarjoaa `/livez`-elossaolotarkistuksen, `/healthz`-valmiustarkistuksen ja `/metrics`-mittariston.

Jos haluat liittää tiedot suoraan isäntäkoneen hakemistoon, suosittelemme käyttämään nykyistä käyttäjää vastaavaa `--user`-argumenttia, jotta ei-etuoikeutetussa kontissa (oletusarvoisesti UID `65532`) ei ilmene riittämättömiä kirjoitusoikeuksia:

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Tarkista solmun terveydentila

Varmista, että solmu on valmis, ja tarkista indikaattorien tulostus:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Voit myös suorittaa suoraan kuvioon sisään rakennetut diagnostiikkakomennot PostgreSQL-protokollapisteen tarkastamiseksi:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Yhdistä tietokantaan ja varmista pysyväistallennus

Kuvioon sisältyvä asiakasohjelma `anydb` mahdollistaa taulujen luomisen ja kyselyjen suorittamisen suoraan, vaikka isäntäkoneelle ei olisi asennettu `psql`:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Jos paikallisessa koneessa on `psql` tai jokin PostgreSQL-ajuri, yhdistä tavallisella tavalla:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Käynnitä kontti uudelleen ja varmista, että data on pysyväistallennettu alitason kohtuelementtitallennukseen:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Moniorganisaation hallinta ja S3-portti

Luo organisaatio sisään rakennetulla asiakasohjelmalla ja tarkista organisaatiolistaus:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Tarkista saman solmun S3-portti. Anonyymi pääsy juuripolkuun palauttaa S3-määrittelyn mukaisesti `403 AccessDenied`-vastauksen, mikä osoittaa, että varmentamisketju on toiminnassa:

```sh
curl -i http://127.0.0.1:9000/
```

Kun organisaatiolle on myönnetty pääsyavaimet, minkä tahansa S3-yhteensopivan SDK:n tai komentorivityökalun päätepisteen osoite voidaan määrittää osoitteeksi `http://127.0.0.1:9000`, jolloin kohteita voidaan lukea ja kirjoittaa samassa instanssissa.

### Paikallisen kehitysympäristön orkestrointi Compose-työkalulla

Pitkäaikaisessa paikallisessa kehityksessä suositellaan `compose.yaml`-tiedoston käyttöä salasanojen, datavoluitten ja terveyden tarkistusten hallintaan:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Käynnitä ja odota terveyden tarkistuksen läpäisyä:

```sh
docker compose up -d --wait
docker compose ps
```

Jos haluat yhtenäisen orkestroinnin, jossa on salasanaa vailla oleva verkkokonsoli (pgAdmin 4, DbGate jne.) tai natiivin PostgreSQLin vertailuympäristö, voit käyttää suoraan itsenäistä [kontin asennusvarastoa](https://github.com/anydb-run/docker) (Kiinalainen peilipalvelin: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Cluustarin asennusopas

Siirtyminen yksittäisestä koneesta cluustariin ei vaadi kuvion vaihtoa eikä ulkoisten koordinaatioelementtien tuomista.

Riittää, että jokaiselle isäntäkoneelle luodaan [NestedText](https://nestedtext.org/)-konfiguraatiokansio ja se liitetään osoitteeseen `/etc/anydb`, jolloin voidaan käynnistää kolmen solmun korkean saatavuuden cluustari tai edistynyt tallennuksen ja laskennan erotteluarkkitehtuuri.

### Portit ja verkon suunnittelu

Ulkoisten porttien (`5432`, `9000`, `9187`) lisäksi solmujen välinen QUIC-viestintä käyttää kolmea peräkkäistä UDP-porttia aloittaen osoitteesta `peer_listen` (oletus: `9200`–`9202`).

Varmista ennen asennusta, että cluustarin sisäverkon palomuurissa nämä UDP-portit on auki.

### Scenario 1: Kolmen solmun symmetrinen korkean saatavuuden cluustari

Oletetaan, että kolme sisäverkon isäntäkoneita ovat `10.0.0.1` (solmu 1), `10.0.0.2` (solmu 2) ja `10.0.0.3` (solmu 3), jotka yhdessä muodostavat kolmen kopion todistuskonsensuksen ja `2+1` korjauskoodin kohtepoolin, sietämällä yksittäisen solmun kaatumisen ilman datan menetyksiä tai palvelun keskeytyksiä.

Luo solmuun 1 konfiguraatiokansio `./conf` ja kirjoita seuraavat neljä tiedostoa:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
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

Solmujen 2 ja 3 osalta käytetään samaa kansiota, mutta muutetaan vain `node.nt`-tiedoston `node_id` ja `peer_listen` -kentät arvoihin `2` / `10.0.0.2:9200` ja `3` / `10.0.0.3:9200`.

Liitä kunkin isäntäkoneen paikallinen konfiguraatio- ja datakansio, ja käynnitä kontti isäntäkoneen verkon tilassa:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Kun kaikki kolme solmua on käynnistetty, varmista solmujen valmiustila ja todistuskonsensuksen jäsenet:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Tällöin kun dataa kirjoitetaan minkä tahansa solmun portaalle `5432` tai `9000`, se pysyväistallennetaan automaattisesti solmujen yli osioidun reitityksen ja kohtetason kautta. Sovelluskerros voi tarjota ulospäin yhdenmukaista pääsypistettä perinteisellä neljännen kerroksen kuormantajakaajalla.

### Scenario 2: Roolein erotteltu tallennuksen ja laskennan cluustari

Kun liikenne kasvaa, tilallinen tallennus ja tilaton laskentaovike voidaan asettaa erikseen, ja kukin taso skaalautuu itsenäisesti.

- Itsenäinen tilaton protokollaportti (esim. solmu 4 `10.0.0.4`):

  Sammuta `node.nt`-tiedostossa paikallinen tallennus ja konsensus, ja jätä vain reitituslista, joka osoittaa taustajärjestelmän cluustariin. Aseta konfiguraatiokansioon vain `pg.nt` tai `s3.nt`.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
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

- Itsenäinen asynkroninen tiivistämisysolmu:

  Konfiguroi `compact.nt` halvalla koneella ja aja `anydbd --roles compact` tai itsenäinen daemon `anydb-compactd`.

  Siirrä LSM-yhdistäminen ja roskankeruu pois online-kyselysolmista.

- Kaksisuuntainen TLS-turvaus datakeskusten välillä:

  Kun solmut viestivät julkisen verkon yli, `node.nt`-tiedoston `tls`-osioon on määritettävä täydelliset `peer_ca_cert`, `peer_cert` ja `peer_key` -kentät, jotta solmujen välinen kaksisuuntainen QUIC-varmennus ja salaus voidaan ottaa käyttöön.

- Linuxin tyhjän NVMe-kirjoitus:

  Tuotantotason tallennussolmu voi määrittää tyhjän lohkolaitteen polun `obj.nt`-tiedoston `nvme_li`-kentässä.

  Alustoessa tyhjää raakalevyä ensimmäistä kertaa laitteen identiteetti on vahvistettava eksplisiittisesti `--roles obj --init-raw-cluster <32-bittinen heksadesimaalinen cluustaritunniste> --init-raw-device <päälaite:toissijainen laite:bytetilavuus>` -parametreilla, jotta järjestelmälevyyn virheellinen kirjoitus vältetään.

### Konfiguraatioelementtien nopea viite

`node.nt`-tiedoston yleisimmin käytettyjen kenttien seloste:

- `node_id`: cluustarin ainutlaatuinen solmun tunnusnumero.
- `worker_core_cnt`: työttydinten määrä. Järjestelmä sitoo kullekin työttyölle oman tapahtelukierroksen ja varaa lisäksi infrarakenteen tydintä taustallepoistoon ja muutosvirtaan.
- `pin_cpu_li`: valinnainen CPU-tydintelistä (esim. `1,2,3,4`) tuotantoympäristön tydinvälisen eristämisen varten.
- `keyspace_prefix`: kaikkien moottorien yhteinen avainavaruuden logiikkaprefiksi.
- `data_dir`: paikallisten kohtuelementtien ja hakemistometa- tiedojen levypolku.
- `admin_listen`: terveyden tarkistusten, valvontaindikaattorien ja hallintalaitteiden kuunteluosoite.
- `peer_listen`: solmujen välisten QUIC-sisäisten kanavien kuunteluosoite.
- `consensus`: cluustarin tunnistetta `cluster_id`, konsensuksen jäsenet `consensus_peer_li`, siemenosoitteet `seed_li`, todistajat `witness_li` ja alkuperäinen osioiden määrä `shard_count`.
- `tls`: asiakkaan ja solmujen välinen siirroturvallisuusasetukset, sisältäen `mode` (`disabled`, `allow`, `require`), `cert`, `key` sekä solmujen välisen kaksisuuntaisen varmennuksen `peer_ca_cert`, `peer_cert` ja `peer_key`.
- Valinnaiset roolitiedostot: samaa kansiota sisältäen `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` ja `mail.nt`, jotka voidaan lisätä tai poistaa tarpeen mukaan.

## Rakentaminen lähdekoodista

Jos haluat leikata binääritiedostojen koon roolin mukaan tai osallistua ytimen kehitykseen, alusta ja käännä päävaraston juurihakemistossa:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Esimerkki rolien yhdistelmän itsenäisestä rakentamisesta:

```sh
# Vain tallennusperustan rakentaminen (kohteet, avain-arvo, konsensus ja tiivistäminen)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Vain PostgreSQLin ja S3-portin rakentaminen
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Yksittäisen varaston työhakemiston validointi, moduulikohtainen testaus ja offline-rakennusohjeet, ks. [Yksittäisen varaston rakentaminen ja testaus](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Liittyvät varastot ja lisälukemisto

- [Docker Hubin viralliset kuvat](https://hub.docker.com/r/anydb/anydb): Linuxin AMD64- ja ARM64-arkkitehtuureille esirakennetut kuvat.
- [Containereiden orkestrointi ja yhden napautuksen kehitysympäristö](https://github.com/anydb-run/docker): Yksittäisen solmun ja kaksoistietokannan kehitysorkestrointi, natiivin PostgreSQLin vertailuympäristö ja verkkokonsoli.
- [Yhteensopivuustestisarja](https://atomgit.com/anydb/compat): Päästä päähän -yhteensopivuustarkistus todellisia ajajia ja avoimen lähdekoodin sovelluksia varten.
- [Suorituskykyvertailun työhakemisto](https://atomgit.com/anydb/bench): YCSB-, TPC-H- ja objektivaraston sekoitetun kuorman vertailutestit.
