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

  Kun rajattomia mikrotietokantia voidaan luoda milloin vain ja ne pysyvät pitkään laiton, laitteisto jää kovan alle ja tehtävä tuntuu ylivoimaiselta.

- Ylläpidon korkeaa monimutkaisuutta:

  Kehityskustannusten lasken myötä "yhdellä lauseella tehdyn verkkosivun" luominen on muuttunut arkipäiväksi.

  Agenttien ympäristöjen rakentaminen ja avainten konfigurointi muuttuu uudeksi ylläpitokustannukseksi.

  Tietokantaa, objektivarastoa, domain-nimien hallintaa, todistuksia, sähköpostia ja ajoitettuja tehtäviä – niin ja niin.

  Monet palvelut toimivat itsenäisesti, mikä nostaa ylläpitokustannuksia.

- Skaalautuvuuden rajoitukset:

  [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/)-tyyppiset ratkaisut perustuvat SQLiteen ja objektivarastoon; ne ovat kevyitä käynnistyessään, mutta yksittäisen tietokannan kapasiteettia on rajattu 10 GB:aan, ja kirjoittaminen on sitoutettu yksipisteeseen sarjassa.

  Heti kun jokin hetkessä luotu sovellus kokee liikenteen tai datan räjähdyskasvun, se törmää nopeasti arkkitehtuuriin rajattuun kapasiteetin ja läpimenoasteen kattoon.

Uusi aikakausi vaatii uuden arkkitehtuurin.

AnyDB on luotu juuri tätä varten: se on rakennettu alusta asti Rust-kielessä ja on suunniteltu tekoälyn aikakauden äärettömän tietokannan tuen täyspilariseksi perustaksi.

AnyDB = objektivarasto + tietokanta + serverless-funktioruntime + ajoitetut tehtävät + sähköpostipalvelin + todistuksen automaattinen haku + domain-nimien ratkaiseminen + …

## Arkkitehtuurin edut

### Ääretön tietokantojen ja taulujen tuki

Perinteisessä tietokannassa jokaisen kanta- tai taululomituksen tekeminen vaatii tiedostojärjestelmälle uuden hakemiston ja useiden fyysisten tiedostojen luomisen sekä järjestelmäkansiorakenteen kopioinnin – jokainen vie useita megatavua levytilaa sekä merkittävän määrän muistia ja tiedostokahvoja. Kymmenien tuhansien kantojen kanssa solmu alkaa kajoontua.

AnyDB:ssä jokainen organisaatio, tietokanta ja taulu on kevyt numeroitu etuliite yhteisessä avainavaruudessa. Fyyttisiä tiedostoja ei luoda, eikä erillisiä prosesseja tai kiinteitä muistipinoja varata.

Uuden tyhjän organisaation tai tyhjän tietokannan luominen lisää levylle vain noin 1 kt metatietoa; uuden tyhjän taulun luominen vain muutamien satojen tavujen metatietoa.

Tiedot ja metatiedot ladataan tarpeen mukaan ja poistetaan automaattisesti tyhjillään ollessaan. Vaikka klusterissa olisi miljoonia agenttien luomia ja pitkään valmiustilassa olevia tietokantoja ja tauluja, muistivaja on lähes nolla ilman pyyntöjä ja vastaaminen välitön, kun pyyntöjä tulee.

### Yksi alusta kattaa koko pinon ja pienentää ylläpitokustannuksia

Yksi image kantaa kaikki verkkosivustojen takapäässä tarvittavat kyvyt – ota käyttöön tarpeen mukaan:

- Jakaantunut relaatiotietokanta (PostgreSQL-yhteensopiva, sisäinen vektorihaku ja täystekstihaku)
- S3-yhteensopiva objektitallennus
- Serverless-funktioruntime
- Jakaantunut ajastettu tehtävä
- Sähköpostipalvelin
- Varmenteiden automaattinen haku
- Vallitseva verkkonimi-resoluutio

Avaimia ei tarvitse enää määrittää toistuvasti yli kymmeneen ulkoiseen pilvipalveluun. Yhden organisaation ympärille voidaan määrittää yhtenäisesti käyttöoikeudet, rajoitukset ja yhden napsautuksen palautus.

