# Architectuuroverzicht

AnyDB integreert protocoltoegang, functieruntimes, relationele databases en erasure-coded objectopslag in één processbasis en kan op afroep worden opgesplitst in onafhankelijk schaalbare rolknopen.

```mermaid
flowchart TD
  subgraph app["Functieruntimes en uitbreidingsdiensten"]
    direction LR
    WEB["DNS / certificaten / e-mail<br>Op afroep inschakelen"]
    WK["Functieruntimes<br>Ingebedde workerd"]
    CRON["Geprogrammeerde taken<br>pg_cron / triggers"]
  end

  subgraph db["Databaselaag en interfaces"]
    direction LR
    PG["PostgreSQL-protocol<br>pgvector / full-text-zoeken"]
    KV["Gedistribueerde key-value en transacties<br>LSM / tweetraps gemengde cache"]
    S3["S3-objectgateway<br>9000"]
  end

  subgraph obj["Objectopslaglaag"]
    direction LR
    OBJ[("Erasure-coded objectopslag<br>Gelagde compressie / online hot-expansie")]
    CON["QuePaxa-consensus<br>MementoHash-routing"]
  end

  subgraph base["Onderliggende engine"]
    direction LR
    HIO["hio asynchrone runttime<br>io_uring / core-binding / verbindingsslaap"]
    DISK["Opslagmedia<br>Lokale map / Linux bare NVMe"]
  end

  WEB --> WK
  CRON -. Opwekken .-> WK
  WK ==>|SQL-lezen/schrijven| PG
  WK ==>|Object-lezen/schrijven| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Topologielid .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Gelagde documentnavigatie

- [Objectopslaglaag](./storage.md): S3-protocolcompatibel, erasure coding, gelagde compressie, hot-expansie, consensus-routing en directe schijfschrijving.
- [Relationele databaselaag](./db.md): PostgreSQL-compatibel, key-value-engine voor objectopslag, tweetraps cache, stateless berekening en gedistribueerde transacties.
- [Functieruntimes en uitbreidingsdiensten](./runtime.md): Ingebedde `workerd`-functieruntimes, gedistribueerde geprogrammeerde taken, e-mail, certificaten en domeinnaamoplossing.

## Hoe de lagen met elkaar integreren

Lagging betekent niet dat er meerdere microservices onderling doorverzoeken. AnyDB integreert alle functies tot één geheel via twee mechanismen.

- Rechte verbinding binnen één proces en transparante schakeling tussen knopen:

  Bij een single-node-implementatie roepen de lagen elkaar rechtstreeks binnen hetzelfde proces aan, zonder netwerkserialisatie-overhead.

  Na splitsing over meerdere machines schakelen dezelfde interfaces automatisch over naar QUIC-netwerkaanroepen tussen knopen (standaard zonder encryptie + CRC32C-verificatie voor lagere overhead op het interne netwerk, met wederzijdse TLS-verificatie over het publieke net), terwijl de hogere logica ongewijzigd blijft.

- Modules op maat uitschakelen en mapgebaseerde rol-orchestratie:

  De server ondersteunt het op maat uitschakelen van modules op compileermoment; op draaitijd bepaalt je node-rol simpelweg door het bijbehorende `.nt`-bestand in de configuratiemap te plaatsen.

  Eén en hetzelfde image kan een alleskunnende single node starten of worden opgesplitst in een pure opslagknop, een consensus-bewijsknop, een achtergrond-mergeknop of een stateless protocolgateway.

## Multitenant-governance

Eén unified multitenant-mechanisme doorloopt alle protocollen en stelt een enorme hoeveelheid organisaties in staat om veilig hetzelfde cluster te delen.

- Lichte isolatie: dataruimte en machtigingen zijn geïsoleerd per organisatie en per database; inactieve organisaties gebruiken vrijwel geen persistente threads en geheugen.
- Timeouts en quota's: ondersteunt vier niveaus van timeout-beperkingen (organisatie, database, rol en sessie) en imposeert uniforme resourcequota's voor PostgreSQL en S3.
- Realtime meting: continu bijhoudt per organisatie de berekening, lees-schrijf- en opslaggebruik, wat directe koppeling aan facturering en kostentoewijzing vergemakkelijkt.

## Volgende stappen

- [Objectopslaglaag](./storage.md): Diepere inzichten in het ontwerp van de persistentiebasis.
- [Relationele databaselaag](./db.md): Diepere inzichten in gedistribueerde transacties en cachelogica.
- [Functieruntimes en uitbreidingsdiensten](./runtime.md): Diepere inzichten in de functieruntimes en geprogrammeerde taken.
- [Ontwikkelomgeving](../deploy/dev.md): Start snel een single-node-instantie lokaal met Docker.
