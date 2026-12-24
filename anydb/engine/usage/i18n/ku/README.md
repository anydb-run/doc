# anydb_usage

Dema CPU ya rêxistinên cuda û guherînên depokirinê bi tolanî nav TiKV-ê tên nivîsandin. Daxwazên alî-pêş tenê zêdebûnên xetiyar digihînin rêzika herêmî. Servîsên PostgreSQL û Valkey `UsageReceiver::into_metered` bikar tînin, tenê xûnûnên hesabkirinê û pêşbûna dabînkirinê dinivîsin. Pîvanên diyagnostîk wekî rolên destpêkirinê, herikîna torê, hejmarên xwandin û nivîsandinê di nêrîna bîra alî-pêçandnê de tên parastin.

## Komkirina CPU li gorî bikarhêr

Li gorî rêxistin, motor, nimûneya databesê, saeta UTC û nûmara bikarhêrê databesê, nanosegonên CPU yên rastîn ên xêla (thread) tên komkirin. Gava çend girêdan, rol û nûha wek nûmarê heman bikarhêr bi kar tînin, tên yekîtkirin. Rêxistin, motor an nimûneya databesê yên cuda bi heman nûmarê ji hev serbixwe ne. Daxwazên ku nûmara bikarhêrê têkildar nînin, bi veqetandî tên nivîsandin. Daxwazên sîstem û databesên adminê yên taybetî nayên hesabkirin.

`TiKvUsageStore::cpu_usage` li gorî `UsagePeriod` navbera saetî ya temam a databesekeke yekane dinêre; destpêk dihundirîne lê dawî naxwe. Bi yek xweşkirdina tolanî li ser berhevê biyaran, nanosegonên komkirî yên hemû bikarhêran tên xwandin; `None` di encamê de bikaranîna nebikaranîyê nîşan dide. Komê giştî yê databesê wekî berheva hemû xûnûnan tê girtin, yek hêsan a temam a databesê neyê veqetandin an jî neyê hesabkirin. Tenê dema derxistinê yekeyên tên guhertin; du daxuyaniyên her yek 500 nanosegon bi giştî 1 mîkrosegonê digihîjin.

`cpu_usage`, `storage_usage` û `database_usage` rêzîmên kontrola binasûnî ne, navbera ku ji alî rexberê ve hatiye dayîn bikar tînin. Weşana fastronê `confirmed_usage` bikar tîne, bi heman demê jî pêşbûna mayîndarîyê kontrol dike.

## Hevsengiya databesê ya temam

`TiKvUsageStore::database_usage` bi heman wêneya TiKV-yê CPU û qebiliyetê dinêre. CPU tenê navbera diyarkirî dinêre. Qebiliyet li gorî hilgir û saetê bi tolanî dîroka guherînên vê databesê dinêre, bi guherîna neto ya berî destpêka dîrokê saldenê vedigerîne. Di navbera tolanî de tenê rewşa hesabkirina hilgirtina nûha û xwendinên komkirî yên bikarhêr tên parastin.

Mînak, meha derbasbûyî 24 bayt hatine nivîsandin, roja yekem a mehê nû tu karaneyê nehatine kirin, lê giştî roja temam hîn jî 24 bayt・roja guherînê heye. Dema xwandinê ya paş-çavê (backend) ev dem hesab dike; ne hewce ye ji bo databesên aram saet bi saet qeydê binivîsin. Guherînên dîrokî ji bo vegerandina saldo berî destpêka dîrok jî tên bikaranîn; berî ku qeydên veguhastinê bên raberkirin, divê bi temamî bên parastin.

Nirxên vegerayî li gorî nûmara bikarhêrê `Share` veqetandî ne. CPU beşa kirkarê ye, qebiliyet beşa hilgirê ye. Xalên nebikaranîyê bi veqetandî tên nivîsandin. Xwandina bikaranînê nav TiKV-ê nayê nivîsandin; çiqasî guherînên dîrokî zêdetir bin, çiqasî xwandin ji bo hesibandina dubare zêdetir in.

## Nûvekirin

- `UsageCollector::flush_in` dema heta nûvekirina dahatû vedigerîne. Dema alî-nivîsandina qeydkirî vala be, tenê diçeve saeta UTC ya dahatû; ji bo her rêxistinek veqetandî demxweşker nediqime. Hemû rêxistinên hemsûnî yek kolektîr li heman dema dawiyê parve dikin.
- Xûnûn û pêşbûna nivîsandina PostgreSQL di `<prefix>_pg` de ye, ya Valkey jî di `<prefix>_valkey` de ye. Guherînên her navbera kîlî ya armancê li gorî kîlî rêzkirî ne, bi beş-şekî tên dabînkirin. Dema dubarekirina partiyê dabînkirî, beşên temamkirî tên paşguhkirin. Navbera dubarekirinê wekî nirxa biçûktir a navbera dawî ya tolanî û 5 saniye digire; ne hewce ye li hember daxwazên nû biçeve.
- Di belavbûna tevlihev de, PostgreSQL û Valkey her yek bi veqetandî bikaranîna hemû xelên kar kom dikin. Her du nêrîna alî-pêçandnê parve dikin, bi veqetandî pêşbûna dabînkirinê qeyd dikin. Nêrîna alî-pêçandnê tenê ji bo nêrînê ye; nayê dubare di hesabê de danîn.

