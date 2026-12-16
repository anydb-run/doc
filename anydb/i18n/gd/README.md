# AnyDB

Is e stòr-dàta sgaoilte, ioma-phròtacal a th' ann an AnyDB, air a sgrìobhadh gu tur ann an Rust. Air a thogail air stòr luach-iuchair [TiKV](https://github.com/tikv/tikv) agus air ro-innse obrach gun ghlas gach cridhe, tha e an-dràsta a' toirt seachad PostgreSQL (PG) agus Valkey (Redis) mar phrìomh-shreath, fhad 's a tha e a' neartachadh gu leantainneach an bhunait cho-roinnte airson eagrachadh, catalog, tarraingean, clàran-innse agus cruinneachadh-meadhair. Tha gnìomhaireachdan agus deuchainnean MariaDB (MySQL) agus Oracle (IvorySQL) fhathast ann, ach tha iad air an cur à gnìomh mar bhunaiteach agus air an gluasad chun t-sreath-obrach.

Tha e a' co-aonadh grunn phròtacalan air aon bhunait stòraidh sgaoilte, ioma-theantachd agus tomhais, a' toirt air falbh an fheum air cruinneachaidhean fa leth a chumail airson eintiseanan eadar-dhealaichte. Tha e cuideachd a' toirt taic do leudachadh còmhnard rèidh suas gu sgèile de dheichean de mhilleanan, agus faodaidh e milleanan de cheanglaichean in-neis a chumail.

A bharrachd air a bhith a' ruith mar phrìomh stòr-dàta neo-eisimeileach, faodar AnyDB a cheangal gu dìreach mar leth-bhreac de phrìomh stòr-dàta PostgreSQL (PG) no Valkey (Redis) a th' ann mar-thà airson cùl-taic air làrach eile, fuasgladh anailiseach aotrom-ghleocaidh, agus gluasad mean-fhàsach. Tha na comasan sin fhèin airson MariaDB agus Oracle fhathast air an t-sreath-obrach.

## Taic Phròtacalan

Tha PostgreSQL agus Valkey air an comasachadh air an frithealaiche mar bhunaiteach, agus faodar an gearradh gu roghnach le bratan feart Cargo. Chan eil MariaDB agus Oracle am pàirt den t-seata feart bunaiteach, agus feumar taghadh soilleir. Tha gach pròtacal a' èisteachd air port fa leth agus a' sgaradh a Keyspace fhèin le ro-ràdh so-atharrachadh, a' cur an comas aon chruinneachadh TiKV a chumail iomadh suidheachadh AnyDB gun eadar-theachd.

