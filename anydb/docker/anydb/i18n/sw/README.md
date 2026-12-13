# Uwekaji wa AnyDB kwa Kontena na Utoaji wa Taswira

Hutoa taswira za kontena za usanifu mbalimbali za AnyDB, klabu ya onesho ya ndani ya uorchestrishaji, na zana za utoaji kwa mtandao wa umma.

Taswira zimefungwa kwenye mazingira ya uendeshaji ya kidijitali ya kidogo zaidi, huku zikizingatia ukubwa mdogo na uwezo wa upanuzi wa nje; mara tu zinapofunguliwa zinaweza kuunganishwa na klabu ya TiKV ili kupata huduma za protokoli za PostgreSQL, MariaDB na Valkey.

## Maelezo ya Saraka

- `.dockerignore`: Orodha ya ruhusu ya muktadha wa ujenzi, inayoruhusu tu bidhaa za ukokotoaji na saraka ya usanifu wa kawaida
- `.env`: Vigezo vya mazingira vya lebo za taswira za kawaida na bandari zilizounganishwa kwenye mashine mwenyeji zinazotumiwa katika uorchestrishaji wa onesho
- `Dockerfile`: Ufafanuzi wa taswira nyepesi ya mazingira ya uendeshaji kwa ajili ya kupakia bidhaa za usanifu mbalimbali
- `Dockerfile.source`: Ufafanuzi wa ujenzi huru wa hatua nyingi kutoka msimbo chanzo, bila mazingira ya ukokotoaji wa mtambuka
- `dist.js`: Skripti ya ukokotoaji wa usanifu mbalimbali na utoaji kwa ghala la mtandao wa umma, iliyotengenezwa kwa Bun
- `docker-compose.yml`: Faili ya uorchestrishaji ya klabu ya onesho ya nodi moja, inayounganisha wazi saraka ya data ya kudumu
- `conf/anydb.nt`: Kiolezo cha usanifu wa huduma kuu ndani ya kontena; kwa kawaida huunganishwa na nodi za PD kwenye mtandao uleule
- `conf/pd.toml`: Usanifu wa huduma ya PD yenye nakala moja
- `conf/tikv.toml`: Usanifu wa hifadhi ya TiKV wenye kufungua kiolesura cha kizazi cha pili na TTL

## Uchaguzi wa Taswira na Mkakati wa Ujenzi

- Msingi wa uendeshaji hutumia toleo lisilo la mamlaka la [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), linalohifadhi tu maktaba ndogo za kidijitali za uendeshaji na vyeti, huku likiondoa tafizishaji wa amri na msimamizi wa vifurushi; hupunguza ukubwa lakini hudumisha uwezo wa kupakia kwa kidijitali upanuzi wa nje wa PostgreSQL
- Wakati wa ukokotoaji, uboreshaji kamili wa wakati wa kiungo, kitengo kimoja cha ukokotoaji, sera ya kukataa hitilafu moja kwa moja na ukataji wa alama hufunguliwa; baada ya kuzalisha faili zinazotekelezwa za usanifu mbalimbali kwa ukokotoaji wa mtambuka kwenye mashine mwenyeji, zinaingizwa moja kwa moja kwenye taswira ya msingi
- Kwa upande wa msingi wa maagizo ya kichakataji, majukwaa ya kompyuta za mezani na seva lazima yaelewe maagizo ya AVX2 na AES; majukwaa ya vifaa vilivyojengwa ndani na seva zenye msongamano mkubwa lazima yaelewe maagizo ya ulinzi wa ziada na maagizo ya vekta

## Kuanzisha Klabu ya Onesho

Uorchestrishaji huu utaanzisha kwa wakati mmoja nodi ya upangaji wa metadeta, nodi ya hifadhi ya thamani-funguo iliyoenea na huduma kuu; pia utaunga moja kwa moja saraka ya data ya kudumu kwenye saraka ya kazi ya mashine mwenyeji, ili kurahisisha ufuatiliaji wa uandikishaji kwenye diski na kudumisha hali baada ya kujenga tena kontena.

