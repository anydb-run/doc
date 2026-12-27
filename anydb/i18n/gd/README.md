<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gd/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gd/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gd/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gd/mobile.24.svg" width="100%" alt="Clic airson stòr-dàta sgaoilte ioma-protacal AnyDB fheuchainn" />
    </picture>
  </a>
</p>

# AnyDB

Is e stòr-dàta ioma-protacal a th' ann an AnyDB, air a sgrìobhadh gu tur ann an Rust, agus air a thogail air eadar-aghaidh stòraidh ùilleag-luach aon-ghnèitheach, àrainneachd-ruith aon-chridheach co-roinnte gun ghlas, agus einnsean stòraidh dùthchasach àrd-dùmhlachd.

Tha e a' co-aonadh ioma-protacal air bunait einnsean stòraidh aon-ghnèitheach, ioma-theanta agus tomhas cleachdaidh, gun fheum air innstansan fa leth a chumail airson einnseanan eadar-dhealaichte. Tha e a' toirt taic do leudachadh rèidh agus do dhì-hidrathadh is casaid airson milleanan de cheanglaichean neo-ghnìomhach.

A bharrachd air obrachadh mar phrìomh stòras-dàta neo-eisimeileach, faodar AnyDB a chur an sàs gu dìreach mar leth-bhreac de phrìomh stòras-dàta PostgreSQL (PG) no Valkey (Redis) ann an cleachdadh, airson beartachadh cùltaich, luchdadh a-mach anailisean leughaidh-a-mhàin agus gluasad mean-fhàsach. Tha comasan co-ionann airson MariaDB agus Oracle fhathast air an mapa-rathaid.

## Taic phròtacalan

Tha PostgreSQL agus Valkey air an comasachadh mar bhun-stèidh air an taobh-frithealaiche, agus faodar an gearradh a rèir fheum tro chomharran feart Cargo. Chan eil MariaDB agus Oracle am measg an t-setsa fheartan bunaiteach, agus feumar an comasachadh gu soilleir. Tha gach protacal ag èisteachd air port fa leth agus a' sgaradh a raon dàta fhèin tro ro-ràdh spàs-ùilleag, gus am faod an aon innstans ioma-àite-obrach a chumail gun chur bacadh air a chèile.

