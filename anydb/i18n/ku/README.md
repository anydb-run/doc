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

  Beramber database'ên mîkro yên bêhemsûr ên ku her car dikarin werin afirandin û bi demdirêjî xewê digerin, cîhaz kêm dikeve û bi bêxwedîyî temaşe dike.

- Teqlîqa xebitandin û lênihêrînê bilind e:

  Bi kêmbûna berdewam a lêçûnên pêşxistinê re, «bi gotineke yekane malperekê çêkirin» bûyî tiştekî asayî.

  Amadekirina hawîrdorê û mîhengkirina mifteyên veşartî ji bo ajanên jîr, niha bûye lêçûneke nû ya xebitandin û lênihêrînê.

  Daneygeh, depokirina objeyan, navên domainan, sertîfîka, e-name û karên demkî, û hwd. û hwd.

  Her komeke xizmetan bi serê xwe dixebite, ji ber vê yekê lêçûnên lênihêrînê bilind in.

- Şansek berfirehkirinê sînordar e:

  Çareseriyên wekî [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/), ku li ser SQLite û depokirina objeyan hatine avakirin, herçiqas destpêkeke sivik pêşkêş bikin jî, sînorê kapasîteya her daneygehekê tenê 10 GB e û nivîsandin jî ji ber rêzkirina yek-xalî sînordar e.

  Gava ku trafîk û daneyên sepanekê ku bi hêsanî hatiye afirandin ji nişka ve zêde bibin, ew ê pir zû bigihîje sînorên avahiyê yên kapasîte û kapasîteya derbasbûnê.

Serdema nû avahiyeke nû dixwaze.

AnyDB ji bo vê yekê hatiye çêkirin; li ser bingeha Rust ji sifir ve hatiye avakirin, wek bingeha qatê giştî ya bi awayekî taybet ji bo zimanê zanyarîya mirovdanê hatî amadekirin da ku piştgirî bide database'ên bêhemsûr.

AnyDB = depokirina objeyan + daneygeh + demjimêra fonksiyonên bêserver + karên demkî + servera e-nameyê + serlêdana xweber a sertîfîkayan + şîfrekirina navên domainan + …

## Avantajên mîmariyê

### Piştgiriya database'ên bêhemsûr û tabloyên bêhemsûr

Database'ên kevneşopî her ku database an tabloyekê çêdikin, divê di pergalê dosyayê de pêl û dosyayên fîzîkî yên nû ve bibînin, kataloga pergolê kopya bikin, û çend MB cihê zext, memory û destgira dosyayên girîng bigirin; dema ku bi deh hezar tên avakirin, nodelê dişikên.

Di AnyDB de, her rêxistin, database û tablo tenê pêşgotinên hejmarê yên sivik di valahîya klavyeya yekgirtî de ne; dosyayên fîzîkî nayên afirandin û ne prosesorê serbixwe an hêza memoryê ya sabit nayên xwestin.

Afirandina rêxistina vala an database'ya vala tenê ~1 KB metadataê li zextê zêde dike; afirandina tabloyek vala tenê çend sêbreyên metadataê zêde dike.

Daneyên metadataê li gorî pêdivî tên barkirin, dema bêkar otomatîk tên derxistin: her çend meclîsa bi milyonan database û tabloyên xewê yên ku agintan afirandin li wir be jî, dema xwestin tune be, lêgerîna memoryê bi qasî sifir e, dema xwestin hebe, bi zû bersiv dide.

### Yek bingeh hemû qatên stackê digire nav xwe û lêçûnên xebitandinê kêm dike

Yek nuqşeya yekgirtî hêza paşxaneya malperê ya tevahî hildiberê, li gorî pêdivî tenê bixebite:

- Database'ya têkiliyên belavkirî (li gorî PostgreSQL, vektor û gerîna navxweyî ya tevahî ya navxweyî)
- Qeydkirinê objekte ya li gorî S3
- Runtime'ê fonksiyonên bê server
- Karên demsazên belavkirî
- Servera e-nameyê
- Daxwazê otomatîkî ya sertîfîka
- Analîza doemînavên otorîte