Dema rêzik tijî be, PostgreSQL berî hesabkirina din dubare dike. Gava dubarekirin hîn jî tijî be, daxwazên nû tên redkirin, da ku alî-veqetandî di heman karê de ji ber valakirina rêzikê bi xwe neve. Valkey dema nûvekirina nasnameyê an databesê xaliya berê diparêze, heta rêzikê ciha vala heye vegerandinê dike. Dema çavê li ser CPU nayê hesabkirin. Dema qeydkirina mayîndarîyê serkeftinê nabe û xûnûnên CPU yên çavdarîkirî bigihîjin astê, kolektîr ji girtina data nû ji rêzikê rawestîne, bi heman partiyê dubare dibîne. Dema PostgreSQL rawestîne, bi rêya `finish_input` data ya mayî ya rêzikê temam digire, paşê partîya dawî dibêje. Dubarekirina partiyê tenê qeydkirî yên hîn jî vegerandî dikaren bi kar bînin; data ya bîra ya ku berî derketina asayî ya prosesiya nehatibû dabînkirin nayê vegerandin.

## Tenê bikaranîna depokirina guheriyayî binivîse

Her prosesiyeke veqetandî guherînên qebiliyeta herêmî bi serbixweyî kom dike. CPU bi awayê xwepşandî her demeke tolanî dibêje. Dema zêde an kêmûtiya neto ya depokirinê bigihîje 128 MB, li sînorê demê tê dabînkirin. Guherînên mayî heta saeta UTC ya dahatû dicive. Databesên bê guherîn qeydê çênakin. Derketina asayî, nûvekirina eşkere û zexta qebiliyetê dikarin berê dabînkirinê bikin.

## Jêderbûna nûhaên çend

Tenê ji bo dubarekirina heman partiyê jêderbûn dikin. Du nûha her yek 5 mîlîsanîyeyê diguhêrin; her çî nirx wek hev bin jî, bi giştî 10 mîlîsanîyeyê diguhêrin. Du nûha her yek 80 MB zêde dikin, bi veqetandî li ser bingehîn dimînin heta saetê tê dabînkirin; ji bo nasûnka ka ji 128 MB zêdetir be nav nûhayan pirs nake.

Du nûha bi veqetandî 128 MB zêde dikin; bi giştî divê 256 MB zêde be. TiKV di hemsûnî yek karyar de bi tolanî pêşbûna dabînkirinê û rêzekên guherandî dinêre, paşê yekîtkirinê bi awayê atomîk dinivîse. Dubarekirina dem-pêşê nûmara partiyê ya berê dubare bikar tîne. Beşên dabînkirî tên paşguhkirin, beşên li hevduyî careke din tên xwendin. Her alî-nivîsanekê divê nûmara nûhayê ya veqetandî hebe; guherîna işek a veqetandî tenê ji bo yek alî-nivîsanekê tê danîn.

- Hesabkirina herêmî guherîna neto ya ji alî sesyonê ve raporkirî diparêze, li gorî dema kombûnê di saetê de tê danişandin. PostgreSQL data yên rêzekan bi awayê paşerojê dihisibe; jêbirîna nîşandanê mezinahiya temam a nirxa berê tune ye. Valkey bi guherîna neto ya zêdebûnê li gorî dirêjahiya kevn a ji alî karyarê nivîsandinê ve hatibû xwendin dihesibe; danîna tolanî ya kîlîên hemsûnî tenê nirxa dawî dihesibîne. Qebiliyeta ku beşa wê nêzîne, bi veqetandî tê nivîsandin. Guherînên ku berî rapora sesyonê hatibûn weqetandin nayên vegerandin.
- Gava guherîna her carê tê girtin, bi `StorageBatch::record` hilgir, dema dabînkirinê û hejmarê baytan berî û paş guherinê tê danîn. Li gorî demeke çavdarîkirî ya çavê, `advance` tê bixwartin, paşê `flush` a kolektîrê tê bixwartin. Ji bo partiya heman guherinan tenê yek çav tê hilbijartin.
- `TiKvUsageStore::storage_usage` li gorî qebiliyeta destpêkê û navbera saetan a temam a çavdarîkirî qebiliyeta dawiyê û mîlîsanîyeyên baytan komkirî vedigerîne. Pirs demên aram tê paşguhkirin, rasterast li gorî saldo û navberê dihesibe. Piştî 100 MB zêdekirinê nîm saetê valakirin; gava her du guherîn hatibin raporkirin, 50 MB・saet dihesibe.

## Nasûnka ka rapora temam bûye yan nê

