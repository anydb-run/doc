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

  Përballë mikrobazave të pafundme që krijohen në çdo çast dhe qëndrojnë të fjetura për kohë të gjata, pajisjet hardware janë të pamjaftueshme dhe nuk e përballojnë dot barrën.

- Kompleksitet i lartë i operacioneve:

  Me uljen e vazhdueshme të kostoje së zhvillimit, "një fjali = një faqe interneti" po bëhet normalitet.

  Ndërtimi i mjediseve dhe konfigurimi i çelëseve për agjentët po bëhen kosto e re e operacioneve.

  Baza e të dhënave, ruajtje objekteve, domain, çertifikata, email dhe detyra me orar — etj., etj.

  Shërbime të shumta që çdo e punon vetë, me kosto të lartë rimbajtjeje.

- Skalshmëri e kufizuar:

  Zgjidhje si [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) bazohen në SQLite dhe ruajtje objekteve; fillojnë lehtë, por kufiri i kapacitetit për bazë të vetme është vetëm 10 GB, dhe shkrimi bllokohet nga serializmi në një pikë të vetme.

  Ço herë që një aplikacion i krijuar në një çast përjeton shpërthim trafiku dhe rritje të dhënash, shpejt godet tavanin arkitektonik të kapacitetit dhe përpunimit.

Një epokë e re kërkon një arkitekturë të re.

AnyDB u krijua pikërisht për këtë qëllim: u ndërtua nga e para me Rust dhe u projektua posaçërisht për epokën e inteligjencës artificiale, si një bazë full-stack që mbështet baza të dhënash të pafundme.

AnyDB = ruajtje objekteve + baza e të dhënave + runtime pa server + detyra me orar + server email + kërkesë automatike çertifikatash + zgjidhje domainesh + …

## Avantazhet e arkitekturës

### Mbështet baza të dhënash dhe tabela të pafundme

Në bazat tradicionale të dhënash, krijimi i çdo baze ose tabele kërkon hapjen e një direktorie të re në sistemin e skedarëve dhe krijimin e shumë skedarëve fizikë, si edhe kopjimin e tabelave të sistemit, duke zënë disa MB hapësirë në disk, një sasi të konsiderueshme memorie dhe dorëza skedarësh; kur arrihen dhjetëra mijëra, ky barrë mund ta shembë nyjën.

Në AnyDB, çdo organizatë, bazë të dhënash dhe tabelë përfaqësohet vetëm si një parashtesë e lehtë me numër në hapësirën e unifikuar të çelësave; nuk krijohen skedarë fizikë dhe nuk alokohen procese të veçanta apo grupe fikse memorie.

Krijimi i një organizate ose baze të dhënash bosh shton në disk vetëm rreth 1 KB metadatash; krijimi i një tabele bosh shton vetëm disa qindra bajte metadatash.

Të dhënat dhe metadatat ngarkohen sipas nevojës dhe hiqen automatikisht kur janë të papërdorura: edhe nëse në klaster qëndrojnë miliona baza të dhënash dhe tabela të krijuara nga agjentë inteligjentë dhe të fjetura për kohë të gjata, kur nuk ka kërkesa harxhimi i memories është pothuajse zero, ndërsa kur shfaqet një kërkesë përgjigjja jepet menjëherë.

### Një bazë e vetme mbulon të gjithë stakun, duke ulur kostot e operimit

Një imazh i vetëm mbart të gjitha aftësitë e nevojshme për backend-in e një siti të plotë dhe mund të aktivizohen sipas nevojës:

- Bază e dhënash relacionale e shpërndarë (e përputhshme me PostgreSQL, me kërkim vektorial dhe të plotë të integruar)
- Leximi dhe shkrimi i çelës-vlerave në Valkey, skriptet Lua dhe kopjet vetëm-lexuese (aktivizohen sipas nevojës)
- Ruajtje objekteve e përputhshme me S3
- Mjedisi ekzekutues i funksioneve pa server
- Detyra të shpërndara me kohëzmatim
- Server postar
- Aplikim automatik i certifikatave
- Rezolucion autoritativ i emrave të domain-it

Nuk ka më nevojë për konfigurim të përsëritur të kyçeve midis disa shërbesave jashte të cloudit; rreth një organizate të vetme mirëqesni, kufizoni dhe tërhiqni me një klikim.

Integrimi i mjedisit ekzekutues të funksioneve pa server, i motorit të bazës së dhënash dhe i ruajtjes së objekteve në të njëjtin proces eliminon drejtpërdrejt harxhimet e komunikimit ndërmjet shërbimeve dhe sjell një rritje të konsiderueshme të performancës:

