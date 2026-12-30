<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Kliko për të provuar AnyDB bazën e të dhënave të shpërndarë" />
    </picture>
  </a>
</p>

# AnyDB

Në epokën e inteligjencës artificiale, përdoruesi kryesor i bazave të të dhënave po kalohet nga njeriu te agjenti.

Një bisedë, një detyrë, një gjenerim aplikacioni — bazat e të dhënave krijohen çdo kohë, çdo vend, me rritje të vazhdueshme.

Ky model i ri me baza të pafundme të të dhënave po thyen drejtpërdrejt arkitekturën tradicionale:

- Vëllimi masiv i bazave mikro që nuk mund të mbahet:

  Bazat tradicionale shpërndajnë procese, memorie të përbashkët dhe pulesh lidhjeje sipas instancës dhe, edhe kur nuk punojnë, zënë sasi të madhe memorie.

  Përballë bazave mikro të pafundme që krijohen në çdo çast dhe futen në gjumë për periudha të gjata, as hardware-i as faturat nuk dalin në rrugë.

- Kompleksitet i lartë i operacioneve:

  Me uljen e vazhdueshme të kostoje së zhvillimit, "një fjali = një faqe interneti" po bëhet normalitet.

  Ndërtimi i mjediseve dhe konfigurimi i çelëseve për agjentët po bëhen kosto e re e operacioneve.

  Baza e të dhënave, ruajtje objekteve, domain, çertifikata, email dhe detyra me orar — etj., etj.

  Shërbime të shumta që çdo e punon vetë, me kosto të lartë rimbajtjeje.

- Skalshmëri e kufizuar:

  Zgjidhje si [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) bazohen në SQLite dhe ruajtje objekteve; fillojnë lehtë, por kufiri i kapacitetit për bazë të vetme është vetëm 10 GB, dhe shkrimi bllokohet nga serializmi në një pikë të vetme.

  Ço herë që një aplikacion i krijuar në një çast përjeton shpërthim trafiku dhe rritje të dhënash, shpejt godet tavanin arkitektonik të kapacitetit dhe përpunimit.

Një epokë e re kërkon një arkitekturë të re.

AnyDB u krijua pikërisht për këtë — e ndërtuar nga zero në Rust.

## Arkitektura teknike

AnyDB = ruajtje objekteve + baza e të dhënave + runtime pa server + detyra me orar + server email + kërkesë automatike çertifikatash + zgjidhje domainesh + …

### Shtresë ruajtjeje e objekteve

Shtresa e ruajtjes është baza e qëndrueshme e tërë sistemit. Dizajn me nyje me baraz, pa varësi nga shërbime të jashta për konsensusin. Të dhënat ruhen me kode fshirjeje dhe kompresim tërthor me kufij, me mbështetje për zgjerim termik online pa ndalesë.

#### Përputhshmëri me protokolin S3

- Interfase standarde, gati për përdorim:

  Për jashtë, përputhshmëri natyrale me protokolin S3: autenti me nënshkrime, ngarkim me fragmente, kontroll i versioneve, kriptim në server, politika qasjeje, konfigurim kufijesh dhe pastrim automatik me skadim.

  Klientët dhe mjetet ekzistuese S3 në çdo gjuhë lidhen pa asnjë ndryshim.

- Optimizim i përbashkët për objekte të vogla dhe të mëdha:

  Objektet e vogla pabazohen automatikisht para shkrimit, duke parandaluar që miliona skedare të vogla të shkatërrojnë indeksen; objektet e mëdha përdorin lexim-shkrim me rrënjë, pa mbajtur skedarin e tërë në memorie.

  Metadaten e bukave dhe objekteve ripërdorin shtresën e shpërndarur çelës-vlerë, ndërsa blloqet aktuale të të dhënave shkruhen drejtë në shtresën e ruajtjes.

#### Ruajtje me kode fshirjeje

- Konfigurim fleksibël sipas madhësisë së clusterit:

  Kodi i fshirjes e ndan një skedar në `K` blloqe të dhënash dhe llogarit `M` blloqe verifikimi, gjithsej `K+M` fragmente, të shpërndara në nyje ose disqe të ndryshme.

  Qofshin blloqe të dhënash apo blloqe verifikimi, derisa të dëmtohen jo më shumë se `M` njëkohësisht, çdo `K` fragmente të mbetura mjaftojnë për të rindërtuar të dhënat origjinale.

  P.sh. `2+1` = 3 fragmente, nëse 1 dëmtohet, 2 të tjerat mjaftojnë për rimëkthim; `4+2` = 6 fragmente, edhe 2 të dëmtuara njëkohësisht, rimëkthehet plotësisht.

  Në një makinë e vetme, shkrimi direkt (`1+0`), pa asnjë redundancë shtesë.

  Sa më shumë nyje në cluster, aq më shumë blloqe të dhënash mbratin blloqet e verifikimit, dhe kostoja e ruajtjes efektive për njësie bie.

  Cluster i vogël me 3 nyje: `2+1`, mjafton 1.5x hapësirë, 50% më pak disqe se tre kopje. 6+ disqe: `4+2`, në të njëjtën 1.5x hapësirë toleron dëm të dy disqeve njëkohësisht. 10+ disqe: `8+2` ose `16+4`, vetëm 1.25x hapësirë, 58%+ më pak disqe se tre kopje.

- Anash i disqeve të ngadaltë dhe lexim paralel:

  Sistemi ndjek në kohë reale shëndetin e çdo disku dhe i anash automatikisht atyre të ngadaltë ose me dëmtime.

  Në lexim, shumë disqe nxjerrin paralele — sapo mblidhen `K` fragmente, të dhënat plotësohen menjëherë, pa qenë të rënga nga një disk i ngadaltë.

- Vetë-shërim në sfond dhe lëvizje automatike:

  Inspektime periodike në sfond zbulojnë dhe riparojnë fragmentet e të dhënave të dëmtuara ose munguese.

  Kur zëpërshembjen e lartë të lexim-shkrimit në rrugë, detyrat e vetë-shërimit ulin automatikisht shpejtësinë dhe i japin vend punës kryesore, pa zënë gjerësinë e bandës.

#### Kompresim i rregullt me kufij

- Kompresim me klasë të nixa / të ftoha:

  Në bazë përfshihen `mzstd` (Zstandard) dhe LZ4, të dyja me zbatim të pastër në Rust.

  Të dhënat e nixa: kompresim ultra-shpejt për latencë të ulët; të dhënat mesatare-të ftoha: `mzstd` me raport kompresimi të lartë dhe mbështetje për fjalor të përbashkët. Për të dhëna të zakonshme si regjistra bazash, JSON, logje dhe tekst, zakonisht ruhet edhe 50%–75% hapësirë.

- Anash automatik i të dhënave të pakomprimuara:

  Identifikim automatik i formateve të komprimuara si JPEG, PNG, WebP, MP4, GZIP dhe të dhënave me entropi të lartë të kriptuara — nëse nuk komprimohen, ruhen siç janë në disk, pa harxhuar CPU; edhe kur fitimi i kompresimit është minimal, ruhet teksti origjinal.

