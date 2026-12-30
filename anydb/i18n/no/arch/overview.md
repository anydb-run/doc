# Arkitektur-oversikt

AnyDB integrerer protokolltilkobling, funksjonsruntime, relasjonelt databasesystem og objektbevaring med erasure-koding i samme prosessgrunnlag, og deler seg etter behov opp i uavhengig skalbare rolleknoder.

```mermaid
flowchart TD
  subgraph app["Funksjonsruntime og utvidetjenester"]
    direction LR
    WEB["DNS / sertifikater / e-post<br>aktiveres etter behov"]
    WK["Funksjonsruntime<br>innebygd workerd"]
    CRON["Planlagte oppgaver<br>pg_cron / utløsere"]
  end

  subgraph db["Database og grensesnittlag"]
    direction LR
    PG["PostgreSQL-protokoll<br>pgvector / fulltekst-søk"]
    KV["Distribuert nøkkel-verdi og transaksjoner<br>LSM / todelt hybrid-cache"]
    S3["S3-objektgateway<br>9000"]
  end

  subgraph obj["Objektbevaringslag"]
    direction LR
    OBJ[("Objektbevaring med erasure-koding<br>hierarkisk komprimering / online varm-utvidelse")]
    CON["QuePaxa-konsensus<br>MementoHash-routing"]
  end

  subgraph base["Underliggende motor"]
    direction LR
    HIO["hio asynkron runtime<br>io_uring / kjernebinding / tilkobling i dvale"]
    DISK["Lagringsmedie<br>lokal katalog / Linux rå NVMe"]
  end

  WEB --> WK
  CRON -. vekke .-> WK
  WK ==>|SQL les/skriv| PG
  WK ==>|objekt les/skriv| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. topologimedlem .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navigasjon i lagdelt dokumentasjon

- [Objektbevaringslag](./storage.md): Kompatibel med S3-protokoll, erasure-koding, hierarkisk komprimering, varm-utvidelse, konsensusrouting og direkte skriving til rå skive.
- [Relasjonelt databaseslag](./db.md): Kompatibel med PostgreSQL, objekt-orientert nøkkel-verdi-motor, todelt cache, stateless beregning og distribuerte transaksjoner.
- [Funksjonsruntime og utvidetjenester](./runtime.md): Innebygd `workerd`-funksjonsruntime, distribuerte planlagte oppgaver, e-post, sertifikater og DNS-oppkobling.

## Hvordan lagene integreres

Lagdelt oppbygging betyr ikke at flere mikrotjenester veksler på å videresende. AnyDB bruker to mekanismer til å integrere alle evner til én helhet.

- Direkte kalling i samme prosess og gjennomsiktig skift mellom knoder:

  Ved enkeltmaskinsdeploying kaller lagene hverandre direkte i samme prosess, uten nettverksserialiseringskostnad.

  Etter utvidelse til flere maskiner skifter samme grensesnitt automatisk til QUIC-nettværkskallinger mellom knoder (innvendig nettverk: ingen kryptering som standard + CRC32C-kontrollsum for lav overhead, over offentlig nett: mottaker TLS-kryptert godkjenning), mens øverlagslogikk forblir uendret.

- Kunne etter behov og katalogbasert rolleoppsett:

  Tjernesiden støtter kompileringsfasestrimming av moduler; ved kjøretid trenger man bare legge til tilsvarende `.nt`-fil i konfig-katalogen for å bestemme maskinens rolle.

  Samme image kan starte som en fullfunksjonell enkeltknoder, eller oppdeles i ren lagringsknoder, konsensusvitneknoder, bakgrunnsmergeknoder eller stateless protokollgateway.

## Flertenant-styring

En samlet flertenant-mekanisme går gjennom alle protokoller, slik at store organisasjonsmengder kan trygt dele samme cluster.

- Lettvektsisolering: datarom og tilganger isoleres per organisasjon og database; inaktive organisasjoner krever nesten ingen faste tråder eller minne.
- Tidsbegrensning og kvoter: fire nivåer av timeout (organisasjon, database, rolle, sesjon), enhetlig ressurskvote for både PostgreSQL og S3.
- Reeltidsmåling: kontinuerlig statistik for beregning, les/skriv og lagringsbruk per organisasjon, for direkte kobling til fakturering og kostnadsfordeling.

## Neste steg

- [Objektbevaringslag](./storage.md): Dykk inn i persistensgrunnlagets design.
- [Relasjonelt databaseslag](./db.md): Dykk inn i distribuerte transaksjoner og cachemekanisme.
- [Funksjonsruntime og utvidetjenester](./runtime.md): Dykk inn i funksjonsruntime og planlagte oppgaver.
- [Utviklermiljø](../deploy/dev.md): Start raskt en enkeltknodeninstans lokalt med Docker.