- Eliminohen harxhimet e rrjetit me shumë kthese dhe të gate-ve:

  Në arkitekturat tradicionale cloud, një funksion që kërkon të dhëna nga baza duhet të kalojë përmes rrjetit, dorëzimit TLS dhe proksit të grupit të lidhjeve (zakonisht 1 deri në 5 milisekonda brenda të njëjtës qendër të të dhënave, por 10 deri në 30 milisekonda kur kalon ndërmjet rajoneve ose përmes një gate HTTP); leximi ose shkrimi i funksionit apo i bazës së dhënash në ruajtjen cloud të objekteve duhet gjithashtu të kalojë përmes HTTPS, autentikimit me nënshkrim dhe përcjelljes nga gate-i (10 deri në 50 milisekonda për çdo operacion, me vlera ekstreme që shpesh arrijnë 50 deri në 150 milisekonda).

  Mjafton që një kërkesë e vetme biznesi të përfshijë disa kërkime në bazë dhe një ose dy operacione leximi/shkrimi në skedarë, që vetëm udhëtimet përgjigjeje përmes rrjetit ndërmjet shërbimeve të konsumojnë nga dhjetëra deri në qindra milisekonda.

- Lidhja e drejtpërdrejtë brenda procesit përshpejton ndjeshëm rrugën nga njëri skaj te tjetri:

  AnyDB integron në të njëjtin proces mjedisin e integruar të funksioneve `workerd`, motorin e bazës së dhënash dhe ruajtjen e objekteve, duke përdorur të njëjtën qarkullim eventesh `hio`. Kur funksionet qasen në bazën e të dhënave, ruajtjen e objekteve ose aktivizuesit e eventeve në të njëjtën nyje, komunikimi kalon drejtpërdrejt përmes kanaleve brenda procesit, pa HTTP, pa dorëzime shtesë kriptografike dhe pa përcjellje nga gate-e të jashtme.

  Kërkesat e vetme brenda të njëjtës nyje për bazën e të dhënave dhe operacionet mbi objekte bien në nivelin 0.1 deri në 0.5 milisekonda; edhe komunikimi ndërnjojë nëpërmjet lidhjeve të drejta QUIC brenda rrjetit të brendshëm kërkon vetëm 0.5 deri në 2 milisekonda.

  Krahasuar me arkitekturat tradicionale të ndërthurura me shumë shërbime, vonesa e komunikimit për çdo operacion ruajtjeje ose kërkimi në bazë mund të ulet 10 deri në 50 herë. Për ndërfaqet tipike dhe detyrat e agjentëve inteligjentë që përfshijnë kërkime të njëpasnjëshme në bazë, lexime/shkrime skedarësh dhe aktivizime kthimesh brenda së njëjtës kërkesë, shpejtësia e përgjigjes nga njëri skaj te tjetri zakonisht rritet 5 deri në 20 herë, ndërsa vonesat ekstreme nën ngarkesë të lartë pakësohen ndjeshëm.

### Ulje e madhe e kostos së ruajtjes

- Ruajtja e objekteve: kod korrigjimi i fshirjes plus kompresim transparent me shtresa

  Krahasuar me tri kopjet tradicionale, që zënë 3 herë më shumë hapësirë në disk, kodi korrigues i fshirjes kërkon vetëm 1.5 herë më shumë hapësirë (për klasteret e vogla, me skema `2+1` ose `4+2`) ose madje 1.25 herë (për klasteret e mëdha, me skema `8+2` ose `16+4`). Vetëm me redundancë kursen 50% deri në mbi 58% të hapësirës.

  Duke shtuar më tej kompresimin transparent me shtresa `mzstd` dhe LZ4, të zbatuar plotësisht me Rust, për objektet e llojit log, JSON dhe tekst zakonisht mund të kursen edhe 50% deri në 75% të hapësirës (skedarët audio, video dhe imazhet tashmë të kompresuara anashkalohen automatikisht, pa shpërdoruar fuqi llogaritëse).

