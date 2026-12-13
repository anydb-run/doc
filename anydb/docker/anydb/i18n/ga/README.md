# Tógáil íomhá coimeádáin AnyDB agus foilsiú poiblí ar an gcóras

Cuirtear síos ar íomhánna coimeádáin il-ealaíne do AnyDB, ar chumraíochtaí bunseirbhíse agus ar uirlisí uathoibríocha le haghaidh comhcheangal agus seoladh ar fáil.

Tá an t-íomhá bunaithe ar bhonn riteach dinimiciúil éadrom; agus a mhéid á laghdú, coinnítear an cumas modúil leathanaigh sheachtracha a luchtú go dinimiciúil. Is féidir léi nasc a dhéanamh le clúster stórála eochairluacha dáilte agus seirbhísí a chur ar fáil ag baint úsáid as prótacail chomhoiriúnacha gan aon chuspóir.

## Míniú na ngluaisní

- `.dockerignore`: liosta bán don chomhthéacs tógála; ní cheadaítear ach torthaí an chomhchomhcheangail agus an treoraí cumraíochta réamhshocraithe
- `Dockerfile`: sonrú íomhá athrúneacha éasca don phacáistiú toráin tras-architeachtúil
- `Dockerfile.source`: sonrú tógáil foinse il-chaighide neamhspleách do chomhshoideanna gan comh-chomhpháirchiú
- `dist.js`: scriopt bunaithe ar Bun le haghaidh comhcheangal il-ealaíne, seoladh chuig stór poiblí agus comhthráthú leathanaigh chur síos
- `conf/anydb.nt`: teimpléad cumraíochta réamhshocraithe don fhreastalaí a phacáiltear san íomhá

## Tosaigh clúster coimeádán go tapa

Roinneadh an t-eispéireas laethúil, an t-eagrú taispeántais agus an timpeallacht forbartha uathoibríoch áitiúil lena n-áirítear consól bainistíochta ina fo-thaisceán ar leith. Clónaigh an taisceáin leaganachta seo go díreach chun é a thosú:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Tosaigh clúster taispeántais éadrom (mónaítear ./data/pd agus ./data/tikv go huathoibríoch)
mkdir -p data/pd data/tikv
docker compose up -d

# Nó bain úsáid as an scriopt forbartha agus deannaigh uathoibríoch chun timpeallacht iomlán áitiúil lena n-áirítear consól ionsuite a thosú
cd dev && ./up.js
```

Mura bhfuil rochtain agat ar GitHub, is féidir leat seoladh AtomGit a úsáid chun é a chlónáil: `https://atomgit.com/anydb/docker.git`. Féach [Taisceáin leaganachta coimeádán](https://github.com/anydb-run/docker) le haghaidh tuilleadh eolais faoi threoracha agus roghanna.

## Roghnú íomhánna agus straitéis tógála

- Úsáideann an bonn riteach an leagan neamh-údaraithe [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), nach gcoinníonn ach na leabharlanna riteacha dinimiciúla agus na teastais is lú; scriostar an t-eadraimhordaitheoir agus an bainisteoir pacáistí, agus coinnítear an cumas leathanaigh sheachtracha a luchtú go dinimiciúil
- Ag an am comhpháirchiú, cuir optimíocht nasc uile, aon aonad comhpháirchiú, straitéis ceatalacha cealaigh dhíreach, agus stríopa sionmbaí ar siúl; tar éis comh-chomhpháirchiú ar an óstáig chun comhadanna rithiúla dhá-architeachtúil a tháirgeadh, cuir isteach sa bhabh ionad.
- I gcóras na mbonnlínte tionscnaimh phróiseóra, tá tacar tionscnaimh AVX2 agus AES riachtanach do phlátaí deisc agus freastalaí; tá tacar tionscnaimh faidhlikigh leathnaithe agus veictear riachtanach do phlátaí leabaithe agus freastalaí dlúthais

## Compáil agus scaoileadh chuig an idirlíon phoiblik

### Éilimh chomhshuaigh

- An rithtseachta Bun atá ag teastáil don script scaoilte a rith
- Ceadúnas an tslabhra uirlisí a chumraigh le comhéireamh Rust noctaigín ar leith agus comhpháiríreacha foinse an leabharlainne chaighdeánach
- Zig agus tógthaí cuimsithe chun traschompáil idir aicchiúirí
- Comhshuaig inneála tionscraí a raibh logáil isteach fiansa ar an asgnaí poiblik déanta go roimhe sin

### Próiseas scaoilthe le h-aon bhuaisce

Tar éis dul isteach i dtreoraí pacála na híomhá, féadfar, de réir mar is gá, réamhamharc a dhéanamh, seoladh poiblí oifigiúil, nuashonrú leathanaigh chur síos amháin, nó fíordheimhniú áitiúil aon-ealaíne:

```bash
cd anydb/docker/anydb

# Réamhamharc an chomhthéacs a aithníodh, ainm an asgnaí, an uimhir chuingis agus an seicheamh ordaithe atá le rith
./dist.js --dry-run

# Comhcheangail torthaí do dhá ealaín, cruthaigh íomhá liosta mheasctha, seol chuig an stór poiblí agus comhthráthaigh an leathanach cur síos Béarla
./dist.js

# Comhthráthaigh leathanach cur síos Béarla an stóir le Docker Hub amháin; ná déan comhcheangal ná seoladh na híomhá a dhéanamh
./dist.js --readme-only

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
- `--readme`: sonraigh go sainráite an bealach chuig an doiciméad a úsáidtear chun leathanach cur síos stór Docker Hub a nuashonrú (is é an doiciméad ag bun an taisceáin leaganachta an rogha réamhshocraithe; má bhíonn sé rófhada, filítear ar an bhfoinsí Béarla ionsuite)
- `--readme-only`: comhthráthaigh agus nuashonraigh leathanach cur síos stór Docker Hub amháin; fágtar an comhcheangal agus an seoladh íomhá ar lár
- `--no-readme`: tar éis an íomhá a sheoladh, fágtar comhthráthú leathanaigh chur síos stór Docker Hub ar lár
- `--dry-run`: priontáil toraidh an anailísithe agus plean na n-ordaithe amháin, gan compáil fhíor ná tairgint íomhtha a bhrú

### Tógtha ilchéimniu foinsechóimhe neamhspleách

I dtimpeallacht leanúnach comhtháthaithe gan comhcheanglaí réamhshuiteáilte, féadfar an comhad cur síos il-chéim caighdeánach a rith ag bun an spáis oibre príomhchód chun an pacáil agus an seoladh a chríochnú:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