- Ulje shtesë e kostos:

  Kodi i fshirjes kombinuar me kompresimin e rregullt, krahasuar me tre kopje pa kompresim, hapësira e diskut për tekst dhe të dhëna të strukturuara zakonisht bie në 1/4 deri në 1/8 e origjinalit.

#### Zgjerim termik online dhe tërheqje e bukur

- Përditësim i gjendur të re nën nxitje (p.sh. nga `2+1` në `8+2`):

  `K+M` i gjendur të ruajtur është i fiksuar në disk — zgjerimi nuk kërkon rifreskim të disqeve të vjetra.

  Pas zgjerimit nga një cluster i vogël, mjafton të bashkosh makinat e reja në një grup të re me proporcione më ekonomike (p.sh. `8+2`). Sistemi bën parakontroll: të gjitha nyjet e reja online, numri i disqeve përputhet, adresat pa konflikt — dhe pastaj online-ohet në mënyrë atomike, pa asnjë ndërprerje shërbimi.

  Çdo nyje monitoron vazhdimisht ndryshimet e topologjisë së clusterit në sfond; kur shtohet, hiqet një nyje ose ndryshohet adresa, lidhjet rifreskohen automatikisht në nxitje, pa nevojë për restartim shërbimi.

- Drejtim me peshë i të dhënave të reja:

  Çdo grup mund të rregullojë veçmas peshën e shkrimit. Pas online-imit të grupit të ri, rrit peshën — të dhënat e reja rrjedhin automatikisht te ai, ndërsa të dhënat e vjetra mbeten në grupin origjinal dhe lexohen siç para.

- Zbrazje me shpejtësi të kufizuar dhe pensionim i sigurt i gjendur të vjetra:

  Kur të pensionosh një grup të vjetër `2+1` ose të heqësh një makinë të vjetër, vendos peshën e grupit të vjetër në 0 për të hyrë në gjendje zbrazjeje.

  Në sfond, të dhënat e vjetra migrohen në grupin e re me kufizim shpejtësie, me vazhdim nga pikë ndërprerjeje dhe kontroll i përmbajtjes; pas ndërrimit të indeksit, fshihen të dhënat e vjetra. Shkrimet paralele anashen automatikisht — sapo zbrazet, grupi i vjetër mund të pensionohet ose makina të rikthehet me siguri.

#### Protokolle konsensuse dhe rrugëzim koherent

- Konsensus dëshmitar QuePaxa:

  Bazuar në [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) të zhvilluar nga ne, menaxhon anëtarët e clusterit, përkatësinë e fragmenteve dhe ndërrimin kryesor-dukur, pa varësi nga një cluster metadata i veçantë.

  Në kushte normale, një rrugim rrjeti mjafton për të konfirmuar dërgesën; tek ndryshimet rrjeti ose dështimet nyjesh, konvergjenca ndodh automatikisht, duke parandaluar ndarjen e trureve.

- Rrugëzim koherent MementoHash:

  Bazuar në [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), fragmentet mapohen në mënyrë uniforme në nyjet, pa nevojë për një unazë të rëndë nyjesh virtuale.

  Kur shtohet ose hiqet një nyje, transferohet vetëm pjesa e ndikuar e të dhënave, duke shmangur zhvendosje masive në të gjithë rrjetin nga zgjerimi.

#### Direktori lokal dhe shkrim i drejtpërdrejtë në disk të zhuritur Linux

Për zhvillim dhe deploy lehtë, lexim-shkrim direkt në direktorinë lokale, gati për përdorim menjëherë.

Klasteret prodhuese të Linux-it mund t'i marrin drejtpërdrejt nën kontroll disqet e zhveshura, duke anashkaluar sistemin e skedarëve për të zvogëluar harxhimet shtesë.

### Shtresa e bazës së të dhënave relacionale

Mbi shtresën e ruajtjes së objekteve ndërtohet një bazë e të dhënave relacionale e shpërndarë, me përputhshmëri origjinale me PostgreSQL, që bashkon lehtësinë e përdorimit në një makinë të vetme me aftësinë për zgjerim horizontal.

#### Përputhshmëria me PostgreSQL

- Përputhshmëri origjinale me protokollin dhe ekosistemin:

  Përputhshmëri direkte me protokollin e linjës së PostgreSQL; mund të lidhet pa probleme me `psql` dhe driverat ekzistues të gjuhëve të ndryshme, pa qenë nevoja të rishkruhet kodi i biznesit.

  Mbështet transaksione të plota, optimizimin e pyetjeve, ndryshimin online të skemave dhe replikimin logjik; përveç funksionimit si bazë kryesore e pavarur, mund të abonohet edhe në rrjedhat ekzistuese të replikimit logjik të PostgreSQL për backup, shpërndarjen e vetëm-lexuesit ose migrimin e butë.

