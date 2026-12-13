# AnyDB

Is e stòradair dàta sgaoilteach iom-phròtacail a th' ann an AnyDB a chaidh sgrìobhadh gu tur ann an Rust, air a thogail air stòradh euchd-luach [TiKV](https://github.com/tikv/tikv) agus sgèileadh gun ghèar gach niuceil, le co-choireachd bhunaiteach airson ceithir phròtacalan: PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) agus Valkey(Redis).

Cuimsichear e iomairtean pròtacalan air bunait aon-ghnè stòraidh sgaoilteach, ioma-thunais is tomhas, gus seirbheisean eileair a sheachnadh airson innleadairean eadar-dhealaichte; a bharrachd air sin, thathar a' taic ri leudachadh trasnach glan fo ìre deichean milleanan is ri cumail ceanglachdan an-asgaidh aig ìre millean.

Anns an aghaidh a bhith a' ruith mar phrìomh-stòradair neo-eisimeileach, faodaidh AnyDB cuideachd a bhith air a chur ann an dòigh dhìreach mar stòradair loidsidh airson prìomh-stòradairean PostgreSQL(PG), MariaDB(MySQL), Oracle, Valkey(Redis) a tha ann mu thràth, airson cùl-stòcadh còmhla, sgaradh anailis a-mhàin-luchdachail is gluaiseadh ceum-air-cheum.

## Taic phròtacalan

Tha gach pròtacal cunnasach air an taobh-seirbheis, faodar a ghearradh a rèit a' chùis tro sgathadh feartan Cargo; tha gach pròtacal a' faire air pòran neo-eisimeileach, agus tha Keyspace pearsanta air an sgaradh le ro-mhullach fa leth air a dhèanamh sùbailte, agus mar sin faodaidh aon chruinneachadh TiKV iomairtean AnyDB a ghlèidheadh gun mheasgachadh.

