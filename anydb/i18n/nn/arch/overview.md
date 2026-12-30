# Arkitektoversikt

AnyDB integrerer protokkolinngang, funksjonskjører, relasjonell database og korreksjonskodet objektlager i same prosessgrunnlag, og kan etter behov oppdelast i uavhengig skalbare rolleknotar.

```mermaid
flowchart TD
  subgraph app["Funksjonskjører og utvidingstjenester"]
    direction LR
    WEB["DNS / sertifikat / e-post<br>aktiverast etter behov"]
    WK["Funksjonskjører<br>innsatt workerd"]
    CRON["Tidsstyrte oppgåver<br>pg_cron / utlølarar"]
  end

  subgraph db["Database- og grensesjikt"]
    direction LR
    PG["PostgreSQL-protokoll<br>pgvector / fulltekstsøking"]
    KV["Distribuert nøkkel-verdi og transaksjonar<br>LSM / to-nivå hybrid melleminnlaging"]
    S3["S3-objektgateway<br>9000"]
  end

  subgraph obj["Objektleggingsjikt"]
    direction LR
    OBJ[("Korreksjonskodet objektlager<br>hierarkisk komprimering / varmkaprasjon")]
    CON["QuePaxa-konsensus<br>MementoHash-routing"]
  end

  subgraph base["Underliggande motor"]
    direction LR
    HIO["hio asynkron kjører<br>io_uring / kjernebinding / forbingsdvale"]
    DISK["Lagremidde<br>lokale mapper / Linux rå NVMe"]
  end

  WEB --> WK
  CRON -. vekking .-> WK
  WK ==>|SQL lesing/skriving| PG
  WK ==>|Objekt lesing/skriving| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Topologisk medlem .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Dokumentnavigasjon etter sjikt

- [Objektleggingsjikt](./storage.md): S3-kompatibel protokoll, korreksjonskode, hierarkisk komprimering, varmkaprasjon, konsensusrouting og direkte skriving til råplater.
- [Relasjonell databasesjikt](./db.md): PostgreSQL-kompatibel, nøkkel-verdi-motor retta mot objektlager, to-nivå melleminnlaging, tilstandslaus utrekning og distribuerte transaksjonar.
- [Funksjonskjører og utvidingstjenester](./runtime.md): Innsatt `workerd` funksjonskjører, distribuerte tidsstyrte oppgåver, e-post, sertifikat og domenetolking.

## Korleis integrerer dei ulike sjikta

Sjiktinndeling betyr ikkje at fleire mikrotjenester peikar imot kvarandre. AnyDB integrerer alle evnane til eitt heilskapleg system via to mekanismar.

- Direkte tilkalling i same prosess og gjennomsiktig bytting mellom knotar:

  Ved ein-maskin-installasjon kallar dei ulike sjikta kvarandre direkte i same prosess, utan nettsensjonaliseringsoverhead.

  Når systemet er fordelt over fleire maskiner, byt dei same grensesnitta automatisk over til QUIC-nettverkstilkallingar mellom knotar (intranett: standard utan kryptering + CRC32C-sjekk for redusert overhead; internett: toveges TLS-kryptert autentisering), medan øvste logikk er uendra.

- Modulær tilpassing og katalogbasert rolleoppstilling:

  Serveren støttar kutt av moduler ved kompilering, og ved køyring rekk det med å plassere einskilde `.nt`-filer i konfigurasjonsmappen for å bestemme maskinrolla.

  Same bilete kan starte ein alltings ein-knott, eller delast opp i rent lagerknott, konsensusviteknott, bakgrunnsamanslåingsknott eller tilstandslaus protokkollport.

## Flerbrukarforvalting

Ein samla flerbrukarmekanisme gjenver gjennom alle protokollar, slik at store mengder organisasjonar kan dele same kluster på ein sikker måte.

- Lettviktsisolering: Dataområde og løyningar er isolerte per organisasjon og database. Inaktive organisasjonar krev i praksis ingen permanente trådar eller minne.
- Tidsgrensar og kvotar: Støttar fire nivå av tidsgrensar for organisasjon, database, rolle og sessjon, med samla ressurskvotering for PostgreSQL og S3.
- Reellidsmåling: Samle kontinuerleg statistikk for utrekning, lesing/skriving og lagringsbruk per organisasjon, slik at fakturering og kostnadsfordeling enkelt kan knytast til.

## Neste steg

- [Objektleggingsjikt](./storage.md): Djupdykk i det persistente grunnlaget.
- [Relasjonell databasesjikt](./db.md): Djupdykk i distribuerte transaksjonar og melleminnlaging.
- [Funksjonskjører og utvidingstjenester](./runtime.md): Djupdykk i funksjonskjører og tidsstyrte oppgåver.
- [Utviklingsmiljø](../deploy/dev.md): Start raskt ein ein-knott-instans lokalt med Docker.
