# AnyDB

Mae AnyDB yn gronfa ddata gwasgaredig, lluosog-protocol a ysgrifennwyd yn gyfan yn Rust. Wedi'i hadeiladu ar y storfa allwedd-gwerth [TiKV](https://github.com/tikv/tikv) a threfnu di-lloc pob craidd, ar hyn o bryd mae'n darparu PostgreSQL (PG) a Valkey (Redis) fel y prif linell, tra'n cadarnhau'n barhaus y seilwaith ar y cyd, y catalog, y trawsnewid, y mynege a'r clirio sbwriel. Mae MariaDB (MySQL) ac Oracle (IvorySQL) yn cadw'u gweithrediadau a'u profion ond maent wedi'u hanalluogi'n ddiofyn a'u symud i'r map ffordd.

Mae'n uno lluosog o brotocolau ar un seilwaith storio gwasgaredig, lluosog-tenantiaeth a mesur, gan ddileu'r angen i gynnal clwstwr ar wahân ar gyfer peiriannau gwahanol. Mae hefyd yn cefnogi graddiant llorweddol llyfn hyd at raddfa degau o filiynau ac yn gallu cynnal miliynau o gysylltiadau aros.

Yn ogystal â rhedeg fel prif gronfa ddata annibynnol, gellir ychwanegu AnyDB yn uniongyrchol fel copi o brif gronfa ddata PostgreSQL (PG) neu Valkey (Redis) bresennol ar gyfer archif all-lein, llwytho allan dadansoddiad darllen-unig, a migrasiwn cynyddol. Mae'r un galluoedd ar gyfer MariaDB ac Oracle yn parhau ar y map ffordd.

## Cefnogaeth Protocols

Mae PostgreSQL a Valkey wedi'u galluogi ar y gweinydd yn ddiofyn a gellir eu tynnu'n ddewisol gan ddefnyddio faner nodweddion Cargo. Nid yw MariaDB ac Oracle yn rhan o'r set nodweddion ddiofyn ac maent angen dewis ymlaen llaw. Mae pob protocol yn gwrando ar borth ar wahân ac yn ynysu ei Keyspace ei hun gan ddefnyddio rhagflas g configurable, gan ganiatáu i glwstwr TiKV unigol gynnal sawl enghraifft AnyDB heb ymyrryd â'i gilydd.

| Protocol | Porth Diofyn | Faner Nodwedd | Statws Diofyn | Cyd-fynd a Chwmpas Atgyfnerthu |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Yn Ganiatáedig | Protocol PostgreSQL 19 ac atgyfnerthu rhesymegol deubath trwy `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Yn Ganiatáedig | Protocol Valkey 9.2 (RESP2 yn ddiofyn, gyda uwchraddio RESP3 trwy `HELLO 3`), Lua 5.1/Swyddogaeth (RESP2 yn ddiofyn, gyda RESP3 wedi'i alluogi trwy `setresp(3)`), ac atgyfnerthu `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Wedi'i Analluogi, Map Ffordd | Protocol MariaDB 11.8 ac atgyfnerthu Binlog deubath |
| Oracle(IvorySQL) | `1521` | `oracle` | Wedi'i Analluogi, Map Ffordd | Ystyr yn seiliedig ar [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocol TNS, a ffrydiau newid rhesymegol |

Mae arbrofion ôl-ddychwelyd pen i ben sy'n cwmpasu cyd-fynd â phrif weithdrefnau â cheisiadau cod agored a phethau rheoli ar gael yn [compat](https://atomgit.com/anydb/compat).

## Copïau ac Archif All-lein

Drwy dderbyn llif atgynhyrchu brodorol pob protocol, gall AnyDB gysoni data fel replig heb newid cronfeydd data prifol presennol na chod cymhwysiad:

- Adferiad trychineg y tu allan i'r safle: tanysgrifwch i newidiadau o brifol uwchlaw ar draws canolfannau data a'u cadw'n ganolog yn yr un clwstwr TiKV.
- Trosglwyddo darllen-unig a rhostriniaeth: trin ymholiadau busnes darllen-unig, allforiadau ystadegol a thynnu wrth gefn i leihau'r llwyth ar y prifol tarddiadol.
- Atal cylchoedd deugyfeiriadol a throsglwyddiad cam wrth gam: defnyddiwch ddynodwyr tarddiad trawsactiynau i atal cylchoedd atgynhyrchu, gyda chefnogaeth i gymhariaethau ysgrifennu deuol a ymarferion trosglwyddiad wrth drosglwyddo.

## Aml-berthynas a Llywodraethu

- Ynysu sefydliadau a chronfeydd data: mae'n cefnogi dynodwyr sefydliadol `u64` a dynodwyr cronfa ddata `u64`. Nid yw sefydliad diweithgar yn defnyddio
- Amserlennu cysylltiadau a thraiddi: mae'n gweithredu pinio pob craidd a chylchoedd digwyddiadau rhwydwaith heb gloi gan ddefnyddio [hio](https://crates.io/crates/hio). Gellir trhaiddio a pharcio cyflyrau cysylltiadau aros i gadw'r llawr cof o dan reolaeth.
- Llywodraethu amseroedd terfyn pedwar lefel: defnyddir y gwerth ansero lleiaf ar draws lefelau'r sefydliad, y gronfa ddata, y defnyddiwr a'r sesiwn fel y terfyn amser, gan ddarparu cyfyngiadau unffurf ar ymholiadau araf a thrafodion hirbarhaus.
- Metryddu defnydd a neilltuo costau: mae'n darparu ystadegau amser real ar ddarllen a ysgrifennu, cyfrifiad a defnydd storio yn ôl sefydliad, gronfa ddata a defnyddiwr, gan ei gwneud yn hawdd adeiladu system bilio aml-sefydliad.

## Conteynery ar raddfa fawr a rhannu geiriau Tsieineaidd

