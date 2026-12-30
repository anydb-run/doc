# Marejeo ya Faili ya Usanidi

AnyDB hutumia [NestedText](https://nestedtext.org/) (`.nt`) kwa usanidi wa muundo wa direktori; sehemu zote hufanyiwa ukaguzi wa hali ya mkali wakati wa uzinduzi, makosa ya uandishi au sehemu isiyofahamika huzuia uzinduzi moja kwa moja.

Mpanga wa kipaumbele cha kutambua direktori ya usanidi ni: komanda la mstari `--conf-dir` > kigezo cha mazingirio `ANYDB_CONF_DIR` > njia ya chaguo-msingi `/etc/anydb`.

Ndani ya direktori, `node.nt` ni faili inayotarajiwa; faili nyingine za `.nt` zinaongezewa kulingana na hitaji ili kuwasha nafasi zinazolingana, pia unaweza kuandika `enabled: false` kwa wazi kwenye faili ili kuzimisha.

## Inayotarajiwa: node.nt

`node.nt` inatauta utambulisho wa nodi, mwelekeo wa kusikiliza, idadi ya viungo, usalama wa usafirishaji, topolojia ya makubaliano na vigezo vya pamoja vya wakati wa matumizi.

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

Sehemu za kawaida za kiwango cha juu:

- `node_id`: utambulisho wa nodi unaostahili ndani ya kikundi; `anydbd` inahitaji namba isiyo chini ya sifuri, `anydb-compactd` pia inakubali maandishi yasiyo tupu.
- `worker_core_cnt`: idadi ya viungo vya kazi.
- `pin_cpu_li`: hiari, orodha ya kuunganisha viungo vya CPU inayogawanywa kwa alama ya koma (k.m., `"1,2,3,4"`).
- `data_dir`: direktori ya uhifadhi wa data na metadata ndani ya mfumo.
- `keyspace_prefix`: prefix ya uwatani wa keyspace ya kielelezo inayoshirikiwa na injini zote.
- `admin_listen`: mwelekeo wa kusikiliza wa usimamizi wa HTTP na vichungu, hutoa `/livez`, `/healthz`, `/metrics` na vifungo vya usimamizi; mazingirio ya uzalishaji inapendekezwa kuunganisha mwelekeo wa mtandao wa ndani au mwelekeo wa kompyuta ile ile.
- `admin_uds`: njia ya Unix socket ya usimamizi ndani ya mfumo (inayotumika kwa amri za uanzisho na urejeshaji).
- `node_key`: njia ya faili ya usiri wa saini ya HMAC ya nodi.
- `uds_dir`: direktori ya vifungo vya Unix socket vya protokoli ndani ya mfumo.
- `peer_listen`: mwelekeo mkuu wa kusikiliza wa QUIC kati ya nodi.
- `peer_listen_li`: hiari, orodha ya mwelekeo ziada wa kusikiliza kati ya nodi (haiwezi kuwa tupu au kurudi mara mbili).
- `advertise_endpoint_li`: orodha ya mizingo vya nodi hii inayotajwa nje kwa ndani nyingi (kila kipengele kinakubali `addr`, `net_class` hiari inachukua `private` au `public`, `planes` hiari inachukua `control` / `data` / `bulk` / `all`, `nic_group` hiari, `weight` hiari chaguo-msingi `100`); `endpoint_li` ni alias ya zamani, zisizo na tofauti kwa pamoja.
- `peer_endpoint_li`: mstari wa mwelekeo wa nodi nyingine za kikundi uliogawanywa kwa alama ya koma.
- `shutdown_grace_ms`: dirisha la subiri la kuondoa kila kitu kwa uwazi wakati wa kuzimisha (milisekondi).
- `kv_enabled`: inafanya udhibiti wa wazi wa kuwasha au kuzimisha nafasi ya KV wakati `--roles` haijatolewa.
- `consensus_enabled`: inafanya udhibiti wa wazi wa kuwasha au kuzimisha nafasi ya makubaliano wakati `--roles` haijatolewa.
- `kv_peer_li`: orodha ya mwelekeo wa nodi nyingine za KV inayotumika kwa usafirishaji wa maudhui kati ya nodi.
- `obj_peer_li`: orodha ya mwelekeo wa nodi nyingine za uhifadhi wa vitu inayotumika kwa usafirishaji wa maudhui kati ya nodi.

Sehemu za usalama wa usafirishaji `tls` (kila sehemu ya protokoli inaweza kuorodhisha na kufuta kwa mahitaji):

- `tls.mode`: kiwango cha TLS, chaguo `disabled`, `allow` au `require`; `tls_mode` cha kiwango cha juu ni alias, zisizo na tofauti kwa pamoja.
- `tls.cert`: njia ya faili ya mnyororo wa vichapisho vya PEM; `tls_cert` cha kiwango cha juu ni alias.
- `tls.key`: njia ya faili ya usiri wa PEM; `tls_key` cha kiwango cha juu ni alias.
- `tls.peer_ca_cert`: njia ya faili ya CA inayokagusha mnyororo wa vichapisho, inayotumika kwa TLS ya mwelekeo mwianda ya QUIC kati ya nodi.
- `tls.peer_cert`: njia ya faili ya mnyororo wa vichapisho inayotumika kwa mawasiliano kati ya nodi.
- `tls.peer_key`: njia ya faili ya usiri inayotumika kwa mawasiliano kati ya nodi.
- Vitatu vya `peer_*` vilivyo hapo juu lazima viandikwe pamoja au viondoke pamoja, kuandaa sehemu chache pekee au kuachwa tupu hakuruhusiwi; pale mkingo unaotajwa unapofikika mtandao wa nje na ukaguzi umeandikwa, zote tatu ni za lazima.

Sehemu ya makubaliano na kugawanya vipumu `consensus`:

- `cluster_id`: utambulisho wa kikundi ulio wa kwanza katika mfumo mzima usio sifuri.
- `seed_li`: orodha ya mwelekeo wa nodi za mbegu zinazotumika wakati kikundi kinatoka au nodi inapounganishwa.
- `witness_li`: orodha ya mwelekeo wa nodi za mashahidi (`node_id@ip:port` au `ip:port`).
- `consensus_peer_li`: orodha ya wanachama wa makubaliano (`node_id@ip:port`).
- `learner`: ikiwa nodi inatoka kwa nafasi ya msomo (learner) asiye katili.
- `lease_ttl_ms`: muda wa lease ya nodi kuu (milisekondi).
- `heartbeat_ms`: umbali wa heartbeat ya makubaliano (milisekondi).
- `election_timeout_ms`: muda wa kutoa maamuzi ya chaguo (milisekondi).
- `shard_count`: idadi ya vipumu wakati wa uanzishaji wa mwanzo.
- `init_shard_li`: orodha ya namba za vipumu zinazowezeshwa kwa wazi wakati wa uzinduzi.

Sehemu nyingine za wakati wa matumizi zinazoweza kuchanganyika:

- `storage`: ina `data_dir` na `peer_endpoint_li` inayogawanywa kwa alama ya koma.
- `autoid`: uringio wa hifadhi ya namba zinazongezeka kwa uzuri, zikiwa na `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: mbinu za kupima na kuhifadhi, zikiwa na `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Uhifadhi wa vitu: obj.nt

Inatauta njia ya kifiziki cha NVMe ndani ya mfumo, poo za uhifadhi za kwanza za erasure coding na mwelekeo wa nodi za vitu za mbali.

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

Maelezo ya sehemu:

- `enabled`: ikiwa nafasi ya uhifadhi wa vitu imeandikwa, chaguo-msingi ni `true` ikiwa faili ipo.
- `nvme_li`: orodha ya direktori ya kifiziki cha NVMe ndani ya mfumo au vifaa vya bloki vilisobolea, kila kipengele kinajumuisha `path` inayotarajiwa, pamoja na hiari za `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` na `ec_m` lazima ziandike pamoja au ziondoke pamoja; zikiondoka zinaorodhisha vigezo vya kijiometri vya poo ya kwanza ya uhifadhi).
- `pool_li`: orodha ya poo za uhifadhi za kwanza, jina la poo haiwezi kuwa tupu au kurudi mara mbili, kila kipengele kinajumuisha:
  - `name`: jina la poo ya uhifadhi.
  - `ec`: uwiano wa erasure coding `K+M` (`K >= 1`, kuandika moja kwa moja ya kompyuta moja ni `1+0`); chaguo-msingi huagiza `K + M <= 32`.
  - `allow_wide_ec`: ikiwa inaruhusiwa erasure coding ya uwiano wa kupanuka inayozidi vipumu 32 (kwa ujuzi `K + M <= 255`).
  - `stripe_byte`: idadi ya babiti za kisi cha bandi, lazima iwe kubwa kuliko `0`, chaguo-msingi ni `65536`.
  - `weight`: uzito wa upangaji wa kuandika, lazima iwe kubwa kuliko `0`, chaguo-msingi ni `100`.
  - `tier`: lebo ya tabaka la uhifadhi, haiwezi kuwa tupu, chaguo-msingi ni `standard`.