| Pròtacal | Pòran cunnasach | Sgathadair feart | Raon co-choireachd is cothlachadh |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Pròtacal PostgreSQL 19 agus cothlachadh loidsidheach dà-thaobhach `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Pròtacal MariaDB 11.8 agus cothlachadh Binlog dà-thaobhach |
| Oracle(IvorySQL) | `1521` | `oracle` | Ciall [IvorySQL](https://github.com/IvorySQL/IvorySQL), pròtacal TNS is sruth atharrachaidhean loidsidheach |
| Valkey(Redis) | `6379` | `valkey` | Pròtacal Valkey 9.2 (RESP2 cunnasach, taic ri `HELLO 3` gus RESP3 a chur an sàs), Lua 5.1/Function (RESP2 cunnasach, taic ri `setresp(3)` airson RESP3) agus cothlachadh `PSYNC2`/AOF |

Tha deuchainnean aisg-thomhas bho thàth gu tachd airson co-choireachd pròiseis bunasach, tagraidhean fosgailte-fuine is innealan seirbheise aig [compat](https://atomgit.com/anydb/compat).

## Stòradair loidsidh is cùl-stòcadh còmhla

Le sruthan cothlachaidh bhunaiteach gach pròtacal, faodaidh AnyDB dàta a chur an cothrom mar stòradair loidsidh gun atharrachadh a' phrìomh-stòraidhear no còd nan tagraidhean a tha ann mu thràth:

- Cùl-stòcadh còmhla: sruthadh atharrachaidhean bhon phrìomh-stòradair eadar-taighean, stòradh corporra ann an aon chruinneachadh TiKV.
- Sgaradh a-mhàin-luchdachail is taigheadas: ghabhail air iarrtasan a-mhàin-luchdachail bhunait, tasglaidh staitistig is tarraing cùl-stòraidh, a' lughdachadh cuideam air an t-prìomh-stòradair.
- Dìon dà-thaobhach an aghaidh lùb is sgioblachd glan: bho chomharran tùis an t-seirbheis gus cothlachadh lùb a sheachnadh, taic ri coimeas dà-sgrìobhadh is feachd-glacadh rè gluasad.

## Ioma-thunais is riaghladh

- Sgaradh tunais is stòraidhear: taic ri aithnidhean tunais ìre `u64` agus aithnidhean stòraidhear ìre `u64`; chan eil tunais an-asgaidh a' cleachdadh ach mu 1 KB meata-dhàta, gun sgàileadh snàithlidh no Roimn fhalach.
- Sgèileadh ceanglachdan is gealladh: stèidhichte air [hio](https://crates.io/crates/hio), ceangal gach niuceil is cuilbhear eachdraidh lìonraidh gun ghèar, faodaidh staid cheanglachdan an-asgaidh a bhith air a ghealladh agus air a chur an stàidhe gus ìre cuimhne a smachdachadh.
- Rialachd àrd-ùine ceithir-ìre: bho na ceithir ìrean - tunais, stòraidhear, neach-cleachdaidh, seisean - ghabhail an luach as lugha neo-nolach mar ùine as àirde, smachd aon-ghnè air iarrtasan slaodach is seirbheisean fada.
- Geàrr-bhristeadh cleachdaidh: staitistig bho sheirbheise gu fìor-ùine a rèit tunais, stòraidhear, neach-cleachdaidh - leughaidh, sgrìobhadh, àireamhachadh is stòradh - airson siostam farpais ioma-thunais a thogail.

## Innealan mòra is roinneadh facal Sionaiseach

- Stòradh innealan ìre-milleanan: fo Valkey(Redis), tha Hash, Set, ZSet, List, Stream, Bitmap air an sgaradh le fo-euchdan dealbhichte agus air an cur ann an TiKV; sguabadh innealan mòra air a dhèanamh le atharrachadh dealbh còmhla le glanadh cùl-taobh asaintach, is còigeadh blocaichte air a ghluasad le sruth atharrachaidhean is fios eadar-niuceal.
- Roinneadh facal Sionaiseach is lorg lèirsinneach: tha lorg lèirsinneach SQL agus lorg Valkey a' roinn roinneadh facal [mcut](https://crates.io/crates/mcut) Sionaiseach agus ath-bhriseadh [lexf](https://crates.io/crates/lexf) gus innleadaire air ais-thomhas a thogail.

## Cruth mòduilean

| Taghadh | Eòlas |
| --- | --- |
| `core/` | Seòrsaichean neo-phròtacail, coding àireamh, searialachadh tuilean is luachachadh seallaidhean beactairichte |
| `codec/` | Coding dà-dhàta is innealan ginealach còd |
| `kv/` | Sruth gRPC TiKV, smachd srutha, cleachdadh Keyspace is co-aghaidh seirbheise |
| `engine/` | Meata-dhàta taghaid, AutoID, innleadairean, stòradh seirbheise, DDL air-loidhne, roinnidh is lorg lèirsinneach |
| `pg/` | Pròtacal sreinge PostgreSQL, ceangal lìonraidh, SPI, cothlachadh loidsidheach is taobh-seirbheis |
| `sql/` | Parsadh SQL, optimalair, dealbh a' phlanaichean cusaideach, seallaidhean siostam, cànain phròiseis is glacadair |
| `plugin/` | Leudachadh eilean a-staigh is co-choireachd PG C ABI |
| `app/` | Ruith-fadainn a-staigh, smachd seirbheis is innealan loidhne-òrduigh |
| `tests/` | Deuchainnean co-choireachd bhunait is cùisean dearbhadh bho thàth gu tachd |

## Tòiseachadh luath nan coimeasgaidhean

Clonaich an stòras neo-eisimeileach [stòras sgaoilidh coimeasgaidh AnyDB](https://github.com/anydb-run/docker) gus clàr-taisbeanaidh deuchainn no àrainneachd leasachaidh ionadail le consol a-staigh fheuchainn le aon chliog:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clàr-taisbeanaidh deuchainn as lugha (le dàta seasmhach air a shuidheachadh aig ./data/pd agus ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# No tòisich àrainneachd leasachaidh ionadail le aon chliog aig a bheil consol pgAdmin gun fhacal-faire
cd dev && ./up.js
```

Air lìonraidhean ann an Sìona, faodar an seòladh AtomGit `https://atomgit.com/anydb/docker.git` a chleachdadh an àite; airson tuilleadh fiosrachaidh mu chur-rèiteachaidhean agus paramadairean, faic [docker](https://atomgit.com/anydb/docker).

## Togail is ruith

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Tha foillseachadh cunntais ann an cruth [NestedText](https://nestedtext.org/) (air a phars le [serde_nt](https://crates.io/crates/serde_nt)):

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

- `keyspaces`: Ainm Keyspace API v2.
- `auto_create_keyspaces`: A bheil Keyspace air a chruthachadh gu fèin-ghnè tro PD nuair a tha e a dhìth.
- `worker_core_cnt`: Àireamh niucealan-obrach, leis gu bheil 1 niuceal bun-structair air a sgaoileadh gu fèin-ghnè airson CDC is GC.
- `plain_listen`: Seòladh faire seirbheis falamh.
- `admin_listen`: Seòladh faire seirbheis is mion-mheasdan.
- `default_tenant_timeout`: Modail àrd-ùine cunnasach do thunais ùr (miliconaid, `0` a' ciallachadh gun mhorag).
- `tls_mode`: Modail tèarainteachd gluasad, taic ri `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: Liosta seòlaidhean nod PD air an sgaradh le comharran.

Faodar mion-mheasdan is coimeasan bruthaidh feabhas a lorg aig [bench](https://atomgit.com/anydb/bench).
