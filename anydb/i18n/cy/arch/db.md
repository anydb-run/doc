# Haen y Gronfa Ddata Gysylltiadol

Uwchlaw'r haen storio gwrthrychau, adeiladwyd gronfa ddata gysylltiadol ddiduedd sy'n gwneud PostgreSQL yn wreiddiol, gan gydbwyso ysgafnder un peiriant â gallu ehangu llorweddol.

## Cydnaws â PostgreSQL

- Cydnawsrwydd protocol gwreiddiol a eco-system:

  Cydnaws yn uniongyrchol â phrotocol llinell PostgreSQL; gellir cysylltu'n ddi-draen â `psql` a gyriant presennol pob iaith heb newid cod busnes.

  Cefnoga thrafodion cyflawn, optimeiddio ymholiadau, newid tablau ar-lein a chopi rhesymegol; ar wahân i weithredu fel prif-faen annibynnol, gellir hefyd danysgrifio i lif copi rhesymegol PostgreSQL presennol ar gyfer cefndiriadu, rhannu darllen dim ond neu dargludo llyfn.

- Plwginiau mewnol sy'n barod i'w defnyddio:

  Rydym wedi ail-ysgrifennu'r plwginiau PostgreSQL cyffredin canlynol yn Rust, wedi'u hymgorffori'n uniongyrchol yn yr injan, heb orfod gosod llyfrau dynamig allanol; dim ond rhedeg `CREATE EXTENSION` sydd ei angen i'w galluogi:

  - [pgvector](https://github.com/pgvector/pgvector): Storio fectorau a chwiliad tebygrwydd, ar gyfer cof agentaidd a chwiliad semantig.
  - [pg_cron](https://github.com/citusdata/pg_cron): Tasgau amserlen mewnol i'r gronfa ddata, gan ddefnyddio ieithyddiaeth Cron safonol i weithredu SQL yn rheolaidd.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Cydweddu testun amwys a chwiliad tebygrwydd ar sail trigramau.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Swyddogaethau amgyfrinedig cyffredin fel hashio, amgryptio a chrynoadau cyfrinair.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Cynhyrchu UUID unigryw byd-eang mewn nifer o fformatiau safonol.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Math llinyn sy'n anwybyddu prif-lythrennau, yn aml ar gyfer cyfeiriadau e-bost a enwau defnyddwyr.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Tynnu symbolau acen o nodau aml-iaithog i hwyluso chwiliad unedig.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Cyfrifo pellter golygu llinyn a thebygrwydd ffonetig.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Storio casgliadau ysgafn o bâr allwedd-gwerth mewn un golofn.

  Yn ogystal, mae'r injan yn cefnogi chwiliad testun llawn Tsieineaidd ac aml-iaithog yn wreiddiol, gan ddarparu hefyd haen gydnawsedd estyniad C gwreiddiol i lwytho plwginiau PostgreSQL allanol ar gyfaint.

## Injan Allwedd-Gwerth wedi'i Adeiladu ar Storio Gwrthrychau

- Injan ddiduedd ar gyfer storio gwrthrychau (cyfeirwch at [SlateDB](https://github.com/slatedb/slatedb)):

  Mae cronfeydd data traddodiadol yn ysgrifennu tablau a mynegai yn uniongyrchol i gasgliad o ffeiliau lleol, wedi'u cyfyngu gan allu un peiriant a nifer o glynau ffeil.

  Mae AnyDB, gan ystyried syniad [SlateDB](https://github.com/slatedb/slatedb), yn adeiladu injan LSM ddiduedd yn uniongyrchol ar y haen storio gwrthrychau: mae ysgrifennu'n mynd yn gyntaf i'r log ysgrifennu yn ymlaen llaw, ac ar ôl i'r data gael ei brysio i ddisg, mae'n ffurfio ffeiliau data trefnus annewidiol a rhestr fersiynau, cyfan yn cael eu cadw yn y haen storio gwrthrychau.

  O'i gymharu â chronfeydd data diduedd traddodiadol â thri chopi (lle cair data ei gadw mewn tri chopi a chyfuno copïau'n ailadroddus), mae gosod yn uniongyrchol ar y haen storio gwrthrychau yn etifeddu'n naturiol manteisiau cod dileu a chwasgu tryloyw, gan arbed mwy na hanner o ofod disg, ac yn dileu gwastraff ysgrifennu a chyfrifiadu ychwanegol a draddoeddir gan gyfuno copïau lluosog.

  Dim ond unwaith y mae angen cyfuno ffeiliau data a glanhau sbwriel yn y cefndir; gellir hefyd eu rhannu i broses annibynnol `anydb-compactd` a osodir ar beiriant rhad i'w gwblhau'n anghyd-urochrhannol, heb gymryd CPU na band-lled disg yr ymholiadau ar-lein.

- Integreiddio storio gwrthrychau a'r injan gronfa ddata, gan ddileu cost galwadau pellter:

  Mewn cynlluniau cyffredin o "gronfa ddata ynghyd â storio gwrthrychau cwmwl", mae pob gweithred o log i ddisg neu dychwelyd data oer yn galw wasanaeth S3 allanol drwy HTTPS, gan fynd trwy ddatganiad enw parth, llawesgryptio, dilysu llofnod a chyfarchu'r porthwr; mae galwad unigol fel arfer yn cymryd 10 i 50 milisec ond, gyda thail hir yn aml yn cyrraedd 50 i 150 milisec ond neu fwy, ac mae ysgrifennu amlder uchel hefyd yn cynhyrchu biliau galwadau rhyngwyneb sylweddol.

  Mae AnyDB wedi integreiddio storio gwrthrychau a'r injan gronfa ddata i un system, gan osgoi'n llwyr y linc porthwr S3 allanol:

  Ar un peiriant neu nodyn cymysg storio/cyfrifiadu, mae'r injan gronfa ddata yn galw'r haen storio gwrthrychau yn uniongyrchol o fewn yr un broses, heb gost dilyniannu rhwydwaith, gan ddefnyddio darllen/ysgrifennu NVMe lleol yn uniongyrchol, gyda phob taith yn cymryd 0.1 i 0.5 milisec ond.

  Mewn clwstwr aml-nod, hyd yn oed wrth darllen ac ysgrifennu ar draws peiriannau, mae nodau'n defnyddio cysylltiadau binary QUIC ysgafn i gyfathrebu'n uniongyrchol (ar y rhwydwaith mewnol, trosglwyddo uniongyrchol heb ei amgryptio yn ddiofyn gyda gwirio CRC32C; ar y rhwydwaith cyhoeddus, galluogi amgryptio a dilysiant TLS dwyochrog ar gyfaint), gyda phob taith ar y rhwydwaith lleol fel arfer yn cymryd tua 0.5 i 2 milisec ond.

  Yn ôl amcangyfrif cyffredinol, o'i gymharu â phensaernïaeth sy'n cysylltu â storio gwrthrychau cwmwl allanol, mae AnyDB yn gallu lleihau oedi ar y ddwy lwybr craidd o gydamseru log traffod i ddisg a dychwelyd oer ar gyfer ymholiadau o 10 i 50 gwaith (o ddegau o filisec ond i is-filisec ond neu 1 i 2 milisec ond), gan ddileu'n llwyr costau galwadau fesul defnydd storio gwrthrychau allanol.

  Mewn prawf safonol YCSB 8 craidd, roedd yr oedi canolradd ar gyfer chwiliad pwynt SQL pen i ben tua 0.13 milisec ond, ac oedi canolradd ar gyfer llwyth cymysg darllen/ysgrifennu tua 0.86 milisec ond, gyda ymateb cyffredinol yn agos at lefel cronfa ddata lleol.

## Caching Cymysg Dau Lefel a Darllen Oer ar Gyfaint

- Caching cymysg dau lefel â cof a disg lleol (cyfeirwch at [foyer](https://github.com/foyer-rs/foyer)):

  I gyfuno cost isel a gallu anfeidrol storio gwrthrychau ag oedi isel cronfa ddata lleol, mae'r injan, gan ystyried [foyer](https://github.com/foyer-rs/foyer), wedi gweithredu caching cymysg dau lefel heb glo ar gyfer pob craidd.

  Mae'r lefel gyntaf yn defnyddio caching `S3-FIFO` yn y cof, tra bod y lefel ail yn defnyddio caching disg ardal NVMe lleol; mae hidlydd amlder yn sicrhau mai dim ond blociau data poeth a mynychir droeon sy'n cael eu hysgrifennu i'r ddisg, gan atal sganiadau tabl mawr digyffyrddiad rhag gwagio'r caching poeth.

  Mae cae ceisiadau dychwelyd data ar gyfer yr un bloc data yn cael eu cyfuno a'u dileu'n awtomatig, gan atal chwalu caching a achosir gan golli data poeth.

- Darllen oer ar gyfaint â manylder manwl:

  Pan fydd ymholiad oer yn methu â'r caching, nid oes angen lawrlwytho'r ffeil data gyfan.

  Ar gyfer chwiliad pwynt, mae data'n cael ei dynnu'n fanwl yn ôl blociau data 16 KB diofyn (gellir eu haddasu o 4 KB i 64 KB); wrth ddarllen pen ddiwedd ffeil oer am y tro cyntaf, mae'r mynegai a'r hidlydd yn cael eu tynnu'n gyfunol mewn blociau 64 KB.

  Ar gyfer sganiad ystod, mae blociau cyfagos yn cael eu cyfuno'n awtomatig i ddarllen parhaus hyd at 1 MB, gan gydbwyso oedi dechrau oer a trywydd dilynol.

## Cyfrifiadu Heb Ddedwydd a Sicrwydd Parhau

- Mae'r haen gyfrifiadu'n hewydol, yn gallu ehangu neu gostwng unrhyw bryd, dim pwysau fethiant:

  Mae'r porth SQL sy'n gyfrifol am gysylltiadau a gweithredu hoesi'n hewydol yn llwyr, nid yw'n cadw unrhyw ddata parhaus yn leol, ac mae modd ychwanegu neu ddileu noddau ar unrhyw adeg yn ôl y llif.

  Nid yw'r noddau cyfrifiadu allwedd-gwerth sy'n cario darllen a chofnodi sgwariau'n dibynnu ar ddisgiau lleol i gadw data awdurdodol hefyd: mae byfferau ysgrifennu mewncof a chais dwy lefel ond yn haenau cyflymu y gellir eu disgyrchu unrhyw bryd, mae noddau'n gwasanaethu sgwariau drwy hawliau esblyg gyda rhentynau yn unig.

  Pe baent nodyn cyfrifiadu'n colli pŵer yn annisgwyliedig, cael ei ladd, neu roi allan, nid oes angen achub llaw na chopïo disgiau lleol.

  Ar ôl i rentyn y nodyn gwrthrych ddedynnu (15 eiliad ar y rhagosodiad, cynhwysol ar olwg) neu ddilyniad troid o ddal, mae noddau eraill yn y grwp yn cymryd dros y sgwariau'n awtomatig: yn gyntaf, cynyddu rhif y oes ar y haen storio object mewn ffordd atomig i godi rhwymyn, gwrthod unrhyw ysgrifeniadau oedol sy'n debygol o fod wedi aros gan y nodyn gwrthrych, atal gollwng brain; yna darllen yr amgansoddiad diweddaraf o'r storio object a ail-weithredu logi heb eu gwepu i'r disg, gan adfer gwasanaeth yn gyflym.

- Sicrwydd parhau (dim colled trefnyddion wedi'u cymeradwyo):

  Mae bob cymeradwyaeth trefnydd yn y ddata-baith perthnasol—un sgwar neu ar draws sgwariau—yn gorfod dilyn llwybr cymeradwyaeth grŵp gychwynnol: mae logi cyn-ysgrifennu nifer o drefnyddion gychwynnol wedi'u cyfuno mewn bathyn, rhaid aros am ysgrifennu parhaus i'r haen storio object a derbyn cadarnhad cyn dychwelyd llwyddiant cymeradwyaeth i'r clympwr.

  Yn grwpiau aml-nod, mae logi'n mynd drwy adnabod disgiau mewn llawer o fecanydd; cyn bod gan y clympwr `COMMIT` llwyddiant, hyd yn oed os yw'r nodyn cyfrifiadu yn colli pŵer ar yr eiliad canlynol, nid yw dim ond data wedi'i gymeradwyo yn cael ei golli (dim colled ddata), mae trefnyddion heb eu cymeradwyo'n cael eu camddychwelyd yn awtomatig ar ôl adfer methiant.

  Mae'r einjin allwedd-gwerth sylfaenol hefyd yn cadw modd gwrth-ddarlleniad yn detholadwy ar gyfer ysgogi disgiau mewn bathyn ar gyfer achosion rhwystwr sy'n gallu brofi colled ddata mewn ffenestr fer iawn, chwarae drwythraffig eithafol, tra bod trefnyddion SQL safonol yn sicrhau darlleniad gychwynnol yn ddof.

## Gweithredu Trefnyddion Dosbarthol

- Dim ffynhonnell amser ganolog a lluniau aml-fersiwn:

  Nid yw AnyDB yn dibynnu ar gweinydd amser canolog annibynnol, sy'n gorki gwlwm pumwynt canolog a thaith bell ychwanegol ar gyfer derbyn argraff amser rhwng noddau.

  Mae pob nodyn yn defnyddio cloc logic ymhell (HLC) i greu argraffi amser fersiwn sydd yn cynyddu'n gyson ar y byd, mae pob data wedi'i gynnal mewn llawer o fersiynau yn ôl allwedd a argraff amser, mae caeuddi darllen yn darllen y fersiwn lun gwrthgweini yn uniongyrchol, nid yw darllen a chofnodu'n rhwystro ein gilydd.

- Byffer cofnodu lleol a phwyntiau cadw ysgafn:

  Mae newidiadau yn ystod gweithredu trefnydd yn cael eu cachio yn y haen oruchwilio lleol yn gyntaf, heb ladau'r storio sylfaenol cyn cymeradwyaeth.

  Mae `SAVEPOINT` mewnol a pherthnau rhannol yn dychwelyd allweddion y dan drefnydd ei hun yn unig, mae'r cynswr mewn cyfradd â maint newidiadau'r dan drefnydd, addas ar gyfer logeg masnachol gymhleth a phrofiad camgymhell.

- Llwybr cyflym dim-cydnabod ar gyfer sgwar unig:

  Yr rhan fwyaf o drefnyddion data-baith neu sgwar unig heb eu rhagor o gynnal cymeradwyaeth ddwy ystod gymhleth.

  Ar bryd cymeradwyaeth, os yw pob newidiad yn gorwedd yn yr un sgwar, mae'r einjin yn gwneud profi gwrthdro clyfar a chondysiynau cyn-ol yn gyfrol yn y sgwar, drwy un ysgrifennu log cymeradwyaeth grŵp gychwynnol mae'n dod i rhyngweled mewn ffordd atomig, heb gofnod cyflwr trefnydd ychwanegol, heb gynnwys cydnabod rhwng noddau.

- Cymeradwyaeth ddwy ystod ar olwg ar draws sgwariau:

  Pan fo trefnydd yn newid sawl sgwar ar yr un pryd, mae'n cael ei gynyddu'n awtomatig i gymeradwyaeth ddwy ystod gyda'r allwedd bennaf fel pwyddyn cymeradwyaeth atomig unig:

  Ystod un (paratoi): Yn gychwynnol, ysgrifennu clynnau bwyddeb parhaus (cofnodi lleoliad yr allwedd bennaf a amser ymlaeniad) a chofnodion ar ymlaeniad i bob sgwar gylchoedol a gwno i'r disg yn gychwynnol; os darganfod gwrthdro mewn unrhyw sgwar, oedi ar unwaith a glanhau clynnau bwyddeb.

  Ystod dau (cymeradwyaeth atomig allwedd bennaf): Ysgrifennu cyflwr cymeradwy a argraff amser cymeradwyaeth i'r sgwar lle mae'r allwedd bennaf, a gwno i'r disg yn gychwynnol. Unwaith y canlyn y cam hwn, caiff y trefnydd dosbarthol cyfan ei gael mewn ffordd atomig; hyd yn oed os yw'r nodyn cydlynu'n gwyro ar y pryd, bydd caeuddi yn darllen clynnau bwyddeb ar ôl yn ceisio cyflwr yr allwedd bennaf yn awtomatig, rhagor oes cymeradwyaeth neu glanhau clynnau gwreiddiol.

  Ystod tri (gweithredu sgwariau llun): Yn gychwynnol, troi clynnau bwyddeb yr sgwariau cylchoedol eraill i fersiynau data swyddogol a glanhau cofnodion clynnau.

- Lefelau rhwymo llawn a chlynnau rhes anhyg:

  Cefnogaeth brodorol i safonau PostgreSQL `READ COMMITTED` (ar y rhagosodiad, mae pob datganiad yn darllen yr hyn llaethaf wedi'i gymeradwyo), `REPEATABLE READ` (rhwymo lun ar lefel trefnydd) a `SERIALIZABLE` dosbarthol (profio set darllen a oes rhagdybiaeth ar bryd cymeradwyaeth, atal gwall cofnodu).

  Cefnogaeth hefyd i `SELECT ... FOR UPDATE` a `FOR SHARE` clynnau rhes anhyg, mae diweddaru rheses poeth â gwrthdro uchel yn cael eu rhestru'n uniongyrchol ar gyfer cloi, gan atal aildarllen hyfforddus gwaith.

## Data-baithau anfeiddgar a Chartrefi Anfeiddgar

Yn PostgreSQL brodorol, pob tro pan fo data-baith neu gartref newydd, mae angen creu cynefin newydd, nifer o ffeiliau ffisegol a pherthnau catalydd system ar y ffeil systrum, yn cymryd sawl MB o ddisg a chof amlwg a lleisiau ffeil, creu ddeg miloedd byddai'n tynnu noddau i lawr.

Yn AnyDB, pob sefydlogaeth, data-baith a chartref yw rhagosodiad rhif ysgafn mewn gofod allwedd unedig trefedig, mae pob data rhes, indecsau a chatalyddau system wedi'u cadw gyda amgodiad allwedd-gwerth unedig.

Creu data-baith neu gartref nid yw'n creu ffeiliau ffisegol, nid yw'n rhannu prosesau annibynnol neu phwliau cof bennedig: creu sefydlogaith wag neu data-baith wag newydd, dim ond tua 1 KB o ddarllen yn cael ei ychwanegu i'r disg; creu cartref wag newydd, dim ond sawl cant o ddarllen strwythur cartref.

Mae darllen a chytiau data ar olwg yn cael eu llwytho, eu cychwanegu'n awtomatig pan nad oes gweithredoedd. Hyd yn oed os oes miliynau o ddata-baithau a chartrefi a grwyddwyd gan asiantau sydd wedi cysgu am amser hir yn y grwp, pan nad oes caeuddi mae'r cynswr cof bron yn sero, pan fo caeuddi ymateb ar unwaith, pan fo rhyngweled masnachu mae yr un mecanwaith sgwario sylfaenol yn ehangu'n awtomatig yn lorweddol.

## Cynlluniau pell

Yn ddiweddarch fydd cynnal cefnogaeth protocol Valkey, MariaDB a Oracle ar yr un sylfaen.

Nid yw hyn yn syml rhagor o ddata-baithau mewn un proses, ond yn deillio o ddyluniad adael sylfaenol:

- Protocol a gweithredu storio wedi'u dadleoli:

  Storio object, trefnyddion dosbarthol allwedd-gwerth, indecsau, chwilio testun llawn a chynllun a gweithredydd hoesi SQL cyffredinol, pob un wedi'i wahanu o brotocolau data-baith penodol.

  I gysylltu protocol data-baith newydd, dim ond gosod y protocol rhwyd a chyfwerth iaith, rhagor oes storio a chroesweithredu wedi'u profi.

- Rhannu aml-ddeallus a rhwymo gofod allwedd unedig:

  Glywed rhwyd, rhwymo sefydlogaeth, gwerthuso hawliau a mesur defnydd amser real wedi'u harchifio yn ôl math einjin o'r prif dyluniad, mae protocolau gwahanol yn cadw data drwy rhagosodiadau gofod allwedd annibynnol, heb wneud rhwystro i'r llall.

  Yn y dyfodol wrth gynnal sawl protocol data-baith, dim ond cadw'r un grwp storio a system weithredol, dim angen gosod a chadw wrth gwledig ar gyfer pob data-baith.

## Cam nesaf

- [Rhedeg swyddogaethau a gwasanaethau ehangu](./runtime.md): Deall swyddogaethau di-weinydd mewn un proses, tasgau trefnedig a sefydlogaeth cefnweithgaredd gwefan.
- [Gweithredu a hawliau PostgreSQL](../pg/provision.md): Creu sefydlogaeth, data-baith, roliau a chynnal ehangu mewnol.
- [Cysylltu a defnydd dyddiol](../pg/usage.md): Defnyddio `psql`, gyrrwyr iaith, chwilio fector, tasgau trefnedig a ymchwiliadau bil.
- [Grwp ar-lein](../deploy/cluster.md): Gosod grwp trychwant uchel tri nodyn neu grwp adael storio a chyfrifiadu.