- Shtojca të integruara, gati për përdorim:

  I kemi ripërsëritur me Rust shtojcat e mëposhtme të përdorura shpesh në PostgreSQL dhe i kemi integruar drejtpërdrejt në motor; nuk nevojiten libra dinamikë të jashtëm dhe aktivizimi bëhet thjesht me `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): Ruajtja e vektorëve dhe kërkimi i ngjashmërisë, për memorien e agjentëve inteligjentë dhe kërkimin semantik.
  - [pg_cron](https://github.com/citusdata/pg_cron): Detyra të integruara me orar në bazën e të dhënave, që ekzekutojnë SQL në intervale të përcaktuara sipas sintaksës standarde Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Përputhja e paqartë e tekstit dhe kërkimi i ngjashmërisë bazuar në trigramë.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Funksione të zakonshme kriptografike, si hasimi, enkriptimi dhe përmbledhjet kriptografike.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Gjeneron UUID-je unike globalisht në formate të ndryshme standarde.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Lloj vargu që shpërfill dallimin ndërmjet shkronjave të mëdha dhe të vogla, i përdorur shpesh për adresa emaili dhe emra përdoruesish.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Heq shenjat e theksimit nga karakteret e gjuhëve të ndryshme, për të lehtësuar kërkimin e unifikuar.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Llogarit distancën e redaktimit dhe afërsinë fonetike ndërmjet vargjeve.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Ruajtja e një koleksioni të lehtë çelës-vlerash brenda një kolone të vetme.

  Për më tepër, motori mbështet në mënyrë origjinale kërkimin e plotë të tekstit në kinezisht dhe në gjuhë të tjera, si dhe ofron një shtresë origjinale përputhshmërie për zgjerime C, duke mundësuar ngarkimin sipas nevojës të shtojcave të jashtme të PostgreSQL.

#### Motor çelës-vlerë i ndërtuar mbi ruajtjen e objekteve

- Motor i shpërndarë i orientuar drejt ruajtjes së objekteve (shih [SlateDB](https://github.com/slatedb/slatedb)):

  Bazat tradicionale të të dhënave i shkruajnë drejtpërdrejt tabelat dhe indekset si një grumbull skedarësh vendorë, ndaj kufizohen nga kapaciteti i një makine të vetme dhe nga numri i deskriptorëve të skedarëve.

  AnyDB ndjek idenë e [SlateDB](https://github.com/slatedb/slatedb) dhe e ndërton drejtpërdrejt motorin e shpërndarë LSM mbi shtresën e ruajtjes së objekteve: shkrimet hyjnë fillimisht në regjistrin e parashkrimit, ndërsa pas shkarkimit të të dhënave në disk formohen skedarë të pandryshueshëm të renditur të të dhënave dhe lista të versioneve; të gjitha depozitohen në shtresën e ruajtjes së objekteve.

  Krahasuar me bazat tradicionale të të dhënave të shpërndara me tri kopje (ku të dhënat ruhen në tri kopje dhe secila ndërthuret përsëri), vendosja e drejtpërdrejtë mbi ruajtjen e objekteve trashëgon natyrshëm përparësitë e kodit të fshirjes dhe kompresimit transparent, duke kursyer më shumë se gjysmën e hapësirës së diskut dhe duke eliminuar harxhimet shtesë të shkrimeve dhe fuqisë llogaritëse që shkaktohen nga ndërthurja e shumëfishtë e kopjeve.

  Bashkimi i skedarëve të të dhënave në sfond dhe mbledhja e plehrave kryhen vetëm një herë; procesi mund t'u ndahet edhe procesit të pavarur `anydb-compactd`, të vendosur në makina të lira, për t'u përfunduar asinkronisht, pa zënë CPU-në dhe brezdhurimin e diskut të pyetjeve online.

- Integrimi i ruajtjes së objekteve me motorin e bazës së të dhënave eliminon harxhimet e thirrjeve nga larg:

  Zgjidhjet e zakonshme tregu që ndërthurin bazën e të dhënave me ruajtjen e objekteve në cloud, për çdo shkarkim regjistrimi ose rikthim të të dhënave të ftohta, duhet të përdorin thirrje HTTPS drejt shërbimit të jashtëm S3; pas zgjidhjes së emrit të domain-it, dorëzimit të kriptimit, verifikimit të nënshkrimit dhe përcjelljes nga porta, një kërkesë e vetme zakonisht kërkon 10 deri në 50 milisekonda, ndërsa vlerat e fundit mund të arrijnë 50 deri në 150 milisekonda ose më shumë; shkrimet me frekuencë të lartë krijojnë gjithashtu fatura të konsiderueshme për thirrjet e ndërfaqes.

  AnyDB i integron ruajtjen e objekteve dhe motorin e bazës së të dhënave në të njëjtin sistem, duke anashkaluar plotësisht zinxhirin e portës së jashtme S3:

  Në një makinë të vetme ose në një nyje ku llogaritja dhe ruajtja janë të integruara, motori i bazës së të dhënave thërret drejtpërdrejt shtresën e ruajtjes së objekteve brenda të njëjtit proces, pa asnjë harxhim për serializimin e rrjetit dhe duke përdorur drejtpërdrejt leximin/shkrimin vendor NVMe; një udhëtim i vetëm shko e kthehet zgjat rreth 0.1 deri në 0.5 milisekonda.

  Në një klaster me shumë nyje, edhe kur leximi dhe shkrimi kryhen ndërmjet makinave të ndryshme, nyjet komunikojnë drejtpërdrejt përmes lidhjeve të gjata binare të lehta QUIC (në rrjetin e brendshëm përdoret transmetimi i drejtpërdrejtë pa kriptim, i shoqëruar nga verifikimi CRC32C; kur kalohet në internetin publik, aktivizohet sipas nevojës autentikimi me kriptim TLS dypalësh); brenda një rrjeti lokal, një udhëtim i vetëm shko e kthehet zgjat zakonisht 0.5 deri në 2 milisekonda.

  Sipas vlerësimeve të përgjithshme, krahasuar me arkitekturën që përdor ruajtje të jashtme objekteish në cloud, AnyDB mund të ulë zakonisht vonesën me 10 deri në 50 herë në dy rrugët kryesore — sinkronizimin e regjistrave të transaksioneve në disk dhe rikthimin e të dhënave të ftohta për pyetje — duke e ulur atë nga disa dhjetëra milisekonda në nën-milisekonda ose 1 deri në 2 milisekonda; njëkohësisht, eliminon plotësisht tarifat e kërkesave me pagesë të ruajtjes së jashtme të objekteve.

  Në testet standarde YCSB me 8 bërthama, vonesa mediane e kërkimeve pikësore SQL në fund të zinxhirit është rreth 0.13 milisekonda, ndërsa vonesa mediane nën ngarkesë të përziera leximi-shkrimi është rreth 0.86 milisekonda; përgjigjja e përgjithshme i afrohet nivelit të një baze të dhënash vendore.

#### Keshë e përzier me dy nivele dhe lexim i ftohtë sipas nevojës

- Keshë e përzier me dy nivele, me memorie dhe disk vendor (shih [foyer](https://github.com/foyer-rs/foyer)):

  Për të përfituar njëkohësisht nga kostoja e ulët dhe kapaciteti i pakufizuar i ruajtjes së objekteve, si edhe nga vonesa e ulët e një baze të dhënash vendore, motori implementon, duke ndjekur [foyer](https://github.com/foyer-rs/foyer), një keshë të përzierë me dy nivele pa kyçje për çdo bërthamë.

  Niveli i parë përdor keshën `S3-FIFO` në memorie, ndërsa niveli i dytë përdor keshën e diskut vendor NVMe; një filtrues frekuence lejon që në disk të ruhen vetëm blloqet e të dhënave të nxehta që aksesohen vazhdimisht, duke shmangur që skanimet e rralla të tabelave të mëdha të zbrazin keshën e nxehtë.

  Kërkesat konkurrente për rikthimin e të njëjtit blloq të dhënash bashkohen dhe hiqen automatikisht nga përsëritjet, për të parandaluar kolapsin e keshës kur të dhënat e nxehta skadojnë.

- Lexim i ftohtë sipas nevojës, me granularitet të hollë:

  Kur një pyetje e ftohtë nuk gjen të dhëna në keshë, nuk është e nevojshme të shkarkohet i gjithë skedari i të dhënave.

  Kërkimet pikësore shkarkohen me saktësi sipas blloqeve standarde prej 16 KB (të rregullueshme nga 4 KB deri në 64 KB); kur lexohet për herë të parë skedari i ftohtë nga fundi, indeksi dhe filtri rikthehen bashkë në një transferim të vetëm prej 64 KB.

  Skanimi i diapazonit i bashkon automatikisht blloqet fqinje në lexime të vazhdueshme deri në 1 MB, duke ekuilibruar vonesën e nisjes së ftohtë me prodhueshmërinë e renditur.

#### Llogaritje pa gjendje dhe garancione të ruajtjes së përhershme

- Shtresa e llogaritjes është pa gjendje; zgjerohet ose tkurret çdo kohë dhe ndalimet nuk sjellin barrë:

  Pylli SQL, përgjegjës për lidhjet dhe ekzekutimin e pyetjeve, është plotësisht pa gjendje; nuk ruan asnjë të dhënë të përhershme lokalisht dhe nyjet mund të shtohen ose hiqen sipas trafikut.

  Nyjet llogaritëse çelës-vlerë që mbajnë leximin dhe shkrimin e fragmenteve gjithashtu nuk mbështeten te disku lokal për ruajtjen e të dhënave autoritative: tamponi i shkrimit në memorie dhe dy nivelet e keshës janë vetëm shtresa shpejtimi që mund të hiqen çdo kohë; nyja shërben fragmentin vetëm përmes drejtueshmërieje ekskluzive me qira.

  Nëse ndonjë nyje llogaritëse humbet papritur energjinë, mbyllet me forcë ose tërhiqet drejtpërdrejt, nuk kërket as ndihmë manuale, as kopjim i diskut lokal.

  Kur qiraja e nyjes së vjetër skadon (parazgjedhje 15 sekonda, konfigurohme sipas nevojës) ose pas dorëzimit vullnetar ndërmjet ndalimit, nyjet e tjera në klaster e marrin automatikisht përsipër fragmentin: fillimisht rritin atomikisht numrin e epokës në shtresën e ruajtjes së objekteve për të ngritur një barrierë dhe për të refuzuar drejtpërdrejt shkrimet e vonuara që mund të kenë mbetur nga nyja e vjetër, duke parandaluar ndarjen e trurit; më pas lexojnë inventarin më të fundit nga ruajtja e objekteve dhe ripërsërisin regjistrat që nuk janë shkruar ende në disk, duke rivendosur shërbimin me shpejtësi.

- Garancia e ruajtjes së përhershme (zero humbje për transaksionet e konfirmuara):

  Të gjitha konfirmimet e transaksioneve të bazës së të dhënave relacionale — qofshin brenda një fragmenti ose midis fragmenteve — kalojnë detyrimisht përmes rrugës së konfirmimit të grupit sinkron: regjistrat e parashkrimit të shumë transaksioneve të njëkohshme bashkohen në grupe dhe klientit i kthehet konfirmimi i suksesshëm vetëm pasi të dhënat të jenë shkruar përhershëm në shtresën e ruajtjes së objekteve dhe të jetë marrë konfirmimi.

  Në një klaster me shumë nyje, regjistrat ruhen me redundancë në shumë makina në nivelin e poshtëm; sa kohë klienti merr konfirmimin e suksesshëm të `COMMIT`, të dhënat e konfirmuara nuk humbasin kurrë (zero humbje të dhënash), edhe nëse nyja e llogaritjes humbet energjinë në milisekondën tjetër; transaksionet e pakonfirmuara anulohen automatikisht pas rikuperimit nga dështimi.

  Motori bazë çelës-vlerë ruan gjithashtu një modalitet opsional shkrimi në disk asinkron në grupe, i disponueshëm për skenarë të llojit keshë që tolerojnë humbjen e të dhënave brenda një dritareje shumë të shkurtër dhe kërkojnë prodhueshmëri maksimale; ndërsa transaksionet standarde SQL garantojnë domosdoshmërisht shkrim sinkron në disk si parazgjedhje.

#### Zbatimi i transaksioneve të shpërndara

- Pa kohëzimmër qendror dhe me snapshote me shumë versione:

  AnyDB nuk mbështetet te një server i pavarur qendror për kohëzimmje, duke shmangur butellogjin e pikës së vetme qendrore dhe udhëtimet shtesë për marrjen e vulave kohore midis nyjeve.

  Çdo nyje përdor një orë logjike të përzier (HLC) për të gjeneruar vula kohore globale monotonisht rritëse; të gjitha të dhënat ruhen me shumë versione sipas çelësit plus vulës kohore, kërkesat e leximit marrin drejtpërdrejt versionin përkatës të snapshotit, dhe leximi me shkrim nuk pengojnë njëri tjetrin.

- Tampon lokal i shkrimit dhe pika ruajtjeje të lehta:

  Ndryshimet gjatë ekzekutimit të transaksionit ruhen fillimisht në shtresën vendore të mbulimit dhe nuk ndotin ruajtjen e poshtme para konfirmimit.

  `SAVEPOINT`-et e ndërthurura dhe anulimet lokale anulojnë vetëm çelësat e ndryshuar nga nën-transaksioni përkatës; kostoja është proporcionale me sasinë e ndryshimeve të nën-transaksionit, e përshtatshme për logjikë të ndërlikuar biznesi dhe trajtim të gabimeve.

- Rruga e shpejtë pa koordinim për fragment të vetëm:

  Shumica dërrmuese e transaksioneve që prekin vetëm një bazë të dhënash ose një fragment nuk kanë nevojë të nisin konfirmimin e ndërlikuar me dy faza.

  Gjatë konfirmimit, nëse të gjitha ndryshimet bien brenda të njëjtit fragment, motori verifikon në mënyrë seriale brenda fragmentit konfliktet e shkrimit dhe parakushtet, pastaj i bën ato të vlefshme atomikisht duke shkruar në regjistër me një konfirmim të vetëm të grupit sinkron, pa shënime shtesë të gjendjes së transaksionit dhe pa kosto koordinimi ndërmjet nyjeve.

- Konfirmim me dy faza midis fragmenteve sipas nevojës:

  Kur një transaksion ndryshon njëkohësisht shumë fragmente, ai ngrihet automatikisht në konfirmim me dy faza që përdor çelësin kryesor si pikë të vetme konfirmimi atomik:

  Faza e parë (përgatitja): Shkruhen paralelisht në të gjitha fragmentet pjesëmarrëse kyçet e qëllimit të përhershme (të cilat regjistrojnë pozicionin e çelësit kryesor dhe kohën e skadimit) dhe regjistrat e pezulluar, me shkrim sinkron në disk; nëse ndonjë fragment zbulon konflikt, ndërpren menjëherë dhe i pastron kyçet e qëllimit.

  Faza e dytë (konfirmim atomik i çelësit kryesor): Shkruhet gjendja e konfirmuar dhe vulat kohore të konfirmimit në fragmentin ku ndodhet çelësi kryesor, me shkrim sinkron në disk. Sapo kjo hapësirë të ketë suksese, i gjithë transaksioni i shpërndarë shpallet si i vlefshëm atomikisht; edhe nëse nyja koordinuese dështon në atë çast, kërkesat e mëvonshme që hasin kyçet e qëllimit të mbetura do të kontrollojnë automatikisht gjendjen e çelësit kryesor, duke e çuar përpara konfirmimin ose duke pastruar kyçet e skaduara.

  Faza e tretë (vlefshmëri në fragmentet anësore): Kyçet e qëllimit në fragmentet e tjera pjesëmarrëse shndërrohen paralelisht në versione zyrtare të të dhënave dhe regjistrat e kyçeve pastrhen.

- Nivelet e plota të izolimit dhe kyçet pesimiste të rreshtave:

  Mbështet natyrisht standardet e PostgreSQL: `READ COMMITTED` (parazgjedhje, çdo deklaratë lexon snapshotin më të fundit të konfirmuar), `REPEATABLE READ` (izolimi i snapshotit në nivel transaksioni) dhe `SERIALIZABLE` i shpërndarë (gjatë konfirmimit verifikon bashkësinë e lexuar dhe epokën e predikateve, duke parandaluar shtrembërimin e shkrimeve).

  Mbështet gjithashtu kyçet pesimiste të rreshtave me `SELECT ... FOR UPDATE` dhe `FOR SHARE`; përditësimet e rreshtave të nxehtë me konkurrencë të lartë radhitën drejtpërdrejt për të marrë kyçet, duke shmangur ripërpjekjet optimiste bosh.

#### Baza të dhënash dhe tabela të pakufishme

Në PostgreSQL-un origjinal, krijimi i çdo baze të dhënash ose tabele kërkon hapjen e një skedaroreje të re, shumë skedarë fizikë dhe kopjimin e katalogëve të sistemit në sistemin e skedarëve, duke zënë disa MB disk, memorie të qëndrueshme të konsiderueshme dhe deshues skedarësh; krijimi i dhjetëra mijëra prej tyre do ta mbizajtojë nyjen.

Në AnyDB, çdo organizatë, bazë të dhënash dhe tabelë është vetëm një parashfaqje e lehtë me numër në hapësirën e unifikuar dhe të renditur të çelësave; të gjitha të dhënat e rreshtave, indekset dhe katalogët e sistemit ruhen me kodim të unifikuar çelës-vlerë.

Krijimi i bazave të dhënave dhe i tabelave nuk krijon skedarë fizikë, nuk ndan procese të pavarura dhe nuk alokon grupe fikse memorie: krijimi i një organizate ose baze të dhënash bosh shton vetëm rreth 1 KB metadatash në disk; krijimi i një tabele bosh shton vetëm disa qindra baitë metadatash të strukturës së tabelës.

Metadatat dhe blloqet e të dhënave gjatë ekzekutimit ngarkohen sipas nevojës dhe hiqen automatikisht kur janë pa përdorim. Edhe nëse në klaster gjenden miliona baza të dhënash dhe tabela të krijuara nga agjentë inteligjentë që kanë qenë gjumë për kohë të gjatë, kostoja e memories kur nuk ka kërkesa është pothuajse zero; kur ka kërkesa, përgjigjja është e menjëhershme, dhe gjatë rritjes së papritur të biznesit, i njëjti mekanizëm bazë i fragmentimit zgjerohet horizontalisht automatikisht.

#### Planifikimi afatgjatë

Mëvonësh do të zgjerohet mbështetja për protokollet Valkey, MariaDB dhe Oracle mbi të njëjtën bazë.

Kjo nuk është thjesht vendosja e shumë bazave të dhënash në të njëjtin proces, por rrjedh nga dizajni i decizuar në nivelin bazë:

- Decizimi i protokollit nga ekzekutimi i ruajtjes:

  Ruajtja e objekteve, çelësi i transaksioneve të shpërndara, indekset, kërkimi i plotë i tekstit, si dhe planifikuesi dhe ekzekutuesi i përgjithshëm i pyetjeve SQL, janë të gjitha të decizuara nga protokollet specifike të bazave të dhënash.

  Për të integruar një protokol të ri baze të dhënash, mjafton të realizohet protokoli përkatës i rrjetit dhe përshtatja e dialektit sinktakor, duke ripërdorur drejtpërdrejt thelbin e vërtetuar të ruajtjes dhe ekzekutimit.

- Izolimi i unifikuar me qira të shumëfishtë dhe i hapësirës së çelësave:

  Dëgjimi i rrjetit, izolimi i organizatave, verifikimi i autorizimeve dhe matja në kohë reale e përdorimit janë abstraktuar që në dizajnin fillestar sipas llojit të motorit; protokolle të ndryshme ruajnë të dhënat sipas parashfaqjeshave të pavarura të hapësirës së çelësave, pa u ndikuar reciprokisht.

  Kur në të ardhmen aktivizohen protokolle të shumta bazash të dhënash, do të mjaftojë të mirëmbahet e njëjta klaster ruajtjeje dhe sistemi i operacionit, pa pasur nevojë të vendosen dhe të mbahen kopje rezervë veçmas për çdo bazë të dhënash.

### Shtresa e kohës së ekzekutimit të funksioneve pa server

Integron motorin me burim të hapur të Cloudflare [workerd](https://github.com/cloudflare/workerd) si shtresë ekzekutimi për funksione pa server, duke lejuar agjentët inteligjentë dhe zhvilluesit të vendosin logjikën e biznesit drejtpërdrejt pranë të dhënave.

- Lidhje të drejtpërdrejta në të njëjtin proces me bazën e të dhënave, ruajtjen e objekteve dhe postën:

  Funksionet ekzekutohen brenda të njëjtit sistemi shërbimesh të AnyDB dhe, përmes lidhjeve të integruara, mund të arrijnë drejtpërdrejt te baza e të dhënave e organizatës së tyre (vetëm lexim ose lexim-shkrim), te enët e ruajtjes së objekteve dhe te aftësia për dërgim postesh.

  Kodi i biznesit nuk ka më nevojë të ndërtojë vargje lidhjeje të jashtme dhe një grumbull çelësh API-ash palësh të treta, as të përballojë vonesat shtesë të kalimit përmes portaletit të rrjetit të jashtëm.

  Ofrohet gjithashtu menaxhim i çelësave të kriptimit, kërkesat standarde `fetch` dhe kontroll i politikave të rrjetit dalës.

- Publikim atomik dhe aktivizim i ngjarjeve përmes transaksioneve:

  Paketat e kodit publikohen dhe ndërrohen atomikisht përmes një liste versionesh, ndërsa gjatë vendosjes sinkronizohen automatikisht konfigurimet përkatëse të detyrave të programuara.

  Integron një mekanizëm aktivizimi të ngjarjeve bazuar në kutinë dërgimit të transaksioneve të bazës së të dhënave: kur biznesi shkron në bazë, ngjarja aktivizuese regjistrohet në të njëjtin transaksion, duke garantuar koherencë të rreptë midis konfirmimit të të dhënave dhe aktivizimit të funksionit; nëse dërgimi dështon, ripërpjekjet bëhen automatikisht me tërheqje eksponenciale.

- Izolimi me qira të shumëfishtë dhe gardhet e burimeve:

  Funcionon brenda një sandbox-i të izoluar V8, kontrollon numrin e instanceve paralele për bërës dhe kufizon memorinë e një instance (në gjendje të çeshtë 64 MB) si dhe kohëzgjatjen e një ekzekutimi (në gjendje të çeshtë 30 sekonda), për të parandaluar që skriptet e anormala të rrënjisën nyjen.

### Shtresa e detyrave me orar

Një shtresë e unifikuar e orarësisë, e ndërtuar mbi bazën e shpërndarë të çelës-vlerës; një inxhiniere e vetme mbulon njëkohësisht detyrat periodike të bazës së të dhënave dhe aktivizimet me kohëzgjatje të funksioneve pa server, pa nevojë për zbatim të veçantë të një sistemi të jashtëm të orarësisë.

- Përputhje me `pg_cron` dhe orarese ndërgjegjëse:

  Përputhje natyrale me `pg_cron` 1.6 brenda bazës së të dhënave; me SQL të standardizuar administroni detyrat periodike dhe ato njëherëshe, si dhe kërkoni historinë e ekzekutimeve.

  E njëjta inxhiniere e orarësisë aktivizon drejtpërdrejt sipas orarit funksione pa server ose rrugë ngjarjesh, e përshtatshme për pastrim periodik të të dhënave, raporte të përmbledhura me kohëzgjatje dhe aktivizime me kohëzgjatje të agjentëve.

- Mbrojtje e shpërndarë nga ekzekutime të përsëritura dhe vetëshërims nga dështet:

  Gjendja e orarësisë ruhet vazhdueshëm në copat e shpërndara të çelës-vlerës; përmes varrave të epokave të copave dhe koncesioneve të detyrave (në gjendje të çeshtë 30 sekonda) merret në dorë ekzekutimi.

  Çdo detyrë e skaduar në një moment të caktuar merret në dorë vetëm një herë, vetëm nga nyja kryesore e ligjshme; nëse nyja ekzekutuese rrënjitet mes shtegu, pas skadimit të koncesionit një nyje tjetër merr automatikisht në dorë—as nuk humbet ekzekutimi e as nuk përsëritet.

- Aktivizim me ngjarje të drejtuara dhe kontroll i paralelizmit:

  Lopata e orarësisë gjumëson dhe zgjohet me saktësi sipas kohës më të hershme të skadimit; përgjigjet menjëherë kur shkrrohet një detyrë e re ose bëhet ndërrim i copës, duke shmangur polinimin e pastër me frekuencë të lartë që konsumon CPU; njëkohësisht kufizon numrin maksimal të paralelizmit për nyje të vetme, duke parandaluar që aktivizimet e konsentruara të rrënisin poshtë.

### Mejl, çertifikata dhe analizë emrash domainesh

Për skenarin «një fjalë për të ngritur një faqe të plotë», aktivizohet sipas nevojes për të plotësuar infrastrukturën e zakonshme të rrugëve dhe komunikimit në backend-in e faqes, duke ndarë të njëjtën bazë ruajtjeje dhe sistem mirëqenies shumëdhënëse:

- Shërbim mejli: aktivizohet sipas nevojes aftësia e primit të mejleve të ardhura dhe dërgimit të mejleve, me mbështetje për përpunim të integruar me funksione pa server.
- Kërkesë automatike e çertifikatave: verifikim, ruajtje dhe shpërndarje qendrore e çertifikatave TLS të domaineve, duke thjeshtuar administrimin e HTTPS me shumë domaina.
- Analizë autoritare e domaineve: shërbim i integruar analizese autoritare UDP/TCP të domaineve, i cili bashkëvepron me bazën e të dhënave dhe ruajtjen e objekteve për strehim të plotë të faqes në një vetëm vend.

### Shtresa e administrimit shumëdhënëse

Mekanizmi i unifikuar shumëdhënëse kalon përmes të gjithë protokolleve, duke lejuar numra të mëdhenj organizatesh të ndajnë me siguri të njëjtën grua.

- Izolim i lehtë:

  Hapësira e të dhënave dhe mirëqeniet izolohen sipas organizatës dhe bazës së të dhënave; organizatat e inaktive zënë pothuajse asnjë thread rezident dhe asnjë memoria.

- Kufizime të kohës dhe kuartet:

  Mbështet kufizime të kohës në katër nivele—organizatë, bazë të dhënash, rol dhe sesion—dhe i kushton me njësi kuartet e burimeve të PostgreSQL dhe S3.

- Matje kohore reale:

  Sipas organizatës matet vazhdimisht përdorimi i llogaritjes, leximit-shkrimit dhe ruajtjes, duke e bërë të lehtë lidhjen direkte me faturimin dhe ndarjen e kostove.

### Si integrohen shtresat

Ngritja e shtresave nuk do të thotë shumë mikrosërvise që e dërgojnë aty këtu. AnyDB përmes dy mekanizmave i integron të gjitha aftësitë në një të vetme.

- Lidhje direkte brenda procesit dhe ndërrim i paditshëm midis nyjeve:

  Kur zbatohet në një nyje të vetme, shtresat thirren drejtpërdrejt brenda të njëjtit proces, pa koston e serializimit të rrugës.

  Pas ndarjes në shumë makina, të njëjtët interfase ndryshojnë automatikisht në thirrje rrugore QUIC midis nyjeve (rruga e brendshme pa kriptim në gjendje të çeshtë + kontroll CRC32C për uljen e kostos; rruga e jashtme me TLS dydreqësh kriptim dhe identifikim); logjika e shtresave poshtë mbetet e pandryshuar.

- Trimim sipas nevojes dhe organizim i rolave me katalog:

  Ani i shërbimit mbështet trimimin e moduleve në fazën e kompilimit sipas nevojes; në kohën e punimit mjafton të vendoseni skedarin përkatës `.nt` në katalogun e konfiguracionit për të përcaktuar rolin e kësaj nyjeje.

  Me të njëjtën imazh, mund të ngritni një nyje të vetme me aftësi të plotë ose ta ndani në nyje ruajtjeje të pastër, nyje dëshmieje konsensusi, nyje bashkëngjitjeje të pasmën ose port hyrës protokollor pa gjendje.

## Avantazhet e arkitekturës

### Baza mikro me densitet të lartë dhe kosto pothuajse zero kur janë bosh

- Zhurmë shumë e ulët me një bërës:

  Bazohet në kohën e vetme të punimit [hio](https://atomgit.com/anydb/hio) të zhvilluar nga vetë, me memorie rezidente për një bërës nën 64 KB dhe orarese brenda bërësit pa blloke.

  Në krahasim të 103 skenave bazë në 11 kompjutera të vërtetë me platforma të ndryshme, përfiton mesatarisht shpejtësi ×1.4 kundrejt kohëve të vetme të asinkronizuara Rust të përhapura.

- Mijëra lidhje bosh pothuajse nuk zënë memoria:

  Në Linux, matje direkte: 20 000 lidhje TCP bosh zënë vetëm 311.2 KiB memorie stack, që përket 15 bajta për lidhje (shih [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Sesionet e inaktive për kohë të gjatë shuhin automatikisht, duke e kthyer memorinë fizike bosh te sistemi operativ.

- Baza mikro bosh me zero procese rezidente:

  Organizatat dhe bazat e të dhënave izolohen lehtësisht në një hapësirë të vetme çelësash, pa procese të veçanta ose grupe fikse memorieje për bazat e inaktive; një nyje e vetme mund të mbajë mijëra baza të shuara.

### Ulje e madhe e kostos së ruajtjes

- Kodat e korriguara të shtuara me komprimim të paditshëm:

  Kodat e korriguara shtojnë sevojnë 50% deri mbi 58% hapësirë diskesh kundrejt kopjeve të traditshme të trefishuara, dhe me shtesën e komprimimit të niveluar të paditshëm `mzstd` dhe LZ4, përdorimi real i diskut për të dhëna të strukturuara dhe teksti mund të ulen në një të katërt deri në një të nëntë e kopjeve të traditshme të pakompresuara të trefishuara.

- Largim nga faturat e ruajtjes së jashtme të objekteve:

  Të dhënat shkrrohen drejtpërdrejt në disket e vetuara, duke shmangur kostot e kërkesave dhe të trafikut jashtë nga ruajtja e jashtme e objekteve në cloud.

### Kalim e kufizimit të një baze të vetme, zgjerim i butë horizontal

- Fillim shumë i lehtë, pa migrim edhe me trafik shpërthyes:

  Ndryshe nga zgjidhjet ku baza e vetme është e kufizuar me 10 GB dhe shkrim nga një pikë, AnyDB bazohet natyrërisht në ruajtje shpërndarë me copa.

  Bazat mikro të krijuara pa përgatitje zgjerrhen automatikisht përmes copave dhe nyjeve kur trafiku bie, pa nevojë për ndarje me shuarje ose migrim midis inxhinierish.

- Ndarje e bashkëngjitjes së pasmën nga kërkesat në linjë:

  Bashkëngjitja dhe rikuperimi i të dhënave të rënda në disk mund të ndahen në makina të veçanta me kosto të ulët, duke garantsuar stabilitet të vonimit të kërkesave nën paralelizëm të lartë.

### Një bazë e vetme mbulon të gjithë stakun, duke ulur kostot e operimit

- Largim nga mbledhja e shërbesave të jasme të shumta:

  Me një imazh të vetëm mbahet baza e të dhënave (përfshirë kërkim vektorish dhe teksti të plotë), ruajtja e objekteve S3, si dhe analizë emrash domainesh, kërkesë automatike e çertifikatave, mejl, detyra me orar dhe kohë e punimit e funksioneve pa server—të gjitha të aktivizuara sipas nevojes.

  Nuk ka më nevojë për konfigurim të përsëritur të kyçeve midis disa shërbesave jashte të cloudit; rreth një organizate të vetme mirëqesni, kufizoni dhe tërhiqni me një klikim.

- Mbrojtje natyrale dhe matje sipas përdorimit:

  Kontrolle të kohës në katër nivele, kuartet burimesh dhe matje kohore reale e përdorimit mbulojnë të gjithë protokollat—mund të ndaloni detyra të shqetësuara dhe të faturoni drejtpërdrejt sipas konsumit real.

## Udhezim zhvillimi në një nyje të vetme

Imazhi zytar është botuar në [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), ofron dy arkitektura—Linux AMD64 dhe ARM64—të ndërtuara bazuar në `distroless` pa privilegje.

Imazhi përmban shërbimin e serverit `anydbd`, klientin `anydb` dhe konfiguracionin e çeshtë të një nyjeje; me nisje aktivizohen automatikisht ruajtja e objekteve, PostgreSQL, port hyrës S3 dhe interfaset e administrimit dhe monitorimit.

### Nisje me një komandë

Tërheqni imazhin dhe ngritni një instancë të një nyjeje me vëllim të qëndrueshëm; zëvendësojeni fjalëkalimin me parolinë tuaj:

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

Portet lokale të çeshta të ekspozuara:

- `127.0.0.1:5432`: hyrja e protokollit PostgreSQL; emri i përdoruesit dhe emri i bazës në gjendje të çeshtë janë të dy `anydb`.
- `127.0.0.1:9000`: hyrja e ruajtjes së objekteve S3; verifikimi i nënshkrimit SigV4 është i aktivizuar në gjendje të çeshtë.
- `127.0.0.1:9187`: hyrja e administrimit operativ; ofron detektim `/livez` jetësie, detektim `/healthz` gatishmërie dhe tregues monitorimi `/metrics`.

Nëse dëshironi të lidhni të dhënat direkt te një direktori i pritëse, rekomohet të kaloni `--user` të përputhur me përdoruesin aktual, për të shmangur mungesën e mirëqenies së shkrimit te kontejneri i pa privileguar (UID i çeshtë `65532`):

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

### Verifikim i shëndetit të nyjes

Kontrolloni që nyja është gati dhe shikoni daljen e treguesve:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Ose ekzekutoni drejtpërdrejt komandën diagnostikuese të integruar në imazh për të testuar shtresën e protokollit PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Lidhuni me bazën e të dhënave dhe verifikoni ruajtjen e përhershme

Imazhi përfshin klientin `anydb`; edhe nëse `psql` nuk është instaluar në makinën pritëse, mund të krijoni tabela dhe të bënë pyetje drejtpërdrejt:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Nëse në makinën vendore është instaluar `psql` ose ndonjë drejtues PostgreSQL për ndonjë gjuhë, lidhuni në mënyrën standarde:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Rivendosni kontejnerin dhe konfirmojeni që të dhënat janë ruajtur në shtresën e poshtme të ruajtjes së segmenteve të objekteve:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Eksperimentoni me menaxhimin e shumë organizatave dhe me portin S3

Përdorni klientin e integruar për të krijuar një organizatë dhe për të shikuar listën e organizatave:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Testoni portin e portit S3 në të njëjtën nyje. Qasja anonime te rruga rrënjore do të kthejë `403 AccessDenied` sipas specifikimit S3, çka tregon se zinxhiri i autorizimit është aktivizuar:

```sh
curl -i http://127.0.0.1:9000/
```

Pasi të lëshoni çelësa qasjeje për organizatën, mund ta drejtoni endpoint-in e çdo SDK-je ose mjeti në linjë komunde që përputhet me S3 drejt `http://127.0.0.1:9000` dhe të lexoni e shkruani objekte brenda së njëjtës instancë.

