# Pregled arhitekture

AnyDB integrira protokolne veze, središte za izvršavanje funkcija, relacijsku bazu podataka i objektno spremište s ispravkom grešaka u zajedničkoj procesnoj podlozi, a po potrebi se može podijeliti na čvorove uloga koji se neovisno skaliraju.

```mermaid
flowchart TD
  subgraph app["Središte za izvršavanje funkcija i proširene usluge"]
    direction LR
    WEB["DNS / certifikati / e-pošta<br>omogućeno po potrebi"]
    WK["Središte za izvršavanje funkcija<br>ugrađen workerd"]
    CRON["Redovite zadaće<br>pg_cron / okidači"]
  end

  subgraph db["Sloj baze podataka i sučelja"]
    direction LR
    PG["PostgreSQL protokol<br>pgvector / pretraga punog teksta"]
    KV["Distribuirani ključ-vrijednost i transakcije<br>LSM / dvostupanjska hibridna predmemorija"]
    S3["S3 objektni portal<br>9000"]
  end

  subgraph obj["Sloj objektnog spremišta"]
    direction LR
    OBJ[("Objektno spremište s ispravkom grešaka<br>hijerarhijska kompresija / vruće proširenje u radu")]
    CON["QuePaxa konsenzus<br>MementoHash usmjeravanje"]
  end

  subgraph base["Temeljni engine"]
    direction LR
    HIO["hio asinkrono središte<br>io_uring / vezanje na jezgru / mirovanje povezivanja"]
    DISK["Mediji za pohranu<br>lokalni direktorij / Linux goli NVMe"]
  end

  WEB --> WK
  CRON -. buđenje .-> WK
  WK ==>|SQL čitanje/pisanje| PG
  WK ==>|čitanje/pisanje objekata| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. topološki članovi .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navigacija kroz slojevitu dokumentaciju

- [Sloj objektnog spremišta](./storage.md): sukladnost s protokolom S3, ispravka grešaka, hijerarhijska kompresija, vruće proširenje, konsenzusno usmjeravanje i izravno pisanje na sirovi disk.
- [Sloj relacijske baze podataka](./db.md): kompatibilan s PostgreSQLom, ključ-vrijednosni motor za objektno orijentirano pohranjivanje, dvostruko keširanje, bezstati izračuni i distribuirane transakcije.
- [Okvir za izvođenje funkcija i proširene usluge](./runtime.md): ugrađeni `workerd` okvir za izvođenje funkcija, distribuirani planirani zadaci, e-pošta, certifikati i rješavanje domenskih imena.

## Kako se slojevi integriraju

Slojeviti pristup ne znači međusobno usmjeravanje više skupova mikrosluga. AnyDB kroz dva mehanizma integrira sve mogućnosti u jednu cjelinu.

- Izravno povezivanje u istom procesu i transparentno prebacivanje između čvorova:

  Kod instalacije na jedan stroj slojevi se pozivaju izravno unutar istog procesa, bez troška mrežnog serializiranja.

  Nakon raspodjele na više strojeva isti set sučelja automatski se prebacuje na QUIC mrežne pozive između čvorova (na unutrašnjoj mreži zadano bez šifriranja + CRC32C provjera za smanjenje troška; pri komunikaciji preko javnog interneta uključuje se dvosmjerno TLS šifriranje s autentičnošću), logika viših slojeva ostaje nepromijenjena.

- Prilagodba po potrebi i direktorijska orkestracija uloga:

  Poslužiteljska strana podržava prilagodbu modula po potrebi u vrijeme kompilacije; u vrijeme izvršenja potrebno je samo u direktorij s postavkama staviti odgovarajuću `.nt` datoteku da bi se odredila uloga tog stroja.

  Ista slika može pokrenuti svestrani jedini čvor ili se podijeliti na čvor isključivo za pohranu, čvor za svjedoka konsenzusa, pozadinski čvor za spajanje ili bezstati protokolni prolaz.

## Upravljanje s više najmovatelja

Jedinstven mehanizam za više najmovatelja prolazi kroz sve protokole i omogućuje velikom broju organizacija sigurno dijeljenje istog klastera.

- Lagana izolacija: podaci i ovlasti izolirani su po organizaciji i bazi podataka; neaktivne organizacije gotovo ne zauzimaju stalne nitke i memoriju.
- Vremenski isteci i kvote: podržava četiri razine vremenskih isteka (organizacija, baza podataka, uloga i sesija) te jedinstveno regulira kvote resursa za PostgreSQL i S3.
- Praćenje u stvarnom vremenu: kontinuirano mjeri po organizaciji upotrebu za izračune, čitanje/pisanje i pohranu, što olakšava izravno povezivanje s naplatom i razdielom troškova.

## Sljedeći koraci

- [Sloj objektnog pohranjivanja](./storage.md): dublje upoznajte dizajn temelja za trajno pohranjivanje.
- [Sloj relacijske baze podataka](./db.md): dublje upoznajte distribuirane transakcije i mehanizme keširanja.
- [Okvir za izvođenje funkcija i proširene usluge](./runtime.md): dublje upoznajte okvir za izvođenje funkcija i planirane zadatke.
- [Okruženje za razvoj](../deploy/dev.md): s Dockerom brzo pokrenite jedini čvor na lokalnom stroju.
