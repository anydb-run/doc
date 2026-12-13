# AnyDB

Mae AnyDB yn ddatafa gwasgaredig lluos-protocol a godir mewn Rust pur, wedi'i adeiladu ar storio allwedd-gwerth [TiKV](https://github.com/tikv/tikv) a chadwraeth gaelu heb gloi fesul craidd, gyda chydnawsiaeth gwrthrychol â phrotocolau PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) a Valkey(Redis).

Mae'n cyfuno lluosog protocolau ar yr un sylfaen storio gwasgaredig, aml-denant a mesur, gan osgod cynnal clymau ar wahân ar gyfer pob einyn gwahanol; mae'n cefnogi hefyd estyniad crynedd llyfn o dan lefel deg mil a gosod cysylltiadau gwag ar lefel miliwn.

Yn ogystal â gweithredu fel prif datafa annibynnol, gellir hefyd gosod AnyDB yn uniongyrchol fel gwan o brif datafau PostgreSQL(PG), MariaDB(MySQL), Oracle, Valkey(Redis) presennol, ar gyfer cwrw pell, lledaenu darllen a dadansoddi, a throsglwyddiad graddwol.

## Cefnogaeth Protocolau

Mae'r gweinydd yn galluogoli pob protocol yn rhagosodedig, ac mae'n gelliblei iddi gael ei thorri trwy switshwysynnodweddau Cargo yn ôl angen; mae pob protocol yn gwrando ar borthau annibynnol ac yn gysylltiadu ei deunydd ei hun gyda thirnod gollyngwyd, felly gall un clymddyn TiKV gartrefi sawl finiad AnyDB heb rymgrymyddion rhwng eu gilydd.

