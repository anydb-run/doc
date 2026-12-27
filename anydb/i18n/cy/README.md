<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/cy/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/cy/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/cy/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/cy/mobile.24.svg" width="100%" alt="Cliciwch i brofi AnyDB, y datastore dasgannedig lluos-protocol" />
    </picture>
  </a>
</p>

# AnyDB

Mae AnyDB yn ddatastore lluos-protocol a grannwyd yn gyflawn mewn Rust, wedi'i adeiladu ar ryngwyedd storfa allwedd-gwerth unedig, amser rhedeg heb loce wedi'i rannu gan un craidd, a pheiriant storio lleol dwysedd uchel.

Yn cymhwyso nifer o brotocolau ar sail sefydlog peiriant storio unedig, lluos-ddeud a mesur defnydd, heb orwedd o gadw atun enghreifftiau annibynnol ar gyfer peiriannau gwahanol. Mae'n cefnoga ehangu llyfn a phusill o gysylltiadau gwrthdro mewn cyflwr gwadu.

Ar wahân i weithredu fel prif gronfa ddata annibynnol, gellir mowntio AnyDB yn uniongyrchol fel copïa i brif gronfa ddata PostgreSQL (PG) neu Valkey (Redis) bresennol, ar gyfer cefnogaeth allanol, dadlwytho dadansoddiad darllen-unig a threigliad graddol. Mae galluoedd cyfatebol ar gyfer MariaDB ac Oracle yn dal ar y map ffordd.

## Cefnogaeth Protocolau

Mae PostgreSQL a Valkey wedi'u galluogi ar y gweinydd yn rhagosod, a gellir eu trimio yn ôl anghenion drwy nodweddion Cargo. Nid yw MariaDB na Oracle yn perthyn i'r set nodweddion rhagosodol, ac rhaid eu galluogi'n glir. Mae pob protocol yn gwrando ar borthladd annibynnol, ac yn ynysu ei diriogaeth ddata arbenig trwy gyn-gefn goroes allwedd, gan ganiatáu i un enghraifft gadw nifer o ardaloedd gwaith heb iddynt gwrthdaro.