- Sgriw storio ar gyfer cannoedd o filiynau o gonteynery: rhennir conteynery Hash, Set, ZSet, List, Stream a Bitmap yn Valkey (Redis) yn isallweddiadau fersiynol a'u storio yn TiKV. Caiff conteynery mawr eu dileu trwy newid fersiynau ar y cyd â glanhau cefndir anghydol, tra bod ysgogiadau ar gyfer ceisiadau rhwystredig yn cael eu gyrru gan ffrydiau newid a hysbysiadau rhyng-graidd.
- Rhannu geiriau Tsieineaidd a chwiliad testun llawn: mae chwiliad testun llawn SQL a Valkey Search ill dau yn defnyddio [mcut](https://crates.io/crates/mcut) ar gyfer rhannu geiriau Tsieineaidd a [lexf](https://crates.io/crates/lexf) ar gyfer normalio ffurfiau geiriau i adeiladu mynegai gwrthdro.

## Map ffordd: MariaDB ac Oracle

Mae y cwmpas cyflwyno y gellir ei weld i ddefnyddwyr ar gyfer y cyfnod hwn yn PostgreSQL, Valkey, a'r sylfaen a rennir. Mae setiau protocol, dialekt, golwg system, atgenhedlu a chydnawsedd MariaDB ac Oracle yn aros yn y rhifell gadw a'r porth cwymp, ond nid ydynt yn rhan o'r dosbarthiad rhagosol:

- Mae nodweddion Cargo rhagosol `app/srv` a `app/embed` yn cynnwys dim ond `pg`, `valkey`, `builtin_all`, a `pg_abi`; mae angen nodwedd `mariadb` neu `oracle` benodol i adeiladu MariaDB neu Oracle.
- Mae cyfluniadau datblygu cynhwysydd a lleol yn gosod `mariadb.enabled` a `oracle.enabled` i `false` yn rhagosol; gall cyfluniadau integreiddio benodol eu hail-actifadu.
- Mae cardiau tasg y ddau yn gorwedd o dan `issue/next/`, wedi'u grwpio yn ôl set gydnawsedd, gweinyddu, atgenhedlu, cymwysiadau ecosystem, a pherfformiad. Nid yw'r linell brif bresennol yn dosbarthu llwybrau cyfochrog ar eu cyfer.
- Mae `./test.sh` a `./sh/clippy.sh` yn parhau i ddefnyddio `--all-features`, felly mae profion presennol y ddau beiriant yn parhau'n borth cwymp yn hytrach na tharged derbyn cyfredol.

Mae eu hail-actifadu yn gofyn am ddiweddaru'r ôl-stoc P0/P1 o PostgreSQL, Valkey, a'r sylfaen a rennir, darparu o leiaf un llwybr derbyn cymhwysiad go iawn y gellir ei ail-gynhyrchu, a chadarnhau nad ydynt yn meddiannu llwybrau gweithredydd neu protocol a rennir eto.

## Strwythur Modwl

| Cyfeiriadur | Cyfrifoldebau |
| --- | --- |
| `core/` | Mathau annibynnol ar brotocol, codio arithmetig, seilio-trefnu twbli, ac asesiad mynegiadau fectorol |
| `codec/` | Offer codio binaraidd a chynhyrchu cod |
| `kv/` | Haen cludo TiKV gRPC, rheoli llif, delwyr Keyspace, a chydgysylltu trafodion |
| `engine/` | Metaddata catalog, AutoID, myneidiau, storio trafodol, DDL ar-lein, rhanbarthu, a chwiliad testun llawn |
| `pg/` | Protocol gwydr PostgreSQL, mewnlif rhwydwaith, SPI, atgenhedlu rhesymegol, a gweinydd |
| `sql/` | Dadansoddi SQL, optimeiddiwr, cynhyrchu cynlluniau gweithredu, golwg system, ieithoedd gweithredol, a thrigyriaid |
| `plugin/` | Plwgin estyniad mewnol ac addaswyr cydnawsedd PG C ABI |
| `app/` | Rhaglen weithredu fewnblannol, gwasanaeth daemon, a offer llinell orchymyn |
| `tests/` | Asesiadau cydnawsedd craidd a achosion prawf dilysu pen i ben |

## Dechrau'n Gyflym â Chynhwysyddion

Cloniwch y [rhifell gadw cyflwyno cynhwysydd AnyDB](https://github.com/anydb-run/docker) annibynnol i gychwyn clwstwr arddangos neu amgylchedd datblygu lleol â chonsol mewnol mewn un clic:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clwstwr craidd lleiaf (cadwraeth data wedi'i ffontio yn ./data/pd ac ./data/tikv)
./up.js

# Neu lanswch yr amgylchedd datblygu lleol un-clic gyda chonsol pgAdmin 4 heb gyfrinair a chonsol phpMyAdmin
./dev.js
```

Ar gyfer rhwydweithiau yn Tsieina Mawr, gallwch ddefnyddio URL AtomGit `https://atomgit.com/anydb/docker.git` yn lle hynny; gweler [docker](https://atomgit.com/anydb/docker) am fwy o wybodaeth ar opsiynau a pharamedrau cyfluniadu.

## Adeiladu a Rhedeg

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Mae ffeiliau cyfluniadu yn defnyddio fformat [NestedText](https://nestedtext.org/) ac maent yn cael eu dadansoddi gan [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace`: Enw Keyspace API v2.
- `auto_create_keyspace`: a yw'n creu'r Keyspace yn awtomatig drwy PD os nad yw'n bodoli.
- `worker_core_cnt`: nifer y craiddau gweithwyr. Mae craidd seilwaith ychwanegol yn cael ei dyfarnu yn awtomatig ar gyfer CDC a GC.
- `plain_listen`: cyfeiriad gwrando ar gyfer gwasanaethau testun plaen.
- `admin_listen`: cyfeiriad gwrando ar gyfer rhyngwyneb gweinyddu a metrigau monitro.
- `default_org_timeout`: templed amser-allan rhagosodedig ar gyfer sefydliadau newydd, mewn milieiliadau (`0` yn golygu dim terfyn).
- `tls_mode`: modd diogelwch cludo; mae'n cefnogi `disabled`, `allow`, a `require`.
- `tikv.pd_endpoint_li`: rhestr o gyfeiriadau nodau PD wedi'u gwahanu â choma.

Gweler [bench](https://atomgit.com/anydb/bench) ar gyfer profion straen perfformiad a chanlyniadau cymharol.
