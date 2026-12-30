# የቆንገረሽ ፋይል ማጣቀሻ

AnyDB [NestedText](https://nestedtext.org/) (`.nt`) ዶርፊያ-መሰረተኛ ስርጭት ይጠቀማል፤ ሁሉም መስኮች በመጀመሪያ ጥብቅ-ሥርዓት ማረጋገጫ ያደርጋሉ፣ የመጻጠር ስህተት ወይም ግልጽ ያልሆነ መስክ ማስጀመርን በቀጥታ ይከላከላል።

የቆንገረሽ ዶርፊያ ማገላረጥ ማዕመግ፦ የማዕከል-ገጽ `--conf-dir` > የአካባቢ ተለዋዋጭ `ANYDB_CONF_DIR` > ድረት መንገድ `/etc/anydb`።

በዶርፊያ ውስጥ `node.nt` ግዴታ መስክ ነው፤ ሌሎቹ `.nt` ፋይሎች በእጣን ፍላጎት ማስገባት በቂ ነው የተገጣጠመውን ሚና ለመቋቋም፣ በፋይሉ ውስጥ ግልጽ `enabled: false` ጽሞ ማግዳት ይቆጣጠራል።

## ግዴታ፦ `node.nt`

`node.nt` የቀጥሏ ማንነት፣ የመኛ አዶዳት፣ የመሠረቶች ብዛት፣ የጉዟዚ ጥበጥ፣ የስምምነት ወረጋ እና የተካፈለ መስጫጭት መጠኖችን ይብይኑ።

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

ሰፊ ደረጃ ብዙ ጊዜ የሚጠቀሙ መስኮች፦

- `node_id`፦ በቡድን ውስጥ ዘላቂ የቀጥሏ ማርኬር፤ `anydbd` አሉ-ምርብ ቁጥር ይጠይቃል፣ `anydb-compactd` ከጣዕ ያልሆነ ትእዛዝም ያስተናግዳል።
- `worker_core_cnt`፦ የሥራ መሠረቶች ብዛት።
- `pin_cpu_li`፦ ከፋጻ፣ በኩማ-አባባቶ የCPU መሠረቶች ምዝረት ምዝረት (ለምሣሌ `"1,2,3,4"`)።
- `data_dir`፦ የባህር ዳታ እና ሜታ-ዳታ የሚጻገጡ ዶርፊያ።
- `keyspace_prefix`፦ ሁሉም ኢንጂኖች የሚያካፍሉት የሎጂካል ቂ-ገጽ ገደብ ፊት-ሴጥ።
- `admin_listen`፦ HTTP የአስተዳደር እና ምርጫ የመኛ አዶዳት፣ `/livez`፣ `/healthz`፣ `/metrics` እና የአስተዳደር መግቢያ ይሰጣሉ፤ በሥራ ሁኔታ ውስጣዊ ሚሽኔት ወይም የባህር አዶዳት ማገናዘብ ይመከራል።
- `admin_uds`፦ የባህር አስተዳደር Unix ሶኬት መንገድ (ለጀምር እና ማገጣጣም ዘዴ)።
- `node_key`፦ የቀጥሏ HMAC ፊርማ ቁልፍ ፋይል መንገድ።
- `uds_dir`፦ የባህር ፕሮቶኮል Unix ሶኬት ዶርፊያ።
- `peer_listen`፦ በቀጥሎዎች መካከል ዋና የQUIC መኛ አዶዳት።
- `peer_listen_li`፦ ከፋጻ፣ ተጨማሪ የቀጥሎዎች መኛ አዶዳት ምዝረት (ከጣዕ ወይም ድጋፊ ይሁን ፍቃድ አይቻልም)።
- `advertise_endpoint_li`፦ በዚህ ቀጥሎ ውጭ ለማብረራት የተለያዩ ወረጋ-ጫግ ምዝረት (እያንዳንዱ `addr`፣ ከፋጻ `net_class` `private` ወይም `public`፣ ከፋጻ `planes` `control` / `data` / `bulk` / `all`፣ ከፋጻ `nic_group`፣ ከፋጻ `weight` ድረት `100` ይቻላል)፤ `endpoint_li` የቀድሞ ገጽ አሊያስ ነው፣ ሁለቱ አይገጣጠሙ።
- `peer_endpoint_li`፦ በኩማ-አባባቶ የቡድን ተጋላጭ አዶዳት ጽሑፍ።
- `shutdown_grace_ms`፦ ምቹ መደብቅ ማጸያያ ጠቋይ ሰነጠብ (ሚሊ-ሰከንድ)።
- `kv_enabled`፦ `--roles` ያልተላካ ጊዜ የKV ሚና ማቋቋም ወይም ማግዳት ግልጽ ያቆጣጠራል።
- `consensus_enabled`፦ `--roles` ያልተላካ ጊዜ የስምምነት ሚና ማቋቋም ወይም ማግዳት ግልጽ ያቆጣጠራል።
- `kv_peer_li`፦ በቀጥሎዎች መካከል ዲፊኬሽን ለመጠቀም የKV ተጋላጭ አዶዳት ምዝረት።
- `obj_peer_li`፦ በቀጥሎዎች መካከል ዲፊኬሽን ለመጠቀም የኦብጀክት ዋቸ ተጋላጭ አዶዳት ምዝረት።

የጉዟዚ ጥበጥ መስኮች `tls` (በእያንዳንዱ ፕሮቶኮል ሞጆል ጋር ሊተገቡ እና በእጣን ፍላጎት ሊሻሉ ይችላሉ)፦

- `tls.mode`፦ TLS ደረጃ፣ እሴቶች `disabled`፣ `allow` ወይም `require`፤ ሰፊ ደረጃ `tls_mode` አሊያስ ነው፣ ሁለቱ አይገጣጠሙ።
- `tls.cert`፦ PEM ሰርተፊቲ ሰንጠረዝ ፋይል መንገድ፤ ሰፊ ደረጃ `tls_cert` አሊያስ ነው።
- `tls.key`፦ PEM ግል-ቁልፍ ፋይል መንገድ፤ ሰፊ ደረጃ `tls_key` አሊያስ ነው።
- `tls.peer_ca_cert`፦ የሰርተፊቲ ሰንጠረዝ ማረጋገጫ CA ፋይል መንገድ፣ በቀጥሎዎች መካከል በQUIC ሁለት-አቅጣጫ TLS ለመጠቀም።
- `tls.peer_cert`፦ በዚህ ቀጥሎዎች መካከል የግንኙነት ስርጭት የሚያጠቀመው የሰርተፊቲ ሰንጠረዝ ፋይል መንገድ።
- `tls.peer_key`፦ በዚህ ቀጥሎዎች መካከል የግንኙነት ስርጭት የሚያጠቀመው ግል-ቁልፍ ፋይል መንገድ።
- የላይ ሦስት `peer_*` መስኮች በአንድ ጊዜ መጠባበቅ ወይም በአንድ ጊዜ መተው ይገባል፣ አንድ ክፍል ብቻ ማስገባት ወይም ከጣዕ ማቅረብ ከፋጭ ነው፤ የህብራዊ ሚሽኔት የሚመጣ የማብረራት ጫግ ሲኖር እና ማረጋገጫ ሲቋቋም፣ ሦስቱም ግዴታ ናቸው።

የስምምነት እና የክፍያ ውስጠ-መስኮች `consensus`፦

- `cluster_id`፦ በጠቅላል አንጻ አይሆን ዘላቂ የቡድን ማርኬር።
- `seed_li`፦ በቡድን መጀመር ወይም መገባት ጊዜ የሚጠቀሙ የፍራጅ ቀጥሎ አዶዳት ምዝረት።
- `witness_li`፦ የምስክር ቀጥሎ አዶዳት ምዝረት (`node_id@ip:port` ወይም `ip:port`)።
- `consensus_peer_li`፦ የስምምነት አባላት ምዝረት (`node_id@ip:port`)።
- `learner`፦ በአያይዝ-አጋሪ ሥርዓት ሆኖ መጀመር ወይም መልክ።
- `lease_ttl_ms`፦ ዋና ቀጥሎ ማህተም ማጠገኛ ጊዜ (ሚሊ-ሰከንድ)።
- `heartbeat_ms`፦ የስምምነት የልብ-ድንጋጤ ወሳን (ሚሊ-ሰከንድ)።
- `election_timeout_ms`፦ የምርጫ ጊዜ-አልፎ (ሚሊ-ሰከንድ)።
- `shard_count`፦ የማቋቋሚያ ግንባታ ጊዜ የክፍያ ቁጥር።
- `init_shard_li`፦ በመጀመሪያ ጊዜ ግልጽ የተቆጣጠሩ የክፍያ ቁጥሮች ምዝረት።

ሌሎች ከፋጻ የመስጫጭት ውስጠ-መስኮች፦

- `storage`፦ `data_dir` እና በኩማ-አባባቶ `peer_endpoint_li` ያብራሉ።
- `autoid`፦ የራስ-ምላክ ቁጥር ቀጠሮ ጥብቀት፣ `max_entry`፣ `min_step`፣ `max_step`፣ `max_step_i32`፣ `ttl_ms` ያብራሉ።
- `usage`፦ የመለኪያ ጻጎት-ተንከል እና የመቆየት ፖሊሲ፣ `flush_interval_ms`፣ `hourly_retention_day`፣ `daily_retention_month` ያብራሉ።

## ኦብጀክት ዋቸ፦ `obj.nt`

የባህር ፊዚካዊ NVMe መንገድ፣ የመጀመሪያ የኮድ-ማገጃ ዋቸ ፓገብ እና የሩቅ ኦብጀክት ቀጥሎ አዶዳት ይብይኑ።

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

የመስኮች መግለጫ፦

- `enabled`፦ የኦብጀክት ዋቸ ሚና ማቋቋም ወይም መልክ፣ ፋይሉ ሲኖር ድረት `true` ነው።
- `nvme_li`፦ የባህር ፊዚካዊ NVMe ዶርፊያ ወይም ባዶ ብሎክ መሣሪያ ምዝረት፣ እያንዳንዱ ግዴታ `path`፣ እና ከፋጻ `io_budget_cost`፣ `ec_k`፣ `ec_m` ያብራሉ (`ec_k` እና `ec_m` በጥና ይጻፉ ወይም በአንድ ጊዜ ይተዉ፤ ከተተዉ የመጀመሪያው የዋቸ ፓገብ ጂኦ-መጠኖችን ይረዳል)።
- `pool_li`፦ የመጀመሪያ የዋቸ ፓገብ ምዝረት፣ የፓገብ ስም ከጣዕ ወይም ድጋፊ አይሆን፣ እያንዳንዱ፦
  - `name`፦ የዋቸ ፓገብ ስም።
  - `ec`፦ የኮድ-ማገጃ ወሳን `K+M` (`K >= 1`፣ ነጠላ መሣሪያ ቀጥተኛ ጻጎት `1+0`)፤ ድረት `K + M <= 32` ይጠይቃል።
  - `allow_wide_ec`፦ ከ32 ክፍያዎች በላይ ያለ ስፋ-ወሳን የኮድ-ማገጃ ፍቃድ ያሰጣል (ከፍተኛ `K + M <= 255`)።
  - `stripe_byte`፡ የስትራይፕ ክፍል ባይት ቁጥር፣ ከ`0` በላይ መሆን አለበት፣ መነሻ `65536`።
  - `weight`፡ የምጽጥያት ማስገቢያ ክብደት፣ ከ`0` በላይ መሆን አለበት፣ መነሻ `100`።
  - `tier`፡ የማከረኛ ደረጃ መለያ፣ ባዶ መሆን አይችልም፣ መነሻ `standard`።
- `obj_peer_li`፡ ተጨማሪ ርቀት ነገር ማከረኛ ነጥብ አድራሻ ዝርዝር።

## PostgreSQL ፕሮቶኮል፡ pg.nt

የPostgreSQL መስመር ፕሮቶኮል መስማት መፈቀድ።

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

ሜዳ መግለጫ፡

- `enabled`፡ የPostgreSQL መተላለፊያ ይፈቀድ ወይም አይፈቀድም፣ ፋይል ካለ መነሻ `true`።
- `plain_listen`፡ ጽሕፈት TCP መስማት አድራሻ።
- `tls_listen`፡ ገለልተኛ TLS መስማት አድራሻ፤ ከገንባታ በኋላ ጽናት TLS ሁኔታ `allow` ወይም `require` መሆን አለበት እና `cert` ከ `key` ጋር መኖር አለበት።
- `uds_dir`፡ `node.nt` የUnix ጣባያ ማከፋፈያ።
- `tls`፡ ገለልተኛ TLS ማጣመያ ክፍል፣ ከ`node.nt` ያለው `tls` መነሻ አቀራረብ ተዋርስቷል።
- `default_org_timeout`፡ መነሻ ማገናደቅ አግባረ ጊዜ ገደብ (ሚሊሰከንድ)።

## S3 ነገር ማከረኛ መተላለፊያ፡ s3.nt

ከS3 ጋር የሚጣጣም ነገር ማከረኛ HTTP መተላለፊያ መፈቀድ።

```nt
enabled: true
listen: 0.0.0.0:9000
```

ሜዳ መግለጫ፡

- `enabled`፡ የS3 መተላለፊያ ይፈቀድ ወይም አይፈቀድም፣ ፋይል ካለ መነሻ `true`።
- `listen`፡ የS3 HTTP መስማት አድራሻ (ከ`plain_listen` ጋር አንድ ስም ያላቸ፣ በአንድ ጊዜ ሲገንባቱ አይጋጩም)።
- `plain_listen`፡ ግልጽ ጽሕፈት መስማት አድራሻ።
- `virtual_host_domain_li`፡ ቫርቹዋል አቆፍላ ንዑስ ስያሚ ዝርዝር፣ ያጋባው ተከፋፍሊ መተላለፊያ ከፍተኛው 1 ባዶ ያልሆነ ስያሚ ያገባል።

ከዚህ በታች ያሉት ሜዳዎች ወደ አቀራረብ ስልጠና ትርጉም ውጭ ሆኖ ጻፌዋል፣ ነገር ግን ያጋባው ተከፋፍሊ S3 መተላለፊያ ግንባታ የላቸውም፣ ሲጀምር ባዶ ያልሆነ ግምት ከተጻፈ ይገድባል፡ `tls_listen`፣ `tls`፣ `region`፣ `inline_max_byte`፣ `pack_volume_byte`፣ `storage_class_li` (ኪዴታዎች `name`፣ `pool`፣ `ec`፣ `allow_wide_ec` ይይዛሉ)።

## ኋላ ግፊት ጥገኝ፡ compact.nt

ያለ ሁኔታ ኋላ LSM ማጣመር ከ ያጣ ፋይል ተመለሰ መሠረት ይፈቀድ።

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

ሜዳ መግለጫ፡

- `enabled`፡ የጥገኝ መሠረት ይፈቀድ ወይም አይፈቀድም፣ ፋይል ካለ መነሻ `true`።
- `work_dir`፡ ምርጫ ያለው፣ አካባቢያዊ ትንሽ ጥገኝ ደርፊታ ተግባራዊ ማከፋፈያ (ሲጻፍ ባዶ መሆን አይችልም)።
- `poll_ms`፡ የስራ ጠይቅ ጊዜ ልዩነት (ሚሊሰከንድ)፣ ከ`0` በላይ መሆን አለበት፣ መነሻ `1000`።
- `heartbeat_ms`፡ የኪሳራ ልብ ንቁነት ጊዜ ልዩነት (ሚሊሰከንድ)፣ ከ`0` በላይ መሆን አለበት፣ መነሻ `2000`።
- `lease_timeout_ms`፡ የኪሳራ ጊዜ ማብሰር (ሚሊሰከንድ)፣ በቆጣቢ ሁኔታ ከ`heartbeat_ms` ፊት ውሰን መሆን አለበት፣ መነሻ `10000`።
- `gc_grace_ms`፡ ጊዜ ማብሰረኙ የSST ደህንነታዊ ተመላሽ ቅሬታ ጊዜ (ሚሊሰከንድ)፣ ከ`0` በላይ መሆን አለበት፣ መነሻ `60000`።
- `max_job_cnt`፡ በአንድ ዙር ረጅሙ የተኳራቢ ጥገኝ ስራ ቁጥር፣ ከ`0` በላይ መሆን አለበት፣ መነሻ `4`።
- `bottommost_level`፡ የጥገኝ ዓላይ ዝቅተኛው የLSM ደረጃ፣ ከ`0` በላይ መሆን አለበት፣ መነሻ `6`።

## ያለ አቆፍላ ለጋስ ረባሽ፡ worker.nt

የያለ አቆፍላ ለጋስ ውጫዊ ክፍል ምንዛሪ የአፕግቤቪ ግድብ ምንጭ ማስተካከል።

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

ሜዳ መግለጫ፡

- `enabled`፡ የለጋስ ረባሽ ይፈቀድ ወይም አይፈቀድም፣ ፋይል ካለ መነሻ `true`።
- `max_workers`፡ በእያንዳንዱ ኮር ረጅሙ የተኳራቢ ክፍላት ቁጥር፣ ከ`0` በላይ መሆን አለበት፣ መነሻ `8`።
- `mem_limit_mb`፡ አንድ ክፍል ምንዛሪ ረጅም ገደብ (MiB)፣ ከ`0` በላይ መሆን አለበት፣ መነሻ `64`።
- `timeout_ms`፡ አንድ ጊዜ ስርጭት ማብሰር ገደብ (ሚሊሰከንድ)፣ ከ`0` በላይ መሆን አለበት፣ መነሻ `30000`።

## ባህላዊ የስራ ግድብ፡ cron.nt

የተኳራቢ ባህላዊ ስራ ማስተካከያ ዙር ምንጭ ማስተካከል።

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

ሜዳ መግለጫ፡

- `enabled`፡ የባህላዊ ማስተካኪ ይፈቀድ ወይም አይፈቀድም፣ ፋይል ካለ መነሻ `true`።
- `tick_ms`፡ የማስተካካይ ዙር ምርመራ ደረጃ (ሚሊሰከንድ)፣ ከ`0` በላይ መሆን አለበት፣ መነሻ `1000`።
- `max_concurrent`፡ አንድ ክፍል ውስጥ ረጅሙ የተኳራቢ ጥገኝ ስራ ቁጥር፣ ከ`0` በላይ መሆን አለበት፣ መነሻ `16`።

## ጽናት ስያሚ ለቀዳጅ፡ dns.nt

የቆሻሻ UDP/TCP ጽናት ስያሚ ለቀዳጅ አገልግሎት መፈቀድ።

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

ሜዳ መግለጫ፡

- `enabled`፡ የህያሚ ለቀዳጅ አገልግሎት ይፈቀድ ወይም አይፈቀድም፣ ፋይል ካለ መነሻ `true`።
- `listen_addr`፡ የመስማት IP አድራሻ።
- `listen_port`፡ የመስማት ፖርት።
- `max_udp_payload`፡ ረጅሙ የUDP መልስ ቁጥር ባይት ቁጥር።
- `rrl_per_sec`፡ የመልስ ፍጥነት ግደብ (በሰከንድ)።
- `cache_max_byte`፡ የመስከት ምንዛሪ ረጅም ገደብ (ባይት)።
- `soa_mname`፡ የSOA ዋና ህያሚ አቆፈላ ስም።
- `soa_rname`፡ የSOA አስተዳዳሪ ኢሜይል ህያሚ።
- `soa_serial`፡ የSOA ተከታታይ ቁጥር።
- `soa_refresh`፡ የSOA ማሻሻያ ጊዜ ልዩነት (ሰከንድ)።
- `soa_retry`፡ የSOA ዳግም ሙከራ ጊዜ ልዩነት (ሰከንድ)።
- `soa_expire`፡ የSOA ጊዜ ማብሰር (ሰከንድ)።
- `soa_minimum`፡ የSOA አላት መስክ አነስተኛው የመኖሪያ ጊዜ (ሰከንድ)።
- `root_base`፡ የሳፍራዊ ህያሚ መነሻ ድምጽ።

## ደብ ሰጊያ አገልግሎት፡ mail.nt

የገቢ ደብ መቀበል፣ የውጭ ደብ ማስገባት ከ ማስተላለፊያ HTTP መተላለፊያ መፈቀድ።

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

ሜዳ መግለጫ፡

- `enabled`፡ የደብ ሰጊያ አገልግሎት ይፈቀድ ወይም አይፈቀድም፣ ፋይል ካለ መነሻ `true`።
- `hostname`፡ ወደ ውጭ የሚታወቅ የደብ አቆፈላ ስም።
- `port_li`፡ የመስማት ፖርት፣ አንድ ጽሕፈት ወይም ጽሕፈት ዝርዝር ይደገፋል (ተለዋዋጭ ስም `ports`)፣ እያንዳንዱ የቀላቅ ፖርት ቁጥር መሆን አለበት።
- `max_msg_byte`፡ አንድ ደብ ረጅሙ ባይት ቁጥር።
- `auth_cache_ttl_ms`፡ የገቢ ምስክር መስክ ጊዜ ማብሰር (ሚሊሰከንድ)።
- `auth_cache_max_byte`፡ የገቢ ምስክር መስክ ረጅም ገደብ (ባይት)።
- `outbound_concurrency`፡ የውጭ ማስገባት ረጅሙ ተኳራብ ቁጥር።
- `tls_cert_path`፡ የደብ ሰጊያ አገልግሎት TLS ጥቅሰት መንገድ።
- `tls_key_path`፡ የደብ ሰጊያ አገልግሎት TLS ግላዊ ቁልፍ መንገድ።
- `tls_enabled`፡ TLS ይፈቀድ ወይም አይፈቀድ (ቦሊያን ጽሕፈት)።
- `mem_budget_byte`፡ የምንዛሪ በጅል ረጅም ገደብ (ባይት)።
- `max_received_hops`፡ ረጅሙ `Received` ዛፊት ቁጥር ገደብ።
- `strict_dmarc_temp_err`፡ DMARC ጊዜያዊ ስህተቶች በድንነት ሁኔታ ውስጥ እንደሚታተሙ (የቦሌያን ማግለጫ)።
- `fbl_local_parts`፡ የመልስ ሳርጌት የአካባቢ አድራሻ ዝርዝር (አንድ ማግለጫ ወይም የማግለጫ ዝርዝር)።
- `trusted_fbl_domains`፡ የተረጎጁ የመልስ ሳርጌት የዶሚይን ስም ዝርዝር (አንድ ማግለጫ ወይም የማግለጫ ዝርዝር)።
- `bucket_resource_id`፡ ጥሟ ጋር የተያያዘ የስሪት ቁጥር።
- `forward_http_listen`፡ የHTTP ማስተላለፊያ አገልግሎት የማዳመጥ አድራሻ (ቅኝ ሶኬት አድራሻ መሆን አለበት)።
- `forward_http_trust_proxy`፡ HTTP ማስተላለፊያ የተገላቢጦሽ ማስተላለፊያ ራሶችን እንደሚያወዳጅት (የቦሌያን ማግለጫ)።
- `public_base_url`፡ ወደ ውጭ የሚደረስ የሥር URL (በ `http://` ወይም በ `https://` መጀምር አለበት)።

## ታዋቂ የቦታ ተለዋዋጮች

- `ANYDB_CONF_DIR`፡ የቅንብር ፎልደር መስመርን ይገልጽ፤ በመከላከያ መስመር ላይ `--conf-dir` ሳይሰጥ ያሰራል፣ አልተገልጸም ብሎ በዘፈቀረ `/etc/anydb` ይነበባል።
- `ANYDB_POSTGRESQL_PASSWORD`፡ ዋናው የPostgreSQL የላዕለት ተጠቃሚ ሚስጥን ይገልጻል።
- የመሥርዕ HTTP መገቢያ ደግሞ የጋጭ ትንታኔ የቦታ ተለዋዋጮችን አይነበብም፤ በ `anydb init` ወይም በ `anydb recover-root` የሚሰጥ `adb1` ትንታኔ በ `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>` አማካኝነት ያስገቡ።
