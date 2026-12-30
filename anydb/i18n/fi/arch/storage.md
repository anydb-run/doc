# Objektiotallinnankerros

Objektiotallinnankerros on koko järjestelmän persistoinnin perusta. Se käyttää peer-to-peer -arkkitehtuuria, jolla konsensus saavutetaan ilman ulkoisia palveluja. Dataa tallennetaan korjauskoodien ja kerrospohjaisen läpinäkyvän pakkauksen avulla, ja järjestelmä tukee online-laajennusta ilman palvelun keskeytystä.

## S3-protokollan yhteensopivuus

- Standardiliittymä valmiina käytössä:

  Järjestelmä on natiivisti yhteensopiva S3-protokollan kanssa ja tukee allekirjoituspohjaista autentikaatiota, palahdettua yläpääsyä, versiohallintaa, palvelimenpuoleista salausta, käyttöoikeuspolitiikkoja, CORS-asetuksia sekä elinkaaren perusteella tapahtuvaa automaattista siivoamista.

  Olemassa olevat S3-asiakasohjelmat ja työkalut eri ohjelmointikielillä toimivat ilman muutoksia suoraan.

- Optimointi sekä pienten että suuriin objekteille:

  Pienet objektit pakataan ja yhdistetään automaattisesti ennen kirjoittamista, ettei valtava määrä pieniä tiedostoja ylikuormita indeksiä. Suuriin objekteihin käytetään virtauspohjaista luku–kirjoitusta, eikä koko tiedostoa pidetä välimuistissa.

  Tallinnusastiat ja objektien metadata jakavat hajautetun avain–arvo -kerroksen, ja varsinaiset datapalikat kirjoitetaan suoraan objektiotallinnoskerrokseen.

## Korjauskooditallennus

- Joustava konfigurointi clusterin koon mukaan:

  Korjauskoodi jakaa datan `K` dataosaksi ja laskee `M` tarkistusosaksi, yhteensä `K+M` palaa, jotka tallennetaan hajautettuna eri solmuille tai levylle.

  Riippumatta siitä, onko vaurioitunut dataosa vai tarkistusosa, niin kauan kuin samanaikaisesti vaurioituu enintään `M` palaa, alkuperäinen data voidaan palauttaa kokonaisuudessaan mistä tahansa `K` jäljelle jäävästä palasta.

  Esimerkiksi `2+1`-konfiguraatiossa on yhteensä 3 palaa: yhden palan menetys riittää palauttamaan datan kahdella jäljellä olevalla palalla. `4+2`-konfiguraatiossa on yhteensä 6 palaa, ja kahden palan samanaikainen menetyskin palautuu kokonaisuudessaan.

  Yksittäisellä koneella oletus on suorakirjoitus (`1+0`), ilman lisäytimeen.

  Mitä enemmän solmuja clusterissa on, sitä laajemmin tarkistuspalat jakautuvat dataosien yli, ja tehokkaan tallennuksen yksikkökustannus laskee.

  Kolmen solmun pienessä clusterissa voi käyttää `2+1`-konfiguraatiota, mikä vaatii vain 1,5-kertaisen tilan ja säästää 50 % leviä verrattuna kolmikopiointiin. Kuuden levyn tai suurempi cluster voi käyttää `4+2`-konfiguraatiota, joka sallii kahden levyn samanaikaisen vaurion samalla 1,5-kertaisella tilankäytöllä. Kymmenen levyn tai suuremmassa clusterissa voi käyttää `8+2`- tai `16+4`-konfiguraatiota, jotka vaativat vain 1,25-kertaisen tilan ja säästävät yli 58 % leviä verrattuna kolmikopiointiin.

- Hidasten levien ohitus ja yhdyskälkeinen luku:

  Järjestelmä seuraa reaaliajassa jokaisen levyn terveyttä ja ohittaa automaattisesti haitaavat tai vikaantuneet levyt.

  Lukutilanteessa data hakee yhdyskälteisesti useilta levyltä: kun `K` palaa on kerätty, data palautetaan heti, eikä yksittäinen hidas levy hidasta koko vastausta.

- Taustalla tapahtuva itsesuojaus ja automaattinen väistyminen:

  Taustalla tapahtuu säännöllisiä tarkastuskäynnejä, joilla korjataan vaurioituneita tai puuttuvia datapalasia.

  Kun järjestelmä havaitsee runsaata luku–kirjoitustoimintaa, itsesuojaustehtävät hidastaa automaattisesti ja antaa tilaa liiketoiminnan liikkeelle.

## Kerrospohjainen läpinäkyvä pakkaus

- Kylmän ja kuuman datan kerrosteltu pakkaus:

  Tallinnuskerros sisältää puhtaasti Rustilla kirjoitetut `mzstd` (Zstandard) ja LZ4.

  Kuuma data käyttää nopeinta pakkausmuotoa latenssin minimoimiseksi, ja lämpimä tai kylmä data käyttää korkeakompressioluokan `mzstd`-pakkausta yhteisen sanakirjan tuella. Tietokannatietuehtoja, JSON:aa, lokitietoja ja tekstiä tyypillisesti voi pakata 50–75 % tehokkaammin.