Êdî ne hewce ye ku di navbera bi dehan xizmetên ewrê de bi dubare mifteyên ewlehiyê bên mîhengkirin; ji bo her rêxistinekê destûr, sînor û vegerandina yek-clicî bi awayekî yekpare tên rêvebirin.

Runtime'ê fonksiyonên bê server, motorê database û qeydkirinê objekte di heman prosesorê de yek dike, lê bi rasterî xerciya têkiliya navxweyî ya navbera servîsan dide kirin û zêdebûna performansê ya girîng dide:

- Xerciya tora pir-çek û gatewayê dide kirin:

  Di meclîsa cloud'a kevneşopî de, fonksiyonê ku database'ê digerê divê tor, destûrnameya TLS û proxy ya destgira (bi gelemperî 1 heta 5 ms li heman deriyê, an heke tora navbera qad an HTTP gateway be, 10 heta 30 ms digihêje); fonksiyon an database ku li qeydkirinê objekte ya cloud dixwîne an dinivîsin divê bi HTTPS, îmzayê destûrname û forwardiya gateway ve biçe (yek car 10 heta 50 ms, dirêjî bi gelemperî 50 heta 150 ms digihêje).

  Xwestina karîgirî heke çend gerînên database û carek an du carnînxistina dosyayê hebe, tenê rêwîşana navxweyî ya tora navbera servîsan çend deqîqeya sêviyan heta zêdetir ji sed ms dixwe.

- Rastê girêdana prosesorê, leza dawî-dawî ya girîng:

  AnyDB runtime'ê fonksiyonê ya navxweyî ya `workerd`, motorê database û qeydkirinê objekte di heman prosesorê de yek dike û heman `hio` event loop parve dike; fonksiyon ku database ya heman nodel, qeydkirinê objekte û event triggeran digihîje bi kanala navxweyî ya prosesorê diçe, sifir HTTP, sifir destûrnameya zêde ya encamdar, sifir forwardiya gatewayê derve.

  Yek gerîna database û xwendin-nivîsandina objekte di heman nodel de heta astê 0.1 heta 0.5 ms digihêje (navbera nodelên meclîsê bi tora navxweyî QUIC rasterî jî tenê 0.5 heta 2 ms).

  Bi berawirdkirina bi meclîsa pir-servîsa kevneşopî, encamdarî ya yek têkiliya qeydkirin û gerîna database dikare 10 heta 50 qat kêmtir bibe; ji bo navgîrî û karên agintan ên tipîk ên ku di xwestinê de bi rêzû xerabûnê database digerin, dosyaxwedî-nivîsandinê dikin û callbackan didin, leza dawî-dawî bi gelemperî 5 heta 20 qat zûtir dibe, û encamdarî ya dirêj di dema pir-xwestinê de jî bi mezinahî dikêşe.

### Kêmkirina mezin a lêçûnên depokirinê

- Qeydkirinê objekte: Koda sererastkirinê û pakkirina şeffaf a qatî

  Bi berawirdkirina bi sê-kopya ya kevneşopî ku divê 3 qat cihê zext bigire, koda sererastkirinê tenê 1.5 qat hewce dike (meclîsê biçûk `2+1`, `4+2`) an 1.25 qat (meclîsê mezin `8+2`, `16+4`), bi tenê rêbaza qebarekariyê 50% heta 58%+ cihê zextê xilas dike.

  Bi zêdekirina `mzstd` û LZ4 ya şeffaf a qatî ya ji Rust a paqij, ji bo log, JSON û objekteyên nivîsî bi gelemperî 50% heta 75% ji hêlê din jî hêdî dibe (audio-video û wêneyên hate pakkirin otomatîk tên derbas kirin, hesab nake).