| Protocol | Porth Rhagosodedig | Switshwysynnodwedd | Amrediad Cydnawsiaeth a Chopïo |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Protocol PostgreSQL 19 a chadwlusgofio `pgoutput` ddeu-lwybr |
| MariaDB(MySQL) | `3306` | `mariadb` | Protocol MariaDB 11.8 a Chadwlusgofio Binlog ddeu-lwybr |
| Oracle(IvorySQL) | `1521` | `oracle` | Semegoledd [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocol TNS a llusg newidiadau rhesegol |
| Valkey(Redis) | `6379` | `valkey` | Protocol Valkey 9.2 (RESP2 yn rhagosodedig, gyda chefnogaeth `HELLO 3` i ddatblygu i RESP3), Lua 5.1/Function (RESP2 yn rhagosodedig, gyda chefnogaeth `setresp(3)` i alluogoli RESP3) a Chadwlusgofio `PSYNC2`/AOF |

Mae prawfwrwedd ar draws y ddwy drefn o gydlyniad gweithredigaeth prifol, casgliadau agored a thollau gweinyddu yn y broses [compat](https://atomgit.com/anydb/compat).

## Gwan a Chwrw Pell

Drwy gyfrwng ateb at y llusg copïo gwrthrychol ar gyfer pob protocol, gall AnyDB weithredu fel gwan a chyfaddawdu data heb newid y prif datafa busnes na chod y gweithredigaeth bresennol:

- Cwrw pell atebol: Talwrith newidiadau prif datafa uchafbwyth trwy ystafelloedd gwahanol, gan gartrefu mewn un clymddyn TiKV.
- Lledaenu darllen a chadwlusgofio: Cynnal cais busnes dim ond darllen, allforio ystadegau a thynnu cwrw, gan orrhwyro'r prif datafa ffynhonnell.
- Atal cydlyniad ac amnewidiad graddwol: Gan ddefnyddio nodedigau tarddiad y gwaithwedi i atal copïo cydlyniad, cefnogi cymharu dwbl-ysgrifennu yn ystod trosglwyddiad a gwyneidiau amnewid.

## Aml-Denant a Gorfodiant

- Gysylltiad tenant a datafa: Cefnogaeth o nodweddion tenant ar lefel `u64` a nodweddion datafa ar lefel `u64`; nid yw tenant gwag ond yn defnyddio tua 1 KB o ddeunydd meta, heb ddosbarthu thred annibynnol na Rhagor gwag.
- Gyfaddawdu cysylltiadau a di-dŵr: Ar sail [hio](https://crates.io/crates/hio), mae'n cyflawni cydlyniad craidd a chylchrediad heb gloi o ddigwyddiadau rhwydweithiau, gall cyflwr cysylltiadau gwag gael ei dynnu ac ei osod i reoli llawr cof.
- Gorfodiant amser-oroesi pedwar-llwybr: Cymerir y gwerth leiaf nad yw'n sero o'r pedwar haen o tenant, datafa, defnyddiwr a sesiwn fel terfyn amser-oroesi, gan gysylltiadu cais araf a gwaithwedi hir o'r un fath.
- Cymhwyso defnydd: Cyfrif gwirweddol darllen-ysgrifennu, cyfrifiad a defnydd storio yn ôl tenant, datafa a defnyddiwr, gan gwneud yn hawdd adeiladu system billio aml-denant.

## Cynulliadau Mawr a Gofnodiad Tsieineaidd

- Storio cynulliadau ar lefel iau: Mae Hash, Set, ZSet, List, Stream, Bitmap o dan Valkey(Redis) yn cael eu rhannu yn allweddau perthnasol wedi'u versio ac yn cael eu storio mewn TiKV; mae dileu cynulliadau mawr yn cael ei gael drwy newid fersiynau gyda chlirio anghydgysylltiadol yn y cefndir, a chadwlusgofio blocio yn cael eu gadael drwy ddigwyddiadau newid a hysbysiadau rhwng crioedd.
- Gofnodiad Tsieineaidd a chwilio llawn: Mae chwilio llawn SQL a chwilio Valkey yn rhannu [mcut](https://crates.io/crates/mcut) ar gyfer gofnodi Tsieineaidd a [lexf](https://crates.io/crates/lexf) ar gyfer adferiad geiriol i adeiladu mynegai gwrthdro.

## Strwydded Modwlau

| Cyfeiriadur | Dylfynad |
| --- | --- |
| `core/` | Mathau heb brotocol, codiad rhifeddol, cyfaddynnu meteg a gwerthuso mynegiadau fectoraidd |
| `codec/` | Codiad deuddyn a thollau creu cod |
| `kv/` | Haen tryferi gRPC TiKV, rheoli llusg, llawes deunydd a chydlyniad gwaithwedi |
| `engine/` | Meta data cyfeiriadur, AutoID, mynegi, storio gwaithwedi, DDL ar-lein, rhaniad a chwilio llawn |
| `pg/` | Protocol llinell PostgreSQL, mynediad rhwydweithiau, SPI, copïo rhesegol a gweinydd |
| `sql/` | Deall SQL, optimeiddiwr, creu cynllun gweithrediad, golygion system, iaith brosesol a chlychau |
| `plugin/` | Plwgin ehangu mewnol a chydnawsedd PG C ABI |
| `app/` | Rheolaith mewnblanedig, proses gwarchod gweinydd a thollau llinell gorchymyn |
| `tests/` | Asesu cydlyniad craidd a achosion dilysiad ar draws y ddwy drefn |

## Cychwyn Cyflym y Cynhwysydd

Clonwch y [gwareth gosod cynhwysydd AnyDB](https://github.com/anydb-run/docker) annibynnol i brofi clwstwr arddangos neu amgylchedd datblygu lleol â chonsol yn fewnol mewn un clic:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clwstwr arddangos lleaf (data parhaus wedi'i fowntio i ./data/pd ac ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Neu cychwyn amgylchedd datblygu lleol un clic â chonsol pgAdmin heb gyfrinair
cd dev && ./up.js
```

Ar gyfer rhwydweithiau domestig, gellir defnyddio cyfeiriad AtomGit `https://atomgit.com/anydb/docker.git` yn lle hynny; gweler [docker](https://atomgit.com/anydb/docker) am ragor o gyfluniadau a manylion am baramedrau.

## Adeiladu a Gweithrediad

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Mae ffeil rhagofyn yn defnyddio fformat [NestedText](https://nestedtext.org/) (a deallir gan [serde_nt](https://crates.io/crates/serde_nt)):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: Enw deunydd API v2.
- `auto_create_keyspace`: A yw'n creu'n awtomatig drwy PD pan fo deunydd ar goll.
- `worker_core_cnt`: Nifer y croedd gwaith, gydag un craidd seilwaith wedi'i ddeddfu'n awtomatig ar gyfer CDC a GC.
- `plain_listen`: Cyfeiriad wrando gwasanaeth plaen.
- `admin_listen`: Cyfeiriad wrando gweinyddu a mebynnau monitro.
- `default_tenant_timeout`: Rhagosodiad amser-oroesi ar gyfer tenant newydd (ms, `0` yn golygu dim terfyn).
- `tls_mode`: Modd diogelwch tryferi, yn cefnogi `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: Rhestr cyfeiriadau nodyn PD wedi'u gwahannu â choma.

Gwelir canlyniadau prawf gwasgedd perfformiad a chymhariaeth yn [bench](https://atomgit.com/anydb/bench).