Serverless-funktioruntimen, tietokantamoottorin ja objektitallennuksen yhdistäminen yhteen prosessiin poistaa suoraan palveluiden välisen viestinnän kuluja ja tuo huomattavaa suorituskyvyn parantumista:

- Monien hyppyjen verkko- ja porttikulujen karsiminen:

  Perinteisessä pilviarkkitehtuurissa funktion kantaan kysely vaatii verkkoyhteyden, TLS-kättelyn ja yhteyspoolin välityksen (yleensä 1–5 ms samassa tilassa, 10–30 ms erillisten vyöhykkeiden välillä tai HTTP-portin kautta); funktion tai tietokannan luku- ja kirjoitusoperaatiot pilvissä olevaan objektitallennukseen kulkevat HTTPS:n, allekirjoitusautentikaation ja portin kautta (yksi kertakulu 10–50 ms, hännäarvot useinkin 50–150 ms).

  Yksi liikepyyntö, jossa on vain muutama kantaan kysely ja yksi tai kaksi tiedostoluku-/kirjoitusta, vie pelkkänä palveluiden välisenä verkkoyhteenäneliinkuluna kymmeniä satoja millisekunteja.

- Suora yhteys prosessin sisällä, huomattava päästä päähän -nopeutus:

  AnyDB yhdistää upotetun `workerd`-funktioajurin, tietokantamoottorin ja objektitallenteen samaan prosessiin, jaetaan saman `hio`-tapahtelukierron. Funktiot käyttävät kyseisen solmun tietokantaa, objektitallennetta ja tapahtumalauottajia suoraa prosessin sisäistä kanavaa pitkin: ei HTTP:ta, ei lisäsalauksen kättelyä, ei ulkoisen portin välittämistä.

  Tämän solmun sisällä kerta kyselyn ja objektin luku-/kirjoitusoperaation viive putkahtaa 0,1–0,5 ms -luokkaan (kluuksen sisäinen solmujen välinen QUIC-yhteyskin vain 0,5–2 ms).

  Perinteisiin monipalvelurakennelmiin verrattuna yhden tallennus- ja tietokantakyselyn viive pienenee 10–50-kertaiseen. Tyypillisissä API- ja agenttitehtävissä, joissa yhtä pyyntöä varten suoritetaan peräkkäisiä tietokantakyselyitä, tiedostojen luku- ja kirjoitusoperaatioita sekä palautuskutsujen laukaista, päästä päähän -vasteaika paranee tyypillisesti 5–20-kertaiseen, ja suuren samanaikaisuuden alla pitkän hännän viive supistuu merkittävästi.

### Tallennuskustannusten merkittävä lasku

- Objektitallennus: korjauskoodeja ja kerrostettua läpinäkyvää pakkausta

  Toisin kuin perinteisessä kolmi-kopiomenetelmässä, joka vaatii 3-kertaisen levytilan, poistokoodaukseen kuluu vain 1,5-kertainen (pienet klusterit `2+1`, `4+2`) tai jopa 1,25-kertainen (suuret klusterit `8+2`, `16+4`). Pelkkää redundanssimenetelmää hyödyntäen levytilasta säästyy 50–58 prosenttia.

  Puhdas Rustilla toteutettu `mzstd` ja LZ4 -kerrostettu läpinäkyvä pakkaus tuovat vielä 50–75 % säästön lokein, JSON:lle ja tekstiobjektit – jo pakatut ääni-, video- ja kuvatiedostot ohitetaan automaattisesti, ei turhaa laskuvoimaa.

