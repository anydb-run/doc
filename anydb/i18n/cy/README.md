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

  Wrth wynebu nifer anfeidraidd o fewgronfeydd sy'n cael eu creu unrhyw bryd ac yn ymlwytho am ddyddiau hir, mae'r offer yn parhau, ac mae'r gwaith yn ormod mawr i'w gyflawni.

- Cymhlygder gweithrediadau uchel:

  Wrth i gostau datblygu ostwng yn barhaus, mae "un sentiad i greu gwefan" yn dod yn arfer.

  Sefydlogi amgylchiadau ar gyfer asiantaethau a gosod allweddau yn dod yn gost weithrediadol newydd.

  Cronfau data, storio obyectau, parthoedd, tystysgrifau, e-bost a dasg amserlenedig, ac ati.

  Nifer o wasanaethau, bob un yn gweithredu ar ei ben ei hun, a chost cadw yn uchel.

- Ymestynadwyedd cyfyngedig:

  Mae datrysiadau fel [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) wedi eu hadeiladu ar SQLite a storio obyectau; er eu bod yn ysgafn i ddechrau, dim ond 10 GB yw terfyn gallu cronfa unigol, ac mae sgrifennu'n cael ei gyfyngu i fuddangldy unigol.

  Pryd bydd ap a grëwyd yn anhybodus yn gorlifo â gwythflow a data, bydd yn cyrraedd nenfwd yr architegtrau o ran gallu a thrwythwch yn fuan.

Mae oes newydd angen architeg newydd.

Mae AnyDB wedi'i adeiladu ar gyfer y peth hwn, wedi'i greu o'r dechrau ar Rust, wedi'i gynllunio ar gyfer oes deallredd artiffisial i gefnogi cronfeydd data anfeidraidd gyda sail llawn.

AnyDB = storio obyectau + cronfa ddata + rhyddhad rhedeg swyddogaethau heb gae + dasg amserlenedig + gweinydd e-bost + ceisio tystysgrif yn awtomatig + datrys parthoedd + …

## Mantel cyfansoddiad

### Cefnogaeth i gronfeydd data anfeidraidd a thaulau anfeidraidd

Mae cronfeydd data traddodiadol, wrth greu pob cronfa neu dtabl, yn sefydlu cyfeiriadur newydd a nifer o ffeiliau ffisigol ar y system ffeil, yn duplo catalog y system, ac yn defnyddio sawl MB o ofod ar y disg ynghyd â chryn dipyn o atgof a llawlytiau ffeil; pan gaiff deg mil o gofod eu creu, mae'r nod yn ffeithio.

Yn AnyDB, mae pob sefydliad, cronfa ddata a thabl yn rhagosodiad rhifolol ymladd yn y gofod allweddau unffurf, heb ffeiliau ffisigol yn cael eu creu, ac heb brosesau annibynnol neu bŵl atgof sefydlog yn cael eu rhannu.

Wrth greu sefydliad newydd wag neu gronfa ddata wag, mae dim ond tua 1 KB o fewnffurfweddiadau yn cael eu ychwanegu ar y disg; wrth greu tabl newydd wag, mae dim ond pwyth o febynnau o fewnffurfweddiadau yn cael eu ychwanegu.

Mae data a meta-ddata'n cael eu llwytho ar alw, ac yn cael eu tynnu'n awtomatig pan fyddant yn wag: hyd yn oed os yw canrifoedd o gannoedd o agentau wedi creu cronfeydd data a thablau sy'n ymlwytho am ddyddiau hir, os nad oes cais, mae'r cyfran o atgof bron yn sero, a phan fydd cais, mae atgof yn digwydd ar unwaith.

### Un sail ar gyfer y stack cyfan, gost weithrediadau'n gostwng

Mae un ddelwedd gychwynnol yn dal y gallu cyflawn sydd ei hangen ar gynffyrdd wefan lawn, yn gallu cael ei chychwynnu ar alw:

- Cronfa ddata berthynol ddosbarthol (cydjydnaws â PostgreSQL, gyda chanfod fector a chwilio testun llawn ar ei mewn)
- Storfa gwrthrychau cydjydnaws â S3
- Amgylchedd rhedeg swyddogaethau dim gweithrediad
- Dasgyniadau amserlenol dosbarthol
- Gweinydd post
- Cais awtomeiddiedig tystysgrifau
- Datrysiad enw parth awdurdodol

