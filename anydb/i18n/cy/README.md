<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Cliciwch i brofi cronfa ddata wasgaredig AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

Yn oes deallusrwydd artiffisial, mae prif ddefnyddwyr cronfau data yn newid o bobl i asiantaethau.

Ddeialog, dasg, ap — cronfau data yn cael eu creu unrhyw le, unrhyw bryd, yn cynhyddu'n barhaus.

Mae'r model newydd o gonfau data ddidwedd yn torri trwy architegtrau cronfau data traddodiadol:

- Gormod o monofonfau i'w cario:

  Mae cronfau data traddodiadol yn rhannu prosesau, cof cyfannol a phwls cysylltiadau yn ôl synhwr; hyd yn oed ar gwareiddell, maent yn cymryd llawer o gofod cof.

  Yn wynebu monofonfau ddidwedd a gaeu unrhyw beth, mewn gilydd hir, nid yw na'r offer na'r biliau yn cyfaddio.

- Cymhlygder gweithrediadau uchel:

  Wrth i gostau datblygu ostwng yn barhaus, mae "un sentiad i greu gwefan" yn dod yn arfer.

  Sefydlogi amgylchiadau ar gyfer asiantaethau a gosod allweddau yn dod yn gost weithrediadol newydd.

  Cronfau data, storio obyectau, parthoedd, tystysgrifau, e-bost a dasg amserlenedig, ac ati.

  Nifer o wasanaethau, bob un yn gweithredu ar ei ben ei hun, a chost cadw yn uchel.

- Ymestynadwyedd cyfyngedig:

  Mae datrysiadau fel [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) wedi eu hadeiladu ar SQLite a storio obyectau; er eu bod yn ysgafn i ddechrau, dim ond 10 GB yw terfyn gallu cronfa unigol, ac mae sgrifennu'n cael ei gyfyngu i fuddangldy unigol.

  Pryd bydd ap a grëwyd yn anhybodus yn gorlifo â gwythflow a data, bydd yn cyrraedd nenfwd yr architegtrau o ran gallu a thrwythwch yn fuan.

Mae oes newydd angen architeg newydd.

AnyDB wedi'i geni ar gyfer hynny, wedi'i adeiladu o ddim ar Rust.

## Architeg Technegol

AnyDB = storio obyectau + cronfa ddata + rhyddhad rhedeg swyddogaethau heb gae + dasg amserlenedig + gweinydd e-bost + ceisio tystysgrif yn awtomatig + datrys parthoedd + …

### Haen Storio Obyectau

Mae'r haen storio obyectau yn sylfaen barhaol yr holl system, yn defnyddio dyluniad nodyn cyfwerth, gall sefydlu cyfun heb ddibynnu ar wasanaethau allanol, yn storio data yn seiliedig ar gyfodi gollyngiant a gwasgu tryloyw haenog, ac yn gallu ehangu ar-lein heb orsaf.

#### Cysondeb Ryngweithiol â Protocol S3

- Rhyngwybyddion safonol, barod i'w ddefnyddio:

  Cysondeb ryngweithiol â Protocol S3 ar y lefel gyntefall, gan gefnogi: awdurdodebu arwyddog, uwchlwytho rhannog, rheoli fersiynau, cyfridi ar y gweinydd, polisiau mynediad, gosod ymestyniad, a glanhau gwres o hyd oes yn awtomatig.

  Gellir cysylltu defnyddwyr S3 presennol yn nifer o ieithoedd a'u offerynnau yn uniongyrchol heb newid.

- Optimeiddio integredig gwrthrychau mawr a bach:

  Mae gwrthrychau bach yn cael eu pacio a'u cydlynu'n awtomatig cyn ysgrifennu, gan atal llawer o ffeiliau bach rhag throi'r arnod o fewn; mae gwrthrychau mawr yn defnyddio darllen a sgrifennu striming, heb storio'r ffeil gyfan mewn cof.

  Mae sychiau storio a metadata gwrthrychau yn aildefnyddio'r haen allwedd-gwerth wasgaredig; mae blociau data go iawn yn cael eu gosod yn uniongyrchol i'r haen storio obyectau.

#### Storio Cyfodi Gollyngiant

- Gosod ar ysgyfadrwydd yn ôl maint y grwp:

  Mae cyfodi gollyngiant yn torri data i `K` bloc data, yna'n cyfrifo `M` bloc gwerthuso, cyfanswm `K+M` rhinfrwd, gwasgaredig ar fannau gwahanol neu ddryfion caled.

  Naill ai bloc data neu bloc gwerthuso sydd wedi cael eu diferynu, oni bai na chaer mwy nag `M` rhinfrwd gwerthuso golyng gwerthuso, gall unrhyw `K` rhinfrwd sy'n weddill gyfrifo'r data gwreiddiol yn llawn.

  Er enghraifft `2+1` cyfanswm 3 rhinfrwd; os collir unrhyw 1, gall y 2 sy'n weddill adfer; `4+2` cyfanswm 6 rhinfrwd; os colli unrhyw 2 ar yr un pryd, gellir adfer yn llawn.

  Un peiriant: sgrifennu uniongyrchol yn rhagosod (`1+0`), gormod sero.

  Mwy o nodynau grwp, mwy o blociau gwerthuso gellir eu gwasgaru dros fwy o blociau data, a gost effeithiol storio fesul uned yn is.

  Grwp bach 3 nodyn yn gallu gosod `2+1`, dim ond 1.5x gofod a 50% llai o dryfion caled o gymharu â thair rhinfrwd; 6+ dryfan yn gallu gosod `4+2`, yn y gofod 1.5x yr un pryd gellir gwrthsefyll dau dryfan gwaeth ar yr un pryd; grwp mawr 10+ dryfan yn gallu gosod `8+2` neu `16+4`, dim ond 1.25x gofod a 58%+ llai o dryfion caled o gymharu â thair rhinfrwd.

- Sacio dryfion araf a darllen ar gyfarn:

  Mae'r system yn dilyn ansawdd pob dryfan caled yn fyw, ac yn sacio dryfion araf neu waeth yn awtomatig.

  Wrth ddarllen, mae sawl dryfan yn tynnu ar yr un pryd; fel ei bod yn cael `K` rhinfrwd, mae'r data cyfan yn cael ei ailgynhesu ar unwaith, heb ddal ar yr un dryfan araf.

- Adferiad cefndir a chael lle'n awtomatig:

  Mae'r cefndir yn aros am ddeddf a chadw blociau data gollyng neu golledig.

  Pris bod darllen/sgrifennu arall yn brys, mae dasg adferiad yn lledaru'n awtomatig a chael lle, heb ddal bandwbwl gweithred.

#### Gwasgu Tryloyw Haenog

- Gwasgu haenog poeth/oer:

  Mae'r haen gwaelod yn integreiddio `mzstd` (Zstandard) a LZ4, wedi'u gweithredu mewn Rust pur.

  Data poeth yn defnyddio gwasgu cyflym i warchod oedi; data cynhes/oer yn defnyddio `mzstd` gydag isarddull gwasgu uchel ac yn cynnal gwrthrychol gael; ar gyfer data cyffredin fel cofnodion cronfa ddata, JSON, log a thestun, gellir arbed 50% i 75% o gofod ychwanegol.

