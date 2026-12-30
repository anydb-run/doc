# Arkkitehtuurin yleiskatsaus

AnyDB yhdistää protokollaliittymän, funktioiden ajonaikaympäristön, relaatiotietokannan ja korjauskoodin objektivaraston yhtenäisen prosessin pohjaan ja jakaa sen tarvittaessa itsenäisesti skaalattaviksi roolisolmuiksi.

```mermaid
flowchart TD
  subgraph app["Funktioiden ajonaikaympäristö ja laajennuspalvelut"]
    direction LR
    WEB["DNS / sertifikaatit / sähköposti<br>Tarvittaessa käytössä"]
    WK["Funktioiden ajonaikaympäristö<br>Sisäänrakennettu workerd"]
    CRON["Ajoitetut tehtävät<br>pg_cron / triggerit"]
  end

  subgraph db["Tietokanta- ja rajapintakerros"]
    direction LR
    PG["PostgreSQL-protokolla<br>pgvector / täystekstihaku"]
    KV["Jakaellut avain–arvo- ja transaktiot<br>LSM / kaksitasoinen yhdistetty välimuisti"]
    S3["S3-objektiportti<br>9000"]
  end

  subgraph obj["Objektivarastokerros"]
    direction LR
    OBJ[("Korjauskoodin objektivarasto<br>Kerrostettu pakkaus / online-lajennus")]
    CON["QuePaxa-konsensus<br>MementoHash-reititys"]
  end

  subgraph base["Alatason moottori"]
    direction LR
    HIO["hio asynkroninen ajonaikaympäristö<br>io_uring / ydinsitominen / yhteyden valmiustila"]
    DISK["Tallennusmedia<br>Paikallinen hakemisto / Linux raakalevy NVMe"]
  end

  WEB --> WK
  CRON -. aktivointi .-> WK
  WK ==>|SQL luku/kirjoitus| PG
  WK ==>|Objektiluku/kirjoitus| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Topologian jäsenet .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Keroitettu dokumentaationavigointi

- [Objektivarastokerros](./storage.md): S3-protokollan yhteensopivuus, korjauskoodi, kerrostettu pakkaus, online-lajennus, konsensusreititys ja raakalevyn suorakirjoitus.
- [Relaatiotietokantakerros](./db.md): PostgreSQL-yhteensopivuus, objektipohjainen avain–arvo-moottori, kaksitasoinen välimuisti, tiloton laskenta ja jakaellut transaktiot.
- [Funktioiden ajonaikaympäristö ja laajennuspalvelut](./runtime.md): Sisäänrakennettu `workerd`-ajonaikaympäristö, jakaellut ajoitetut tehtävät, sähköposti, sertifikaatit ja alueenimien ratkaisu.

## Miten kerrokset yhdistyvät

Kerrostus ei tarkoita useiden mikropalveluiden välistä toisiinsa siirtämistä. AnyDB yhdistää kaikki kyvykkyydet yhdeksi kokonaisuudeksi kahden mekanismin avulla.

- Suora yhteys samassa prosessissa ja läpinäkyvä siirtyminen solmujen välillä:

  Yksikoneen asennuksessa kerrokset kutsuvat toisiaan suoraan samassa prosessissa ilman verkkosarjaninnin kustannuksia.

  Kun järjestelmä jaetaan useisiin koneisiin, samat rajapinnat siirtyvät automaattisesti solmujen välisiksi QUIC-verkkokutsuiksi (sisäverkossa oletusarvoisesti salaamaton + CRC32C-tarkistus kustannusten vähentämiseksi, julkisen verkon yli kaksisuuntainen TLS-salaus ja varmentus). Ylempimmän tason logiikka pysyy samana.

- Tarvittaisiin mukauttaminen ja hakemistopohjainen rooliorkestrointi:

  Palvelin tukee käännösajankohtaisten moduulien leikkaamista, ja ajonaikainen rooli määräytyy sijoittamalla vastaava `.nt`-tiedosto asetushakemistoon.

  Samalla kuvakkeella voi käynnistää monipuolisen yksisolmun tai jakaa sen puhtaaksi varastossolmuksi, konsensusvakuuttajansolmuksi, taustayhdistämisen solmuksi tai tilattomaksi protokollaportaaksi.

## Monivuokraaja-hallinnointi

Yhtenäinen monivuokraajamekanismi kattaa kaikki protokollat ja mahdollistaa suuren määrän organisaatioiden turvallisen yhteiskäytön samassa klusterissa.

- Kevyt eristäminen: datasäiliöt ja oikeudet eristetään organisaation ja tietokannan mukaan, ja inaktiivit organisaatiot käyttävät lähes olemattomia pysyviä lankoja ja muistia.
- Aikakatkot ja kvootat: tuetaan neljätasoisia aikakattorajoituksia (organisaatio, tietokanta, rooli, istunto) ja yhdenmukaisesti rajoitetaan PostgreSQL- ja S3-resurssien kvootat.
- Reaaliaikainen mittaus: laskennan, lukujen ja kirjoitusten sekä varaston käytön jatkuvaa tilastointia organisaatiokohtaisesti, joka helpottaa laskutuksen ja kustannusjakojen suoraa liittymistä.

## Seuraava askel

- [Objektivarastokerros](./storage.md): Syvempi tutkinta kestävästä pohjasuunnittelusta.
- [Relaatiotietokantakerros](./db.md): Syvempi tutkinta jakaelluista transaktiot ja välimuistimekanismista.
- [Funktioiden ajonaikaympäristö ja laajennuspalvelut](./runtime.md): Syvempi tutkinta funktioiden ajonaikaympäristöstä ja ajoitetuista tehtävistä.
- [Kehitysympäristö](../deploy/dev.md): Käynnistä nopeasti yksisolmun instanssi paikallisesti Dockerilla.
