# Muhtasari wa Miundo

AnyDB inajumlisha utoaji wa protokoli, wafti ya vitendo, hifadhi ya data ya uhusiano na hifadhi ya vitu kwa kode ya ukandamizaji katika msingi mmoja wa mchakato, na inaweza kugawanywa kwenye nodi za majukumu zinazoweza kupanuliwa na kupunguzwa bila kudhibitishwa.

```mermaid
flowchart TD
  subgraph app["Wafti ya vitendo na huduma za ugavi"]
    direction LR
    WEB["DNS / Sifati / Barua pepe<br>Kuwasha kulingana na hitaji"]
    WK["Wafti ya vitendo<br>workerd iliyowekwa ndani"]
    CRON["Kazi za muda<br>pg_cron / vigeu"]
  end

  subgraph db["Tabaka ya hifadhi ya data na vyungo"]
    direction LR
    PG["Protokoli ya PostgreSQL<br>pgvector / utafutaji wa maandishi yote"]
    KV["Maanga ya kimuundo na mataxiti<br>LSM / keshi shirikishi ya ngapi mbili"]
    S3["Lango la vitu la S3<br>9000"]
  end

  subgraph obj["Tabaka ya hifadhi ya vitu"]
    direction LR
    OBJ[("Hifadhi ya vitu kwa kode ya ukandamizaji<br>Mkusanyiko wa makanda / uongozaji kasi mtandaoni")]
    CON["Ushirikiano wa QuePaxa<br>Usafirishaji wa MementoHash"]
  end

  subgraph base["Enjin ya chini"]
    direction LR
    HIO["hio wafti isiyo mtiririko<br>io_uring / kuunganisha kiini / kupumzika la viunganishi"]
    DISK["Vifaa vya hifadhi<br>Kurasa la ndani / NVMe nyekundu la Linux"]
  end

  WEB --> WK
  CRON -. kutawisha .-> WK
  WK ==>|SQL kusoma na kuandika| PG
  WK ==>|Kusoma na kuandika vitu| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Wanachama wa topolojia .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Uongozaji wa hati kwa kanda

- [Tabaka ya hifadhi ya vitu](./storage.md): inakubali protokoli ya S3, kode ya ukandamizaji, mkusanyiko wa makanda, uongozaji kasi, usafirishaji wa ushirikiano na kuandika moja kwa moja kwenye diski nyekundu.
- [Tabaka ya hifadhi ya data ya uhusiano](./db.md): inakubali PostgreSQL, enjin ya maanga inayoelekea hifadhi ya vitu, keshi ya ngapi mbili, mahesabu bila hali na mataxiti ya kimuundo.
- [Wafti ya vitendo na huduma za ugavi](./runtime.md): wafti ya vitendo ya `workerd` iliyowekwa ndani, kazi za muda za kimuundo, barua pepe, sifati na utafutaji wa jina la kikoa.

## Jinsi kila tabaka linavyojumlishwa

Kuwa na tabaka haumaanishi seti nyingi za huduma ndogo zikisafirisha habari tofauti. AnyDB inatumia mifumo miwili kujumuisha uwezo wote kama kitu kimoja.

- Muunganisho moja kwa moja wa mchakato mmoja na kubadilisha kwa uwazi kati ya nodi:

  Wakati wa usambazaji wa kompyuta moja, kila tabaka huhitajishwa moja kwa moja ndani ya mchakato mmoja, bila gharama ya mfulumbe wa mtandao.

  Baada ya kugawanywa kwenye kompyuta nyingi, vyungo hivyo hivyo vinabadilika kwa kiume vya kuwa wito wa mtandao wa QUIC kati ya nodi (mtandao wa ndani kwa sasa hauna usimbaji na CRC32C ukaguzi kupunguza gharama, mtandao wa nje hutumia usimbaji na uthibitisho wa TLS wote wawili), mantiki ya tabaka ya juu haibadiliki.

- Kupunguza kulingana na hitaji na mpangilio wa majukumu kwa njia ya kurasa:

  Mwoko unaoweka unaruhusu kupunguza vifaa kulingana na hitaji wakati wa kusindikiza; wakati wa kufanya kazi, inatosha kuweka faili la `.nt` la uhusisho katika kurasa ya mpangilio ili kuthiba jukumu la kompyuta hii.

  Picha hiyo hiyo inaweza kutumika kuanzisha nodi moja ya uwezo wote, au kugawanywa kwenye nodi za hifadhi pekee, nodi za ushahidi wa ushirikiano, nodi za uchanganuzi wa chini au lango la protokoli bila hali.

## Utawala wa wasamai wengi

Mfumo wa wasamai wengi wenye mazingira sawa unaopita protokoli zote, na kuruhusu shirika makubwa kubadilishana salama picha moja ya kundi.

- Utengano wa nyembamba: kutenganisha nafasi ya data na ruhusa kwa kila shirika na hifadhi ya data, shirika lisilo na shughili halijitii sehemu kubwa ya viungo na kumbukumbu.
- Muda wa kupita na mipaka: inakubali mipaka ya muda katika ngapi nne - shirika, hifadhi ya data, jukumu na mazungumzo, na kutekeleza mipaka ya rasilimali ya PostgreSQL na S3 kwa njia moja.
- Kuhesabu kwa wakati: inahesabu matumizi ya mahesabu, kusoma na kuandika na hifadhi kwa kila shirika kwa mwelekeo, na kurahisisha kuunganisha moja kwa moja na usambazaji wa malipo na usambazaji wa gharama.

## Hatua inayofuata

- [Tabaka ya hifadhi ya vitu](./storage.md): kubuni cha msingi wa kudumu kwa kina.
- [Tabaka ya hifadhi ya data ya uhusiano](./db.md): mataxiti ya kimuundo na mifumo ya keshi kwa kina.
- [Wafti ya vitendo na huduma za ugavi](./runtime.md): wafti ya vitendo na kazi za muda kwa kina.
- [Mazingira ya ustadi](../deploy/dev.md): kuanzisha nodi moja ya kazi kwa kasi kwenye kompyuta yako kwa kutumia Docker.
