# Arhitektüri ülevaade

AnyDB integreerib protokollide ühenduse, funktsioonide runtimi, suhAndmebaasi ja paranduskoodiga objektide hoiu ühtesse protsessi alusplatformi ning vajadusel lahutab need iseseisvalt skaleeritavateks rollisõlmedeks.

```mermaid
flowchart TD
  subgraph app["Funktsioonide runtim ja laiendusteenused"]
    direction LR
    WEB["DNS / sertifikaadid / e-post<br>vajadusel aktiveeritav"]
    WK["Funktsioonide runtim<br>sisseehitatud workerd"]
    CRON["Planeeritud ülesanded<br>pg_cron / triggerid"]
  end

  subgraph db["Andmebaasi ja liidesekiht"]
    direction LR
    PG["PostgreSQL protokoll<br>pgvector / täistekstiuuring"]
    KV["Jaotatud võtete- ja väärtustebaas ning tehingud<br>LSM / kahetasandiline hübrikahvats"]
    S3["S3 objektide värav<br>9000"]
  end

  subgraph obj["Objektide hoiukiht"]
    direction LR
    OBJ[("Paranduskoodiga objektide hoiu<br>kihiseline kompressioon / reaalajas laiendus")]
    CON["QuePaxa konsensus<br>MementoHash suunamine"]
  end

  subgraph base["Alamkihi mootor"]
    direction LR
    HIO["hio asünkroonne runtim<br>io_uring / sidumine tuumale / ühenduste magu"]
    DISK["Hoiukeskkond<br>paikne kaust / Linuxi toor-NVMe"]
  end

  WEB --> WK
  CRON -. äratus .-> WK
  WK ==>|SQL lugemine ja kirjutamine| PG
  WK ==>|objektide lugemine ja kirjutamine| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. topoloogialiige .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Dokumentatsiooni kihtide navigatsioon

- [Objektide hoiukiht](./storage.md): S3 protokolliga ühilduvus, paranduskoodid, kihiseline kompressioon, reaalajas laiendus, konsensussuunamine ja toorplaatidele otsekirjutamine.
- [Suhandmebaasi kiht](./db.md): PostgreSQLiga ühilduvus, objektide hoidmisel põhinev võtete-väärtuste mootor, kahetasandiline kahvats, olekuta arvutus ja jaotatud tehingud.
- [Funktsioonide runtim ja laiendusteenused](./runtime.md): sisseehitatud `workerd` funktsioonide runtim, jaotatud planeeritud ülesanded, e-post, sertifikaadid ja domeeninimede lahutamine.

## Kuidas kihid integreeritakse

Kihistamine ei tähenda, et mitu mikroteenuste komplekti saadaks päringuid edasi-tagasi. AnyDB ühendab kõik võimed üheks tervikuks kahe mehhanismi abil.

- Sama protsessi otseühendus ja läbi sõlmede läbipaistev lülitumine:

  Ühe masina paigutamisel kutsuvad kihid üksteist samas protsessis otse, ilma võrgu serialiseerimise kuluta.

  Pärast mitmele masinale jagamist lülituvad samad liidesed automaatselt sõlmedevaheliseks QUIC-võrgu ühenduseks (sisevõrgus vaikimisi ilma šifreerimiseta + CRC32C kontrollsumma kulude vähendamiseks; avaliku võrgu puhul kahepoolne TLS šifreerimisega autentimine), ülemine loogika jääb muutmata.

- Vajadusel moodulite kärpimine ja kaustapõhine rollide orkestratsioon:

  Serveri pool toetab koondamisperioodil moodulite vajadusel kärpimist; käitamisperioodil määrab käesoleva masina rolli vastava `.nt` faili paigutamine seadete kausta.

  Sama pilt võimaldab käivitada nii üldõelise ühesõlme kui ka jagada puhtaks hoiusõlmeks, konsensuse tunnistaja sõlmeks, taustalühituse sõlmeks või olekuta protokolliväravaks.

## Mitmetenantne haldus

Ühtne mitmetenantne mehhanism käib läbi kõikide protokollide, võimaldades suurel hulgal organisatsioonidel turvaliselt jagada sama klastrit.

- Kerge isolatsioon: andmeruumsed ja õigused on isoleeritud organisatsiooni ja andmebaasi kaupa; tühjaolekus olevad organisatsioonid ei hõiva praktiliselt püsivaid niid ega määlu.
- Aegumine ja kvoodid: toetatakse neli tasandit aegumise piiranguid – organisatsioon, andmebaas, roll ja sessioon – ühtse ressurssikvoodi kehtestamisega PostgreSQLile ja S3-le.
- Reaalajas mõõtmine: arvutus-, lugemis-/kirjutamis- ja hoiulaste kasutust registreeritakse organisatsiooni kaupa pidevalt, võimaldades otsest seost arvepidamisega ja kulude jagamisega.

## Järgmine samm

- [Objektide hoiukiht](./storage.md): süvendatud sissevaade püsiva hoiualuse disaini.
- [Suhandmebaasi kiht](./db.md): süvendatud sissevaade jaotatud tehingute ja kahvatsmehhanismidesse.
- [Funktsioonide runtim ja laiendusteenused](./runtime.md): süvendatud sissevaade funktsioonide runtimisse ja planeeritud ülesannetesse.
- [Arenduskeskkond](../deploy/dev.md): ühesõlme instantsi kiire käivitamine paigal Dockeriga.