- `obj_peer_li`: orodha ya anwani za nodi za ziada za uhifadhi wa vitu za mbali.

## Protokoli ya PostgreSQL: pg.nt

Washa usikilizi wa protokoli ya waya ya PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Maelezo ya uga:

- `enabled`: kama gesi ya PostgreSQL imewashwa; ukifaa likiwapo, chaguo-msingi ni `true`.
- `plain_listen`: anuwani ya usikilizi ya TCP isiyo na usiri.
- `tls_listen`: anuwani ya usikilizi ya TLS ya kujitegemea; baada ya muundo, inahitaji hali ya TLS thibitishwa iwe `allow` au `require` na kuwa na `cert` na `key`.
- `uds_dir`: sakafu ya soketi ya Unix inayofunua `node.nt`.
- `tls`: sehemu ya kujitegemea ya TLS inayofunua, inayotoka muundo wa chaguo-msingi wa `tls` wa `node.nt`.
- `default_org_timeout`: kikomo cha muda wa kupoteza msimamo wa sentensi chaguo-msingi (milisekondi).

## Gesi ya uhifadhi wa vitu S3: s3.nt

Washa gesi ya HTTP ya uhifadhi wa vitu inayolingana na S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Maelezo ya uga:

- `enabled`: kama gesi ya S3 imewashwa; ukifaa likiwapo, chaguo-msingi ni `true`.
- `listen`: anuwani ya usikilizi ya S3 HTTP (jina lingine la `plain_listen`, kikiwa muundo mawili pamoja, haiwezi kugongana).
- `plain_listen`: anuwani ya usikilizi ya isiyo na usiri kwa wazi.
- `virtual_host_domain_li`: orodha ya majina ya wavastaji ya hali ya wavastaji virtual; gesi ya ndani ya sasa inahudumia hadi jina moja lisilo na utupu.