### Organizimi i mjedisit vendor të zhvillimit me Compose

Për zhvillim afatgjatë vendor rekomandohet përdorimi i `compose.yaml` për të menaxhuar fjalëkalimet, vëllimet e të dhënave dhe kontrollet e shëndetit:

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

Nisni dhe prisni derisa kontrolli i shëndetit të kalojë:

```sh
docker compose up -d --wait
docker compose ps
```

Nëse ju nevojitet një orkestrim me një klikim që përfshin konsolë ueb pa fjalëkalim (si pgAdmin 4, DbGate etj.) ose një mjedis krahasimor vendor PostgreSQL, mund të përdorni drejtpërdrejt [depozitën e pavarur për depërtimin në kontejner](https://github.com/anydb-run/docker) (imazh vendor: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Udhëzues për depërtimin në klaster

Calimi nga një makinë e vetme në një klaster nuk kërkon zëvendësimin e imazhit as futjen e komponentëve të jashtëm të koordinimit.

Mjafton të përgatitni për çdo makinë një direktor konfigurimi [NestedText](https://nestedtext.org/) dhe ta lidhni me `/etc/anydb`, për të ngritur një klaster me disponueshmëri të lartë prej tri nyjesh ose, më tej, për ta ndarë në arkitekturë me ruajtje dhe llogaritje të veçuara.

### Planifikimi i porteve dhe i rrjetit

Përveç porteve të jashtme (`5432`, `9000`, `9187`), komunikimi QUIC ndërmjet nyjeve do të zë tre porta UDP radhazi, duke filluar nga `peer_listen` (vlerat parazgjedhuse janë nga `9200` deri në `9202`).

Para depërtimit, hapni këtë grup portash UDP në zjarrmurin e rrjetit vendor të klasterit.

### Skenari i parë: klaster simetrik me disponueshmëri të lartë prej tri nyjesh

Supozojmë se tri makinat e rrjetit vendor janë `10.0.0.1` (nyja 1), `10.0.0.2` (nyja 2) dhe `10.0.0.3` (nyja 3). Ato formojnë së bashku një konsensus dëshmues me tri replika dhe një grup objesh me kod korrigjues të gabimeve `2+1`, duke toleruar dështimin e një nyje pa humbur të dhëna dhe pa ndërprerë shërbimin.

Në nyjen 1 krijoni direktorin e konfigurimit `./conf` dhe shkruani katër skedarët e mëposhtëm:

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

Në nyjet 2 dhe 3 përdorni të njëjtin direktor, duke ndryshuar vetëm `node_id` dhe `peer_listen` në `node.nt` në `2` / `10.0.0.2:9200` dhe `3` / `10.0.0.3:9200`, përkatësisht.

Në të tria makinat lidhni direktorët vendorë të konfigurimit dhe të të dhënave, pastaj nisni kontejnerët në modalitetin e rrjetit të makinës pritëse:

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

Pasi të tria nyjet të kenë nisur, verifikoni gjendjen e gatishmërisë së nyjeve dhe anëtarët e konsensusit dëshmues:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Në këtë pikë, çdo të dhënë e shkruar në portën `5432` ose `9000` të cilësdo nyje do të rrugëtohet automatikisht përmes fragmentimit dhe do të ruhet ndërnije në shtresën e objekteve; ana e biznesit mund të lidhë përpara një ngarkuesi të zakonshëm të barrës në nivelin e katërt për të ofruar një hyrje të unifikuar nga jashtë.

### Skenari i dytë: ndarja sipas rolit në një klaster me ruajtje dhe llogaritje të veçuara

Nëse prodhimi i biznesit vazhdon të rritet, mund të ndahet depërtimi i ruajtjes me gjendje nga ai i llogaritjes pa gjendje, duke zgjeruar e tkurur çdo shtresë në mënyrë të pavarur.

- Port protokollesh pa gjendje, i pavarur (p.sh. nyja 4 `10.0.0.4`):

  Në `node.nt` çaktivizoni ruajtjen vendore dhe konsensusin, duke lënë vetëm listën e rrugëtimeve drejt klasterit të pasmë; në direktorin e konfigurimit vendosni vetëm `pg.nt` ose `s3.nt`.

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

- Nyje e pavarur për kompaktimin asinkron:

  Në një makinë me kosto të ulët konfiguroni `compact.nt` dhe ekzekutoni `anydbd --roles compact` ose procesin e pavarur mbrojtës `anydb-compactd`.

  Hiqni bashkimin LSM dhe pastrimin e plehrave nga nyjet që përpunojnë pyetje në kohë reale.

- Forcimi me TLS dypalësh ndërmjet qendrave të të dhënave:

  Kur nyjet komunikojnë përmes internetit publik, në seksionin `tls` të `node.nt` duhet të konfigurohen plotësisht `peer_ca_cert`, `peer_cert` dhe `peer_key`, për të aktivizuar autentifikimin dypalësh dhe kriptimin QUIC ndërnije.

- Shkrim i drejtpërdrejtë në NVMe pa formatim në Linux:

  Nyjet e prodhimit të ruajtjes mund të deklarojnë rrugët e pajisjeve blloku pa formatim në `nvme_li` të `obj.nt`.

  Për inicializimin e parë të një disku të zbrazët pa formatim, identiteti i pajisjes duhet të miratohet shprehimisht me `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>`, për të shmangur shkrimin e rastësishëm në disqet e sistemit.

### Kontroll i shpejtë i parametrave të konfigurimit

Shpjegimi i fushave më të përdoruara në `node.nt`:

- `node_id`: numri unik i nyjes brenda klasterit.
- `worker_core_cnt`: numri i bërthamave të punës; sistemi do t'i lidhë bërthamat e punës me qarkullime të pavarura të ngjarjeve dhe do të rezervojë bërthama shtesë infrastrukturore për pastrimin e pasmë dhe rrjedhat e ndryshimeve.
- `pin_cpu_li`: lista opsionale e bërthamave të CPU-së për lidhje (p.sh. `1,2,3,4`), e përdorur për izolimin ndërmjet bërthamave në mjediset e prodhimit.
- `keyspace_prefix`: parashtesa logjike e përbashkët e hapësirës së çelësave për çdo motor.
- `data_dir`: rruga vendor ku ruhen segmentet e objekteve dhe meta-datat e direktorëve.
- `admin_listen`: adresa ku dëgjohen kontrollet e shëndetit, treguesit e monitorimit dhe ndërfaqet e menaxhimit.
- `peer_listen`: adresa ku dëgjohet kanali i brendshëm QUIC ndërmjet nyjeve.
- `consensus`: identifikuesi i klasterit `cluster_id`, anëtarët e konsensusit `consensus_peer_li`, adresat fillestare `seed_li`, lista e dëshmive `witness_li` dhe numri fillestar i fragmenteve `shard_count`.
- `tls`: konfigurimi i sigurisë së transmetimit për klientët dhe ndërmjet nyjeve, duke përfshirë `mode` (`disabled`, `allow`, `require`), `cert`, `key` si dhe `peer_ca_cert`, `peer_cert` dhe `peer_key` për autentifikimin dypalësh ndërmjet nyjeve.
- Skedarë opsionalë të roleve: në të njëjtin direktor mund të shtohen ose hiqen sipas nevojës `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` dhe `mail.nt`.

## Ndërtimi nga kodi burimor

Nëse dëshironi të zvogëloni përmasat e binarit sipas roleve ose të merrni pjesë në zhvillimin e bërthamës, inicializoni dhe kompiloni në rrënjën e depozitës kryesore:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Shembuj të ndërtimit të pavarur sipas kombinimeve të roleve:

```sh
# Ndërtim vetëm i bazës së ruajtjes (objekte, çelës-vlerë, konsensus dhe kompaktim)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Ndërtim vetëm i PostgreSQL-ut dhe portit S3
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Validimi i hapësirës së punës monorepo, ekzecimi i testeve sipas moduleve dhe udhëzimet për ndërtimin offline, shih [Ndërtimi dhe testet monorepo](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repozytetë të lidhura dhe lexime shtesë

- [Imazhet zyrtare të Docker Hub](https://hub.docker.com/r/anydb/anydb): imazhe parëndërtuar me dy arkitektura për Linux AMD64 dhe ARM64.
- [Orkestrimi i kontejnereve dhe mjedisi i zhvillimit me një klik](https://github.com/anydb-run/docker): orkestrim zhvillimi me një server dhe me dy baza të dhënash, mjedis referencë me PostgreSQL natyror dhe konsolë web.
- [Suita e testeve të përputhjes](https://atomgit.com/anydb/compat): verifikim fund-në-fund i përputhjes për drejtues realë dhe aplikacione me burim të hapur.
- [Hapësira e vlerësimit të performancës](https://atomgit.com/anydb/bench): teste referencë me ngarkesa të përzier YCSB, TPC-H dhe ruajtjeje objekte.
