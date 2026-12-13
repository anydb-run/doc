# Comhordú Comhtháthaithe AnyDB agus Comhthéacs Forbartha Áitiúil

Suimiúchtaí comhordaithe comhtháthaithe chun clúster taispeántais AnyDB a chur ar siúl go tapa agus comhthéacs forbartha agus dífhabhtaithe áitiúil aon-stóip, le ceangaltais bolair dháta buan as an mbosca agus le rochtain consóil riaracháin ionfhríte.

## Ag Clónáil an Eitleoire Dáileacháin

Clónáil an pasráid dháileacháin ón eitleoire óstáin chód phoiblik chun tosú láithreach—ní gá an eitleoire foinse iomlán a íosluchtú:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

Ar na líonraí atá bunaithe sa Shín, is féidir leat clónáil ó fhoinse AtomGit freisin:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Réamhaisnéis Pasráide

- `.env.example`: Comhad sampla d'athróga comhshaoil don chluistir taispeántais, lena n-áirítear cláir íomhá réamhshocraithe, portanna comhshocaithe don luúbpháirt an óstáin, agus creidmheas sampla
- `docker-compose.yml`: Comhad comhordaithe éadrom don chluistir taispeántais a thosaíonn an sceaideálacha meiteathais, na nodanna stórála eochairluach, agus an príomhsheirbhís i sraith
- `conf/anydb.nt`: Teimpléad socrúcháin don phríomhsheirbhís laistigh den chomhtháthach, socraithe de réir réamhshocraithe chun ceangal a dhéanamh le sceaideálacha an bhunaithe sa líonra céanna agus portanna protaicóil chomhoibrithe a thaispeáint
- `conf/pd.toml`: Socrúchán sceaideálacha meiteathais le copáil amháin
- `conf/tikv.toml`: Socrúchán stórála dáileach le hinéigh dara glúin agus glanadh bunaithe ar TTL cuidithe
- `conf/pgadmin/servers.json`: Liosta eangach ceangail gan fhocal sláin atá réamhshocraithe; cuirtear focail sláin logáin an chuilnneachais ist go huathoibríneach trí athróga comhshaoil
- `dev/docker-compose.yml`: Comhad comhordaithe forbartha agus dífhabhtaithe áitiúil a chuireann seirbhís consóil saor logála os cionn an chluisitéir taispeántais
- `dev/up.js`: Scripte le cliog amháin chun eochraí agus teanga an chórais a eagrú, ansin gach seirbhís forbartha a thosú
- `dev/down.js`: Scripte chun an clúistir forbartha a stopadh; coimeádtear na pasráidí dháta buana áitiúla de réir réamhshocraithe

## Comhthéacs Forbartha Áitiúil le Cliog Amháin

Oiriúnach do fhorbairt laethúil áitiúil agus tástáil chomhtháthaithe; tosaíonn an nod meiteathais, innlín stórála, príomhsheirbhís, agus consól riaracháin ionfhríte ag an am céanna:

```bash
cd dev
./up.js
```

Déanann an scripte túsairimh an socrú seo a leanas go huathoibríneach:

- Ar an gcéad rith, gineann sí comhad socrúcháin comhshaoil áitiúil ar féidir leis an úsáideoir reatha é a léamh amháin, ag scríobh focail sláin ceangail an bhunachair sonraí agus na tairise an chuilnneachais a gintear go randamach chun creidmheas a choinneáil as argaonta líne ordair nó as stair na heitleoire
- Brathann sé go huathoibríoch teanga comhéadain chosúlacht le feidhmiú an chórais oibriúcháin agus scríobhann sé isteach í i rogha an chomhéadain, rud a chuireann deireadh leis an gá teangacha a athrú go láimh nó sonraí logála isteach an chomhéadain a iontráil
- Tá iontráil nasc réamhshocraithe sa chomhéadan, mar sin is féidir leat an comhéadan bainistíochta bunachar sonraí agus táblanna a oscailt go díreach gan seoltaí óstáin nó pasfhocail bhunachar sonraí a líonadh go láimh
- Nuair a bhí an tosú críochnaithe, seolann an córas brabhsálaí go huathoibríoch i dtimpeallachtaí deisce chun an comhéadan a oscailt, agus priontáiltear na horduithe nasc prótacail uile chomh maith le pasfhocal rochtana an taisce

Cur síos ar pharaiméadair choitianta:

- `--pull`: Tarraing an íomhá is déanaí ón taifeadán poiblí sula dtosófar
- `--no-open`: Scipeáil an brabhsálaí a sheoladh go huathoibríoch tar éis don tosú agus don chumraíocht teanga a bheith críochnaithe
- `--context`: Sonraigh ainm comhthéacs inneall na containéire go follasach; mura sonraítear é, déantar na seirbhísí atá ar fáil a bhrath go huathoibríoch
- `--lang`: Sáraigh cód teanga an chomhéadain go láimh; mura sonraítear é, déantar é a mheaitseáil go huathoibríoch le teanga chórais an óstáin

Stad an chomhlacht forbartha:

```bash
# Stad agus bain na containéirí amháin; coinneofar sonraí buan agus cumraíocht phasfhocal áitiúil
./down.js

# Stad na containéirí agus glan an treoraí sonraí buan freisin
./down.js --clean
```

## Tús a chur leis an gcomhlacht taispeántais

Is oiriúnach an ordlathas seo a leanas le haghaidh fíorú íosta nó triail chuirithe ar fhreastalaí, agus treoráin bhuan á ngabháil go follasach le treoraí oibre an óstáin:

1. Cruthaigh an treoraí gabhála buan agus tosú sa chúlra:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Seo a leanas mapálacha toirte sonraí ón óstán go dtí na containéirí:

- Gabháiltear `./data/pd` le treoraí an chontainéir sceidealaithe `/pd-data`, agus stóráiltear topolaíocht an chomhlachta agus staid na nóiméadchló go buan ann
- Gabháiltear `./data/tikv` le treoraí an chontainéir stórála `/tikv-data`, agus stóráiltear sonraí bunúsacha eochair-luach agus logaí go buan ann

De réir réamhshocraithe, ní bhaineann an t-ordlathas taispeántais ach le seoladh ciorcaid an óstáin, agus cuireann sé rochtain thapa áitiúil gan phasfhocal ar fáil trí athróga timpeallachta; chun é a nochtadh go poiblí nó é a chur i bhfeidhm i dtáirgeadh, féach ar an bhail timpeallachta samplach chun sonraí logála isteach a chumrú go neamhspleách agus an bratach gan phasfhocal a bhaint.

3. Seiceáil staid an chomhlachta agus déan tástáil ar na deiridhphointí:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Nasc le port gach prótacail chomhoiriúnachta le haghaidh triail:

```bash
# Nasc le port prótacail PostgreSQL
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Nascainn le port prótacail MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Nascainn le port prótacail Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Seiceáil scríbhinní diosca, stop nó athshocraigh sonraí:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## Cód foinse agus leaganacha poiblí na híomhá

Is íomhánna éadroma rite ar il-hineachas iad, agus tá siad pacáilte bunaithe ar chomhshaol rite dinimiciúil neamhshpriocdhírithe Debian íosta. Coinnítear na scriptí tógála agus na comhaid tuairiscithe comhfhreagracha i bhfo-threoir phacáistiú na gcoimeádán sa phríomhstór foinse: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) agus [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
