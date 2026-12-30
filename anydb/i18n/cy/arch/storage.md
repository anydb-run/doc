# Haen Storio Ebyblyg

Mae haen storio ebyblygion yn sylfaen barhau'r system gyfan, yn ddefnyddio dyluniad nódiau cydradd, heb ddibynnu ar wasanaethau allanol i sefydlu cyfuniant, yn cadw data ar sail codau dileu a chywasgu tryloyw haenog, ac yn cynnal ehangu poeth ar-lein heb stopio gwasanaeth.

## Cydweddu Protocol S3

- Rhyngwynebau safonol barod i'w ddefnyddio:

  Mae'n cydweddu'n gin-genw â phrotocol S3 i'r allanol, yn cefnogi authentegu arysgrifau, lwytho darnau, rheoli fersiynau, amgryptio gweinydd, polisïau mynediad, cadwraeth rhwng-ddomenau a glanhau awtomatig oes bywyd.

  Gall cleientiaid S3 a thollau ym mha iaith bynnag gysylltu'n uniongyrchol heb unrhyw newid.

- Optimeiddio unedol ebyblygion bach ac mawr:

  Mae ebyblygion bach yn cael eu phecio a'u cyfuno'n awtomatig cyn cael eu ysgrifennu, gan atal nifer enfawr o ffeiliau bach rhag gorlwytho'r ffinestr; mae ebyblygion mawr yn defnyddio darlleniad a sgrifiad llyfn, heb gadw'r ffeil gyfan mewn cof.

  Mae cefnau storio a metadata ebyblygion yn ailgyrchu haen allwedd-gymedrol gynhwysiadol, ac mae'r blockiau data go iawn yn cael eu cau'n uniongyrchol ar y haen storio ebyblygion.

## Storio Codau Dileu

- Cyfeirio'n hyblyg yn ôl maint y clwstwr:

  Mae codau dileu yn torri un copi o ddata i `K` bloc datg, yn cyfrif `M` bloc dilysu, cyfanswm o `K+M` darn, gwasgaredig ar nódiau neu ddisgyau gwahanol.

  Boed blociau data neu blociau dilysu sydd wedi difwydd, os oes dim dros `M` darn wedi difwydd ar yr un pryd, gall yr `K` darn sy'n weddill adadeiladu'r data gwreiddiol yn llawn.

  Er enghraifft, `2+1` sy'n golygu 3 darn, os diffaith un, mae'r 2 sy'n weddill yn addas i adfer; `4+2` sy'n golygu 6 darn, os diffaith 2 ar yr un pryd, gellir adfer yn llawn hefyd.

  Ar un peiriant yn ddiofyn, sgrifennu uniongyrchol (`1+0`), dim gwahaniaethiant atgynhyrchiant ychwanegol.

  Po fwyaf o nódiau clwstwr, mae mwy o blociau dilysu gellir eu rhannu dros fwy o flociau data, gan gostyngu cost storio effeithiol yr uned.

  Ar glwstr bach 3 nód, gellir gosod `2+1`, yn dim ond 1.5 gwaith y gofod, gan arbed 50% o ddisgyau o gymharu â thair copi; ar 6 ddisg neu fwy, gellir gosod `4+2`, ac yn yr un 1.5 gwaith o ofod gall gwrthsefyll gwall dau ddysc ar yr un pryd; ar glwstr mawr 10 ddisg neu fwy, gellir gosod `8+2` neu `16+4`, yn dim ond 1.25 gwaith y gofod, gan arbed 58% neu fwy o ddisgyau o gymharu â thair copi.

- Neidio ddisgyau araf a darlleniad cyd-lywodraethol:

  Mae'r system yn olrhain iechyd pob ddisg yn barod, ac yn neidio dros ddisgyau araf neu wallgof yn awtomatig.

  Ar darglediad, tynnir o ddysgyau lluosog ar yr un pryd, ond pan gytchir `K` darn caiff y data llawn ei adeiladu'n syth, heb atal ymateb cyffredinol gan ddysg araf unig.

- Hunan-oleuo cefndir a rhoi'r ffordd yn awtomatig:

  Mae gwaith cefndir yn gwirio'n rheolaidd a chywirw blociau data difaethus neu goll.

  Pan ganfod bwysedd darllen a sgrifennu ar-lein, mae gwaith hunan-oleuo'n gwahaniaethu ei gyfradd a chynnal y rhwyd, heb bwythu bandwedd gwasanaeth.

## Cywasgu Tryloyw Haenog

- Graddio poeth-oer cywasgu:

  Mae'r haen isaf yn cymhwyso `mzstd` (Zstandard) a LZ4 mewn Rust pur.

  Mae data poeth yn mynd trwy gywasgu cyflym i warchod oedi; data tynwydd a oer trwy gywasgu cymhareb uchel `mzstd` gyda cheiriadur cyffredin; ar ddata cyffredin fel recordiau data-baes, JSON, logiau a thestun, gellir galluogi atgyfnerthiad o 50% i 75% o ofod hefyd.

