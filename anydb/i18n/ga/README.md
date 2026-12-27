<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ga/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ga/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ga/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ga/mobile.24.svg" width="100%" alt="Cliceáil chun triail a bhaint as Bunachar Sonra Scaipthe Ilchomharsúid AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

Is éard is bunachar sonra ilchomharsúide é AnyDB, scríofa go hiomlán i Rust, agus tógtha ar eangach comhordanach stórála eochraeint, ar aonad rith gan ghuaisteach comhroinnte ar chearnóg amháin agus ar inneall stórála dlúis áitiúil.

Téann sí ilchomharsúidí i gcomhlacht le hinneall stórála comhchoiteann, le ilchónaitheoireacht agus le tomhas úsáide, gan gá le heagsamhla neamhspleách a choinneáil do ghnéithe éagsúla. Tacaíonn sí le leathnú glan agus le tarvlíonadh agus cur i gcúinne na míonna ceangal fánacha.

Seachas é a rith mar phríomhbhunachar sonraí neamhspleách, is féidir AnyDB a chur suas go díreach mar chóip le príomhbhunachar PostgreSQL (PG) nó Valkey (Redis) atá ann cheana, chun cúltacaí i bhfad ón áit, díluchtú anailíse léite-amháin agus aistriú inchurtha a dhéanamh. Tá cumais chomhchosúla do MariaDB agus Oracle fós ar an mbealach.

## Tacaíocht Phrótacal

PostgreSQL agus Valkey cinnithe ag an bhfreastalaí go hardúil, agus is féidir iad a ghéagú de réir gá le caighdeáin ghnéithe Cargo. Níl MariaDB ná Oracle san eagrasc ghnéithe réamhshocraithe; is gá iad a chur ar shiúl go soiléir. Aclaíonn gach comharsúid port neamhspleách, agus éiríonn a dtionsóil sonraí aithinitheacht trí réamh-eochracha sraith eochracha, ionas go bhféadfaidh eagsamhál amháin gach oideann a óstáil gan tionchar idir a chéile.

