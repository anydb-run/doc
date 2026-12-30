# Réamhaisnéis an tSocrúcháin

Tugann AnyDB ceangal prótacól, rithealaí feidhme, bunachar sonraí gaolmhar agus stóráil ábhairt le cóimheáin mhéada le chéile ar bhonn próiséas céanna, agus is féidir iad a roinnt de réir riachtanais ina mbuaicinn rólacha atá in ann scálú go neamhspleách.

```mermaid
flowchart TD
  subgraph app["Rithealaí feidhme agus seirbhísí leathnú"]
    direction LR
    WEB["DNS / Teisteanais / Ríomhphost<br>gairmte de réir riachtanais"]
    WK["Rithealaí feidhme<br>workerd idirghreamaithe"]
    CRON["Tascanna amaíochta<br>pg_cron / cruthaitheoirí"]
  end

  subgraph db["Bunachar sonraí agus sraith eangálacha"]
    direction LR
    PG["Prótacal PostgreSQL<br>pgvector / cuimsiú slonn iomláin"]
    KV["Eochrach-isluachanna dáileachta agus gnóthaí<br>LSM / cacsán mheascach dhá leibhéal"]
    S3["Gateagán ábhairt S3<br>9000"]
  end

  subgraph obj["Sraith stórála ábhairt"]
    direction LR
    OBJ[("Stóráil ábhairt le cóimheáin mhéada<br>Comhbhrú céimeanta / leathnú teolaíneach ar líne")]
    CON["Comhdhéanamh QuePaxa<br>Rútaíocht MementoHash"]
  end

  subgraph base["Einnseán bunaidh"]
    direction LR
    HIO["Rithealaí asioncronach hio<br>io_uring / ceangal ar an gcroí / caidreamh ina leaba"]
    DISK["Meáin stórála<br>Idirlíon áitiúil / NVMe nocht Linux"]
  end

  WEB --> WK
  CRON -. deighilte .-> WK
  WK ==>|Léamh/scríobh SQL| PG
  WK ==>|Léamh/scríobh ábhairt| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Ball toipeolaíoch .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Treoir doiciméad sraitheach

- [Sraith stórála ábhairt](./storage.md): Comhoibionnach le prótacal S3, cóimheáin mhéada, comhbhrú céimeanta, leathnú teolaíneach, rútaíocht comhdhéanaigh agus scríobh díreach ar dheasc nocht.
- [Sraith bunachair sonraí gaolmhar](./db.md): Comhoibionnach le PostgreSQL, innill eochrach-isluachanna eite le stóráil ábhairt, cacsán dhá leibhéal, ríomh gan staide agus gnóthaí dáileachta.
- [Rithealaí feidhme agus seirbhísí leathnú](./runtime.md): Rithealaí feidhme `workerd` idirghreamaithe, tascanna amaíochta dáilte, ríomhphost, teisteanais agus réiteagán ainmneacha hosta.

## Conas a chomhcheanglaíonn gach sraith

Ní chiallaíonn sraitheacht go mbeadh ilghluktaí mhicrean-seirbhísí á n-aistriú ó cheann ceann ar a chéile. Ceanglaíonn AnyDB gach cumas le chéile i n-aonad amháin trí dhá mheicniúch.

- Ceangal díreach laistigh den phróiseas céanna agus comhartha tréthronach idir buaicinn:

  Nuair a dhíoltar é ar amháin mháisiún, glaotar ar gach sraith go díreach laistigh den phróiseas céanna, gan costas séalaíochta láimhse.

  Tar éis an córas a roinnt ar ilim mhaisin, athraíonn an t-eangáil chéanna go huathoimhneach ina nglaochanna láimhse QUIC idir-bhuacinn (ar an innlann, gan criptiú de réir réamhshocraithe, in aithne CRC32C chun costas a laghdú; trasna an eangála poiblí, ceadú criptiúchán TLS díchúinneach), gan aon athrú ar an eangáil uachtarach.

- Gearsú de réir riachtanais agus eangáil rólacha tráiteacha:

  Tacaíonn an t-áirgeán le modsúin a ghéarsú ag an am cothruithe de réir riachtanais; ag an am rith, ní gá ach an `.nt` comhaid ghaolmhara a chur sa bhéile ceadaithe chun ról an mhaisine a sholáthar.

  Ón n-ghéartha céanna, féidir nód aonair uilechumhachtach a thosú, nó é a roinnt ina nód stórála glan, nód ceadaithe comhdhéanaigh, nód chomhcheanglaigh cúil nó gateagán prótacáil gan staide.

## Rialtacht ilchiontaí

Trí mheicniúch ilchiontaí aontaithe tríd gach prótacal, ligeann sé do mhór-uimhreacha eagrán a roinnt go sláiminte ar an clúdar céanna.

- Aonáil éadrom: aonaítear spás sonraí agus cearta de réir eagrán agus bunachar sonraí; ní bhíonn eagraíocht inuallag ag glacadh go mór trádáin bhuan agus cuimhne.
- Tuarmaire agus cuotaí: tacaíonn sé le ceangalacht cuartha dhá leibhéal do eagrán, bunachar sonraí, ról agus seisiún; rialaíonn sé go haonfhoirmeach cuotaí acmhainní PostgreSQL agus S3.
- Tomhas beo: ábhrathú leanúnach ríomh, léamh/scríobh agus stóráil de réir eagrán, chun cur i gcomhtháthas díreach le billiú agus scoiriú costais.

## Ar aghaidh

- [Sraith stórála ábhairt](./storage.md): Tuiscint mhíniúch ar dhearadh an bhonn bhuanaithe.
- [Sraith bunachair sonraí gaolmhar](./db.md): Tuiscint mhíniúch ar ghnóthaí dáileachta agus meicniúcha cacsáin.
- [Rithealaí feidhme agus seirbhísí leathnú](./runtime.md): Tuiscint mhíniúch ar an rithealaí feidhme agus ar thascanna amaíochta.
- [Timpeallacht fhorbartha](../deploy/dev.md): Tosaigh sampla nód aonair go tapa ar an mháisiún áitiúil le Docker.
