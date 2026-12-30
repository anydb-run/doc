<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Ji bo ceribandina AnyDB, bixwazeke daneygehê belavkirî, bitikîne" />
    </picture>
  </a>
</p>

# AnyDB

Di serdema jîratiya çêkirî de, bikarhênerên sereke yên daneygehan ji mirovan ber bi ajanên jîr ve diguhere.

Bi danûstandineke yekane, erkeke yekane an jî çêkirineke sepanê, daneygeh her dem û li her derê tê afirandin û berdewam mezin dibe.

Ev modela nû ya daneygehên bêdawî, rasterast sînorên avahiya daneygehên kevneşopî dişikîne:

- Hejmareke daneygehên biçûk ên ku nayê ragirtin:

  Daneygehên kevneşopî li gorî her instancekê pêvajoyan, bîra parvekirî û komeke girêdanan veqetînin; heta dema ku vala dixebitin jî bîreke mezin digirin.

  Li hember daneygehên biçûk ên bêdawî ku her dem tên afirandin û demeke dirêj di bêçalakî de dimînin, ne alav û ne jî hesab dikarin lêçûnan bihewînin.

- Teqlîqa xebitandin û lênihêrînê bilind e:

  Bi kêmbûna berdewam a lêçûnên pêşxistinê re, «bi gotineke yekane malperekê çêkirin» bûyî tiştekî asayî.

  Amadekirina hawîrdorê û mîhengkirina mifteyên veşartî ji bo ajanên jîr, niha bûye lêçûneke nû ya xebitandin û lênihêrînê.

  Daneygeh, depokirina objeyan, navên domainan, sertîfîka, e-name û karên demkî, û hwd. û hwd.

  Her komeke xizmetan bi serê xwe dixebite, ji ber vê yekê lêçûnên lênihêrînê bilind in.

- Şansek berfirehkirinê sînordar e:

  Çareseriyên wekî [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/), ku li ser SQLite û depokirina objeyan hatine avakirin, herçiqas destpêkeke sivik pêşkêş bikin jî, sînorê kapasîteya her daneygehekê tenê 10 GB e û nivîsandin jî ji ber rêzkirina yek-xalî sînordar e.

  Gava ku trafîk û daneyên sepanekê ku bi hêsanî hatiye afirandin ji nişka ve zêde bibin, ew ê pir zû bigihîje sînorên avahiyê yên kapasîte û kapasîteya derbasbûnê.

Serdema nû avahiyeke nû dixwaze.

AnyDB ji bo vê yekê hatiye afirandin û ji sifirê bi Rust hatiye avakirin.

## Avahiya teknîkî

AnyDB = depokirina objeyan + daneygeh + demjimêra fonksiyonên bêserver + karên demkî + servera e-nameyê + serlêdana xweber a sertîfîkayan + şîfrekirina navên domainan + …

### Qata depokirina objeyan

Qata depokirina objeyan bingeha domdar a tevahiya pergalê ye. Ew sêwirana girêdanên hevber bi kar tîne, bêyî pêdiviya bi xizmetên derve dikare lihevhatinê ava bike, daneyan li ser bingeha kodên sererastkirinê û kompresyona şeffaf a qatî depokirê û berfirehkirina germ a serhêl piştgirî dike.

#### Lihevhatina bi protokola S3 re

- Navgîniya standard ji bo bikaranînê yekser amade ye:

  Bi awayekî xwezayî bi protokola S3 re lihevhatî ye û piştgirî dide pejirandina bi îmze, barkirina parçeyî, kontrola guhertoyan, şîfrekirina aliyê serverê, polîtîkayên aksesê, mîhengên CORS û paqijkirina xweber a demkurtkirî.

  Kliyan û amûrên heyî yên S3 ji bo gelek zimanên bernamekirinê bêyî guhertin dikarin rasterast bên girêdan.

- Optîmîzasyona yekgirtî ji bo objeyên mezin û biçûk:

  Objeyên biçûk berî nivîsandinê bi xweber tên pakêtkirin û yekxistin, da ku hejmareke mezin a pelên biçûk indeksê neperçiqînin; ji bo objeyên mezin xwendin û nivîsandina herikbar tê bikaranîn û pel bi tevahî di bîrê de nayê depokirin.

  Metadataya baldanên depokirinê û objeyan qata nirx-keşê ya belavkirî ji nû ve bi kar tîne, lê blokkên daneyên rastîn rasterast diçin qata depokirina objeyan.

#### Depokirina bi kodên sererastkirinê

- Mîhengkirina nerm li gorî mezinahiya komê:

  Kodên sererastkirinê daneyekê dabeşî `K` blokkên daneyan dikin, paşê `M` blokkên kontrolê hesab dikin; bi giştî `K+M` parçe tên çêkirin û li ser girêdan an dîskên cuda tên belavkirin.

  Çi blokkên daneyan çi jî blokkên kontrolê xirab bibin, heya ku di heman demê de ji `M` parçeyan zêdetir xirab nebin, daneyên orîjînal dikarin bi `K` parçeyên mayî bi tevahî bên hesabkirin.

  Mînakî, di modela `2+1` de bi giştî 3 parçe hene; heke her 1 parçe xirab bibe, 2 parçeyên mayî dikarin daneyan vegerînin; di modela `4+2` de bi giştî 6 parçe hene, heta heke 2 parçe di heman demê de xirab bibin jî daneyan bi tevahî dikarin bên vegerandin.

  Di dîskeke tenê de, nivîsandina rasterast a standard (`1+0`) bêyî zêdekirina zêdeyî tê bikaranîn.

  Her çiqas hejmara girêdanên komê zêdetir be, ewqas blokkên kontrolê dikarin li ser blokkên daneyên zêdetir bên belavkirin û lêçûna depokirina bikêr a her yekeyê kêm dibe.

  Di komeke biçûk a 3 girêdanan de dikare modela `2+1` bê mîhengkirin; tenê 1,5 qat cih pêwîst e, ku ji sê kopiyên dubarekirî 50% kêmtir cihê dîskê digire. Di 6 dîsk an zêdetir de dikare modela `4+2` bê mîhengkirin; bi heman 1,5 qat cihê dikare di heman demê de xirabûna du dîskan tolerans bike. Di komên mezin ên 10 dîsk an zêdetir de dikare modela `8+2` an `16+4` bê mîhengkirin; tenê 1,25 qat cih pêwîst e, ku ji sê kopiyên dubarekirî zêdetirî 58% cihê dîskê diparêze.

- Derbaskirina dîskên hêdî û xwendina hevdem:

  Pergal bi awayekî demkî rewşa tenduristiya her dîskê dişopîne û dema dîskeke hêdî an xirab dibe, ew bi xweber derbas dike.

  Dema xwendinê, daneyan ji gelek dîskan bi awayekî hevdem tên kişandin; gava `K` parçe tên berhevkirin, daneyên temam yekser tên vegerandin û bersivdana giştî ji aliyê dîskeke tenê ya hêdî ve nayê hêdîkirin.

- Xweberxweşkirina paşxaneyê û derbaskirina rê:

  Di paşxaneyê de bi awayekî rêkûpêk parçeyên daneyên xirab an winda tên kontrolkirin û sererastkirin.

  Dema ku xwendin û nivîsandina serhêl giran e, karên xweberxweşkirinê bi xweber hêdî dibin û rê didin karên bazirganî, da ku banda xizmetan neqetin.

#### Kompresyona şeffaf a qatî