Uga zifuatazo zimeandikwa katika utambulisho wa muundo, lakini gesi ya S3 ya ndani ya sasa bado haijazi, wakati wa kuanzisha thamani zisizo na utupu zitakataliwa: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (vigawe vina `name`, `pool`, `ec`, `allow_wide_ec`).

## Ukamisho wa nyuma: compact.nt

Washa jukumu lisilo na hali la ushirikiano wa LSM wa nyuma na kurejesha faili zilizotengwa.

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

Maelezo ya uga:

- `enabled`: kama jukumu la ukamisho limewashwa; ukifaa likiwapo, chaguo-msingi ni `true`.
- `work_dir`: hiari, sakafu ya wakati ya mpangilio wa ukamisho katika eneo la ndani (ukiandika haiwezi kuwa tupu).
- `poll_ms`: nafasi ya upelelezi wa kazi (milisekondi), lazima iwe kubwa kuliko `0`, chaguo-msingi ni `1000`.
- `heartbeat_ms`: nafasi ya mnyororo wa kupa (milisekondi), lazima iwe kubwa kuliko `0`, chaguo-msingi ni `2000`.
- `lease_timeout_ms`: muda wa kupa kuisha (milisekondi), lazima iwe kubwa hasira kuliko `heartbeat_ms`, chaguo-msingi ni `10000`.
- `gc_grace_ms`: muda wa faragha wa kurejesha kwa usalama SST zilizokunja (milisekondi), lazima iwe kubwa kuliko `0`, chaguo-msingi ni `60000`.
- `max_job_cnt`: idadi juu ya kazi za ukamisho zinazoendelea kwa pamoja kwa zama moja, lazima iwe kubwa kuliko `0`, chaguo-msingi ni `4`.
- `bottommost_level`: tabaka la chini zaidi la LSM la lengo la ukamisho, lazima iwe kubwa kuliko `0`, chaguo-msingi ni `6`.

## Utendakazi wa kazi zisizo na seva: worker.nt

Muundo wa mifumo ya rasilimali kwa vitufe vilivyotengwa vya kazi zisizo na seva.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Maelezo ya uga:

- `enabled`: kama utendakazi wa kazi umewashwa; ukifaa likiwapo, chaguo-msingi ni `true`.
- `max_workers`: idadi juu ya vitufe zinazoelekea kwa kiini kimoja, lazima iwe kubwa kuliko `0`, chaguo-msingi ni `8`.
- `mem_limit_mb`: kikomo cha kumbukumbu cha kitufe kimoja (MiB), lazima iwe kubwa kuliko `0`, chaguo-msingi ni `64`.
- `timeout_ms`: kikomo cha muda cha utelezi mmoja (milisekondi), lazima iwe kubwa kuliko `0`, chaguo-msingi ni `30000`.

## Kazi za muda maalum: cron.nt

Vigezo vya mzunguko wa upangaji wa kazi za muda maalum zinazogawiwa.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Maelezo ya uga:

- `enabled`: kama upanga wa muda maalum umewashwa; ukifaa likiwapo, chaguo-msingi ni `true`.
- `tick_ms`: urefu wa hatua ya ukaguzi wa mzunguko wa upanga (milisekondi), lazima iwe kubwa kuliko `0`, chaguo-msingi ni `1000`.
- `max_concurrent`: idadi juu ya kazi zinazoruka kwa pamoja katika kitufe kimoja, lazima iwe kubwa kuliko `0`, chaguo-msingi ni `16`.