- Relaatiotietokanta: merkittävä kustannussäästö perinteiseen PostgreSQLin kolmen kopion malliin verrattuna

  Perinteisessä korkean saatavuuden PostgreSQL-yleisessä asennuksessa käytetään tyypillisesti yhtä primääriä ja kahta replikaa muodostavaa kolmen kopion asennusta: taulutiedot, indekset ja lokit tallennetaan kaikkina kolmena kopiona.

  PostgreSQL komprimee oletuksena vain 2 kt:n ylittävien kenttien yksittäiset arvot (TOAST, `pglz`- tai `lz4`-pakkaus). Tavallisissa liiketoiminnallisissa tauluissa lukuisat pienet rivit, lyhyet tekstit ja indekssivälet jäävät pääosin pakkaamattomiksi.

  AnyDB pakkaa taulut ja indeksit datakokoelmina tasoitetun pakkaamisen avulla: kuumakerros LZ4:llä, lämpimän ja kylmän tason suurempi pakkuussuhde `mzstd`:llä ja jaetun sanaston tuella. Tämän jälkeen kirjoitus levylle tapahtuu poistokoodauksella (1,5- tai 1,25-kertaisena), ja taustatyö vaatii vain yhden yhdistämiskierroksen.

  Pakkuussuhteen ja poistokoodauksen etujen yhdistelmällä: vaikka liiketoiminta perustuisi pitkään tekstiin (jolloin PostgreSQL on jo laukaissut TOAST-pakkaamisen), kokonaislevytilan käyttö on tyypillisesti vain kolmasosasta viidennosa perinteisestä kolminkertaisesta kopiosta. Jos painopisteenä ovat tavalliset pienet rivit ja useat indeksit, levytilan käyttö voi laskea viidennöksestä kymmenesosaan.

### Yhden tietokannan ylärajan ylitys ja sujuva vaakasuuntainen skaalaus

- Erityisen kevyt alku, eikä tietokannan siirtoa tarvita datamäärän räjähdysmäisessä kasvamisessa:

  AnyDB:n pohjakerros perustuu luonnostaan jaettuun lohkoittaiseen tallennukseen.

  Helposti luodut mikrotietokannat laajenevat automaattisesti osien ja solmujen yli liikenteen kasvaessa, eikä palvelua tarvitse sammuttaa tietokantojen jakamiseen tai moottorin vaihtamiseen.

- Tilamaton laskentakerros:

  Kaikki pysyvä data sijaitsee objektitallennuskerroksessa; laskusolmuissa on paikallisesti vain nopeutuskäyttöön tarkoitettu välimuisti, joka voi olla milloin tahansa hylättävissä.

  Laskusolmuja voidaan skaalata liikennekuormituksen mukaan milloin tahansa; odottamattoman kaatumisen yhteydessäkkään paikallista levyä ei tarvitse pelastaa. Vuokra-ajan päätyttyä (oletus 15 s, säädettävissä tarpeen mukaan) muut solmut otavat tehtävän automaattisesti haltuun, ja commitoidut transaktiot menetetään nolla kappaleena.

- Lämmin laajennus tuki:

  Tallennussolmujen ja tallennuspoolien laajennus toimii koko ajan ilman palvelun pysäyttämistä; ei vaadita pysäyttämistä tietojen siirtoon eikä vanhan datan uudelleenrakentamista.

  Esimerkiksi käynnistysvaiheessa 3 koneella rakennettu `2+1`-tallennuspooli: kun data kasvaa ja uusia koneita hankitaan, uusi pooli voidaan kiinnittää suoraan tilaa säästävämmässä `8+2`-suhteessa, ja uuden poolin painon nostaminen riittää, jotta uusi data ohjautuu automaattisesti uuteen pooliin.

  Kun vanhoja koneita halutaan poistaa käytöstä, vanhan poolin paino lasketaan nollaan. Taustajärjestelmä siirtää vanhan datan uuteen pooliin automaattisesti nopeusrajoitettuna ja antaa väylän online-luku- ja kirjoitusoperaatioille. Kun siirto on valmis, vanha pooli voidaan turvallisesti poistaa käytöstä.

- Taustalla toimiva yhdistely ja verkkokyselyjen erottaminen:

  Levyintensiiviset datan yhdistämistoiminnat ja romukeräys voidaan eriyttää itsenäisiin matalakustannuskoneisiin asynkronisesti ajettaviksi. Ne eivät vie laskentatehoa eikä levykaistaa online-kyselyiltä, mikä varmistaa vakaan viiveen suuren samanaikaisuuden alla.

### Oma alustaruntime ja yhteyden lepo

