# Përmbledhje e arkitekturës

AnyDB integron lidhjen e protokollit, kohën ekzekutuese të funksioneve, bazën e të dhënave relacionale dhe ruajtjen e objekteve me kod erasure në të njëjtën bazë procesi, duke u ndarë sipas nevojisë në nyje me role që mund të shtrihen ose zvogëlohen pavarësisht.

```mermaid
flowchart TD
  subgraph app["Koha ekzekutuese e funksioneve dhe shërbimet e zgjeruara"]
    direction LR
    WEB["DNS / Certifikata / Postë<br>Aktivizohet sipas nevojisë"]
    WK["Koha ekzekutuese e funksioneve<br>workerd i brendshëm"]
    CRON["Detyra të programuara<br>pg_cron / dhënsit"]
  end

  subgraph db["Shtresa e bazës së të dhënave dhe interfaseve"]
    direction LR
    PG["Protokoli PostgreSQL<br>pgvector / Kërkim i plotë teksti"]
    KV["Çelës-vlerë të shpërndara dhe transaksione<br>LSM / Kach i hibrid i dy niveleve"]
    S3["Porta e objekteve S3<br>9000"]
  end

  subgraph obj["Shtresa e ruajtjes së objekteve"]
    direction LR
    OBJ[("Ruajtje e objekteve me kod erasure<br>Komprimim me shtresa / Zhmadhim i nxehtë online")]
    CON["Konsensus QuePaxa<br>Rrugëzim MementoHash"]
  end

  subgraph base["Motori bazë"]
    direction LR
    HIO["hio koha ekzekutuese asinkrone<br>io_uring / Ngjiturje me bërës / Lidhje të ulëqura"]
    DISK["Mediumu i ruajtjes<br>Directori lokal / NVMe i thjeshtë Linux"]
  end

  WEB --> WK
  CRON -. Oseje .-> WK
  WK ==>|Lexim-shkrim SQL| PG
  WK ==>|Lexim-shkrim i objekteve| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Anëtarë topologjikë .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navigimi i dokumentacionit me shtresa

- [Shtresa e ruajtjes së objekteve](./storage.md): Protokolli i përshtatshëm me S3, kod erasure, komprimim me shtresa, zhmadhim i nxehtë, rrugëzim konsensusi dhe shkruarje direkte në disk.
- [Shtresa e bazës së të dhënave relacionale](./db.md): E përshtatshme me PostgreSQL, motor çelës-vlerë me orientim ndaj ruajtjes së objekteve, kach i dy niveleve, llogaritje pa gjendje dhe transaksione të shpërndara.
- [Koha ekzekutuese e funksioneve dhe shërbimet e zgjeruara](./runtime.md): Koha ekzekutuese e funksioneve me `workerd` të brendshëm, detyra të programuara të shpërndara, postë, certifikata dhe zgjidhje emrash domeni.

## Si integrohen shtresat

Ndarja me shtresa nuk do të thotë shërbime mikroligjore të shumëfishta që transmetojnë nga njëri në tjetër. AnyDB integron të gjitha kapacitetet në një të tërë përmes dy mekanizmave.

- Lidhje direkte në të njëjtin proces dhe kalim i transparent midis nyjeve:

  Në deploy të një nyje, shtresat thërrasin direkt brenda të njëjtit proces, pa kosto serializimi rrjeti.

  Pasi ndahet në disa makina, interfasi i njëjtë kalon automatikisht në thirrje rrjeti QUIC midis nyjeve (rrjeti i brendshëm pa enkriptim si parazhet + verifikim CRC32C për të ulur kostot, enkriptim dhe autentikim TLS me ndjekje të dyfishtë mbi rrjetin publik), logjika e sipërme mbetet e pangryer.

- Prerje sipas nevojisë dhe orkestrim i roleve me katalog:

  Shërbuesi mbështet prerjen e modulave sipas nevojisë në kohën e kompilimit; në kohën e ekzekutimit, thjesht vendosni skedarët përkatës `.nt` në direktorin e konfigurimit për të përcaktuar rolin e makinës.

  E njëjta imazh, mund të nisë një nyje të vetme të gjithanshme ose të ndahet në nyje ruajtjeje të pastër, nyje dëshmieje konsensusi, nyje bashkimi në prapaplan ose portë protokollat pa gjendje.

## Qeverisje e shumëqirësore

Mekanizmi i unifikuar i shumëqirësisë kalon përmes të gjitha protokolleve, duke lejuar që një numër të madh organizatash të përdorin me siguri të njëjtin cluster.

- Izolim i lehtë: ndarja e hapësirës së të dhënave dhe të drejtave sipas organizatës dhe bazës së të dhënave; organizatat e ulëqura pothuajse nuk zënë fije ose memorie të përhershme.
- Kufizim kohe dhe kuota: mbështet kufizime kohe në katër nivele – organizatë, bazë të dhënash, rol dhe sesion – dhe kufizim të unifikuar të kuotave të burimeve për PostgreSQL dhe S3.
- Matje në kohën reale: sipas organizatës mat vazhdimisht përdorimin e llogaritjes, leximit-shkrimit dhe ruajtjes, duke mundësuar lidhje të drejtpërdrejtë me faturimin dhe shpërndarjen e kostove.

## Hapat tjerë

- [Shtresa e ruajtjes së objekteve](./storage.md): Zbuloni thellë projektimin e bazës së përhershme të ruajtjes.
- [Shtresa e bazës së të dhënave relacionale](./db.md): Zbuloni thellë transaksionet e shpërndara dhe mekanizmat e kashit.
- [Koha ekzekutuese e funksioneve dhe shërbimet e zgjeruara](./runtime.md): Zbuloni thellë kohën ekzekutuese të funksioneve dhe detyrat e programuara.
- [Mjedisi i zhvillimit](../deploy/dev.md): Nisni shpejt një nyje të vetme në mesin tuaj me Docker.
