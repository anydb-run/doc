<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Cliog airson stòr-dàta sgaoilte ioma-phròtacal AnyDB fheuchainn" />
    </picture>
  </a>
</p>

# AnyDB

Is e stòr-dàta ioma-phròtacal a th’ ann an AnyDB, air a sgrìobhadh gu tur ann an Rust, agus air a thogail air eadar-aghaidh stòraidh iuchair-luach aonaichte, àrainneachd-ruith aon-chridhe gun ghlas a cho-roinnear, agus einnsean stòraidh ionadail àrd-dùmhlachd.

Tha e a’ cothlamadh iomadh pròtacal air einnsean stòraidh aonaichte, le ioma-theantachd agus bunait airson tomhas cleachdaidh, a’ toirt air falbh an fheum air earrannan fa leth a chumail airson einnseanan eadar-dhealaichte. Tha e a’ toirt taic do sgèileadh rèidh agus do chur an sàs a ghlacadh airson milleanan de cheanglaichean neo-ghnìomhach.

A bharrachd air a ruith mar phrìomh stòr-dàta neo-eisimeileach, faodar AnyDB a chur an sàs gu dìreach mar atharrachadh air prìomh stòr-dàta PostgreSQL (PG) no Valkey (Redis) a th’ ann mar-thà, airson beartachadh far-loidhne, luchdachadh a-mach anailis aotrom-ghleoc, agus gluasad mean-fhàsach. Tha comasan co-ionann airson MariaDB agus Oracle fhathast air an liosta-rathaid.

## Taic Phròtacalan

Tha PostgreSQL agus Valkey air an comasachadh air an fhrithealaiche mar bhun-bheachd, agus faodar an lùghdachadh a rèir riatanas tro chomharran-àicheadh Cargo. Chan eil MariaDB agus Oracle nam pàirt den chruinneachadh gnàthach de ghnìomhan, agus feumar an comasachadh gu soilleir. Tha gach pròtacal ag èisteachd air a phòrt fhèin agus a’ sgaradh raon dàta sònraichte tro phrìoshailean spàs-iuchair, a’ leigeil le aon earrann ioma-àiteachan-obrach a chumail gun eadar-theachd.