## Ufumbuzi wa majina ya wavastaji wa mamlaka: dns.nt

Washa huduma ya ndani ya ufumbuzi wa majina ya wavastaji wa mamlaka ya UDP/TCP.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Maelezo ya uga:

- `enabled`: kama huduma ya ufumbuzi wa majina ya wavastaji imewashwa; ukifaa likiwapo, chaguo-msingi ni `true`.
- `listen_addr`: anuwani ya IP ya usikilizi.
- `listen_port`: msumari wa usikilizi.
- `max_udp_payload`: idadi juu ya babiti za msaada wa majibu ya UDP.
- `rrl_per_sec`: kikomo cha kasi ya majibu (kila sekunde).
- `cache_max_byte`: kikomo cha kumbukumbu ya hifadhi ya wakati (babiti).
- `soa_mname`: jina la seva kuu ya majina ya wavastaji ya SOA.
- `soa_rname`: jina la wavastaji ya barua pepe ya msimamizi wa SOA.
- `soa_serial`: namba ya mfululizo ya SOA.
- `soa_refresh`: nafasi ya upya wa SOA (sekunde).
- `soa_retry`: nafasi ya jaribio tena la SOA (sekunde).
- `soa_expire`: muda wa kuzikunja kwa SOA (sekunde).
- `soa_minimum`: muda wa chini kabisa wa uhai wa hifadhi ya makatali ya SOA (sekunde).
- `root_base`: mfululizo wa msingi wa eneo kuu.

## Huduma ya barua pepe: mail.nt

Washa kinyukizo cha HTTP cha kupokea barua pepe za ndani, kutuma barua pepe za nje, na kutambaza.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Maelezo ya uga:

- `enabled`: kama huduma ya barua pepe imewashwa; ukifaa likiwapo, chaguo-msingi ni `true`.
- `hostname`: jina la wavastaji la huduma ya barua pepe lililoangaziwa nje.
- `port_li`: msumari wa usikilizi, unahudumia neno moja au orodha ya maneno (jina lingine ni `ports`), kila sehemu ni lazima iwe namba ya msumari thibitishwa.
- `max_msg_byte`: idadi juu ya babiti za barua pepe moja.
- `auth_cache_ttl_ms`: muda wa ufanisi wa hifadhi ya uthibitisho (milisekondi).
- `auth_cache_max_byte`: kikomo cha hifadhi ya uthibitisho (babiti).
- `outbound_concurrency`: idadi juu ya ushirikiano wa kutoa nje.
- `tls_cert_path`: njia ya cheti ya TLS ya huduma ya barua pepe.
- `tls_key_path`: njia ya ufunguo wa faragha wa TLS ya huduma ya barua pepe.
- `tls_enabled`: kama TLS imewashwa (neno la boolean).
- `mem_budget_byte`: kikomo cha bajeti ya kumbukumbu (babiti).
- `max_received_hops`: kikomo cha idadi juu ya nguzo za `Received`.
- `strict_dmarc_temp_err`：Je, hitilafu za muda za DMARC zinaliniciwa kwa hali ya mkali（string ya boolean）。
- `fbl_local_parts`：Orodha ya mwelekeo ya ndani ya mzunguko wa taarifa（inajumuisha string moja au orodha ya string）。
- `trusted_fbl_domains`：Orodha ya domain za mzunguko wa taarifa zenye uaminifu（inajumuisha string moja au orodha ya string）。
- `bucket_resource_id`：Namba ya rasilimali ya baketi ya hifadhi iliyounganishwa。
- `forward_http_listen`：Mwelekeo wa kufungulia wa huduma ya usafirishaji wa HTTP（lazima iwe mwelekeo sahihi wa kengele）。
- `forward_http_trust_proxy`：Je, usafirishaji wa HTTP unamini headers za proxy ya kinyume（string ya boolean）。
- `public_base_url`：URL ya msingi ya ufikiaji wa nje（lazima iwezi na `http://` au `https://`）。

## Vigezo vya Mazingira vinavyotumika Mara kwa Mara

- `ANYDB_CONF_DIR`：Huamua njia ya directory ya mwelekeo; inafanyika wakati `--conf-dir` haijatolewa kwenye mstari wa amri, na ikiwa haijumuishwi, chaguo-msingi ni kuketi kutoka `/etc/anydb`。
- `ANYDB_POSTGRESQL_PASSWORD`：Huweka nenosiri chaguo-msingi la superuser wa PostgreSQL。
- Kiungo cha mkuu cha HTTP hakisoma tena vigezo vya mazingira vya tokeni isiotoboka; tafadhali tumia tokeni ya `adb1` iliyotolewa na `anydb init` au `anydb recover-root`, na ipelekwe kupitia `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`。