- Automatisesti ohita pakkaamatonta dataa:

  Järjestelmä tunnistaa automaattisesti JPEG-, PNG-, WebP-, MP4- ja GZIP-muotoiset jo pakatut tiedostot sekä salattavat korkean entropian tiedot. Jos pakkaus ei ole tehokasta, data kirjoitetaan levylle muuttumattomana, jotta CPU:a ei haasteta turhaan; myös erittäin pienellä pakkaushyödylle data tallennetaan alkuperäisessä muodossaan.

- Kumulatiivinen kustannussäästö:

  Korjauskoodien ja läpinäkyvän pakkauksen yhdistelmä voi laskea yleisen teksti- ja rakenteellisen datan levykäytön perinteisestä epapakatusta kolmikopiointista neljäsosaan...

## Online-laajennus ja elegantti poistaminen

- Uuden poolin online-päivitys (esim. `2+1` → `8+2`):

  Olemassa olevan tallinnuspillin `K+M` on lukittu levyyn, ja laajennus ei edellytä vanhojen levien uudelleenlaskemista.

  Kun clusteria laajennetaan pienemmästä koosta, uudet koneet voidaan asettaa tilankäytöltään tehokkaampaan suhteeseen (kuten `8+2`) uuteen pooliin. Järjestelmä tarkistaa, että kaikki uudet solmut ovat online, levien määrä on oikea ja osoitteet eivät konfliktoi, ja sen jälkeen pooli aktivoituu atomisesti ilman palvelun keskeytystä.

  Jokainen solmu seuraa taustalla clusterin topologian muutoksia. Solmun lisääminen, poistaminen tai osoitteen muutos päivitetään automaattisesti ilman palvelun käynnistämistä.

- Uuden datan ohjaus painotusten perusteella:

  Jokaiselle poolille voidaan säätää kirjoituspainotusta itsenäisesti. Kun uusi pooli on online, sen painotus nostetaan, jolloin uusi data virtaa automaattisesti tilankäytöltään tehokkaampaan uuteen pooliin, ja vanha data pysyy alkuperäisessä poolissa ja luettavissa.

- Nopeusrajattu tyhjennys ja vanhan poolin turvallinen eläke:

  Kun vanhaa `2+1`-poolia tai vanhoja koneita halutaan poistaa, asetetaan poolin painotus 0 ja se siirretään tyhjennystilaan.

  Taustalla tapahtuva nopeusrajattu siirto vie dataa uuteen pooliin, tukien keskeytettävän siirron ja sisällön validoinnin. Indeksit vaihdetaan vasta sen jälkeen, ja vanha data poistetaan. Samanaikaiset kirjoitukset ohitetaan automaattisesti, ja siirron jälkeen vanha pooli voidaan turvallisesti jäättää tai vanhat koneet uudelleenkäytettäväksi.

## Konsensusprotokolla ja konsistentti reititys

- QuePaxa -todistusperustainen konsensus:

  Perustuu itse kehittyynyt [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) -kirjastoon, jolla hallitaan clusterin jäsenyys, palojen omistajuus ja primääri–toissijaisvaihto. Ei riipu itsenäisestä metadata-klusterista.

  Normaalioloissa yksi verkkoeduskunta riittää vahvistamiseen. Verkon myötätuulen tai solmun vian tapauksessa järjestelmä voi automaattisesti konvergoa välttämään split-brain -tilaa.

- MementoHash-konsistentti reititys:

  Perustuu [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) -kirjastoon, joka karttaa paloja tasaisesti solmujen välille raskaan virtuaalisolmurenkaan ylläpidon vailla.

  Uuden solmun lisäämisessä tai poistamisessa siirretään vain kyseisen solmun kohde-osa datasta, välttämällä laajennuksen aiheuttama koko clusterin datasijoittelu.

## Paikallinen hakemisto ja Linuxin paljaan levyn kirjoitus

Kehtäminen ja kevyt deploy käyttää suoraan paikallista hakemistoa, valmiina käytössä.

Linux-tuotantoklusteri voi ottaa suoraa käyttöä paljaat levyt, ohittaen tiedostojärjestelmän ja vähentäen ylimääräistä ylikustannusta.

## Seuraava vaihe

- [Rakennekantakerros](./db.md): hajautettu avain–arvo -moottori, kaksitasoinen välimuisti ja PostgreSQL-yhteensopiva toteutus, jotka rakennetaan objektiotallinnon päälle.
- [Objektiotallinnuksen käyttöönotto ja deploy](../storage/provision.md): tallinnuspoolien ja käyttöoikeusavainasetukset.
- [Luku-kirjoitus ja asiakasohjelmien yhdistäminen](../storage/usage.md): AWS CLI:n ja SDK:n käyttö objekteille.
- [Online-laajennus ja operaatio](../storage/ops.md): ennakkoarkistointi, uuden poolin asennus, painotusohjaus ja vanhan poolin tyhjennys.
- [Konfiguraatiotiedostojen viite](../deploy/config.md): `obj.nt` ja `s3.nt` kokonaiset konfiguraatioparametrien kuvaukset.
