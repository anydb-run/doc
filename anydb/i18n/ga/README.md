# AnyDB

Is bunachar sonraí dáileachta, il-protocol é AnyDB, scríofa go hiomlán i Rust. Tá sé tógtha ar an stóras eochair-luach [TiKV](https://github.com/tikv/tikv) agus ar shéideáil gach-cod gan inghear, agus cuireann sé PostgreSQL (PG) agus Valkey (Redis) ar fáil mar phríomh-líne anois, fad is a bhfuil sé ag neartú bonnchothra na heagraíochta, an chlárlais, an ghnáthábháil, an innéacs, agus an bhailíocht droncáirte go leanúnach. Coinníonn MariaDB (MySQL) agus Oracle (IvorySQL) a n-impléachtaí agus a n-dearbhuithe, ach tá siad díobhailte de ghnáth agus iad á n-aistriú chuig an mbealachlín.

Tá sé ag consúlú il-phrotacal ar bhonn amháin stórais dáileachta, il-úinéireachta, agus tomhaistí, ag éirí as an ngá le clúistí ar leith a choinneáil do innill éagsúla. Tacaíonn sé freisin le scálaíocht chothrománach mhírshábháilte go dtí scála deich míonna agus is féidir milliúin naisc neamhghníomhacha a óstáil.

Ina theannta ar bheith i réir a thimpeall mar phríomh-bhunachar neamhspleách, is féidir aonAD a cheangal go díreach mar athchóip de phríomh-bhunachar PostgreSQL (PG) nó Valkey (Redis) atá ann cheana le haghaidh cúltaca coisclaí, dífhostaíocht anailíseacha ar léamh amháin, agus aistríocht torthúil. Fanann na gcumais chéanna do MariaDB agus Oracle ar an mbealachlín.

## Tacaíocht Protocol

Is iad PostgreSQL agus Valkey a bhfuil cinnithe ar an áirithheach de ghnáth, agus is féidir iad a ghearradh go roghnach le flaigh ghné Cargo. Ní cuid den tacar gné réamhshocraithe iad MariaDB agus Oracle, agus tá opt-in soiléir ag teastáil. Éisteann gach protocol ar phort ar leith agus ainsíonn sé a Spás Eochair féin le réamhír in-eagarúil, ag ligean do chluach TiKV amháin ilchod aonAD a óstáil gan mearbhall.

| Protocol | Port Réamhshocraithe | Flaigh Ghné | Stáid Réamhshocraithe | Raon Comhoiriúcháin agus Athchóipeála |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Cinnithe | Protocol PostgreSQL 19 agus athchóipeáil loighciúil dhéthreo trí `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Cinnithe | Protocol Valkey 9.2 (RESP2 de ghnáth, le hagóduithe RESP3 trí `HELLO 3`), Lua 5.1/Fheidhm (RESP2 de ghnáth, le RESP3 cinnithe trí `setresp(3)`), agus athchóipeáil `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Díobhailte, bealachlín | Protocol MariaDB 11.8 agus athchóipeáil Binlog dhéthreo |
| Oracle(IvorySQL) | `1521` | `oracle` | Díobhailte, bealachlín | Semantiaca bunaithe ar [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocol TNS, agus sreaim athruithe loighciúla |

Tá tástálacha athshreabhtha ó dheire go deire a chuireann le comhoiriúchán gnáthshreabhadh bunúsach le feidhmchláir agus uirlisí bainistíochta oscailte-bhunaidh ar fáil i [compat](https://atomgit.com/anydb/compat).

## Athchóipe agus Cúltaca Coisclaí

Trí sruthanna náisiúnta atáirgthe gach prótacail a ionghabháil, is féidir le AnyDB sonraí a shioncronú mar leagan cúltaca gan na bunachair sonraí príomhacha atá ann nó an cód feidhmchláir a athrú:

- Ardsábháil téarnaimh ó theip i bhfad ón suíomh: cláraigh le hathruithe ó phríomhbhunachar uachtair thar ionaid sonraí agus caomhnaigh iad go lárnach sa chluich TiKV céanna.
- Fiúntas léitheoireachta-amháin agus díluchtú tuairscíochta: déan cúram le do chuid fiosrúcháin ghnó léitheoireachta-amháin, asbhaintí staitisticí agus tarraingtí cúltaca chun an ualach ar an bpríomhbhunachar foinse a laghdú.
- Cosc ar lúba dáthreallacha agus aistriú céimnithe: bain úsáid as sainaithtithe bunaidh idirbhearta chun lúba atáirgthe a chosc, le tacaíocht do chomparáidí scríbhneoireachta dúbailte agus cleachtaí aistrithe le linn an mhigréidh.

## Il-úsáideacht agus Rialú

- Aoneas eagraíochtaí agus bunachar sonraí: tacaíonn sé le sainaithtithe eagraíochta `u64` agus sainaithtithe bunachar sonraí `u64`. Ní ídíonn eagraíocht fánach ach thart ar 1 KB de mheiteashonraí agus ní thugtar snáithíní tiomnaithe ná Réigiúin folmha di.
- Sceidealú nasc agus díhiodráitiú: cuireann sé pinnithe gach croí agus lúba imeachta líonra gan ghlas i bhfeidhm trí [hio](https://crates.io/crates/hio). Is féidir staid nasc fánach a dhíhiodráitiú agus a chur ar fionraí chun an t-íosleibhéal cuimhne a choinneáil faoi smacht.
- Rialú leithscéalta ceithre leibhéil: úsáidtear an luach is lú nach nialasach ar fud na leibhéal eagraíochta, bunachar sonraí, úsáideora agus seisiúin mar theorainn leithscéil, rud a chuireann srianta comhionanna ar fhiosrúcháin mhoillteacha agus ar idirbhearta fada.
- Tomhas úsáide agus cionroinnt costais: soláthraíonn sé staitisticí fíor-ama ar léitheoireachtaí agus scríbhneoireachtaí, ar ríomh agus ar úsáid stórála de réir eagraíochta, bunachar sonraí agus úsáideora, rud a fhágann gur furasta córas billíochta il-eagraíochta a thógáil.

## Coinbhleoirí Ar Scála Mór agus Roinnt Focal Síneach

- Stóráil do na céadta milliún coinbhleoir: roinntear coinbhleoirí Hash, Set, ZSet, List, Stream agus Bitmap in Valkey (Redis) ina bhfotheachtaí le leaganacha agus stóráiltear iad in TiKV. Scriostar coinbhleoirí móra trí athrú leagain in éineacht le glanadh cúlra asionra, agus spreagtar dúisigh do chlaontaí blocála trí shruthanna athraithe agus fógraí idir chroíthe.
- Roinnt focal Síneach agus cuardach téacs iomlán: úsáideann cuardach téacs iomlán SQL agus Valkey Search araon [mcut](https://crates.io/crates/mcut) chun focal Síneach a roinnt agus [lexf](https://crates.io/crates/lexf) chun foirm focal a chaighdeánú chun innéacsanna inbhéartacha a thógáil.

## Slímháirseáil: MariaDB agus Oracle

Is é raon feidhme seachadta an úsáideora don chéim seo ná PostgreSQL, Valkey, agus an bunús comhroinnte. Fanann sraitheanna prótacail, canúna, amhairc chórais, atáirgthe agus comhoiriúnachta MariaDB agus Oracle sa stór agus sa gheata aischéimnithe, ach ní cuid den dáileadh réamhshocraithe iad:

- Ní chuimsíonn gnéithe réamhshocraithe Cargo de `app/srv` agus `app/embed` ach `pg`, `valkey`, `builtin_all`, agus `pg_abi`; chun MariaDB nó Oracle a thógáil, teastaíonn gné `mariadb` nó `oracle` go sainráite.
- Cuireann cumraíochtaí forbartha coimeádán agus áitiúla `mariadb.enabled` agus `oracle.enabled` go `false` mar réamhshocrú; is féidir le cumraíochtaí comhtháthúcháin tiomnaithe iad a chur ar ais ar siúl.
- Tá a gcártaí tasc faoi `issue/next/`, grúpáilte de réir sraith chomhoiriúnachta, riaracháin, atáirgeadh, feidhmchláir éiceachórais, agus feidhmíocht. Ní sheolann an príomhlíne reatha lánaí comhuaineacha dóibh.
- Leanann `./test.sh` agus `./sh/clippy.sh` orthu ag úsáid `--all-features`, mar sin fanann na tástálacha atá ann cheana don dá inneall mar gheata gan aischéimniú seachas mar sprioc ghlactha reatha.

Chun iad a chumasú arís, ní mór carn oibre P0/P1 do PostgreSQL, do Valkey agus don bhunsraith chomhroinnte a ghlanadh, ar a laghad cosán glactha in-atáirgthe amháin d’fheidhmchlár fíor a sholáthar, agus a dheimhniú nach nglacfaidh siad seilbh arís ar chosáin an fhorghníomhaitheora chomhroinnte nó ar chosáin chomhroinnte an phrótacail.

## Struchtúr an Mhodúil

| Eolaire | Freagrachtaí |
| --- | --- |
| `core/` | Cineálacha neodracha maidir le prótacail, códú uimhríochtúil, srathú túplaí, agus luacháil slonn véictearthe |
| `codec/` | Ionchódú dénártha agus uirlisí giniúna cód |
Sraith iompair gRPC TiKV, rialú sreafa, láimhseáil Keyspace, agus comhordú idirbhearta
Meiteashonraí catalóige, AutoID, innéacsanna, stóráil idirbheartach, DDL ar líne, páirteáil, agus cuardach iomlán téacs
Prótacal sreang PostgreSQL, iontráil líonra, SPI, macasamhlú loighciúil, agus freastalaí
Anailís SQL, barrfheabhsaitheoir, giniúint phleananna cur chun feidhme, radhairc chórais, teangacha nósanna imeachta, agus spreagairí
Breiseáin fhorbartha ionsuite agus aistritheoirí comhoiriúnachta PG C ABI
Runtáin ionsuite, deamhán seirbhíse, agus uirlisí líne-ordaithe
Meastóireachtaí comhoiriúnachta croí agus cásanna tástála bailíochtaithe de cheann go ceann

## Tosú go Gasta le Containéirí

Clónaigh an [stór leagan amach containéirí AnyDB neamhspleách](https://github.com/anydb-run/docker) chun grúpa taispeántais nó timpeallacht forbartha áitiúil a chur ar siúl le consól ionsuite in aon chliceáil amháin:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clúster croí íosta (le coinbhleacht sonraí suiteáilte ag ./data/pd agus ./data/tikv)
./up.js

# Nó seol an timpeallacht forbartha áitiúil aon-bhrú le pgAdmin 4 gan focal faire agus consól phpMyAdmin
./dev.js
```

Do líonraí sa Mhórthír Shínis, is féidir leat an URL AtomGit `https://atomgit.com/anydb/docker.git` a úsáid ina ionad; féach [docker](https://atomgit.com/anydb/docker) le haghaidh tuilleadh faisnéise ar roghanna agus paraiméadair cumraíochta.

## Tógáil agus Rith

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Úsáideann comhaid chumraíochta formáid [NestedText](https://nestedtext.org/) agus déantar iad a pharsáil le [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: Ainm Keyspace API v2.
- `auto_create_keyspace`: an gcruthófar an Keyspace go huathoibríoch trí PD má tá sé in easnamh.
- `worker_core_cnt`: líon na gcroí oibrithe. Cuirtear croí bonneagair breise amháin ar leataobh go huathoibríoch do CDC agus GC.
- `plain_listen`: seoladh éisteachta do sheirbhísí gan criptiú.
- `admin_listen`: seoladh éisteachta don gcomhéadan riaracháin agus do mhéadracha monatóireachta.
- `default_org_timeout`: teimpléad réamhshocraithe moillte do eagraíochtaí nua, i mílseicindí (`0` a chiallaíonn gan teorainn).
- `tls_mode`: mód slándála iompair; tacaíonn sé le `disabled`, `allow`, agus `require`.
- `tikv.pd_endpoint_li`: liosta seoltaí nód PD scartha le cuibhreanna.

Féach [bench](https://atomgit.com/anydb/bench) le haghaidh tástálacha strus feidhmíochta agus torthaí comparáideacha.