- Oma asynkroni runtime ja verkostokirjasto:

  Pohjakerros perustuu itsenään kehittämään [hio-ohjelmistoon](https://atomgit.com/anydb/hio), joka kattaa asynkronisen aikataulutuksen, tiedostojen I/O:n sekä TCP-, UDP-, TLS-, HTTP- ja QUIC-verkkoperheen. Linuxissa `io_uring` on oletuksena käytössä, ja `epoll`-yhteensopivuus toimii automaattisesti.

  Arkitehtuuri on yksi säie ydintä kohti: työsäie on 1:1-sidonnainen CPU-ytimeen, ja jokainen ydin omistaa itsenäisen tapahtelukierron ja muistipoolin. Näin poistetaan kuumilla poluilla ytimien välinen lukukilpailu ja kontekstinvaihto.

  11 eri alustalla toimivassa fyysisessä laitteessa tehdyssä 103 vertailukokeessa suorituskyky oli keskimäärin ×1,4 parempi kuin yleisimmissä Rust-pohjaisissa asynkronisissa suoritusympäristöissä.

- Valtava määrä vapaana olevia yhteyksiä ei käytä juuri lainkaan muistia:

  Linuxissa tehtyjen mitausten mukaan 20 000 tyhjillään oleva TCP-yhteys vie vain 311,2 kt heap-muistia, eli 15 tavua yhteyttä kohden.

  Kun yhteys siirtyy odotustilaan, järjestelmä vapauttaa sen luku- ja kirjoitusvälimuistit sekä suorituskontekstin ja pitää ainoastaan erittäin pienen merkin kuunteluporille. Muistia ei enää haasteta turhaan.

  Pidemmänkin ajan toimettoman yhteyden istunnon tila tiivistetään ja pakataan edelleen. Vapautunut fyysinen muisti järjestetään säännöllisesti ja palautetaan käyttöjärjestelmälle.

  Hetkenä, jolloin asiakas lähettää uuden pyynnön, järjestelmä herää välittömästi ja palauttaa tilanteen. Liiketoiminnalle ei ole havaittavaa vaikutusta.

## Nopea maistuva

Käytä yhtä Docker-komentoa nostaaksesi pysyvän volymin sisältävän yksisolmuisen instanssin (korvaa pääsymerkin omalla salasanallasi):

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

Lisää tietoa paikallisesta kehityksestä, terveysvalvonnasta ja Compose-orkestroinnista: [Kehitysympäristö](./deploy/dev.md). Tuotannon paljaan koneen binääri-asennus ja korkean saatavuuden klusteri: [Klusteri tuotannossa](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` on tarkoitettu ainoastaan oletus-PostgreSQL-salasananan määrittämiseen; jos myös S3-objektivaraston pääsyavaimet alustetaan, katso [Alustus ja luottotietojen hallinta](./deploy/init.md).

## Dokumentti navigointi

- [Arkkitehtuurin kokonaiskatsaus](./arch/overview.md): täysimittainen kerrostettu arkkitehtuuri, monivuokraajan hallinta ja kerrosten samassa prosessissa toimiva yhdistäminen.
- [Objektivärästäviin taso](./arch/storage.md): S3-protokollayhteensopivuus, korjauskohtelausekoodeja, kerrostettu pakkaus, kuuma laajennus, konsensusreititys ja suoraa levyn kirjoitus.
- [Suhteellinen tietokantatason](./arch/db.md): PostgreSQL-yhteensopiva, objekti-orientaation avain-arvo-moottori, kaksitasoinen välimuisti, tilaton laskenta ja jakautuneet transaktiot.
- [Funktioruntime ja laajennuspalvelut](./arch/runtime.md): sisään rakennettu `workerd` funktioruntime, jakautuneet ajastetut tehtävät, sähköpostit, todennäköydet ja domainnimi-jaon.
- [Kehitysympäristö](./deploy/dev.md): Docker-yksikkysolmun nopea käynnistys, kestävyysvarmistus, monijärjestelmän hallinta ja Compose-ohjaus.
- [Tuotantoklusteri](./deploy/cluster.md): Linux-binääripaketti ja systemd-sijoittelu, kolmen solmun korkea saatavuus ja data-laskenta erottava klusteri.
- [Alustus ja luottotietojen hallinta](./deploy/init.md): yksikkysolmun salasanat, kaikkien moottoreiden alustus (PostgreSQL ja S3-avaimet) ja rootin palautus.
- [Ohjaimen roolijako ja tokenit](./deploy/control.md): tietovarannon ja HTTP-rakenteiden roolijako sekä yhdistetty tokenimalli.
- [PostgreSQLin käyttöönotto ja oikeudet](./pg/provision.md): monijärjestelmän ja monen tietovarannon hallinta, roolin myöntäminen ja sisäänrakennetut laajennukset.
- [Objektivärästäviin käyttöönotto ja sijoittelu](./storage/provision.md): varastoaltaat, lisäysavaimet, asiakaspäätteen liittäminen ja online-laajennus.
- [Funktioruntime käyttöönotto ja sijoittelu](./fn/provision.md): funktion julkistaminen, triggerikutsut ja prosessisidonnainen.
- [Määrittäytiedoston viite](./deploy/config.md): `node.nt` ja valittavien roolien `.nt` tiedostot sekä ympäristomuuttujat.
- [Domainnimi-jaon](./dns/provision.md): autoritaattinen alue ja kirjain, sähköpostin dynaaminen yhdistävä kirjain.
- [Todennäköyden automatisointi](./cert/provision.md): ACME-automaattinen julkaisu ja uudelleenjulkaisu, kuuma lukuja ja monikanava-push.
- [Sähköpostipalvelu](./mail/provision.md): sähköpostidomainnin käyttöönotto, DKIM, reititys ja sähköpostitilin luominen.

## Rakentaminen lähdekoodista

Jos haluat leikata binäärin koon roolin mukaan tai osallistua ydinkehitykseen, voit kloonata avoimen lähdekoodin `anydb`-varaston ja rakentaa sen (asenna Rust-toolchain ja [Bun](https://bun.sh) ennaltain):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Hae lukittuun versioon workerd (sovellusworkspaceen riippuvuuksien ratkaisemiseen)
./sync.js

# Rakenna palvelinpuoli (anydbd) ja komentorivin työkalu (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Oletusrakennus sisältää PostgreSQL, S3, objektivärästäviin, jakautuneet avain-arvo, konsensus, ajastetut tehtävät, domainnimi-jaon ja sähköpostin toiminnallisuuden — Bazel ei tarvita. Jos serverless funktioruntime (`workerd`) halutaan kääntää mukaan, asenna Bazel ja ota `worker_workerd`-ominaisuus käyttöön.

Esimerkki rolien yhdistelmän itsenäisestä rakentamisesta:

```sh
# Vain tallennusperustan rakentaminen (kohteet, avain-arvo, konsensus ja tiivistäminen)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Vain PostgreSQLin ja S3-portin rakentaminen
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Jos haluat osallistua kehitykseen ja suorittaa testipaketin, aja `./init.sh` asentamaan yhteiset kehitysriipusiot ja aja sitten `./test.sh`; ennen rakennusta voit käyttää `./sync.js --dry-run` esitarkistamaan workspacehakuja. Lisätietoja workspacevarmistuksesta, modulitestauksesta ja offline-rakennuksesta, katso [Yhden varaston rakennus ja testit](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Liittyvät varastot ja lisälukemisto

- [Docker Hubin viralliset kuvat](https://hub.docker.com/r/anydb/anydb): Linuxin AMD64- ja ARM64-arkkitehtuureille esirakennetut kuvat.
- [Containereiden orkestrointi ja yhden napautuksen kehitysympäristö](https://github.com/anydb-run/docker): Yksittäisen solmun ja kaksoistietokannan kehitysorkestrointi, natiivin PostgreSQLin vertailuympäristö ja verkkokonsoli.
- [Yhteensopivuustestisarja](https://atomgit.com/anydb/compat): Päästä päähän -yhteensopivuustarkistus todellisia ajajia ja avoimen lähdekoodin sovelluksia varten.
- [Suorituskykyvertailun työhakemisto](https://atomgit.com/anydb/bench): YCSB-, TPC-H- ja objektivaraston sekoitetun kuorman vertailutestit.
