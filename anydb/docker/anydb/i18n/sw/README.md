# Uundaji wa taswira za kontena za AnyDB na utoaji kwenye mtandao wa umma

Hutoa ufafanuzi wa taswira za kontena za AnyDB zenye usanifu mbalimbali, usanidi wa huduma za msingi, na zana za kiotomatiki za kuzalisha na kusindikiza.

Taswira inajenga kwenye msingi rahisi wa muda wa uendeshaji; huku ikipunguza ukubwa, bado ina uwezo wa kupakia kwa dinamu moduli za ziada za nje, na mara tu inapofunguliwa inaweza kuunganishwa na kundi la hifadhi ya ufunguo-thamani lililotawanyika na kutoa huduma zinazolingana na protokoli husika.

## Maelezo ya Saraka

- `.dockerignore`: Orodha ya ruhusu ya muktadha wa uundaji; inaruhusu tu matokeo ya utengenezaji wa mtambuka na direktori ya usanidi wa kawaida
- `Dockerfile`: Ufafanuzi wa taswira nyepesi ya mazingira ya uendeshaji kwa ajili ya kupakia bidhaa za usanifu mbalimbali
- `Dockerfile.source`: Ufafanuzi wa ujenzi huru wa hatua nyingi kutoka msimbo chanzo, bila mazingira ya ukokotoaji wa mtambuka
- `dist.js`: Skripti inayotumia Bun kwa utengenezaji wa usanifu mbalimbali, utoaji kwenye ghala la umma, na usawazishaji wa ukurasa wa maelezo
- `conf/anydb.nt`: Kiolezo cha usanidi wa kawaida wa seva kinachopakwa ndani ya taswira

## Kuanzisha haraka kundi la kontena

