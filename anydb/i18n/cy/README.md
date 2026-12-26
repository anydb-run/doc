<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/cy/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/cy/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/cy/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/cy/mobile.24.svg" width="100%" alt="Cliciwch i brofu datafaeth ddosbarwedig aml-protocol AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

Mae AnyDB yn gronfa ddata datgysylltiedig aml-brotocol a ysgrifennwyd yn gyfan gwbl yn Rust. Mae'n seiliedig ar allwedd [TiKV](https://github.com/tikv/tikv)

Mae'n integreiddio nifer o brotocolau ar ben sylfaen unedig o storio datgysylltiedig, aml-deiliad a mesur defnydd, heb ormod o gynnal clwstwr ar wahân ar gyfer pob peiriant. Mae'n cefnogi ehangu llorweddol llyfn, yn gallu ymestyn i raddfa degau o filiynau, ac yn gallu dal miliynau o gysylltiadau aros.

Ar wahân i weithredu fel prif gronfa ddata annibynnol, gellir mowntio AnyDB yn uniongyrchol fel copïa i brif gronfa ddata PostgreSQL (PG) neu Valkey (Redis) bresennol, ar gyfer cefnogaeth allanol, dadlwytho dadansoddiad darllen-unig a threigliad graddol. Mae galluoedd cyfatebol ar gyfer MariaDB ac Oracle yn dal ar y map ffordd.

## Cefnogaeth Protocolau

Mae PostgreSQL a Valkey wedi'u galluogi'n ddiofyn ar y gweinydd, a gellir eu crypynu yn ôl anghenion drwy flagiau nodweddion Cargo. Nid yw MariaDB ac Oracle yn rhan o'r set nodweddion ddiofyn, ac mae angen eu galluogi'n benodol. Mae pob protocol yn gwrando ar borth ar wahân ac yn ymwahanu ei ofod allwedd penodol drwy ragflaenelladadadwy, gan alluogi un clwstwr TiKV i gynnal sawl enghraifft AnyDB heb ymyrryd â'i gilydd.