- Kompresyona qatî ji bo daneyên germ û sar:

  Di qata binîn de `mzstd` (Zstandard) û LZ4, ku bi Rustê tenê hatine pêkanîn, hatine yekxistin.

  Daneyên germ ji bo parastina derengmayînê bi kompresyona pir bilez tên kompreskirin; daneyên germ-sar bi `mzstd` ya bi rêjeya bilind a kompresyonê tên kompreskirin û dikare fermanên parvekirî bi kar bîne. Ji bo daneyên asayî yên wekî tomarên daneygehan, JSON, logan û nivîsan, bi gelemperî 50% heta 75% cih din jî tê parastin.

- Derbaskirina xweber a daneyên ku nayên kompreskirin:

  Formatên berê hatine kompreskirin wekî JPEG, PNG, WebP, MP4 û GZIP, herwiha daneyên şîfrekirî yên bi entropiya bilind, bi xweber tên naskirin. Heke kompresyon nebe, daneyan bi awayê xwe asayî tên nivîsandin da ku CPU vala neçê; dema qezencê kompresyonê pir kêm be jî, daneyên orîjînal bi xweber tên depokirin.

- Kêmkirina lêçûnan bi awayekî koma:

  Bi hevkariya kodên sererastkirinê û kompresyona şeffaf, li gorî çareseriya kevneşopî ya sê kopiyên dubarekirî û nekompreskirî, cihê dîskê yê daneyên asayî yên nivîsî û avakirî bi gelemperî dikare were daketin çarem an heştem be.

#### Berfirehkirina germ a serhêl û derxistina bi rêkûpêk ji xizmetê

- Nûkirina serhêl a baldanên depokirinê (mînakî, ji `2+1` ber bi `8+2` ve):

  Di baldanên depokirinê yên heyî de `K+M` parçe li ser dîskê hatine qefilkirin; ji bo berfirehkirinê ne hewce ye ku dîskên kevn were hilweşandin û daney ji nû ve bên hesabkirin.

  Piştî mezinakirina komê ji mezinahiyeke biçûk ve, tenê pêwîst e ku makîneyên nû li gorî rêjeyeke firehtir û cihparêztir (mînakî `8+2`) bên komkirin û bibin baldaneke nû. Piştî ku pergal kontrola pêşîn hemû girêdanên nû serhêl, hejmara dîskan li hev tê û tu nakokiya adresan tune, ew dikarin bi awayekî atomî bên serhêlkirin; tevahiya pêvajoyê bêyî rawestandina xizmetê pêk tê.

  Her girêdan di paşxaneyê de berdewam guhertinên topolojiya komê dişopîne; dema girêdan tên zêdekirin an rakirin, an jî adres tên guhertin, girêdan bi xweber û germ tên nûkirin û ne hewce ye ku xizmet ji nû ve were destpêkirin.

- Arastekirina daneyên nû li gorî giraniyê:

  Her baldan dikare giraniya xwe ya nivîsandinê bi serbixwe mîheng bike. Piştî serhêlkirina baldaneke nû, gava giranî bilind bê kirin, daneyên nû bi xweber ber bi baldaneke nû ya cihparêztir ve tên arastekirin, lê daneyên kevn di baldana kevn de dimînin û bi awayê asayî tên xwendin.

- Valakirina baldanên kevn bi rêjeya sînordarkirî û derxistina ewle ji xizmetê:

  Dema ku baldaneke kevn a `2+1` tê derxistin an jî makîneyên kevn tên rakirin, giraniya baldana kevn tê danîn 0 û ew dikeve rewşa valakirinê.

  Di paşxaneyê de daneyên kevn bi rêjeya sînordarkirî tên veguhastin bo baldaneke nû; veguhastina ji cihê rawestiyayî û kontrolkirina naverokê tê piştgirîkirin. Piştî guhertina indeksê, daneyên kevn tên jêbirin; heke nivîsandina hevdem hebe, veguhastin bi xweber xwe dûr dixe. Piştî valakirinê, baldana kevn dikare bi ewlehî ji xizmetê bê derxistin an makîneyên kevn bên vegerandin.

#### Protokolê lihevhatinê û arastekirina yekreng

- Lihevhatina şahidî ya QuePaxa:

  Bi [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) ya ku bi xwe hatiye pêşxistin, endamên komê, xwedîtiya parçeyan û guhertina sereke-alternatîf tên rêvebirin; pêwîstî bi komeke serbixwe ya metadatayê tune ye.

  Di rewşa asayî de, tenê yek gera têkiliya torê tê xwestin da ku pejirandina radestkirinê bê piştrastkirin; dema torê hejîne an girêdan xirab bibin, pergal bi xweber diguhere û lihevhatinê ji nû ve ava dike, da ku parçebûna mêjî pêk neyê.

- Arastekirina yekreng a MementoHash:

  Bi [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) re, parçe bi awayekî wekhev li ser hemû girêdanan tên nexşandin; ne hewce ye ku çerxeke giran a girêdanên virtual bê lênihêrîn.

  Dema girêdan tên zêdekirin an ji xizmetê tên derxistin, tenê ew beşa biçûk a daneyan ku bandor lê kiriye tê veguhastin; ji ber vê yekê, berfirehkirin ne dibe sedema veguhastina mezin a daneyan li seranserê torê.

#### Peldanka herêmî û nivîsandina rasterast a dîskên Linuxê yên bareng

Ji bo pêşxistin û bicihkirinên sivik, peldankên herêmî rasterast tên xwendin û nivîsandin; amûr ji bo bikaranînê yekser amade ye.

Klastera hilberîna Linuxê dikare rasterast dîskên bare bigire û ji bo kêmkirina lêçûnên zêde ji pergala pelan derbas bibe.

### Qata bingeha daneyên têkildar

Li ser qata depokirina objeyan, bingeha daneyên têkildar a belavkirî ya bi awayekî xwemalî bi PostgreSQL re lihevhatî ava bikin, ku hem sivikbûna li ser yek makîneyê û hem jî kapasîteya berfirehkirina asoyî peyda dike.

#### Lihevhatî bi PostgreSQL re

- Lihevhatina protokola xwemalî û ekosîstemê:

  Bi awayekî rasterast bi protokola xêza PostgreSQL re lihevhatî ye; dikare bi `psql` û driverên heyî yên zimanên cuda bêkêmasî were girêdan, bêyî ku koda karûbarê were guhertin.

  Piştgirî dide transaksonên temam, başkirina pirsan, guhertina tabloyan serhêl û kopîkirina mentiqî; ji bilî ku wekî bingeha sereke ya serbixwe bixebite, dikare herwiha ji herikîna kopîkirina mentiqî ya PostgreSQL-a heyî jî wekî abone bibe, ji bo yedekgirtinê, parvekirina tenê-xwendinê an veguhastina nerm.