Nid oes angen gosod allwedd rhwng deg o wasanaethau cwmwl allanol; gan ddefnyddio un sefydliad, gellir cymerchi, terfynu a chael adferadwyedd mewn un clic.

Trwy gyfuno amgylchedd rhedeg swyddogaethau dim gweithrediad, einjin cronfa ddata a storfa gwrthrychau mewn un proses yr un, gellir hefyd gael gwared ar gost cyfathrebu rhwng gwasanaethau yn uniongyrchol, gan ddod o'n cyffred:

- Gwared ar gostau rhwydwaith a maworffwynt llawer o ysgybels:

  Yn y fframework cwm traddodiadol, mae swyddogaeth yn chwilio cronfa ddata yn mynd trwy'r rhwydwaith, dwysgawsoediad TLS a phrocsïwr pŵl cysylltiadau (yn ystod un cyfandir fel arfer 1 i 5 milieiliad, rhwng ardaloedd neu trwy baworffwynt HTTP yn aml hyd at 10 i 30 milieiliad); mae swyddogaeth neu gronfa ddata yn darllen a ysgrifennu storfa gwrthrychau cwm hefyd yn rhaid mynd drwy HTTPS, ddyddiwr cydnabod a gwrthdroi paworffwynt (un gweithred 10 i 50 milieiliad, gwell cynnil aml hyd at 50 i 150 milieiliad).

  Os yw un cais busnes yn cynnwys ychydig o gweithrediadau chwilio cronfa ddata a un neu ddwy weithred darllen/ysgrifennu ffeil, bydd y rhwydwaith rhwng gwasanaethau ar ei ben ei hun yn defnyddio degau i gannoedd o filieiliadau.

- Cysylltiad uniongyrchol mewn proses, cyflymiad sylweddol o dechen i dechen:

  Mae AnyDB yn cyfuno amgylchedd rhedeg swyddogaethau `workerd` mewnforol, einjin cronfa ddata a storfa gwrthrychau mewn un proses a'u rhannu gyda'r un cylch digwyddiadau `hio`, gan roi swyddogaethau i gael mynediad at grynion y nod lleol, storfa gwrthrychau a thriglwyr digwyddiadau drwy sianel mewn proses, sero HTTP, sero dwysgawsoediad amodol, sero gwrthdroi paworffwynt allanol.

  Mae un weithred chwilio cronfa ddata a darllen/ysgrifennu gwrthrychau yn y nod lleol wedi'i ostwng i lefel 0.1 i 0.5 milieiliad (cross-nod mewn cluster trwy rhwydwaith mewnol QUIC uniongyrchol hefyd dim ond 0.5 i 2 milieiliad).

  Yn gyfrano â fframework llawer o wasanaethau traddodiadol, gellir gostwng oedi cyfathrebu storfa a chwilio cronfa ddata yn unweithiau yn 10 i 50 gwaith; ar gyfer rhyngwyneb a dasgyniad gweithredolol a agentau arferol sy'n cynnwys chwilio cronfa ddata'n dilynol, darllen a ysgrifennu ffeiliau a triglu adnabod mewn un cais, mae cyflymder ymateb o dechen i dechen yn aml yn well 5 i 20 gwaith, ac mae gwell cynnil oedi o dan gyfoeth uchel hefyd yn cael ei leihau'n sylweddol.

### Gost storio'n gostwng yn fawr

