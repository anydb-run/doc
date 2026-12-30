# Översikt över arkitekturen

AnyDB integrerar protokollanslutning, funktionskörningstid, relationell databas och felkorrigerande objektlagring i samma processgrund och kan delas upp i oberoende skalerbara rollnoder efter behov.

```mermaid
flowchart TD
  subgraph app["Funktionskörningstid och extensionstjänster"]
    direction LR
    WEB["DNS / certifikat / e-post<br>Aktiveras efter behov"]
    WK["Funktionskörningstid<br>Inbäddad workerd"]
    CRON["Planerade uppgifter<br>pg_cron / utlösare"]
  end

  subgraph db["Databas- och gränssnittslager"]
    direction LR
    PG["PostgreSQL-protokoll<br>pgvector / helsök"]
    KV["Fördelade nyckel-värde och transaktioner<br>LSM / tvåstegad hybridcache"]
    S3["S3 objektgateway<br>9000"]
  end

  subgraph obj["Objektlager"]
    direction LR
    OBJ[("Felkorrigerande objektlagring<br>Hierarkisk komprimering / online varmt skalning")]
    CON["QuePaxa-konsensus<br>MementoHash-rutning"]
  end

  subgraph base["Underliggande motor"]
    direction LR
    HIO["hio asynkron körtid<br>io_uring / kärnbundning / anslutningssöm"]
    DISK["Lagringsmedium<br>Lokal katalog / Linux rå NVMe"]
  end

  WEB --> WK
  CRON -. väckning .-> WK
  WK ==>|SQL läs/skriv| PG
  WK ==>|Objekt läs/skriv| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Toplogi-medlem .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Dokumentation i lager

- [Objektlager](./storage.md): S3-protokollkompatibelt, felkorrigerande kodning, hierarkisk komprimering, varmt skalning, konsensusrutning och direkt skrivning till råa skivor.
- [Relationell databaslager](./db.md): PostgreSQL-kompatibel, nyckel-värde-motor för objektbaserad lagring, tvåstegad cache, tillståndslos beräkning och fördelade transaktioner.
- [Funktionskörningstid och extensionstjänster](./runtime.md): Inbäddad `workerd`-funktionskörningstid, fördelade planerade uppgifter, e-post, certifikat och domännamnsuppslagning.

## Hur lagren integreras

Lagring i sig innebär inte att flera mikrosviter skickas fram och tillbaka. AnyDB integrerar alla funktioner till ett helt via två mekanismer.

- Direkta anrop inom samma process och transparent växling mellan noder:

  Vid enkelmaskinsinstallation anropar lagren varandra direkt inom samma process utan nätverksserialiseringskostnad.

  Efter uppdelning på flera maskiner växlar samma gränssnitt automatiskt till QUIC-nätverksanrop mellan noder (intranet: ingen kryptering som standard + CRC32C-verifiering för lägre kostnad; publika nät: ömsesidig TLS-kryptering och -autentisering), medan logiken på övre nivå förblir oförändrad.

- Körning efter behov och katalogbaserad rollorkestering:

  Servern stöder kappning av moduler vid kompilering efter behov; vid körtid räcker det att lägga motsvarande `.nt`-fil i konfigurationskatalogen för att bestämma maskinens roll.

  Samma image kan antingen startas som en fullfunktions-enkelnod eller delas upp i en ren lagringsnod, en konsensusvittnesnod, en bakgrundsmattningsnod eller en tillståndslos protokollgateway.

## Multitenant-styrning

En enhetlig multitenantmekanism sträcker sig genom alla protokoll och gör att stora antal organisationer kan säkert dela samma kluster.

- Lättviktsisolering: datautrymme och behörigheter isoleras per organisation och databas; inaktiva organisationer binder i princip inga permanenta trådar eller minne.
- Tidsgränser och kvoter: stöder fyra nivåer av tidsgränser för organisation, databas, roll och session samt enhetliga resurskvoter för PostgreSQL och S3.
- Realtidsmätning: kontinuerlig statistik på beräkning, läs/skriv och lagringsanvändning per organisation, för enkel koppling till fakturering och kostnadsfördelning.

## Nästa steg

- [Objektlager](./storage.md): Lär dig mer om beständighetens underliggande design.
- [Relationell databaslager](./db.md): Lär dig mer om fördelade transaktioner och cachemekanismer.
- [Funktionskörningstid och extensionstjänster](./runtime.md): Lär dig mer om funktionskörningstid och planerade uppgifter.
- [Utvecklingsmiljö](../deploy/dev.md): Starta en ensamnodinstans snabbt lokalt med Docker.