- Pêvekên hundirîn ên amade ji bo bikaranînê:

  Me pêvekên PostgreSQL ên jêrîn ên gelemperî bi Rust ji nû ve nivîsandin û rasterast di nav motorê de bicih kirine; ne hewce ye ku pirtûkxaneyên dînamîk ên derveyî bên sazkirin, tenê `CREATE EXTENSION` pêk bînin da ku wan çalak bikin:

  - [pgvector](https://github.com/pgvector/pgvector): Depokirina vektoran û lêgerîna mîqdarên wekhev, ji bo bîra ajanên jîr û lêgerîna semantîk.
  - [pg_cron](https://github.com/citusdata/pg_cron): Karên demkî yên hundirîn ên bingeha daneyan, ku bi zimanê standard ê Cronê SQLê bi awayekî demkî pêk tînin.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Hevberdana nivîsê ya nezelal û lêgerîna mîqdarên wekhev li ser bingeha trigraman.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Fonksiyonên gelemperî yên şîfrekirin û şîfreşikandinê, wekî hashkirin, şîfrekirin û kurtasên şîfreyê.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Çêkirina UUID-yên yekta yên gerdûnî bi gelek formên standard.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Tîpa rêzikê ya ku mezin û biçûkbûna tîpan paşguh dike; bi gelemperî ji bo e-name û navên bikarhêner tê bikaranîn.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Nîşanên aksanê yên tîpên gelek zimanî radike, da ku lêgerîna yekgirtî hêsan bibe.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Mesafeya edîtorî û nêzîkatiya dengî ya rêzikan hesab dike.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Komeke sivik a cotên mifte-nirx di hundirê yek stûnê de depok dike.

  Herwiha, motor bi awayekî xwemalî piştgirî dide lêgerîna tevahî ya nivîsên bi Çînî û gelek zimanên din; herwiha qateke lihevhatinê ya pêşvebirinên C-yê peyda dike, da ku pêvekên PostgreSQL ên derveyî li gorî pêdiviyê bên barkirin.

#### Motoreke mifte-nirxî ya li ser depokirina objeyan ava bûye

- Motoreke belavkirî ya ji bo depokirina objeyan (referans: [SlateDB](https://github.com/slatedb/slatedb)):

  Bingeha daneyên kevneşopî tablo û indeksan rasterast dike komeke pelên herêmî; ji ber kapasîteya yek makîneyê û hejmara destkeftiyên pelan sînordar e.

  AnyDB, bi şopandina ramana [SlateDB](https://github.com/slatedb/slatedb), motoreke LSM ya belavkirî rasterast li ser qata depokirina objeyan ava dike: nivîsandin pêşî dikeve nav tomarkirina pêşnûmayî; piştî ku daneyan li ser dîskê tên nivîsandin, pelên daneyên rêzkirî yên neguherbar û lîsteya guhertoyan pêk tên, û hemû li ser qata depokirina objeyan tên parastin.

  Li gorî bingeha daneyên belavkirî yên kevneşopî yên sê-kopyayî (ku daneyan sê caran diparêze û her sê kopyayan bi awayekî dubare yek dike), bicihkirina rasterast li ser qata depokirina objeyan bi xwezayî avantajên kodên sererastkirinê û kompresyona zelal bi xwe re tîne; cihê dîskê bi zêdetirî nîvê kêm dike û herwiha xerckirina zêde ya nivîsandinê û hêza hesabkirinê ya ji ber yekkirina dubare ya kopyayên pirjimar radike.

  Yekkirina pelên daneyan û paqijkirina bermahiyên di paşperdeyê de tenê carekê pêk tê; herwiha dikare ji bo pêvajoyên serbixwe yên `anydb-compactd` were parvekirin û li ser makîneyên erzan bê bicihkirin, da ku bi awayekî asînkron bê pêkanîn û CPU û bandwidtha dîskê ya pirsên serhêl negire.

- Yekkirina depokirina objeyan û motoreke bingeha daneyan lêçûna gaziyên dûr radike:

  Di çareseriyên gelemperî yên bazirganî yên «bingeha daneyan + depokirina objeyan a ewrî» de, her car ku tomarkirina logan tê kirin an daneyên sar vedigere, divê bi rêya HTTPS gaziyên xizmeta S3 ya derveyî bên kirin; piştî analîza navê domînê, destpêkirina şîfrekirinê, piştrastkirina îmzeyê û derbasandina ji aliyê dergehê ve, her daxwazek bi gelemperî 10 heta 50 mîlîçirkeyan digire, û dawiya dirêj dikare bigihîje 50 heta 150 mîlîçirkeyan an zêdetir; nivîsandina bi frekansa bilind jî hesabên gaziyên API-yê yên berbiçav çêdike.

  AnyDB depokirina objeyan û motoreke bingeha daneyan di nav pergaleke yekgirtî de bi hev re dike û bi temamî rêya dergehê S3 ya derveyî derbas dike:

  Li ser yek makîneyê an girêkên ku hesabkirin û depokirinê bi hev re dikin, motoreke bingeha daneyan di heman pêvajoyê de rasterast qata depokirina objeyan gazî dike; bêyî lêçûna rêzkirina torê, rasterast xwendin û nivîsandina NVMe ya herêmî bi kar tîne, û her gera vegerê di asta 0.1 heta 0.5 mîlîçirkeyan de ye.

  Di komeke pir-girêkî de, heta dema ku xwendin û nivîsandin di navbera makîneyan de pêk tê, girêk bi rêya girêdanên dirêj ên binary yên QUIC ên sivik rasterast bi hev re têkilî daynin (di tora hundirîn de bi awayekî standard veguhastina rasterast a bêşîfrekirin bi piştrastkirina CRC32C re tê bikaranîn; li ser tora giştî, şîfrekirin û piştrastkirina TLS-a dualî li gorî pêdiviyê tê çalak kirin); di tora herêmî de gera vegerê bi gelemperî 0.5 heta 2 mîlîçirkeyan digire.

  Li gorî texmînên giştî, li gorî mîmariya ku depokirina objeyan a ewrî ya derveyî bi kar tîne, AnyDB di her du rêyên sereke yên tomarkirina yekgirtî ya logên transaksonan û vegerandina daneyên sar ji bo pirsên sar de, derengiyê bi gelemperî 10 heta 50 caran kêm dike (ji çend deh mîlîçirkeyan dadike asta bin-mîlîçirkeyan an 1 heta 2 mîlîçirkeyan), û di heman demê de hemû lêçûnên daxwazê yên depokirina objeyan a derveyî radike.

  Di ceribandina standard a YCSB ya 8-hesabkerî de, derengiya navîn a pirsên xalî yên SQLê bi awayekî serhêl bi temamî nêzî 0.13 mîlîçirkeyan bû; di barê tevlihev ê xwendin û nivîsandinê de derengiya navîn nêzî 0.86 mîlîçirkeyan bû, û bersiva giştî nêzî asta bingeha daneyan a herêmî bû.

#### Kêşeya tevlihev a du-qatî û xwendina sar li gorî pêdiviyê

- Kêşeya tevlihev a du-qatî ya ji bîr û dîska herêmî (referans: [foyer](https://github.com/foyer-rs/foyer)):

  Ji bo ku hem lêçûna kêm û kapasîteya bêdawî ya depokirina objeyan, hem jî derengiya kêm a bingeha daneyan a herêmî bi dest bixe, motorê bi şopandina [foyer](https://github.com/foyer-rs/foyer) kêşeyeke tevlihev a du-qatî ya bêqefl ji bo her hesabkerî pêk anî.

  Qata yekem kêşeya `S3-FIFO` ya di bîrê de bi kar tîne; qata duyem kêşeya herêmî ya dîska NVMe bi kar tîne, û bi fîltreya frekansê tenê blokkên daneyên germ ên ku dubare tên gihîştin dikevin dîskê, da ku skanên tabloyên mezin ên carinan kêşeya germ vala nekin.

  Daxwazên gihîştina daneyan ên hevdem ji bo heman blokkê bi awayekî xweber tên yekkirin û ji dubarebûnê tên paqijkirin, da ku têkçûna blokkên germ bibe sedema hilweşîna kêşeyê.

- Xwendina sar a hûrgulî li gorî pêdiviyê:

  Dema ku pirsên sar di kêşeyê de tune ne, ne hewce ye ku hemû pelê daneyan were daxistin.

  Ji bo pirsên xalî, daneyan bi awayekî rast li gorî blokkên daneyan ên standard ên 16 KB (ku dikarin ji 4 KB heta 64 KB bên ayarkirin) tên kişandin; dema ku cara yekem dawiya pelê sar tê xwendin, indeks û fîlter bi carekê bi blokkên 64 KB tên vegerandin.

  Gera mezinê blokên li dora hev bi awayê bixweber dîndina jihev-doza heta 1 MB bi hev re yek dike; hem dûrxistina destpêka sar û hem jî leza rêkûpêkê di bermeda xwe de digire.

#### Bê-rewşîya Hesabkirinê û Temîna Domandina

- Qatê hesabkirinê bê-rewş e; her dem mezinbûn û biçûkbûn pêkan e, bê barê qutbûnê:

  Derbasa SQL a berserbarîya girêdan û çalakirinêya pirsan bi temamî bê-rewş e; tu daneyên dom ne li cihê xwe dihêlin, bi gorî qeremî her dem node zêde kirin an kêmkirin pêkan e.

  Nodeyên hesabkirina key-value yên ku xwendin û nivîsina parçeyan ser barê xwe digrin wek hev li diskê cihî ne bawermend in: bufferê nivîsina bîranînê û cacheyên du-qatî tenê qatên lezandina bêhêvî ne; node tenê bi serbestiya mudatdar xizmetê parçeyan dike.

  Heke nodeyek hesabkirinê bi şaşî biçe qut, bêkirin an rasterast ji servîsê bêt, tu xilasbûna destî an kopiyakirina diskê cihî pêwîst nîne.

  Piştî mudata nodeyê kevn bêt (bi domahî 15 çiryek, bi awayê xwestinê guherîbar e) an jî ji bo derbirîna bi awayê çalak, nodeyên din ên nav komê bi awayê bixweber parçeyê derdixin ser: pêşî jimara epoch li qata domandina objeyan bi awayê atomîk zêde dike û barîk (fence) rûxandin, rasterast nivîsbarên dereng bimaye ji nodeyê kevn red dike ji bo pêşîgirtina split-brain; paşê rêzeya nûjen ji domandina objeyan dixwîne û logên nehatî qertkirin (flush) dubare çalak dike, bi vî awayî xizmetê bi lez vegerîne.

- Temîna domandina (sifir windahî ji bo karûbarên hatine komkirin):

  Hemû komkirina karûbarên di bingeha daneyên têkildar de — ne tenê parçeyek, ne tenê pir-parçe — bi awayê zor derbasî rêya komkirina komekî heman-kat (synchronous group commit) dibe: logên pêş-nivîs ên carinan karûbar bi hev re komekî bûn, divê biguherin ku nivîsbarî domandina objeyan bêt û piştrastbûn hatî wergirtin, paşê serkeftina komkirinê xebatkar (client) vegere.

  Di komê pir-node de, log ji bin-komê pir-maşîne ve bi awayê domdar têne nivîsandin; heke xebatkar `COMMIT`-ê serkeftî bibîne, her çend nodeyê hesabkirinê di çiryekeyê paş de biçe qut jî, daneyên hatiye komkirin tu caran nayên windakirin (sifir windahî), karûbarên nehatî komkirin jî piştî vegerîna ji qetîmê bi awayê bixweber vedigerin paş (rollback).

  Bingekeya key-value ya bingehîn jî moda nivîsbarîya bixebat (async) a komekî wek vebijarkekê dihêle, ji bo rewşên cache-yên ku windahiya daneyan di pencereyeke pir kurt de qebûl dikin û leza herî zêde digerin; lê karûbarên SQL ên standard bi domahî temîna nivîsbarîya heman-kat (sync) peyda dikin.

#### Çalakkirina Karûbarên Belavbûyî

- Bê saeciya navendî û nûşîna pir-hejmarî:

  AnyDB li ser servera navendî ya saecî ya serbixwe ne girêdayî ye, wekî wiha bûxta tenê-yek a navendî û çalakiya zêde ya wergirtina saetnîşanê di navbera nodeyan de ji derê diguherîne.

  Her node saeta lojîkî tevlihev (HLC) bikar tîne ji bo çêkirina saetnîşanên nûşînê yên global monoton zêde; hemû daneyan bi awayê pir-hejmarî li gorî key + saetnîşan têne domandin, daxwazên xwendinê rasterast nûşîya têkildar dixwînin, xwendin û nivîs jî yekî din ne asteng dike.

- Bufferê nivîsina cihî û savepointa sivik:

  Guherînên di dema çalakirina karûbarê de pêşî li ser qata qovera cihî (local overlay) têne bufferkirin, berî komkirinê bingeha daneyan bi xwemî kirin nake.

  `SAVEPOINT`-ên navxweyî û rollbackê herêmî tenê keyên ku ew karûbarê nav-xwe guherandî vedigerîne; bar bi hejmara guherînên karûbarê nav-xwe re hevrêje, guncaw e ji bo lojîka karûbarên tevlihev û birîndariya qetîman.

- Rêya zû ya bê-hevbeşbûnê ya parçeyek tenê:

  Zêdetirî piraniya karûbarên databasyekî tenê an parçeyekî tenê pêdivî bi destpêkirina du-qatî komkirina tevlihev nîne.

  Dema komkirinê heke hemû guherîn li heman parçeyê bin, engine rasterast nav parçeyê li gorî rêzê conflictên nivîsînê û pêşmînan kontrol dike, bi yek nivîsbarî heman-kat log-ê tê nivîsandin û bi awayê atomîk derbas dibe; tu wîleya karûbarê zêde nîne, ne jî barê hevbeşbûna nav-nodeyî heye.

- Du-qatî komkirina li ser parçeyên pir li gorî hewlê:

  Heke karûbarek di heman demê de çend parçeyan biguherîne, bi awayê bixweber li ser du-qatî komkirina bi keyê sereke wek xala komkirina atomîk a tenê bilind dibe:

  Qata yekem (Amadebûn): Bi awayê heman-kat li hemû parçeyên beşdar êrîşa bawermend (intention lock, cihê keyê sereke û dema qutbûnê tê tomarkirin) û tomarên belavkirî (pending records) dinivîse bi awayê heman-kat domdar; heke parçeyekî conflictê bibîne, rasterast rawestîne û êrîşên bawermend paşguh bike.

  Qata duyem (Komkirina atomîk a keyê sereke): Li parçeya xwedî keyê sereke rewşa "hatiye komkirin" û saetnîşana komkirinê bi awayê heman-kat dinivîse. Heke ev gava serkeftî be, tevahî karûbarê belavbûyî wek atomîk derbas dibe; her çend nodeyê hevbeşbûnê (coordinator) di vê demê de qute jî, daxwazên paşîn ên ku êrîşên bawermend ên mayî dibînin bi awayê bixweber rewşa keyê sereke dipirsin, komkirinê paşde xînin an jî êrîşên qutbûyî paşguh bikin.

  Qata sêyem (Derbaskirina parçeyên din): Bi awayê heman-kat êrîşên bawermend li parçeyên beşdar ên din dibe nûşîya daneyên resmî û tomarkirina êrîşan tê paşguh kirin.

- Astên veqetandina (isolation) tevahî û locka herêmî ya pesimîst:

  Bi awayê xwezayî standardên PostgreSQL hewl digire: `READ COMMITTED` (bi domahî, her gotinê nûşîya dawî ya hatiye komkirin dixwîne), `REPEATABLE READ` (veqetandina nûşîya asta karûbarê) û `SERIALIZABLE` ya belavbûyî (dema komkirinê komê xwendinê û epochê predicate kontrol dike, ji pêşîgirtina write skew).

  Wek hev `SELECT ... FOR UPDATE` û `FOR SHARE` lockên herêmî yên pesimîst hewl digire; nûvekirinên rêlên pir-guherbar rasterast rêzê digirin û lockê dihundirînin, ji bo pêşîgirtina valakirina bîrxwendinê optimîst.

#### Databas û Tabloyên Bêhejmar

Di PostgreSQL-a xwezayî de, ji bo çêkirina databas an tabela her yek, divê li ser sistema pelan peyveyek nû, çend pelên fîzîkî û tomarkirina sisteman were çêkirin; çend MB disk û bîranîn û desteka pelan a berbiçav dagire, heke hevsû hejaran bên çêkirin, node diçe xwarin.

Di AnyDB de, her rêz (organization), databas û tabela tenê pêşgira jimareyî ya sivik e di navbera rêzeya keyên rêkûpêk de; hemû daneyên rêl, îndex û tomarkirina sisteman bi kodê key-value yekgirtî têne domandin.

Çêkirina databas û tabloyan pelên fîzîkî nake, prosesên serbixwe an qatên bîranînê domdar nede; çêkirina rêz an databasyek vala tenê nêzîkî 1 KB metadata li ser diskê zêde dike; çêkirina tabloyek vala tenê çend sîr (bytes) metadata ya pîvana tabloyê zêde dike.

Metadata û bloka daneyan a dema çalakiyê li gorî hewlê tê barkirin, bi bêkarbûnê bi awayê bixweber tê paşguh kirin. Her çend di komê de milyonan databas û tablo yên ku ji aliyê ajanan ve hatine çêkirin û ji deman ve bi xewê bin, dema tu daxwaz tune be barê bîranînê nêzîkî sifir e, dema daxwaz heye rasterast bersiv dide, dema kar bar bibe heman mîhaneya parçeyan ya bingehîn bi awayê bixweber li alîyan mezin dibe.

#### Plana Dîroka Dûr

Di paş de li ser heman bingehînê hewldana protokolên Valkey, MariaDB û Oracle tê zêdekirin.

Ev ne tenê çend databasan di nav prosesekê de bişûrîne, lê ji veqetandina bingehînê ya hevbeşiyê tê:

- Veqetandina Protokol û Çalakirina Domandina:

  Domandina objeyan, key-value ya karûbarên belavbûyî, îndex, xwendina giştî (full-text search) û planer û çalkerê pirsên SQL-a giştî, hemû ji protokolên wîr (wire) ên databasên taybet veqetandî ne.

  Ji bo girêdana protokolekî databas ê nû, tenê protokolê torê û adaptasyona diyalektêya sîntaksê wergirtin pêwîst e; tenê bingeha domandina û çalakiyê ya piştrastkirî rasterast tê dubare bikaranîn.

- Veqetandina Pir-tenantî ya Yekgirtî û Veqetandina Rêzeya Keyan:

  Gihîştina torê, veqetandina rêzan, kontrola mîhaneyan û pîvaneya heman-kat a karbarî ji destpêka sêwiranê ve li gorî cureyê engine têne veqetandin; protokolên cuda li ser pêşgiriyên rêzeya keyan a serbixwe daneyan dihêlin, yekî din ne asteng dike.

  Dema êvar pir protokola databas werin çalakirin, hîn tenê heman komê domandina û sîstema çalakiyê (operations) hewl digirê; ne pêwîst e ji bo her databasê veqetandî û backupê veqetandî bê çêkirin.

### Qata Runtime a Fonksiyonên Bî-server

Motorê klûb-çav (open-source) Cloudflare [workerd](https://github.com/cloudflare/workerd) wek runtime a fonksiyonên serverless tê yekkirin; piştgiriya çalakkirina rasterast a koda JavaScript û WebAssembly dike, ku ajan û çalakvan karûbarên xweyî rasterast li dora daneyan birîn de çêbikin.

- Girêdana Rasterast a Heman-Proces a Databas, Domandina Objeyan û E-name:

  Fonksiyon di navbera heman sîstema xizmetê ya AnyDB de çalak in; bi girêdanên (bindings) navxweyî rasterast digihîşin databasê rêzê xwe (tenê-xwendin an xwendin-nivîsîn), tenêhûrên domandina objeyan û karûbarên e-nameyê.

  Koda karûbarî nika ne pêwîst e ku rêzgirê girêdanê ya derve û komê kîb (key)ên sîwana sêyemîn bi hev re bişopîne; wekî wiha barê zêde yê derbasbûna gatewayên torê derve jî winda dibe.

  Her wiha bûnyeta birîndariya kîb, `fetch`-a standard û kontrola polîtîkaya tora derve (outbound) peyda dike.

- Weşana Atomîk û Çalakkirina Bûyerên Karûbarî:

  Paka koda bi rêzeya nûşînan bi awayê atomîk tê weşan û guherandin; dema danînê (deploy) mîhengan karê berdewam (scheduled task) bi awayê bixweber hevgirtî dibe.

  Mîhaneya bixebat a bûyerên li ser bingehê karûbarê databas a outbox: dema karûbar li databasê dinivîse, di heman karûbarê de bûyerê çalakîkê tomar dike, ku temîna yeksazîya bermedar a di navbera komkirina daneyan û çalakkirina fonksiyonê de dike; heke navkirin (delivery) bikeve, bi awayê bixweber bi paşveketina exponentîyal dubare tê hewl dan.

- Veqetandina Pir-tenant û Parêza Çavkerî (Resource Guardrails):

  Li ser sandboksa veqetandî ya V8 dixebite, hejmara instanceyên hevdem li gorî navikan kontrol dike û ji bo bîra her instanceyekê (bi awayê standard 64 MB) û dema herî zêde ya her pêvajoyekê (bi awayê standard 30 saniye) sînoran datîne, da ku skriptên anormal nodeyan neparçiqînin.

### Qata peywirên demkî

Qata yekpare ya birêvebirinê ye ku li ser bingeha parkeyî ya key-value ya belavkirî hatiye avakirin; motorêkeke yek hem peywirên demkî yên bingeha daneyan hem jî vekirina demkî ya fonksiyonên bêserver vedihewîne, ji ber vê yekê êdî pêdivî bi bicihkirina pergalêke birêvebirinê ya derveyî tune ye.

- Bi `pg_cron` û birêvebirina di navbera xizmetan de lihevhatî ye:

  Di hundirê bingeha daneyan de bi awayê xwezayî bi `pg_cron` 1.6 re lihevhatî ye; bi SQL-a standardê dikare peywirên demkî yên dubare û peywirên demkî yên carekê bi dest bixe, herwiha dîroka pêvajoyan jî bipirse.

  Heman motorê birêvebirinê dikare li gorî planê rasterast fonksiyonên bêserver an herikînên bûyeran jî bide destpêkirin; ji bo paqijkirina daneyan a bi dem, berhevkirina raporên demkî û vekirina demkî ya ajanên jîr guncaw e.

- Pêşîlêgirtina dubarebûnê ya belavkirî û xweberçareserkirina kêşan:

  Rewşa birêvebirinê li ser parçeyên parkeyî yên key-value ya belavkirî tê parastin; bi parastina serdema parçeyan û kirêkirina peywiran (bi awayê standard 30 saniye) ji bo pejirandina pêvajoyê tê bikaranîn.

  Her peywireke dema wê derbasbûyî di heman xala demê de tenê carekê ji aliyê nodeya serekeya qanûnî ve tê pejirandin; heke nodeya pêvajoyê di nîvê rê de ji kar bisekine, piştî derbasbûna dema kirêkirinê nodeyên din bixweber kar digirin ser xwe, ne peywir tê paşguhkirin û ne jî dubare tê pêvajoyîn.

- Vekirina bi bûyeran û kontrola hevdemiyê:

  Daurê birêvebirinê li gorî dema herî zû ya derbasbûnê bi awayekî rast radizê û vedizê; dema peywireke nû tê nivîsandin an parçe tê guhertin, yekser bersiv dide, da ku pollkirina vala ya pir caran CPU xerç neke. Herwiha hejmareya herî zêde ya hevdemiyê ya her makîneyê tê sînordarkirin, da ku destpêkirina komî nodeyên jêrîn neparçiqîne.

### E-name, sertîfîka û çareserkirina navên domainan

Ji bo senaryoya «bi yek gotinê malbateke temam xebitandin», dema ku bi daxwaz were çalak kirin, altyapîya torê û ragihandinê ya gelemperî ya paşperdeya malbatê temam dike; hemû jî heman depokirinê û pergala destûrên pir-tîrêjî parve dikin:

- Xizmeta e-nameyê: dikare bi daxwaz kapasîteyên wergirtina e-nameyên têketî û şandina e-nameyên derketî çalak bike, herwiha bi fonksiyonên bêserver re ji bo pêvajokirina e-nameyan hevkarî dike.
- Serlêdana xweber a sertîfîkayan: sertîfîkayên TLS ên domainan bi awayekî navendî piştrast dike, diparêze û belav dike, da ku rêvebirina HTTPS ya bi gelek domainan hêsan bike.
- Çareserkirina navên domainan a otorîter: xizmeta navxweyî ya çareserkirina navên domainan a UDP/TCP heye; bi bingeha daneyan û depokirina objeyan re, hostinga malbatê bi yek cihî temam dike.

### Qata rêvebirina pir-tîrêjî

Mekanîzma yekpare ya pir-tîrêjî hemû protokolên di navbera xwe re digire nav xwe, da ku rêxistinên bi hejmareke mezin bikaribin heman komekê bi ewlehî parve bikin.

- Veqetandina sivik:

  Cihê daneyan û destûr li gorî rêxistin û bingeha daneyan tên veqetandin; rêxistinên vala hema bêje tu thread an bîra domdar nagirin.

- Sînorên demê û kotayî:

  Destûr dide sînorên demê yên çar astan—rêxistin, bingeha daneyan, rol û civîn—û kotayiyên çavkaniyên PostgreSQL û S3 bi awayekî yekpare sînordar dike.

- Pîvandina di dema rastîn de:

  Bi awayekî domdar bikaranîna hesabkirinê, xwendin-nivîsandin û depokirinê li gorî rêxistanan tomar dike, da ku rasterast bi hesabkirin û parvekirina lêçûnan re were girêdan.

### Çawa qat bi hev re tên yekxistin

Qatbûn bi wê wateyê nîne ku gelek mikroservîs ji aliyê hev ve daneyan bişînin. AnyDB bi du mekanîzmayan hemû kapasîteyan dike yek tevahiya yekpare.

- Girêdana rasterast di heman pêvajoyê de û guherandina şefaf di navbera nodeyan de:

  Di bicihkirina yek-makîneyî de, qat di heman pêvajoyê de rasterast bi hev re tên gazîkirin, ji ber vê yekê tu lêçûna serialîzekirina torê tune ye.

  Piştî parçekirina li ser gelek makîneyan, heman navgîn bixweber diguhere gazîkirinên torê yên QUIC di navbera nodeyan de (di tora hundirîn de bi awayê standard şîfrekirin tune ye + CRC32C ji bo kêmkirina lêçûnan tê bikaranîn; di navbera torên giştî de şîfrekirin û piştrastkirina TLS ya dualî tê çalak kirin), lê mantiqa asta jorîn bêguher dimîne.

- Kêmkirina bi daxwaz û rêxistina rolan bi rêbaza peldankê:

  Aliyê serverê destûr dide ku modul bi dema derbirînê li gorî daxwaz bên kêmkirin; di dema xebitandinê de tenê pêdivî ye ku pelê `.nt` yê têkildar di peldanka mîhengê de were danîn, da ku rola wê makîneyê were diyarkirin.

  Heman imaj dikare hem wekî nodeyeke yekpare ya hemû-şiyanan were destpêkirin, hem jî were parçekirin û bibe nodeyeke tenê depokirinê, nodeyeke şahidker a konsensûsê, nodeyeke paşperdeyî ya yekxistinê an jî dergehê protokola bê-dewlemend.

## Avantajên mîmariyê

### Mîkro-puansên bi tîrêjiya bilind û lêçûna vala ya pir kêm

- Dengê bingehîn ê pir kêm li ser her navikê:

  Bingehê wê li ser demjimêra xebitandinê ya yek-threadî ya her navikê ya xwe-pêşxistî [hio](https://atomgit.com/anydb/hio) ava bûye; bîra domdar a her navikê ji 64 KB kêmtir e û birêvebirina di nav navikan de bê-qefl e.

  Di berawirdkirina li ser 11 makîneyên rastîn ên çend-platformî û 103 senaryoyên benchmarkê de, li gorî demjimêrên xebitandinê yên asînkron ên Rust ên populer bi navîn ×1.4 bileztir bûye.

- Girêdanên vala yên bi hejmareke mezin hema bêje tu bîr nagirin:

  Li ser Linuxê, pîvandina rastîn nîşan da ku 20,000 girêdanên TCP yên vala tenê 311.2 KiB bîra heapê digirin, ku ji bo her girêdanê 15 byte e (binêre [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Civînên ku demeke dirêj vala dimînin bixweber têne hişkkirin û radizandin, û bîra fizîkî ya vala vedigerînin pergala xebitandinê.

- Mîkro-puansên vala tu pêvajoya domdar nagirin:

  Rêxistin û bingehên daneyan di heman fezaya keyan de bi awayekî sivik tên veqetandin; ji bo bingehên daneyan ên vala pêvajoyên serbixwe an komeleyên bîrê yên sabît nayen veqetandin, ji ber vê yekê yek makîne dikare bingehên daneyan ên gelekî yên radizayî hilgire.

### Kêmkirina mezin a lêçûnên depokirinê

- Kodên sererastkirinê bi kompresyona şefaf re tên komkirin:

  Kodên sererastkirinê berê ji kopiyên sêyane yên kevneşopî 50% heta zêdetir cihê dîskê diparêzin; paşê bi kompresyona şefaf a qatî ya `mzstd` û LZ4 re, cihê rastîn ê daneyên avakirî û nivîsî li ser dîskê dikare bigihîje çaremîn heta heştemîn beşa kopiyên sêyane yên kevneşopî yên nekompreskirî.

- Betalkirina faturayên depokirina objeyan a derveyî:

  Daney rasterast li ser dîskên xwe tên parastin, ji ber vê yekê faturayên daxwazê û lêçûnên trafîka derketinê yên depokirina objeyan a ewrê ya derveyî tên rakirin.

### Derbasbûna ji sînorê bingeha daneyan a yekane û berfirehkirina asan a asoyî

- Destpêkeke pir sivik, bêyî veguhastina daneyan dema ku bar zêde dibe:

  Berevajî çareseriyên ku bi bingeha daneyan a yekane ya sînordar bi 10 GB û nivîsandina yek-xalî re tên sînordarkirin, bingeha AnyDB bi xwezaya xwe li ser depokirina parçeyî ya belavkirî ava bûye.

  Mîkro-bingehên daneyan ên bi hêsanî hatine afirandin dema ku trafîk bi lez zêde dibe bixweber li ser parçe û nodeyên cuda belav dibin; ne pêdivî bi rawestandina xebitandinê ji bo parçekirinê heye, ne jî bi veguhastina di navbera motoran de.

- Veqetandina yekxistina paşperdeyî ji lêpirsînên serhêl:

  Yekxistin û vegerandina daneyên ku pir dîskê dixwin dikarin li ser makîneyên serbixwe yên bi lêçûna kêm bên xebitandin, da ku derengiya lêpirsînan di bin barê hevdemî yê bilind de stabîl bimîne.

### Yek bingeh hemû qatên stackê digire nav xwe û lêçûnên xebitandinê kêm dike

- Xatirê berhevkirina gelek xizmetên derveyî:

  Heman imaj bingeha daneyan (bi lêgerîna vektorî û naverokê), depokirina objeyan a S3, herwiha çareserkirina navên domainan, serlêdana xweber a sertîfîkayan, e-name, peywirên demkî û demjimêra xebitandina fonksiyonên bêserver—ku bi daxwaz tên çalak kirin—bi awayekî yekpare digire nav xwe.

  Êdî ne hewce ye ku di navbera bi dehan xizmetên ewrê de bi dubare mifteyên ewlehiyê bên mîhengkirin; ji bo her rêxistinekê destûr, sînor û vegerandina yek-clicî bi awayekî yekpare tên rêvebirin.

- Parastina xwezayî û pîvandina li gorî bikaranînê:

  Kontrola demê ya çar astan, kotayiyên çavkaniyê û pîvandina bikaranînê ya di dema rastîn de hemû protokolên di navbera xwe re digirin nav xwe; hem peywirên ji kontrolê derketî rawestînin, hem jî hesabkirina rasterast li gorî bikaranîna rastîn hêsan bikin.

## Fêrbirina pêşxistina yek-makîneyî

Imaja fermî li [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`) hatiye weşandin; ji bo Linux AMD64 û ARM64 her du arkîtekturan peyda dike û li ser `distroless`-a bê-desthilat hatiye avakirin.

Imaj `anydbd` ya serverê, `anydb` ya clientê û mîhengên standard ên nodeyeke yekane di nav xwe de dihewîne; bi destpêkirinê re depokirina objeyan, PostgreSQL, dergehê S3 û navgînên rêvebirin û çavdêriyê tên çalak kirin.

### Destpêkirin bi yek fermanê

Imajê bar bike û instanceyeke yek-nodeyî bi vîlyûma domdar destpê bike; şîfreyê bi şîfreya xwe biguherîne:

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

Portên herêmî yên bi awayê standard tên eşkerekirin ev in:

- `127.0.0.1:5432`: Xalê têketinê yê protokola PostgreSQL; bi awayê standard navê bikarhêner û navê bingeha daneyan her du jî `anydb` in.
- `127.0.0.1:9000`: Xalê têketinê yê depokirina objeyan a S3; bi awayê standard piştrastkirina îmzeya SigV4 çalak e.
- `127.0.0.1:9187`: Xalê têketinê yê rêvebirina xebitandinê; pîvandina saxbûnê ya `/livez`, pîvandina amadebûnê ya `/healthz` û nîşanderên çavdêriyê yên `/metrics` peyda dike.

Heke dixwazî daneyan rasterast bi peldaneka makîneya host ve girê bidî, tê pêşniyarkirin ku `--user`-a bi heman UID-ya bikarhênerê heyî were derbas kirin, da ku kêmbûna destûra nivîsandinê ya konteynereke bê-desthilat (UID-ya standard `65532`) çênebe:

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

### Kontrolkirina rewşa tenduristiya nodeyê

Piştrast bida ku girêk amade ye û derketina pîvanan bibînin:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Herwiha dikarin fermana teşhîsê ya di hundirê imajê de rasterast bixebitînin da ku koma protokola PostgreSQL were kontrolkirin:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Bi danûstandina daneyan re girêdayî bibin û domandina daneyan piştrast bikin

Imaj bi xwe xerîkarê `anydb` bi xwe re tîne; heta heke li ser makîneya mêvandar `psql` nehatibe sazkirin jî, dikarin rasterast tablo çêkin û lêpirsîn bikin:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Heke li ser makîneya herêmî `psql` an jî ajokerek PostgreSQL ya zimanekî diyar hebe, rasterast bi awayê standardî girêdayî bibin:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Konteynerê ji nû ve dest pê kirin û piştrast bida ku daneyan di depoya segmentên objektan a qata jêrîn de hatine domandin:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Rêveberiya çend organîzasyonan û dergehê S3 biceribînin

Bi xerîkarê hundirîn organîzasyonek çêkin û lîsteya organîzasyonan bibînin:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Porta dergehê S3 ya li ser heman girêkê kontrol bikin. Gava bi awayê anonîmî rêya kokê were girtin, li gorî standarda S3 `403 AccessDenied` vedigere; ev nîşan dide ku zincîra pejirandinê çalak bûye:

```sh
curl -i http://127.0.0.1:9000/
```

Piştî ku ji bo organîzasyonê mifteyên aksesê tên derxistin, dikarin endpointa her SDK an amûra xetfermandariyê ya lihevhatî bi S3 ve ber bi `http://127.0.0.1:9000` ve bişînin û di heman instansê de objektan bixwînin û binivîsin.

### Bi Compose hawîrdora pêşxistina herêmî rêkûpêk bikin

Ji bo pêşxistina demdirêj a herêmî, tê pêşniyarkirin ku `compose.yaml` ji bo rêvebirina şîfreyan, vîlyûmên daneyan û kontrolên tenduristiyê were bikaranîn:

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

Dest pê kirin û heta ku kontrola tenduristiyê bi serkeftî derbas bibe bendê bikin:

```sh
docker compose up -d --wait
docker compose ps
```

Heke hewceyê rêkûpêkkirina bi yek-klikê ya bi konsola webê ya bêşîfre (wekî pgAdmin 4, DbGate û hwd.) an hawîrdora berawirdkirina PostgreSQL a xwezayî bin, dikarin rasterast [depoya cuda ya bicihkirina konteyneran](https://github.com/anydb-run/docker) bikar bînin (imaja navxweyî: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Rêbernameya bicihkirina komeleyê

Ji yek makîneyê ber bi komeleyê ve derbasbûn ne hewce dike ku imaj were guhertin an pêkhateyên koordînasyonê yên derve bên danîn.

Tenê ji bo her makîneyekê peldanka sazkirinê ya [NestedText](https://nestedtext.org/) amade bikin û wê li `/etc/anydb` girêdin; bi vî awayî dikarin komeleyeke berdewr a sê girêkan an jî, bi hêdî hêdî, avahiyeke veqetandî ya depokirin û hesabkirinê ava bikin.

### Plana portan û torê

Ji bilî portên derve (`5432`, `9000`, `9187`), ragihandina QUIC a di navbera girêkan de sê portên UDP yên li pey hev, ji `peer_listen` dest pê dike (bi awayê standardî ji `9200` heta `9202`), digire.

Pêşî li bicihkirinê, di agirparêza tora hundirîn a komeleyê de van portên UDP veke.

### Senaryoya yekem: Komeleyeke berdewr a sê girêkan a simetrîk

Em ferz bikin ku sê makîneyên tora hundirîn bi rêzê `10.0.0.1` (girêk 1), `10.0.0.2` (girêk 2) û `10.0.0.3` (girêk 3) ne; ew bi hev re komeleyeke sê-kopyayî ya hevpeymaniya şahidî û depoya objektan a kodê sererastkirina `2+1` pêk tînin, ku tekçûna yek girêkê qebûl dike bêyî windakirina daneyan an qutbûna xizmetê.

Li ser girêk 1 peldanka sazkirinê ya `./conf` çêkin û van çar pelan tê de binivîsin:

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

Li ser girêk 2 û girêk 3 heman peldankê bikar bînin, tenê di `node.nt` de `node_id` û `peer_listen` bi rêzê biguherînin bo `2` / `10.0.0.2:9200` û `3` / `10.0.0.3:9200`.

Her sê makîneyan peldankên sazkirin û daneyan ên herêmî girêdin û konteyneran bi moda tora makîneya mêvandar dest pê bikin:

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

Piştî ku her sê girêk hatin destpêkirin, rewşa amadebûna girêkan û endamên hevpeymaniya şahidî piştrast bikin:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Di vê demê de, her daneyek ku li porta `5432` an `9000` a her girêkê tê nivîsandin, bi rêya rêçêkirina parçeyan û qata objektan bi awayê xweber li ser girêkên din tê domandin; aliyê karûbarê dikare li pêşê balansera bargeha standard a qata çaremîn girê bide da ku ji derve re têgehê yekpare peyda bike.

### Senaryoya duyem: Li gorî rolan veqetandina depokirin û hesabkirinê

Gava kapasîteya karûbarê berdewam zêde dibe, dikarin depokirina bi rewş û têgehên hesabkirinê bêrewş ji hev cuda bicih bikin, da ku her qat bi serê xwe berfireh an teng bibe.

- Dergehê protokola bêrewş a serbixwe (wekî girêk 4 `10.0.0.4`):

  Di `node.nt` de depokirina herêmî û hevpeymaniyê vemirînin, tenê lîsteya rêçêkirinê ya ber bi komeleya paşîn ve bihêlin û di peldanka sazkirinê de tenê `pg.nt` an `s3.nt` bihêlin.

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

- Girêka serbixwe ya kompresyona asînkron:

  Li ser makîneyeke bi lêçûna kêm `compact.nt` saz bikin û `anydbd --roles compact` an jî pêvajoya paşxaneyê ya serbixwe `anydb-compactd` bixebitînin.

  Yekkirina LSM û paqijkirina bermahiyên ji girêkên lêpirsîna serhêl derxin.

- Xurtkirina TLS-a dualî di navbera navendên daneyan de:

  Dema ku girêk bi rêya tora giştî bi hev re ragihandinê dikin, divê di beşa `tls` ya `node.nt` de `peer_ca_cert`, `peer_cert` û `peer_key` yên temam bên sazkirin, da ku pejirandina dualî û şîfrekirina QUIC a di navbera girêkan de were çalak kirin.

- Nivîsandina rasterast a NVMe-ya bare li ser Linux:

  Li girêkên depokirina hilberînê, dikarin di `nvme_li` ya `obj.nt` de rêya amûra blokê ya bare ragihînin.

  Ji bo destpêkirina yekem a dîska bare ya vala, divê bi `--roles obj --init-raw-cluster <32-bit hexadecimal cluster identifier> --init-raw-device <major device number:minor device number:number of bytes>` nasnameya amûrê bi awayekî eşkere were pejirandin, da ku ji nivîsandina xeletî li ser dîska pergalê were dûrketin.

### Lêkolîna bilez a hêmanên sazkirinê

Şîroveya qadên gelemperî yên `node.nt`:

- `node_id`: Hejmara yekpare ya girêkê di nav komeleyê de.
- `worker_core_cnt`: Hejmara bingehên kar; pergal ji bo her bingehê kar lûpayeke bûyeran a serbixwe girêdide û herwiha bingehên alîkar ji bo paqijkirina paşxaneyê û herikîna guhertinan diparêze.
- `pin_cpu_li`: Lîsteya bijare ya bingehên CPU yên tê girêdan (wekî `1,2,3,4`), ji bo veqetandina bingehan di hawîrdora hilberînê de.
- `keyspace_prefix`: Pêşgirêka mentiqî ya hevpar a qada mifteyan ji bo her motorê.
- `data_dir`: Rêya herêmî ya nivîsandina segmentên objektan û metadaneyên peldankan.
- `admin_listen`: Adresa guhdarîkirinê ya kontrola tenduristiyê, pîvanên çavdêriyê û navgîna rêveberiyê.
- `peer_listen`: Adresa guhdarîkirinê ya kanala hundirîn a QUIC a di navbera girêkan de.
- `consensus`: Nasnameya komeleyê `cluster_id`, endamên hevpeymaniyê `consensus_peer_li`, adresên tovê `seed_li`, lîsteya şahidan `witness_li` û hejmara destpêkê ya parçeyan `shard_count`.
- `tls`: Sazkirina ewlehiya veguhastinê ji bo xerîkar û di navbera girêkan de, ku `mode` (`disabled`, `allow`, `require`), `cert`, `key` û ji bo pejirandina dualî ya di navbera girêkan de `peer_ca_cert`, `peer_cert` û `peer_key` dihewîne.
- Pelên rolan ên bijare: Di heman peldankê de dikarin li gorî hewcedariyê `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` û `mail.nt` bên zêdekirin an jêbirin.

## Avakirina ji koda çavkaniyê

Heke dixwazin mezinahiya binarî li gorî rolan biçûk bikin an beşdarî pêşxistina navikê bibin, dikarin di koka depoya sereke de dest pê bikin û wê derbas bikin:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Mînakek ji bo avakirina serbixwe li gorî rolan:

```sh
# Tenê bingeha depokirinê (objekt, mifte-hêja, hevpeymanî û kompresyon) ava bikin
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Tenê PostgreSQL û dergehê S3 ava bikin
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Ji bo kontrolkirina qada xebata yek-anbarî, xebitandina testan li gorî modulê û rêbernameya avakirina ji derveyî torê, binêre [Avakirin û Testa Yek-Anbarî](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Depoyên têkildar û xwendinên zêde

- [Wêneyên fermî yên Docker Hub](https://hub.docker.com/r/anydb/anydb): wêneyên pêş-avakirî yên du-arkîtektur ji bo Linux AMD64 û ARM64.
- [Rêkxistina konteyneran û hawîrdora pêşdebirinê ya yek-klikê](https://github.com/anydb-run/docker): rêkxistina pêşdebirinê ya yek-cîhaz û du-depo, hawîrdora berawirdkirinê ya PostgreSQL-ê ya xwezayî û konsola webê.
- [Kîtê testên lihevhatinê](https://atomgit.com/anydb/compat): piştrastkirina lihevhatinê ya dawiya-bi-dawî ji bo ajokarên rastîn û sepanên çavkaniya vekirî.
- [Qada xebata nirxandina performansê](https://atomgit.com/anydb/bench): testên benchmarkê yên barê tevlihevî yên YCSB, TPC-H û depolandina objeyan.