| Protocol | Porth diofyn | Flag nodwedd | Statws diofyn | Cydnawsedd a hamred o gywilydd |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Wedi'i galluogi | Protocol PostgreSQL 19 a chywilydd rhesymegol deugyfeiriadol ar sail `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Wedi'i galluogi | Protocol Valkey 9.2 (RESP2 yn ddiofyn, uwchraddio i RESP3 drwy `HELLO 3`), Lua 5.1/fenni (RESP2 yn ddiofyn, galluogi RESP3 drwy `setresp(3)`) a chywilydd `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Wedi'i analluogi, ar y map ffordd | Protocol MariaDB 13.2 a chywilydd Binlog deugyfeiriadol |
| Oracle(IvorySQL) | `1521` | `oracle` | Wedi'i analluogi, ar y map ffordd | Ystyr ar sail [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocol TNS a ffrwd newid rhesymegol |

Ar gyfer profion ad-dro pen-dra-phen sy'n cwmpasu cydnawsedd â phrif lifweithiau cymwysiadau a phrosesau rheoli cod agored, gweler [compat](https://atomgit.com/anydb/compat).

## Copïau a chefnogaeth allanol

Drwy fwylio ffrwdiau cywilydd gwreiddiol pob protocol, gall AnyDB gyd-dynnu data fel copïa heb newid y brif gronfa ddata bresennol na'r cod cymhwysiad:

- Cefnogaeth allanol ar gyfer adferiad o drychineb: tanysgrifio i newidiadau prif gronfeydd uwchlinell ar draws canolfannau data a'u parhau'n ganolog yn yr un clwstwr TiKV.
- Dadleithro llwytho darllen-unig a thebylgau: prosesu holiadau busnes darllen-unig, allforio ystadegau a thynnu cefnogaethau, er mwyn lleihau'r llwyth ar y brif gronfa ddata ffynhonnell.
- Atal cylchoedd deugyfeiriadol a threigliad graddol: defnyddio dynodwyr tarddiad trafodion i atal cylchoedd cywilydd, a chefnogi cymhariaeth ysgrifennu deuaidd ac ymarferion torgyfnewid yn ystod y treigliad.

## Aml-Denant a Gorfodiant

- Ymwahanu sefydliadol a chronfa ddata: cefnogi dynodwyr sefydliadol `u64` a dynodwyr cronfa ddata `u64`. Nid yw sefydliadau aros yn defnyddio mwy na thua 1 KB o fetaddata, ac nid ydynt yn neilltuo thraciau penodol na Rhanbarthau gwag.
- Trefnu cysylltiadau a throchi statws: defnyddio [hio](https://crates.io/crates/hio) i gyflawni bondio pob craidd a chylch digwyddiadau rhwydwaith heb glo. Gellir trochi a rhwystro statws cysylltiadau aros er mwyn cadw'r sylfaen gof yn ystod rhesymol.
- Rheoli amseroedd terfyn pedwar lefel: cymryd y gwerth lleiaf nad yw'n sero ymhlith lefelau sefydliad, cronfa ddata, defnyddiwr a sesiwn fel terfyn amser terfyn, ac gosod cyfyngiadau unffurf ar holiadau araf a thrafodion hir.
- Mesur defnydd a rhannu costau: cyfrif defnydd darllen, ysgrifennu, cyfrifiadu a storio mewn amser real ar sail sefydliad, cronfa ddata a defnyddiwr, er mwyn adeiladu system ffeilio aml-sefydliadol.

## Cynhwysyddion ar raddfa fawr a haniad geiriau Tsieineaidd

- Storio cannoedd o filiynau o gynhwysyddion: mae cynhwysyddion Hash, Set, ZSet, List, Stream a Bitmap yn Valkey (Redis) yn cael eu rhannu'n isallweddi gyda fersiynau a'u storio yn TiKV. Pan fydd cynhwysyddion mawr yn cael eu dileu, defnyddir newid fersiynau ynghyd â glanhau cefndir asincronaidd, tra bod ysgogi'r cwestiwn blocio yn cael ei yrru gan ffrwd newid a hysbysiadau rhyng-graidd.
- Haniad geiriau Tsieineaidd a chwiliad testun cyfan: mae chwiliad testun cyfan SQL a Valkey Search ill dau yn defnyddio [mcut](https://crates.io/crates/mcut) i haniad geiriau Tsieineaidd, ac yn defnyddio [lexf](https://crates.io/crates/lexf) i normalio ffurfiau geiriau er mwyn adeiladu mynegai gwrthdro.

## Map ffordd: MariaDB ac Oracle

Mae'r ystod gyflwyniad i ddefnyddwyr ar y cam hwn yn cynnwys PostgreSQL, Valkey a'r cydrannau sylfaenol a rennir. Mae protocolau, tafodiaith, golygfa system, cywilydd a setiau cydnawsedd MariaDB ac Oracle yn dal yn y storfa cod ac yn y porth profion ad-dro, ond ni fyddant yn rhan o'r gylchiad ddiofyn:

- Nid yw flagiau nodweddion Cargo diofyn `app/srv` a `app/embed` yn cynnwys ond `pg`, `valkey`, `builtin_all` a `pg_abi`; mae angen galluogi flag `mariadb` neu `oracle` yn benodol i adeiladu MariaDB neu Oracle.
- Mae cyfluniadau cynhwysydd a datblygu lleol yn gosod `mariadb.enabled` a `oracle.enabled` yn `false` yn ddiofyn; gellir eu hailalluogi drwy gyfluniadau integreiddio penodol.
- Mae cardiau tasgau cysylltiedig yn y tebyll `issue/next/`, wedi'u grwpio yn ôl categorïau fel setiau cydnawsedd, rheoli, cywilydd, cymwysiadau ecoleg a pherfformiad. Nid yw'r llinell brif bresennol wedi neilltuo sianeli datblygu cyfochrog iddynt eto.
- Mae `./test.sh` a `./sh/clippy.sh` yn dal i ddefnyddio `--all-features`, felly mae'r profion presennol ar gyfer y ddau feiriant yn parhau'n borth profion ad-dro, yn hytrach na bod yn nod derbyn presennol.

Er mwyn eu hailalluogi, rhaid cwblhau'n gyntaf y tasgau P0/P1 sydd wedi cronni ar gyfer PostgreSQL, Valkey a'r cydrannau sylfaenol a rennir, darparu o leiaf un llwybr derbyn cymhwysiad gwirioneddol y gellir ei ail-greu, a chadarnhau na fyddant yn meddiannu'r gweithredydd a'r llwybrau protocol a rennir eto.

## Strwydded Modwlau

| Cyfeiriadur | Dylfynad |
| --- | --- |
| `core/` | Mathau annibynnol ar brotocol, codio a dadgodio fframiau, codio arithmetig, seilio tŵplau, strwythurau sylfaenol chwiliad testun cyfan a gwerthusiad mynegiadau fectorol |
| `net/` | Rhagweithiadau rhwydwaith a chynulliadau gwrando a rennir ar draws protocolau |
| `kv/` | Haen drosglwyddo gRPC TiKV, coproseswyr, rheoli llif, delwyr Keyspace a chydgysylltu trafodion |
| `engine/` | Metaddata cyfeiriadur, AutoID, mynegai, storio trafodion, DDL ar-lein, rhanbarthu, chwiliad testun cyfan, cyfeiriadur sefydliadol, mesur defnydd a dal newid |
Dialektau SQL, cynrychioliad canolradd, optimeiddio cynlluniau, gweithredwyr, peiriannau rhithwir a sbardunau
Protocol PostgreSQL, dadansoddi, rhwymo, mynediad rhwydwaith, peiriant, gweddau system ac atgynhyrchu rhesymegol
Protocol Valkey, storio, gweinydd, atgynhyrchu, ciwiau, Lua, JSON a chwilio
Protocolau a gweithrediadau MariaDB ac Oracle yn y map ffordd
Plwginiau estyniad mewnol ac addaswyr sy'n gydnaws â PG C ABI
Amser rhedeg mewnblanedig, ellyll gwasanaeth, rhyngwyneb rheoli ac offer llinell orchymyn
Dyblau prawf ac amser rhedeg cynorthwyol datblygu
Asesiad cydnawsedd craidd ac achosion prawf gwiriad pen-i-ben

## Dechrau'n gyflym gyda chynwysyddion

Cloniwch y [storfa gosod cynwysyddion AnyDB](https://github.com/anydb-run/docker) annibynnol i lansio clwstwr demo neu amgylchedd datblygu lleol gyda chonsol mewnblanedig mewn un clic:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clwstwr craidd lleiaf (data parhaus wedi'i fowntio i ./data/pd a ./data/tikv)
./up.js

# Neu lansio drwy amgylchedd datblygu lleol un clic, sy'n cynnwys consolau pgAdmin 4 a phpMyAdmin heb gyfrinair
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
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: Rhagddodiad gofod allweddi API v2 a rennir gan bob peiriant.
- `node_id`: Rhif nod cyfrifo unigryw yn fyd-eang.
- `auto_create_keyspace`: Os nad yw'r gofod allweddi yn bodoli, a ddylid ei greu'n awtomatig drwy PD.
- `worker_core_cnt`: Nifer y creiddiau gweithio. Bydd y system yn dyrannu craidd seilwaith ychwanegol yn awtomatig ar gyfer CDC a GC.
- `admin_listen`: Cyfeiriad gwrando'r rhyngwyneb rheoli a'r metrigau monitro.
- `default_org_timeout`: Templed amser-allan rhagosodedig ar gyfer sefydliadau newydd, mewn milieiliadau (`0` yn golygu dim cyfyngiad).
- `tls_mode`: Modd diogelwch trosglwyddo; cefnoga `disabled`, `allow` a `require`, ac mae'r ddau olaf angen cyflunio `tls_cert` a `tls_key` gyda'i gilydd.
- `pg`, `mariadb`, `oracle`, `valkey`: Adrannau cyfluniad annibynnol ar gyfer pob peiriant; mae `enabled` yn rheoli'r switsh gwrando, ac mae `plain_listen` yn cyflunio cyfeiriad gwrando testun plaen.
- `valkey.inline_value_max_byte`: Terfyn uchaf ar gyfer storio gwerthoedd yn inline; uwchlaw hynny, mae'n mynd i'r llwybr darnau.
- `tikv.pd_endpoint_li`: Rhestr o gyfeiriadau nodau PD wedi'u gwahanu gan gamau.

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
