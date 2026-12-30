# Gweld Cynhwysol o'r Dyluniad

Mae AnyDB yn cyfuno mynediad i brotocolau, runtime ffwythiannau, cronfodd ddata perthynasol a storiwr gwrthrysau codiad gollyngiad mewn sail broses sengl, yn eu hollwng yn nodydd rol sydd yn gallu cael eu ehangu neu eu lleihau'n annibynnol ar ofyn.

```mermaid
flowchart TD
  subgraph app["Runtime Ffwythiannau a Gwasanaethau Estynedig"]
    direction LR
    WEB["DNS / Tystysgeddau / E-bost<br>Wedi'u galluoglu ar ofyn"]
    WK["Runtime Ffwythiannau<br>workedd wedi'i fewnosod"]
    CRON["Dyletswyddion amserlenedig<br>pg_cron / trigrysbwyryddion"]
  end

  subgraph db["Haen Cronfodd Ddata a Rhyngwyneb"]
    direction LR
    PG["Protocol PostgreSQL<br>pgvector / chwilio testun llawn"]
    KV["Allwedd-gwerth dosbarthedig a thransiwnau<br>LSM / cyflwr hydlyd dwy lefel"]
    S3["Porth Gwrthrysau S3<br>9000"]
  end

  subgraph obj["Haen Storiar Gwrthrysu"]
    direction LR
    OBJ[("Storiar Gwrthrysu Codiad Gollyngiad<br>Cywasgu mewn haenau / ehangu poeth ar-lein")]
    CON["Cytundeb QuePaxa<br>Routing MementoHash"]
  end

  subgraph base["Injan Sylfaenol"]
    direction LR
    HIO["hio runtime anghydnodol<br>io_uring / rhwymo i gryn / ysbyth cysylltiadau"]
    DISK["Cyfrwng Storiar<br>Modiwl leol / NVMe gollwng Linux"]
  end

  WEB --> WK
  CRON -. gwadiw .-> WK
  WK ==>|Darllen a Llunio SQL| PG
  WK ==>|Darllen a Llunio Gwrthrysu| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Aelodau topoleg .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Llywio Dogfennau Haenog

- [Haen Storiar Gwrthrysu](./storage.md): Cytundeb protocol S3, codiad gollyngiad, cywasgu mewn haenau, ehangu poeth, routing cytundeb a sgrifennu uniongyrchol i ddisg gollwng.
- [Haen Cronfodd Ddata Perthynasol](./db.md): Cytundeb PostgreSQL, injin allwedd-gwerth wedi'i chymryd o storiwr gwrthrysu, cyflwr dwy lefel, cyfrifiadu heb gyflwr a thransiwnau dosbarthedig.
- [Runtime Ffwythiannau a Gwasanaethau Estynedig](./runtime.md): Runtime ffwythiannau `workerd` wedi'i fewnosod, dyletswyddion amserlenedig dosbarthedig, e-bost, tystysgeddau a dadansoddi enwau parth.

## Sut mae'r Haenau yn Cyfuno

Nid yw haenu yn golygu nifer o wasanaethau bach yn anfon ymlaen aml. Mae AnyDB yn defnyddio ddwy fecanwaith i gyfuno pob gallu i un cyfanraddol.

- Cysyllt uniongyrchol broses sengl a newid rhwydd nad yw'n weledol rhwng nodydd:

  Aragollwng un peiriant, mae pob haen yn galw uniongyrchol o fewn yr un broses, heb losgi rhwydweithio neu ddiweddysgu.

  Ar ôl eu rhannu i lawer o feiriant, mae'r un rhyngwyneb yn newid yn awtomatig i galwadau rhwydweithio QUIC rhwng nodydd (rhwyd mewnol: heb amgryptio ar y ddamcaniaeth + gwirio CRC32C i leihau losgi; rhwyd cyhoeddus: amgryptio a chadarnhau TLS dwy-lwybr gweithredol), nid yw'r logic uchod yn newid.

- Clipio ar ofyn a chynllunio rolau mewn fformat ffolder:

  Mae'r gwasanaeth yn cefnogi clipio modïwlaidd ar bwynt cyfiepsi; ar bwynt gweithredu, mae'n ddigon osod y ffeil `.nt` gyfatebol yn y ffolder gosod i benderfynu rol y peiriant lleol.

  O'r un ddylun, gellir cychwyn nodyn sengl bob-gallu, neu ei hollwng i nodyn storio pur, nodyn gwybydd cytundeb, nodyn cyfuno cefndrol neu borth protokol heb gyflwr.

## Llywiant Aml-dalenydd

Mae mecanwaith aml-dalenydd unffurf yn rhedeg trwy bob protokol, gan ganiatáu i ffigur o sefydliadau rannu'r un grwp yn ddiogel.

- Gollwng pwysig: gollwng gofod data a hawliau yn ôl sefydliad a chronfodd ddata; sefydliadau gwag yn cymryd bron dim gwathell bythiol na gofod。
- Terfynau amser a chrwiau: cefnogaeth ar gyfer terfynau amser ar bedair lefel – sefydliad, cronfodd ddata, rol a sesiwn – yn cyfyngu cyfartaledd adnoddau PostgreSQL a S3.
- Mesur ar y pryd: cyfrif parhaus defnydd cyfrifiadu, darllen/llunio a storfaint fesul sefydliad, gan symleiddio cysylltadau uniongyrchol â billio a rhannu costau.

## Y Cam Nesaf

- [Haen Storiar Gwrthrysu](./storage.md): Deall yn fanwl dyluniad y sylfaen gadwraethus.
- [Haen Cronfodd Ddata Perthynasol](./db.md): Deall yn fanwl fecanwaith transiwnau dosbarthedig a chydryf.
- [Runtime Ffwythiannau a Gwasanaethau Estynedig](./runtime.md): Deall yn fanwl runtime ffwythiannau a dyletswyddion amserlenedig.
- [Amgylchedd Datblygu](../deploy/dev.md): Cychwyn nodyn sengl ar eich peiriant gyda Docker yn gywir cyflym.