- Baza relacionale e të dhënave: ulje e konsiderueshme e kostove krahasuar me tri kopjet tradicionale të PostgreSQL

  PostgreSQL tradicional me dispozibilitet të lartë zakonisht zbatohet me një nyje kryesore, dy nyje zëvendësuese dhe tri kopje; të dhënat e tabelave, indekset dhe log-ët ruhen plotësisht në tri kopje.

  Ndërkohë, PostgreSQL aktivizon si parazgjedhje kompresimin e vlerave të vetme (TOAST, duke përdorur `pglz` ose `lz4`) vetëm për fushat e mëdha që kalojnë 2 KB; rreshtat e vegjël, teksti i shkurtër dhe faqet e indekseve në tabelat e zakonshme të biznesit pothuajse nuk kompresohen.

  AnyDB kompreson në mënyrë të integruar tabelat dhe indekset sipas blloqeve të të dhënave, duke përdorur LZ4 për shtresën e nxehtë dhe `mzstd` me raport më të lartë kompresimi për shtresat e ngrohta e të ftohta, me mbështetje për fjalorë të përbashkët; më pas të dhënat shkruhen në disk sipas kodit korrigjues të fshirjes (1.5 ose 1.25 herë më shumë hapësirë), ndërsa procesi në sfond duhet të kryejë vetëm një bashkim.

  Falë kombinimit të kompresimit dhe kodit korrigjues të fshirjes, edhe kur biznesi përdor kryesisht tekst të madh (dhe PostgreSQL ka aktivizuar tashmë kompresimin TOAST), përdorimi i përgjithshëm i diskut zakonisht arrin vetëm në një të tretën deri në një të pestën e asaj që kërkojnë tri kopjet tradicionale. Kur përdoren kryesisht rreshta të vegjël dhe indekse të shumta, përdorimi i diskut mund të bjerë madje deri në një të pestën ose një të dhjetën.

### Kalim e kufizimit të një baze të vetme, zgjerim i butë horizontal

- Fillim shumë i lehtë, pa migrim edhe me trafik shpërthyes:

  Shtresa bazë e AnyDB bazohet natyrshëm në ruajtje të shpërndarë me fragmente.

  Bazat mikro të krijuara pa përgatitje zgjerrhen automatikisht përmes copave dhe nyjeve kur trafiku bie, pa nevojë për ndarje me shuarje ose migrim midis inxhinierish.

- Shtresa e llogaritjes pa gjendje:

  Të gjitha të dhënat e qëndrueshme ruhen në shtresën e ruajtjes së objekteve, ndërsa nyjet e llogaritjes mbajnë lokalisht vetëm kache përshpejtuese që mund të hidhen në çdo çast.

  Nyjet e llogaritjes mund të shtohen ose të hiqen kurdo sipas trafikut; edhe nëse dështojnë papritur, nuk ka nevojë të shpëtohet disku lokal. Pas skadimit të afatit të qirasë (parazgjedhur 15 sekonda, por i konfigurueshëm sipas nevojës), nyjet e tjera e marrin automatikisht përgjegjësinë dhe asnjë transaksion i konfirmuar nuk humbet.

- Mbështet zgjerimin gjatë funksionimit:

  Nyjet e ruajtjes dhe grupet e ruajtjes mbështesin zgjerimin online pa ndërprerje shërbimi, pa nevojë për fikje të sistemit, transferim bazash ose rindërtim të të dhënave të vjetra.

  Për shembull, në fazën fillestare mund të krijohet një grup ruajtjeje `2+1` me 3 makina. Kur të dhënat rriten dhe shtohen makina të reja, mund të lidhet drejtpërdrejt një grup i ri me raportin më ekonomik `8+2` dhe, duke rritur peshën e grupit të ri, të dhënat e reja do të drejtohen automatikisht atje.

  Kur nevojitet të hiqet një makinë e vjetër, pesha e grupit të vjetër ulet në 0; procesi në sfond e ngadalëson automatikisht transferimin e të dhënave të vjetra në grupin e ri dhe u jep përparësi operacioneve të leximit/shkrimit online. Pasi transferimi përfundon, grupi i vjetër mund të çaktivizohet me siguri.

- Ndarje e bashkëngjitjes së pasmën nga kërkesat në linjë:

  Bashkimi i të dhënave dhe mbledhja e plehrave, që kërkojnë shumë I/O në disk, mund të zhvillohen në mënyrë asinkrone në makina të veçanta me kosto të ulët, pa zaptuar fuqinë llogaritëse ose brezdhurën e diskut për kërkesat online, duke ruajtur kështu stabilitetin e vonesës nën ngarkesë të lartë.

### Mjedisi ekzekutues bazë i zhvilluar brenda kompanisë dhe fjetja e lidhjeve