- PostgreSQL (`pg`, comasachichte mar bhun-bheachd, port bun-bheachd `5432`): pròtacal PostgreSQL 19 agus ath-dhèanamh loidsigeach dà-shligheach stèidhichte air `pgoutput`.
- Valkey (`valkey`, comasachichte mar bhun-bheachd, port bun-bheachd `6379`): pròtacal Valkey 9.2 (RESP2 mar bhun-bheachd, air ùrachadh gu RESP3 tro `HELLO 3`), Lua 5.1/ghnìomhan (RESP2 mar bhun-bheachd, RESP3 comasachichte tro `setresp(3)`), agus ath-dhèanamh `PSYNC2`/AOF.
- MariaDB (`mariadb`, mì-chomasachichte mar bhun-bheachd, air an liosta-rathaid, port bun-bheachd `3306`): pròtacal MariaDB 13.2 agus ath-dhèanamh Binlog dà-shligheach.
- Oracle (`oracle`, mì-chomasachichte mar bhun-bheachd, air an liosta-rathaid, port bun-bheachd `1521`): seòmar-fhacail stèidhichte air [IvorySQL](https://github.com/IvorySQL/IvorySQL), pròtacal TNS, agus sruthan atharrachaidh loidsigeach.

Deuchainnean ais-tharraingidh ceann-ri-ceann a tha a’ còmhdach co-chòrdalachd le prìomh shreathan obrach de thagraidhean tùs fosgailte agus innealan stiùiridh; faic [compat](https://atomgit.com/anydb/compat) airson mion-fhiosrachadh.

## Aithris & Cùl-taic far-làraich

Le bhith a’ gabhail a-steach sreathan aithris thùsail gach pròtacail, faodaidh AnyDB dàta a cho-òrdanachadh mar aithris gun na prìomh bhunachdan-dàta no an còd tagraidh a bhith air atharrachadh:

- Cùl-taic ais-thogail bho thubaist eadar ionadan-dàta: Fo-sgrìobh ri atharrachaidhean air prìomh bhunachdan-dàta suas-rathaid thar ionadan-dàta agus glèidh iad anns an stòr iuchair-luach aonaichte.
- Lasachadh leughaidh agus aithris: Làimhseachaidh e ceistean gnìomhachais leughaidh-mhàin, às-tharraingean staitistigeil agus tarraingean cùl-taic gus an luchd air a’ phrìomh bhunachd-dàta thùsail a lùghdachadh.
- Sèisteadh lùb dà-thaobhach agus gluasad ceum air cheum: Cleachd comharran thùs gnothaichean gus lùban aithris a chasg, a’ toirt taic do choimeas sgrìobhaidh dùbailte agus cleachdaidhean gluasad rè iomlaid.

## Ioma-thaigheadais agus Riaghladh

- Stiùireadh agus sgaradh bunachdan-dàta: Tha e a’ toirt taic do chomharran stiùiridh `u64` agus comharran bunachd-dàta `u64`. Cha chleachd stiùireadh fuasgailte ach mu 1 KB de mheata-dàta agus cha chuireadh e snàithleanan no raointean sònraichte ri taobh.
- Scheduladh ceanglaichean agus tiormachadh staid: Tha ceanglaichean-cridhe agus lùban tachartasan lìonraidh gun ghlas air an cur an gnìomh tro [hio](https://crates.io/crates/hio). Faodar staid ceanglaichean fuasgailte a thiormachadh agus a chur an sàs gus an ìre-bhunaiteach cuimhne a chumail taobh a-staigh crìochan reusanta.
- Stiùireadh le ceithir ìrean de chuingealachadh-ama: Tha an luach as lugha nach eil neoni thar ìrean stiùiridh, bunachd-dàta, cleachdaiche agus seisein na shàilean-cuingealachaidh, a’ cur cuingeachadh co-ionann air ceistean slaodach agus gnothaichean fada.
- Tomhas cleachdaidh agus roinnidh chosgaisean: Tha cleachdadh leughaidh/sgrìobhaidh, coimpiutaireachd agus stòraidh air a leantainn ann an àm fìor gach stiùireadh, bunachd-dàta agus cleachdaiche, a’ dèanamh siostaman cunntais ioma-stiùiridh nas fhasa.

## Còmhdaichean Ull-mhòra & Sgaradh Facalan Sìneach

- Stòradh còmhdaichean aig sgèile ceudan de mhilleanan: Tha còmhdaichean Hash, Set, ZSet, List, Stream agus Bitmap ann an Valkey (Redis) air an sgoltadh gu fo-iuchraichean le dreach agus air an stòradh anns an stòr iuchair-luach. Thèid còmhdaichean mòra a sguabadh às tro atharrachadh dreach còmhla ri glanadh cùl-raoin neo-riaghailteach, agus thèid dùsgadh feumachainn blocachaidh a stiùireadh le sreathan atharrachaidh agus fiosan eadar-chridhe.
- Sgaradh facalan Sìneach agus lorg teacsa làn: Cleachdas an dà chuid lorg teacsa làn SQL agus Valkey Search [mcut](https://crates.io/crates/mcut) airson sgaradh facalan Sìneach agus [lexf](https://crates.io/crates/lexf) airson lemaigeanachadh gus clàran-taice inbheartach a thogail.

## Mapa-rathaid: MariaDB & Oracle

Tha raon lìbhrigidh a tha ri fhaicinn don neach-cleachdaidh airson an ìre seo a’ gabhail a-steach PostgreSQL, Valkey, agus bun-structar co-roinnte. Tha na pròtacalan, na dialectan, seallaidhean an t-siostaim, an rèplachadh, agus na seataichean co-chòrdalachd airson MariaDB agus Oracle fhathast sa bhunait chòd agus aig geataichean deuchainn ais-tharraing, ach chan eil iad air an gabhail a-steach san sgaoileadh àbhaisteach:

- Tha feartan Cargo àbhaisteach airson `app/srv` agus `app/embed` a’ gabhail a-steach dìreach `pg`, `valkey`, `builtin_all`, agus `pg_abi`; gus MariaDB no Oracle a thogail, feumar am feart `mariadb` no `oracle` a chur an gnìomh gu soilleir.
- Ann an rèiteachaidhean co-dhlùthaidh agus leasachaidh ionadail, tha `mariadb.enabled` agus `oracle.enabled` air an suidheachadh gu `false` mar àbhaist; faodaidh pròifilean eadar-ghnìomhachaidh sònraichte an ath-chur an gnìomh.
- Tha cairtean-obrach co-cheangailte suidhichte fo `issue/next/`, air am buidhneachadh a rèir roinnean-seòrsa leithid seataichean co-chòrdalachd, rianachd, rèplachadh, aplacaidean eag-shiostaim, agus coileanadh. Chan eil slighean leasachaidh co-shìnte air an sònrachadh dhaibh air a’ phrìomh-shreath an-dràsta.
- Tha `./test.sh` agus `./sh/clippy.sh` fhathast a’ cleachdadh `--all-features`, agus mar sin tha na deuchainnean a bha ann mu thràth airson an dà innleachd fhathast nan geataichean deuchainn ais-tharraing seach nan slatan-tomhais gabhail ri làithreach.

Gus an ath-chur an gnìomh, feumar nithean cùl-stòir P0/P1 airson PostgreSQL, Valkey, agus bun-structar co-roinnte a chrìochnachadh an toiseach, slighe gabhail ri aon fhìor chleachdadh a ghabhas ath-riochdachadh a thoirt seachad, agus dearbhadh nach bi iad a’ farpais a-rithist airson coileanaichean co-roinnte no slighean pròtacail.

## Structar nan Modalan

- `core/`: Seòrsaichean bunaiteach neo-eisimeileach bho phròtacal, còdachadh aritmeetach, sèirialachadh tupalan, bun-structar làn-theacsa, agus measadh abairtean vectarach.
- `net/`: Prìomh ghnìomhan lìonraidh co-roinnte agus cruinneachadh èistear thar phròtacalan.
- `kv/`: Eadar-aghaidh stòraidh aonaichte (`spi`), cruthan teann, innleachd LSM ionadail, gnothaichean MVCC, seòladh shàrthan, RPC, agus brùthadh neo-cho-shìnte.
- `engine/`: Mèta-dàta cataloig, AutoID, clàran-amais, stòras gnothaichean, DDL air-loidhne, pàirteachadh, lorg làn-theacsa, clàr-eagrachd, tomhas cleachdaidh, agus glacadh dàta-atharrachaidh.
- `sql/`: Dialectan SQL, riochdachadh eadar-mheadhanach, optamachadh planaichean, coileanaiche, inneal-fhìor, agus brosnachaidhean.
- `db/pg/`: Pròtacal PostgreSQL, sgrìobhadh, ceangal, ruigsinneachd lìonraidh, innleachd, seallaidhean an t-siostaim, agus rèplachadh loidsigeach.
- `db/valkey/`: Pròtacal Valkey, stòradh, frithealaiche, rèplachadh, còrdan, Lua, JSON, agus lorg.
- `db/mariadb/`, `db/oracle/`: Pròtacalan agus cur an gnìomh MariaDB agus Oracle air an sràid-chàrt.
- `plugin/`: Plùgain leudachaidh togte agus atharraichean co-chòrdail ri ABI C PG.
- `app/`: Rùn togte, daemonaichean seirbheis, eadar-aghaidhean riaghlaidh, agus innealan loidhne-àithne.
- `dev/`: Stobhan deuchainn agus àrainnean ruith cuideachaidh leasachaidh.
- `tests/`: Cùisean-deuchainn measadh co-chòrdalachd bunaiteach agus dearbhaidh ceann-ri-ceann.

## Tòiseachadh luath le coimeadaichean

Clonaich an [stòras tar-chur coimeadaichean AnyDB neo-eisimeileach](https://github.com/anydb-run/docker) gus àrainneachd leasachaidh ionadail aon-nod no eadar-aghaidh togte a chur air bhog le aon òrdugh:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Seirbheis aon-nod as lugha (thèid an dàta a chumail ann an ./data/anydb)
./up.js

# No tòisich àrainneachd leasachaidh ionadail aon-ghuird a tha a' gabhail a-steach eadar-aghaidhean pgAdmin 4, phpMyAdmin agus DbGate gun fhacal-faire
./dev.js
```

Airson lìonraidhean ann an roinn mhòr Shìona, faodaidh tu an seòladh AtomGit `https://atomgit.com/anydb/docker.git` a chleachdadh an àite sin; airson barrachd fiosrachaidh mu roghainnean rèiteachaidh agus paramadairean, faic [docker](https://atomgit.com/anydb/docker).

## A' Togail is A' Rùin

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Ruith deuchainnean

Ruith `./test.sh` ann am bun-rathad an stòrais gus na h-uile gnìomh a chur an gnìomh, deuchainnean àbhaisteach a ruith, agus teipichean a chur gu h-àireamh. Rè leasachaidh, cleachd `-p` gus pacaidhean a thaghadh agus `--test` gus buidhnean deuchainn a thaghadh, gus co-dhèanamh deuchainnean neo-cheangailte a sheachnadh. Faodaidh tu briseadh ainm cùis-deuchainn a chur aig an deireadh.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Tha cùisean-deuchainn ceadan, òrdughan, lìonraidhean, pìobairidhean agus stòraidh Valkey fo `access`, `command`, `network`, `pipeline`, agus `storage`, fa leth. Cuir cùisean-deuchainn ùra sa chlàr-aigh iomchaidh agus clàraich am modul ann an `main.rs`. Feumar deuchainnean a dh'fheumas stòrasair coitcheann neo-eisimeileach a cho-dhèanamh fa leth.

Tha àite-obrach aig an eadar-aghaidh riaghlaidh aige fhèin; ruith `./app/admin/test.sh` gus ceadan ionadail agus leughadh/sgrìobhadh cleachdaidh a dhearbhadh. Ma chuireas tu `--all` ris, dearbhaich e cuideachd cruthachadh fìor stòrais-dàta, buidhnean coimpiutaireachd, agus sruthan-obrach tomhais, ach feumaidh tu `anydbd` a thogail an toiseach.

### Rèiteachadh

Tha na faidhlichean rèiteachaidh a' cleachdadh cruth [NestedText](https://nestedtext.org/) agus thathar gan mìneachadh le [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: Ro-lèine an spàis-iuchair a thathar a' roinn eadar na h-innealan.
- `node_id`: Sònraiche nod sònraichte gu h-ionaiteach.
- `auto_create_keyspace`: An tèid an spàs-iuchair a chruthachadh gu fèin-ghnìomhach mura h-eil e ann.
- `worker_core_cnt`: Àireamh nam cridhe obrach. Bidh an siostam a' toirt seachad cridhe bhunasach a bharrachd airson CDC agus GC.
- `admin_listen`: Seòladh èisteachd an eadar-aghaidh riaghlaidh agus nam mìneachaidhean sgrùdaidh.
- `default_org_timeout`: An teamplaid ùine-foillseachaidh àbhaisteach airson eagrachaidhean a tha air an cruthachadh às ùr, ann am mille-diog (`0` a' ciallachadh gun chrìoch).
- `tls_mode`: Am modh tèarainteachd còmhdhail; a' toirt taic do `disabled`, `allow`, agus `require`, agus feumaidh an dà fhear mu dheireadh an dà chuid `tls_cert` agus `tls_key` a bhith air an rèiteachadh.
- `pg`, `mariadb`, `oracle`, `valkey`: Earrannan rèiteachaidh neo-eisimeileach airson gach einnsean; tha `enabled` a' cumail smachd air a bheil an neach-èisteachd air a chomasachadh, agus tha `plain_listen` a' rèiteachadh an t-seòlaidh èisteachd teacsa-shìmplidh.
- `valkey.inline_value_max_byte`: An meud as motha airson luachan a chur a-steach air an loidhne; thèid luachan a tha a' dol thairis air a' chrìoch seo don t-slighe phìosach.

## Sgaoilidhean Ro-chruinnichte agus Togail Thar-àrd-ùrlair

Nuair a thèid tag `pg-v*` a phutadh, bidh an t-sruth-obrach a' togail phacaidean sgaoilidh gu co-aideach airson sia targaidean thar Linux, macOS, agus Windows (MSVC) ann an soitheach Linux (`anydb.pg-<os>-<arch>.tar.zst` agus `SHA256SUMS.txt`) agus ga fhoillseachadh gu GitHub Releases.

Am pròiseas ionadail airson togail tiorma, dearbhadh, agus sgaoileadh le aon bhriog:

```bash
# Tar-chruinnich agus dearbhaich na targaidean gu lèir gu h-ionadail le Docker (a' cleachdadh an stòr sgàthan ci/env/local.env mar àbhaist)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Ro-sheall no cuir an gnìomh sgaoileadh le aon bhriog (ùraich VERSION, dèan commit, cuir tag, agus put gu GitHub tro SSH)
./dist.js --dry-run
./dist.js
```

Airson caochladairean àrainneachd sreathaichte (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), ùrachaidhean ìomhaigh clàraichte, agus sgrìobhainnean sgriobt na sruth-obrach, faic [Sgaoileadh Thar-àrd-ùrlair agus Integrachadh Leantainneach](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Airson toraidhean deuchainn cuideim coileanaidh agus coimeis, faic [bench](https://atomgit.com/anydb/bench).
