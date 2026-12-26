<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ga/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ga/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ga/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ga/mobile.24.svg" width="100%" alt="Cliceáil chun trial a dhéanamh ar eon sonraí scipthe ilghuthúnach AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

Is bunachar sonraí dáilte ilphrotacail é AnyDB a scríobhadh go hiomlán in Rust. Tá sé bunaithe ar eochairí [TiKV](https://github.com/tikv/tikv)

Cuireann sé ilghné phrótacal le chéile ar bhonn comhchosúil stórála dáilte, ilchónaíochta agus tomhais úsáide, gan gá clústair neamhspleácha a choinneáil do innill éagsúla. Tacaíonn sé le leathnú cothrománach réidh; is féidir é a scálú go dtí scála na gcéadta míle, agus is féidir leis na milliúin nasc fánacha a láimhseáil.

Seachas é a rith mar phríomhbhunachar sonraí neamhspleách, is féidir AnyDB a chur suas go díreach mar chóip le príomhbhunachar PostgreSQL (PG) nó Valkey (Redis) atá ann cheana, chun cúltacaí i bhfad ón áit, díluchtú anailíse léite-amháin agus aistriú inchurtha a dhéanamh. Tá cumais chomhchosúla do MariaDB agus Oracle fós ar an mbealach.

## Tacaíocht Phrótacal

Tá PostgreSQL agus Valkey cumaithe go réamhshocraithe ar an bhfreastalaí, agus is féidir iad a ghearradh de réir mar is gá trí chomharthaí gné Cargo. Níl MariaDB ná Oracle i measc na ngné chomhchreachta réamhshocraithe, agus caithfear iad a chumasú go sainráite. Éisteacht gach prótacail ar phort neamhspleách, agus scarann réimse roghnach a spás eochair féin, rud a fhágann gur féidir le clústar TiKV amháin ilfhreastalaíocht a dhéanamh ar iarratais AnyDB gan cur isteach ar a chéile.

| Prótacal | Port réamhshocraithe | Comhartha gné | Stádas réamhshocraithe | Comhoiriúnacht agus raon cóipeála |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Cumaithe | Prótacal PostgreSQL 19 agus cóipeáil loighciúil dhá-threo bhunaithe ar `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Cumaithe | Prótacal Valkey 9.2 (RESP2 mar rogha réamhshocraithe, ardaithe go RESP3 trí `HELLO 3`), Lua 5.1/fheidhmeanna (RESP2 mar rogha réamhshocraithe, RESP3 cumaithe trí `setresp(3)`) agus cóipeáil `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Míchumaithe, ar an mbealach | Prótacal MariaDB 13.2 agus cóipeáil dhá-threo Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Míchumaithe, ar an mbealach | Sémantach bunaithe ar [IvorySQL](https://github.com/IvorySQL/IvorySQL), prótacal TNS agus sruth athrúcháin loighciúil |

Tástálacha cúlaithe ceann-go-ceann a chumhdaíonn comhoiriúnacht le príomhshruthanna oibre aipeanna foinse oscailte agus uirlisí bainistíochta; féach [compat](https://atomgit.com/anydb/compat) do níos mó.

## Cóipeanna agus cúltacaí i bhfad ón áit

Trí shruthanna cóipeála dúchasacha gach prótacail a ionghabháil, is féidir le AnyDB sonraí a shioncronú mar chóipeanna gan aon athrú a dhéanamh ar an bpríomhbhunachar nó ar chód an aip atá ann cheana:

- Cúltacaí téarnaimh ó thubaist i bhfad ón áit: sruthaíonn athruithe ó phríomhbhunachar suas thar ionaid sonraí éagsúla, agus stóráiltear iad go heagraithe sa chlustar TiKV céanna.
- Díluchtú do ghnó léite-amháin agus tuairiscí: láimhseáil ceisteanna gnó léite-amháin, easpórtáil staitisticí agus tarraingt cúltacaí, chun an ualach ar an bpríomhbhunachar foinse a laghdú.
- Cosc ar lúba dhá-threo agus aistriú céimnithe: úsáidtear aithintitheoirí foinse trasnaithe chun lúba cóipeála a chosc, agus tacaítear le comparáid dhá-scríobha agus cleachtaí aistrithe le linn an aistrithe.

## Il-tenantaigh agus Baineasacht

- Sciarraíocht eagraíochta agus bunachar sonraí: tacaítear le haidlontóirí eagraíochta `u64` agus aidlontóirí bunachar sonraí `u64`. Ní chaitheann eagraíocht fánach ach thart ar 1 KB de mheiteashonraí, agus ní dháiltear snáitheanna ná Réigiúin fhalasta uaidhe.
- Sceidealú nasc agus dehidridiú stádais: bainimid úsáid as [hio](https://crates.io/crates/hio) chun nascadh gach croí agus ciorcad imeachtaí líonra gan ghlas a chur ar bun. Is féidir stádas nasc fánach a dhéhidridiú agus a chur ar fionraí chun líne na cuimhne a choinneáil i gcnéas réasúnta.
- Bainistiú leithscéalta ceithre leibhéal: tógtar an luach is lú neamh-nialasach ó leibhéil an eagraíochta, an bhunachair sonraí, an úsáideora agus an tseisiúin mar uasteorainn leithscéil, agus cuirtear srianta aonfhoirmeacha ar chuardaigh mhall agus ar thrasnithe fada.
- Tomhas úsáide agus roinnt costais: tomhaistear úsáid léite-scríobhtha, ríomhaireachta agus stórála go réadama de réir eagraíochta, bunachair sonraí agus úsáideora, rud a éascaíonn córas táillí il-eagraíochta a thógáil.

## Cóimhreasanna ollmhóra agus roinnt fhocal as Cétinéise

- Stóráil chomhréacsanna ar scála na gcéadta milliún: roinntear cóimhreasanna Hash, Set, ZSet, List, Stream agus Bitmap i Valkey (Redis) ina fho-eochracha le leaganacha agus stóráiltear iad in TiKV. Scriostar comhréacsanna móra trí shwitch leagain i gcomhcheangal le glanadh cúlra asionraithe, agus spreagtar cuimil na gciúin blocálta trí shruthanna athrúcháin agus fógraí idir-chroíthe.
- Roinnt fhocal as Cétinéise agus cuardach iomlán: úsáideann cuardach iomlán SQL agus Valkey Search [mcut](https://crates.io/crates/mcut) chun roinnt fhocal as Cétinéise a dhéanamh, agus [lexf](https://crates.io/crates/lexf) chun foirm fhocal a chaighdeánú chun innéacs inbhéartach a thógáil.

## Bealach: MariaDB agus Oracle

Sa chéim seo, cuimsíonn an t-íoscur a sheolannar chuig úsáideoirí PostgreSQL, Valkey agus comhpháirteanna bunúsacha comhroinnte. Tá prótacail, canúintí, radhairc chórais, cóipeáil agus tacair chomhoiriúnachta MariaDB agus Oracle fós sa stór cód agus sna sáraitheacha tástála cúlaithe, ach ní chuirfear san eisiúint réamhshocraithe iad:

- Ní chuimsíonn gnéanna réamhshocraithe Cargo d'`app/srv` agus `app/embed` ach `pg`, `valkey`, `builtin_all` agus `pg_abi`; chun MariaDB nó Oracle a thógáil, caithfear gné `mariadb` nó `oracle` a chumasú go sainráite.
- Socraítear `mariadb.enabled` agus `oracle.enabled` go `false` go réamhshocraithe i gconfgiúirí comhréacsanna agus forbairt áitiúil; is féidir iad a athchumasú trí chonfgiúirí comhtháthaithe ar leith.
- Tá cairteanna tasc gaolmhara suite sa phas `issue/next/`, agus tá siad grúpáilte de réir tacar comhoiriúnachta, bainistíochta, cóipeála, aipeanna éiceachórais agus feidhmíochta. Faoi láthair, níor dháiltear cainéil forbairte comhleanúnacha dóibh sa phríomhshruth.
- Úsáideann `./test.sh` agus `./sh/clippy.sh` fós `--all-features`, mar sin tá na tástálacha atá ann cheana do na hinneall ar bhealaí fós ina sáraitheacha tástála cúlaithe, seachas ina gcuspóirí glactha reatha.

Chun iad a athchumasú, caithfear ar dtús na cásanna P0/P1 atá fágtha i gcúl do PostgreSQL, Valkey agus na comhpháirteanna bunúsacha comhroinnte a chríochnú, bealach glactha amháin ar a laghad a thabhairt a d'fhéadfaí a atáthú ó fheidhmchlár fíor, agus a dheimhniú nach n-úsáidfí na feithiclí comhroinnte ná na bealaí prótacail arís.

## Struchtúr Módúil

| Eangaí | Dáil |
| --- | --- |
| `core/` | Cineálacha neamhspleácha ó phrótacal, códú/díchódú frámaí, códú uimhríochta, sraitheáil tupaile, struchtúir bhunúsacha cuardaigh iomláine agus luacháil chomhfhreagairtí veicteora |
| `net/` | Bunphrimití líonra comhroinnte idir phrótacail agus comhtháthú éisteachtaí |
| `kv/` | Sraith iompair gRPC TiKV, comhphróiseálaithe, rialú tráchta, láimhseálaithe Keyspace agus comhordú trasnithe |
| `engine/` | Meiteashonraí catalóige, AutoID, innéacsanna, stóráil trasnithe, DDL ar líne, páirteanna, cuardach iomlán, catalóg eagraíochta, tomhas úsáide agus gabháil athrúcháin |
| `sql/` | dialectaí SQL, ionramh idirmheánach, optamú pleananna, feidhmchláir fheidhmiúcháin, meaisíní fíorúla agus brúiteoirí |
| `db/pg/` | prótacal PostgreSQL, parsáil, ceangal, rochtain líonra, innill, radhairc chórais agus cóipeáil loighciúil |
| `db/valkey/` | prótacal Valkey, stóráil, freastalaí, cóipeáil, cainníochtaí, Lua, JSON agus cuardach |
| `db/mariadb/`、`db/oracle/` | prótacail agus cur chun feidhme MariaDB agus Oracle sa chlar bealaigh |
| `plugin/` | breiseáin leathnaithe ionsuite agus aiceadaí comhoiriúnacha le PG C ABI |
| `app/` | rithchomhthéacsanna ionsuite, seirbhísí cúlra, comhéadain bhainistíochta agus uirlisí líne-ordaithe |
| `dev/` | ionadaithe tástála agus rithchomhthéacsanna cúnta forbartha |
| `tests/` | cásanna tástála chun comhoiriún

## Tús tapa le húsáid chonair

Clónaigh an [stór leaganachta suímh chonair AnyDB](https://github.com/anydb-run/docker) neamhspleách; is féidir leat an glúine léirithe nó an timpeallacht fhorbartha áitiúil le consól ionsuite a thosú le haon bhrú:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# An glúine bhunúsach is lú (sonraí buanaithe agus nasctha i ./data/pd agus ./data/tikv)
./up.js

# Nó tosaithe trí thimpeallacht fhorbartha áitiúil aon-bhrú, lena n-áirítear consóil pgAdmin 4 agus phpMyAdmin gan focal faire
./dev.js
```

Do líonraí i nGonghuaslon na Síne, is féidir an seoladh AtomGit `https://atomgit.com/anydb/docker.git` a úsáid ina ionad; le haghaidh tuilleadh eolais faoi roghanna cumraíochta agus paraiméadair, féach [docker](https://atomgit.com/anydb/docker).

## Tógáil agus Rith

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Tástáil a rith

Rith `./test.sh` i gcorn an stórais, gach feidhm in ómand, tástálacha coitianta a chur i gcrích agus teiptheacha a shuimeáil. Le linn fhorbartha, úsáid `-p` chun pacáistí a roghnú agus `--test` chun grúpaí tástála a roghnú, chun tástálacha neamhbhainteacha a sheachaint ón gcompáil. Is féidir codán ainm cásanna a chur ag an deireadh.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Tá cásanna úsáide ceadanna, ordú, líonra, sreafaí agus stóráil Valkey faoi `access`, `command`, `network`, `pipeline` agus `storage` faoi seach. Cuir cásanna nua sa chomhadlann chomhfhreagrach, agus cláraigh an modúl in `main.rs`. Ní mór tástálacha a bhfuil gá acu le scaoileadh foriomlán neamhspleách a chompáil ar leith.

Tá spás oibre neamhspleách ag an gcomhéadan bainistíochta; rith `./app/admin/test.sh` chun ceadanna áitiúla agus léamh/sgríobh úsáide a sheiceáil. Cuir `--all` leis chun fíorchruthú árasán, grúpaí ríofa agus próisis tomhais a fhíorú ag an am céanna; ní mór `anydbd` a thógáil ar dtús.

### Cumraíocht

Úsáideann an comhad cumraíochta formáid [NestedText](https://nestedtext.org/), agus déantar é a pharsáil le [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: réimír spás eochair API v2 a roinntear idir gach innill.
- `node_id`: uimhir uathúil foriomlán don nód ríofa.
- `auto_create_keyspace`: an gcruthófar an spás eochair go huathoibríoch trí PD mura bhfuil sé ann.
- `worker_core_cnt`: líon na gcroí oibre. Cuirfidh an córas croí bonneagair eile ar fáil go huathoibríoch do CDC agus GC.
- `admin_listen`: seoladh éisteachta an aighnéad bainistíochta agus na mpointí sonraí monatóireachta.
- `default_org_timeout`: teimpléad tréimhse loingseoireachta réamhshocraithe d'eagraíochtaí nua, i mílseaganda (`0` = gan teorainn).
- `tls_mode`: mód sábháilteachta iompair; tacaítear le `disabled`, `allow` agus `require`; maidir leis an dá cheann dheireanacha, ní mór `tls_cert` agus `tls_key` a chumrú araon.
- `pg`, `mariadb`, `oracle`, `valkey`: roinní cumraíochta neamhspleácha do gach innill; rialaíonn `enabled` an fionraíocht éisteachta, agus cumraíonn `plain_listen` an seoladh éisteachta téacs sholáite.
- `valkey.inline_value_max_byte`: uasteorainn chun luach a stóráil go comhtháite; má sháraítear í, aistrítear chuig cosán bloic.
- `tikv.pd_endpoint_li`: liosta de sheoltaí nóid PD, scartha le cuibhreanna.

## Scaoileadh Réamhchompilála agus Tógtha Trasplatfoirm

Nuair a chuirtear an taid `pg-v*` ar aghaidh, tógfaidh an sreabhadh oibre, i gcomhthréimh, sé phacáiste scaoilte (Linux, macOS agus Windows (MSVC)) i gcomhtháiner Linux (`anydb.pg-<os>-<arch>.tar.zst` agus `SHA256SUMS.txt`), agus scaipfear iad go dtí GitHub Releases.

Sruth tógtha, bailíochta agus scaoilte aon-chniúil ar an gcómhaireáil áitiúil:

```bash
# Réamhchompíláil chrosphlatfoirm Docker ar an gcómhaireáil áitiúil agus bailíochtú gach spásáin (úsáideann sé an foinse eangail ci/env/local.env mar dheighilt)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Réamhamharc nó rún a chur i gcrích scaoilt aon-chniúil (nuashonraigh VERSION, seiceáil isteach, cur taid agus cuir ar aghaidh chuig GitHub trí SSH)
./dist.js --dry-run
./dist.js
```

Féach ar [Scaoileadh Trasplatfoirm agus Comhghruamaíocht Leanúnach](https://atomgit.com/anydb/anydb/blob/main/ci/README.md) do mhíniú ar athrúin comhaid chéimeacha (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), nuashonraíocht eangail go héangallach agus scrioptaí sreabhadh oibre.

Le haghaidh tástálacha brú feidhmíochta agus torthaí comparáid, féach [bench](https://atomgit.com/anydb/bench).
