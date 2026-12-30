# Sanggunian ng Configuration File

Ginagamit ng AnyDB ang [NestedText](https://nestedtext.org/) (`.nt`) na directory-style na configuration; ang lahat ng field ay sumasailalim sa strict-mode validation sa pag-startup, at ang maling spelling o hindi kilalang field ay direkta nang tatanggihan ang startup.

Ang priyoridad sa pag-parse ng configuration directory ay: command-line `--conf-dir` > environment variable `ANYDB_CONF_DIR` > default path `/etc/anydb`.

Ang `node.nt` sa loob ng directory ay kinakailangang file; ang iba pang `.nt` file ay maaaring ilagay ayon sa pangangailangan upang i-enable ang katumbas na role, o maaari ring isulat nang eksplisit sa file ang `enabled: false` upang i-disable ito.

## Kinakailangan: node.nt

Itinatakda ng `node.nt` ang pagkakakilanlan ng node, listening address, bilang ng core, seguridad sa transmission, consensus topology, at shared runtime parameters.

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

Mga karaniwang ginagamit na field sa top level:

- `node_id`: natatanging identifier ng node sa loob ng cluster; kinakailangan ng `anydbd` na maging non-negative integer, habang tinatanggap din ng `anydb-compactd` ang non-empty text.
- `worker_core_cnt`: bilang ng working core.
- `pin_cpu_li`: opsyonal, listahan ng CPU core binding na hiwalay-hiwalay ng comma (hal. `"1,2,3,4"`).
- `data_dir`: lokal na directory kung saan isasa-save ang data at metadata sa disk.
- `keyspace_prefix`: prefix para sa paghihiwalay ng logical key space na pinagsasaluhan ng bawat engine.
- `admin_listen`: HTTP management at probe listening address, na naglalaman ng `/livez`, `/healthz`, `/metrics`, at mga management interface; sa production environment, inirerekomendang i-bind sa internal network o local address.
- `admin_uds`: lokal na path ng Unix socket para sa management (ginagamit sa mga command para sa initialization at recovery).
- `node_key`: path ng file ng HMAC signing key ng node.
- `uds_dir`: lokal na directory ng Unix socket para sa protocol.
- `peer_listen`: pangunahing QUIC listening address para sa communication sa pagitan ng mga node.
- `peer_listen_li`: opsyonal, karagdagang listahan ng listening address para sa communication sa pagitan ng mga node (hindi maaaring walang laman o may duplicate).
- `advertise_endpoint_li`: listahan ng multi-plane endpoints na ipinapahayag ng node sa labas (bawat item ay sumusuporta sa `addr`, opsyonal na `net_class` na maaaring `private` o `public`, opsyonal na `planes` na maaaring `control` / `data` / `bulk` / `all`, opsyonal na `nic_group`, at opsyonal na `weight` na may default na `100`); ang `endpoint_li` ay lumang alias, at hindi dapat magkaroon ng salungatan ang dalawa.
- `peer_endpoint_li`: string ng mga peer address sa cluster na hiwalay-hiwalay ng comma.
- `shutdown_grace_ms`: window ng paghihintay para sa graceful shutdown drain (millisecond).
- `kv_enabled`: eksplisit na pagsasa kontrol kung i-e-enable ang KV role kapag hindi ipinasa ang `--roles`.
- `consensus_enabled`: eksplisit na pagsasa kontrol kung i-e-enable ang consensus role kapag hindi ipinasa ang `--roles`.
- `kv_peer_li`: listahan ng KV peer address na ginagamit sa cross-node routing.
- `obj_peer_li`: listahan ng object storage peer address na ginagamit sa cross-node routing.

Mga field para sa transmission security na `tls` (maaaring i-inherit ng bawat protocol module at i-override ayon sa pangangailangan):

- `tls.mode`: antas ng TLS, na may mga value na `disabled`, `allow`, o `require`; ang `tls_mode` sa top level ay alias nito, at hindi dapat magkaroon ng salungatan ang dalawa.
- `tls.cert`: path ng PEM certificate chain file; ang `tls_cert` sa top level ay alias nito.
- `tls.key`: path ng PEM private key file; ang `tls_key` sa top level ay alias nito.
- `tls.peer_ca_cert`: path ng CA file para sa pag-verify ng certificate chain, ginagamit sa mutual TLS sa pagitan ng mga node sa QUIC.
- `tls.peer_cert`: path ng certificate chain file na ginagamit sa communication sa pagitan ng mga node.
- `tls.peer_key`: path ng private key file na ginagamit sa communication sa pagitan ng mga node.
- Ang tatlong `peer_*` field ay dapat parehong i-configure o parehong iwanang walang laman; bawal na i-configure lamang ang bahagi o iwanang blangko. Kapag mayroong public-network reachable na advertise endpoint at naka-enable ang validation, lahat ng tatlo ay kinakailangan.

Mga sub-section para sa consensus at sharding na `consensus`:

- `cluster_id`: global at natatanging non-zero cluster identifier.
- `seed_li`: listahan ng seed node address na ginagamit sa pagsisimula o pagsali sa cluster.
- `witness_li`: listahan ng witness node address (`node_id@ip:port` o `ip:port`).
- `consensus_peer_li`: listahan ng consensus members (`node_id@ip:port`).
- `learner`: kung magsisimula bilang isang non-voting learner.
- `lease_ttl_ms`: tagal ng lease ng primary node (millisecond).
- `heartbeat_ms`: agwat ng consensus heartbeat (millisecond).
- `election_timeout_ms`: oras ng timeout sa election (millisecond).
- `shard_count`: bilang ng shard sa paunang initialization.
- `init_shard_li`: listahan ng shard number na eksplisit na iho-host sa startup.

Iba pang opsyonal na runtime sub-section:

- `storage`: kinakailangan ang `data_dir` at `peer_endpoint_li` na hiwalay-hiwalay ng comma.
- `autoid`: pag-optimize ng auto-increment number cache, na kinabibilangan ng `max_entry`, `min_step`, `max_step`, `max_step_i32`, at `ttl_ms`.
- `usage`: patakaran sa pag-flush at retention ng usage data, na kinabibilangan ng `flush_interval_ms`, `hourly_retention_day`, at `daily_retention_month`.

## Object Storage: obj.nt

Itinatakda nito ang lokal na pisikal na NVMe path, ang paunang erasure-coded storage pool, at ang mga address ng malalayong object node.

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

Paliwanag ng mga field:

- `enabled`: kung i-e-enable ang object storage role; kapag umiiral ang file, ang default ay `true`.
- `nvme_li`: listahan ng lokal na pisikal na NVMe directory o raw block device; bawat item ay kinakailangan ang `path`, at opsyonal ang `io_budget_cost`, `ec_k`, at `ec_m` (ang `ec_k` at `ec_m` ay dapat parehong isulat o parehong iwanang walang laman; kapag iiwanang walang laman, inaman ang mga geometry parameters mula sa unang storage pool).
- `pool_li`: listahan ng mga paunang storage pool; hindi maaaring walang laman o magkaroon ng duplicate ang pangalan ng pool. Bawat item ay kinabibilangan ng:
  - `name`: pangalan ng storage pool.
  - `ec`: erasure code ratio na `K+M` (kung saan `K >= 1`; para sa single-node direct write ay `1+0`); ang default na requirement ay `K + M <= 32`.
  - `allow_wide_ec`: kung pinapayagan ang wide-ratio erasure code na higit sa 32 na shard (maximum na `K + M <= 255`).
  - `stripe_byte`: Bilang byte ng striping unit, dapat higit sa `0`, default ay `65536`.
  - `weight`: Timbang ng write scheduling, dapat higit sa `0`, default ay `100`.
  - `tier`: Label ng storage tier, hindi maaaring walang nilalaman, default ay `standard`.
- `obj_peer_li`: Listahan ng mga address ng karagdagang remote object storage node.

## PostgreSQL protocol: pg.nt

Buksan ang PostgreSQL wire protocol listener.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Paliwanag ng mga field:

- `enabled`: Kung inaakto ang PostgreSQL gateway; default ay `true` kung umiiral ang file.
- `plain_listen`: Plain-text TCP listen address.
- `tls_listen`: Hiwalay na TLS listen address; pagkatapos i-configure, kailangang ang valid na TLS mode ay `allow` o `require` at may `cert` at `key`.
- `uds_dir`: Unix socket directory na bumabago sa `node.nt`.
- `tls`: Hiwalay na TLS override section, pinagkuhanan mula sa `tls` default configuration ng `node.nt`.
- `default_org_timeout`: Default na statement timeout limit (millisecond).

## S3 object storage gateway: s3.nt

Buksan ang S3-compatible na object storage HTTP gateway.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Paliwanag ng mga field:

- `enabled`: Kung inaakto ang S3 gateway; default ay `true` kung umiiral ang file.
- `listen`: S3 HTTP listen address (alias ng `plain_listen`; hindi dapat magka-collide kung magkasabay na in-configure).
- `plain_listen`: Ekspletong plain-text listen address.
- `virtual_host_domain_li`: Listahan ng domain sa virtual-host mode; ang kasalukuyang embedded gateway ay may suporta lamang sa 1 non-empty domain.

Ang mga sumusunod na field ay nasa configuration schema definition ngunit hindi pa suportado ng kasalukuyang embedded S3 gateway; kung may non-empty na value sa pag-start, itutang: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (may mga sub-item na `name`, `pool`, `ec`, `allow_wide_ec`).

## Background compaction: compact.nt

Buksan ang stateless na background LSM merge at orphan file reclamation role.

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

Paliwanag ng mga field:

- `enabled`: Kung inaakto ang compaction role; default ay `true` kung umiiral ang file.
- `work_dir`: Opsyon, lokal na sub-compaction sorting temp directory (hindi maaaring walang nilalaman kung punan).
- `poll_ms`: Task polling interval (millisecond), dapat higit sa `0`, default ay `1000`.
- `heartbeat_ms`: Lease heartbeat interval (millisecond), dapat higit sa `0`, default ay `2000`.
- `lease_timeout_ms`: Lease expiry time (millisecond), dapat mahigit sa `heartbeat_ms`, default ay `10000`.
- `gc_grace_ms`: Grace period para sa ligtas na pag-reclaim ng expired SST (millisecond), dapat higit sa `0`, default ay `60000`.
- `max_job_cnt`: Maximum na concurrent compaction task sa isang cycle, dapat higit sa `0`, default ay `4`.
- `bottommost_level`: Pinakamababang LSM level na target ng compaction, dapat higit sa `0`, default ay `6`.

## Serverless function runtime: worker.nt

I-configure ang resource guardrails ng mga isolated na serverless function instance.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Paliwanag ng mga field:

- `enabled`: Kung inaakto ang function runtime; default ay `true` kung umiiral ang file.
- `max_workers`: Maximum na concurrent instance per core, dapat higit sa `0`, default ay `8`.
- `mem_limit_mb`: Memory limit per instance (MiB), dapat higit sa `0`, default ay `64`.
- `timeout_ms`: Timeout limit per execution (millisecond), dapat higit sa `0`, default ay `30000`.

## Scheduled tasks: cron.nt

I-configure ang mga parameter ng distributed scheduled task scheduling loop.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Paliwanag ng mga field:

- `enabled`: Kung inaakto ang scheduled scheduler; default ay `true` kung umiiral ang file.
- `tick_ms`: Scheduling loop check step (millisecond), dapat higit sa `0`, default ay `1000`.
- `max_concurrent`: Maximum na concurrent triggered task per instance, dapat higit sa `0`, default ay `16`.

## Authoritative domain resolution: dns.nt

Buksan ang built-in UDP/TCP authoritative domain resolution service.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Paliwanag ng mga field:

- `enabled`: Kung inaakto ang domain resolution service; default ay `true` kung umiiral ang file.
- `listen_addr`: Listen IP address.
- `listen_port`: Listen port.
- `max_udp_payload`: Maximum na UDP response payload sa bytes.
- `rrl_per_sec`: Response rate limit (bawat segundo).
- `cache_max_byte`: Maximum na cache memory (bytes).
- `soa_mname`: Pangalan ng SOA primary domain server.
- `soa_rname`: Domain ng administrator email ng SOA.
- `soa_serial`: SOA serial number.
- `soa_refresh`: SOA refresh interval (second).
- `soa_retry`: SOA retry interval (second).
- `soa_expire`: SOA expiry time (second).
- `soa_minimum`: Minimum na negative cache TTL ng SOA (second).
- `root_base`: Root domain base prefix.

## Email service: mail.nt

Buksan ang inbound mail receiving, outbound mail sending, at forwarding HTTP interface.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Paliwanag ng mga field:

- `enabled`: Kung inaakto ang email service; default ay `true` kung umiiral ang file.
- `hostname`: Email hostname na ipinapahiwatig sa labas.
- `port_li`: Listen port, tumatanggap ng iisang string o list ng string (alias ay `ports`), bawat item ay dapat valid na port number.
- `max_msg_byte`: Maximum na byte ng isang email.
- `auth_cache_ttl_ms`: Auth cache validity period (millisecond).
- `auth_cache_max_byte`: Maximum na auth cache size (bytes).
- `outbound_concurrency`: Maximum na concurrent outbound delivery.
- `tls_cert_path`: TLS certificate path ng email service.
- `tls_key_path`: TLS private key path ng email service.
- `tls_enabled`: Kung inaakto ang TLS (boolean string).
- `mem_budget_byte`: Maximum na memory budget (bytes).
- `max_received_hops`: Maximum na `Received` hop limit.
- `strict_dmarc_temp_err`: Kung tinutugunan ang DMARC temporary errors sa strict mode (boolean string).
- `fbl_local_parts`: Listahan ng mga lokal na address ng feedback loop (tumatanggap ng isang string o listahan ng strings).
- `trusted_fbl_domains`: Listahan ng mga tiwala na domain ng feedback loop (tumatanggap ng isang string o listahan ng strings).
- `bucket_resource_id`: Resource ID ng nakauugnay na storage bucket.
- `forward_http_listen`: Listen address ng HTTP forward service (kailangang lehitimeng socket address).
- `forward_http_trust_proxy`: Kung tinapatan ang reverse proxy headers ng HTTP forward service (boolean string).
- `public_base_url`: Pampublikong base URL (kailangang nagsimula sa `http://` o `https://`).

## Mga karaniwang environment variable

- `ANYDB_CONF_DIR`: Nagtatakda ng path ng configuration directory; nasisagawa kapag hindi binigay ang `--conf-dir` sa command line, at nanghihiling sa `/etc/anydb` bilang default kapag hindi inilagay.
- `ANYDB_POSTGRESQL_PASSWORD`: Nagtatakda ng password ng default na super user ng PostgreSQL.
- Hindi na binabasa ng administratibong HTTP interface ang static token environment variable; gumamit ng `adb1` token na isinumite ng `anydb init` o `anydb recover-root`, at ilagay ito sa pamamagitan ng `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
