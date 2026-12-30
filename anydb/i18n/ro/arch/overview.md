# Prezentare generală a arhitecturii

AnyDB integrează conectarea protocoalelor, runtime-ul de funcții, baza de date relațională și stocarea de obiecte cu erasure coding în aceeași bază de proces, permițând descompunerea la cerere în noduri cu roluri scalabile independent.

```mermaid
flowchart TD
  subgraph app["Runtime de funcții și servicii de extensie"]
    direction LR
    WEB["DNS / certificate / e-mail<br>activat la cerere"]
    WK["Runtime de funcții<br>workerd integrat"]
    CRON["Sarcini programate<br>pg_cron / declanșatoare"]
  end

  subgraph db["Stratul de bază de date și interfețe"]
    direction LR
    PG["Protocol PostgreSQL<br>pgvector / căutare full-text"]
    KV["Cheie-valoare distribuit și tranzacții<br>LSM / cache hibrid pe două niveluri"]
    S3["Gateway de obiecte S3<br>9000"]
  end

  subgraph obj["Stratul de stocare a obiectelor"]
    direction LR
    OBJ[("Stocare de obiecte cu erasure coding<br>compresie ierarhică / scalare online")]
    CON["Consens QuePaxa<br>rutare MementoHash"]
  end

  subgraph base["Motor de bază"]
    direction LR
    HIO["hio runtime asincron<br>io_uring / fixare pe nucleu / suspendare conexiuni"]
    DISK["Mediu de stocare<br>director local / NVMe nativ Linux"]
  end

  WEB --> WK
  CRON -. activare .-> WK
  WK ==>|citire/scriere SQL| PG
  WK ==>|citire/scriere obiecte| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. membru topologic .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navigare în documentația pe straturi

- [Stratul de stocare a obiectelor](./storage.md): compatibilitate cu protocolul S3, erasure coding, compresie ierarhică, scalare online, rutare pe consens și scriere directă pe disc.
- [Stratul de bază de date relațională](./db.md): compatibilitate cu PostgreSQL, motor cheie-valoare orientat spre stocarea obiectelor, cache pe două niveluri, calcul fără stare și tranzacții distribuite.
- [Runtime de funcții și servicii de extensie](./runtime.md): runtime de funcții `workerd` integrat, sarcini programate distribuite, e-mail, certificate și rezolvare de nume de domeniu.

## Cum se integrează straturile

Stratificarea nu înseamnă multiple seturi de microservicii care se trimit cereri reciproc. AnyDB integrează toate capabilitățile într-un întreg prin două mecanisme.

- Conexiune directă în același proces și comutare transparentă între noduri:

  Într-o depunere pe un singur nod, straturile se invocă direct în același proces, fără costul serializării de rețea.

  După distribuirea pe mai multe mașini, aceeași interfață comută automat pe apeluri de rețea QUIC între noduri (în rețeaua internă, implicit fără criptare + verificare CRC32C pentru reducerea costului, iar pe rețeaua publică se activează criptare și autentificare TLS bidirecțională), logica de nivel superior rămâne neschimbată.

- Decupare la cerere și orchestrare a rolurilor prin directoare:

  Partea server suportă decuparea modulor la compilare pe cerere, iar la runtime este suficient să plasați fișierele corespunzătoare `.nt` în directorul de configurare pentru a determina rolul nodului local.

  Aceeași imagine poate porni fie un nod unic full-service, fie poate fi descompusă în nod de stocare pur, nod de martor de consens, nod de fuziune în fundal sau gateway de protocol fără stare.

## Guvernare multi-tenant

Un mecanism multi-tenant unic traversează toate protocoalele, permițând unui număr masiv de organizații să partajeze în siguranță același cluster.

- Izolare ușoară: spațiul de date și permisiunile sunt izolate pe organizație și pe bază de date; organizațiile inactive ocupă practic zero fire rezidente și memorie.
- Limite de expirare și cote: se susțin limite de expirare pe patru niveluri — organizație, bază de date, rol și sesiune — cu constrângeri unificate ale cotelor de resurse pentru PostgreSQL și S3.
- Măsurare în timp real: statistică continuă pe organizație a utilizării pentru calcul, citire/scriere și stocare, facilitând conectarea directă la facturare și alocare de costuri.

## Pași următori

- [Stratul de stocare a obiectelor](./storage.md): aprofundarea designului bazei de persistență.
- [Stratul de bază de date relațională](./db.md): aprofundarea mecanismelor de tranzacții distribuite și de cache.
- [Runtime de funcții și servicii de extensie](./runtime.md): aprofundarea runtime-ului de funcții și a sarcinilor programate.
- [Mediu de dezvoltare](../deploy/dev.md): pornirea rapidă a unei instanțe de nod unic pe mașina locală cu Docker.
