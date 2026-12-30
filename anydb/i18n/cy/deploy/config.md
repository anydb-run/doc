# Cyfeiriad ffeil ffurfwyd

Mae AnyDB yn defnyddio [NestedText](https://nestedtext.org/) (`.nt`) ar gyfer ffurfwyd catlog; mae pob maes yn cael ei ddilysuo mewn modd llym ar adeg codi, a bydd gwallau sillafu neu feysydd anhysbys yn gwahardd codi yn uniongyrchol.

Blaenoriaeth dadansoddi catalog ffurfwyd: linell gorchymyn `--conf-dir` > newyn amgylcheddol `ANYDB_CONF_DIR` > llwybr diofyn `/etc/anydb`.

Mae `node.nt` yn y catalog yn faes gofynnol; gallwch osod eraill `.nt` ffeiliau yn ôl anghen i weithredu'r rhol cyfatebol, neu ysgrifennu `enabled: false` yn eglur ym mha un i'w gael i ffwrdd.

## Gofynnol: node.nt

Mae `node.nt` yn diffinio hunaniaeth y nodyn, cyfeiriadau gwrando, nifer y cerrynt, diogelwch trosglwyddo, topoleg cydfadwaith a pharamedrau gweithred rhannu.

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

Meysedd uwch gyffredin:

- `node_id`: nodweddyn unig y nodyn o fewn y clwstwr; mae `anydbd` yn gofyn am gyfanrif di-negatif, ac mae `anydb-compactd` hefyd yn cefnogi testun di-waith.
- `worker_core_cnt`: nifer y cerrynt gweithio.
- `pin_cpu_li`: yn ddewisel, rhestr o gerrynt CPU a gysylltu (gwahaniaethu â pherthynau) (e.e. `"1,2,3,4"`).
- `data_dir`: catalog gosod data a metadata lleol i ddisg.
- `keyspace_prefix`: rhagddarn gwahaniaethu gofod allweddol logig a gannir rhwng y peiriannau.
- `admin_listen`: cyfeiriad gwrando rheoli a thribyn HTTP, sy'n darparu `/livez`, `/healthz`, `/metrics` ac rhyngwyneb rheoli; argymelir gysylltu â chyfeiriad rhwyd fewnol neu gyfeiriad lleol mewn amgylchedd cynhyrchu.
- `admin_uds`: llwybr sgit Unix rheoli lleol (ar gyfer gorchymynion dechrau a adfer).
- `node_key`: llwybr ffeil allwedd arwydd HMAC y nodyn.
- `uds_dir`: catalog sgit Unix protocol lleol.
- `peer_listen`: prif gyfeiriad gwrando QUIC rhwng nodydd.
- `peer_listen_li`: yn ddewisel, rhestr ychwanegol o gyfeiriadau gwrando rhwng nodydd (ni chaent fod yn wag na dup).
- `advertise_endpoint_li`: rhestr penpwyntiau lluos-blein a gyhoeddir gan y nodyn presennol (pob eitem yn cefnogi `addr`, dewisol `net_class` yn cymryd `private` neu `public`, dewisol `planes` yn cymryd `control` / `data` / `bulk` / `all`, dewisol `nic_group`, dewisol `weight` gywerth diofyn `100`); `endpoint_li` yw alias di- hynafol, ni all y ddau wrthdaro.
- `peer_endpoint_li`: nodyn cyfeiriadau gwrthwyneb y clwstwr (gwahaniaethu â pherthynau).
- `shutdown_grace_ms`: fenestr aros goleuo stopio gratw (millieili).
- `kv_enabled`: rheoli'n eglur a gweithredu rhol KV pan nad yw `--roles` wedi'i rasio.
- `consensus_enabled`: rheoli'n eglur a gweithredu rhol cydfadwaith pan nad yw `--roles` wedi'i rasio.
- `kv_peer_li`: rhestr cyfeiriadau gwrthwyneb KV ar gyfer llwybr rhwng nodydd.
- `obj_peer_li`: rhestr cyfeiriadau gwrthwyneb storio gwrthrych ar gyfer llwybr rhwng nodydd.

Meysedd diogelwch trosglwyddo `tls` (gellir eu gorffen gan bob modul protocol a'u gorlwytho yn ôl anghen):

- `tls.mode`: lefel TLS, gwerthoedd `disabled`, `allow` neu `require`; mae `tls_mode` uwch yn alias, ni all y ddau wrthdaro.
- `tls.cert`: llwybr ffeil cadwyn tystysgrif PEM; mae `tls_cert` uwch yn alias.
- `tls.key`: llwybr ffeil allwedd preifat PEM; mae `tls_key` uwch yn alias.
- `tls.peer_ca_cert`: llwybr ffeil CA ar gyfer dilysu cadwyn tystysgrif, ar gyfer TLS dwy gyfeiriad QUIC rhwng nodydd.
- `tls.peer_cert`: llwybr ffeil cadwyn tystysgrif a ddefnyddir ar gyfer cyfathrebu rhwng nodydd.
- `tls.peer_key`: llwybr ffeil allwedd preifat a ddefnyddir ar gyfer cyfathrebu rhwng nodydd.
- Rhaid osod y tri `peer_*` uchod yn un cyfnod neu eu gostwng yn un cyfnod; gwaharddwyn osod rhan meysedd neu eu gadael yn wag; pan fo penpwynt cyhoeddiad cyrradadwy drwy'r rhwyd cyhoeddus a bod dilysu wedi'i weithredu, mae'r tri un yn gofynnol.

Dadlenni cydfadwaith a llynnu `consensus`:

- `cluster_id`: nodweddyn clwstwr byd-eang unig a di-waith.
- `seed_li`: rhestr cyfeiriadau nodydd prysgor a ddefnyddir ar adeg codi neu ymuno â'r clwstwr.
- `witness_li`: rhestr cyfeiriadau nodydd golygfaeth (`node_id@ip:port` neu `ip:port`).
- `consensus_peer_li`: rhestr aelodau cydfadwaith (`node_id@ip:port`).
- `learner`: a godi fel dysgwr di-lais neu beidio.
- `lease_ttl_ms`: cyfnod bywyd trwydded y prif nodyn (millieili).
- `heartbeat_ms`: cyfnod calonig cydfadwaith (millieili).
- `election_timeout_ms`: amser terfyn dewr (millieili).
- `shard_count`: nifer y lluniau ar adeg dechrau gwibyn.
- `init_shard_li`: rhestr rhifau lluniau cadw'n eglur ar adeg codi.

Dadlenni gweithred dewisel eraill:

- `storage`: yn cynnwys `data_dir` a `peer_endpoint_li` (gwahaniaethu â pherthynau).
- `autoid`: twnio cyswllt rhif auto-annog, yn cynnwys `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: mesur goleuo i ddisg a strategaeth gadw, yn cynnwys `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Storio gwrthrych: obj.nt

Mae'n diffinio llwybr NVMe ffisegol lleol, pwl storio cod diwastaru di- hynafol a chyfeiriadau nodydd gwrthrych ymhell.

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

Adbegys o feysedd:

- `enabled`: a weithredu rhol storio gwrthrych neu beidio; mae `true` yn werth diofyn pan fo'r ffeil yn bodoli.
- `nvme_li`: rhestr catlogau neu ddysgeion bloc gwreiddiol NVMe ffisegol lleol, pob eitem yn cynnwys `path` gofynnol, yn ogystal â `io_budget_cost`, `ec_k`, `ec_m` dewisel (rhaid llenwi `ec_k` ac `ec_m` mewn pâr neu eu gostwng yn un cyfnod; pan eu costwng, mae paramedrau geometrig y pwl storio cyntaf yn cael eu gorffen).
- `pool_li`: rhestr pwl storio di- hynafol, ni all enw'r pwll fod yn wag na dup, pob eitem yn cynnwys:
  - `name`: enw'r pwl storio.
  - `ec`: cymhareb cod diwastaru `K+M` (`K >= 1`, ysgrifennu uniongyrchol un peiriant fel `1+0`); mae'r gofynion diofyn yn gosod `K + M <= 32`.
  - `allow_wide_ec`: a ganiatáu cod diwastaru cymhareb eang sy'n rhoi dros 32 o luniau (uchafswm `K + M <= 255`).
  - `stripe_byte`: nifer y bytheddau ym mhob gell stripio, rhaid i'r gwerth fod yn fwy na `0`, rhagosodiad `65536`.
  - `weight`: pwysau meithrin ysgrifennu, rhaid i'r gwerth fod yn fwy na `0`, rhagosodiad `100`.
  - `tier`: label haen storio, ddim yn gellir ei gwadw, rhagosodiad `standard`.
- `obj_peer_li`: rhestr gyfeiriadau nodau storio gwrthrychau pell-ymaith ychwanegol.

## Protocol PostgreSQL: pg.nt

Galluoglo monitro protocol llinell PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Manylebau maes:

- `enabled`: a geichir galluogi'r porth PostgreSQL neu beidio, rhagosodiad `true` pan fo'r ffeil yn bodoli.
- `plain_listen`: cyfeiriad monitro TCP plaen.
- `tls_listen`: cyfeiriad monitro TLS annibynol; ar ôl ei gyflwr, rhaid i fodiant TLS fod yn `allow` neu `require` gyda `cert` a `key` ar gael.
- `uds_dir`: directori sŵc Unix i ddadl `node.nt`.
- `tls`: segment TLS annibynol, yn etifeddu'r rhagosodiad `tls` o `node.nt`.
- `default_org_timeout`: uchaf swm amser amau enwyddol (ms).

## Porth storio gwrthrychau S3: s3.nt

Galluoglo porth HTTP storio gwrthrychau gydnaws â S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Manylebau maes:

- `enabled`: a geichir galluogi'r porth S3 neu beidio, rhagosodiad `true` pan fo'r ffeil yn bodoli.
- `listen`: cyfeiriad monitro S3 HTTP (enw arall am `plain_listen`, ni all gwrthdroi pan gerddorir y ddau gyda'i gilydd).
- `plain_listen`: cyfeiriad monitro plaen esblynnol.
- `virtual_host_domain_li`: rhestr enwau domain ar gyfer y modd gweithwyr rhinweddol; mae'r porth cuddiedig presennol yn cefnodi hyd at 1 domain dim yn wag ar mwyaf.

Mae'r meiddwon canlynol wedi'i ysgrifennu i ddiffiniad patrwm ffurfweddiad, ond nid yw'r porth S3 cuddiedig presennol yn eu cefnodi eto; caiff gwerth dim yn wag gael eu gwrthod ar gynllunio: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (gyda `name`, `pool`, `ec`, `allow_wide_ec` fel meiddwon dan).

## Cwacian cefndir: compact.nt

Galluoglo rhan gymysgu LSM cefndir di-ystod a chadw ffeiliau goll.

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

Manylebau maes:

- `enabled`: a geichir galluogi'r rhan cwacia neu beidio, rhagosodiad `true` pan fo'r ffeil yn bodoli.
- `work_dir`: detholus, directori dros dro lleol ar gyfer trefnu cywasgiad is-radd (rhaid ei lenwi os caiff ei ddefnyddio).
- `poll_ms`: cyflymder cylchred taflun (ms), rhaid i'r gwerth fod yn fwy na `0`, rhagosodiad `1000`.
- `heartbeat_ms`: cyflymder calon cymdeithrebu (ms), rhaid i'r gwerth fod yn fwy na `0`, rhagosodiad `2000`.
- `lease_timeout_ms`: amser amgen cymdeithrebu (ms), rhaid i'r gwerth fod yn llym yn fwy na `heartbeat_ms`, rhagosodiad `10000`.
- `gc_grace_ms`: cyfnod lledrwydd ailgylchu diogel SST dychwanedig (ms), rhaid i'r gwerth fod yn fwy na `0`, rhagosodiad `60000`.
- `max_job_cnt`: nifer mwyaf o dasgau cywasgiad cydberthynol ym mlynell unigol, rhaid i'r gwerth fod yn fwy na `0`, rhagosodiad `4`.
- `bottommost_level`: haen LSM isaf ar gyfer targed cywasgiad, rhaid i'r gwerth fod yn fwy na `0`, rhagosodiad `6`.

## Rhan amser rhedeg gweithredion dim gweinydd: worker.nt

Cyflwyno gwarchodwyr nwyddau ar gyfer enghreifftiau gwytnedig gweithredion dim gweinydd.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Manylebau maes:

- `enabled`: a geichir galluogi'r rhan amser rhedeg gweithredion neu beidio, rhagosodiad `true` pan fo'r ffeil yn bodoli.
- `max_workers`: nifer mwyaf o enghreifftiau cydberthynol fesul craidd, rhaid i'r gwerth fod yn fwy na `0`, rhagosodiad `8`.
- `mem_limit_mb`: uchaf swm cof enghraifft unigol (MiB), rhaid i'r gwerth fod yn fwy na `0`, rhagosodiad `64`.
- `timeout_ms`: uchaf swm amser amau gweithrediad unigol (ms), rhaid i'r gwerth fod yn fwy na `0`, rhagosodiad `30000`.

## Tasgau cynlluniad: cron.nt

Cyflwyno parameterau cylch meithrin tasgau cynlluniad gwasgaredig.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Manylebau maes:

- `enabled`: a geichir galluogi'r cynllunydd amser neu beidio, rhagosodiad `true` pan fo'r ffeil yn bodoli.
- `tick_ms`: cam gwerthusio cylch meithrin (ms), rhaid i'r gwerth fod yn fwy na `0`, rhagosodiad `1000`.
- `max_concurrent`: nifer mwyaf o dasgau trwyddedig cydberthynol fesul enghraifft, rhaid i'r gwerth fod yn fwy na `0`, rhagosodiad `16`.

## Dadansoddi enwau domain awdurdodol: dns.nt

Galluoglo gwasanaeth dadansoddi enwau domain awdurdodol mewnol UDP/TCP.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Manylebau maes:

- `enabled`: a geichir galluogi'r gwasanaeth dadansoddi enwau domain neu beidio, rhagosodiad `true` pan fo'r ffeil yn bodoli.
- `listen_addr`: cyfeiriad IP monitro.
- `listen_port`: porth monitro.
- `max_udp_payload`: nifer mwyaf o bytheddau mwy ar gyfer ateb UDP.
- `rrl_per_sec`: terfyn cyfr addysgu (yr eiliad).
- `cache_max_byte`: uchaf swm cof cysgynhysg (byt).
- `soa_mname`: enw gweinydd enw domain prif SOA.
- `soa_rname`: enw domain e-bost gweinyddwr SOA.
- `soa_serial`: rhif dilyn SOA.
- `soa_refresh`: cyflymder diweddaru SOA (eiliad).
- `soa_retry`: cyflymder ailgynull SOA (eiliad).
- `soa_expire`: amser amgen SOA (eiliad).
- `soa_minimum`: amser bywyd gwytnaf cysgynhysg gwrthodol SOA (eiliad).
- `root_base`: rhagosodiad safonol domeni goch.

## Gwasanaeth e-bost: mail.nt

Galluoglo derbyn post mewnbwn, gollwng post allbwn ac ymgyrch HTTP ar gyfer cyflwyno.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Manylebau maes:

- `enabled`: a geichir galluogi'r gwasanaeth e-bost neu beidio, rhagosodiad `true` pan fo'r ffeil yn bodoli.
- `hostname`: enw gweinydd e-bost a gyhoeddir y tu allan.
- `port_li`: porthau monitro, yn cefnodi llinell un neu restr o linelli (enw arall `ports`), rhaid i bob eitem fod yn rhif porth dilys.
- `max_msg_byte`: nifer mwyaf o bytheddau fesul neges e-bost unigol.
- `auth_cache_ttl_ms`: cyfnod dilys cysgynhysg dilysiant (ms).
- `auth_cache_max_byte`: uchaf swm cysgynhysg dilysiant (byt).
- `outbound_concurrency`: nifer mwyaf o daflun cydberthynol gollwng allbwn.
- `tls_cert_path`: llwybr tystysgrif TLS gwasanaeth e-bost.
- `tls_key_path`: llwybr allwedd preifat TLS gwasanaeth e-bost.
- `tls_enabled`: a geichir galluogi TLS neu beidio (llinell bole).
- `mem_budget_byte`: uchaf swm budled cof (byt).
- `max_received_hops`: uchaf swm nifer sibrwydd `Received`.
- `strict_dmarc_temp_err`：A yw camgyrion dymorol DMARC yn cael eu trin yn modd llym（testring boledig）。
- `fbl_local_parts`：Rhestr o gyfeiriadau lleol dolen adborth（yn cefnogi tstring unigol neu restr o destrings）。
- `trusted_fbl_domains`：Rhestr o enwau parth dolen adborth gwydnodol（yn cefnogi tstring unigol neu restr o destrings）。
- `bucket_resource_id`：Rhif adnodd y cwtsh storio cysylltiedig。
- `forward_http_listen`：Cyfeiriad gwyliol gwasanaeth gyrchwyn HTTP（rhaid iddo fod yn gyfeiriad sreged dilys）。
- `forward_http_trust_proxy`: A yw trosglwyddo HTTP yn ymddiried mewn penawdau dirprwy gwrthdro (llinyn Booleaidd).
- `public_base_url`: URL gwraidd ar gyfer mynediad allanol (rhaid iddo ddechrau gyda `http://` neu `https://`).

## Newidynnau amgylchedd cyffredin

- `ANYDB_CONF_DIR`: Pennu llwybr cyfeiriadur y cyfluniad; mae'n dod i rym pan nad yw `--conf-dir` ar y llinell orchymyn wedi'i drosglwyddo, ac os nad yw wedi'i osod, bydd yn darllen `/etc/anydb` yn ddiofyn.
- `ANYDB_POSTGRESQL_PASSWORD`: Gosod cyfrinair diofyn y defnyddiwr uwch PostgreSQL.
- Nid yw'r rhyngwyneb HTTP rheoli bellach yn darllen newidyn amgylchedd tocyn statig; defnyddiwch docyn `adb1` a gyhoeddwyd gan `anydb init` neu `anydb recover-root`, a'i drosglwyddo drwy `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
