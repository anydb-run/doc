# Shtresa e bazës së të dhënave relacionale

Mbi shtresën e ruajtjes së objekteve, ndërtohet një bazë e të dhënave relacionale e shpërndarë, me përputhshmëri origjinale me PostgreSQL, që bashkërendon lehtësinë e përdorimit në një makinë të vetme me aftësinë për zgjerim horizontal.

## Përputhshmëria me PostgreSQL

- Përputhshmëri origjinale e protokollit dhe e ekosistemit:

  Përputhet drejtpërdrejt me protokollin e linjës së PostgreSQL; lidhja me `psql` dhe me driverët ekzistues të gjuhëve të ndryshme bëhet pa probleme, pa nevojë për të rishkruar kodin e biznesit.

  Mbroset transaksione të plota, optimizim i pyetjeve, ndryshime online të skemave dhe replikim logjik; përveç funksionimit si bazë kryesore e pavarur, mund të abonohet në rrjedhat ekzistuese të replikimit logjik të PostgreSQL për kopje rezervë, ndarjen e trafikut vetëm për lexim ose migrim të rrjedhshëm.

- Pluginet e integruara, gati për përdorim:

  I kemi ripërsëritur me Rust pluginet e mëposhtëm të përdorur shpesh në PostgreSQL dhe i kemi integruar drejtpërdrejt në motor; nuk kërkon instalimin e librarisë dinamike të jashtme, mjafton të ekzekutohet `CREATE EXTENSION` për t'i aktivizuar:

  - [pgvector](https://github.com/pgvector/pgvector): Ruajtje vektoriiale dhe kërkim i ngjashmërisë, për memorien e agjentëve inteligjentë dhe kërkimin semantik.
  - [pg_cron](https://github.com/citusdata/pg_cron): Detyra të programuara të integruara në bazën e të dhënave, që ekzekutojnë SQL periodikisht me sintaksen standarde të Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Përputhje e paqartë e tekstit dhe kërkim i ngjashmërisë bazuar në trigramë.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Funksione të zakonshme kriptografike: hash, enkriptim dhe përmbledhje fjalëshkalimi.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Gjenerim i UUID-ve unike globalisht në disa formate standarde.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Lloj vargu që shpërfill diferencën e madhësisë së shkronjave, i përdorur shpesh për adresat email dhe emrat e përdoruesve.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Heq shenjat e theksimit nga karakteret e gjuhëve të ndryshme, për të lehtësuar kërkimin e unifikuar.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Llogarit largësinë e redaktimit të vargjeve dhe afërsinë fonetike.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Ruajtje e koleksioneve të lehta çelës-vlerë brenda një kolone të vetme.

  Përveç kësaj, motori mbështet në mënyrë origjinale kërkimin e plotë të tekstit në kinezisht dhe gjuhë të tjera, si dhe ofron një shtresë përputhshmërie për zgjerimet C origjinale, duke lejuar ngarkimin sipas nevojës të pluginëve të jashtëm të PostgreSQL.

## Motor çelës-vlerë i ndërtuar mbi ruajtjen e objekteve

- Motor i shpërndarë i orientuar drejt ruajtjes së objekteve (referencë: [SlateDB](https://github.com/slatedb/slatedb)):

  Bazat tradicionale të të dhënave i shkruajnë tabelat dhe indeksat drejtpërdrejt si një grup skedarësh lokalë, duke u kufizuar nga kapaciteti i një makine të vetme dhe nga numri i deskriptorëve të skedarëve.

  AnyDB, duke ndjekidën e [SlateDB](https://github.com/slatedb/slatedb), e ndërton motorin e shpërndarë LSM drejtpërdrejt mbi shtresën e ruajtjes së objekteve: shkrimet vendosen fillimisht në regjistin parashkrimor, pas shkarkimit të të dhënave në disk formohen skedarë të pandryshueshëm të renditur dhe lista të versioneve, të gjitha të depozituara në shtresën e ruajtjes së objekteve.

  Në krahasim me bazat tradicionale të të dhënave të shpërndara me tri kopje (ku të dhënat ruhen në tre kopje, secila duke u bashkuar në mënyrë të përsëritur), vendosja e drejtpërdrejtë mbi shtresën e ruajtjes së objekteve trashëgon natyrshëm përparësitë e kodit të fshirjes dhe kompresimit transparent, duke kursyer më shumë se gjysmën e hapësirës së diskut dhe duke eliminuar shpërdorimin shtesë të shkrimeve dhe fuqisë llogaritëse nga bashkimet e përsëritura të shumë kopjeve.

  Bashkimi i skedarëve të të dhënave dhe mbledhja e plehrave në sfond kryhen vetëm një herë; mund t'u delegohen procesit të pavarur `anydb-compactd`, i vendosur në makina me kosto të ulët, për t'u përfunduar asinkronisht, pa zënë CPU-në dhe brezdhimin e diskut të pyetjeve online.

- Integrimi i ruajtjes së objekteve me motorin e bazës së të dhënave heq kostot e thirrjeve të largëta:

  Zgjidhjet e zakonshme në treg, 「bazë e të dhënash plus ruajtje objekteve në cloud», për çdo shkarkim të regjistrit në disk ose rikthim të të dhënave të ftohta, kalojnë përmes thirrjeve HTTPS drejt shërbimit të jashtëm S3, duke kaluar nga zgjidhja e domain-it, dorëzimi i çelësave të enkriptimit, verifikimi me nënshkrim dhe përcjellja përmes gateway-ut; një kërkesë e vetë zakonisht kërkon 10 deri në 50 milisekonda, ndërsa vlerat e fundit shpesh arrijnë 50 deri në 150 milisekonda ose më shumë, dhe shkrimet me frekuencë të lartë gjenerojnë fatura të konsiderueshme për thirrjet e ndërfaqes.

  AnyDB e integron ruajtjen e objekteve me motorin e bazës së të dhënave në një sistem të vetëm, duke anashkaluar plotësisht lidhjen e gateway-ut të jashtëm S3:

  Në një makinë të vetme ose në një nyje ku llogaritja dhe ruajtja janë të ndërthurura, motori i bazës së të dhënave thërret drejtpërdrejt shtresën e ruajtjes së objekteve brenda të njëjtit proces, pa asnjë kosto serializimi në rrjet, duke përdorur drejtpërdrejt lexim/shkrim lokal NVMe; një udhëtim i vetëm shko e kthehet matet në 0.1 deri në 0.5 milisekonda.

  Në një klaster me shumë nyje, edhe kur leximi dhe shkrimi kryhen ndërmjet makinave të ndryshme, nyjet komunikojnë drejtpërdrejt përmes lidhjeve të gjata binare QUIC të lehta (në rrjetin e brendshëm përdoret transmetimi i drejtpërdrejtë pa enkriptim, i shoqëruar nga verifikimi CRC32C; kur kalojnë në internetin publik, aktivizohen sipas nevojës enkriptimi dhe autentikimi TLS dypalësh); brenda një rrjeti lokal, një udhëtim i vetëm shko e kthehet zakonisht matet rreth 0.5 deri në 2 milisekonda.

  Në vlerësimin e përgjithshëm, krahasuar me arkitekturën që përdor ruajtjen e jashtme të objekteve në cloud, AnyDB e ul vonesën me 10 deri në 50 herë në dy rrugët kryesore — sinkronizimin e regjistrit të transaksioneve në disk dhe rikthimin e të dhënave të ftohta për pyetje — duke e çuar nga disa dhjetëra milisekonda në nën-milisekonda ose 1 deri në 2 milisekonda, ndërkohë që heq plotësisht kostot e kërkesave sipas numrit të ruajtjes së jashtme të objekteve.

  Në testet reale të benchmark-ut YCSB me 8 bërthama, vonesa mediane e kërkimeve point SQL nga skaji në skaj ishte rreth 0.13 milisekonda, ndërsa vonesa mediane nën ngarkesën e përzier të leximit dhe shkrimit ishte rreth 0.86 milisekonda; përgjigjja e përgjithshme i afrohet nivelit të një baze të dhënash lokale.

## Keshë e përzier dy nivelesh dhe leximi i ftohtë sipas nevojës

- Keshë e përzier dy nivelesh me memorie dhe disk lokal (referencë: [foyer](https://github.com/foyer-rs/foyer)):

  Për të përfituar si nga kostoja e ulët dhe kapaciteti i pakufizuar i ruajtjes së objekteve, ashtu edhe nga vonesa e ulët e një baze të dhënash lokale, motori, duke ndjekidën e [foyer](https://github.com/foyer-rs/foyer), ka implementuar një keshë të përzier dy nivelesh pa kyçje për çdo bërthamë.

  Niveli i parë përdor keshën `S3-FIFO` në memorie, ndërsa niveli i dytë përdor keshën lokale të diskut NVMe; përmes një filtri frekuencash, vetëm blloqet e të dhënave të nxehta, të aksesuara përsëritur, depozitohen në disk, duke shmangur që skanimet e rralla të tabellave të mëdha të zbrazin keshën e nxehtë.

  Kërkesat konkurrente për rikthimin e të njëjtit bllok të të dhënave bashkohen dhe hiqen automatikisht nga përsëritjet, duke parandaluar që skadimi i të dhënave të nxehta të shkaktojë kolaps të keshës.

- Lexim i ftohtë me granularitet të hollë, sipas nevojës:

  Kur një pyetje e ftohtë nuk gjen gjë në keshë, nuk kërket të shkarkohet i gjithë skedari i të dhënave.

  Për kërkime point, shkarkimi bëhet me saktësi sipas blloqeve prej 16 KB (të rregullueshme nga 4 KB deri në 64 KB); kur lexohet për herë të parë fundi i një skedari të ftohtë, indeksi dhe filtri rikthehen bashkë në një bllok prej 64 KB.

  Skanimet me interval bashkojnë automatikisht blloqet fqinje në lexime të vazhdueshme deri në 1 MB, duke ekuilibruar vonesën e nisjes së ftohtë me prodhimtarinë e leximit serial.

## Llogaritje pa shtet dhe garanci për ruajtjen e qëndrueshme

- Shtresa e llogaritjes është pa gjendje: zgjidhet ose tkurret në çdo kohë, rëniet nuk sjellin barrë:

  Portali SQL, i përgjegjshëm për lidhjet dhe ekzekutimin e pyetjeve, është plotësisht pa gjendje; nuk ruaj asnjë të dhënë të qëndrueshme lokalisht dhe mund të shtohet ose hiqet node sipas trafikut, në çdo kohë.

  Node-t llogaritëse me çelës-vlerë, që mbartin leximin dhe shkrimin e shard-eve, gjithashtu nuk varen nga disku lokal për ruajtjen e të dhënave autoritative: bufëri i shkrimit në memorie dhe kashi me dy nivele janë thjesht shtresa nxitëse që mund të anashkalojnë në çdo kohë; node-i shërben shard-in vetëm përmes drejtuarjes ekskluzive me qirasë.

  Pavarësisht nëse çdo node llogaritës pëson shkëputje të papritur të energjisë, ç'aktivizim ose heqje direkte nga shërbimi, nuk kërkon asnjë ndërhyrje manuale as për kopjimin e diskut lokal.

  Pas skadimit të qirasë së node-it të vjetër (në default 15 sekonda, configurohme sipas nevojës) ose pas ndalimit vullnetar me kalim të detyrave, node-t e tjerë në cluster morin automatikisht shard-in: fillimisht, numri i epokës rritet atomikisht në shtresën e ruajtjes objekteve për të ngritur një barrierë, duke e refuzuar direkt çdo shkrim të vonuar që mund të jetë mbetur nga node-i i vjetër, për të parandaluar split-brain; pastaj, lexohet lista më e re nga ruajtja objektore dhe riprodohet logu i pa-shkrirë në disk, duke rikthyer shërbimin shpejt.

- Garancia e qëndrueshmërisë (zero humbje për transaksione të dërguara):

  Çdo transaksion dërgimi në bazën e të dhënave relacionale — pavarësisht nëse brenda një shard-i apo ndër shard-e — detyrohet të ndjekë rrugën e dërgesës sinxhronike në grup: logat e parashkrirjes të disa transaksioneve paralele bashkohen në grupe, dhe duhet të pritet derisa shkrimi i qëndrueshëm të kryhet në shtresën e ruajtjes objekteve dhe të miratohet, para se t'i kthehet klientit suksesi i dërgesës.

  Në cluster me shumë node, logat kalojnë përmes diskut me redundancë të shumëfishtë në nivelin e poshtëm; aq kohë klienti ka marrë `COMMIT` me sukses, edhe nëse node-i i llogaritjes humbet energjinë një milisekondë më vonë, të dhënat e dërguara nuk humbin kurrë (zero humbje të të dhënave), ndërsa transaksionet e padërguara anashkalojnë automatikisht pas rikuperimit.

  Motori bazë me çelës-vlerë mban gjithashtu një modalitet opsional diskut asinkron në grupe, i përshtatshëm për skenarë kash-i që tolerojnë humbje të të dhënave në një dritare shumë të shkurtër dhe kërkojnë përpunim maksimal; ndërsa transaksionet standarde SQL garantojnë rreptësisht diskun sinxhronik.

## Implementimi i transaksioneve të shpërndara

- Pa orar qendror dhe me snapshote shumëversion:

  AnyDB nuk varet nga një server qendror orari i veçantë, duke shmangur butelhon qendror me një pikë dështimi dhe rrethimin e shtesë për marrjen e sinjaleve kohore midis node-ve.

  Çdo node përdor orarin logjik hibrid (HLC) për të gjeneruar sinjale kohore globale monotone rritëse; të gjitha të dhënat ruhen me shumëversion sipas çelësit + sinjalit kohor, pyetjet e leximit shkojnë direkt te versioni i duhur snapshott, dhe leximi me shkrim nuk pengohen njëri-tjetri.

- Bufëri lokal i shkrimit dhe pika ruajtjeje të lehta:

  Ndryshimet gjatë ekzekutimit të transaksionit ruhen fillimisht në shtresën lokale mbuluese, duke mos e ndotur ruajtjen bazë para dërgesës.

  `SAVEPOINT`-et e vizatuar dhe anashkalimi lokal heqin vetëm çelësit e ndryshuar nga vetë nën-transaksioni; kostoja është proporcionale me vëllimin e ndryshimeve në nën-transaksion, e përshtatshme për logjikë biznesore komplekse dhe trajtim të përjashtimeve.

- Rruga e shpejtë me zero koordinim për një shard:

  Shumica e transaksioneve brenda njëbazeve ose një-shard-eve nuk kërkojnë ngritjen e dërgesës komplekse me dy faza.

  Nëse në kohën e dërgesës të gjitha ndryshimet bien brenda të njëjtit shard, motori validon në mënyrë seri konfliktet e shkrimit dhe kushtet paraprakisht brenda shard-it; me një shkruam logje sinxhronik në grup, ndryshimet bëhen atomikisht në fuqi — pa regjistrime shtesë të gjendjes së transaksionit dhe pa kosto koordinimi ndër node.

- Dërgesa me dy faza ndër shard-e sipas nevojës:

  Kur një transaksion ndryshon shumë shard-e njëherësh, ngritet automatikisht në dërgesë me dy faza, ku çelësi kryesor shërben si pikë dërgese atomike e vetme:

  Faza e parë (përgatitja): shkruhen paralelisht gjilpërat e qëllimit të qëndrueshme (të cilat registrojnë pozicionin e çelësit kryesor dhe kohën e skadimit) dhe regjistrat në pritje në të gjitha shard-et pjesmarrëse, me disk sinxhronik; nëse ndonjë shard zbulon konflikt, ndalet menjëherë dhe pastron gjilpërat e qëllimit.

  Faza e dytë (dërgesa atomike e çelësit kryesor): shkruhet gjendja "e dërguar" me sinjalin kohor të dërgesës në shard-in e çelësit kryesor, me disk sinxhronik. Sa herë që kjo fazë ka sukses, transaksioni i shpërndarë i gjithë shpallet atomikisht në fuqi; edhe nëse node-i koordinator rën në atë çast, kërkesat e mëvonshme që lexojnë gjilpëra të qëllimit të mbetura do të kërkojnë automatikisht gjendjen e çelësit kryesor, duke e shtyrë dërgesën ose pastruar gjilpërat e skaduara.

  Faza e tretë (fuqizim në shard-et ndihmëse): paralelisht, gjilpërat e qëllimit në shard-et e tjera pjesmarrëse kthehen në versione zyrtare të të dhënave dhe regjistrat e gjilpërave pastrohen.

- Nivelë të plotë izolimi dhe gjilpëra rreshtesh pesimiste:

  Mbështet natyrshëm standardet e PostgreSQL: `READ COMMITTED` (parazgjedhur, çdo deklarim lexon snapshottin më të fundit të dërguar), `REPEATABLE READ` (izolim me snapshott në nivel transaksioni) dhe `SERIALIZABLE` i shpërndarë (validim i multimit të lexuar dhe epokës së predikateve në kohën e dërgesës, për të parandaluar devijimin e shkrimit).

  Mbështeten gjithashtu gjilpërat rreshtesh pesimiste `SELECT ... FOR UPDATE` dhe `FOR SHARE`; përditësimet e rresheve me konkurrencë të lartë hyjnë direkt në radhë për gjilpërë, duke shmangur përsërritjet optimiste me humbje kohë.

## Baza të pandallta e të dhënave dhe tabela të pandallta

PostgreSQL natyrshëm, çdo herë kur ndërton një bazë apo tabelë të re, krijon direktori të ri, disa skedare fizike dhe kopjon direktorinë sistemin në sistemin e skedarëve, duke zënë disa MB hapësirë diski dhe memorie rezidente konsiderable, si edhe disa deskrues skedarësh; duke arritur në dhjetëra mijëra, node-et rënë nën.

Në AnyDB, çdo organizatë, bazë e të dhënave dhe tabelë është thjesht një prefiks i lehtë numerik në hapësirën e unifikuar të renditur të çelëseve; të gjitha të dhënat e rresheve, indekset dhe direktorinët sistemik ruhen me kodim të unifikuar çelës-vlerë.

Ndërtimi i bazave dhe tabelave nuk krijon skedare fizike, nuk ndan proces të pavarur apo puse memorieje fiks: ndërtimi i një organizate të zbrazët apo bazë të zbrazët shton vetëm rreth 1 KB metadatenë në disk; ndërtimi i një table të zbrazët shton vetëm disa qindra bajte metadatash strukturore.

Metadatat dhe bllokat e të dhënave në kohën ekzekutimi ngarkohen sipas nevojës dhe heqin vetisht kur janë pa veprimtari. Edhe nëse cluster-i mban dhjetëra mijëra baza e tabela të krijuara nga agjentë dhe të fshira gjatë kohe, kostoja e memorieje pa kërkesa është afërsisht zero; me kërkesa, përgjigja është menjëherë, dhe kur vëllimi i punës shpërthen, mekanizmi i njëjtë i shard-imit bazë zgjerohet automatikisht horizontalisht.

## Planifikim afatgjatë

Më vonë do të zgjerohet mbështetja e protokolleve Valkey, MariaDB dhe Oracle mbi të njëjtën bazë.

Kjo nuk është thjesht futja e shumë bazave të të dhënave në të njëjtin proces, por rrjedh nga dizajni bazë i zinxhirë:

- Zinxhirimi i protokollit nga ruajtja dhe ekzekutimi:

  Ruajtja objektore, çelës-vlera e transaksioneve të shpërndara, indekset, kërkimi i tekstit të plotë si edhe planifikuesi dhe ekzekutori e përgjithshëm i pyetjeve SQL, të gjitha janë të zinxhiruara nga protokollat konkrete të bazave të të dhënave.

  Për të lidhur një protokol të ri baze të të dhënave, mjafton të zbatohet protokolli përkatës rrjeti dhe përshtatja e dialektit sinaksor, duke ripërdorur drejtpërdrejt bërthamën e provuar të ruajtjes dhe ekzekutimit.

- Izolim i unifikuar shumëqirësi dhe hapësirash çelësesh:

  Dëgjimi rrjet, izolimi i organizatave, validimi i lejeve dhe matja në kohë reale e përdorimit janë abstraktuar që nga fillimi sipas llojit të motorit; protokollat e ndryshme ruajnë të dhënat me prefikse të pavarura hapësirash çelësesh, pa ndikuar njëri-tjetri.

  Kur të aktivizohen shumë protokolle baza të të dhënave në të ardhmen, do të duhet të mbahet vetëm cluster-i i njëjtë i ruajtjes dhe sistemi i operimit, pa nevojë për vendosje dhe siguri të veçme për çdo bazë të të dhënave.

## Hapi tjetër

- [Kohë ekzekutimi i funksioneve dhe shërbime zgjerimi](./runtime.md): Zbuloni funksionet pa server në të njëjtin proces, detyrat e kohëzavarueshme dhe infrastrukturën pas-mbulese të faqeve të internetit.
- [Aktivizimi i PostgreSQL dhe lejet](../pg/provision.md): Krijimi i organizatave, bazave të të dhënave, rollet dhe aktivizimi i zgjerimeve të brendshme.
- [Lidhja dhe përdorimi i përditshëm](../pg/usage.md): Përdorimi i `psql`, drejtuesve gjuhësor, kërkimit vektorik, detyrave të kohëzvarueshme dhe pyetjeve për fatura.
- [Cluster në prodhim](../deploy/cluster.md): Vendosje e cluster me disponueshmëri të lartë me tre node ose me ndarje ruajtje/llogaritje.