- Mjedisi ekzekutues asinkron dhe biblioteka e rrjetit të zhvilluara brenda kompanisë:

  Shtresa bazë mbështetet në [hio](https://atomgit.com/anydb/hio), të zhvilluar brenda kompanisë, e cila përfshin plotësisht programimin asinkron, I/O-në e skedarëve dhe grumbujt e rrjetit TCP, UDP, TLS, HTTP dhe QUIC. Në Linux aktivizon parazgjedhur `io_uring` dhe është automatikisht e përputhshme me `epoll`.

  Përdoret një arkitekturë me një fije ekzekutimi për çdo bërthamë, ku fijeve të punës u lidhen një me një bërthamat e CPU-së. Çdo bërthamë ka qarkullimin e vet të pavarur të eventeve dhe grupin e vet të pavarur të memories, duke eliminuar konkurrencën për kyçet ndërmjet bërthamave dhe ndërrimet e kontekstit në rrugët me ngarkesë të lartë.

  Në krahasim të 103 skenave bazë në 11 kompjutera të vërtetë me platforma të ndryshme, përfiton mesatarisht shpejtësi ×1.4 kundrejt kohëve të vetme të asinkronizuara Rust të përhapura.

- Mijëra lidhje bosh pothuajse nuk zënë memoria:

  Në testet praktike në Linux, 20,000 lidhje TCP të papërdorura zënë vetëm 311.2 KiB memorie heap, pra mesatarisht 15 bajte për çdo lidhje.

  Sapo një lidhje bëhet e papërdorur, sistemi i liron kachen e leximit/shkrimit dhe kontekstin e ekzekutimit, duke lënë vetëm një shenjë shumë të vogël që monitoron portën, pa vazhduar të harxhojë memorie kot.

  Për lidhjet që mbeten pa veprim për një kohë të gjatë, gjendja e seancës paketohet më tej në mënyrë të centralizuar; memoria fizike e liruar rregullohet rregullisht dhe i kthehet sistemit operativ.

  Sapo klienti dërgon një kërkesë të re, sistemi e zgjon menjëherë lidhjen dhe e rivendos gjendjen e mëparshme, pa klienti të perceptojë asgjë.

## Përvojë e shpejtë fillestare

Përdorni një komandë të vetme Docker për të ngritur një instancë me një nyje dhe vëllim të qëndrueshëm (zëvendësoni fjalëkalimin me atë tuaj):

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

Për më shumë informacione mbi zhvillimin lokal, kontrollin e shëndetit dhe orkestrimin me Compose, shihni [Mjedisi i zhvillimit](./deploy/dev.md); për instalimin e binarëve në makina bare-metal për prodhim dhe klasteret me dispozibilitet të lartë, shihni [Klasteri online](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` përdoret vetëm për të vendosur fjalëkalimin parazgjedhor të PostgreSQL; nëse dëshironi të inicializoni njëkohësisht çelësat e aksesit për ruajtjen e objekteve S3, shihni [Inicializimi dhe menaxhimi i kredencialeve](./deploy/init.md).

## Navigimi i dokumentacionit

- [Përmbledhje e arkitekturës](./arch/overview.md): pozicionimi shtresor i stack-ut të plotë, qeverisja me shumë qira dhe mekanizmi i integrimve brenda të njëjtit proces në çdo shtresë.
- [Shtresa e ruajtjes së objekteve](./arch/storage.md): përputhshmëri me protokollin S3, kod korrigjues fshirjesh, kompresim shtresor, zgjerim në kohë reale, rrugëtim konsensusi dhe shkrim i drejtpërdrejtë në disqe bare.
- [Shtresa e bazës së të dhënave relacionale](./arch/db.md): përputhshmëri me PostgreSQL, motor çelës-vlerë për ruajtjen orientuar ndaj objekteve, keshë dy nivelesh, llogaritje pa status dhe transaksione të shpërndara.
- [Mjedisi i ekzekutimit të funksioneve dhe shërbimet zgjeruese](./arch/runtime.md): mjedis i integruar ekzekutimi funksionesh `workerd`, detyra të shpërndara cron, postë elektronike, certifikata dhe zgjidhje emrash domeni.
- [Mjedisi i zhvillimit](./deploy/dev.md): nisje e shpejtë me një nod në Docker, verifikim i persistimit, menaxhim me shumë organizata dhe orkestrim me Compose.
- [Klasteri prodhimi](./deploy/cluster.md): paketë instalimi binare për Linux dhe depërtim me systemd, dispozitivitet i lartë me tre nod-e dhe klaster me ndarje llogaritje-ruajtje.
- [Inicializimi dhe menaxhimi i kredencialeve](./deploy/init.md): fjalëkalim për një makinë të vetme, inicializim i plotë i motorëve (PostgreSQL dhe çelësat S3) dhe rikuperim i administratorit rrënjë.
- [Ndarja e përgjegjësive në sipën e kontrollit dhe tokenet](./deploy/control.md): ndarja e përgjegjësive mes bazës së të dhënave dhe ndërfaqes HTTP, autorizimi i roleve natyrore dhe modeli i unifikuar i tokenëve.
- [Aktivizimi dhe lejet e PostgreSQL](./pg/provision.md): menaxhim me shumë organizata dhe baza të dhënash, autorizim role dhe zgjerime të integruara.
- [Aktivizimi dhe autorizimi i Valkey](./valkey/provision.md), duke përfshirë [lidhjen dhe leximin/shkrimin](./valkey/usage.md), [ekzekutimin e skriptëve Lua](./valkey/lua.md), [kopjet vetëm-lexuese](./valkey/replica.md) dhe [pyetjet e përdorimit](./valkey/metering.md).
- [Aktivizimi dhe depërtimi i ruajtjes së objekteve](./storage/provision.md): grupe ruajtjeje, çelësa aksesit, lidhja e klientëve dhe zgjerim në kohë reale.
- [Aktivizimi dhe depërtimi i mjedisit të ekzekutimit të funksioneve](./fn/provision.md): publikim funksionesh, thirrje nga trigger-at dhe lidhje brenda procesit.
- [Referencë e skedarëve të konfigurimit](./deploy/config.md): përshkrim i plotë i skedarit `node.nt`, skedarëve `.nt` të roleve të zgjedhura dhe ndryshoreve të mjedisit.
- [Zgjidhja e emrave të domeneve](./dns/provision.md): zona autoritative dhe regjistra, si dhe krijimi dinamik i regjistrave të postës elektronike.
- [Automatizimi i certifikatave](./cert/provision.md): lëshim dhe rinovim automatik ACME, ngarkim në kohë reale dhe shtysje në shumë skaje.
- [Shërbimi i postës elektronike](./mail/provision.md): aktivizim i domenit të postës elektronike, DKIM, përcjellje rrugëtimi dhe llogari dërgimi.

## Ndërtimi nga kodi burimor

Nëse dëshironi të zvogëloni përmasat e skedarit binar sipas roleve ose të merrni pjesë në zhvillimin e bërthamës, mund të klononi drejtpërdrejt depon e kodit të hapur `anydb` për të bërë build-in (paraprakisht instaloni zinxhirin e mjeteve Rust dhe [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Marrja e një versioni të fiksuar të workerd-it të pavarur (i nevojshëm për zgjidhjen e varësive të hapësirës së punës së aplikacionit)
./sync.js

# Bërja e build-it të serverit (anydbd) dhe mjetit të linjës së komandave (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Build-i parazgjedhor përfshin tashmë PostgreSQL, S3, ruajtjen e objekteve, çelës-vlerën e shpërndarë, konsensusin, detyrat cron, zgjidhjen e emrave të domeneve dhe aftësitë e postës elektronike; Bazel nuk nevojitet për t’u instaluar. Nëse dëshironi ta përfshini edhe mjedisin e ekzekutimit të funksioneve pa server (`workerd`), instaloni Bazel dhe aktivizoni veçantinë `worker_workerd`.

Shembuj të ndërtimit të pavarur sipas kombinimeve të roleve:

```sh
# Ndërtim vetëm i bazës së ruajtjes (objekte, çelës-vlerë, konsensus dhe kompaktim)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Ndërtim vetëm i PostgreSQL-ut dhe portit S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Nëse dëshironi të merrni pjesë në zhvillim dhe të ekzekutoni paketën e testeve, ekzekutoni `./init.sh` për të instaluar skriptet e përbashkëta të zhvillimit dhe më pas `./test.sh`; përpara build-it mund të përdorni edhe `./sync.js --dry-run` për të kontrolluar paraprakisht direktorinë e hapësirës së punës. Për më shumë informacione mbi verifikimin e hapësirës së punës, testimin sipas moduleve dhe build-in jashtë rrjetit, shihni [Build-i dhe testimi me një depo të vetme](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repozytetë të lidhura dhe lexime shtesë

- [Imazhet zyrtare të Docker Hub](https://hub.docker.com/r/anydb/anydb): imazhe parëndërtuar me dy arkitektura për Linux AMD64 dhe ARM64.
- [Orkestrimi i kontejnereve dhe mjedisi i zhvillimit me një klik](https://github.com/anydb-run/docker): orkestrim zhvillimi me një server dhe me dy baza të dhënash, mjedis referencë me PostgreSQL natyror dhe konsolë web.
- [Suita e testeve të përputhjes](https://atomgit.com/anydb/compat): verifikim fund-në-fund i përputhjes për drejtues realë dhe aplikacione me burim të hapur.
- [Hapësira e vlerësimit të performancës](https://atomgit.com/anydb/bench): teste referencë me ngarkesa të përzier YCSB, TPC-H dhe ruajtjeje objekte.