- PostgreSQL（`pg`，air a chomasachadh mar bhun-stèidh，port bunaiteach `5432`）：Protacal PostgreSQL 19 agus co-dhèanamh loidsigeach dà-shligheach stèidhichte air `pgoutput`。
- Valkey（`valkey`，air a chomasachadh mar bhun-stèidh，port bunaiteach `6379`）：Protacal Valkey 9.2（RESP2 mar bhun-stèidh，air ùrachadh gu RESP3 tro `HELLO 3`），Lua 5.1/gnìomhan（RESP2 mar bhun-stèidh，RESP3 air a chomasachadh tro `setresp(3)`）agus co-dhèanamh `PSYNC2`/AOF。
- MariaDB（`mariadb`，air a dhì-chomasachadh mar bhun-stèidh，air mapa-rathaid，port bunaiteach `3306`）：Protacal MariaDB 13.2 agus co-dhèanamh Binlog dà-shligheach。
- Oracle（`oracle`，air a dhì-chomasachadh mar bhun-stèidh，air mapa-rathaid，port bunaiteach `1521`）：Semantachd stèidhichte air [IvorySQL](https://github.com/IvorySQL/IvorySQL)，protacal TNS agus sruth atharrachaidh loidsigeach。

Deuchainnean ais-tharraing ceann gu ceann a tha a' còmhdach co-chòrdalachd le prìomh shruthan-obrach aplacaidean còd fosgailte agus innealan-stiùiridh; faic [compat](https://atomgit.com/anydb/compat) airson tuilleadh.

## Leth-bhreacan agus beartachadh cùltaich

Tro ghabhail a-steach shruthan leth-bhreacaidh thùsail gach protacal, faodaidh AnyDB dàta a cho-chothromachadh mar leth-bhreac gun atharrachadh a dhèanamh air a' phrìomh stòras-dàta no air còd an aplacaid:

- Cùl-taic ath-bheothachaidh bho thubaist air fad：Fo-sgrìobh ri atharrachaidhean prìomh-stòr-dàta suas-srutha thar ionadan-dàta，agus glèidh iad gu maireannach ann an stòradh ùilleag-luach aon-ghnèitheach。
- Sgaradh luchdan leughaidh-a-mhàin is aithrisean: làimhseachadh ceistean gnìomhachais leughaidh-a-mhàin, às-tharraing staitistig agus tarraing beartachaidhean, gus an luchd air a' phrìomh stòras-dàta tùsail a lùghdachadh.
- Casg cearcallan dà-shligheach agus gearradh mean-fhàsach: cleachd comharran tùs transactaigeach gus cearcallan leth-bhreacaidh a chasg, agus taic do choimeas sgrìobhadh dùbailte agus deuchainnean gearraidh rè an t-siubhail.

## Ioma-thunais is riaghladh

- Sgaradh eadar buidhnean agus stòran-dàta：A' toirt taic do chomharran-bhuidhne `u64` agus comharran-stòr-dàta `u64`。Cha chleachd buidhne neo-ghnìomhach ach mu 1 KB de mheta-dàta，agus cha tèid snàithleanan fa leth no roimnichean falamh a sònachadh dhi。
- Sgiobadh ceanglaichean agus tiormachadh staid: tro [hio](https://crates.io/crates/hio), ceangal gach cridhe agus cearcall tachartasan lìonraidh gun ghlas. Faodar staid cheanglaichean neo-ghnìomhach a thiormachadh agus a chur an sàs, gus bun-loidhne na cuimhne a chumail taobh a-staigh raon reusanta.
- Riaghladh ceithir ìrean de chuingealachadh-ùine: ghabh an luach as lugha nach eil neoni bho ìre an eagrachaidh, an stòrais-dàta, an neach-cleachdaidh agus an t-seisein mar uachdar chuingealachaidh-ùine, agus cuir cuingeachaidhean aon-fhoirmeach air ceistean slaodach agus transactaighean fada.
- Tomhas cleachdaidh agus roinneadh cosgais: tomhais cleachdadh leughaidh-sgrìobhaidh, coimpiutaireachd agus stòraidh a rèir eagrachadh, stòras-dàta agus neach-cleachdaidh ann an àm fìor, gus siostam cìse ioma-eagrachaidh a thogail.

## Còmhdaichean aig sgèile mhòr agus sgaradh facal Sìneach

- Stòradh coitheadan aig ìre ceudan de mhilleanan：Thèid coitheadan Hash、Set、ZSet、List、Stream agus Bitmap ann an Valkey (Redis) a sgoltadh gu fo-ùilleagan le tionndaidhean agus an stòradh ann an stòradh ùilleag-luach。Thèid coitheadan mòra a sguabadh às tro chur an àite tionndaidh còmhla ri glanadh cùil neo-ghabhailteach，agus thèid snàithleanan-èisteachd a bhrosnachadh le sruthan atharrachaidh agus fiosan eadar-chridheach。
- Sgaradh facal Sìneach agus lorg iomlan: cleachdaidh lorg iomlan SQL agus Valkey Search [mcut](https://crates.io/crates/mcut) airson sgaradh facal Sìneach, agus [lexf](https://crates.io/crates/lexf) airson normalachadh cruth-facal gus clàran-innse cùl-taice a thogail.

## Mapa-rathaid: MariaDB agus Oracle

Aig an ìre seo, tha raon solair do luchd-cleachdaidh a' gabhail a-steach PostgreSQL, Valkey agus na co-phàirtean bunaiteach co-roinnte. Tha protacalan, dialeactan, seallaidhean siostaim, leth-bhreacadh agus seataichean co-chòrdalachd MariaDB agus Oracle fhathast ann an stòras-còd agus ann an geataichean deuchainn ais-tharraing, ach cha tèid an gabhail a-steach anns an dreach bhunaiteach:

- Chan eil feartan Cargo bunaiteach airson `app/srv` agus `app/embed` ach a' gabhail a-steach `pg`, `valkey`, `builtin_all` agus `pg_abi`; gus MariaDB no Oracle a thogail, feumar an comas `mariadb` no `oracle` a chur an comas gu soilleir.
- Ann an rèiteachaidhean còmhdaichean agus leasachaidh ionadail, tha `mariadb.enabled` agus `oracle.enabled` air an suidheachadh gu `false` mar bhunaiteach; faodar an cur an comas a-rithist tro rèiteachaidhean amalaichte sònraichte.
- Tha cairtean-obrach cho-cheangailte ann am pasgan `issue/next/`, air am buidheannadh a rèir seataichean co-chòrdalachd, stiùireadh, leth-bhreacadh, aplacaidean eag-shiostaim agus coileanadh. Chan eil slighean leasachaidh co-shìnte air an sgìomhadh dhaibh fhathast sa phrìomh shreath.
- Tha `./test.sh` agus `./sh/clippy.sh` fhathast a' cleachdadh `--all-features`, agus mar sin tha na deuchainnean a th' ann mar-thà airson an dà eintinn fhathast nan geataichean deuchainn ais-tharraing, seach amasan gabhail a-steach làithreach.

Gus an cur an comas a-rithist, feumar an toiseach na cùisean P0/P1 a chaidh a chur air ais airson PostgreSQL, Valkey agus na co-phàirtean bunaiteach co-roinnte a chrìochnachadh, co-dhiù aon shlighe gabhail a-steach fìor-aplacaidh a ghabhas ath-riochdachadh a thoirt seachad, agus dearbhadh nach bi iad a' gabhail thairis air an aon inneal-gnìomhach no slighe protacal a-rithist.

## Cruth mòduilean

- `core/`：Seòrsaichean bunaiteach neo-eisimeileach bho phrotacal，còdachadh àireamhach，sreathachadh tupailean，bun-structar lorgair teacsa làn agus luachadh abairtean vectarach。
- `net/`：Prìomh-ghnìomhan lìonraidh co-roinnte eadar phrotacalan agus cur ri chèile èistear。
- `kv/`：Eadar-aghaidh stòraidh aon-ghnèitheach（`spi`），cruthan teann，einnsean LSM dùthchasach，gnothaichean MVCC，ruathar sgaoilte，RPC agus brùthadh neo-ghabhailteach。
- `engine/`：Meta-dàta catàlog，AutoID，clàran-amais，stòradh gnothaichean，DDL air-loidhne，pàirteachadh，lorgair teacsa làn，catàlog-bhuidhne，tomhas cleachdaidh agus glacadh atharrachaidh。
- `sql/`：Diaileactan SQL，riochdachadh eadar-mheadhanach，leasachadh pleanan，neach-ruith，inneal-fhìor agus brosnachadairean。
- `db/pg/`：Protacal PostgreSQL，sgrùdadh，ceangal，cothromachadh lìonraidh，einnsean，seallaidhean siostaim agus co-dhèanamh loidsigeach。
- `db/valkey/`：Protacal Valkey，stòradh，frithealaiche，co-dhèanamh，sreathan，Lua，JSON agus lorg。
- `db/mariadb/`、`db/oracle/`：Protacalan agus coileanaidhean MariaDB agus Oracle air an amas air mapa-rathaid。
- `plugin/`：Plugaidean leudachaidh togte agus atharrachadaire co-chòrdail ri PG C ABI。
- `app/`：Àrainneachd-ruith thiodhlacaithe，cùl-fhreagairean frithealaiche，eadar-aghaidh riaghlaidh agus innealan-linne-àireamh。
- `dev/`：Ionadan-deuchainn agus àrainneachd-ruith chuideachaidh leasachaidh。
- `tests/`：Deuchainnean measaidh co-chòrdalachd a' chridhe agus cùisean deuchainn dearbhaidh ceann-ri-cheann。

## Tòisich gu luath le coimeadaichean

Clon an [repositoire cur an gnìomh coitheadan AnyDB](https://github.com/anydb-run/docker) fa leth，gus àrainneachd leasachaidh aon-nòd ionadail no le tasglann togta a thòiseachadh le aon chliog：

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Frithealaiche aon-nòd as lugha（dàta glèidhte air a mhountadh gu ./data/anydb）
./up.js

# No tòisich tro àrainneachd leasachaidh ionadail le aon chliog，a tha a' gabhail a-steach tasglannan pgAdmin 4、phpMyAdmin agus DbGate gun fhacal-faire
./dev.js
```

Airson lìonraidhean ann an Poblachd Shìona, faodar an seòladh AtomGit `https://atomgit.com/anydb/docker.git` a chleachdadh an àite; airson barrachd fiosrachaidh mu roghainnean agus paramadairean rèiteachaidh, faic [docker](https://atomgit.com/anydb/docker).

## Togail is ruith

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Deuchainnean a ruith

Ruith `./test.sh` aig bun an reic, gus a h-uile gnìomh a chur an gnìomh, deuchainnean àbhaisteach a chur air dòigh agus na fàilligidhean a chruinneachadh. Nuair a bhios tu a' leasachadh, cleachd `-p` gus pacaidean a thaghadh agus `--test` gus buidhnean deuchainn a thaghadh, gus deuchainnean nach eil buntainneach a sheachnadh. Faodar pìos ainm-cùise a chur aig an deireadh.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Tha cùisean ceadan, àithnean, lìonraidh, pìobairidhean agus stòraidh Valkey fo `access`, `command`, `network`, `pipeline` agus `storage` fa leth. Cuir cùisean ùra dhan fhòlder iomchaidh agus clàraich am modail ann am `main.rs`. Feumar cùisean a dh'fheumas co-roinnear ghnìomhan coitcheann neo-eisimeileach a cho-dhèanamh fa leth.

Tha àite-obrach neo-eisimeileach aig an eadar-aghaidh riaghlaidh; ruith `./app/admin/test.sh` gus ceadan ionadail agus leughadh-sgrìobhadh cleachdaidh a sgrùdadh. Cuir `--all` ris gus fosgladh fìor chunntais, buidhnean coimpiutaireachd agus pròiseasan tomhais a dhearbhadh aig an aon àm; feumar `anydbd` a thogail an toiseach.

### Rèiteachadh

Tha am faidhle rèiteachaidh ann am foirmseachadh [NestedText](https://nestedtext.org/), agus thathar ga phàrsachadh le [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`：Ro-ràdh spàs-ùilleag co-roinnte leis na h-einnseanan uile。
- `node_id`：Àireamh-nòd sònraichte air feadh an t-siostaim。
- `auto_create_keyspace`：Am bi an spàs-ùilleag air a chruthachadh gu fèin-obrachail ma chan eil e ann。
- `worker_core_cnt`: Àireamh nam prìomh chridhe obrach. Sònrachaidh an siostam cridhe bun-structair a bharrachd airson CDC agus GC.
- `admin_listen`: Seòladh èisteachd airson an eadar-aghaidh riaghlaidh agus tomhasan sgrùdaidh.
- `default_org_timeout`: Teampall ro-mhearachdach airson ùine-earrann nan eagrachaidhean ùra, ann am millisecond (tha `0` a' ciallachadh gun chrìoch).
- `tls_mode`: Modh tèarainteachd còmhdhail; tha `disabled`, `allow` agus `require` rim faighinn. Feumar `tls_cert` agus `tls_key` a rèiteachadh còmhla airson an dà dheireannach.
- `pg`、`mariadb`、`oracle`、`valkey`: Earrannan rèiteachaidh fa leth airson gach einnsean; tha `enabled` a' smachdachadh an èisteachd, agus tha `plain_listen` a' rèiteachadh seòladh èisteachd teacsa-shoilleir.
- `valkey.inline_value_max_byte`: Uachdar stòraidh lìon-a-steach airson luachan; ma bhios e nas motha, thèid an luach a ghluasad gu slighe bhlocaichean.

## Foillseachadh ro-thogte agus togail ioma-àrd-ùrlair

Gach uair a thèid leubail `pg-v*` a phutadh, nì an sruth-obrach togail nan pacaidhean foillseachaidh airson sia amasan — Linux, macOS agus Windows (MSVC) — aig an aon àm ann an co-theacs Linux (`anydb.pg-<os>-<arch>.tar.zst` agus `SHA256SUMS.txt`), agus nì e foillseachadh orra air GitHub Releases.

Pròiseas ionadail airson togail tiorca, dearbhadh agus foillseachadh le aon bhriogadh:

```bash
# Dèan co-dhèanamh ioma-àrd-ùrlair le Docker gu h-ionadail agus dearbhaich gach amas (cleachd tùs dealbh `ci/env/local.env` mar àbhaist)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Ro-sheall no ruith foillseachadh le aon bhriogadh (ùraich VERSION, cuir a-steach, cuir leubail air agus put gu GitHub tro SSH)
./dist.js --dry-run
./dist.js
```

Airson mìneachaidhean mu chomharrain-àrainneachd sreathaichte (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), ùrachadh ùineil nan dealbh agus sgriobt an t-sruth-obrach, faic [Togail ioma-àrd-ùrlair agus amalachadh leantainneach](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Airson toraidhean deuchainnean cuideam coileanaidh agus coimeasan, faic [bench](https://atomgit.com/anydb/bench).
