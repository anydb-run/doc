# Demjimêra Fonksiyonan û Xizmetên Firekirinê

Li ser banga anbarê objektan û databaza relasyonî, AnyDB di heman proseskê de demjimêra fonksiyonên bê-server, karên demkirî yên belavkirî û bînhewreka pêvandina tor û navgiranê ya bi gelemperî di paşxaneya malperan de tê bikaranîn, hevgirandiye.

## Qata Demjimêra Fonksiyonên Bê-Server

Motorê çavkanî vekirî yê Cloudflare [workerd](https://github.com/cloudflare/workerd) wek demjimêra fonksiyonên bê-server hatiye hevgirandin; destûn dide rûniştina rasterast a kodên JavaScript û WebAssembly, û dide ajan û başxerreran ku lojîka kar rasterast li cem daneyan binêrin.

- Li ser heman proseskê, rasterast girêdayî databaz, anbarê objektan û e-nameyan:

  Fonksiyon di sîstema xizmetên heman AnyDB de çalakiyê dikin; bi girêdanên navxweyî rasterast digihîjin databaza sazkirinê (tenê-xwendin an xwendin-navêşan), sewanê anbarê objektan û gava şandina e-nameyê.

  Di koda kar de niha ne pêwîst e ku rêzikên girêdana derve û klavyeyên API-yên sêyemîn bên veavêjandin; ji dûvdirêjîya zêde ya bi nav goriya tora derve jî tê kurtkirin.

  Di heman demê de rêveberiya klavyeyên şifrekirinê, daxwazên standard ên `fetch` û kontrola polîtîkên tora derçûyî jî tên peyda kirin.

- Weşana atomîk û tetîkbûna bûyerên vekirinê:

  Pakêta kodê bi lîsteya versiyonan wekî atomîk tê weşandin û guheztin; dema nêçûyê, sazkirina karên demkirî yên girêdayî bi xweserî tên hemkarîkirin.

  Mekanîzmaya navxweyî ya tetîkbûna bûyeran li ser bingeha sandbixa vekirinê ya databazê: dema ku kar navêşanê li ser databazê dike, di heman vekirinê de bûyerên tetîkbûnê tên qeydkirin; tê parastin ku rêzkirina daneyan û tetîkbûna fonksiyonê bi awayekî saxlem hemrêz bin. Eger belavkirin bişirê, bêserxistina xweser li gorî dûvdirêjiya berhevkirî tê kirin.

- Jihevqetandina pir-tenant û çarçova parastina çavkaniyan:

  Bi bingeha sanboka veqetandî ya V8 tê rûnkirin; hejmara nûmunên hemberber bi krokan ve tên kontrolkirin, û sînor li bîraya nûmuna yekane (bingehîn: 64 MB) û ma derbaskirina carinan (bingehîn: 30 çirye) tên danîn, da ku skirptên natiya noderê nexwên.

## Qata Karên Demkirî

Qata plansazkirina yekgirtî li ser banga giran-navên belavkirî hatiye avakirin; yek motor di heman demê de hem karên navberî yên databazê hem jî bexêberhûşiya demkirî ya fonksiyonên bê-server vedigrê. Ne pêwîst e ku sîstema plansazkirina derve bi serûberî were nêçîn.

- Girêdayî `pg_cron` û plansazkirina nav-xizmetan:

  Di nav databazê de bi awayekî xwezayî girêdayî `pg_cron` 1.6 e; bi SQL-ya standard karên navberî û karên yekcarî yên demkirî tên rêvebirin, û dîroka çalakiyê jî tê pirsîn.

  Heman motorê plansazkirinê dikare li gorî planê rasterast fonksiyonên bê-server an herika bûyeran tetîk bike; guncaw e ji bo paqijkirina daneyan bi navberî, raporên berhevkirî yên demkirî û bexêberhûşiya demkirî ya ajan.

- Pirûnkirina dubareya belavkirî û xweserîbûna qewarî:

  Rewşa plansazkirinê di parçeyên giran-navên belavkirî de tê domandin; bi karanîna rêbera parçe-epochê û karnameya karê (bingehîn: 30 çirye), kar tên girtin û çalakiyê.

  Her karê bi dawîbûyî di heman demê de tenê carekê ji alî noderê serokê yekgirtî ve tê girtin; eger noderê çalakiyê di navberê de biquşe, piştî dîtinê karnameyê, noderên din bi xweserî digirin — ne bêrêve nabe, ne jî dubare tê çalakirin.

- Bexêberhûşî li ser bûyeran û kontrola hemberberî:

  Gava plansazkirinê li gorî dema dawîhatina herî zû bi rastî xewa-xweberbûnê dike; dema karên nû tên navêşandin an parçeyan tên guherandin, bi lez bersivê dide, da ku polînberîna vala ya frekans-bilind CPU-ê nexwîne; bi hevdî hejmara herî zêde ya hemberberî li ser makîneyekê tê sînorandin, da ku tetîkbûna navendî aliyên jêrîn neqetane.

## E-name, Sertîfîka û Analîza Navgiranê

Ji bo senaryoya "malpereke temam bi bipekê xwe de rûkirdin", bi çalakirina li gorî hewcedariyê, bînhewreka tor û pêvandînê ya bi gelemperî di paşxaneya malperan de tê bikaranîn tên temamkirin; sîstema anbar û destûriyên pir-tenant bi hev re tên hemkarîkirin:

- Xizmeta e-nameyê: li gorî hewcedariyê qebûnkirina e-nameyên hatî û şandina e-nameyên çûyî tên çalak kirin, û bi fonksiyonên bê-server ve girêdayî karûbarê e-nameyan jî destûn dide.
- Daxwaza xweser a sertîfîkayan: navgiranên TLS-yê bi navendî tên sopirsandin, anbarkirin û belavkirin, û karûbarê HTTPS-ê yên pir-navgiran tên hêsan kirin.
- Analîza navgiranê awtorîte: xizmeta navxweyî ya analîza navgiranê UDP/TCP ya awtorîte, bi databaz û anbarê objektan ve, hostingê malperê li cihê yek temam dike.

## Gava Pêş

- [Gelekbera Arşîtekta](./overview.md): bîranîna pêkhateya qatî, hîmê pir-tenant û mekanîzmayên hevgirandinê di nav qatan de.
- [Jîngeha Pêşvebirinê](../deploy/dev.md): bi Docker-ê noderê yekane bi lez dest pê bike û biceribîne.
- [Çavkanîya Sazkirinê](../deploy/config.md): ravekirina sazkirina `worker.nt`, `cron.nt`, `mail.nt` û `dns.nt` bibîne.
- [Çalakirin û Nêçûna Demjimêra Fonksiyonan](../fn/provision.md): weşandina fonksiyonan, sazkirina îfadeyên demkirî û rêveberiya klavyeyan.
- [Analîza Navgiranê](../dns/provision.md): herêmên awtorîte, tomar û tomarên sentezkirî yên dinamîk.
- [Xweseriyê Sertîfîkayan](../cert/provision.md): weşandin û nûvekirina xweser û barikerkirina germ a bê-destpêşkirin.
- [Xizmeta E-nameyê](../mail/provision.md): çalakirina xizmeta e-nameyê, sopirsa navgiranê û sazkirina hezrekên rêberîkirinê.
