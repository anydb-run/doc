# Suíomh aonadaithe agus scaoileadh íomhánna AnyDB

Tugtar íomhánna aonaid il-architechtúil do AnyDB, cluaisíní eagrúcháin taispeántáin áitiúla, agus uirlisí scaoilte ar an eangáil phoiblic.

Bunaithe ar chomhghabháil réitithe dinimiciúla íosta, a choimeád ar dhá thaobh méid dlúith agus cumas leathnú seachtrach, tá an íomhá réidh as an ngluas chun cluaisín TiKV a chomhcheangal chun seirbhísí comhshó PostgreSQL, MariaDB agus Valkey a bhrath.

## Míniú na ngluaisní

- `.dockerignore`: liosta bán chomhthéacs tógála, a cheadaíonn toráin chompiúilte agus gluaisne choigrithe réamhshocraithe amháin
- `.env`: athairíochtaí comhshaoil ar leibhéil réamhshocraithe íomhánna agus pointí aonaid a shéascann ar an óstáig
- `Dockerfile`: sonrú íomhá athrúneacha éasca don phacáistiú toráin tras-architeachtúil
- `Dockerfile.source`: sonrú tógáil foinse il-chaighide neamhspleách do chomhshoideanna gan comh-chomhpháirchiú
- `dist.js`: scriopt chomhpháirchiú tras-architeachtúil agus bhrú go gaaradóir poiblik bunaithe ar Bun
- `docker-compose.yml`: comhaid eagrúcháin chlaitsín taispeántáin aon-nód, a gceanglaíonn go léiriúil gluaisne shonraithe buan
- `conf/anydb.nt`: teimpléad comhagráit seirbhís phríomha laistigh den aonad, a dhéanann comhcheangal le nod PD sa chuid céanna den eangáil mar réamhshocrú
- `conf/pd.toml`: comhagrád seirbhís PD aon-ghloca
- `conf/tikv.toml`: comhagrád stórála TiKV a chuirfeadh idirlinn dháú ginealaigh agus TTL ar siúl

## Roghnú íomhánna agus straitéis tógála

- Tá bonn athrúneacha [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) leathnú neamhphríobhaideach ann, a choinníonn leabharlainne dinimiciúla athrúneacha íosta agus teileiféid amháin, a dhímhníonn léiriúir ordaithe agus bainisteoir pacáistí, agus a choinníonn cumas leabharlainne seachtracha PostgreSQL a lódáil go dinimiciúil agus an méid a laghdú ag an am céanna.
- Ag an am comhpháirchiú, cuir optimíocht nasc uile, aon aonad comhpháirchiú, straitéis ceatalacha cealaigh dhíreach, agus stríopa sionmbaí ar siúl; tar éis comh-chomhpháirchiú ar an óstáig chun comhadanna rithiúla dhá-architeachtúil a tháirgeadh, cuir isteach sa bhabh ionad.
- I gcóras na mbonnlínte tionscnaimh phróiseóra, tá tacar tionscnaimh AVX2 agus AES riachtanach do phlátaí deisc agus freastalaí; tá tacar tionscnaimh faidhlikigh leathnaithe agus veictear riachtanach do phlátaí leabaithe agus freastalaí dlúthais

## Tosaigh cluaisín taispeántáin

Tosaíonn an eagrú thíos an nod scéimseachta meiteashonra, an nod stórála eangáilín isluachaithe, agus an phríomhseirbhís ag an am céanna, agus a gceanglaíonn go díreach gluaisne shonraithe buan go gcomhaid oibrithe na hoibrithe, a chuidiú le scríobhán díosc a bhrath agus stádas a choinneáil tar éis an aonaid a athchruthú.

1. Cruthaigh gluaisne ceangail bhuan na hoibrithe agus toscaigh an cluaisín ar an gcúlra:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Seo thíos é gaol na sraith shonraithe aonaid agus an óstáig:

- `./data/pd` ceanglaítear go dtí `/pd-data` ar an nod scéimseachta, chun toipíocht an chlaitsín agus stádas dáileála stampaí ama a choinneáil go buan
- `./data/tikv` ceanglaítear go dtí `/tikv-data` ar an nod stórála, chun sonraí bun-eangail isluachaithe agus logacha a choinneáil go buan

3. Seiceáil stádas sláinte an chlaitsín agus léana inmheánacha:

```bash
# Féach ar stádas rith an aonaid agus ar sheiceáil shláinte
docker compose ps

# Rith uirlis dhianóiseachta inmheánach, a bhrath comhghaolúlacht nod meiteashonra, innlín stórála agus áiseanna comhshó
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Roinn leibéil riaracháin agus léana beatha a bhrath
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Comhcheangail leis na pointí áiseála comhshó ar gach port chun ríomh agus léamh a bhrath:

```bash
# Comhcheangail le port comhshó PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Ceanglaigh le porta phrótacail MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Ceanglaigh le porta phrótacail Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Féach ar an ngnéad sonraí maireachtála, stop agus athshocraigh na sonraí:

```bash
# Seiceáil comhadí sonraí maireachtála faoi ghnéad mhonca an chórais óstaigh
ls -lh data/tikv data/pd

# Ní stopp agus fág an tionscraí amháin, coinníonn sonraí díosca an chórais óstaigh chun é a chur ar ais an chéad uair eile
docker compose down

# Glan an gnéad sonraí áitiúil nuair a theastaíonn clúster nua a chur chun cinn
rm -rf data/pd data/tikv
```

Má tá comhthéacs daoiní ar a ainm féin cumtha ag an gcóras óstach, cuir an t-argaimh `--context` leis nó eascaigh an athróg chomhshuaigha chomhfhreagraigh ar aghaidh sula ritear na huairimh ordaithe.

## Compáil agus scaoileadh chuig an idirlíon phoiblik

### Éilimh chomhshuaigh

- An rithtseachta Bun atá ag teastáil don script scaoilte a rith
- Ceadúnas an tslabhra uirlisí a chumraigh le comhéireamh Rust noctaigín ar leith agus comhpháiríreacha foinse an leabharlainne chaighdeánach
- Zig agus tógthaí cuimsithe chun traschompáil idir aicchiúirí
- Comhshuaig inneála tionscraí a raibh logáil isteach fiansa ar an asgnaí poiblik déanta go roimhe sin

### Próiseas scaoilthe le h-aon bhuaisce

Iar gnéad an tionscraí istigh, féadfar réamhamharc, tairgint poiblik oifigiúil, nó deimhniú aon-aicchiúil áitiúil a rith de réir is gá:

```bash
cd anydb/docker/anydb

# Réamhamharc an chomhthéacs a aithníodh, ainm an asgnaí, an uimhir chuingis agus an seicheamh ordaithe atá le rith
./dist.js --dry-run

# Traschompáil táirgí dhá-aidicchiúil, déan íomhá liostáin mheáchain agus tairg go dtí an asgnaí poiblik
./dist.js

# Tóg íomhá an aidicchiúil láithreach go háitiúil amháin chun deimhniú, gan tairgint chuig an idirlíon poiblik
./dist.js --no-push --platforms linux/arm64
```

Míniú ar roghanna gnáthscriptse:

- `--image`: sáraigh ainm an asgnaí íomhtha sprioc, nuair nach bhfuil sé curtha, loighdiúil an athróg chomhshuaigha nó asgnaí réamhshocraithe an chuntais logáilte isteach anois
- `--tag`: cuir dearbhaithe ar an gcluaisín íomhtha don scaoladh ar leith, go réamhshocraithe scaoiltear cluaisín cuingis, cluaisín cuingis le huimhir shimplí agus cluaisín "is déanaí" réamhshocraithe
- `--platforms`: sáraigh liosta platfórm tógtha sprioc, go réamhshocraithe cuimsíonn sé aicchiúil próiseáil coitianta ríomhaireon pearsanta agus óstaí ceo
- `--glibc`: sáraigh iarmhéid an laigh leibhríse bonn is ísle a ghlacann le comhoibriú don sprioc
- `--context`: sórsigh ainm an chomhthéacs inneála tionscraí go soiléir, nuair nach bhfuil sé curtha, aithníonn go huathoibríoch gach nod beo
- `--builder`: sáraigh ainm an sampla tógthaí il-aicchiúil
- `--skip-build`: léim céim tógtha an chompailteora, úsáid go díreach táirgí scaoilthe atá ann cheana sa ghnéad sprioc áitiúil chun iad a athphacáil
- `--no-push`: sionsaigh gníomh tairginte poiblice, nuair a bhfuil tógtha aon-phlaifórtha, cuir go díreach isteach sa eagrán íomhtha áitiúil
- `--dry-run`: priontáil toraidh an anailísithe agus plean na n-ordaithe amháin, gan compáil fhíor ná tairgint íomhtha a bhrú

### Tógtha ilchéimniu foinsechóimhe neamhspleách

I gcomhshuaig éifeachtaithe in-leanúna gan traschompailtóra réamhshuite, is féidir an chumraíocht ilchéimniu chaighdeánach a rith ó shnáith an spás oibre chód chun an phacáil agus an tairgint a chríochnú:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
