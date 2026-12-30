# Преглед архитектуре

AnyDB integriše protokolsko priključenje, izvršno okruženje za funkcije, relacionalnu bazu podataka i objektno skladište s kodom za korekciju u istom procesnom osnovnom okviru, uz mogućnost podelbe na čvorove uloga koji se nezavisno skaliraju.

```mermaid
flowchart TD
  subgraph app["Izvršno okruženje za funkcije i proširene usluge"]
    direction LR
    WEB["DNS / sertifikati / e-pošta<br>uključivanje po potrebi"]
    WK["Izvršno okruženje za funkcije<br>ugrađen workerd"]
    CRON["Planirani zadaci<br>pg_cron / okidači"]
  end

  subgraph db["Sloj baze podataka i interfejsa"]
    direction LR
    PG["PostgreSQL protokol<br>pgvector / pretraga celog teksta"]
    KV["Distribuirano ključ-vrednost i transakcije<br>LSM / dvonivni mešani keš"]
    S3["S3 objektni gateway<br>9000"]
  end

  subgraph obj["Sloj objektnog skladišta"]
    direction LR
    OBJ[("Objektno skladište s kodom za korekciju<br>hijerarhijska kompresija / toplotno skaliranje u radu")]
    CON["QuePaxa konsenzus<br>MementoHash usmeravanje"]
  end

  subgraph base["Bazni motor"]
    direction LR
    HIO["hio asinhroni runtime<br>io_uring / vezivanje na jezgre / uspavljivanje veza"]
    DISK["Mediji za skladištenje<br>lokalni direktorijumi / Linux sirov NVMe"]
  end

  WEB --> WK
  CRON -. probuđivanje .-> WK
  WK ==>|SQL čitanje-pisanje| PG
  WK ==>|Objektno čitanje-pisanje| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Topološki članovi .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navigacija po slojevima dokumentacije

- [Sloj objektnog skladišta](./storage.md): kompatibilnost sa S3 protokolom, kod za korekciju, hijerarhijska kompresija, toplotno skaliranje, konsenzus usmeravanje i direktno pisanje na sirov disk.
- [Sloj relacionalne baze podataka](./db.md): kompatibilnost sa PostgreSQL, ključ-vrednostni inžinijer orijentisan na objektno skladište, dvonivni keš, stateless računanje i distribuirane transakcije.
- [Izvršno okruženje za funkcije i proširene usluge](./runtime.md): ugrađen `workerd` runtime za funkcije, distribuirani planirani zadaci, e-pošta, sertifikati i rešavanje domenskih imena.

## Kako se slojevi integrišu

Slojevitost ne znači više skupova mikroservisa koji međusobno prosleđuju zahteve. AnyDB kroz dva mehanizma integriše sve sposobnosti u jednu celinu.

- Directno povezivanje u istom procesu i transparentno prebacivanje između čvorova:

  Kod deploymenta na jednoj mašini, svi slojevi se direktno pozivaju unutar istog procesa, bez mrežnih troškova serializacije.

  Nakon podelbe na više mašina, isti set interfejsa se automatski prebacuje na QUIC mrežne pozive između čvorova (u LAN-u podrazumevano bez šifrovanja + CRC32C provjera za smanjenje troška; preko javne mreže uključuje se dvosmerni TLS šifrovanje i autentifikacija), dok gornjoslojska logika ostaje nepromenjena.

- Škrtanje po potrebi i direktorijsko orkestriranje uloga:

  Serverska strana podržava kompajlersko izbacivanje modula po potrebi; u runtime-u samo je potrebno staviti odgovarajuću `.nt` datoteku u direktorijum za konfiguraciju da bi se odredila uloga lokalne mašine.

  Isti image može da pokrene univerzalan jedinstveni čvor ili da se podeli na čisti čvor za skladištenje, čvor za konsenzus-svedok, čvor za pozadinsko spajanje ili stateless protokolski gateway.

## Upravljanje više najamnika

Ujednačen mehanizam više najamnika prožima sve protokole, omogućavajući masovnim organizacijama da bezbedno dele isti klaster.

- Lakše izolovanje: izolacija prostora podataka i privilegija po organizaciji i bazi podataka; neaktivne organizacije gotovo ne zauzimaju trajne nitke i memoriju.
- Istek i kvote: podržava četvorostepene vremenske limite za organizaciju, bazu podataka, ulogu i sesiju, usklađujući kvote resursa za PostgreSQL i S3.
- Merjenje u realnom vremenu: kontinuirano praćenje korišćenja izračunavanja, čitanja-pisanja i skladištenja po organizaciji, za lako spajanje sa naplaćivanjem i raspodelom troškova.

## Sledeći koraci

- [Sloj objektnog skladišta](./storage.md): dubinsko razumevanje dizajna osnova perzistentnog sloja.
- [Sloj relacionalne baze podataka](./db.md): dubinsko razumevanje distribuiranih transakcija i keš mehanizama.
- [Izvršno okruženje za funkcije i proširene usluge](./runtime.md): dubinsko razumevanje runtime-a za funkcije i planiranih zadataka.
- [Dev okruženje](../deploy/dev.md): brzo pokretanje jednog čvora na lokalnoj mašini koristeći Docker.
