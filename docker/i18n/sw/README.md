# Udhibiti wa Vyombo vya AnyDB na Mazingira ya Maendeleo ya Ndani

Mapangilio ya udhibiti wa vyombo ya kuanzisha haraka kundi la majaribio la AnyDB pamoja na mazingira ya moja kwa moja ya maendeleo na utatuzi wa hitilafu, yenye uunganishaji wa hifadhi ya data ya kudumu uliopo na ufikiaji wa moja kwa moja wa jukwaa la usimamizi.

## Kuiga Ghala la Utekelezaji

Iga folda ya utekelezaji kutoka kwenye ghala la umma la huduma ya msimbo ili kuanza mara moja—huhitaji kushikilia ghala lote la chanzo:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

Kwenye mitandao ya China, unaweza pia kuiga kutoka kwenye chanzo cha AtomGit:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Muhtasari wa Folda

- `.env.example`: Faili ya mfano ya vigezo vya mazingira kwa kundi la majaribio, ikiwemo alama za kawaida za taswira, viwango vya milango vya host vilivyoambatishwa kwa loopback, na taarifa za ufikiaji za mfano
- `docker-compose.yml`: Faili nyepesi ya udhibiti wa kundi la majaribio inayoanzisha mpangaji wa metadeta, nodi za hifadhi ya ufunguo-thamani, na huduma kuu kwa mpangilio
- `conf/anydb.nt`: Kiolezo cha msimbo wa huduma kuu ndani ya chombo, kilichopangwa kwa kawaida kuunganisha na mpangaji ndani ya mtandao uleule na kufungua milango ya protokoli inayolingana
- `conf/pd.toml`: Mipangilio ya mpangaji wa metadeta wa nakala moja
- `conf/tikv.toml`: Mipangilio ya hifadhi iliyotawanywa yenye vizio vya kizazi cha pili na usafishaji unaotegemea TTL uliowashwa
- `conf/pgadmin/servers.json`: Orodha ya vigezo vya muunganisho iliyopangwa kabisa bila nenosiri; nenosiri za kuingia za sehemu ya nyuma huingizwa kiotomatiki kupitia vigezo vya mazingira
- `dev/docker-compose.yml`: Faili ya udhibiti ya maendeleo na utatuzi wa hitilafu ya ndani inayoongeza huduma ya jukwaa isiyo ya kuingia kwa nenosiri juu ya kundi la majaribio
- `dev/up.js`: Skripti ya kubonyeza mara moja ili kuanzisha ufunguo na lugha ya mfumo, kisha kuanzisha huduma zote za maendeleo
- `dev/down.js`: Skripti ya kuzima kundi la maendeleo; folda za hifadhi ya data ya kudumu ya ndani hudumishwa kwa kawaida

## Mazingira ya Maendeleo ya Ndani ya Kubonyeza Mara Moja

Inafaa kwa maendeleo ya kila siku ya ndani na majaribio ya ujumuishaji; huanzisha pamoja nodi ya metadeta, injini ya hifadhi, huduma kuu, na jukwaa la usimamizi lililojengwa ndani:

```bash
cd dev
./up.js
```

Skripti ya kuanzisha hufanya mipangilio ifuatayo kiotomatiki:

- Wakati wa kwanza kutekelezwa, huzalisha faili ya mipangilio ya mazingira ya ndani inayoweza kusomwa na mtumiaji wa sasa pekee, huku ikiandika nenosiri za muunganisho wa hifadhi ya data ya nyuma na hifadhi ya kati zilizozalishwa nasibu ili kuweka taarifa za ufikiaji nje ya hoja za mstari wa amri au historia ya ghala
- Inagundua kisheria lugha ya UI ya mfumo uendeshaji wa hosti na kuandika kwenye upendeleo wa konsoli, hivyo kuondoa haja ya kubadilisha lugha kwa mkono au kuingiza taarifa za kuingia kwenye konsoli
- Kiringani cha muunganiko kimeshandikishwa mapema kwenye konsoli, kwa hivyo unaweza kufungua kiolesura cha usimamizi wa hifadhidata na meza moja kwa moja bila kujaza kwa mkono anwani za hosti au manung'uniko ya hifadhidata
- Baada ya uzinduzi kukamilika, kivinjari hufunguliwa kisheria katika mazingira ya desktop ili kufungua konsoli, na amri zote za muunganiko wa itifaki pamoja na manung'uniko ya kufikia cache huandikishwa

Maelezo ya vigezo vinavyotumiwa mara kwa mara:

- `--pull`: Vuta taswira ya hivi karibuni kutoka kwenye hifadhi ya umma kabla ya kuanza
- `--no-open`: Ruka kufungua dirisha la kivinjari kisheria baada ya uzinduzi na usanidi wa lugha kukamilika
- `--context`: Eleza kwa wazi jina la muktadha wa injini ya kontena; ikiwa haitajawekwa, madhaimu yanayopatikana hugunduliwa kisheria
- `--lang`: Badilisha kwa mkono msimbo wa lugha ya UI; ikiwa haitajawekwa, inalingana kisheria na lugha ya mfumo wa hosti

Sakani kundi la maendeleo:

```bash
# Sakani na kuondoa kontena pekee; data endelevu na usanidi wa manung'uniko ya ndani hudumishwa
./down.js

# Sakani kontena na pia safisha direktori ya data endelevu
./down.js --clean
```

## Kuanzisha Kundi la Onyesho

Umpangaji ufuatao unafaa kwa uthibitishaji wa msingi au majaribio ya seva, huku ukifunga kwa wazi direktori endelevu kwenye direktori ya kazi ya hosti:

1. Unda direktori ya ufungaji endelevu na uanze kwenye mandharinyuma:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Ufuatano wa uhamishaji wa ufanisi wa data kutoka hosti hadi kontena ni kama ifuatavyo:

- `./data/pd` inafungwa kwenye direktori ya kontena ya mpangaji `/pd-data`, huku ikihifadhi kwa kudumu mpangilio wa kundi na hali ya siri ya muda
- `./data/tikv` inafungwa kwenye direktori ya kontena ya uhifadhi `/tikv-data`, huku ikihifadhi kwa kudumu data ya msingi ya ufunguo-thamani na rekodi

Umpangaji wa onyesho hujitunga kwa anwani ya kuzunguka ya hosti pekee kwa chaguo-msingi na hurejesha ufikiaji wa haraka wa ndani usiohitaji manung'uniko kupitia vigezo vya mazingira; ili kuufichua kwa umma au kuweka kwenye mazingira ya uzalishaji, rejea kwenye faili ya mfano ya mazingira ili kusanidi taarifa za ufikiaji kwa kujitegemea na kuondoa bendera ya usiohitaji manung'uniko.

3. Angalia hali ya kundi na jaribi vipimo vya uingilio:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Jiunge na kila bandari ya itifaki inayolingana kwa ajili ya jaribio:

```bash
# Jiunge na bandari ya itifaki ya PostgreSQL
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Unganisha kwenye bandari ya protokoli ya MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Unganisha kwenye bandari ya protokoli ya Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Achunguza uandikishaji wa diski, simama, au rejesha data:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## Msimbo Chanzo wa Picha na Toleo Rasmi

Picha nyepesi za muda wa uendeshaji zenye usanifu mbalimbali zimefungashwa kwa kutumia mazingira ya muda wa uendeshaji ya Debian ya msingi, yasiyo na mamlaka na yenye uendeshaji dinamik. Skripti husika za ujenzi na faili za maelezo zinalindwa katika folea ndogo ya ufungashaji wa vyombo ya ghala kuu cha msimbo: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) na [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
