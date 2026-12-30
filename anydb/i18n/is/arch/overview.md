# Yfirlit yfir hönnun

AnyDB sameinar samskiptagáttir, falla­keytu, hlut­bundna gagna­grunn og geymslu með aflestraðum kóðum í sama ferli­grunn og skiptir í sjálfstæðar, auðfærar rolle­hnit­ur eftir þörf.

```mermaid
flowchart TD
  subgraph app["Falla­keyta og viðbótar­þjónusta"]
    direction LR
    WEB["DNS / vottorð / tölvupóstur<br>virkjast eftir þörf"]
    WK["Falla­keyta<br>upp­felld workerd"]
    CRON["Tímagáttar<br>pg_cron / hvöflar"]
  end

  subgraph db["Gagna­grunn og gátt­lag"]
    direction LR
    PG["PostgreSQL samankvæmi<br>pgvector / heild­texta­leitun"]
    KV["Skýggð lykil­gilda­kerfi og atvik<br>LSM / tveggja­stigs blandaður hlaður"]
    S3["S3 hlut­gátt<br>9000"]
  end

  subgraph obj["Hlut­gagn­geymsla­lag"]
    direction LR
    OBJ[("Hlut­gagn­geymsla með aflestraðum kóðum<br>Stigs­bundið þjöppun / auðfær stækkun í raðfari")]
    CON["QuePaxa samningur<br>MementoHash leið­beining"]
  end

  subgraph base["Grunn­smiðja"]
    direction LR
    HIO["hio ósam­hæf keyti<br>io_uring / kjarna­festing / tengingu­svéfn"]
    DISK["Geymslu­miðlar<br>Stað­bundinn mappi / hvollur NVMe í Linux"]
  end

  WEB --> WK
  CRON -. vekja .-> WK
  WK ==>|SQL les­/­skrift| PG
  WK ==>|Hlut­les­/­skrift| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Topólógíu­höfn .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Skjalaleiðsögn eftir lögum

- [Hlut­gagn­geymsla­lag](./storage.md): samhverft S3­samankvæmi, aflestraðir kóðar, stigs­bundið þjöppun, auðfær stækkun, samnings­leið­beining og bein­ritun á hvolla drif.
- [Hlut­bundin gagna­grunn­lag](./db.md): samhverft PostgreSQL, lykil­gilda­smiðja fyrir hlut­gagn­geymslu, tveggja­stigs hlaður, ánstands­reikningur og skýggð atvik.
- [Falla­keyta og viðbótar­þjónusta](./runtime.md): upp­felld `workerd` falla­keyta, skýggðir tíma­gáttar, tölvupóstur, vottorð og dómenni­leið­beining.

## Hvernig lög sameinast

Laga­skipting þýðir ekki að margar þunngjör­þjónustur skipti millum sín. AnyDB sameinar öll getum í eitt heild­arsamfelg með tveimur aðferðum.

- Beint tengi innan ferlis og gegnsær skipti milli hnita:

  Í einu vélinni kalla lög hvert annað beint innan sama ferlis án net­skrifta­kostnaðar.

  Aftur á fleiri vélar, sömu gagna­flæði skiptist sjálf­krafa yfir í QUIC net­skiptingu milli hnita (innskráð án krypt­íðar sjálf­gefið + CRC32C stað­festing til að lækka kostnað, tví­hliða TLS krypt­auð­kenning yfir alnetið); efri laga­leið­beining óhlið­ruð.

- Snið­skurð eftir þörf og mappaleið­skráð roll­skipun:

  Þjónusta­liðinn styður fjar­lægingu eininga við forritun; við keytu nægir `.nt` skrá í stilli­gangs­mappann til að ákvarða þjón­ustu­stöðu vélar­innar.

  Sömu mynd­skrá getur ræsið öll geta­hnitt eða skipt í hreinn geymslu­hnitt, samnings­vit­ni­hnitt, bakgrunns­samei­nings­hnitt eða án­stands­samankvæmis­gátt.

## Fjöl­skil­stjórnun

Sameiginleg fjöl­skil­aðferð lýt­ur yfir öll sam­ankvæmi og gerir stóran fjölda samtaka örugg­lega að hæfa að deila sömu ský.

- Létt sund­ur­munur: skiptir á gögn­rými og heim­ildum eftir samtök­um og gagna­grundum; hvíl­andi samtök nýta nær engar varan­legar þráðir né minni.
- Tíma­mörk og kvót­ur: stuðningur við fjög­ra stigs tíma­mörk fyrir samtök, gagna­grunnar, hlut­verk og seðl, með samein­legum kostnað­skiptum fyrir PostgreSQL og S3.
- Rað­fars­skref­mæling: endur­skráin á reik­ningi, les­/­skrift­not­kun og geymslu­not­kun eftir samtök­um, auðveld­andi beina tengingu við uppbær­skiptingu og kost­greiningu.

## Næsta skref

- [Hlut­gagn­geymsla­lag](./storage.md): nánari skoðun á varan­legum grunn­hönnun.
- [Hlut­bundin gagna­grunn­lag](./db.md): nánari skoðun á skýgg­ðum atvik­um og hlaða­aðferð­um.
- [Falla­keyta og viðbótar­þjónusta](./runtime.md): nánari skoðun á falla­keytu og tíma­gátt­um.
- [Þróun­umhverfi](../deploy/dev.md): skref­kasta í einu hniti með Docker á eigin vélinni.
