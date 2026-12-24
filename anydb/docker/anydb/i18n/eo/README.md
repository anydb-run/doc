# Konstruado de AnyDB-kontenajra bildo kaj publika interreta eldono

Provas plurarkitekturajn kontenajrajn bildodefinojn por AnyDB, bazajn servokonfigurojn kaj aŭtomatajn kompil- kaj puŝilojn.

La bildo estas pakita surbaze de minimumisma dinamika rultempa fundamento; ĝi reduktas la volumenon, sed konservas la kapablon dinamike ŝargi eksternajn etendajn modulojn. Tuj post elpako ĝi povas konektiĝi al distribuata ŝlosilvalora konservoklastro kaj provizi kongruajn protokolservojn.

## Kataloga priskribo

- `.dockerignore`: blanklisto de la konstrua kunteksto, kiu permesas nur la kruc-kompilitajn produktojn kaj la norman konfigurdirektorion
- `Dockerfile`: Leĝera rulumtempa bilda difino por paki produktarojn tra pluraj arkitekturoj
- `Dockerfile.source`: Sendepa plurfaza fontkoda konstrua difino por medioj sen kruc-kompililo
- `dist.js`: skripto bazita sur Bun por plurarkitektura kompilado, puŝado al publika deponejo kaj sinkronigo de la prezenta paĝo
- `conf/anydb.nt`: norma servera konfigura ŝablono, kiu estas enpakita en la bildon

## Rapida lanĉo de kontenajra klastro

La deploja deponejo respondecas pri konstruado kaj publikigo de la PD- kaj TiKV-bildoj. La AnyDB-bildo pakas nur sian servilan flankon, klientan flankon kaj defaŭltajn agordojn. Klonu la deplojan deponejon por ekfunkciigi la klusteron.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Ekfunkciigu la plej simplan demonstran klusteron (la datumoj estas konservataj en ./data/pd kaj ./data/tikv)
./up.js

# Aŭ ekfunkciigu lokan unuklakan evoluigan medion kun senpasvortaj pgAdmin- kaj phpMyAdmin-kontrolpaneloj (aŭtomate adaptiĝas al la sistema lingvo)
./dev.js
```

Se GitHub ne estas atingebla, oni povas anstataŭe kloni per la AtomGit-adreso: `https://atomgit.com/anydb/docker.git`. Por pliaj klarigoj pri direktorioj kaj opcioj, vidu [la kontenajran deplojdeponejon](https://github.com/anydb-run/docker).

## Bildelektado kaj konstrustrategio

- La rultempa fundamentbazo uzas la senprivilegian varianton de [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), konservante nur la minimumajn rultempajn dinamikejn bibliotekojn kaj atestilojn, forigante la komandan interpretiston kaj pakaĵadministrilon, sed samtempe konservante la kapablon dinamike ŝargi eksternajn etendaĵojn
- En la kompila fazo aktivigas plenan ligationtempon optimiton, unuan kompilan union, rektan ĉesigadon de esceptoj kaj simbla trankondukon; post kruc-kompilado sur la gastigilo por produkti duarkitekturajn executeblaĵojn, tiujn rekte enmetas en la bazbildon
- Rilate la procesoran instrukcian bazon, desktopaj kaj servilaj platformoj postulas apogon de la AVX2- kaj AES-instrukciajaroj, dum enmetitaj kaj alte densecaj servilaj platformoj postulas apogon de estendita ĉifrado kaj vektoraj instrukciajaroj

## Kompilo kaj publikigo al la publireto

### Meziaj postuloj

- La Bun-rulumtempo necesa por ruli la publikigan skripton
- La ilĉeno kun specife versio de la nokta Rust-kompililo kaj la normbiblioteka fontkoda komponaĵo
- Zig kaj kapsula konstruilo por krucarkitektura kompilo
- Kontenera enĝena medio kun antaŭe kompletigita aŭtentigo kaj ensalono al la celita publi bilda depozejo

### Unuklaka publikiga fluo

Post eniro en la direktorion de la bildpakaĵo, oni povas laŭbezone plenumi antaŭrigardon, formalan publikan puŝadon, nur ĝisdatigon de la prezenta paĝo aŭ lokan validigon por unu arkitekturo:

```bash
cd anydb/docker/anydb

# Antaŭrigardi la identigitan kontekston, depozejan nomon, versian numeron kaj la sekvon de komandoj por plenumo
./dist.js --dry-run

# Kruc-kompilu produktojn por du arkitekturoj, kreu bildon kun miksa manifestlisto, puŝu ĝin al la publika deponejo kaj sinkronigu la anglan prezentan paĝon
./dist.js

# Sinkronigu nur la anglan prezentan paĝon de la deponejo al Docker Hub, sen lanĉi bildkompiladon aŭ puŝadon
./dist.js --readme-only

# Nur loka konstruado de la nuna arkitektura bildo por verifiko, sen publi puŝo
./dist.js --no-push --platforms linux/arm64
```

Priskribo de oftaj skriptaj opcioj:

- `--image`: Anstataŭigi la celan bilda depozejan nomon; se ne provizita, prioritate legi la miliecan variablon aŭ la difaltan depozelon de la ensalonta kontoo
- `--tag`: Aldoni specifitan etikedon por la publikigo; difalte samteme publikigi la versietikedon, la versio kun komitumresumo etikedon kaj la difaltan plejnovan etikedon
- `--platforms`: Anstataŭigi la celan konstrupatformliston; difalte kovrante komunajn personajn komputilojn kaj nublaj gastigiloj procesarkitekturojn
- `--glibc`: Anstataŭigi la celan minimuman kompatan version de la bazbiblioteko
- `--context`: Eksplicite indiki la konteneran enĝenan kontekstan nomon; se ne provizita, aŭtomate serĉi vivantajn nodojn unu post la alia
- `--builder`: Anstataŭigi la plurarkaturan konstruilan instacnomon
- `--skip-build`: Transiri la kompilan konstrufazon kaj rekte reuzi la ekzistantajn distribuajn produktarojn el la loka celudirektorio por repaki
- `--no-push`: Malŝalti la publikan puŝon; por unupatforma konstruo, rekte instali en la lokan bildaran arkivon
- `--readme`: eksplicite specifu la dokumentan vojon por ĝisdatigi la prezentan paĝon de la Docker Hub-deponejo (norme oni antaŭe uzas la dokumenton en la radiko de la deplojdeponejo; se ĝi estas tro granda, oni revenas al la enkonstruita tute angla fontdokumento)
- `--readme-only`: nur sinkronigu kaj ĝisdatigu la prezentan paĝon de la Docker Hub-deponejo, preterlase kompiladon kaj bildpuŝadon
- `--no-readme`: post puŝado de la bildo, preterlasu la sinkronigon de la prezentpaĝo de la Docker Hub-deponejo
- `--dry-run`: Nur eldoni la analizrezultojn kaj la instrukcian planon, sen verda kompilo aŭ bildaran puŝo

### Sendepa fontkoda plurfaza konstruo

En kontinua integriĝa medio sen antaŭinstalitaj kruc-kompililoj, oni povas plenumi la norman plurfazan priskribdosieron en la radiko de la ĉefa koda laborspaco por fini la pakaĵadon kaj puŝadon:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
