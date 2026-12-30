# Arsgitektuur-opsomting

AnyDB integreer protokol-ondersteuning, funksie-runtime, relasiedatabasis en aflossingskoduur-objekstoor in dieselfde prosessbasis en word op aanvraag opgesplits in onafhanklik skaalbare rolknope.

```mermaid
flowchart TD
  subgraph app["Funksie-runtime en uitgebreide dienste"]
    direction LR
    WEB["DNS / Sertifikate / E-pos<br>Op aanvraag geaktiveer"]
    WK["Funksie-runtime<br>Ingeboude workerd"]
    CRON["Geskeduleerde taken<br>pg_cron / Trigger"]
  end

  subgraph db["Databasis en koppelvlaklaag"]
    direction LR
    PG["PostgreSQL-protokol<br>pgvector / Voltekstsoektogte"]
    KV["Gedistribueerde sleutel-waarde en transaksies<br>LSM / Tweevoudige gemengde kas"]
    S3["S3-objekpog<br>9000"]
  end

  subgraph obj["Objekstoorlaag"]
    direction LR
    OBJ[("Aflossingskoduur-objekstoor<br>Gelaagde kompressie / Onlyn-uitbreiding")]
    CON["QuePaxa-konsensus<br>MementoHash-ruting"]
  end

  subgraph base["Onderliggende enjin"]
    direction LR
    HIO["hio asinkroniese-runtime<br>io_uring / Kerbinding / Verbindingslê"]
    DISK["Stoormedium<br>Plaaslike gids / Linux-kaal NVMe"]
  end

  WEB --> WK
  CRON -. Wakkermaak .-> WK
  WK ==>|SQL-lees/skryf| PG
  WK ==>|Objek-lees/skryf| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Topologiese lede .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Gelaagde dokumentnavigasie

- [Objekstoorlaag](./storage.md): S3-protokol-kompatibel, aflossingskoduur, gelaagde kompressie, onlyn-uitbreiding, konsensusruting en direkte skryf na kaal skive.
- [Relasiedatabasislaag](./db.md): PostgreSQL-kompatibel, objek-oriënteerde sleutel-waarde-enjin, tweevoudige kas, staatlose berekening en gedistribueerde transaksies.
- [Funksie-runtime en uitgebreide dienste](./runtime.md): Ingeboude `workerd`-funksie-runtime, gedistribueerde geskeduleerde taken, e-pos, sertifikate en domein-oplosing.

## Hoe die lae geïntegreer word

'n Gelaagde ontwerp beteken nie dat verskeie mikrodienste onderling verrynd word nie. AnyDB integreer alle vermoëns tot 'n geheel deur twee meganismes.

- Direkte prosessbinne-verbinding en deursigtige skakeling tussen knope:

  By 'n enkele masjien-uitvoering word die lae binne dieselfde prosess direk aangeroep, sonder netwerkseriëlisering-koste.

  Ná opsplitsing oor meerdere maskiene, skakel dieselfde koppelvlieke outomaties oor na QUIC-netwerkrope tussen knope (binnennetwerk: standaard sonder versleuteling + CRC32C-verifikasie om oorkoste te verlaag; openbare netwerk: wedersydse TLS-versleutelde outentisering), terwyl die hoërvlak-logika ongewysed bly.

- Opvraag-kappie en gidsgebaseerde rolregstelling:

  Die bediener ondersteun kompileertyd-moduleskappie op aanvraag; tydens uitvoering hoef jy slegs die ooreenstemmende `.nt`-lêer in die konfigurasiegids te plaas om die rol van die plaaslike masjien te bepaal.

  Disselfde beeld kan 'n veelzijdige enkele knoop begin, of opgesplits word na 'n suiwer stoor-knoop, konsensusgetuie-knoop, agtergrond-samevoegknoop of staatlose protokolpog.

## Multi-tenant-bestuur

Een enkele multi-tenant-meganisme strek deur alle protokole, wat 'n massiewe aantal organisasies toelaat om dieselfde kluster veilig te deel.

- Ligte isolasie: Datavolume en regte word per organisasie en databasis geïsoleer; inaktiewe organisasies gebruik byna geen permanente draadjies of geheue nie.
- Tydverstreke en kwotas: Ondersteun vier vlakke tydverstrekebeperkinge (organisasie, databasis, rol, sesie) en belemperk PostgreSQL- en S3-ressieskwotas uniform.
- Real-tyd meting: Berekening, lees/skryf en stoorverbruik word deurlopend per organisasie gestatisties, vir maklike direkte koppel aan fakturering en kosteverspreiding.

## Volgende stappe

- [Objekstoorlaag](./storage.md): Dieper insig in die persistensie-basisontwerp.
- [Relasiedatabasislaag](./db.md): Dieper insig in gedistribueerde transaksies en kasmeganismes.
- [Funksie-runtime en uitgebreide dienste](./runtime.md): Dieper insig in die funksie-runtime en geskeduleerde taken.
- [Ontwikkelingsomgewing](../deploy/dev.md): Begin vinnig 'n enkele-knoop-instaans op jou plaaslike masjien met Docker.
