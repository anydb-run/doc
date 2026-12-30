# Visió general de l'arquitectura

AnyDB integra l'accés de protocols, el runtime de funcions, la base de dades relacional i l'emmagatzament d'objectes amb codi d'esborrament en un mateix procés base, que es pot dividir sota demanda en nodes de rol escalables de manera independent.

```mermaid
flowchart TD
  subgraph app["Runtime de funcions i serveis d'extensió"]
    direction LR
    WEB["DNS / Certificats / Correu<br>Activació sota demanda"]
    WK["Runtime de funcions<br>workerd integrat"]
    CRON["Tasques programades<br>pg_cron / Disparadors"]
  end

  subgraph db["Capa de base de dades i interfícies"]
    direction LR
    PG["Protocol·de PostgreSQL<br>pgvector / cerca a text complet"]
    KV["Clau-valor distribuït i transaccions<br>LSM / memòria cau híbrida de dos nivells"]
    S3["Passarella d'objectes S3<br>9000"]
  end

  subgraph obj["Capa d'emmagatzament d'objectes"]
    direction LR
    OBJ[("Emmagatzament d'objectes amb codi de errada<br>Compressió per nivells / expansió en calent en línia")]
    CON["Consens QuePaxa<br>Enrutament MementoHash"]
  end

  subgraph base["Motor subjacent"]
    direction LR
    HIO["hio temps d'execució asíncron<br>io_uring / vinculació a nucli / suspensió de connexions"]
    DISK["Mitjà d'emmagatzament<br>Directori local / NVMe nu de Linux"]
  end

  WEB --> WK
  CRON -. despertar .-> WK
  WK ==>|Lectura/escriptura SQL| PG
  WK ==>|Lectura/escriptura d'objectes| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Membre topològic .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navegació de la documentació per capes

- [Capa d'emmagatzament d'objectes](./storage.md): compatible amb el protocol S3, codi de errada, compressió per nivells, expansió en calent, enrutament de consens i escriptura directa a disc nu.
- [Capa de base de dades relacional](./db.md): compatible amb PostgreSQL, motor de clau-valor per a emmagatzament d'objectes, memòria cau de dos nivells, càlcul sense estat i transaccions distribuïdes.
- [Temps d'execució de funcions i serveis d'extensió](./runtime.md): temps d'execució de funcions `workerd` integrat, tasques programades distribuïdes, correu electrònic, certificats i resolució de dominis.

## Com s'integren les capes

La separació per capes no implica múltiples microserveis que es transfereixen entre ells. AnyDB integra totes les capacitats en un sol conjunt mitjançant dos mecanismes.

- Connexió directa en el mateix procés i commutació transparent entre nodes:

  En un desplegament en un sol nucli, les capes es criden directament dins del mateix procés, sense cap despesa de serialització de xarxa.

  Un cop repartit entre diversos dispositius, la mateixa interfície commuta automàticament a crides de xarxa QUIC entre nodes (a la xarxa interna, per defecte sense xifratge + comprovació CRC32C per reduir la despesa; a la xarxa pública, s'activa autenticació xifrada TLS bidireccional); la lògica de la capa superior no canvia.

- Retall a la demanda i orquestració de rols per directori:

  El costat servidor permet retallar mòduls a la compilació segons calgui; en temps d'execució, només cal dipositar el fitxer `.nt` corresponent al directori de configuració per determinar el rol local.

  Amb la mateixa imatge es pot iniciar un node monolític amb totes les capacitats o descompondre'l en un node només d'emmagatzament, un node de testimoni de consens, un node de compactació en segon pla o una passarella de protocol sense estat.

## Governança multinani

Un mecanisme de multinani unificat transita tots els protocols i permet que un nombre enorme d'organitzacions comparteixin el mateix cluster de manera segura.

- Aïllament lleuger: els espais de dades i els permisos s'aïllen per organització i per base de dades; les organitzacions inactives ocupen pràcticament cap fil o memòria resident.
- Temps d'expiració i quotes: admet límits de temps d'expiració a quatre nivells (organització, base de dades, rol i sessió) i aplica quotes de recursos de PostgreSQL i S3 de forma unificada.
- Mesura en temps real: es segueix de manera contínua l'ús de càlcul, lectura/escriptura i emmagatzament per organització, cosa que facilita la integració directa amb la facturació i la imputació de costos.

## Passos següents

- [Capa d'emmagatzament d'objectes](./storage.md): coneixeu a fons el disseny de la base de persistència.
- [Capa de bases de dades relacional](./db.md): Compreneu a fons les transaccions distribuïdes i els mecanismes de memòria cau.
- [Runtime de funcions i serveis d'extensió](./runtime.md): Compreneu a fons el runtime de funcions i les tasques programades.
- [Entorn de desenvolupament](../deploy/dev.md): Inicieu ràpidament una instància de node únic localment amb Docker.
