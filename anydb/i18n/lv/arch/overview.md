# Arhitektūras pārskats

AnyDB integrē protokolu pieslēgšanu, funkciju izpildes vidi, attiecību datubāzi un dzēšanas kodējuma objektu krātuvi vienā procesa pamatnē, pēc vajadzības sadalot tās neatkarīgi mērogojamos lomas mezglos.

```mermaid
flowchart TD
  subgraph app["Funkciju izpildes vide un paplašinājumu pakalpojumi"]
    direction LR
    WEB["DNS / sertifikāti / e-pasts<br>iespējots pēc vajadzības"]
    WK["Funkciju izpildes vide<br>iemieslēts workerd"]
    CRON["Planētās darbības<br>pg_cron / trigeri"]
  end

  subgraph db["Datubāzes un saskarnes kārta"]
    direction LR
    PG["PostgreSQL protokols<br>pgvector / pilnteksta meklēšana"]
    KV["Izplūstošs atslēgu–vērtību un transakciju<br>LSM / divlīmeņu jauktā kešatmiņa"]
    S3["S3 objektu vārti<br>9000"]
  end

  subgraph obj["Objektu krātuves kārta"]
    direction LR
    OBJ[("Dzēšanas kodējuma objektu krātuve<br>slāņota kompresija / karā paplašināšana tiešsaistē")]
    CON["QuePaxa konsenss<br>MementoHash maršrutēšana"]
  end

  subgraph base["Apakšslāņa dzinējs"]
    direction LR
    HIO["hio asinhronā izpildes vide<br>io_uring / kodola piesaiste / savienojuma guļošana"]
    DISK["Uzglabāšanas vidusslānis<br>lokālais direktorijs / Linux neapstrādāts NVMe"]
  end

  WEB --> WK
  CRON -. pamodināšana .-> WK
  WK ==>|SQL lasīšana/rakstīšana| PG
  WK ==>|Objektu lasīšana/rakstīšana| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Topoloģijas loceklis .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Slāņu dokumentācijas navigācija

- [Objekta krātuves slānis](./storage.md): S3 protokola atbilstība, kļūdu dzēšanas kodeči, slāņainā kompresija, karā paplašināšana, konsensa maršrutošana un tieša rakstīšana neapstrādātos diskos.
- [Relacionālās datubāzes slānis](./db.md): PostgreSQL atbilstība, objektu orientētas krātuves atslēgu–vērtību dzinējs, divstovu kešatmiņa, bezstāvokļa aprēķini un sadalītās transakcijas.
- [Funkciju izpildes vide un paplašinātie pakalpojumi](./runtime.md): iebūvēta `workerd` funkciju izpildes vide, sadalītie laika plānošanas uzdevumi, e-pasts, sertifikāti un domēna vārdu rezolūcija.

## Kā slāņi tiek integrēti

Slāņainība nenozīmē, ka vairākas mikropakalpojumu kopa savstarpēji pārsūta datus. AnyDB divu mehānismu palīdzībā apvieno visu funkcionalitāti vienā veselā kopumā.

- Tiešā saistība vienā procesā un caurspīdīga pārslēgšanās starp mezgliem:

  Vienas mašinas izvietojumā visi slāņi tiek izsaukti tieši vienā procesā, bez tīkla serializācijas izmaksām.

  Izvietojot uz vairākām mašīnām, tā paša interfeisa kopa automātiski pārslēdzas uz QUIC tīkla izsaukumiem starp mezgliem (ietīklā noklusējumā bez šifrēšanas + CRC32C kontroles summa izmaksu mazināšanai, pār publiskā tīkla aktivizēts abpusējais TLS šifrēšanas un autentifikācijas režīms), augšslāņa loģika paliek nemainīga.

- Apgriešana pēc pieprasījuma un kataloga balstīta lomu plānošana:

  Serveris atbalsta moduļu apgriešanu kompilācijas laikā pēc pieprasījuma; izpildes laikā pietiek ievietot atbilstošus `.nt` failus konfigurācijas katalogā, lai noteiktu šīs mašinas lomu.

  Ar to pašo attēlu var palāgt gan pilnfunkcionālu vienu mezglu, gan sadalīt to uz tīra krātuves mezglu, konsensa liecinieka mezglu, fona apvienošanas mezglu vai bezstāvokļa protokola vārtiem.

## Daudznomnieku pārvaldība

Vienots daudznomnieku mehānisms darbojas caur visiem protokoliem, ļaujot lielam skaitam organizāciju droši koplietot to pašu klasteri.

- Viegla izolācija: datu telpas un tiesības tiek izolētas pēc organizācijas un datubāzes; neaktīvās organizācijas gandrīz neaizņem pastāvīgas šķiedras un atmiņu.
- Laika limiti un kvotas: atbalstīta četru līmeņu laika limita ierobežošana (organizācija, datubāze, loma, sesija), kas vienoti ierobežo PostgreSQL un S3 resursu kvotas.
- Reāllaika uzskaite: pastāvīga aprēķinu, lasīšanas/rakstīšanas un krātuves izmantošanas statistika pēc organizācijas, atvieglojot tiešu savienojumu ar apmaksas un izmaksu sadales sistēmām.

## Nākamais solis

- [Objekta krātuves slānis](./storage.md): dziļāks ieskatījums noturīgās bāzes projektē.
- [Relacionālās datubāzes slānis](./db.md): dziļāks ieskatījums sadalītajās transakcijās un kešatmiņas mehānismā.
- [Funkciju izpildes vide un paplašinātie pakalpojumi](./runtime.md): dziļāks ieskatījums funkciju izpildes vidē un laika plānošanas uzdevumos.
- [Izstrādes vide](../deploy/dev.md): ātri palaidiet viena mezga instanci lokāli ar Docker.