- Sacio data gwasg annibyn yn awtomatig:

  Nodi fformatau gwasgedig fel JPEG, PNG, WebP, MP4, GZIP a data amgryptedig entropi uchel yn awtomatig; os na ellir eu gwasgu, cael eu gwneud ar y dryfan arall arall, heb wastraffu CPU; pan fo gwerth gwasgu yn fach, gwasgu'r testun gwreiddiol yn awtomatig.

- Arbed cost cyfunol:

  Cyfodi gollyngiant ynghyd â gwasgu tryloyw, o gymharu â datrysiad tair rhinfrwd heb gwasgu traddodiadol, gall ddefnydd dryfan caled o destun a data strwythuredig cyffredin cael ei ostwng i chwarter i hanner o'r gwreiddiol.

#### Ehangu Byw ar-lein a Cheisio Mewn Ardderfynol

- Uwchraddio pwll newydd ar-lein (e.e., `2+1` i `8+2`):

  Mae `K+M` y pwll storio presennol wedi'i ledu ar y dryfan; nid oes rhaid torri'r dryfion hynny ac ailgyfrifo'r data i ehangu.

  Ar ôl ehangu'r grwp o raddfa fach, dim ond gosod y peiriannau newydd gyda chymhareb ehangach sy'n arbed mwy o gofod (e.e. `8+2`) fel pwll newydd; ar ôl i'r system wneud gwasgu ar bob nodyn newydd ar-lein, nifer o dryfion yn cyfateb a dim gwrthdroi cyfeiriadau, gellir ei ddechrau'n atomig, heb orsaf ar yr un pryd.

  Mae cefndir pob nodyn yn gwrando arnewid ar newidiadau yn natur y grwp; wrth ychwanegu/dileu nodynnau neu newid cyfeiriadau, newid cysylltiadau'n awtomatig, heb orfod ailgyrraedd gwasanaethau.

- Arwain data newydd yn ôl pwysau:

  Gellir newid pwysoeith sgrifennu pob pwll yn annibynnol. Ar ôl i'r pwll newydd fynd ar-lein, newid pwysoeith uwch, bydd data newydd yn llifo'n awtomatig i'r pwll newydd sy'n arbed mwy o gofod, ac mae'r data hynny'n aros yn y pwll gwreiddiol ar gyfer darllen arferol.

- Gwaddo gollyngiant aradd a chael gwared ardderfynol ar y pwll hynny:

  Wrth orfod gael gwared ar y pwll hynny `2+1` neu gael gwared ar peiriannau hynny, gosod pwysoeith y pwll hynny i 0 i fynd i gyflwr gwaddo.

  Bydd y cefndir yn gwaddo gwasgadu data hynny i'r pwll newydd, gan atgyfnerthu atgyfnerthu atgyfnerthu a gwerthuso cynnwys; ar ôl newid yr arnod, dilea data hynny; pan fo sgrifennu ar yr un pryd, osgoi'n awtomatig, ar ôl glanhau, gellir gael gwared ardderfynol ar y pwll hynny neu ailgael peiriannau hynny.

#### Protocol Cyfuno a Rhwydro Cyson

- Cyd-ddarpar tyst QuePaxa:

  Yn seiliedig ar [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io), gweinyddu aelodau'r grwp, perthynas rhinfrwd a newid prif-fodd, heb ddibynnu ar grwp metadata arwahan.

  Yn gyffredin, taith gweithred gweithred un yn ddigon i gadarnhau cyflwyno; pan fo dirgryniad gweithred neu fethiant nodyn, newid a chrypydud yn awtomatig, osgoi gollwng enaid.

- Rhwydro cyson MementoHash:

  Yn seiliedig ar [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), mapio rhinfrwd yn gyfartal i bob nodyn, heb orfod cadw cylch nodyn gweithred.

  Wrth ychwanegu neu ddileu nodyn, dim ond y rhan fach o ddata sydd ar allan yn cael ei chael i fudo, gan osgoi ehangu yn achosi lludwedd data ar y rhwydweithiau.

#### Cyfeiriad Lleol a Sgrifennu Uniongyrchol ar Dryfion Caled Nudd Linux

Ar gyfer datblygu a gosod ysgafn, darllen a sgrifennu uniongyrchol i gyfeiriad lleol, barod i'w ddefnyddio.

Mae clwstwr cynhyrchu Linux yn gallu cymryd dargyfeirio ar ddisgiau caled noeth yn uniongyrchol, gan osgoi system ffeiliau a leihau costau ychwanegol.

### Haen y gronfa ddata berthnasol

Uwchlaw haen storio gwrthrychau, adeiladwch gronfa ddata berthnasol ddosbarthu sydd yn gwreiddiol yn gydnaws â PostgreSQL, gan gydbwyso ysgafnder un peiriant a gallu ehangu llorweddol.

#### Cydnawsedd â PostgreSQL

- Cydnawsedd gwreiddiol â phrotocolau ac ecosystemau:

  Cydnaws ychydig gyda phrotocol llinell PostgreSQL; gellir defnyddio `psql` a gyriant presennol pob iaith i gysylltu'n ddi-dor heb newid cod busnes.

  Cefnogaeth ar gyfer trafodion cyflawn, optimeiddio ymholiadau, newid tablau ar-lein a gwrthdroi rhesymegol; ar wahân i weithredu fel prif gronfa ddata annibynnol, gellir tanysgrifio i lif gwrthdroi rhesymegol PostgreSQL presennol ar gyfer cefnogi, rhannu darllen dim ond neu drosglwyddo'n llyfn.

