# Qataya bingeha daneyên têkildar

Li ser qata depokirina objeyan, bingeha daneyên têkildar a belavkirî ya bi awayekî xwezayî bi PostgreSQL re lihevhatî ava bikin, ku hem sivikbûna li ser makîneyeke tenê û hem jî kapasîteya berfirehkirina asoyî bi hev re pêk tîne.

## Lihevhatî bi PostgreSQL re

- Lihevhatina protokola xwezayî û ekosîstemê:

  Bi awayekî rasterast bi protokola xêzî ya PostgreSQL re lihevhatî ye; bi `psql` û driverên heyî yên zimanên cuda dikare bêkêmasî were girêdan, bêyî ku koda karûbarê were guhertin.

  Amadekariya transaksonên temam, başkirina pirsan, guhertina tabloyan serhêl û kopîkirina mentiqî pêşkêş dike; ji bilî ku wekî bingeha sereke ya serbixwe bixebite, dikare herwiha ji herikîna kopîkirina mentiqî ya PostgreSQL-a heyî jî sûd werbigire ji bo yedekkirinê, parvekirina xwendinê an veguhastina nerm.

- Pêvekên hundirîn ên amade ji bo bikaranînê:

  Me pêvekên PostgreSQL ên jêrîn ên gelemperî bi Rust ji nû ve nivîsandin û rasterast di hundirê motorê de bicih kirine; ne hewce ye ku pirtûkxaneyên dînamîk ên derveyî bên sazkirin, tenê `CREATE EXTENSION` pêk bînin da ku wan çalak bikin:

  - [pgvector](https://github.com/pgvector/pgvector): Depokirina vektoran û lêgerîna mînahevî, ji bo bîra ajanên jîr û lêgerîna semantîk tê bikaranîn.
  - [pg_cron](https://github.com/citusdata/pg_cron): Karên demkî yên hundirîn ên bingeha daneyan; bi rêya zimanê standard ê Cronê SQLê bi demkî pêk tîne.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Hevberdana nivîsê ya nezelal û lêgerîna mînahevî li ser bingeha trigraman.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Fonksiyonên gelemperî yên şîfrekirin û şîfreşikandinê, wekî hashkirin, şîfrekirin û xulasên şîfreyan.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Hilberîna UUID-yên yekta yên gerdûnî bi gelek formên standard.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Tîpa rêzên karakteran ku mezinahiyê paşguh dike; bi gelemperî ji bo e-name û navên bikarhêner tê bikaranîn.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Nîşanên aksanê yên karakterên gelek-zimanî radike, da ku lêgerîna yekgirtî hêsan bibe.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Dûrahiya edîtorî û nêzîkatiya dengbêjiyê ya rêzên karakteran hesab dike.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Komeke sivik a cotên mifte-nirx di hundirê stûneke tenê de depok dike.

  Herwiha, motor bi awayekî xwezayî piştgirî dide lêgerîna tevahî ya nivîsê bi Çînî û gelek zimanan; herwiha qateke lihevhatinê ya berfirehkirinên C yên xwezayî pêşkêş dike, da ku pêvekên PostgreSQL ên derveyî li gorî pêdiviyê bên barkirin.

## Motora kilît-nirxê ku li ser depokirina objeyan hatiye avakirin

- Motora belavkirî ya ji bo depokirina objeyan (binêre [SlateDB](https://github.com/slatedb/slatedb)):

  Bingehên daneyên kevneşopî tablo û indeksan rasterast dike nav komeke pelên herêmî, ji ber vê yekê bi kapasîteya makîneyeke tenê û hejmara desteyên pelan ve sînordar dimînin.

  AnyDB, bi şopandina ramana [SlateDB](https://github.com/slatedb/slatedb), motora LSM ya belavkirî rasterast li ser qata depokirina objeyan ava dike: nivîsandin pêşî dikeve nav loga nivîsandina pêşîn; piştî ku daneyan li ser dîskê tên avêtin, pelên daneyên neguherbar û rêzkirî û lîsteya guhertoyan pêk tên, û hemû li ser qata depokirina objeyan tên parastin.

  Li gorî bingehên daneyên belavkirî yên kevneşopî yên sê-kopyayî (ku daneyan sê caran diparêzin û her sê kopyayan bi awayekî dubare yek dikin), bicihkirina rasterast li ser qata depokirina objeyan bi xwezayî avantajên kodên sererastkirina xeletiyê û kompresyona zelal bi xwe re tîne; cihê dîskê bi zêdetirî nîvê kêm dike û herwiha xerckirina zêde ya nivîsandinê û hêza hesabkirinê ya ji ber yekkirina dubare ya kopyayên pirjimar radike.

  Yekkirina pelên daneyan û paqijkirina bermahiyên di paşperdeyê de tenê carekê pêk tê; herwiha dikare ji bo pêvajoyên serbixwe yên `anydb-compactd` were parvekirin û li ser makîneyên erzan bi awayekî asînkron bê temamkirin, bêyî ku CPU û banda dîskê ya pirsên serhêl dagire.

- Yekbûna depokirina objeyan û motora bingeha daneyan xerckirina gaziyên dûr dûr radike:

  Di çareseriyên gelemperî yên bazirganî yên «bingeha daneyan + depokirina objeyan a ewrî» de, her car ku log li ser dîskê tê avêtin an daneyên sar ji nû ve tên barkirin, divê gaziyên HTTPSê ber bi xizmeta S3-a derveyî ve bên kirin; ev pêvajoyên wekî analîzkirina navê domînê, destpêkirina şîfrekirinê, piştrastkirina îmzeyê û derbasandina ji aliyê dergehê ve, bi gelemperî ji bo her daxwazê 10 heta 50 mîlîçirkeyan digirin, û di dawiya belavbûnê de carinan digihîjin 50 heta 150 mîlîçirkeyan an zêdetir; nivîsandina bi frekansa bilind jî dikare hesabên girîng ên gaziyên APIyê çêbike.

  AnyDB depokirina objeyan û motora bingeha daneyan di nav pergaleke yekparçe de yek dike û bi temamî rêya dergehê S3-a derveyî derbas dike:

  Li ser makîneyeke tenê an girêdekê ku hesabkirin û depokirinê bi hev re pêk tîne, motora bingeha daneyan di heman pêvajoyê de rasterast qata depokirina objeyan gazî dike; tu xerckirina serialîzasyona torê tune ye û rasterast xwendin û nivîsandina NVMe-ya herêmî tê bikaranîn, bi vegera yekcarî di asta 0.1 heta 0.5 mîlîçirkeyan de.

  Di komeke pir-girêkî de, heta dema xwendin û nivîsandina di navbera makîneyan de jî, girêk bi rêya girêdanên dirêj ên binary yên QUIC ên sivik rasterast bi hev re têkilî daynin (di tora hundirîn de bi awayekî standard veguhastina rasterast bêyî şîfrekirinê bi kontrolkirina CRC32C re tê bikaranîn; li ser tora giştî şîfrekirin û piştrastkirina TLS-a heralî li gorî pêdiviyê tê çalak kirin); di tora herêmî de dema vegerê bi gelemperî di navbera 0.5 heta 2 mîlîçirkeyan de ye.

  Li gorî hesabkirina giştî, li gorî mîmariya ku depokirina objeyan a ewrî ya derveyî bi kar tîne, AnyDB di her du rêyên sereke yên hevahengkirina loga transaksonan li ser dîskê û veguhastina daneyên sar ji nû ve de, derengmayînê bi gelemperî 10 heta 50 caran kêm dike (ji çend deh mîlîçirkeyan dadike asta bin-mîlîçirkeyan an 1 heta 2 mîlîçirkeyan), û di heman demê de hemû lêçûnên daxwazê yên depokirina objeyan a derveyî bi temamî radike.

  Di ceribandina standard a YCSB ya bi 8 navendan de, derengmayîna navîn a pirsên xalî yên SQLê bi awayekî giştî nêzîkî 0.13 mîlîçirkeyan e; di barê tevlihev ê xwendin û nivîsandinê de derengmayîna navîn nêzîkî 0.86 mîlîçirkeyan e, û bersiva giştî nêzîkî asta bingeha daneyan a herêmî ye.

## Kêşeya tevlihev a du-qatî û xwendina sar li gorî pêdiviyê

- Kêşeya tevlihev a du-qatî ya ji bîr û dîska herêmî pêk tê (binêre [foyer](https://github.com/foyer-rs/foyer)):

  Ji bo ku hem lêçûna kêm û kapasîteya bêdawî ya depokirina objeyan, hem jî derengmayîna kêm a bingeha daneyan a herêmî bi hev re bên bidestxistin, motorê bi şopandina [foyer](https://github.com/foyer-rs/foyer) kêşeyeke tevlihev a du-qatî ya bêqefl ji bo her navendê pêk aniye.

  Qata yekem kêşeya `S3-FIFO` ya di bîrê de bi kar tîne; qata duyem kêşeya herêmî ya dîska NVMe bi kar tîne, û bi rêya parzûna frekansê tenê blokkên daneyan ên germ ên ku dubare tên gihîştin dikevin dîskê, da ku skanên mezin ên carinan ên tabloyan kêşeya germ vala nekin.

  Daxwazên gihîştina daneyan ên hevdem ji bo heman blokkê bi awayekî xweber tên yekkirin û ji dubarebûnê tên rizgarkirin, da ku windabûna kêşeya germ ji ber bêbandorbûna daneyên germ pêk neyê.

- Xwendina sar a hûrgulî li gorî pêdiviyê:

  Dema ku pirsên sar di kêşeyê de tune ne, ne hewce ye ku tevahiya pelê daneyan were daxistin.

  Pirsên xalî bi blokkên daneyan ên standard ên 16 KB (ku dikarin ji 4 KB heta 64 KB bên guhertin) bi awayekî rast di navbera sînoran de tên kişandin; dema ku cara yekem dawiya pelê sar tê xwendin, indeks û parzûn bi yek daxistina yekgirtî ya 64 KB tên vegerandin.

  Skankirina sînorî jî blokkên cîran bi awayekî xweber dike yek ji bo xwendina berdewam a heta 1 MB, da ku di navbera derengmayîna destpêka sar û kapasîteya rêzî de hevsengiyê biparêze.

## Hesabkirina bê-dewlemendî û garantîkirina domdarbûnê

- Qata hesabkirinê bê-dewlemend e, her dem dikare berfireh an biçûk bibe, rawestana xebitînê bê bar:

  Deriyê SQLê yê ku berpirsiyariya girêdanê û pêkanîna daxwazan digire bi tevahî bê-dewlemend e, li cihê xwe tu daneyên domdar nahêle, dikare li gorî herikînê her dem têgeh zêde an kêm bike.

  Têgehên hesabkirinê yên nirx-kefî ku xwendin û nivîsandina parçeyan dihewînin jî ji bo parastina daneyên otorîteyê bi dîska cihî ve girêdayî nînin: tampona nivîsandina di bîranînê de û kaxezên du-qatî tenê qatên bilezker in ku her dem dikarin werin avêtin; têgeh tenê bi kirêxweşî û mafê taybet parçeyan xizmet dike.

  Heke her têgeheke hesabkirinê bêyî arîkarî elektrîkê qut bibe, were kuştin an rasterast ji xebatê were derxistin, ne hewce ye ku mirov destwerdanê bike an dîska cihî bi kopî bike.

  Piştî ku dema kirêxweşî ya têgeha kevn bi dawî bibe (bi xwerû 15 saniye, li gorî hewcedariyê dikare were mîhengkirin) an jî têgeh bi çalakî raweste û xwe radest bike, têgehên din ên komê bi xweber parçeyan digirin: pêşî di qata depokirina objeyan de hejmara serdeman bi awayekî atomî zêde dikin û astengek ava dikin, da ku nivîsandina derengmayî ya ku ji têgeha kevn mamde be rasterast red bikin û ji parçebûna hişê dûr bikevin; paşê lîsteya herî nû ji depokirina objeyan dixwînin û logên ku hîn nehatine nivîsandin li ser dîskê ji nû ve pêk tînin, bi vî awayî xizmetê bi lez vedigerînin.

- Garantîkirina domdarbûnê (ji bo daneyên danûstandinê yên hatine pejirandin sifir windahî):

  Hemû pejirandinên daneyên danûstandinê yên bingeha daneyên têkildar — çi di yek parçeyê de bin çi jî çend parçeyan derbas bikin — neçar in rêya pejirandina koma hevaheng derbas bikin: logên pêş-nivîsandî yên çend daneyên danûstandinê yên hevdem di koman de tên berhevkirin; divê heta ku nivîsandina domdar li qata depokirina objeyan biqede û piştrastkirin were wergirtin, ji xerîkar re encama pejirandina serkeftî venegerin.

  Di komeke bi çend têgehan de, log bi rêya depokirina zêde ya çend makîneyan li ser dîskê tên parastin; heta ku xerîkar peyama `COMMIT` a serkeftî werbigire, heta heke têgeha hesabkirinê di mîlîçirkeya din de elektrîkê winda bike jî, daneyên pejirandî qet winda nabin (sifir windahî); daneyên danûstandinê yên nehatine pejirandin jî piştî vegerandina ji kêşeyê bi xweber tên vegerandin.

  Motora bingehîn a nirx-kefî herwiha moda depokirina koma asînkron a vebijarkî dihêle, ji bo senaryoyên kaxezê yên ku dikarin windahîya daneyan di demeke pir kurt de tolerans bikin û xwestina herî bilind a derbasbûnê pê bixin, li gorî hewcedariyê bê hilbijartin; lê daneyên danûstandinê yên standard ên SQLê bi xwerû bi awayekî hişk depokirina hevaheng garantî dikin.

## Pêkanîna daneyên danûstandinê yên belavkirî

- Bê navenda demdanînê û snapşotên bi çend guhertoyan:

  AnyDB bi servereke serbixwe ya navendî ya demdanînê ve girêdayî nîne; bi vî awayî astengiya yekxalî ya navendê û gera zêde ya wergirtina demjimêrê di navbera têgehan de tên dûr xistin.

  Her têgeh bi karanîna demjimêra lojîkî ya tevlihev (HLC) demjimêrên guhertoyê yên giştî û bi awayekî yekalî zêde dibe çêdike; hemû daneyan bi kef û demjimêra demê di çend guhertoyan de tên parastin, daxwazên xwendinê rasterast guhertoya snapşotê ya têkildar dixwînin, xwendin û nivîsandina hev asteng nake.

- Tampona nivîsandina cihî û xalên parastinê yên sivik:

  Guhertinên di dema pêkanîna daneyên danûstandinê de pêşî di qata serxweş a cihî de tên tamponkirin; berî pejirandinê depokirina bingehîn qirêj nake.

  `SAVEPOINT`ên navîn û vegerandina cihî tenê kefên ku wê daneyên danûstandinê ya binçîkê xwe çêkirine vegerînin; lêçûn bi qasî guhertinên wê binçîkê ve rasterast e, ji bo lojîkên karsaziyê yên tevlihev û rêvebirina kêşeyan guncaw e.

- Rêya bilez a bê-hevahengkirinê ji bo yek parçe:

  Piraniya daneyên danûstandinê yên di nav yek bingeha daneyan an yek parçeyê de ne hewce ne ku pêvajoya dijwar a pejirandina du-qatî dest pê bikin.

  Heke di dema pejirandinê de hemû guhertin di heman parçeyê de bin, motor rasterast di nav parçeyê de li pey hev nakokiyên nivîsandînê û şertên pêşîn kontrol dike; bi yek nivîsandina logê ya hevaheng a koma pejirandinê, ew bi awayekî atomî derdikeve meriyetê, bêyî tomarên rewşa daneyên danûstandinê yên zêde û bêyî lêçûna hevahengkirina di navbera têgehan de.

- Pejirandina du-qatî li gorî hewcedariyê ji bo çend parçe:

  Dema ku daneyek danûstandinê di heman demê de çend parçeyan diguherîne, bi xweber bilind dibe û dibe pejirandina du-qatî ku kefa sereke wek xalê yekane yê pejirandina atomî bi kar tîne:

  Qata yekem (amadekirin): bi awayekî hevdem li hemû parçeyên beşdar qeflên niyeta domdar tên nivîsandin (cihê kefa sereke û dema derbasbûnê tên tomar kirin) û tomarên li bendê tên nivîsandin û bi awayekî hevaheng li ser dîskê tên depokirin; heke parçeyek nakokiyek bibîne, yekser pêvajoyê rawestîne û qeflên niyeta jêbirî paqij dike.

  Qata duyem (pejirandina atomî ya kefa sereke): rewşa pejirandî û demjimêra pejirandinê li parçeya ku kefa sereke lê ye tên nivîsandin û bi awayekî hevaheng li ser dîskê tên depokirin. Piştî ku ev gav bi serkeftî biqedîne, daneyên danûstandinê yên belavkirî bi tevahî bi awayekî atomî derdikeve meriyetê; heta heke têgeha hevahengker di wê gavê de hilweşe jî, daxwazên paşê ku qeflên niyeta mamde dibînin, bi xweber rewşa kefa sereke dipirsin, pejirandinê berdewam dikin an jî qeflên derbasbûyî paqij dikin.

  Qata sêyem (derketina meriyetê ji parçeyên alîgir): bi awayekî hevdem qeflên niyeta parçeyên din ên beşdar vediguherîne guhertoyên daneyên fermî û tomarên qeflê paqij dike.

- Asta tam a veqetandinê û qeflên rêzên pesîmîstîk:

  Bi xwerû piştgirî dide standardên PostgreSQLê yên `READ COMMITTED` (bi xwerû, her daxwaz snapşotê herî nû yê pejirandî dixwîne), `REPEATABLE READ` (veqetandina snapşotê di asta daneyên danûstandinê de) û `SERIALIZABLE` ya belavkirî (di dema pejirandinê de koma xwendinê û serdema pêşgotinan kontrol dike, ji nivîsandina alîgir dûr digire).

  Herwiha piştgirî dide qeflên rêzên pesîmîstîk ên `SELECT ... FOR UPDATE` û `FOR SHARE`; di rewşên ku rêzên germ bi pêşbaziyek bilind tên nûkirin de, rasterast li rêzê qefl tên danîn, ji vegerandina vala ya hewldanên optimîstîk dûr dike.

## Bingehên daneyan û tabloyên bêdawî

Di PostgreSQLê ya bingehîn de, her car ku bingeha daneyan an tabloyek tê avakirin, divê di pergala dosiyan de peldankehek nû, çend dosyeyên fizîkî bên afirandin û peldankeke sîstemê bên kopîkirin; ev yek çend MB cihê dîskê, bîranîna herdemî ya girîng û desteyên dosiyan digire, û heke bi hezaran bên afirandin, têgehê dixe bin barê giran.

Di AnyDBê de, her rêxistin, bingeha daneyan û tablo tenê pêşgirên hejmarî yên sivik di nav qada kefên rêkûpêk û yekgirtî de ne; hemû daneyên rêzan, indeks û peldankeke sîstemê bi kodkirina yekgirtî ya nirx-kefî tên parastin.

Avakirina bingeha daneyan û tabloyan ne dosyeyên fizîkî diafirîne, ne jî pêvajoyên serbixwe an komeleyên bîranînê yên sabît veqetîne: avakirina rêxistineke vala an bingeha daneyan a vala tenê nêzîkî 1 KB metadaneyan li ser dîskê zêde dike; avakirina tabloyeke vala tenê çend sed byte metadaneyên avahiya tabloyê zêde dike.

Metadaneyên dema xebitandinê û blokkên daneyan li gorî hewcedariyê tên barkirin û dema vala bin bi xweber tên derxistin. Heta heke di komekê de bi milyonên bingehên daneyan û tabloyên ku ji aliyê ajanên zîrek ve hatine afirandin û demeke dirêj bêkar mane hebin, dema ku daxwaz tune be lêçûna bîranînê hema bêje sifir e; dema daxwaz hebe jî yekser bersiv didin, û di dema zêdebûna karsaziyê de heman mekanîzmaya parçeyên bingehîn bi xweber berfirehkirina asoyî pêk tîne.

## Plana dûr

Di pêşerojê de, li ser heman bingehê piştgirî ji bo protokolên Valkey, MariaDB û Oracle jî dê were berfirehkirin.

Ev ne tenê têxistina çend bingehên daneyan di heman pêvajoyê de ye, lê ji sêwirana bingehîn a veqetandî tê:

- Veqetandina protokol û pêkanîna depokirinê:

  Depokirina objeyan, daneyên danûstandinê yên belavkirî yên nirx-kefî, indeks, lêgerîna tevahî ya gotaran, herwiha plan û pêkînerên giştî yên daxwazên SQLê, hemû ji protokolên taybet ên bingehên daneyan hatine veqetandin.

  Ji bo têxistina protokoleke nû ya bingeha daneyan, tenê divê adaptasyona protokola torê û şêwaza zimanî were pêkanîn; paşê dikare rasterast ji navoka depokirin û pêkanînê ya ceribandî sûd werbigire.

- Veqetandina yekgirtî ya pir-xwedî û qada kef:

  Guhdarîkirina torê, veqetandina rêxistanan, kontrolkirina destûran û pîvandina bikaranîna di dema rastîn de ji destpêka sêwiranê ve li gorî cureyê motorê hatine abstraktkirin; protokolên cuda daneyên xwe li gorî pêşgirên cuda yên qada kef diparêzin û yekî din asteng nake.

  Di pêşerojê de, dema ku çend protokolên bingehên daneyan bên bikaranîn, hîn jî tenê hewce ye ku heman komeka depokirinê û pergala xebitandin û lênihêrînê were parastin; ne hewce ye ku ji bo her bingeha daneyan bi serbixwe bên bicihkirin û backupkirin.

## Gava din

- [Dema xebitandina fonksiyonan û xizmetên berfirehkirinê](./runtime.md): agahdarî li ser fonksiyonên bê-server di heman pêvajoyê de, peywirên demkî û altyapîya paşxaneya malperan.
- [Vebijarkirina PostgreSQLê û destûr](../pg/provision.md): rêxistin, bingehên daneyan, rolan biafirînin û berfirehkirinên hundirîn çalak bikin.
- [Girêdan û bikaranîna rojane](../pg/usage.md): `psql`, ajokarên ziman, lêgerîna vektorî, peywirên demkî û pirsên faturayê bi kar bînin.
- [Komeka serhêl](../deploy/cluster.md): komeke bi sê têgehan a bi berxwedana bilind an komeke bi veqetandina hesabkirin û depokirinê bicih bikin.