Mazingira ya matumizi ya kila siku, mpangilio wa maonyesho, na mazingira ya maendeleo ya ndani ya kubofya mara moja yenye dhibitiwa ya usimamizi yamegawanywa na kuwekwa katika ghala dogo la kujitegemea. Tafadhali nakili moja kwa moja ghala hilo la uwekaji ili kuanzisha:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Anzisha kundi dogo la maonyesho (hupachika moja kwa moja ./data/pd na ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# Au tumia skripti ya kubofya mara moja ya maendeleo na ukaguzi ili kuanzisha mazingira kamili ya ndani yenye dhibitiwa iliyojengewa ndani
cd dev && ./up.js
```

Ukikosa uwezo wa kufikia GitHub, unaweza kutumia anwani ya AtomGit badala yake kunakili: `https://atomgit.com/anydb/docker.git`. Kwa maelezo zaidi kuhusu direktori na chaguo, tazama [Ghala la Uwekaji wa Kontena](https://github.com/anydb-run/docker).

## Uchaguzi wa Taswira na Mkakati wa Ujenzi

- Msimu wa uendeshaji unatumia toleo lisilo na mamlaka la [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), linalohifadhi tu maktaba ndogo zaidi za muda wa uendeshaji na vyeti, linaloondoa mfasiri wa amri na msimamizi wa vifurushi, na wakati huo huo linahifadhi uwezo wa kupakia kwa dinamu moduli za ziada za nje
- Wakati wa ukokotoaji, uboreshaji kamili wa wakati wa kiungo, kitengo kimoja cha ukokotoaji, sera ya kukataa hitilafu moja kwa moja na ukataji wa alama hufunguliwa; baada ya kuzalisha faili zinazotekelezwa za usanifu mbalimbali kwa ukokotoaji wa mtambuka kwenye mashine mwenyeji, zinaingizwa moja kwa moja kwenye taswira ya msingi
- Kwa upande wa msingi wa maagizo ya kichakataji, majukwaa ya kompyuta za mezani na seva lazima yaelewe maagizo ya AVX2 na AES; majukwaa ya vifaa vilivyojengwa ndani na seva zenye msongamano mkubwa lazima yaelewe maagizo ya ulinzi wa ziada na maagizo ya vekta

## Ukokotoaji na Utoaji kwa Mtandao wa Umma

### Mahitaji ya Mazingira

- Mazingira ya uendeshaji ya Bun yanayohitajika kwa kutekeleza skripti ya utoaji
- Usanifu wa mfululizo wa zana unaodai toleo maalum la kikokotoaji cha usiku cha Rust pamoja na vipande vya msimbo chanzo wa maktaba ya kawaida
- Zig na jengo la kifungo kwa ajili ya ukokotoaji wa mtambuka wa usanifu mbalimbali
- Mazingira ya injini ya kontena ambayo tayari yamekamilisha uingiaji wa uthibitishaji kwenye ghala la taswira la umma

### Mchakato wa Utoaji kwa Mbofyo Mmoja

Baada ya kuingia katika direktori ya upakiaji wa taswira, unaweza kufanya maonyesho, utoaji rasmi kwenye mtandao wa umma, kusasisha ukurasa wa maelezo pekee, au kuthibitisha usanifu mmoja wa ndani kulingana na mahitaji:

```bash
cd anydb/docker/anydb

# Onyesha muktadha uliotambuliwa, jina la ghala, toleo na mfuatano wa amri zitakazofanyika
./dist.js --dry-run

# Tengeneza matokeo ya usanifu mbili kwa utengenezaji wa mtambuka, uunde taswira yenye orodha mseto, usindikize kwenye ghala la umma, na usawazishe ukurasa wa maelezo wa Kiingereza
./dist.js

# Sawazisha tu ukurasa wa maelezo wa Kiingereza wa ghala kwenye Docker Hub; haina kushawishi utengenezaji wala utoaji wa taswira
./dist.js --readme-only

# Jenga taswira ya usanifu wa sasa hapa ndani tu kwa ajili ya uthibitishaji; usiitoe kwenye mtandao wa umma
./dist.js --no-push --platforms linux/arm64
```

Maelezo ya chaguo za kawaida za skripti:

- `--image`: Badilisha jina la ghala la taswira lengwa; ikiwa halijapelekwa, kwanza inasoma kigezo cha mazingira au ghala la kawaida la akaunti iliyoingia
- `--tag`: Ongeza lebo maalum ya taswira ya utoaji; bila lebo, kwa kawaida hutolewa lebo ya toleo, lebo ya toleo pamoja na muhtasari wa tofauti ya kazi, na lebo ya kawaida ya hivi karibuni
- `--platforms`: Badilisha orodha ya majukwaa ya ujenzi lengwa; kwa kawaida inajumuisha usanifu wa vichakataji vya kompyuta za watu binafsi na seva za wingu zinazotumika sana
- `--glibc`: Badilisha sufiksi ya toleo la chini kabisa linalolingana la maktaba ya msingi lengwa
- `--context`: Eleza wazi jina la muktadha wa injini ya kontena; ikiwa halijapelekwa, inagundua moja kwa moja nodi zinazofanya kazi
- `--builder`: Badilisha jina la mfano wa jengo la usanifu mbalimbali
- `--skip-build`: Ruka hatua ya ukokotoaji, na tumia moja kwa moja bidhaa zilizopo tayari kwenye saraka lengwa ya ndani ili kuzifunga upya
- `--no-push`: Zima hatua ya utoaji kwa mtandao wa umma; wakati wa kujenga kwa jukwaa moja, ingiza moja kwa moja kwenye ghala la taswira la ndani
- `--readme`: Kueleza wazi njia ya hati itakayotumiwa kusasisha ukurasa wa maelezo wa ghala la Docker Hub (kwa chaguo-msingi, hupendelea hati ya mizizi ya ghala la uwekaji; iwapo inapozidi kikomo, hurudi kwenye hati ya chanzo cha Kiingereza safi iliyojengewa ndani)
- `--readme-only`: Sawazisha na kusasisha tu ukurasa wa maelezo wa ghala la Docker Hub; puuza utengenezaji na utoaji wa taswira
- `--no-readme`: Baada ya kusindikiza taswira, puuza usawazishaji wa ukurasa wa maelezo wa ghala la Docker Hub
- `--dry-run`: Onyesha tu matokeo ya uchanganuzi na mpango wa amri; usiandae ukokotoaji halisi wala utoaji wa taswira

### Ujenzi Huru wa Hatua Nyingi Kutoka Msimbo Chanzo

Katika mazingira ya uendelezaji endelevu yasiyo na vya kutengeneza mtambuka vilivyopakwa tayari, unaweza kufanya kazi katika direktori mizizi ya eneo kuu la msimbo kwa kutumia faili ya kawaida

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