- Plwginiau mewnol sy'n barod i'w defnyddio:

  Ailysgrifennom y plwginiau PostgreSQL cyffredin canlynol mewn Rust, ac maent wedi'u hymgorffori'n uniongyrchol yn yr injan heb angen gosod llyfrau dynamig allanol; gweithredwch `CREATE EXTENSION` i'w actifadu:

  - [pgvector](https://github.com/pgvector/pgvector): Storio fectorau a chwiliad tebygrwydd, ar gyfer cof asiantau a chwiliad semantig.
  - [pg_cron](https://github.com/citusdata/pg_cron): Tasgau amserlwyddo mewnol i'r gronfa ddata, gan ddefnyddio ieithyddiaeth Cron safonol i weithredu SQL yn rheolaidd.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Cydweddu testun amwys a chwiliad tebygrwydd yn seiliedig ar drifegau.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Swyddogaethau cyffredin amgryptio a dadgryptio, gan gynnwys hashio, amgryptio a chrynodebau cyfrinair.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Cynhyrchu UUID unigryw byd-eang mewn sawl fformat safonol.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Math llinynnol sy'n anwybyddu prif lythrennau, a ddefnyddir yn aml ar gyfer cyfeiriadau e-bost a enwau defnyddwyr.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Tynnu symbolau acen o nodau aml-iaith, gan hwyluso chwiliad unffurf.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Cyfrifo pellter golygu llinynnau a thebygrwydd ffonetig.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Storio casgliad ysgafn o bâr allwedd-gwerth mewn un golofn.

  Yn ogystal, mae'r injan yn cefnogi chwiliad testun llawn ar gyfer Tsieinëeg ac ieithoedd eraill yn wreiddiol, ac mae'n darparu haen gydnawsedd estyniadau C gwreiddiol, gan ganiatáu llwytho plwginiau PostgreSQL allanol yn ôl angen.

#### Injan allwedd-gwerth wedi'i hadeiladu ar storio gwrthrychau

- Injan ddosbarthu wedi'i anelu at storio gwrthrychau (gweler [SlateDB](https://github.com/slatedb/slatedb)):

  Mae cronfeydd data traddodiadol yn ysgrifennu tablau a mynegai'n uniongyrchol i griw o ffeiliau lleol, ac maent yn cael eu cyfyngu gan allu un peiriant a nifer y clytiau ffeil.

  Gan ystyried syniad [SlateDB](https://github.com/slatedb/slatedb), mae AnyDB yn adeiladu injan LSM ddosbarthu yn uniongyrchol uwchlaw haen storio gwrthrychau: mae ysgrifennu'n mynd yn gyntaf i log cynysgrifennu, ac ar ôl i'r data gael eu sychu i ddisg, maent yn ffurfio ffeiliau data annewidiol trefnus a rhestr fersiynau, a'u gorffennu i gyd i haen storio gwrthrychau.

  O'i gymharu â chronfeydd data dosbarthu traddodiadol â thri chopi (lle mae data'n cael ei storio mewn tri chopi ac mae pob copi'n cyfuno'n ailadroddol), mae gorwedd yn uniongyrchol ar haen storio gwrthrychau yn etifeddu'n naturiol mantais codi dileu a gwasgedd tryloyw, gan arbed mwy na hanner y gofod disg a dileu gwastraff ychwanegol ar ysgrifennu a chyfrifiadu sy'n deillio o gyfuno copïau lluosog.

  Dim ond unwaith y mae angen cyfuno ffeiliau data a glanhau sbwriel yn y cefndir, a gellir eu rhannu hefyd i broses annibynnol `anydb-compactd` a ddefnyddir ar beiriannau rhad i'w cwblhau'n anghyd-urochrheol, heb gymryd CPU na band eang disg ymholiadau ar-lein.

- Integreiddio storio gwrthrychau a'r injan gronfa ddata i ddileu cost galwadau pell:

  Mewn cynigion cyffredin o "gronfa ddata ynghyd â storio gwrthrychau cwmwl", mae pob tro y sychir log i ddisg neu ddychwelir data oer i'r tarddle yn gofyn am alwad HTTPS i wasanaeth S3 allanol; oherwydd dadansoddiad enw parth, cydymffurfio amgryptio, dilysu arwyddion a pharatoi'r gateway, mae galwad unigol fel arfer yn cymryd 10 i 50 milisegund, gyda thail hir yn aml yn cyrraedd 50 i 150 milisegund neu fwy, ac mae ysgrifennu aml iawn yn cynhyrchu biliau galwadau rhyngwyneb sylweddol.

  Mae AnyDB yn integreiddio storio gwrthrychau a'r injan gronfa ddata i mewn i un system, gan osgoi'n llwyr y linc gateway S3 allanol:

  Ar un peiriant neu nod cymysg storio a chyfrifiadu, mae'r injan gronfa ddata yn galw'r haen storio gwrthrychau yn uniongyrchol o fewn yr un broses, heb gost dilyniannu rhwydwaith, gan ddefnyddio darllen/ysgrifennu NVMe lleol yn uniongyrchol, gyda threiglun unigol o 0.1 i 0.5 milisegund.

  Mewn clwstwr aml-nod, hyd yn oed wrth ddarllen ac ysgrifennu ar draws peiriannau, mae'r nodau'n defnyddio cysylltiadau binaraidd QUIC hir a ysgafn i gyfathrebu'n uniongyrchol (ar y rhwydwaith mewnol, defnyddir trosglwyddo uniongyrchol heb amgryptio yn ddiofyn ynghyd â dilysiad CRC32C; ar y rhwydwaith cyhoeddus, mae TLS dwyochrog yn cael ei actifadu pan fo angen), gyda threiglun mewn rhwydwaith lleol fel arfer o 0.5 i 2 milisegund.

  Yn ôl amcangyfrif cyffredinol, o'i gymharu â bensaernïaeth sy'n defnyddio storio gwrthrychau cwmwl allanol, gall AnyDB leihau oedi ar y ddwy brif lwybr o gydamseru a sychu logion trafodion a dychwelyd ymholiadau oer o ddeg i 50 gwaith (o ddegau o filisegundydd i is-filisegund neu 1 i 2 milisegund), ac yn yr un pryd yn dileu'n llwyr y costau galwadau fesul defnydd o storio gwrthrychau allanol.

  Mewn prawf safonol YCSB â 8 craidd, roedd yr oedi canolradd ar gyfer ymholiadau pwynt SQL pen-dra-phen tua 0.13 milisegund, ac oedi canolradd o dan barhad darllen/ysgrifennu cymysg tua 0.86 milisegund; mae'r ymateb cyffredinol yn agos at lefel cronfa ddata lleol.

#### Caching cymysg dau lefel a darllen oer ar angen

- Caching cymysg dau lefel sy'n defnyddio cof a disg lleol (gweler [foyer](https://github.com/foyer-rs/foyer)):

  Er mwyn cael y cost isel a'r capasiti anfeidrol o storio gwrthrychau, ynghyd ag oedi isel cronfa ddata lleol, mae'r injan, gan ystyried [foyer](https://github.com/foyer-rs/foyer), wedi gweithredu caching cymysg dau lefel heb glo ar gyfer pob craidd.

  Defnyddir caching `S3-FIFO` yn y cof fel y lefel gyntaf, a disg ardal NVMe lleol fel y lefel ailaf; drwy hidlydd amlder, dim ond blociau data poeth sy'n cael eu mynychu'n droeon sy'n cael eu sychu i ddisg, gan osgoi ymchwiliadau mawr unigol i dablau oeri'r caching poeth.

  Mae galwadau dychwelyd data ar gyfer yr un bloc data ar yr un pryd hefyd yn cael eu cyfuno a'u dileu'n awtomatig, gan atal chwalu caching a achosir gan golli data poeth.

- Darllen oer ar angen â manylder manwl:

  Pan fydd ymholiad oer yn methu â'r caching, nid oes angen lawrlwytho'r ffeil data gyfan.

  Ar gyfer ymholiadau pwynt, caiff data'i dynnu'n fanwl yn ôl y bloc data rhagosodedig o 16 KB (gellir ei addasu o 4 KB i 64 KB); wrth ddarllen pen ddiwedd ffeil oer am y tro cyntaf, caiff y mynegai a'r hidlydd eu tynnu'n ôl mewn un cais cyfuno o 64 KB.

  Mae scanio amred yn cyfuno blociau cyfagos yn awtomatig mewn darlleniadau dilyniannol o hyd at 1 MB, gan gydbwyso oedi cychwyn oer a thrifwd dilyniannol.

#### Cyfrifiad di-ystod a sicrhau cadwraeth

- Mae'r haen gyfrifo yn di-ystod, yn gallu ehangu neu chynnu ar unrhyw adeg, dim cost o fethiannau:

  Mae'r porth SQL sy'n gyfrifol am gysylltebau a gweithredu ymholiadau yn llwyr di-ystod, heb storio unrhyw ddata cadwraidd yn lleol, gellir ychwanegu neu dynnu nodau ar unrhyw adeg yn ôl y traffig.

  Nid yw nodau cyfrif allwedd-gwerth sy'n cludo darlleniadau ac ysgrifeniadau rhannau hefyd yn dibynnu ar ddysg lleol i storio data awdurdodol: pwfferau ysgrifio mewn cof a chach dau haen yn unig yw haenau cyflymu y gellir eu taflu ar unrhyw adeg; mae nodau'n gwasanaethu rhannau trwy hawliau unigryw â rheintyn yn unig.

  Os bydd unrhyw nod cyfrif yn colli pŵer yn annisgwyl, yn cael ei ladd neu'n cael ei dynnu o fferyll, dim angen achub â llaw na chopro'r ddysg lleol.

  Ar ôl i rent y nod hen fod dros ben (ddiofyn 15 eiliad, gellir ei addasu yn ôl angen) neu ar ôl ad-dal actif a throsglwydd, mae nodau eraill yn y clwstwr yn cymryd drosodd y rhannau yn awtomatig: yn gyntaf, cynyddu'n atomig rhif yr eryd ar haen storio gwrthrychau i sefydlu ffin, gwrthod yn syth unrhyw ysgrifeniadau oedi a allai fod wedi aros o'r nod hen i atal rhaniad ymennydd; yna darllen y rhestr ddiweddaraf o storio gwrthrychau ac ailweithredio logiau heb eu hwblygu i ddisg, gan adfer gwasanaeth yn gyflym iawn.

- Sicrhau cadwraeth (dim colled o drafodion wedi'u cyflwyno):

  Mae pob cyflwyno trafodion yn y cronfa ddata perthynas—boed un rhain neu draws-rhannau—yn cael ei orfodi i fynd trwy'r llwybr cyflwyno grŵp cydamserol: mae logiau ysgrifennu cynnar sawl trafodion cydlynol yn cael eu grwpio, mae'n rhaid aros nes iddynt gael eu hwpuro i haen storio gwrthrychau a derbyn cadarnhad cyn dychwelyd llwyddiant cyflwyno i'r cleient.

  Mewn clwstwr aml-nod, mae logiau'n cael eu hwburo'n gredadwy trwy wahanu llawer peiriant ar y haen isaf; cyn belled â bod y cleient wedi derbyn llwyddiant `COMMIT`, ni chollder data wedi'i gyflwyno byth, hyd yn oed os bydd y nod cyfrif yn colli pŵer yr eiliad nesaf (dim colled data); mae trafodion heb eu cyflwyno yn cael eu dadwneud yn awtomatig ar ôl adferiad gwaeddi.

  Mae'r peiriant allwedd-gwerth isaf hefyd yn cadw modd hwblo grŵp anghydamserol dewisol, ar gyfer senarios cach sy'n gallu dioddef colled data mewn ffenestr fyr iawn ac sy'n chwarae am brif uchafswm; mae trafodion SQL safonol yn sicrhau hwblo cydamserol yn ddifrifol yn ddiofyn.

#### Gweithredu trafodion dosbarthiedig

- Dim amseru canolog a sglodfeydd aml-fersiwn:

  Nid yw AnyDB yn dibynnu ar weinydd amseru canolog annibynnol, gan osgoi ffrwd cul un pwynt canolog a'r amsugno a dychwelyd ychwanegol o gael stampiau amser rhwng nodau.

  Mae pob nod yn defnyddio cloc rhesymegol cymysg (HLC) i gynhyrchu stampiau amser fersiwn cyffredinol sy'n cynyddu'n unigol; mae pob data wedi'i storio mewn ffurf aml-fersiwn yn ôl allwedd a stamp amser; mae gofynion darllen yn darllen y fersiwn sglodfeydd cyfatebol yn uniongyrchol, felly nid yw darllen ac ysgrifennu yn rwystro'i gilydd.

- Pwffer ysgrifio lleol a phwyntiau cadw ysgafn:

  Mae newidiadau yn ystod gweithredu trafodion yn cael eu cachu yn gyntaf ar haen gorlwyth lleol, heb lygru'r storio isaf cyn cyflwyno.

  Mae nythol `SAVEPOINT` a dadwneud rhannol yn dadwneud allweddi a newidiwyd gan y drafodion isod ei hun yn unig; mae'r gost yn gyfrannol i faint o newidiadau yn y drafodion isod, sy'n addas ar gyfer rhesymeg busnes gymhleth a thrin eithriadau.

- Llwybr cyflym heb gydlynu ar gyfer un rhain:

  Nid oes angen i'r rhan fwyaf o drafodion un cronfa neu un rhain ddechrau'r broses cyflwyno dau gam gymhleth.

  Ar yr adeg cyflwyno, os yw pob newid yn gorwedd yn yr un rhain, mae'r peiriant yn gwirio gwrthdrawiadau ysgrifennu a chondiciynau blaenorol yn drefnus o fewn y rhain; mae un cyflwyno grŵp cydamserol yn ysgrifennu i'r log ac yn dod i rhyngweled yn atomig, heb gofnodion cyflwr trafodion ychwanegol, ac heb gost cydlynu rhwng nodau.

- Cyflwyno dau gam ar gyfer rhannau traws-rhannau ar ofyn:

  Pan fydd trafodion yn newid sawl rhain ar yr un pryd, mae'n cael ei uwchraddio'n awtomatig i gyflwyno dau gam sy'n defnyddio'r allwedd brif fel y pwynt cyflwyno atomig unigol:

  Cam cyntaf (paratoi): yn ysgrifennu cloiau bwriad cadwraeth (sy'n cofnodi safle'r allwedd brif a'i amser dod i ben) a chofnodion aros i bob rhain cyfranogol yn gydamserol ac yn eu hwburo'n gydamserol; os bydd unrhyw un rhain yn canfod gwrthdrawiad, mae'n atal yn syth ac yn glirio'r cloiau bwriad.

  Cam ail (cyflwyno atomig yr allwedd brif): yn ysgrifennu cyflwr cyflwynedig a stamp amser cyflwyno i'r rhain lle mae'r allwedd brif, ac yn eu hwburo'n gydamserol. Unwaith y bydd y cam hwn yn llwyddo, mae'r trafodion dosbarthiedig cyfan yn cael ei ddatgan yn effeithiol yn atomig; hyd yn oed os bydd y nod cydgysylltu yn methu ar y pryn honno, bydd gofynion nesaf sy'n darllen clo bwriad gweddilliol yn ymholi cyflwr yr allwedd brif yn awtomatig, gan barhau â'r cyflwyno neu glirio clo a ddaeth i ben.

  Cam trydydd (gweithredu rhannau isaf): yn trosglwyddo cloiau bwriad ar y rhannau cyfranogol eraill i fersiynau data swyddogol a chlirio cofnodion clo yn gydamserol.

- Lefelau ysgaru lawn a chloiau rhes negyddol ar resi:

  Cefnogaeth wreiddiol i safonau PostgreSQL `READ COMMITTED` (ddiofyn, pob frawddeg yn darllen y sglodfeydd diweddaraf a gyflwynwyd), `REPEATABLE READ` (ysgaru sglodfeydd ar lefel trafodion) a `SERIALIZABLE` dosbarthiedig (gwirio casgliad darllen ac eryd rhagolygon wrth gyflwyno i atal sgwario ysgrifennu).

  Cefnogaeth hefyd i gloiau rhes negyddol ar resi `SELECT ... FOR UPDATE` a `FOR SHARE`; mae diweddariadau ar resi poeth â chystadleuaeth uchel yn aros yn y becyn am y clo, gan osgoi ailgeisio diangen mewn modd awyddol.

#### Gonfeydd data anfeidrol a thablau anfeidrol

Yn PostgreSQL gwreiddiol, bob tro y crëir cronfa neu dtabl, mae'n rhaid creu cyfeiriadur newydd, nifer o ffeiliau ffisegol, a chopro cyfeiriadur system, gan gymryd sawl MB o ddisg a chof bythgaredig a chysylltiadau ffeiliau sylweddol; bydd creu degau miloedd ohonynt yn tarfu ar y nod.

Yn AnyDB, dim ond rhagoriau rhif ysgafn yw pob sefydliad, cronfa ddata a thabl yn y gofod allwedd unedig a drefnir; mae pob data llinell, mynegai a chyfeiriadur system yn cael eu storio mewn codiad allwedd-gwerth unedig.

Nid yw creu cronfeydd a thablau yn creu ffeiliau ffisegol, yn neilltuo prosesau annibynnol neu bwysau cof sefydlog: mae creu sefydliad newydd wag neu gonfa wag yn ychwanegu tua 1 KB o fetaddata i'r ddisg yn unig; mae creu dtabl wag yn ychwanegu dim ond sawl cant o fatiau o fetaddata strwythur tabl.

Mae metaddata a chytiau data gweithredol yn cael eu llwytho ar ofyn a'u heidio'n awtomatig pan fyddant yn wag. Hyd yn oed os ydys â miloedd o gannoedd o gonfeydd data a thablau a grëwyd gan asiantau a sydd wedi bod yn cysgu am dymor hir yn y clwstwr, mae defnydd cof bron yn sero pan nad oes gofynion, mae'n ymateb ar unwaith pan fydd gofynion, a'r un mecanwaith rhannu isaf yn ehangu'n llorweddol yn awtomatig pan fydd y busnes yn ffrwydro.

#### Cynlluniau pellgynlluniol

Yn y dyfodol, bydd cynnal a chadw protocolau Valkey, MariaDB ac Oracle yn cael eu harchwilio ar yr un sylfaen.

Nid yw hyn yn syml yn rhoi nifer o gonfeydd data i mewn i'r un broses, ond yn deillio o'r dyluniad datgysylltiedig ar y haen isaf:

- Datgysylltu protocol a gweithredu storio:

  Mae storio gwrthrychau, trafodion dosbarthiedig allwedd-gwerth, mynegai, chwiliad testun llawn a chynllunydd a gweithredydd ymholiadau SQL cyffredinol i gyd wedi'u datgysylltu o brotocol llinell cronfa ddata benodol.

  I ychwanegu protocol cronfa ddata newydd, dim ond gweithredu'r protocol rhwydwaith a'r addasiad arddull ieithyddol perthnasol sydd ei angen, gan ailddefnyddio'n uniongyrchol y craidd storio a gweithredu profiedig.

- Ysgaru aml-tenant a gofod allwedd unedig:

  Mae gwrando rhwydwaith, ysgaru sefydliadol, gwirio hawlfrydiau a mesur defnydd mewn amser real i gyd wedi'u hadranu yn ôl math y peiriant o'r dechrau o'r dyluniad; mae protocolau gwahanol yn storio data dan ragoriau gofod allwedd annibynnol heb ymyrryd â'i gilydd.

  Pan fydd nifer o brotocolau cronfa ddata yn cael eu gweithredu yn y dyfodol, bydd dim ond yr un clwstwr storio a system gynnal a chadw yn cael ei chadw, heb orfod gosod a chadw copi ar wahân ar gyfer pob cronfa ddata.

### Haen weithrediad ffwythiannau di-weinydd

Mae'n integreiddio'r peiriant ffynhonnell agored Cloudflare [workerd](https://github.com/cloudflare/workerd) fel haen weithrediad ffwythiannau di-weinydd, gan ganiatáu gweithredu JavaScript a chod WebAssembly yn uniongyrchol, gan alluogi asiantau a datblygwyr i leoli rhesymeg busnes yn union wrth ymyl y data.

- Cyrchu uniongyrchol i gonfa ddata, storio gwrthrychau a phost mewn proses:

  Mae ffwythiannau'n rhedeg o fewn yr un gysylltedd gwasanaeth â AnyDB, ac drwy gysylltiadau mewnol gellir cyrchu'n uniongyrchol gonfeydd data'r sefydliad (darllen yn unig neu darllen/ysgrifennu), bwcedi storio gwrthrychau a gallu anfon post.

  Nid oes angen i god busnes godi strigiau cysylltu allanol a thestun o allweddi API rhai eraill eto, ac mae oedi ychwanegol trwy fewnbynnu gateway rhwydwaith allanol wedi'i addoli.

  Mae rheoli allweddi amgryptio, gofynion `fetch` safonol a rheoli strategaeth rhwydwaith allan hefyd yn cael eu darparu.

- Cyhoeddi atomig a thriglo digwyddiadau trafodion:

  Mae pecynnau cod yn cael eu cyhoeddi a'u newid yn atomig drwy restr fersiynau; mae gosodiadau tasgau amserlenol cysylltiedig yn cael eu cydlynu'n awtomatig ar drosglwydd.

  Mae mecanwaith triglo digwyddiadau seiliedig ar debyd traffodion cronfa ddata wedi'i fewnosod: tra bod y busnes yn ysgrifennu i'r cronfa ddata, mae digwyddiad triglo yn cael ei gofnodi yn yr un trafodion, gan sicrhau cysondeb caled rhwng cyflwyno data a thriglo ffwythiant; mae methu dosbarthu yn cael ei ailgeisio'n awtomatig â thynnu yn ôl esbonyddol.

- Ysgaru aml-tenant a gwarchodion adnoddau:

  Gweithredu o fewn sglethrau gollwng V8, rheoli nifer yr unedau cydweithredol fesul craidd, a gosod terfynau ar storiad pob uned (ddio 64 MB) a'r terfyn amser gweithrediad sengl (ddio 30 eiliad), i atal sglotiau gwallus rhag gollyng noddau.

### Haen dasgau amserlenig

Haen ddatblygu unedig wedi'i adeiladu ar sail allwedd-gwerth ddarlledol; mae un injyn yn gorchwyr tasgau cyfnodol y ddadansgwrs a chyffro amserlenig ffwythiannau heb gysylltiad ar unwaith, heb orfod gosod system ddatblygu allanol ar wahân.

- Cynhwysol â `pg_cron` a datblygu rhyngwasanaeth:

  Cynhwysol yn naturiol â `pg_cron` 1.6 o fewn y ddadansgwrs; gellir rheoli tasgau cyfnodol a dasgau amserlenig unwaith yn unig gydag SQL safonol, ac mae hanes gweithrediad hefyd ar gael.

  Gall yr un injyn ddatblygu hefyd gychwynnau ffwythiannau heb gysylltiad neu lifoedd digwyddiad yn uniongyrchol yn ôl cynllun — addas ar gyfer clirio data ar gyfnodau, crynodeb adroddiadau amserlenig, a chyffro amserlenig asgwrnau.

- Gwrthdaro gweithredoedd ail darlledol a hunan-adferadwyedd gwallau:

  Caiff cyflwr ddatblygu ei pherswystero mewn porffedau allwedd-gwerth ddarlledol, gan ddefnyddio hebrin cyfnod y porffed a chynnyrch dasg (ddio 30 eiliad) i gyllid gweithredu.

  Mae pob dasg sy'n dod i amser yn cael ei chyllid unwaith yn unig gan y prif nodd dilys ar yr un bryd; os yw nodd gweithredol yn methu hanfoddol, mae nodd arall yn cymryd dros hi'n awtomatig ar ôl i'r cynnyrch ddod i ben — dim tasg ar olwg, dim gweithrediad ail.

- Cyffro wedi'i gyrru gan ddigwyddiadau a rheolaeth cydweithred:

  Mae cylch ddatblygu'n cysgu'n fanwl yn ôl amser y dasg sy'n dod i amser cynharaf, ac yn ymateb ar unwaith pan fo dasg newydd yn cael ei ysgrifennu neu pan fo newid porffed, i osgor polleo gwag amgyrraedd uchel sy'n treulio CPU; mae'n cyfyngu hefyd y nifer uchaf o gydweithredoedd ar un pecan, i atal gwrthgyrfiannu gweddilol rhag gollyng is.

### E-bost, tystysgrifau a dadlennu enwau

Ar gyfer y senarios 'safle cyfan ar y gwe gydag un llinell', gellir cyflwyno'n ddiddymus yr infrastrwythur rhwydwaith a chadarniaeth sy'n cael eu defnyddio ar aelod canol y wefan, yn rhannu'r un system storio a hawliau lluosog boblogaeth:

- Gwasanaeth e-bost: cyflwyno'n ddiddymus gallu cael e-bost mewnodol a anfon allanol, a chefnoga gweithrediad e-bost gyda ffwythiannau heb gysylltiad.
- Ceisio tystysgrifau'n awtomatig: dilysu, storio a gweithredu tystysgrifau TLS enwau'n ganolog, symlu gweithrediadau HTTPS am enwau niferus.
- Darlenu enwau awdurdodol: gwasanaeth dadlenu enwau UDP/TCP awdurdodol yn fewnosodol, gyda dadansgwrs a storio gwrthrychau i orffen gweinyddu safle mewn un lle.

### Haen llywodraethu lluosog boblogaeth

Mecanwaith lluosog boblogaeth unedig sy'n rhedeg trwy bob protocol, gan alluogi nifer mawr o sefydliadau i rannu'r un gwyddor yn ddiogel.

- Gollwng ysgafn:

  Gollwng gofod data a hawliau yn ôl sefydliad a dadansgwrs; nid yw sefydliadau anweithredol yn cymryd mwy na llwyth trysor a storiad o gwbl.

- Terfynau amser a chwota:

  Cefnogir pedwar lefel o derfynau amser — sefydliad, dadansgwrs, rôl a sesiwn — gan gyfyngu'n unedol chwota adnoddau PostgreSQL ac S3.

- Mesur byw:

  Cyfrif yn barhaus gyfrifiad, darllen a storiad defnydd fesul sefydliad, gan wneud nwyddiant a rhannu costau'n syml i'w gysylltu'n uniongyrchol.

### Sut mae'r haenau'n unffurffio

Nid yw haenu yn golygu nifer o wasanaethau byr yn troi ymlaen amlwg. Mae AnyDB yn defnyddio ddau fecanwaith i unffurffio pob gallu'n gyfanran.

- Cysylltu uniongyrchol mewn un broses a newid glir rhwng noddau:

  Ar ddedi sengl pecan, mae pob haen yn cael ei galw'n uniongyrchol o fewn yr un proses, heb gost o drefnu rhwydwaith.

  Ar ôl eu rhannu ar draws sawl pecan, mae'r un set rhyngwynebau'n newid yn awtomatig i alwadau rhwydwaith QUIC rhwng noddau (rhwyd mewnol: heb amgryd yn ddio + CRC32C i leihau cost; rhwyd cyhoeddus: amgryd a dilysiad TLS dwyochrog), gyda logic uchod yn aros yr un fath.

- Trimio ar olwg a rheolaeth rolau yn ôl catalog:

  Mae'r gweinydd yn cefnogi clipio modwlau ar olwg ar amser cyfieithu; ar amser gweithredu, mae'n rhaid dim ond osod y ffeil `.nt` cyfatebol yn y carchar osod i benderfynu rôl y pecan lleol.

  Gall yr un ddelwedd dechrau prif nodd bŵerol neu'w rhannu'n nodd storio pur, nodd gwynlithiad unffurfiol, nodd unfyd cefndrol, neu borthwl protocol heb gyflwr.

## Mantel cyfansoddiad

### Ddwysedd uchel maddolion a chost orfodol is iawn

- Sŵn cwmr is iawn ar un craidd:

  Mae'r gweddil yn seiliedig ar amserolrwydd un llwybr fesul craidd a ddatblygwyd in-house [hio](https://atomgit.com/anydb/hio); storiad presenol ar un craidd is na 64 KB, datblygu heb gloi o fewn y craidd.

  Yn y cyfrifiad 11 fecan gwir gwasgaeth ar draws platfformaidd a 103 safle safonol, cymhariaeth â rhedeg Rust anffurfiol prif, cyfartalog cyflymi ×1.4.

- Mae nifer mawr o gysylltiadau anweithredol bron heb gymryd storiad:

  Ar Linux, mae 20,000 o gysylltiadau TCP anweithredol yn cymryd dim ond 311.2 KiB o storiad tŷ, sy'n cyfateb i 15 beit fesul cysylltiad (gwelwch [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Mae sesiynau anweithredol dros bryd yn cysgu'n awtomatig yn ei ased, gan ddychwelyd storiad ffisegol anweithredol i'r system weithrediadol.

- Maddolion anweithredol yn sero proses presenol:

  Gollwng ysgafn sefydliadau a ddadansgwrsg mewn un gofod allwedd unedig; nid yw maddolion anweithredol yn cael proses ar wahân neu bŵl storiad cyson, ac mae un pecan yn gallu cymryd nifer mawr o faddolion mewn cysgu.

### Gost storio'n gostwng yn fawr

- Codau tynnu ar ben gwasgu'n drawidur:

  Mae codau tynnu'n cyhoeddi 50% i 58%+ o ofod disgi o'i gymharu â thri gop traddodiadol; yna gwasgu'n drawidur `mzstd` a LZ4 ar lefelau, gan leihau'r disgi defnydd gwirioneddol o ddata strwctured a thestun i un iawn i un wythfed o'r tri gop traddodiadol heb gwasgu.

- Gostau storio gwrthrychau allanol yn cael eu hepgor:

  Mae data'n cael ei osod ar ddisgi eich hun, gan hepgor gost cais a gost llif allanol am storio gwrthrychau mewn cwmwl.

### Torri terfyn maddolion unigol, ehangu llorweddol llyfn

- Dechrau yn eithaf ysgafn; dim symud maddolion wrth i drawsnewid:

  Wedi i'r dyluniad traddodiadol â therfyn 10 GB a sgrifennu unwynt, mae gweddil AnyDB yn seiliedig yn naturiol ar storio porffed darlledol.

  Mae maddolion a grëwyd yn anystumol yn ehangu'n awtomatig ar draws porffed a noddau pan fo llif yn cynnyddu'n sydyn, heb orfod stopio neu gludio rhwng injynnau.

- Adaelu unfyd cefndrol a pharch lifol:

  Gellir tynnu unfyd a chlirio data drwm diski i fecan annibynol o gost isel, gan sicrhau oedi parch sefydlog dan gysylltiad uchel.

### Un sail ar gyfer y stack cyfan, gost weithrediadau'n gostwng

- Gwrthod casglu nifer o wasanaethau allanol:

  Un ddelwedd yn dal ddadansgwrs (gan gynnwys chwilio fector a thystun llawn), storio gwrthrychau S3, ac ar olwg: dadlennu enwau, ceisio tystysgrifau'n awtomatig, e-bost, tasgau amserlenig, a rhedeg ffwythiannau heb gysylltiad.

  Nid oes angen gosod allwedd rhwng deg o wasanaethau cwmwl allanol; gan ddefnyddio un sefydliad, gellir cymerchi, terfynu a chael adferadwyedd mewn un clic.

- Diogelwch naturiol a mesur yn ôl defnydd:

  Pedar lefel o reolaeth terfyn amser, cwota adnoddau a mesur defnydd byw yn rhedeg trwy bob protocol — gan atal tasgau gollyng a rhoi'n gallu billio yn seiliedig ar ddefnydd gwirion.

## Gwers deunydd arbrofiant un pecan

Mae'r ddelwedd swyddogol ar gael ar [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), gan gynnig dillibell AMD64 a ARM64 Linux, wedi'i adeiladu ar `distroless` heb bwerau.

Mae'r ddelwedd yn cynnwys gweinydd `anydbd`, cleient `anydb` a chynllun nodd sengl ddio yn fewnosodol; ar ddechrau, caiff storio gwrthrychau, PostgreSQL, porth S3 a rhyngwyneb monito'r weinydd eu gwir.

### Dechrau gydag un gorchymyn

Tynnu'r ddelwedd a dechrau arweiniad nodd sengl gyda thwms parhaus, ac amnewid y cyfrinair ar gyfer eich terfyn amser:

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Y ddeilg sydd ar gael yn lleol yn ddio fel a ganlyn:

- `127.0.0.1:5432`: Borth protocol PostgreSQL; enw defnyddiwr a enw maddolion ddio o'n `anydb`.
- `127.0.0.1:9000`: Borth storio gwrthrychau S3; dilysiad arwydd SigV4 wedi'i gwir yn ddio.
- `127.0.0.1:9187`: Borth gweinyddu a rheoli; gwneud `/livez` chwilio byw, `/healthz` chwilio paratoi, a `/metrics` metrigau monito'n gael eu darparu.

Os ydych am lywio data'n uniongyrchol i gyfeiriad y gweinydd cartref, argymhellir pasio `--user` sy'n cyfateb i'r defnyddiwr cyfredol i osgor hawlfraint ysgrifennu annilys mewn gweidd arwedd heb bwerau (UID `65532` yn ddio):

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Gwiriad cyflymder y nodd

Cadarnhewch fod y nod yn barod a gweler allbwn y metrigau:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Gallwch hefyd redeg y gorchymyn diagnosis ymgorfforol yn y ddelw yn uniongyrchol i ganfod stack protocol PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Cysylltwch â'r gronfa ddata a gwiriwch y parhad

Mae gan y ddelw glicient `anydb` ymgorfforol; hyd yn oed os nad yw `psql` wedi'i osod ar y host gartref, gellir creu tablau a gwneud ymholiadau yn uniongyrchol:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Os yw `psql` neu gyriant PostgreSQL ar gyfer unrhyw iaith wedi'i osod ar y peiriant lleol, cysylltwch yn uniongyrchol yn ôl y dull safonol:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Ailgychwynnwch y cynhwysydd a chadarnhewch fod y data wedi'i gadw'n barhaol yn y storio segmentau gwrthrychau is:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Profwch reoli aml-organiaeth a phorth S3

Defnyddiwch y glicient ymgorfforol i greu organiaeth a gweler y rhestr organiaethau:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Gwiriwch borth y porth S3 ar yr un nod. Bydd mynediad anffurfiadol at y llwybr craidd yn dychwelyd `403 AccessDenied` yn unol â safon S3, sy'n dangos bod y gadwyn dilysu wedi'i actifadu:

```sh
curl -i http://127.0.0.1:9000/
```

Ar ôl cyhoeddi allwedd mynediad i'r organiaeth, gellir pwyntio unrhyw SDK neu offeryn llinell orchymyn sy'n gydnaws â S3 at `http://127.0.0.1:9000` i ddarllen a ysgrifennu gwrthrychau o fewn yr un enghraifft.

### Defnyddiwch Compose i drefnu amgylchedd datblygu lleol

Ar gyfer datblygu tymor hir lleol, argymhellir defnyddio `compose.yaml` i reoli cyfrinair, cyfain data a gwiriadau iechyd:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Cychwynwch ac arhoswch nes bod y gwiriad iechyd yn llwyddo:

```sh
docker compose up -d --wait
docker compose ps
```

Os oes angen gonsol we heb gyfrinair (pgAdmin 4, DbGate ac ati) neu amgylchedd cyfatebol PostgreSQL brodorol mewn trefniant un-clicio, gellir defnyddio'r [storiad tynnu cynhwysyddion](https://github.com/anydb-run/docker) ar wahân yn uniongyrchol (delw domestig: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Tiwtorial tynnu clwstwr

I symud o un peiriant i glwstwr, nid oes angen newid y ddelw na chyflwyno cydrannau cydgysylltu allanol.

Dim ond paratoi cyfeiriadur cyfluniad [NestedText](https://nestedtext.org/) ar gyfer pob gweinydd a'i fowntio i `/etc/anydb` sydd ei angen i godi clwstwr uchel-dibynadwy tri nod, neu ei rannu ymhellach yn bensaernïaeth storio a chyfrifiadu ar wahân.

### Cynllunio porthladdoedd a rhwydwaith

Ar wahân i'r porthladdoedd allanol (`5432`, `9000`, `9187`), bydd cyfathrebu QUIC rhwng nodau yn defnyddio tri phorth UDP cydlynol sy'n dechrau o `peer_listen` (yn ddiofrol `9200` hyd at `9202`).

Cyn y tynnu, rhowch drwy'r set hon o borthladdoedd UDP yn y tanbaid rhwydwaith mewnol y clwstwr.

### Senario 1: Clwstwr uchel-dibynadwy cymesur tri nod

Tybiwch fod y tri gweinydd mewnol yn `10.0.0.1` (nod 1), `10.0.0.2` (nod 2) a `10.0.0.3` (nod 3), sy'n ffurfio cytundeb tystiolaeth tri chopi a phwll gwrthrychau cod gwaredu `2+1`, gan godi'r gallu i ddelio â methiant un nod heb golli data na thori gwasanaeth.

Ar nod 1, creuwch y cyfeiriadur cyfluniad `./conf` a ysgrifennwch y pedair ffeil ganlynol:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Ar nod 2 a nod 3, defnyddiwch yr un cyfeiriadur, ond newidiwch `node_id` a `peer_listen` yn `node.nt` i `2` / `10.0.0.2:9200` a `3` / `10.0.0.3:9200` yn y drefn honno.

Fowntiwch y cyfeiriadur cyfluniad a'r cyfeiriadur data lleol ar y tri gweinydd, a chychwynnwch y cynhwysyddion mewn modd rhwydwaith y host gartref:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Ar ôl i'r tri nod gael eu cychwyn, gwiriwch statws parod y nodau a chymdeithion y cytundeb tystiolaeth:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Ar hyn o bryd, bydd unrhyw ddata a ysgrifennir at borth `5432` neu `9000` unrhyw nod yn cael ei barhau'n awtomatig drwy lwybr rhannu a'r haen wrthrychau rhwng nodau; ar y ochr fusnes, cysylltwch arweinydd gwahanu llwyth safonol haen bedwar ar y blaen i ddarparu mynediad unedig i'r tu allan.

### Senario 2: Rhannu clwstwr storio a chyfrifiadu ar wahân yn ôl rôl

Pan fydd cynnyrch y busnes yn parhau i gynyddu, gellir tynnu'r storio â statws a'r mynediad cyfrifiadu heb statws ar wahân, gan ehangu a chryno pob haen yn annibynnol.

- Porthladd protocol heb statws ar wahân (er enghraifft nod 4 `10.0.0.4`):

  Yn `node.nt`, diffoddwch y storio lleol a'r cytundeb, a gadewch dim ond y rhestr lwybrau sy'n pwyntio at y clwstwr cefndiriol, a gosodwch dim ond `pg.nt` neu `s3.nt` yn y cyfeiriadur cyfluniad.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Nod cywasgu asyntronig ar wahân:

  Ar beiriant cost-isel, cyfluniwch `compact.nt` a rhedeg `anydbd --roles compact` neu'r gweithredydd cefndirol ar wahân `anydb-compactd`.

  Tynnwch cyfuno LSM a chasglu sbwriel oddi ar y nodau ymholi ar-lein.

- Atgyfnerthu TLS dwy-gyfeiriadol rhwng canolfannau data:

  Pan fydd nodau yn cyfathrebu dros y rhwydwaith cyhoeddus, rhaid cyfluni `peer_ca_cert`, `peer_cert` a `peer_key` cyflawn yn y rhannau `tls` o `node.nt` i actifadu dilysu a geryddio QUIC dwy-gyfeiriadol rhwng nodau.

- Ysgrifennu uniongyrchol NVMe noeth ar Linux:

  Gall nodau storio cynhyrchu ddatgan llwybr y dyfais bloc noeth yn `nvme_li` o `obj.nt`.

  Wrth sefydlu ddisg noeth wag am y tro cyntaf, rhaid cymeradwyo hunaniaeth y dyfais yn amlwg drwy `--roles obj --init-raw-cluster <32-didynol hecsadecsimal> --init-raw-device <rhif prif ddyfais:rhif ddyfais eilaidd:nifer o ficiau>` i osgoi ysgrifennu'n anghywir ar y ddisg system.

### Chwilio cyflym am eitemau cyfluniad

Esboniad o feysydd cyffredin `node.nt`:

- `node_id`: Rhif nod unigryw o fewn y clwstwr.
- `worker_core_cnt`: Nifer y craigiau gweithio; bydd y system yn rhwymo cylch digwyddiadau ar wahân i bob craig gweithio, ac yn cadw craigau seilwaith ychwanegol i drin adferiad cefndirol a llifau newid.
- `pin_cpu_li`: Rhestr dewisol o graigau CPU i'w rhwymo (er enghraifft `1,2,3,4`), ar gyfer ymwahaniaethu rhwng craigau mewn amgylchedd cynhyrchu.
- `keyspace_prefix`: Rhagflaen rhesymegol y gofod allweddi a rennir gan bob injan.
- `data_dir`: Llwybr lleol i storio segmentau gwrthrychau a metaddata cyfeiriadur ar ddisg.
- `admin_listen`: Cyfeiriad gwrando ar gyfer gwiriadau iechyd, metrigau monitro a rhyngwynebau rheoli.
- `peer_listen`: Cyfeiriad gwrando ar gyfer y sianel fewnol QUIC rhwng nodau.
- `consensus`: Dynodwr y clwstwr `cluster_id`, cymdeithion y cytundeb `consensus_peer_li`, cyfeiriadau had `seed_li`, rhestr tystiolaeth `witness_li` a nifer cychwynnol y darnau `shard_count`.
- `tls`: Cyfluniad diogelwch drosglwyddo rhwng cleientiaid a nodau, gan gynnwys `mode` (`disabled`, `allow`, `require`), `cert`, `key`, a `peer_ca_cert`, `peer_cert`, `peer_key` ar gyfer dilysu dwy-gyfeiriadol rhwng nodau.
- Ffeiliau rolau dewisol: Gellir ychwanegu neu dynnu `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` a `mail.nt` yn ôl yr angen yn yr un cyfeiriadur.

## Adeiladu o'r cod ffynhonnell

Os oes angen tynnu maint y ffeil binaraidd yn ôl rôl neu gymryd rhan yn datblygu'r craidd, gellir cychwyn a chompilio yn y cyfeiriadur craidd y prif storiad:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Enghraifft o adeiladu ar wahân yn ôl cyfuniad rôl:

```sh
# Adeiladu'r sylfaen storio yn unig (gwrthrychau, allweddi-gwerth, cytundeb a chywasgu)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Adeiladu'r porthladd PostgreSQL a S3 yn unig
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Dilysrwydd gweithle un-repo, rhedeg profion fesul modiwl a chyfarwyddiadau cynllunio all-lein, gweler [Cynllunio a Phrofi Un-repo](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Rhosod perthnasol a darllen pellach

- [Delwedd swyddogol Docker Hub](https://hub.docker.com/r/anydb/anydb)：delwedd rhag-gynlluniedig ar gyfer pensaernïaethau Linux AMD64 ac ARM64.
- [Trefnu Cynhwysyddion ac Amgylchedd Datblygu Un Clic](https://github.com/anydb-run/docker)：trefnu datblygu un nodyn a dau gronfa ddata, amgylchedd cymharu PostgreSQL natiw a consol wêb.
- [Set Profion Cydnawsedd](https://atomgit.com/anydb/compat)：gwirio cydnawsedd pen i ben ar gyfer gyriantion go iawn ac cymwysiadau cod agored.
- [Gweithle Asesu Perfformiad](https://atomgit.com/anydb/bench)：profion meincnod llwyth cymysg o YCSB, TPC-H a storio gwrthrychau.