- Database'ya têkiliyê: Bi berawirdkirina bi PostgreSQL'a kevneşopî ya sê-kopya, bi mezinahî kêm dibe

  PostgreSQL'ê bi-hawdêrî ya kevneşopî bi gelemperî bi yek-master-du-reş-sê kopya tê danîn; daneyên tablo, index û log divê hemû sê caran bên qeydkirin.

  Di heman demê de, PostgreSQL bi rastê tenê li ser qulîkên mezintî 2 KB pakkirina yek-nirxî (TOAST, bi `pglz` an `lz4`) pêk tîne; di tabloyên karîgirî yên asayî de gelek rêçên biçûk, nivîsê kurt û rûpelên index bi qasî nepakkî ne.

  AnyDB tablo û index li gorî blokek danyê wek yek dike û pakkirina qatî pêk tîne (qata germ bi LZ4, qata sar-germ bi `mzstd` ya bi rêjeya pakkirinê ya bilindtir û piştgiriya demûdika parvekirî), paşê bi koda sererastkirinê (1.5 qat an 1.25 qat) li zextê diqede, paşxana jî tenê yek car digihîje hev.

  Bi kombûna rêjeya pakkirinê û serkeftina koda sererastkirinê: her çend karîgirî bi nivîsê mezin be (PostgreSQL TOAST pakkirine pêk anî), karê zextê bi tevahî bi gelemperî tenê sêyên heta pêncanê ya sê-kopya ya kevneşopî ye; heke bi gelek rêçên biçûk û pir-index be, karê zextê heta pêncanê heta dehîyan jî dikare bibe.

### Derbasbûna ji sînorê bingeha daneyan a yekane û berfirehkirina asan a asoyî

- Destpêkeke pir sivik, bêyî veguhastina daneyan dema ku bar zêde dibe:

  Bingeha AnyDB bi xweber li ser qeydkirinê belavkirî û parçeyî ye.

  Mîkro-bingehên daneyan ên bi hêsanî hatine afirandin dema ku trafîk bi lez zêde dibe bixweber li ser parçe û nodeyên cuda belav dibin; ne pêdivî bi rawestandina xebitandinê ji bo parçekirinê heye, ne jî bi veguhastina di navbera motoran de.

- Qata hesabê bê-hal:

  Hemû daneyên domdar li qata qeydkirinê objekte diqedin; nodelên hesabê tenê cache-a leza xwe ya ku her car dikare were avêtin li cihê xwe dihêlin.

  Nodelên hesabê li gorî meyla torê her car dikarin zêde an kêm bûnin; her çend nodel bêhêz be jî, zextê xwe ya cihî nexe paşiv, dema kirê dema (bi rastê 15 çir, li gorî pêdivî rast dikare were kirin) derbas bû, nodelên din otomatîk digirin, û ti karûbarê hate qebulkirin winda nabe.

- Pêşveçûna germî tê piştgirî kirin:

  Nodelên qeydkirinê û meclîsên qeydkirinê di hemû deman de piştgiriya firehbûna online ya bê-astengiyê didin, bê-astengî an nû-avakirina daneyên kevn hewce nabe.

  Mînak, di destpêkê de bi 3 makîneyek meclîsa `2+1` hate avakirin; bi mezinbûna danyê û zêdebûna makînên nû, rasterî bi rêjeya `8+2` ya cihê kurtir meclîsa nû tê girêdan, qada nû hêzê tê bilindkirin da ku daneyên nû otomatîk meclîsa nû bigihîjin.

  Dema ku makînên kevin tên xwekirin, qada meclîsa kevin wek 0 tê kêm kirin; paşxana bi lezê bi rê ve dibe da ku daneyên kevin meclîsa nû ve biqopîne û li qadên xwendin-nivîsandina li ser xwe rê dide; dema ku vala bû, meclîsa kevin bi ewlehatî tê xwekirin.

- Veqetandina yekxistina paşperdeyî ji lêpirsînên serhêl:

  Guhertina danyê ya giran û berdana zibilî dikarin li makînên serbixwe yên bi lêgerînê kêm bên veqetandin û bi xweber werin meşandin, lez û bandora zextê ya pîvîna li ser xwe nedişikêne, û lezê di dema pir-xwestinê de bi ewlehatî digihîje.

### Runtime'ê bingehîn û xewê têkiliyên ji xweber hatine çêkirin

