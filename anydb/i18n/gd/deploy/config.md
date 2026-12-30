# Tagairt failean cùrsa

Bidh AnyDB a' cleachdadh cùrsa sreathach [NestedText](https://nestedtext.org/) (`.nt`); thèid gach raon a dhearbhadh ann an modh teann nuair a thòisicheas, agus bidh mearatanntan scrìobhaidh no raonan neo-aithnichte a' dionadh an tòiseachaidh gu dìreach.

'S e am prìomhachas pàirseadh sreath cùrsa a leanas: `--conf-dir` air an loidhna-taighe > caochladair àrainneachd `ANYDB_CONF_DIR` > slighe àbhaisteach `/etc/anydb`.

Tha `node.nt` sa sheòmar mar fhaidhle riatanach; cuir na failean `.nt` eile a-steach a rèir feum airson an dreuchd fhreagarrach a ghineadh, no sgrìobh `enabled: false` sa fhaidhle gu dearbh airson a dhùnadh.

## Riatanach: node.nt

Mìnicheas `node.nt`: comharradh nòid, seòlaidhean nasgail, àireamh niùclas, tèarainteachd a' ghluasad, topalois a' cho-thuigheachd, agus paramadairean co-roinnte a' rianachd.

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 127.0.0.1:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

Ratonan cumanta aig ìre shuas:

- `node_id`: comharradh uile-àirde nòid sa chlaistear; tha `anydbd` a' iarraidh slàn-àireamh neo-àicheil, gabhaidh `anydb-compactd` teacsa neo-fholaidh cuideachd.
- `worker_core_cnt`: àireamh niùclasan obrach.
- `pin_cpu_li`: roghnach, liosta ceangail niùclas CPU air sgar le com (m.e. `"1,2,3,4"`).
- `data_dir`: seòmar slighe stòraidh dàta is meata-dhàta ionadail.
- `keyspace_prefix`: roimh-rùin eadar-ghnèithe aon-ùine airson gach einnsean.
- `admin_listen`: seòladh nasgail HTTP airson rianachd is deuchainnean, a' toirt seachad `/livez`, `/healthz`, `/metrics` is eadar-aghaidhean rianachd; ann an àrainneachd ginealachaidh, tha e air a mholadh seòlaidh LAN no ionadail a cheangal.
- `admin_uds`: slighe Unix socket ionadail airson rianachd (airson àrdaich is buaidh-thaghadh).
- `node_key`: slighe faidhle euchail sgrìobhaidh HMAC nòid.
- `uds_dir`: seòmar Unix socketan protocol ionadail.
- `peer_listen`: seòladh nasgail prìomh QUIC eadar-nòid.
- `peer_listen_li`: roghnach, liosta seòlaidhean nasgail eadar-nòid a bharrachd (chan urrainn a bhith foloid no duplichte).
- `advertise_endpoint_li`: liosta cinn-uisge ioma-phlèana aig an n-òid seo (bidh gach aon a' taic `addr`, roghnach `net_class` a ghabh `private` no `public`, roghnach `planes` a ghabh `control` / `data` / `bulk` / `all`, roghnach `nic_group`, roghnach `weight` le àbhaist `100`); `endpoint_li` na h-ainm-eile seann-bhdh, chan urrainn dhaibh a bhith a' bualadh a chèile.
- `peer_endpoint_li`: teacsa seòlaidhean aghaidh-ghnàth claistear air sgar le com.
- `shutdown_grace_ms`: uinneag feachd dronnachd gràis nuair a dhùineas (mìle-deugain).
- `kv_enabled`: a' smachd gu dearbh an eil an dreuchd KV air a chur an gnìomh nuair nach tèid `--roles` a phas.
- `consensus_enabled`: a' smachd gu dearbh an eil an dreuchd cho-thuigheachd air a chur an gnìomh nuair nach tèid `--roles` a phas.
- `kv_peer_li`: liosta seòlaidhean aghaidh-ghnàth KV airson stiùradh eadar-nòid.
- `obj_peer_li`: liosta seòlaidhean aghaidh-ghnàth stòraidh object airson stiùradh eadar-nòid.

Ratonan tèarainteachd a' ghluasad `tls` (faodaidh gach moduil protocol a thomhas is a chur thairb air sgeul):

- `tls.mode`: ìre TLS, luachan `disabled`, `allow` no `require`; `tls_mode` aig ìre shuas na h-ainm-eile, chan urrainn dhaibh a bhith a' bualadh a chèile.
- `tls.cert`: slighe faidhle sèine teisteanais PEM; `tls_cert` aig ìre shuas na h-ainm-eile.
- `tls.key`: slighe faidhle euchail phrìobhaideach PEM; `tls_key` aig ìre shuas na h-ainm-eile.
- `tls.peer_ca_cert`: slighe faidhle CA airson sèine teisteanais a dhearbhadh, airson TLS dà-thaobhach QUIC eadar-nòid.
- `tls.peer_cert`: slighe faidhle sèine teisteanais airson co-chomharbhaich eadar-nòid.
- `tls.peer_key`: slighe faidhle euchail phrìobhaideach airson co-chomharbhaich eadar-nòid.
- Feumaidh na triùr raon `peer_*` a bhith air an suìmh gu coimeasach no air an fhalach gu coimeasach, chan eil e ceadaichte raon aon no fosgailt; nuair a tha cinn-uisge cheadaichte le barrachd phoblach ann agus dearbhadh air a chur an gnìomh, is e an triùr uile riatanach.

Fo-ràta co-thuigheachd is roinneadh `consensus`:

- `cluster_id`: comharradh uile-àirde neo-neoni claistear.
- `seed_li`: liosta seòlaidhean nòid-sìol airson tòiseachadh no ruigh a' chlaistear.
- `witness_li`: liosta seòlaidhean nòid-fianais (`node_id@ip:port` no `ip:port`).
- `consensus_peer_li`: liosta ballachan co-thuigheachd (`node_id@ip:port`).
- `learner`: an eil a' tòiseachadh mar fhogharra neo-votoir.
- `lease_ttl_ms`: ùine dligheach dhaingneachd prìomh nòid (mìle-deugain).
- `heartbeat_ms`: eadar-àm cridhe-chothlamhaich (mìle-deugain).
- `election_timeout_ms`: àm-timcheall taghaidh (mìle-deugain).
- `shard_count`: àireamh roinnean aig ùine àrdaichaidh.
- `init_shard_li`: liosta àireamhan roinnean a thathar a' cumail gu dearbh nuair a thòisicheas.

Fo-ràtanan roghnach eile airson rianachd:

- `storage`: a' gabhail a-steach `data_dir` is `peer_endpoint_li` air sgar le com.
- `autoid`: dèanamh nas fhaide càchaidh àireamhan-fèin-innleachdaichte, a' gabhail a-steach `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: leasachd is poileasaidh glèidhteachais, a' gabhail a-steach `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Stòradh object: obj.nt

Mìnicheas slighean NVMe fiosaigeach ionadail, linn-stòraidh còd-cùrsa tùsail, is seòlaidhean nòid object air falbh.

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
    weight: 100
    tier: standard
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

Mìneachadh raon:

- `enabled`: an eil an dreuchd stòraidh object air a chur an gnìomh, ma tha an faidhle ann is e `true` an àbhaist.
- `nvme_li`: liosta seòmaran NVMe fiosaigeach ionadail no innealan bloca-talaimh, bidh gach aon a' gabhail a-steach riatanach `path`, is roghnach `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` is `ec_m` feumaidh a bhith air an lìonadh pò-ann-pò no air an fhalach gu coimeasach; ma thèid an cur thairb, thèid paramadairean geoimeatraidh a' chiad linn-stòraidh a thomhas).
- `pool_li`: liosta linn-stòraidh tùsail, chan urrainn do dh'ainm linn a bhith foloid no duplichte, bidh gach aon a' gabhail a-steach:
  - `name`: ainm linn stòraidh.
  - `ec`: còd-cùrsa co-mhìne `K+M` (`K >= 1`, sgrìobhadh dìreach aon-mhacairg `1+0`); feumar gu `K + M <= 32` gu àbhaisteach.
  - `allow_wide_ec`: an eil còd-cùrsa farsaing le barrachd air 32 roinn air a cheadachadh (as motha `K + M <= 255`).
  - `stripe_byte`: àireamh bhiotean anns an aonad streaip, feumaidh a bhith nas motha na `0`, stàrlach `65536`.
  - `weight`: cuideam suidheachaidh sgrìobhaidh, feumaidh a bhith nas motha na `0`, stàrlach `100`.
  - `tier`: comharra sreath-stòraidh, chan urrainn a bhith falamh, stàrlach `standard`.
- `obj_peer_li`: liosta seòlaidhean nodan stòraidh-òbairt fad-chruinne, a bharrachd.

## Pròtacal PostgreSQL: pg.nt

Cuir an comas ùine pròtacal-lìne PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Mìneachadh raon:

- `enabled`: a bheil am gateway PostgreSQL air a chur an comas, stàrlach `true` nuair a tha am faile ann.
- `plain_listen`: seòladh ùine TCP fìor.
- `tls_listen`: seòladh ùine TLS neo-eisimeileach; às dèidh suidheachadh, feumaidh modh TLS dearbhail a bhith `allow` no `require` còmhla ri `cert` is `key`.
- `uds_dir`: stiùireadh Unix socket a chuireas an àite `node.nt`.
- `tls`: earrainn TLS neo-eisimeileach a chuireas an àite, le seòrsa stàrlach air a bheachdach bho `tls` ann an `node.nt`.
- `default_org_timeout`: àirde as motha stàrlach cùite na seantans (milimeadag).

## Gateway stòraidh-òbairt S3: s3.nt

Cuir an comas gateway HTTP stòraidh-òbairt a tha co-chòrdail ri S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Mìneachadh raon:

- `enabled`: a bheil am gateway S3 air a chur an comas, stàrlach `true` nuair a tha am faile ann.
- `listen`: seòladh ùine HTTP S3 (alaism ri `plain_listen`, chan fhaodar a bhith a' bhriseadh nuair a tha iad stèidhichte còmhla).
- `plain_listen`: seòladh ùine fìor soilleir.
- `virtual_host_domain_li`: liosta ainm-ràimh ann am modh eòlas-fiosrachaidh, chan urrainn don ghteama a-staig an-dràsta barrachd is 1 ainm-ràimh neo-fhala a sheirbheis.

Tha na raonnan gu h-ìosal air an sgrìobhadh ann an mìneachadh seòrsa suidhichidh, ach chan eil am gateway S3 a-staig an-dràsta a' taic; ma thèid luach neo-fhala a lìonadh aig tòir, bidh e air a dhiùrradh: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (le fo-earrannan a gheibh `name`, `pool`, `ec`, `allow_wide_ec`).

## Dùmhlachadh cùl-raon: compact.nt

Cuir an comas seòrsa gun staid airson meirg LSM anns a' chùl-raon is ais-ghabhail fhaidhnean sgaoilte.

```nt
enabled: true
work_dir: /var/lib/anydb/compact
poll_ms: 1000
heartbeat_ms: 2000
lease_timeout_ms: 10000
gc_grace_ms: 60000
max_job_cnt: 4
bottommost_level: 6
```

Mìneachadh raon:

- `enabled`: a bheil an seòrsa dùmhlachaidh air a chur an comas, stàrlach `true` nuair a tha am faile ann.
- `work_dir`: roghnach, stiùireadh eadar-ghnàthach aithghearrachaidh dùmhlachaidh ionadail (chan urrainn a bhith falamh nuair a tha e air a lìonadh).
- `poll_ms`: eadar-ama earrann-dhualchais (milimeadag), feumaidh a bhith nas motha na `0`, stàrlach `1000`.
- `heartbeat_ms`: eadar-ama cridhe-beatha còrr (milimeadag), feumaidh a bhith nas motha na `0`, stàrlach `2000`.
- `lease_timeout_ms`: ùine cùite còrr (milimeadag), feumaidh a bhith gu dearbh nas motha na `heartbeat_ms`, stàrlach `10000`.
- `gc_grace_ms`: ùine seasmhach tèarainteach airson a bhith a' gabhail ais SST dùisgte (milimeadag), feumaidh a bhith nas motha na `0`, stàrlach `60000`.
- `max_job_cnt`: àireamh dhubhailtean dùmhlachaidh co-obraich as motha ann an aon chuairt, feumaidh a bhith nas motha na `0`, stàrlach `4`.
- `bottommost_level`: ìre LSM as ìsle mar bhun-sgrìobhadh dùmhlachaidh, feumaidh a bhith nas motha na `0`, stàrlach `6`.

## Runtime gnìomh gun fhrithealach: worker.nt

Stèidhich slata gineis airson seallaidhean sgaraidh gnìomhan gun fhrithealach.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Mìneachadh raon:

- `enabled`: a bheil an runtime gnìomh gun fhrithealach air a chur an comas, stàrlach `true` nuair a tha am faile ann.
- `max_workers`: àireamh seallaidhean co-obraich as motha gach niùclas, feumaidh a bhith nas motha na `0`, stàrlach `8`.
- `mem_limit_mb`: àirde as motha cuimhne gach sealladh (MiB), feumaidh a bhith nas motha na `0`, stàrlach `64`.
- `timeout_ms`: àirde as motha cùite gach aon-runn (milimeadag), feumaidh a bhith nas motha na `0`, stàrlach `30000`.

## Dail gnothach: cron.nt

Stèidhich paramadairean cearcall seòrsaidh dail sgaoilte.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Mìneachadh raon:

- `enabled`: a bheil an seòrsaiche dail air a chur an comas, stàrlach `true` nuair a tha am faile ann.
- `tick_ms`: seòladh sgeul sgrùdaidh cearcall seòrsaidh (milimeadag), feumaidh a bhith nas motha na `0`, stàrlach `1000`.
- `max_concurrent`: àireamh dail ghoirteachaidh co-obraich as motha gach sealladh, feumaidh a bhith nas motha na `0`, stàrlach `16`.

## Mìneachadh ainm-ràimh àrd-ràinig: dns.nt

Cuir an comas seirbheis mìneachaidh ainm-ràimh UDP/TCP àrd-ràinig a-staig.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Mìneachadh raon:

- `enabled`: a bheil seirbheis mìneachaidh ainm-ràimh air a cur an comas, stàrlach `true` nuair a tha am faile ann.
- `listen_addr`: seòladh ùine IP.
- `listen_port`: port ùine.
- `max_udp_payload`: àireamh bhiotean luchd-làimhseachaidh UDP as motha.
- `rrl_per_sec`: cuingealastar astair freagairt (gach diogan).
- `cache_max_byte`: àirde as motha cuimhne cùite (bhiotagan).
- `soa_mname`: ainm prìomh-ghnìomhaiche fàisne SOA.
- `soa_rname`: ainm-ràimh post-d an neach-lanaidh SOA.
- `soa_serial`: àireamh sreath SOA.
- `soa_refresh`: eadar-ama ùrachadh SOA (diogan).
- `soa_retry`: eadar-ama atharrach SOA (diogan).
- `soa_expire`: ùine cùite SOA (diogan).
- `soa_minimum`: ùine-beatha as lugha cùite dhiùidhe SOA (diogan).
- `root_base`: ro-ràdh bun-staidh raon-freumh.

## Seirbheis post-d: mail.nt

Cuir an comas eadar-aghaidh HTTP airson cur a-steach, cur a-mach is cur air adhart.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Mìneachadh raon:

- `enabled`: a bheil seirbheis post-d air a cur an comas, stàrlach `true` nuair a tha am faile ann.
- `hostname`: ainm-còrr post-d a tha a' nochdadh don taobh a-muigh.
- `port_li`: port ùine, a' gabhail a-steach aon teacsa no liosta teacsa (alaism ri `ports`), feumaidh gach aon a bhith nan port dligseach.
- `max_msg_byte`: àireamh bhiotean as motha airson aon phost.
- `auth_cache_ttl_ms`: ùine-beatha cùite dearbhaidh (milimeadag).
- `auth_cache_max_byte`: àirde as motha cùite dearbhaidh (bhiotagan).
- `outbound_concurrency`: àireamh cho-obraich as motha airson lìbhrigeadh a-mach.
- `tls_cert_path`: slighe teirceas TLS seirbheis post-d.
- `tls_key_path`: slighe earrach prìobhaideach TLS seirbheis post-d.
- `tls_enabled`: a bheil TLS air a chur an comas (teacsa Booleach).
- `mem_budget_byte`: àirde as motha buideas cuimhne (bhiotagan).
- `max_received_hops`: àirde as motha leapannan `Received`.
- `strict_dmarc_temp_err`: Am bheil mearachd sealach DMARC air a làimhseachadh ann am modh teann (sreang booleach).
- `fbl_local_parts`: Liosta de sheòlaidhean ionadail lùb fios-air-ais (a' toirt taic do aon sreang no liosta sreangan).
- `trusted_fbl_domains`: Liosta de dh'àrainnean lùb fios-air-ais earbsach (a' toirt taic do aon sreang no liosta sreangan).
- `bucket_resource_id`: ID goireis na bucaid stòraidh co-cheangailte.
- `forward_http_listen`: Seòladh èisteachd na seirbheis cur air adhart HTTP (feumaidh e a bhith na sheòladh socaid dligheach).
- `forward_http_trust_proxy`: Am bi cur air adhart HTTP a' earbsa ann an cinn-cinn proxy cùil (sreang booleach).
- `public_base_url`: URL freumh ruigsinneachd poblach (feumaidh e tòiseachadh le `http://` no `https://`).

## Caochladairean àrainn cumanta

- `ANYDB_CONF_DIR`: Sònraich slighe a' phasgan rèiteachaidh; thèid a chur an gnìomh nuair nach tèid `--conf-dir` air an loidhne-àitheanta a thoirt seachad, agus mura tèid a shuidheachadh bidh e a' leughadh `/etc/anydb` gu bunaiteach.
- `ANYDB_POSTGRESQL_PASSWORD`: Suidhich facal-faire bunaiteach an àrd-chleachdaiche PostgreSQL.
- Chan eil an eadar-aghaidh HTTP riaghlaidh a' leughadh chaochladairean àrainn tòcan statach tuilleadh; cleachd tòcan `adb1` a chaidh an cur a-mach le `anydb init` no `anydb recover-root`, air an cur a-steach tro `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