1. Unda saraka ya kiungo cha kudumu kwenye mashine mwenyeji na uanze klabu nyuma:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Uhusiano wa kiungo cha data kati ya mashine mwenyeji na kontena ni huu:

- `./data/pd` huungwa kwenye nodi ya upangaji `/pd-data`, kwa ajili kuhifadhi kwa kudumu muundo wa klabu na hali ya ugawaji wa vibonyezo vya wakati
- `./data/tikv` huungwa kwenye nodi ya hifadhi `/tikv-data`, kwa ajili kuhifadhi kwa kudumu data ya msingi ya thamani-funguo na rekodi

3. Angalia hali afya ya klabu na vipimo vya ndani vya utambuzi:

```bash
# Angalia hali ya uendeshaji wa kontena na vipimo vya afya
docker compose ps

# Fanya zana ya ndani ya utambuzi ili kuthibitisha uunganishaji kati ya nodi ya metadeta, injini ya hifadhi na usikilizaji wa protokoli
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Fikia vipimo vya afya na uhai vya upande wa usimamizi
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Ungana na bandari za usikilizaji wa protokoli mbalimbali ili kupata uzoefu wa kusoma na kuandika:

```bash
# Ungana na bandari ya protokoli ya PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Ungana na bandari ya protokoli ya MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Ungana na bandari ya protokoli ya Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Angalia saraka ya kudumu, kisha zima na urekebishie data:

```bash
# Angalia faili za data zilizohifadhiwa kwenye saraka iliyoungwa kwenye mashine mwenyeji
ls -lh data/tikv data/pd

# Zima na uondoe kontena tu, huku ukidumisha data ya diski ya mashine mwenyeji ili iweze kurejeshwa mara nyingine
docker compose down

# Ikiwa unahitaji kuanzisha klabu mpya kabisa, safisha saraka ya data ya ndani
rm -rf data/pd data/tikv
```

Ikiwa mashine mwenyeji imefungua muktadha wa mchakato wa ushindi wenye jina la kujitegemea, ongeza kiendelezi `--context` au toa kigezo cha mazingira kinachohusika kabla ya kutekeleza amri za uorchestrishaji.

## Ukokotoaji na Utoaji kwa Mtandao wa Umma

### Mahitaji ya Mazingira

- Mazingira ya uendeshaji ya Bun yanayohitajika kwa kutekeleza skripti ya utoaji
- Usanifu wa mfululizo wa zana unaodai toleo maalum la kikokotoaji cha usiku cha Rust pamoja na vipande vya msimbo chanzo wa maktaba ya kawaida
- Zig na jengo la kifungo kwa ajili ya ukokotoaji wa mtambuka wa usanifu mbalimbali
- Mazingira ya injini ya kontena ambayo tayari yamekamilisha uingiaji wa uthibitishaji kwenye ghala la taswira la umma

### Mchakato wa Utoaji kwa Mbofyo Mmoja

Baada ya kuingia kwenye saraka ya kontena, unaweza kufanya uchunguzi wa awali, utoaji rasmi kwa mtandao wa umma au uthibitishaji wa ndani wa usanifu mmoja, kulingana na mahitaji:

```bash
cd anydb/docker/anydb

# Onyesha muktadha uliotambuliwa, jina la ghala, toleo na mfuatano wa amri zitakazofanyika
./dist.js --dry-run

# Kokotoa bidhaa za usanifu mbalimbali kwa mtambuka, uunde taswira yenye orodha mseto na uitoe kwenye ghala la umma
./dist.js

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
- `--dry-run`: Onyesha tu matokeo ya uchanganuzi na mpango wa amri; usiandae ukokotoaji halisi wala utoaji wa taswira

### Ujenzi Huru wa Hatua Nyingi Kutoka Msimbo Chanzo

Katika mazingira ya kujumlisha mwendelezo ambayo hayana kikokotoaji cha mtambuka kilichowekwa tayari, unaweza kutekeleza faili ya kawaida ya maelezo ya hatua nyingi kwenye saraka kuu ya eneo la kazi la msimbo ili kukamilisha ufungaji na utoaji:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