- Heidio data anghywasgadwy yn awtomatig:

  Mae'n adnabod JPEG, PNG, WebP, MP4, GZIP a fformatau cywasgedig eraill a data gwth-entropi wedi eu hamgryptio'n awtomatig; os na ellir eu cywasgu, caiff eu cau ar y ddisg fel y maent heb wastaedu CPU; pan fo budd cywasgu yn isel iawn, caiff y testun gwreiddiol ei storio'n awtomatig hefyd.

- Gostyngu costau ynghyd:

  Cyda chodau dileu a chyrn cywasgu tryloyw, cymharu â'r dull safonol tair copi heb gywasgu, gellir gostwng defnydd disgydd ar ddata testun a strwythuredig cyffredin i un pedairfed i un wythfed o'r gwreiddiol.

## Ehangu Poeth Ar-lein a Chael Gwaddo'n Da

- Uwchraddio llenni newydd ar-lein (e.e. `2+1` i `8+2`):

  Mae `K+M` llenni storio presennol wedi'i gael ar y ddisg, nid oes angen ehangu ail-gyfrifo data ar ddisgyau hen.

  Ar ôl ehangu'r clwstwr o'r maint bach, dim ond tynnu'r peiriannau newydd i'w cyfeirio'n fath mwy gwyddus o ran gofod (e.e. `8+2`) i leni newydd, ac ar ôl i'r system wirio bod pob nód newydd yn rhagorol, nifer y disgyau'n cyfateb, ac dim gwrth-daro cyfeiriadau, caiff ei roi ar-lein yn atomig, heb stopio gwasanaeth drwy'r cyfan.

  Mae pob nód yn clychleiddio newidiadau topoleg y clwstwr yn barod; pan ychwanegir neu dynny nód, neu newid cyfeiriad, caiff cysylltiadau eu newid yn awtomatig heb ailgychwyn y gwasanaeth.

- Lomi data newydd gan ddefnyddio pwysau:

  Gellir addasu pwysau sgrifennu pob leni'n annibynnol. Ar ôl i leni newydd goddiwio, cynyddwch y pwysau, a bydd y data newydd yn llomi'n awtomatig i'r leni newydd mwy gwyddus, tra bydd y data hen yn aros yn yr hen leni a chael ei darllen fel arfer.

- Gwuddo gyfradd-uchel a chael gwall ar leni hen yn ddiogel:

  Pan fo angen gadael gwasanaeth leni hen `2+1` neu gael peiriant hen i ffwrdd, gosodwch y pwysau leni hen at 0 i gael gwall.

  Bydd y system cefndir yn gwaddo data hen i'r leni newydd ar gyfradd gyfyngedig, gan gefnogi parhau o bwynt torri a dilysu cynnwys; ar ôl newid y ffinestr, caiff y data hen ei ddileu; pan ganfod sgrifennu cyd-lywodraethol, caiff ei heidio, ac ar ôl gwaddo'n llawn, gellir gadael y leni hen neu ailgymorth yr hen beiriant yn ddiofyn.

## Protocol Cyfuniant a Rhwydweithio Cyson

- Cyfuniant tystio QuePaxa:

  Ar sail [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) rheoli aelodaeth y clwstwr, priodoldeb darnau a newid prif-wyrddol, heb ddibynnu ar grynhostrwydd metadata annibynnol.

  Mewn amodau arferol, dim ond un cylch rhwyd wedi gael ymateb sydd angen i'w gyhoeddi; pan ganfod dirgannu rhwyd neu wall nód, caiff newid yn awtomatig i gydraddio, gan atal craffu brain.

- MementoHash rhwydweithio cyson:

  Ar sail [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) mapio darnau'n gyfartal i bob nód, heb ofen i gynnal cylch nódiau rhithwir trwm.

  Pan ychwanegir neu ddynny nód, dim ond y rhannau sydd yn effeithio sy'n cael eu symud, gan atal ehangu rhag achosi symiad data cyffredinol.

## Cyfeiriadau Lleol a Sgrifennu Uniongyrchol ar Ddysg Noeth Linux

Ar gyfer datblygu a gwasgaredigaeth ysgafn, darllen a sgrifennu'n uniongyrchol i gyfeiriad lleol, barod i'w ddefnyddio.

Gellir i glwstwr cynhyrchi Linux gymryd rhydded ddisg noeth, gan osgor system ffeiliau i leihau gostyngiadau ychwanegol.

## Cam Nesaf

- [Haen data-baes perthynasol](./db.md): Dysgwch am y peiriant allwedd-gymedrol gynhwysiadol, ddwy lefel o gyffion a'r weithgaredd PostgreSQL cydnabod sy'n gorwedd ar storio ebyblygion.
- [Arloes a gwasgaredigaeth storio ebyblygion](../storage/provision.md): Cyfeirio llenni storio a allwedd mynediad.
- [Darllen, sgrifennu a gysyllt cleient](../storage/usage.md): Defnyddio AWS CLI a SDK i darllen a sgrifennu ebyblygion.
- [Ehangu ar-lein a gweithredigaeth](../storage/ops.md): Gwirio, gosod leni newydd, lomi pwysau a gwaddo leni hen.
- [Cyfeirio ffeil cyfeirio](../deploy/config.md): Gweld y manyllion cyfeirio cyfan ar gyfer `obj.nt` a `s3.nt`.
