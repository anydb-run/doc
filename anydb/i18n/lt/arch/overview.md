# Architektūros apžvalga

AnyDB sujungia protokolo prisijungimą, funkcijų paleidimo aplinką, reliacinę duomenų bazę ir koregavimo kodų objektų saugyklą to paties proceso bazėje, o pagal poreikį skaido į vaidmenų mazgus, kurie gali būti nepriklausomai keičiami masto atžvilgiu.

```mermaid
flowchart TD
  subgraph app["Funkcijų paleidimo aplinka ir papildomos paslaugos"]
    direction LR
    WEB["DNS / sertifikatai / el. paštas<br>Pagal poreikį įjungiamos"]
    WK["Funkcijų paleidimo aplinka<br>Integuota workerd"]
    CRON["Planuojamos užduotys<br>pg_cron / triggeriai"]
  end

  subgraph db["Duomenų bazių ir sąsajų sluoksnis"]
    direction LR
    PG["PostgreSQL protokolas<br>pgvector / pilno teksto paieška"]
    KV["Paskirstytos raktų-verčių ir transakcijos<br>LSM / dviejų lygmių mišri talpykla"]
    S3["S3 objektų vartai<br>9000"]
  end

  subgraph obj["Objektų saugyklos sluoksnis"]
    direction LR
    OBJ[("Koregavimo kodų objektų saugykla<br>Sluoksninis suspaudimas / plėtimas be sustabdymo")]
    CON["QuePaxa konsensusas<br>MementoHash maršrutizavimas"]
  end

  subgraph base["Žemo lygmens variklis"]
    direction LR
    HIO["hio asinchroninis paleidimo variklis<br>io_uring / branduoliui prisiūtas / ryšių miegas"]
    DISK["Saugojimo terpė<br>Vietinis katalogas / Linux grynas NVMe"]
  end

  WEB --> WK
  CRON -. pabudina .-> WK
  WK ==>|SQL skaitymas ir rašymas| PG
  WK ==>|Objektų skaitymas ir rašymas| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Topologijos narys .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Dokumentų naršymas pagal lygmenis

- [Objektų saugyklos sluoksnis](./storage.md): suderinamas su S3 protokolu, koregavimo kodas, sluoksninis suspaudimas, plėtimas be sustabdymo, konsensuso maršrutizavimas ir tiesioginis rašymas į diską.
- [Reliacinės duomenų bazės sluoksnis](./db.md): suderinamas su PostgreSQL, objektų saugyklai skirtas raktų-verčių variklis, dviejų lygmių talpykla, be būsenos apskaičiavimai ir paskirstytosios transakcijos.
- [Funkcijų paleidimo aplinka ir papildomos paslaugos](./runtime.md): integruota `workerd` funkcijų paleidimo aplinka, paskirstytos planuojamos užduotys, el. paštas, sertifikatai ir domenų vardų išsprendimas.

## Kaip integruojami sluoksniai

Sluoksninis skaidymas nereiškia, kad keletas mikropaslaugų nuolat persiunčia paketus pirmyn ir atgal. AnyDB dviem mechanikomis integruoja visas funkcijas į vientisą visumą.

- To paties proceso tiesioginis prisijungimas ir skaidrus perjungimas tarp mazgų:

  Naudant vieno serverio diegimą, visi sluoksniai viename procese kviečiami tiesiogiai, be tinklo serijavimo sąnaudų.

  Suskaidžius į kelis serverius, tos pačios sąsajos automatiškai perjungiamos į tarp mazgų QUIC tinklo kvietimus (vidiniame tinkle numatyta be šifravimo, o CRC32C patikra sumažina sąnaudas; viešajame tinkle įgalintas abipusis TLS šifravimo autentifikavimas), aukštesnio lygmens logika lieka nepakitusi.

- Modulių supaprastinimas pagal poreikį ir kataloginio vaidmenų derinimas:

  Serverinė dalis palaiko modulių supaprastinimą kompiliacijos metu, o paleidimo metu tereikia konfigūracijų kataloge įdėti atitinkamą `.nt` failą, kad būtų nustatytas šio kompiuterio vaidmuo.

  Iš to paties atvaizdo galima paleisti daugiafunkcinį vieną mazgą arba jį skaidyti į tik saugyklos mazgą, konsensuso liudijimo mazgą, foninio susiejimo mazgą ar be būsenos protokolo vartus.

## Daugiavartės valdymas

Bendra daugiavartė mechanika veikia per visus protokolus, leidžianti didžiuliame skaičiui organizacijų saugiai dalintis tuo pačiu klasteriu.

- Lengvas atskirimas: duomenų erdvė ir teisės atskiriamos pagal organizaciją ir duomenų bazę, o neaktyvios organizacijos beveik nereikalauja nuolatinių gijų ir atminties.
- Laiko limitai ir kvotai: palaikomi keturių lygmenų laiko limitai – organizacijos, duomenų bazės, vaidmens ir sesijos –, vieningai ribojantys PostgreSQL ir S3 resursų kvotas.
- Realaus laiko matavimas: pagal organizacijas nuolat skaičiuojami apskaičiavimų, skaitymo-rašymo ir saugojimo rodikliai, palengvinantys tiesioginį susiejimą su apmokėjimu ir kaštų paskirstymu.

## Kitas žingsnis

- [Objektų saugyklos sluoksnis](./storage.md): išsamus trinties pagrindo projektas.
- [Reliacinės duomenų bazės sluoksnis](./db.md): išsamios paskirstytųjų transakcijų ir talpyklos mechanikos.
- [Funkcijų paleidimo aplinka ir papildomos paslaugos](./runtime.md): išsamios funkcijų paleidimo aplinkos ir planuojamų užduočių.
- [Plėtros aplinka](../deploy/dev.md): greitas vieno mazgo paleidimas su Docker kompiuteryje.
