<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gd/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gd/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gd/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gd/mobile.24.svg" width="100%" alt="Briog gus feuchainn AnyDB dàta sgaoilte ioma-phròtacal" />
    </picture>
  </a>
</p>

# AnyDB

Tha AnyDB na stòras-dàta sgaoilte ioma-protacail a chaidh a sgrìobhadh gu tur ann an Rust. Tha e stèidhichte air iuchraichean [TiKV](https://github.com/tikv/tikv)

Tha e a' co-aonadh ioma-protacalan air bonn aon-ghnìomhach de stòradh sgaoilte, ioma-theanta agus tomhas cleachdaidh, gun fheum air clùstaran fa leth a chumail airson eintinnean eadar-dhealaichte. Tha e a' toirt taic do leudachadh còmhnard rèidh, a' sìneadh gu sgèile deichean de mhilleanan, agus a' giùlan mhilleanan de cheanglaichean neo-ghnìomhach.

A bharrachd air obrachadh mar phrìomh stòras-dàta neo-eisimeileach, faodar AnyDB a chur an sàs gu dìreach mar leth-bhreac de phrìomh stòras-dàta PostgreSQL (PG) no Valkey (Redis) ann an cleachdadh, airson beartachadh cùltaich, luchdadh a-mach anailisean leughaidh-a-mhàin agus gluasad mean-fhàsach. Tha comasan co-ionann airson MariaDB agus Oracle fhathast air an mapa-rathaid.

## Taic phròtacalan

Tha PostgreSQL agus Valkey air an cur an comas air an frithealaiche mar bhunaiteach, agus faodar an gearradh a rèir feum tro chomharran feart Cargo. Chan eil MariaDB agus Oracle am measg nan comasan bunaiteach; feumar an cur an comas gu soilleir. Bidh gach protacal ag èisteachd air port fa leth agus a' sgaradh a spàs-iuchair fhèin tro ro-ràdh rèiteachail, gus am faod aon chlàstar TiKV grunn eisimpleirean AnyDB a chumail gun chur bacadh air a chèile.

| Protacal | Port bunaiteach | Comharra feart | Staid bhunaiteach | Co-chòrdalachd agus raon leth-bhreacaidh |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Comasach | Protacal PostgreSQL 19 agus leth-bhreacadh loidsigeach dà-shligheach stèidhichte air `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Comasach | Protacal Valkey 9.2 (RESP2 mar bhunaiteach, ùrachadh gu RESP3 tro `HELLO 3`), Lua 5.1/feartan (RESP2 mar bhunaiteach, RESP3 tro `setresp(3)`) agus leth-bhreacadh `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Mì-chomasach, mapa-rathaid | Protacal MariaDB 13.2 agus leth-bhreacadh Binlog dà-shligheach |
| Oracle(IvorySQL) | `1521` | `oracle` | Mì-chomasach, mapa-rathaid | Semantachd stèidhichte air [IvorySQL](https://github.com/IvorySQL/IvorySQL), protacal TNS agus sruth atharrachaidh loidsigeach |

Deuchainnean ais-tharraing ceann gu ceann a tha a' còmhdach co-chòrdalachd le prìomh shruthan-obrach aplacaidean còd fosgailte agus innealan-stiùiridh; faic [compat](https://atomgit.com/anydb/compat) airson tuilleadh.

## Leth-bhreacan agus beartachadh cùltaich

Tro ghabhail a-steach shruthan leth-bhreacaidh thùsail gach protacal, faodaidh AnyDB dàta a cho-chothromachadh mar leth-bhreac gun atharrachadh a dhèanamh air a' phrìomh stòras-dàta no air còd an aplacaid:

- Beartachadh cùltaich iasail: fo-sgrìobh ri atharrachaidhean phrìomh stòras-dàta amannan tro ioma-loidhne-dàta, agus an cumail gu cunbhalach anns an aon chlàstar TiKV.
- Sgaradh luchdan leughaidh-a-mhàin is aithrisean: làimhseachadh ceistean gnìomhachais leughaidh-a-mhàin, às-tharraing staitistig agus tarraing beartachaidhean, gus an luchd air a' phrìomh stòras-dàta tùsail a lùghdachadh.
- Casg cearcallan dà-shligheach agus gearradh mean-fhàsach: cleachd comharran tùs transactaigeach gus cearcallan leth-bhreacaidh a chasg, agus taic do choimeas sgrìobhadh dùbailte agus deuchainnean gearraidh rè an t-siubhail.

## Ioma-thunais is riaghladh

- Sgaradh eagrachaidh is stòrais-dàta: taic ri comharran eagrachaidh `u64` agus comharran stòrais-dàta `u64`. Chan eil eagrachaidhean neo-ghnìomhach ach mu 1 KB de mheata-dàta a chleachdadh, gun snàithleanan no roinnean falamh a bharrachd.
- Sgiobadh ceanglaichean agus tiormachadh staid: tro [hio](https://crates.io/crates/hio), ceangal gach cridhe agus cearcall tachartasan lìonraidh gun ghlas. Faodar staid cheanglaichean neo-ghnìomhach a thiormachadh agus a chur an sàs, gus bun-loidhne na cuimhne a chumail taobh a-staigh raon reusanta.
- Riaghladh ceithir ìrean de chuingealachadh-ùine: ghabh an luach as lugha nach eil neoni bho ìre an eagrachaidh, an stòrais-dàta, an neach-cleachdaidh agus an t-seisein mar uachdar chuingealachaidh-ùine, agus cuir cuingeachaidhean aon-fhoirmeach air ceistean slaodach agus transactaighean fada.
- Tomhas cleachdaidh agus roinneadh cosgais: tomhais cleachdadh leughaidh-sgrìobhaidh, coimpiutaireachd agus stòraidh a rèir eagrachadh, stòras-dàta agus neach-cleachdaidh ann an àm fìor, gus siostam cìse ioma-eagrachaidh a thogail.

## Còmhdaichean aig sgèile mhòr agus sgaradh facal Sìneach

- Stòradh còmhdaichean aig sgèile cheudan de mhilleanan: thèid còmhdaichean Hash, Set, ZSet, List, Stream agus Bitmap ann an Valkey (Redis) a roinn ann an fo-iuchraichean le dreachan agus an stòradh ann an TiKV. Thèid còmhdaichean mòra a sguabadh às tro atharrachadh dreachan còmhla ri glanadh cùil neo-sheasmhach, agus thèil dùsgadh sreathadh-bacadh a stiùireadh le sruthan atharrachaidh agus fiosan eadar-chridheach.
- Sgaradh facal Sìneach agus lorg iomlan: cleachdaidh lorg iomlan SQL agus Valkey Search [mcut](https://crates.io/crates/mcut) airson sgaradh facal Sìneach, agus [lexf](https://crates.io/crates/lexf) airson normalachadh cruth-facal gus clàran-innse cùl-taice a thogail.

## Mapa-rathaid: MariaDB agus Oracle

Aig an ìre seo, tha raon solair do luchd-cleachdaidh a' gabhail a-steach PostgreSQL, Valkey agus na co-phàirtean bunaiteach co-roinnte. Tha protacalan, dialeactan, seallaidhean siostaim, leth-bhreacadh agus seataichean co-chòrdalachd MariaDB agus Oracle fhathast ann an stòras-còd agus ann an geataichean deuchainn ais-tharraing, ach cha tèid an gabhail a-steach anns an dreach bhunaiteach:

- Chan eil feartan Cargo bunaiteach airson `app/srv` agus `app/embed` ach a' gabhail a-steach `pg`, `valkey`, `builtin_all` agus `pg_abi`; gus MariaDB no Oracle a thogail, feumar an comas `mariadb` no `oracle` a chur an comas gu soilleir.
- Ann an rèiteachaidhean còmhdaichean agus leasachaidh ionadail, tha `mariadb.enabled` agus `oracle.enabled` air an suidheachadh gu `false` mar bhunaiteach; faodar an cur an comas a-rithist tro rèiteachaidhean amalaichte sònraichte.
- Tha cairtean-obrach cho-cheangailte ann am pasgan `issue/next/`, air am buidheannadh a rèir seataichean co-chòrdalachd, stiùireadh, leth-bhreacadh, aplacaidean eag-shiostaim agus coileanadh. Chan eil slighean leasachaidh co-shìnte air an sgìomhadh dhaibh fhathast sa phrìomh shreath.
- Tha `./test.sh` agus `./sh/clippy.sh` fhathast a' cleachdadh `--all-features`, agus mar sin tha na deuchainnean a th' ann mar-thà airson an dà eintinn fhathast nan geataichean deuchainn ais-tharraing, seach amasan gabhail a-steach làithreach.

Gus an cur an comas a-rithist, feumar an toiseach na cùisean P0/P1 a chaidh a chur air ais airson PostgreSQL, Valkey agus na co-phàirtean bunaiteach co-roinnte a chrìochnachadh, co-dhiù aon shlighe gabhail a-steach fìor-aplacaidh a ghabhas ath-riochdachadh a thoirt seachad, agus dearbhadh nach bi iad a' gabhail thairis air an aon inneal-gnìomhach no slighe protacal a-rithist.

## Cruth mòduilean

| Taghadh | Eòlas |
| --- | --- |
| `core/` | Seòrsaichean neo-eisimeileach bho phrotacal, de-chòdachadh agus còdachadh fhrèam, còdachadh aritmeetigeach, sreathachadh tuple, structaran bunaiteach lorg iomlan agus luachadh abairtean vectorach |
| `net/` | Prìomh-ghnìomhan lìonraidh co-roinnte thar phrotacalan agus togail èisteir |
| `kv/` | Stiùiridh gRPC TiKV, co-phròiseasaichean, smachd trafaig, làimhsealaichean Keyspace agus co-òrdanachadh transactaigeach |
| `engine/` | Meata-dàta mapa, AutoID, clàran-innse, stòras transactaigeach, DDL air-loidhne, pàirteachadh, lorg iomlan, mapa eagrachaidh, tomhas cleachdaidh agus glacadh atharrachaidh |
| `sql/` | Diaileactan SQL, riochdachadh eadar-mheadhanach, leasachadh phlanaichean, eagranaiche, meacan fìor agus trìgherean |
| `db/pg/` | Pròtacal PostgreSQL, pàrsachd, ceangal, ruigsinneachd lìonraidh, einnsean, seallaidhean siostaim agus lethbhreacadh loidsigeach |
| `db/valkey/` | Pròtacal Valkey, stòradh, frithealaiche, lethbhreacadh, ruintean, Lua, JSON agus rannsachadh |
| `db/mariadb/`、`db/oracle/` | Pròtacalan agus coileanaidhean MariaDB agus Oracle sa chlàr-rathaid |
| `plugin/` | Plugaidean leudachaidh togte agus atharrachaidhean co-chòrdail ri PG C ABI |
| `app/` | Rùn-tìm togte, dàimheichean-seirbheise, eadar-aghaidhean riaghlaidh agus innealan loidhne-àithne |
| `dev/` | Falsamhan deuchainn agus rùn-tìm cuideachaidh leasachaidh |
| `tests/` | Measadh co-chòrdalachd bhunaiteach agus cùisean deuchainn dearbhaidh ceann-ri-ceann |

## Tòisich gu luath le coimeadaichean

Clonaich an [reic suidheachaidh coimeadaichean AnyDB](https://github.com/anydb-run/docker) neo-eisimeileach, gus clàr-taisbeanaidh no àrainneachd leasachaidh ionadail le còmhdach-lìn riaghlaidh togte a chur air bhog le aon bhriogadh:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clàr-taisbeanaidh bunaiteach as lugha (le dàta maireannach air a mhountadh gu ./data/pd agus ./data/tikv)
./up.js

# No cuir air bhog àrainneachd leasachaidh ionadail le aon bhriogadh, a tha a' gabhail a-steach còmhdach-lìn pgAdmin 4 agus phpMyAdmin gun fhacal-faire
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
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: Ro-ràdh spàs iuchraichean API v2 a tha coitcheann do gach einnsean.
- `node_id`: Àireamh sònraichte nòd coimpiutaireachd air feadh an t-siostaim.
- `auto_create_keyspace`: Ma tha an spàs iuchraichean ann dìth, an cruthaich e e gu fèin-obrachail tro PD.
- `worker_core_cnt`: Àireamh nam prìomh chridhe obrach. Sònrachaidh an siostam cridhe bun-structair a bharrachd airson CDC agus GC.
- `admin_listen`: Seòladh èisteachd airson an eadar-aghaidh riaghlaidh agus tomhasan sgrùdaidh.
- `default_org_timeout`: Teampall ro-mhearachdach airson ùine-earrann nan eagrachaidhean ùra, ann am millisecond (tha `0` a' ciallachadh gun chrìoch).
- `tls_mode`: Modh tèarainteachd còmhdhail; tha `disabled`, `allow` agus `require` rim faighinn. Feumar `tls_cert` agus `tls_key` a rèiteachadh còmhla airson an dà dheireannach.
- `pg`、`mariadb`、`oracle`、`valkey`: Earrannan rèiteachaidh fa leth airson gach einnsean; tha `enabled` a' smachdachadh an èisteachd, agus tha `plain_listen` a' rèiteachadh seòladh èisteachd teacsa-shoilleir.
- `valkey.inline_value_max_byte`: Uachdar stòraidh lìon-a-steach airson luachan; ma bhios e nas motha, thèid an luach a ghluasad gu slighe bhlocaichean.
- `tikv.pd_endpoint_li`: Liosta de sheòlaidhean nòdan PD air a sgaradh le comaichean.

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