- PostgreSQL (`pg`, galluogediad rhagosodol, porthladd rhagosodol `5432`): Protocol PostgreSQL 19 a chopyadu lluosg ddwy-ffyrdd seiliedig ar `pgoutput`.
- Valkey (`valkey`, galluogediad rhagosodol, porthladd rhagosodol `6379`): Protocol Valkey 9.2 (RESP2 yn rhagosodol, uwchraddio i RESP3 trwy `HELLO 3`), Lua 5.1/gweithfynau (RESP2 yn rhagosodol, galluogyn RESP3 trwy `setresp(3)`), a chopyadu `PSYNC2`/AOF.
- MariaDB (`mariadb`, anghalluogediad rhagosodol, map llwybr, porthladd rhagosodol `3306`): Protocol MariaDB 13.2 a chopyadu Binlog ddwy-ffyrdd.
- Oracle (`oracle`, anghalluogediad rhagosodol, map llwybr, porthladd rhagosodol `1521`): Semegoleg seiliedig ar [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocol TNS a llusg newidiadau lluosg.

Ar gyfer profion ad-dro pen-dra-phen sy'n cwmpasu cydnawsedd â phrif lifweithiau cymwysiadau a phrosesau rheoli cod agored, gweler [compat](https://atomgit.com/anydb/compat).

## Copïau a chefnogaeth allanol

Drwy fwylio ffrwdiau cywilydd gwreiddiol pob protocol, gall AnyDB gyd-dynnu data fel copïa heb newid y brif gronfa ddata bresennol na'r cod cymhwysiad:

- Cadw'n wrthdro gwrthdro pell: Dan nod newidiadau prif-fwrdd rhagor rhwng canolfannau data, a'u parhauso i storfa allwedd-gwerth unedig.
- Dadleithro llwytho darllen-unig a thebylgau: prosesu holiadau busnes darllen-unig, allforio ystadegau a thynnu cefnogaethau, er mwyn lleihau'r llwyth ar y brif gronfa ddata ffynhonnell.
- Atal cylchoedd deugyfeiriadol a threigliad graddol: defnyddio dynodwyr tarddiad trafodion i atal cylchoedd cywilydd, a chefnogi cymhariaeth ysgrifennu deuaidd ac ymarferion torgyfnewid yn ystod y treigliad.

## Aml-Denant a Gorfodiant

- Ynysu sefydlog a ddatastore: Cefnoga dynodyrydd sefydlog `u64` a dynodyrydd datastore `u64`. Mae sefydlog gwrthdro dim ond yn defnyddio tua 1 KB o ddata, ac nid yw'n dynodi craidd na rhagor o wagle arbennig.
- Trefnu cysylltiadau a throchi statws: defnyddio [hio](https://crates.io/crates/hio) i gyflawni bondio pob craidd a chylch digwyddiadau rhwydwaith heb glo. Gellir trochi a rhwystro statws cysylltiadau aros er mwyn cadw'r sylfaen gof yn ystod rhesymol.
- Rheoli amseroedd terfyn pedwar lefel: cymryd y gwerth lleiaf nad yw'n sero ymhlith lefelau sefydliad, cronfa ddata, defnyddiwr a sesiwn fel terfyn amser terfyn, ac gosod cyfyngiadau unffurf ar holiadau araf a thrafodion hir.
- Mesur defnydd a rhannu costau: cyfrif defnydd darllen, ysgrifennu, cyfrifiadu a storio mewn amser real ar sail sefydliad, cronfa ddata a defnyddiwr, er mwyn adeiladu system ffeilio aml-sefydliadol.

## Cynhwysyddion ar raddfa fawr a haniad geiriau Tsieineaidd

- Storfa gwasgedig gwydn: Bydd gweithfynau Hash, Set, ZSet, List, Stream a Bitmap mewn Valkey (Redis) yn cael eu rhannu i is-allweddion gyda prawf a'u cadw mewn storfa allwedd-gwerth. Bydd gweithfynau mawr yn cael eu dileu trwy dori prawf gyda throi gwaith ar y tu mewn yn ôl gweithredol, tra bydd gadael taw ar gweithredol wedi'i lwyth gan lusg newidiadau a rhybuddio rhwng craidd.
- Haniad geiriau Tsieineaidd a chwiliad testun cyfan: mae chwiliad testun cyfan SQL a Valkey Search ill dau yn defnyddio [mcut](https://crates.io/crates/mcut) i haniad geiriau Tsieineaidd, ac yn defnyddio [lexf](https://crates.io/crates/lexf) i normalio ffurfiau geiriau er mwyn adeiladu mynegai gwrthdro.

## Map ffordd: MariaDB ac Oracle

Mae'r ystod gyflwyniad i ddefnyddwyr ar y cam hwn yn cynnwys PostgreSQL, Valkey a'r cydrannau sylfaenol a rennir. Mae protocolau, tafodiaith, golygfa system, cywilydd a setiau cydnawsedd MariaDB ac Oracle yn dal yn y storfa cod ac yn y porth profion ad-dro, ond ni fyddant yn rhan o'r gylchiad ddiofyn:

- Nid yw flagiau nodweddion Cargo diofyn `app/srv` a `app/embed` yn cynnwys ond `pg`, `valkey`, `builtin_all` a `pg_abi`; mae angen galluogi flag `mariadb` neu `oracle` yn benodol i adeiladu MariaDB neu Oracle.
- Mae cyfluniadau cynhwysydd a datblygu lleol yn gosod `mariadb.enabled` a `oracle.enabled` yn `false` yn ddiofyn; gellir eu hailalluogi drwy gyfluniadau integreiddio penodol.
- Mae cardiau tasgau cysylltiedig yn y tebyll `issue/next/`, wedi'u grwpio yn ôl categorïau fel setiau cydnawsedd, rheoli, cywilydd, cymwysiadau ecoleg a pherfformiad. Nid yw'r llinell brif bresennol wedi neilltuo sianeli datblygu cyfochrog iddynt eto.
- Mae `./test.sh` a `./sh/clippy.sh` yn dal i ddefnyddio `--all-features`, felly mae'r profion presennol ar gyfer y ddau feiriant yn parhau'n borth profion ad-dro, yn hytrach na bod yn nod derbyn presennol.

Er mwyn eu hailalluogi, rhaid cwblhau'n gyntaf y tasgau P0/P1 sydd wedi cronni ar gyfer PostgreSQL, Valkey a'r cydrannau sylfaenol a rennir, darparu o leiaf un llwybr derbyn cymhwysiad gwirioneddol y gellir ei ail-greu, a chadarnhau na fyddant yn meddiannu'r gweithredydd a'r llwybrau protocol a rennir eto.

## Strwydded Modwlau

- `core/`: Mathemateg annibynnol o brotocol, codiad rhifedd, cyflwyniad taw, a gweithredol arddangosynnydd lluosg.
- `net/`: Mynegion rhwydweithiol rhannu rhwng protocolau a chyfansoddiwr gwrando.
- `kv/`: Ryngwyedd storio unedig (`spi`), fformat dwys, peiriant LSM lleol, gwaithdarn MVCC, llwythfalu ffraint, RPC a gwasgiad gwaith ar y tu mewn.
- `engine/`: Meta-data rhestr, AutoID, arddangosynnydd, storfa gwaithdarn, DDL ar-lein, rhanfalu, chwilio llawn destun, rhestr sefydlog, mesur defnydd a chuddio newidiadau.
- `sql/`: Dyaeth SQL, cyflwyniad cyfri, optimeiddio cynllun, gweithredydd, peiriant gweithredol a gwrthdroad.
- `db/pg/`: Protocol PostgreSQL, dadansoddiad, rhwymo, mynediad rhwydwaith, peiriant, golygfa system a chopyadu lluosg.
- `db/valkey/`: Protocol Valkey, storfa, gweinydd, copyadu, colomen, Lua, JSON a chwilio.
- `db/mariadb/`, `db/oracle/`: Protocolau a gwaithdarn MariaDB ac Oracle ar y map llwybr.
- `plugin/`: Atgyfnerthion mewnosodedig a rhaddwr cydnawsedd PG C ABI.
- `app/`: Amser rhedeg mewnosodedig, gwrthdroad gwasanaeth, ryngwyedd rheol a offer llinell gorchymyn.
- `dev/`: Dilynyddion prawf a amser rhedeg cynorthwy gweithredol.
- `tests/`: Ategion prawf ar gyfer gwerthuso cydnawsedd craidd a dilysrwydd deilbri.

## Dechrau'n gyflym gyda chynwysyddion

Clonio'r [stôr ddatblygu canol AnyDB](https://github.com/anydb-run/docker) ar wahân, a chychwyn amgylchedd datblygu lleol un-nod neu gydag ardal rheoli fewnosodedig gyda chlic un:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Gwasanaeth un-nod mwyaf (data wedi'i gadw'n barhaus yn ./data/anydb)
./up.js

# Neu trwy gychwyn amgylchedd datblygu lleol un-clic, sy'n cynnwys pgAdmin 4, phpMyAdmin a DbGate hebddig
./dev.js
```

Ar gyfer rhwydweithiau tir mawr Tsieina, gellir defnyddio'r cyfeiriad AtomGit `https://atomgit.com/anydb/docker.git` yn lle; am fwy o wybodaeth am opsiynau a pharamedrau cyfluniad, gweler [docker](https://atomgit.com/anydb/docker).

## Adeiladu a Gweithrediad

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Rhedeg profion

Ym gwraidd y storfa rhedwch `./test.sh`, galluogi pob nodwedd, gweithredu profion arferol a chrynhoi'r methiannau. Wrth ddatblygu defnyddiwch `-p` i ddewis pecynnau a `--test` i ddewis grwpiau profion, er mwyn osgoi compilio profion anghysylltiedig. Gellir ychwanegu darn o enw achos prawf ar y diwedd.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Mae achosion caniatâd, gorchymyn, rhwydwaith, piblinell a storio Valkey o dan `access`, `command`, `network`, `pipeline` a `storage` yn eu tro. Rhowch achosion newydd yn y cyfeiriadur cyfatebol a chofrestrwch y modiwl yn `main.rs`. Mae profion sydd angen dosbarthwr byd-eang annibynnol yn cael eu compilio ar wahân.

Mae gan y rhyngwyneb rheoli weithfan annibynnol; rhedwch `./app/admin/test.sh` i wirio caniatâd lleol a darllen/ysgrifennu defnydd. Ychwanegwch `--all` i wirio hefyd agor cronfa ddata go iawn, grwpiau cyfrifo a llif mesur, rhaid adeiladu `anydbd` yn gyntaf.

### Cyfluniad

Mae'r ffeil cyfluniad yn defnyddio fformat [NestedText](https://nestedtext.org/), ac mae [serde_nt](https://crates.io/crates/serde_nt) yn ei dadansoddi:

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

- `keyspace_prefix`: Cyn-gefn goroes allwedd a rannir gan bob peiriant.
- `node_id`: Rhif nod unigol byd-eang.
- `auto_create_keyspace`: A yw'n creu'n awtomatig os nad yw'r goroes allwedd yn bodi.
- `worker_core_cnt`: Nifer y creiddiau gweithio. Bydd y system yn dyrannu craidd seilwaith ychwanegol yn awtomatig ar gyfer CDC a GC.
- `admin_listen`: Cyfeiriad gwrando'r rhyngwyneb rheoli a'r metrigau monitro.
- `default_org_timeout`: Templed amser-allan rhagosodedig ar gyfer sefydliadau newydd, mewn milieiliadau (`0` yn golygu dim cyfyngiad).
- `tls_mode`: Modd diogelwch trosglwyddo; cefnoga `disabled`, `allow` a `require`, ac mae'r ddau olaf angen cyflunio `tls_cert` a `tls_key` gyda'i gilydd.
- `pg`, `mariadb`, `oracle`, `valkey`: Adrannau cyfluniad annibynnol ar gyfer pob peiriant; mae `enabled` yn rheoli'r switsh gwrando, ac mae `plain_listen` yn cyflunio cyfeiriad gwrando testun plaen.
- `valkey.inline_value_max_byte`: Terfyn uchaf ar gyfer storio gwerthoedd yn inline; uwchlaw hynny, mae'n mynd i'r llwybr darnau.

## Rhyddhau rhag-adeiladu a chreadu ar draws platfformau

Pan fo label `pg-v*` yn cael ei bostio, bydd y llif gwaith yn adeiladu paciau rhyddhau ar gyfer chwe tharged ar draws Linux, macOS a Windows (MSVC) mewn cynhwysydd Linux ar yr un pryd (`anydb.pg-<os>-<arch>.tar.zst` a `SHA256SUMS.txt`), ac yn eu rhyddhau i GitHub Releases.

Proses lleol o adeiladu ymarferol, gwirio a rhyddhad â un clic:

```bash
# Crossoverchwynnu Docker yn lleol ac yn gwirio pob targed (gan ddefnyddio ffynhonnell delw ci/env/local.env yn ddiofyn)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Rhag-olygu neu weithredu rhyddhad â un clic (diweddaru VERSION, cyflwyno, labelu a phostio i GitHub drwy SSH)
./dist.js --dry-run
./dist.js
```

Gweler am fanylion newidion amgylcheddol haenog (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), diweddariadau delw rheolaidd a dogfenniad sgriptiau llif gwaith: [Rhyddhau ar draws platfformau a chynnal a chadw parhaus](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Am brofion pwysau perfformiad a chanlyniadau cymharu, gweler [bench](https://atomgit.com/anydb/bench).