- PostgreSQL (`pg`, cinnithe go hardúil, port réamhshocraithe `5432`): Comharsúid PostgreSQL 19 agus athchóipeáil lógach dhéthreosach bunaithe ar `pgoutput`.
- Valkey (`valkey`, cinnithe go hardúil, port réamhshocraithe `6379`): Comharsúid Valkey 9.2 (réamhshocaithe RESP2, a uasghrádú go RESP3 trí `HELLO 3`), Lua 5.1/fheidhmeanna (réamhshocaithe RESP2, a chur i bhfeidhm RESP3 trí `setresp(3)`) agus athchóipeáil `PSYNC2`/AOF.
- MariaDB (`mariadb`, réamhshocaithe díobailt, léarscáil beatha, port réamhshocraithe `3306`): Comharsúid MariaDB 13.2 agus athchóipeáil Binlog dhéthreosach.
- Oracle (`oracle`, réamhshocaithe díobailt, léarscáil beatha, port réamhshocraithe `1521`): Sémasaic bunaithe ar [IvorySQL](https://github.com/IvorySQL/IvorySQL), comharsúid TNS agus sruth athruithe lógacha.

Tástálacha cúlaithe ceann-go-ceann a chumhdaíonn comhoiriúnacht le príomhshruthanna oibre aipeanna foinse oscailte agus uirlisí bainistíochta; féach [compat](https://atomgit.com/anydb/compat) do níos mó.

## Cóipeanna agus cúltacaí i bhfad ón áit

Trí shruthanna cóipeála dúchasacha gach prótacail a ionghabháil, is féidir le AnyDB sonraí a shioncronú mar chóipeanna gan aon athrú a dhéanamh ar an bpríomhbhunachar nó ar chód an aip atá ann cheana:

- Cóipeáil chosanta ar bharúint i ngeall ar dhífhostú: Earráint ar athruithe príomhaí úpstrim idir dhátheicheadais, agus a bhruiteáil go dtí stóráil eochraeint chomhchoiteann.
- Díluchtú do ghnó léite-amháin agus tuairiscí: láimhseáil ceisteanna gnó léite-amháin, easpórtáil staitisticí agus tarraingt cúltacaí, chun an ualach ar an bpríomhbhunachar foinse a laghdú.
- Cosc ar lúba dhá-threo agus aistriú céimnithe: úsáidtear aithintitheoirí foinse trasnaithe chun lúba cóipeála a chosc, agus tacaítear le comparáid dhá-scríobha agus cleachtaí aistrithe le linn an aistrithe.

## Il-tenantaigh agus Baineasacht

- Aithinitheacht eagraíochta agus bunachair sonra: Tacaíonn sé le haitheanta `u64` eagraíochta agus aitheanta `u64` bunachair sonra. Úsáidtear thart ar 1 KB mheiteashonra do eagraíochta fánacha, gan teortha nó réigiúin folmha a dhíriú.
- Sceidealú nasc agus dehidridiú stádais: bainimid úsáid as [hio](https://crates.io/crates/hio) chun nascadh gach croí agus ciorcad imeachtaí líonra gan ghlas a chur ar bun. Is féidir stádas nasc fánach a dhéhidridiú agus a chur ar fionraí chun líne na cuimhne a choinneáil i gcnéas réasúnta.
- Bainistiú leithscéalta ceithre leibhéal: tógtar an luach is lú neamh-nialasach ó leibhéil an eagraíochta, an bhunachair sonraí, an úsáideora agus an tseisiúin mar uasteorainn leithscéil, agus cuirtear srianta aonfhoirmeacha ar chuardaigh mhall agus ar thrasnithe fada.
- Tomhas úsáide agus roinnt costais: tomhaistear úsáid léite-scríobhtha, ríomhaireachta agus stórála go réadama de réir eagraíochta, bunachair sonraí agus úsáideora, rud a éascaíonn córas táillí il-eagraíochta a thógáil.

## Cóimhreasanna ollmhóra agus roinnt fhocal as Cétinéise

- Stóráil na gcéad mhíonna coimeád: Déanta na comhchodúla Hash, Set, ZSet, List, Stream agus Bitmap in Valkey (Redis) ina heochra fo-labhairte le hionstraidhe agus stáiltear iad sa stóráil eochraeint. Déanfar coimeád mhóra a dhíol trí shuíomh ionstraidh agus glanadh cúinne asinxronach. Driotar déascáil a dhéanamh ar chros-choimeád crosnú agus ar airdeálú idir chearnóga.
- Roinnt fhocal as Cétinéise agus cuardach iomlán: úsáideann cuardach iomlán SQL agus Valkey Search [mcut](https://crates.io/crates/mcut) chun roinnt fhocal as Cétinéise a dhéanamh, agus [lexf](https://crates.io/crates/lexf) chun foirm fhocal a chaighdeánú chun innéacs inbhéartach a thógáil.

## Bealach: MariaDB agus Oracle

Sa chéim seo, cuimsíonn an t-íoscur a sheolannar chuig úsáideoirí PostgreSQL, Valkey agus comhpháirteanna bunúsacha comhroinnte. Tá prótacail, canúintí, radhairc chórais, cóipeáil agus tacair chomhoiriúnachta MariaDB agus Oracle fós sa stór cód agus sna sáraitheacha tástála cúlaithe, ach ní chuirfear san eisiúint réamhshocraithe iad:

- Ní chuimsíonn gnéanna réamhshocraithe Cargo d'`app/srv` agus `app/embed` ach `pg`, `valkey`, `builtin_all` agus `pg_abi`; chun MariaDB nó Oracle a thógáil, caithfear gné `mariadb` nó `oracle` a chumasú go sainráite.
- Socraítear `mariadb.enabled` agus `oracle.enabled` go `false` go réamhshocraithe i gconfgiúirí comhréacsanna agus forbairt áitiúil; is féidir iad a athchumasú trí chonfgiúirí comhtháthaithe ar leith.
- Tá cairteanna tasc gaolmhara suite sa phas `issue/next/`, agus tá siad grúpáilte de réir tacar comhoiriúnachta, bainistíochta, cóipeála, aipeanna éiceachórais agus feidhmíochta. Faoi láthair, níor dháiltear cainéil forbairte comhleanúnacha dóibh sa phríomhshruth.
- Úsáideann `./test.sh` agus `./sh/clippy.sh` fós `--all-features`, mar sin tá na tástálacha atá ann cheana do na hinneall ar bhealaí fós ina sáraitheacha tástála cúlaithe, seachas ina gcuspóirí glactha reatha.

Chun iad a athchumasú, caithfear ar dtús na cásanna P0/P1 atá fágtha i gcúl do PostgreSQL, Valkey agus na comhpháirteanna bunúsacha comhroinnte a chríochnú, bealach glactha amháin ar a laghad a thabhairt a d'fhéadfaí a atáthú ó fheidhmchlár fíor, agus a dheimhniú nach n-úsáidfí na feithiclí comhroinnte ná na bealaí prótacail arís.

## Struchtúr Módúil

- `core/`: Cineálacha bunúsacha neamhspleách ar chomharsúid, codáil uimheireachta, sriotalú peoigéid, bunstruchtú uathoibríoch agus meaváil shloinne veactúil.
- `net/`: Prionsaibhíonna gréasta neamhspleách ar chomharsúid agus comhdhéanamh cluasairí.
- `kv/`: Eangach stórála comhchoiteann (`spi`), formáidí dlúisa, inneall LSM áitiúil, trasnocht MVCC, rothlú sileálacha, RPC agus comhbhrú asinxronach.
- `engine/`: Meiteashonraí comhadláir, AutoID, innéacsaí, stóráil trasnocht, DDL ar líne, eangail, cuimsiú uathoibríoch, comhadláir eagraíochta, tomhas úsáide agus gabháil athruithe.
- `sql/`: Dialectaí SQL, léiriú idirmheánach, optamaithe pleanaí, meastóir, léiritheoir agus troigh.
- `db/pg/`: Comharsúid PostgreSQL, parsáil, nascadh, rochtainn gréasta, inneall, radhairc córasa agus athchóipeáil lógach.
- `db/valkey/`: Comharsúid Valkey, stóráil, freastalaí, athchóipeáil, ceo, Lua, JSON agus cuimsiú.
- `db/mariadb/`, `db/oracle/`: Comharsúidí agus gnéithe MariaDB agus Oracle ar an léarscáil beatha.
- `plugin/`: Leathnú suíomhach inmharthanta agus oiriúnaitheoir comhoibrithe PG C ABI.
- `app/`: Riththaim amhaidh, freastalaí seirbhís, comhéagán riaracháin agus uirlis chomharda.
- `dev/`: Stádaí deartháin agus riththaim cabhrach chun an chosaint a dhéanamh.
- `tests/`: Cásanna tástála comhsheasmhainteachta croí agus tástálacha deireanacha.

## Tús tapa le húsáid chonair

Déan an [reicinisí stádán AnyDB amhaidh](https://github.com/anydb-run/docker) a ghreabháil, agus is féidir aon ghléas amháin a chur ar siúl mar ghníomhaireacht amháin nó mar chomhchoigrí thabairte do chomhpháirtíocht:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Seirbhís aon-nód ar a laghad (a chothú sa mhéid gurb é ./data/anydb an stóráil)
./up.js

# Nó cuir ar siúl aithint thabhairte do chomhpháirtíocht trí ghléas amháin, a bhfuil pgAdmin 4, phpMyAdmin agus DbGate ar an gcónsul saighnigh saighnigh aige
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
```

- `keyspace_prefix`: Réamh-eochair sraith eochracha a roinntear idir gach inneall.
- `node_id`: Uimhir nód uathúil go huimhriúil.
- `auto_create_keyspace`: An bhfuil an tsoth a chruthú go huathoibrigh má níl an tsoth ann.
- `worker_core_cnt`: líon na gcroí oibre. Cuirfidh an córas croí bonneagair eile ar fáil go huathoibríoch do CDC agus GC.
- `admin_listen`: seoladh éisteachta an aighnéad bainistíochta agus na mpointí sonraí monatóireachta.
- `default_org_timeout`: teimpléad tréimhse loingseoireachta réamhshocraithe d'eagraíochtaí nua, i mílseaganda (`0` = gan teorainn).
- `tls_mode`: mód sábháilteachta iompair; tacaítear le `disabled`, `allow` agus `require`; maidir leis an dá cheann dheireanacha, ní mór `tls_cert` agus `tls_key` a chumrú araon.
- `pg`, `mariadb`, `oracle`, `valkey`: roinní cumraíochta neamhspleácha do gach innill; rialaíonn `enabled` an fionraíocht éisteachta, agus cumraíonn `plain_listen` an seoladh éisteachta téacs sholáite.
- `valkey.inline_value_max_byte`: uasteorainn chun luach a stóráil go comhtháite; má sháraítear í, aistrítear chuig cosán bloic.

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