| Pròtacal | Port Bunaiteach | Brat Feart | Staid Bhunaiteach | Raon Co-chòrdalachd agus Ath-riochdachaidh |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Comasach | Pròtacal PostgreSQL 19 agus ath-riochdachadh loidsigeach dà-shligheach tro `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Comasach | Pròtacal Valkey 9.2 (RESP2 mar bhunaiteach, le ùrachadh gu RESP3 tro `HELLO 3`), Lua 5.1/Gnìomh (RESP2 mar bhunaiteach, le RESP3 air a chomasachadh tro `setresp(3)`), agus ath-riochdachadh `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Mì-chomasach, sreath-obrach | Pròtacal MariaDB 11.8 agus ath-riochdachadh Binlog dà-shligheach |
| Oracle(IvorySQL) | `1521` | `oracle` | Mì-chomasach, sreath-obrach | Semasachd stèidhichte air [IvorySQL](https://github.com/IvorySQL/IvorySQL), pròtacal TNS, agus sruthan-atharrachaidh loidsigeach |

Tha deuchainnean ais-tharraing deireadh-ri-deireadh ann a bhios a' còmhdach co-chòrdalachd phrìomh-shreath-obrach le aplacaidean stòr fosgailte agus innealan riaghlaidh, ri fhaighinn ann an [compat](https://atomgit.com/anydb/compat).

## Leath-bhreacan agus Cùl-taic air Làrach Eile

Le bhith a’ gabhail a-steach sruth ath-dhèanamh tùsail gach pròtacail, faodaidh AnyDB dàta a cho-òrdanachadh mar leth-dhaoine gun na prìomh bhunait-dàta no an còd aplacaid a th’ ann mar-thà atharrachadh:

- Dìon sàbhaill air falbh: fo-sgrìobh ri atharrachaidhean bho phrìomh stòr sairbheisach thar ionadan-dàta agus glèidh iad gu meadhanach san aon chluain TiKV.
- Sgaradh luchd leughaidh-mhàin agus aithisgean: làimhsich ceistean gnìomhachais leughaidh-mhàin, às-tharraingean staitistigeil agus tarraingean dìon gus an luchd air a’ phrìomh stòr thùsail a lùghdachadh.
- Casg cearcall dà-thaobhach agus gluasad ceum air cheum: cleachd sònrachaidhean tùs ghnìomhachd gus cearcallan ath-dhèanamh a chasg, le taic airson coimeasan sgrìobhaidh dùbailte agus cleachdaidhean gluaisaidh rè iomlaid.

## Ioma-thaigheadais agus Riaghladh

- Sgarradh eagrachaidh agus bunas-dàta: tha e a’ toirt taic do shònrachaidhean eagrachaidh `u64` agus sònrachaidhean bunas-dàta `u64`. Chan eil eagrachadh fuasgailte ach mu 1 KB de mheata-dàta a chleachdadh, agus cha tèid snàithleanan sònraichte no Roinnean falamh a thoirt dha.
- Còrdadh ceangail agus tiormachadh: tha e a’ cur an gnìomh ceangal gach cridhe agus cearcallan tachartasan lìonraidh gun ghlas le [hio](https://crates.io/crates/hio). Faodar staid cheangail fhuasgailte a thiormachadh agus a chur gu fuasgladh gus an ìre as ìsle de chùimhne a chumail fo smachd.
- Riaghladh cuingealachaidh-àm ann ceithir ìrean: thèid an luach as lugha nach eil na neoni thar ìrean an eagrachaidh, a’ bhunas-dàta, an neach-cleachdaidh agus an seisein a chleachdadh mar chuingealachadh-àm, a’ toirt seachad cuingeachaidhean co-ionann air ceistean slaodach agus ghnìomhachdan fada.
- Tomhas cleachdaidh agus roinn chosgaisean: tha e a’ toirt seachad staitistig fìor-ùine air leughaidhean agus sgrìobhaidhean, coimpiutaireachd agus cleachdadh stòraidh a rèir eagrachaidh, bunas-dàta agus neach-cleachdaidh, a’ dèanamh e furasta siostam cunntachaidh ioma-eagrachaidh a thogail.

## Cuthagan sgèile mhòir agus sgaradh faclan Sìneach

- Stòradh airson ceudan de mhilleanan de chuthagan: tha cuthagan Hash, Set, ZSet, List, Stream agus Bitmap ann an Valkey (Redis) air an roinn na fo-chiùban le dreach agus air an stòradh ann an TiKV. Thèid cuthagan mòra a sguabadh às tro atharrachadh dreach còmhla ri glanadh cùl-raoin neo-riaghailteach, agus thèid dùsgadh airson sreathan-bacadh a stiùireadh le sruthan atharrachaidh agus fiosan eadar-chridhe.
- Sgaradh faclan Sìneach agus lorg teacsa-iomlan: tha lorg teacsa-iomlan SQL agus Valkey Search a’ cleachdadh [mcut](https://crates.io/crates/mcut) airson sgaradh faclan Sìneach agus [lexf](https://crates.io/crates/lexf) airson gnàthachadh cruth-facail gus clàran-taice inbheartach a thogail.

## Mapa-rathaid: MariaDB agus Oracle

Tha raon lìbhrigidh a chì an neach-cleachdaidh airson a' cheum seo a' gabhail a-steach PostgreSQL, Valkey, agus an t-ìre bhunaiteach cho-roinnte. Bidh suitean pròtacail, dualchainnt, sealladh-siostaim, ath-riochdachadh, agus co-chòrdalachd MariaDB is Oracle fhathast san stòr agus aig geata an ath-riochdachaidh, ach chan eil iad nam pàirt den sgaoileadh àbhaisteach:

- Tha feartan Cargo àbhaisteach `app/srv` agus `app/embed` a' gabhail a-steach dìreach `pg`, `valkey`, `builtin_all`, agus `pg_abi`; gus MariaDB no Oracle a thogail, feumar am feart soilleir `mariadb` no `oracle`.
- Ann an rèiteachaidhean co-dhlùthaidh agus leasachaidh ionadail, tha `mariadb.enabled` agus `oracle.enabled` air an suidheachadh gu `false` mar àbhaist; faodaidh rèiteachaidhean eadar-ghnìomhachaidh sònraichte an cur an gnìomh a-rithist.
- Tha na cairtean-obrach aca fo `issue/next/`, air am buidhneachadh a rèir suite co-chòrdalachd, rianachd, ath-riochdachadh, aplacaidean co-shìnte, agus coileanadh. Chan eil an loidhne phrìomhail làithreach a' sianaladh slighean co-shìnte dhaibh.
- `./test.sh` agus `./sh/clippy.sh` a' cur `--all-features` an cleachdadh fhathast, agus mar sin tha na deuchainnean a th' ann mar-thà airson an dà innleadair fhathast nan geata gun ath-riochdachadh seach mar amas gabhail ri làithreach.

Gus an cur an gnìomh a-rithist, feumar an t-earrann P0/P1 aig PostgreSQL, Valkey, agus an t-ìre bhunaiteach cho-roinnte a ghlanadh, co-dhiù aon slighe gabhail ri deuchainn a ghabhas ath-riochdachadh bho fhìor aplacaid a thoirt seachad, agus dearbhadh nach gabh iad thairis air slighean co-roinnte nan coileanaiche no nam pròtacal a-rithist.

## Structar nan Modalan

| Dìreachaidh | Dleastanasan |
| --- | --- |
| `core/` | Seòrsaichean neo-eisimeileach bho phròtacal, còdachadh aritmeetigeach, sèirialachadh tupail, agus measadh abairtean vectarach |
| `codec/` | Innealan còdachaidh binèireach agus gineadh còd |
| `kv/` | Sreath còmhdhail gRPC TiKV, smachd-srutha, làimhseadairean Keyspace, agus co-òrdanachadh gnothaichean |
| `engine/` | Mèta-dàta cataloig, AutoID, clàran-amais, stòras gnothaicheach, DDL air-loidhne, roinneadh, agus lorg teacsa-iomlan |
| `pg/` | Pròtacal uèir PostgreSQL, sruth-a-steach lìonraidh, SPI, ath-riochdachadh loidsigeach, agus frithealaiche |
| `sql/` | Parseadh SQL, leasachadair, gineadh phlanaichean coileanaidh, seallaidhean siostaim, cànanan modh-obrach, agus brosnachaidhean |
| `plugin/` | Plugsan leudachaidh togte agus atharrachaidhean co-chòrdalachd C ABI PG |
| `app/` | Ruitheadh togte, daemhan seirbheis, agus innealan loidhne-àithne |
| `tests/` | Measaidhean co-chòrdalachd bhunaiteach agus cùisean-deuchainn dearbhaidh bho cheann gu ceann |

## Tòiseachadh Luath le Co-dhlùthaidhean

Clonaich an stòr neo-eisimeileach [stòr sgiobadh co-dhlùthaidh AnyDB](https://github.com/anydb-run/docker) gus clàr-deuchainn no àrainneachd leasachaidh ionadail a chur air bhog le consol togte ann an aon bhriogadh:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clàr-cruinneachaidh bunaiteach as lugha (le dàta air a shàbhaladh aig ./data/pd agus ./data/tikv)
./up.js

# No cuir air bhog an àrainneachd leasachaidh ionadail aon-bhriogha le console pgAdmin 4 agus phpMyAdmin gun fhacal-faire
./dev.js
```

Airson lìonraidhean ann am prìomh-thìr Shìona, faodaidh tu an URL AtomGit `https://atomgit.com/anydb/docker.git` a chleachdadh an àite sin; faic [docker](https://atomgit.com/anydb/docker) airson barrachd fiosrachaidh mu roghainnean rèiteachaidh agus paramadairean.

## A' Togail is A' Rùin

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Tha na faidhlichean rèiteachaidh a' cleachdadh cruth [NestedText](https://nestedtext.org/) agus thathar gan mìneachadh le [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace`: ainm Keyspace API v2.
- `auto_create_keyspace`: a bheil an Keyspace air a chruthachadh gu fèin-obrachail tro PD ma tha e a dhìth.
- `worker_core_cnt`: àireamh nan cridhe obraca. Thèid cridhe bun-structar a bharrachd a ghearradh a-mach gu fèin-obrachail airson CDC agus GC.
- `plain_listen`: seòladh èisteachd airson seirbheisean teacsa lom.
- `admin_listen`: seòladh èisteachd airson eadar-aghaidh rianachd agus tomhasan sgrùdaidh.
- `default_org_timeout`: teòthachd-ùine àbhaisteach airson eagrachaidhean ùra a chreutachadh, ann am millisecondan (`0` a' ciallachadh gun chrìoch).
- `tls_mode`: modh tèarainteachd còmhdhail; tha e a' toirt taic do `disabled`, `allow`, agus `require`.
- `tikv.pd_endpoint_li`: liosta de sheòlaidhean nòdan PD air a sgaradh le coma.

Faic [bench](https://atomgit.com/anydb/bench) airson deuchainnean cuideim coileanaidh agus toraidhean coimeasach.