- Runtime'ê asînkron û tora ji xweber hatine çêkirin:

  Li ser bingeha [hio](https://atomgit.com/anydb/hio) ya ji xweber hatine çêkirin, bi tevahî destûrnameya asînkron, I/O ya dosya û tora TCP, UDP, TLS, HTTP û QUIC hildiberê; li Linux bi rastê `io_uring` tê destpêkirin û otomatîk bi `epoll` hevdem e.

  Pîvana yek-leroyî ya her-nokê tê bikaranîn; leroyên kar û noka CPU yek-bi-yek tên girêdan; her nok wekîya xwe ya serbixwe ya event loop û hêza memoryê digire, li ser rêya germ a xalîn, xêlê nav-nok û guherîna contextê tê lûtandin.

  Di berawirdkirina li ser 11 makîneyên rastîn ên çend-platformî û 103 senaryoyên benchmarkê de, li gorî demjimêrên xebitandinê yên asînkron ên Rust ên populer bi navîn ×1.4 bileztir bûye.

- Girêdanên vala yên bi hejmareke mezin hema bêje tu bîr nagirin:

  Li Linux bi pîvîna rast 20,000 têkiliyên TCP ya bêkar tenê 311.2 KiB heap memory digire, li gorî her têkiliyê 15 bayt.

  Dema têkilî bi tena serê xwe be, pergalê xwendin-nivîsandina cache û contexta kirinê ya wê derdixe, tenê yek nîşana biçûk a guhên portê dihêle, ji nû ve memoryê naxwe.

  Têkiliyên ku demekê dirêj bê kar in, halê seansê ji hêlê din ve bi mezinahî tê pakkirin; memoryê fîzîkî ya valabûyî bi demjortî tê parêzandin û pergalê bingehîn dide vegerandin.

  Dema klijenta xwestina nû tê, pergal di çirê de ron dibe û cihê xwepîvî dide vegerandin, karîgirî bi hêlê nizan.

## Tecrûbeke bilez

Bi Docker bi yek ferman instance-ekî yek-nodel bi volyûma domdar derxe (şifra bide guhertin bo şifra we):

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

Ji bo zêde pêşveçûna cihî, kontrola saxlemî û Compose orchestration [Deriyê Pêşveçûnê](./deploy/dev.md) bibînin; sazkirina nodelên kevn yên li ser meca û meclîsa bi-hawdêrîya zêde [Meclîsa Serlîn](./deploy/cluster.md) bibînin.

`ANYDB_POSTGRESQL_PASSWORD` tenê ji bo danîna şîfreya bi destpêkê ya PostgreSQL e; heke hewce be ku serekeya dîtinê ya S3 a anberiya objektan jî amade bêt, [Destpêkirin û Birêvebirina Nasnameyan](./deploy/init.md) binêre.

## Rêberiya Belan

- [Kurtebîna Avahiyê](./arch/overview.md): Qatbandûna steka tevahî, birêvebirina pir-kirî û mekanîzmayên tevgera di heman pêvajoyê de li her qatî.
- [Qata Anberiyê ya Objektan](./arch/storage.md): Hevpeymanî li gorî protokola S3, kodên jêbirinê, berpakirina qatî, firehkirina germ, rêbûna konsens û nivîsandina rasterast li ser dîska xalîn.
- [Qata Danegehê Hevkariyê](./arch/db.md): Hevpeymanî li gorî PostgreSQL, motorê koda-qîmetê yê objekt-berdeng, keşa du-qatî, hesabkirina bê-halet û lêkerinên belavkirî.
- [Cewhera Fonksiyonê û Xizmetên Firehtir](./arch/runtime.md): Cewhera fonksiyonê ya `workerd` a di nav de, karên demî yên belavkirî, e-name, sertyîfîk û çareseriya navên deryayî.
- [Hawîrdora Xebatê](./deploy/dev.md): Destpêkirina bilez a Dockerê li ser yek nod, kontrola domdariyê, birêvebirina pir-sembolan û rêzika Compose.
- [Kûmûla Serhêl](./deploy/cluster.md): Pakêta binary ya Linux û sazûsana systemd, kûmûla sê-nod a belavbûn û vedana berhemhaneyê û hesabê.
- [Destpêkirin û Birêvebirina Nasnameyan](./deploy/init.md): Şîfreya tek makîneyê, amadekirina tevahî motora (PostgreSQL û serekeyên S3) û vegerandina adminîstratîva root.
- [Dabeşkirina Rûyê Kontrolê û Nîşanan](./deploy/control.md): Dabeşkirina daneyê û navberên HTTP û modela nîşana hevpar.
- [Vekirina PostgreSQL û Îxtiyar](./pg/provision.md): Birêvebirina pir-îdarî pir-daneyê, destûrdayîna rolê û extensionên bûnve.
- [Vekirina û Sazûsana Anberiyê ya Objektan](./storage/provision.md): Hovîya anberê, serekeyên dîtinê, girêdana kiryarê û firehkirina serhêl.
- [Vekirina û Sazûsana Cewhera Fonksiyonê](./fn/provision.md): Weşandina fonksiyonan, bûnîna trigger û girêdana di nav pêvajoyê de.
- [Berawirka Dosya ya Veavakirinê](./deploy/config.md): Ravekirina tevahî ya dosya `node.nt` û dosya `.nt` yên rolên hilbijêr û guherbarên hawîrdorê.
- [Çareseriya Navên Deryayî](./dns/provision.md): Qad û tomarên rêzber, tomarên dinamîk ên hevgirtinê ji bo e-nameyê.
- [Otomasyona Sertyîfîkan](./cert/provision.md): Çapkirin û nûvekirina xwebixwe ya ACME, bexşandina germ û belavkirina li ser gelek alî.
- [Xizmeta E-Nameyê](./mail/provision.md): Vekirina navê deryayî yê e-name, DKIM, forwardkirina rê û hesabê firîna nameyê.

## Avakirina ji koda çavkaniyê

Heke hewce be ku qebareya binary li gorî rolê qut bê an jî beşdarî xebata kînelê bibe, rasterast qodina vekirî ya `anydb` bikişîne û bi avakirine ve bixe erîşê (beriya ve zencîra amûrên Rust û [Bun](https://bun.sh) sax bike):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Yekîne versiyona girtî ya workerd-ê serbixwe (ji bo çareserkirina belavbûnên warê xebatê yê sepandinê)
./sync.js

# Avakirina aliyê xizmetê (anydbd) û amûra xetên fermanan (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Avakirina bi destpêkê PostgreSQL, S3, anberiya objektan, koda-qîmetê belavkirî, konsens, karên demî, çareseriya navên deryayî û e-nameyê dihewîne, Bazel hewce nabe. Heke bixwazî cewhera fonksiyonê ya bê-serverê (`workerd`) jî tê de bike, piştî sazûsana Bazelê taybetmendiya `worker_workerd` veke.

Mînakek ji bo avakirina serbixwe li gorî rolan:

```sh
# Tenê bingeha depokirinê (objekt, mifte-hêja, hevpeymanî û kompresyon) ava bikin
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Tenê PostgreSQL û dergehê S3 ava bikin
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Heke bixwazî beşdarî xebatê bibe û koma ceribandinan bixebitîne, piştî sazûsana skriptên xebatê yên hevpar `./init.sh` bixebitîne û paşê `./test.sh` bixebitîne; beriya avakirinê jî dikarî bi `./sync.js --dry-run` warê xebatê pêşî kontrol bikî. Ravekirinên zêdetir ên kontrolkirina warê xebatê, ceribandinê li gorî modulê û avakirina off-line, li [Avakirina û Ceribandina Qodîna Yekîneyê](https://atomgit.com/anydb/anydb/blob/main/BUILD.md) binêre.

## Depoyên têkildar û xwendinên zêde

- [Wêneyên fermî yên Docker Hub](https://hub.docker.com/r/anydb/anydb): wêneyên pêş-avakirî yên du-arkîtektur ji bo Linux AMD64 û ARM64.
- [Rêkxistina konteyneran û hawîrdora pêşdebirinê ya yek-klikê](https://github.com/anydb-run/docker): rêkxistina pêşdebirinê ya yek-cîhaz û du-depo, hawîrdora berawirdkirinê ya PostgreSQL-ê ya xwezayî û konsola webê.
- [Kîtê testên lihevhatinê](https://atomgit.com/anydb/compat): piştrastkirina lihevhatinê ya dawiya-bi-dawî ji bo ajokarên rastîn û sepanên çavkaniya vekirî.
- [Qada xebata nirxandina performansê](https://atomgit.com/anydb/bench): testên benchmarkê yên barê tevlihevî yên YCSB, TPC-H û depolandina objeyan.
