# Arkitekturoversigt

AnyDB integrerer protokoladgang, funktionsruntid, relationel database og erasure-code objektgem i én fælles procesplatform og kan efter behov opdeles i uafhængigt skalérbar rollenoder.

```mermaid
flowchart TD
  subgraph app["Funktionsruntid og udvidelsesservices"]
    direction LR
    WEB["DNS / certifikater / e-mail<br>Aktiveres efter behov"]
    WK["Funktionsruntid<br>Indlejret workerd"]
    CRON["Tidsbestemte opgaver<br>pg_cron / triggere"]
  end

  subgraph db["Database- og grænselag"]
    direction LR
    PG["PostgreSQL-protokol<br>pgvector / fuldtekstsøgning"]
    KV["Distribueret nøgle-værdi og transaktioner<br>LSM / to-niveaus hybridcache"]
    S3["S3-objektgateway<br>9000"]
  end

  subgraph obj["Objektgem-lag"]
    direction LR
    OBJ[("Erasure-code objektgem<br>Tieret komprimering / online hot-udvidelse")]
    CON["QuePaxa konsensus<br>MementoHash-routing"]
  end

  subgraph base["Underliggende motor"]
    direction LR
    HIO["hio asynkron runtime<br>io_uring / kernetilbinding / tilslutningshibernation"]
    DISK["Spænd medier<br>Lokalt katalog / Linux raw NVMe"]
  end

  WEB --> WK
  CRON -. vække .-> WK
  WK ==>|SQL læs/skriv| PG
  WK ==>|objekt læs/skriv| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. topologimedlem .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Lagbaseret dokumentationsnavigation

- [Objektgem-lag](./storage.md): S3-protokol-kompatibel, erasure-code, tieret komprimering, hot-udvidelse, konsensusrouting og direkte raw-disk-skrivning.
- [Relationel database-lag](./db.md): PostgreSQL-kompatibel, nøgle-værdi-motor med objektgem-orientering, to-niveaus cache, stateless beregning og distribuerede transaktioner.
- [Funktionsruntid og udvidelsesservices](./runtime.md): Indlejret `workerd`-funktionsruntid, distribuerede tidsbestemte opgaver, e-mail, certifikater og DNS-resolvering.

## Sådan integreres lagene

Lagdeling betyder ikke adskillige sæt mikroservices, der sender anmodninger hinanden imellem. AnyDB integrerer alle funktioner til én sammenhængende helhed gennem to mekanismer.

- Direkte samproces-kald og transparent mellem-node-skift:

  Ved single-node-installation kaldes lagene direkte inden for samme proces uden overhead fra netværksserialisering.

  Efter opsplitsning på flere maskiner skifter samme sæt interfaces automatisk til QUIC-netværkskald mellem noder (standard på internt net: ukrypteret + CRC32C-tjek for lavere overhead; tværsnet: muntieret TLS-kryptering og -autentificering), mens logikken i de øverste lag forbliver uændret.

- Efter-behov-konfiguration og katalogbaseret rollorkestrering:

  Serveren understøtter efter-behov-udtagning af moduler ved kompilering; ved runtime afgøres maskinens rolle ved blot at placere den tilsvarende `.nt`-fil i konfigurationskataloget.

  Samme image kan starte en fuldfungerende single-node eller opdeles i en ren spænd-node, en konsensusvidne-node, en baggrundskompaktions-node eller en stateless protokolgateway.

## Multitjenant-styring

En samlet multitjenant-mekanisme gennem alle protokoler gør det muligt for en stor mængde organisationer at dele samme cluster sikkert.

- Let isolation: Dataområder og tilladelser isoleres pr. organisation og database; inaktive organisationer optager næsten ingen permanente tråde eller hukommelse.
- Timeouts og kvoter: Understøtter fire niveauer af timeout-begrænsninger (organisation, database, rolle, session) samt samlet ressourcekvotering for PostgreSQL og S3.
- Realtime-måling: Kontinuerlig statistik pr. organisation for beregning, læs/skriv og spændbrugs for nem integrering med fakturering og omkostningsfordeling.

## Næste skridt

- [Objektgem-lag](./storage.md): Få en dybere forståelse af det persistente grundlags design.
- [Relationel database-lag](./db.md): Få en dybere forståelse af distribuerede transaktioner og cache-mekanismer.
- [Funktionsruntid og udvidelsesservices](./runtime.md): Få en dybere forståelse af funktionsruntiden og tidsbestemte opgaver.
- [Udviklingsmiljø](../deploy/dev.md): Start hurtigt en single-node-instans lokalt med Docker.