Her nûha yê her motorê rêzekeke dabînkirinê dubare bikar tîne. Dema xizmetê dest pê dike, `register_writer` tê bixwartin; nîşana demê ya vê prosesiya berbi TiKV-ê tê qeydkirin. Xelên kar piştî qeydkirinê daxwazên işê digirin. Nûmarê partiyê li gorî navbera kîlî ya armancê bi veqetandî zêde dibe; dema vegerandinê ji rêza pêvajoya motorên din veqetandî nabe. Di dema belavbûna zivirînê de, her alî-nivîsanekê yê di heman demê de çalaktir be hewce ye nûmara nûhayê ya veqetandî hebe.

Di her saeta temam de, `flush_metered` berî tiştî data yên di rêzikê de hene, paşê ku hemû beş hatine dabînkirin, pêşbûnê nûve dike. Her çî vê nûhayê bikaranîn tune be jî, tenê vê rêzekê nûve dike. Kolektîr bi zêdebûna dabînkirî tîrpê dike. CPU ya piştî girtina hesaban a ku hatiye danîn di saeta ku hîn nehatîye girtin de tê danîn; hesabkirina qebiliyetê li gorî dema kombûnê di hesabê de tê danîn. Guherînên ku hîn nehatine danîn an jî hatine weqetandin nayên vegerandin.

`source_progress` nûmara nûhayê û rewşê vedigerîne. Saet wekî nirxa dawî ya ku di navbera çavdarîkirî de nîne ye.

- `Starting` nîşan dide ku nûmara nûhayê hatiye qeydkirin, di nîşana dema tîrpêkirina nûhaên vê motorê de ye. Di vê demê de bikaranîn nayê nivîsandin. Gava nîşan serkeftinê nabe, bi heman nûmara nûhayê dikare were dubarekirin; valahîyek bê bingeh çênabe.
- `Active` nîşan dide ku nivîsandin destûr hatiye dayîn. Piştî qutbûna nûhayê, pêşbûn li cihê dawî tîrpêkirinê rawestiyaye.
- `Closed` nîşan dide ku rawestandina peyamandinê qediya. Heke hîn dîqmedankî hene, li ser nîqetên girtî rabe. Dema hemû nîqet girtin, her zêde xêna dawî ya piştrastkirî ya saetan bigire.
- `Gap` nîşan dide girtina bi awayekî neasayî, valakirina rawestandinê temam nebûna an jî windabûna qeyda kapasîteyê. Komelkirina dûrî dikare berdewam bike, lê destpêka nû qalêşka bi awayekî xwecî nade rê.
- `Unknown` nîşan dide ku nivîsandinên ne-têketandî hene. Heke tu qeyda têketan tune an çavkaniya nezanî hebe, piştrastkirinê rûn bike.

`confirmed_usage` di heman tirsoka TiKV-ê de hemû nîqetên vê motorê û karbidana DB-ya tena dixwîne. Dema piştrastkirinê ji kêmîya nîqetên çalak û yên rapora windakirî tê girtin. Nîqetên têketandî tenê dikarin vê demê sînordar bikin, nikarin bi tena xwe karbidana sifirê wêre. Qalêşka nîqetekî hemû rêxwendeyên heman motorê ji belavkirina cariyên dûrî radiçe. Di lêkolînê de pêşî hejmara nîqetê, dem û detayên hûrûdayî bînin ber çavan, pêşketina peyamandinê biparêzin, û hevsariya cariyên bandorkirî rawestînin. Çavkirtina qalêşkan û nû piştrastkirinê hîn nehatiye girêdan.

Ev carê formatê bînavî yê pêşketina peyamandinê hate guhertin. Demoya prototîpê di testkirina hevkariyê de tereka testê ya vala bikar anî. Xwendina formatê kevn dê xeletiyê nîşan bide; nikare rêzên pêşketinê rasterast bigire û pirtika kevnî dîsa bide destpêkirin.

Daneyên bîra ne-peyamandî, komelkirina dubare ya heman bûyerê ji nîqetên pir, û dîsa destpêkirin bi hejmara pirtika nû, hemû hewceye ku ji jor ve kalîbrevan bike. Daneyên texmînî rasterast nayên hevsartin.

## Mîna xwendinê

`examples/read_cpu.rs` xwendina paşperdeya bawerkirî ya qadeke piştrastkirî nîşan dide. Mînak tenê tereka kîlîdê ya hebûyî dixwîne, çavkaniyên nû naver nake. Bikarhênerên jêrîn divê bi navgîna hevsariya tenê-xwendinê ya destûrdayî bibikar bînin, ne destûra TiKV-ê belav nekin.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Derbar pêşî pêşketina nîqetên bi `source` destpêkirî li ser xêz dike, paşê her xêzê li gorî rêzê hejmara bikarhênera DB û nanosekonên CPU nîşan dide. Hejmara bikarhênera sifir wateya ne-tayînkirinê nîşan dide. Hejmara saetan ji destpêka Unix-ê dest pê dike; dema piştrastkirinê di mînakê de divê bi dema dawî ya rastîn a çavkaniya rapora temamkirî were guhertin.