- Storfa gwrthrychau: cod cywiro a chywasgu haenog awtomedig

  Yn gyfrano â thri gopï traddodiadol sy'n defnyddio 3 gwaith o ofod disg, mae cod cywiro yn defnyddio dim ond 1.5 gwaith (clwstiroedd bach `2+1`, `4+2`) neu hyd yn oed 1.25 gwaith (clwstiroedd mawr `8+2`, `16+4`), gan arbed 50% i 58% neu fwy o ofod drwy ffordd rhwyst amdanyn un.

  Gyda chywasgu haenog awtomedig `mzstd` a LZ4 a wneir mewn Rust pur, ar gyfer gwrthrychau log, JSON a thextun mae modd arbed 50% i 75% arall fel arfer (caiff sain, ffilm a lluniau cywasgedig eu heidio'n awtomatig, heb wastraff pŵer cyfrifo).

- Cronfa ddata berthynol: gostwng costau'n sylweddol o gopïau PostgreSQL traddodiadol

  Mae PostgreSQL cyfaddasnydd uchel traddodiadol yn defnyddio trefoliad tri gopï â phrif nod un a ddwy dilyn, gan storio data tabwlau, arholiad a logiau mewn tair copï.

  Ar yr un pryd, mae PostgreSQL yn rhagosod dim ond meysydd mawr sy'n uwch na 2 KB i gywasgu gwerth unig (TOAST, gan ddefnyddio `pglz` neu `lz4`), ac mae nifer o rannau bach, testun byr a phagau arholiad mewn tablwau busnes arferol yn bennach heb eu cywasgu.

  Mae AnyDB yn cywasgu tablwau a arholiad yn ôl blociau data ar y cyfan yn haenog (LZ4 ar yr haen bot, `mzstd` gyda chymhareb cywasgu uwch a chynulliad cyffredin ar yr haen oer), yna wedi'i osod yn ôl cod cywiro (1.5 gwaith neu 1.25 gwaith) i'r disg, ac mae'r cefndir dim ond yn unedig unwaith.

  Ar gyfansymbylogrwydd cywasgu a manteision cod cywiro: hyd yn oed os yw busnes yn canolbwyntio ar ddestun mawr (postgreSQL wedi triglu TOAST), mae cyfanswm defnydd disg fel arfer dim ond yr un peth o drionid i un peth o'r tri gopï traddodiadol; os yw canolbwyntio ar rannau bach arferol a nifer o arholiadau, gellir gostwng defnydd disg hyd at un peth o bum i un peth o deg.

### Torri terfyn maddolion unigol, ehangu llorweddol llyfn

- Dechrau yn eithaf ysgafn; dim symud maddolion wrth i drawsnewid:

  Mae haen is AnyDB'n waith yn naturiol yn seiliedig ar storfa ddosbarthol sleid.

  Mae maddolion a grëwyd yn anystumol yn ehangu'n awtomatig ar draws porffed a noddau pan fo llif yn cynnyddu'n sydyn, heb orfod stopio neu gludio rhwng injynnau.

- Haen gyfrifo heb stat:

  Mae'r data parhau cyfan wedi'i osod yn y haen storfa gwrthrychau, ac mae'r nod cyfrifol lleol dim ond yn cadw cefn gyflymu a gellir ei gael gwared unrhyw bryd.

  Gellir ychwanegu neu dynnu nodynnau cyfrifo unrhyw bryd yn ôl llif; hyd yn oed os yna gwrthdarvoud annisgawn, nid oes angen achub y disg leol — ar ôl i'r mhir gyrraedd ei ddiwedd (rhagosodiad 15 eiliad, gellir ei gosod yn ôl angynbod), bydd nodynnau eraill yn cymryd dilyniad yn awtomatig, gyda dim colled o drwsnewidiadau a gymeradwy.

- Cefnogaeth ehangu byw:

  Mae nodyn storfa a phŵl storfa'n cefnogi ehangu ar-lein heb stopio trwy'r cyfan; nid oes angen stopio gwasanaeth i symud data neu ailadeiladu hyn data.

  Er enghraifft, ar y cychwyn defnyddiwyd 3 beirni i greu pŵl storfa `2+1`; wrth i data gynyddu a beirnni newydd gael eu hychwanegu, gellir cysylltu pŵl newydd uniongyrchol yn ôl cymhareb `8+2` sy'n arbed mwy o ofod, ac drwy godi pwysau'r pŵl newydd, bydd y data newydd yn llifo'n awtomatig at y pŵl newydd.

  Pan fo angen dynnu beirnni hen o'r rhwydwaith, gostwng pwysau'r pŵl hen i 0; bydd y cefndir yn symud data hen i'r pŵl newydd gyda chyfyngiad cyflymder yn awtomatig ac yn rhoi arall i ddarllen a ysgrifennu ar-lein; ar ôl symud y holl data, gellir tynnu'r pŵl hen yn ddiogel.

- Adaelu unfyd cefndrol a pharch lifol:

  Gellir ddatgysylltu unedeg data a chasglu sbwriel sy'n drwm ar y disg i beirnni annibynnol o gost isel i redeg yn anghydgartrefol, heb ddefnyddio pŵer cyfrifo neu fand disg y cwestiynau ar-lein, gan sicrhau oedi sefydlog o dan gyfoeth uchel.

### Amgylchedd rhedeg is a dyfynnu cysylltiadau wedi'u datblygu mewn cartref

- Amgylchedd rhedeg anghydgartrefol a llyfrgell rhwydwaith wedi'u datblygu mewn cartref:

  Mae'r haen flaenorol wedi'i adeiladu ar [hio](https://atomgit.com/anydb/hio) a ddatblygwyd mewn cartref, gan gynnwys sgêidio anghydgartrefol, I/O ffeil a stack rhwydwaith TCP, UDP, TLS, HTTP a QUIC yn llawn, gyda `io_uring` yn cael ei alluogi ar Linux fel rhagosodiad a chydlynu'n awtomatig â `epoll`.

  Mae'n ddefnyddio fframework morthal un craidd; mae morthal gweithredolol yn cael eu cysylltu un-i-un â chraffiau CPU, mae pob craidd yn unigol cylch digwyddiadau a phŵl atgof annibynnol, gan gael gwared ar wrthdaro clo rhwng craffiau a newid cyd-destun ar lwybrau gwresog.

  Yn y cyfrifiad 11 fecan gwir gwasgaeth ar draws platfformaidd a 103 safle safonol, cymhariaeth â rhedeg Rust anffurfiol prif, cyfartalog cyflymi ×1.4.

- Mae nifer mawr o gysylltiadau anweithredol bron heb gymryd storiad:

  Mesured ar Linux, mae 20,000 cysylltiad TCP gwag yn defnyddio dim ond 311.2 KiB o atgof rhes, sef 15 beyn yr un cysylltiad.

  Pan fo cysylltiad yn mynd yn wag, bydd y system yn rhyddhau ei chefn darllen/ysgrifennu a chyd-destun gweithredu, gan adael dim ond marc bach ar y porth gwrando, heb redeg atgof yn wag.

  Ar gyfer cysylltiadau heb symud am amser hir, caiff cyflwr sesiwn eu cynull a'u pacsio'n pellach; bydd atgof ffisigol a rhyddhawyd yn cael ei ddrefnu'n rheolaidd a'i ddychwelyd i'r system.

  Yn unwaith mae clynnwr yn anfon cais newydd, bydd y system yn deffro ar unwaith ac yn adfer y cyd-destun, heb unrhyw effaith ar y busnes.

## Profiad cyflym

Defnyddio Docker un gorchymyn i gychwyn un nod gyda chyfaint parhau (amnewid y cerdyn â'ch air):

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

Gweler [Amgylchedd datblygu](./deploy/dev.md) am ragor o ddatblygu lleol, gwirio iechyd a chydnabod Compose; gweler [Cluster ar-lein](./deploy/cluster.md) am osod metel porffor cynhyrchiad a cluster cyfaddasnydd uchel.

`ANYDB_POSTGRESQL_PASSWORD` yw'n cael ei ddefnyddio i osod cyfrinair PostgreSQL rhagosodedig yn unig; os oes angen sefydlu allweddi mynediad storio gwrthrychau S3 ar yr un pryd, gweler [Sefydlu a Rheoli Credydau](./deploy/init.md).

## Llywio Dogfennau

- [Trosolwg o'r Bensaernïaeth](./arch/overview.md): lleoliad haenau'r stack cyfan, llywodraethu aml-deisgwr a mechanweithiau integreiddio haenau mewn proses sengl.
- [Haen Storio Gwrthrychau](./arch/storage.md): cydnawsedd â phrotocol S3, codau gwallu, cywasgu haenog, ehangu ar y pelyndra, llywio cytundeb ac ysgrifennu uniongyrchol i ddisgiau noeth.
- [Haen Banc Data Cysylltiadol](./arch/db.md): cydnawsedd â PostgreSQL, injan allwedd-gwerth ar gyfer storio gwrthrychau deunyddiol, storio cais dwy lefel, cyfrifiad di-ystadlewod a throsglaniadau gwasgaredig.
- [Amserlen Ffwythiannau a Gwasanaethau Estynedig](./arch/runtime.md): amserlen ffwythiannau `workerd` fewnosodedig, tasgau amseriedig gwasgaredig, e-bost, tystysgrifau a dadansoddiad enwau parth.
- [Amgylchedd Datblygu](./deploy/dev.md): cychwyn cyflym un nod o fewn Docker, gwirio parhad data, rheoli aml-sefydliad a chychwyn cyfunol Compose.
- [Cymwrs ar-lein](./deploy/cluster.md)：Pecynnau gweithredol Linux a gosod systemd, cymwrs gweithgaredd uchel tri nòd a chymwrs gadaedu a chyfrif wedi'u gwahanu.
- [Dechnudo a rheoli tystysgrifau](./deploy/init.md)：Cyfrinair un-peiriant, dechnudo holl ginheiriaid (allweddau PostgreSQL ac S3) ac adferu rheolwr gwreiddiol.
- [Rhannu swyddogaethau'r wyneb rheoli a thegau](./deploy/control.md)：Rhannu swyddogaethau rhwng cronfodeg a rhyngwyneb HTTP, a model unedig tegau.
- [Achosio PostgreSQL a hawlfraintiau](./pg/provision.md)：Rheoli aml-sefydliad aml-grynllan, awdurdodîau rol a meithian mewn adeiledd.
- [Achosio a gosod cadw gwrthrychau](./storage/provision.md)：Pwllgawddoedd, allweddau mynediad, cysylltu clymhepwyr a ehangu ar-lein.
- [Achosio a gosod amgylchedd gweithredu swyddogaethau](./fn/provision.md)：Cyhoeddi swyddogaethau, galwadau triggerydd a rhwymo mewn proses.
- [Cyfeiriad ffeiliau gosodi](./deploy/config.md)：Disgrifiad llawn o `node.nt`, ffeiliau `.nt` rolau dewisol a newidynnau amgylcheddol.
- [Datrys enwau parth](./dns/provision.md)：Ardaloedd awdurdodol a chofnodion, cofnodion cymhlyg e-bost dynameg.
- [Lletygynt tystysgrifau](./cert/provision.md)：Ymadalediad a datgyfreiddio ACME, llwytho cynhes a gwasg at nifer o gartrefi.
- [Gwasanaethau e-bost](./mail/provision.md)：Achosio parth e-bost, DKIM, lwyth a chyrru, a chyfrifau anfon.

## Adeiladu o'r cod ffynhonnell

Os oes angen lleihau maint y gweithredyn yn ôl rôl neu gyfrannu at ddatblygu'r craidd, gallwch grynno'r porthffinos agored `anydb` i'w adeiladu (gosod y gadwyn offer Rust a [Bun](https://bun.sh) yn gyntaf)：

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Tynnu workerd annibynnol yn fersiwn wedi'i chwyddo (sydd ei angen datrys dibyndebau ardal waith cymhlyg)
./sync.js

# Adeiladu gweinydd (anydbd) a thewyn llinell gorchymyn (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Mae'r adeiladu rhagosodedig yn cynnwys PostgreSQL, S3, cadw gwrthrychau, allwedd-gwerth dosbaredig, cydweddu, tasgau sefydlog, datrys enwau parth a gweithgareddau e-bost; dim angen i Bazel gael ei osod. Os oes angen i amgylchedd gweithredu swyddogaethau heb weinydd (`workerd`) gael ei gyfieithu hefyd, gosodwch Bazel ac yna cwilydd `worker_workerd`.

Enghraifft o adeiladu ar wahân yn ôl cyfuniad rôl:

```sh
# Adeiladu'r sylfaen storio yn unig (gwrthrychau, allweddi-gwerth, cytundeb a chywasgu)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Adeiladu'r porthladd PostgreSQL a S3 yn unig
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Os ydych chi am gyfrannu at ddatblygu a rhedeg y set prawf, gweithredu `./init.sh` i osod scriptiau datblygu cyffredin yna gweithredu `./test.sh`; cyn adeiladu, gallwch hefyd ddefnyddio `./sync.js --dry-run` i gywiro cyfeiriad yr ardal waith. Mwy o wybodaeth am wirio ardal waith, prawfio yn ôl modiwl a adeiladu all-lein, gwelwch [Adeiladu a phrawfio porthffinos unigol](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Rhosod perthnasol a darllen pellach

- [Delwedd swyddogol Docker Hub](https://hub.docker.com/r/anydb/anydb)：delwedd rhag-gynlluniedig ar gyfer pensaernïaethau Linux AMD64 ac ARM64.
- [Trefnu Cynhwysyddion ac Amgylchedd Datblygu Un Clic](https://github.com/anydb-run/docker)：trefnu datblygu un nodyn a dau gronfa ddata, amgylchedd cymharu PostgreSQL natiw a consol wêb.
- [Set Profion Cydnawsedd](https://atomgit.com/anydb/compat)：gwirio cydnawsedd pen i ben ar gyfer gyriantion go iawn ac cymwysiadau cod agored.
- [Gweithle Asesu Perfformiad](https://atomgit.com/anydb/bench)：profion meincnod llwyth cymysg o YCSB, TPC-H a storio gwrthrychau.
