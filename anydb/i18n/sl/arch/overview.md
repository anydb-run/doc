# Arhitekturni pregled

AnyDB združuje protokolski dostop, izvrševalno okolje funkcij, relacijsko podatkovno bazo in objektovno shranjevanje s korekcijskimi kodami v eni procesni osnovi ter po potrebi razcepi komponente v vloge, ki se lahko neodvisno skalirajo.

```mermaid
flowchart TD
  subgraph app["Izvrševalno okolje funkcij in razširitvene storitve"]
    direction LR
    WEB["DNS / certifikati / e-pošta<br>omogočeno po potrebi"]
    WK["Izvrševalno okolje funkcij<br>vgrajen workerd"]
    CRON["Načrtovane naloge<br>pg_cron / sprožilci"]
  end

  subgraph db["Sloj podatkovne baze in vmesnikov"]
    direction LR
    PG["PostgreSQL protokol<br>pgvector / iskanje po celotnem besedilu"]
    KV["Razporejena ključ-vrednost in transakcije<br>LSM / hibridni dvoromenski predpomnilnik"]
    S3["S3 objektovno vrata<br>9000"]
  end

  subgraph obj["Sloj objektovnega shranjevanja"]
    direction LR
    OBJ[("Objektovno shranjevanje s korekcijskimi kodami<br>Slojeno stiskanje / razširjanje v živo")]
    CON["QuePaxa konsenzus<br>MementoHash usmerjanje"]
  end

  subgraph base["Osnovni pogon"]
    direction LR
    HIO["hio asinhrono izvrševalno okolje<br>io_uring / vezanje na jedro / sanjanje povezav"]
    DISK["Shranjevanje medija<br>Lokalni imenik / Linux golo NVMe"]
  end

  WEB --> WK
  CRON -. zbuja .-> WK
  WK ==>|SQL branje/zapis| PG
  WK ==>|Objektno branje/zapis| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Topološki členi .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navigacija po slojevni dokumentaciji

- [Objektovno shranjevanje](./storage.md): podpira S3 protokol, korekcijske kode, slojeno stiskanje, razširjanje v živo, konsenzusno usmerjanje in neposredno pisanje na gola diska.
- [Relacijska podatkovna baza](./db.md): podpira PostgreSQL, ključ-vrednostni pogon za objektovno shranjevanje, dvoromenski predpomnilnik, stanje-neodvisno računanje in razporejene transakcije.
- [Izvrševalno okolje funkcij in razširitvene storitve](./runtime.md): vgrajeno `workerd` izvrševalno okolje funkcij, razporejene načrtovane naloge, e-pošta, certifikati in reševanje imen domen.

## Kako se sloji povezujejo

Slojevna struktura ne pomeni, da množice mikrostoritev med seboj prenašajo zahteve. AnyDB z dvema mehanizmoma združi vse zmožnosti v eno celoto.

- Neposredno povezovanje v isti procesu in prozorsko preklopljenje med vozli:

  Ob samostojni namestitvi se sloji v istem procesu kličijo neposredno, brez mrežne serializacijske obremenitve.

  Po razdelitvi na več strojev se isti vmesniki samodejno preklopijo v QUIC mrežne klice med vozli (v notranjem omrežju privzeto brez šifriranja + CRC32C preverjanje za zmanjšanje prenesene obremenitve, prek javnega omrežja vzajemno TLS šifriranje in avtentikacija), zgornja logika ostane nespremenjena.

- Prilagoditev po potrebi in urejanje vlog po imenikih:

  Strežnik podpira izločanje modulov ob prevajanju po potrebi; ob zagonu je za določitev vloge stroja dovolj, da v imenik za nastavitve postavite ustrezno `.nt` datoteko.

  isti izvoz lahko zažene vsestranski enoslojni vozel ali pa ga razcepi v vozel za čisto shranjevanje, konsenzusnega pričevalca, ozadnji vozel za združevanje ali stanje-neodvisni protokolski portal.

## Upravljanje večnajemniškega okolja

Enoten večnajemniški mehanizem se razteza čez vse protokole in omogoča, da številne organizacije varno skupaj uporabljajo isti klaster.

- Lahek ločevanje: podatkovni prostor in pravice so ločeni po organizacijah in podatkovnih bazah; neaktivne organizacije skoraj ne zauzemajo stalnih niti in pomnilnika.
- Zamude in kvote: podpira štirimestne omejitve časa čakanja na ravni organizacije, podatkovne baze, vloge in seje ter enotno omejevanje virov za PostgreSQL in S3.
- Merjenje v živo: po organizacijah nenehno beleži porabo za izračun, branje/zapis in shranjevanje, kar olajša neposredno povezovanje z zaračunavanjem in poravnavo stroškov.

## Naslednji koraki

- [Objektovno shranjevanje](./storage.md): podrobnejši vpogled v zasnovo trajne shranjevalne osnove.
- [Relacijska podatkovna baza](./db.md): podrobnejši vpogled v razporejene transakcije in mehanizme predpomnilnika.
- [Izvrševalno okolje funkcij in razširitvene storitve](./runtime.md): podrobnejši vpogled v izvrševalno okolje funkcij in načrtovane naloge.
- [Razvojno okolje](../deploy/dev.md): z Dockerjem na lokalnem stroju hitro zaženite enoslojno instanco.
