# Configuration File Reference

AnyDB uses [NestedText](https://nestedtext.org/)(`.nt`) directory-based configuration; all fields undergo strict-mode validation at startup, and typos or unknown fields will cause startup to be rejected outright.

Configuration directory resolution priority: command-line `--conf-dir` > environment variable `ANYDB_CONF_DIR` > default path `/etc/anydb`.

`node.nt` within the directory is mandatory; other `.nt` files enable their corresponding roles simply by being placed in the directory, or can be explicitly disabled by writing `enabled: false` in the file.

## Required: node.nt

`node.nt` defines node identity, listen addresses, core count, transport security, consensus topology, and shared runtime parameters.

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

Common top-level fields:

- `node_id`: unique node identifier within the cluster; `anydbd` requires a non-negative integer, while `anydb-compactd` also accepts non-empty text.
- `worker_core_cnt`: number of worker cores.
- `pin_cpu_li`: optional, comma-separated CPU core binding list (e.g., `"1,2,3,4"`).
- `data_dir`: local directory for persisting data and metadata.
- `keyspace_prefix`: logical key-space isolation prefix shared across engines.
- `admin_listen`: HTTP admin and probe listen address providing `/livez`, `/healthz`, `/metrics`, and management endpoints; binding to an internal or localhost address is recommended in production.
- `admin_uds`: local admin Unix socket path (used for initialization and recovery commands).
- `node_key`: path to the node's HMAC signing key file.
- `uds_dir`: directory for local protocol Unix sockets.
- `peer_listen`: primary QUIC listen address for inter-node communication.
- `peer_listen_li`: optional, additional inter-node listen address list (must not be empty or contain duplicates).
- `advertise_endpoint_li`: list of multi-plane endpoints this node advertises externally (each entry supports `addr`, optional `net_class` with values `private` or `public`, optional `planes` with values `control` / `data` / `bulk` / `all`, optional `nic_group`, optional `weight` defaulting to `100`); `endpoint_li` is a legacy alias, and the two must not conflict.
- `peer_endpoint_li`: comma-separated string of cluster peer addresses.
- `shutdown_grace_ms`: drain window for graceful shutdown (milliseconds).
- `kv_enabled`: explicitly controls whether the KV role is enabled when `--roles` is not specified.
- `consensus_enabled`: explicitly controls whether the consensus role is enabled when `--roles` is not specified.
- `kv_peer_li`: list of KV peer addresses used for cross-node routing.
- `obj_peer_li`: list of object storage peer addresses used for cross-node routing.

Transport security fields under `tls` (inherited by each protocol module and overridable as needed):

- `tls.mode`: TLS level, taking `disabled`, `allow`, or `require`; top-level `tls_mode` is an alias, and the two must not conflict.
- `tls.cert`: path to the PEM certificate chain file; top-level `tls_cert` is an alias.
- `tls.key`: path to the PEM private key file; top-level `tls_key` is an alias.
- `tls.peer_ca_cert`: path to the CA file for verifying certificate chains, used for mutual TLS over QUIC between nodes.
- `tls.peer_cert`: path to the certificate chain file used for this node's inter-node communication.
- `tls.peer_key`: path to the private key file used for this node's inter-node communication.
- The three `peer_*` fields above must be configured together or omitted together; configuring only a subset or leaving any blank is not allowed. When a publicly reachable advertised endpoint exists and verification is enabled, all three are mandatory.

Consensus and sharding sub-fields under `consensus`:

- `cluster_id`: globally unique non-zero cluster identifier.
- `seed_li`: list of seed node addresses used when bootstrapping or joining the cluster.
- `witness_li`: list of witness node addresses (`node_id@ip:port` or `ip:port`).
- `consensus_peer_li`: list of consensus members (`node_id@ip:port`).
- `learner`: whether to start as a non-voting learner.
- `lease_ttl_ms`: leader lease TTL (milliseconds).
- `heartbeat_ms`: consensus heartbeat interval (milliseconds).
- `election_timeout_ms`: election timeout (milliseconds).
- `shard_count`: number of shards during bootstrap initialization.
- `init_shard_li`: list of shard IDs explicitly hosted at startup.

Other optional runtime sub-sections:

- `storage`: contains `data_dir` and a comma-separated `peer_endpoint_li`.
- `autoid`: auto-increment ID cache tuning, containing `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: metering persistence and retention policies, containing `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Object Storage: obj.nt

Defines local physical NVMe paths, initial erasure-coded storage pools, and remote object node addresses.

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

Field descriptions:

- `enabled`: whether to enable the object storage role; defaults to `true` when the file is present.
- `nvme_li`: list of local physical NVMe directories or raw block devices; each entry includes the required `path` plus optional `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` and `ec_m` must be provided as a pair or omitted together; when omitted, they inherit the geometry parameters of the first storage pool).
- `pool_li`: list of initial storage pools; pool names must not be empty or duplicated; each entry includes:
  - `name`: storage pool name.
  - `ec`: erasure-coding ratio `K+M` (`K >= 1`; single-node direct write is `1+0`); the default requirement is `K + M <= 32`.
  - `allow_wide_ec`: whether to allow wide-ratio erasure coding exceeding 32 shards (maximum `K + M <= 255`).
  - `stripe_byte`: The number of bytes per stripe unit, which must be greater than `0`. The default is `65536`.
  - `weight`: The write scheduling weight, which must be greater than `0`. The default is `100`.
  - `tier`: The storage tier label, which cannot be empty. The default is `standard`.
- `obj_peer_li`: A list of additional remote object storage node addresses.

## PostgreSQL protocol: pg.nt

Enable the PostgreSQL wire protocol listener.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Field descriptions:

- `enabled`: Whether to enable the PostgreSQL gateway. If the file exists, the default is `true`.
- `plain_listen`: The plaintext TCP listen address.
- `tls_listen`: A separate TLS listen address. When configured, the effective TLS mode must be `allow` or `require`, and both `cert` and `key` must be provided.
- `uds_dir`: Overrides the Unix socket directory specified in `node.nt`.
- `tls`: A separate TLS override section that inherits the default `tls` configuration from `node.nt`.
- `default_org_timeout`: The default statement timeout limit (in milliseconds).

## S3 object storage gateway: s3.nt

Enable an S3-compatible object storage HTTP gateway.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Field descriptions:

- `enabled`: Whether to enable the S3 gateway. If the file exists, the default is `true`.
- `listen`: The S3 HTTP listen address (an alias for `plain_listen`; if both are configured, they must not conflict).
- `plain_listen`: An explicit plaintext listen address.
- `virtual_host_domain_li`: A list of domain names for virtual host mode. The current embedded gateway supports at most one non-empty domain name.

The following fields have been written into the configuration mode definition but are not yet supported by the current embedded S3 gateway. If non-empty values are provided at startup, they will be rejected: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, and `storage_class_li` (whose sub-items include `name`, `pool`, `ec`, and `allow_wide_ec`).

## Background compaction: compact.nt

Enable a stateless background role for LSM merging and orphaned file reclamation.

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

Field descriptions:

- `enabled`: Whether to enable the compaction role. If the file exists, the default is `true`.
- `work_dir`: Optional. A local subdirectory for temporary compaction sorting (must not be empty if specified).
- `poll_ms`: The task polling interval (in milliseconds), which must be greater than `0`. The default is `1000`.
- `heartbeat_ms`: The lease heartbeat interval (in milliseconds), which must be greater than `0`. The default is `2000`.
- `lease_timeout_ms`: The lease expiration time (in milliseconds), which must be strictly greater than `heartbeat_ms`. The default is `10000`.
- `gc_grace_ms`: The grace period for safely reclaiming expired SSTs (in milliseconds), which must be greater than `0`. The default is `60000`.
- `max_job_cnt`: The maximum number of concurrent compaction tasks per round, which must be greater than `0`. The default is `4`.
- `bottommost_level`: The target bottommost LSM level for compaction, which must be greater than `0`. The default is `6`.

## Serverless function runtime: worker.nt

Configure resource guards for serverless function isolation instances.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Field descriptions:

- `enabled`: Whether to enable the function runtime. If the file exists, the default is `true`.
- `max_workers`: The maximum number of concurrent instances per core, which must be greater than `0`. The default is `8`.
- `mem_limit_mb`: The memory limit per instance (in MiB), which must be greater than `0`. The default is `64`.
- `timeout_ms`: The timeout limit for a single execution (in milliseconds), which must be greater than `0`. The default is `30000`.

## Scheduled tasks: cron.nt

Configure parameters for the distributed scheduled task scheduling loop.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Field descriptions:

- `enabled`: Whether to enable the scheduled task scheduler. If the file exists, the default is `true`.
- `tick_ms`: The step interval for scheduling loop checks (in milliseconds), which must be greater than `0`. The default is `1000`.
- `max_concurrent`: The maximum number of concurrently triggered tasks per instance, which must be greater than `0`. The default is `16`.

## Authoritative domain name resolution: dns.nt

Enable the built-in UDP/TCP authoritative domain name resolution service.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Field descriptions:

- `enabled`: Whether to enable the domain name resolution service. If the file exists, the default is `true`.
- `listen_addr`: The listen IP address.
- `listen_port`: The listen port.
- `max_udp_payload`: The maximum size of a UDP response payload (in bytes).
- `rrl_per_sec`: The response rate limit (per second).
- `cache_max_byte`: The maximum memory for the cache (in bytes).
- `soa_mname`: The SOA primary nameserver domain name.
- `soa_rname`: The SOA administrator email domain name.
- `soa_serial`: The SOA serial number.
- `soa_refresh`: The SOA refresh interval (in seconds).
- `soa_retry`: The SOA retry interval (in seconds).
- `soa_expire`: The SOA expiration time (in seconds).
- `soa_minimum`: The SOA negative caching minimum TTL (in seconds).
- `root_base`: The root domain base prefix.

## Mail service: mail.nt

Enable HTTP interfaces for receiving incoming mail, sending outgoing mail, and forwarding.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Field descriptions:

- `enabled`: Whether to enable the mail service. If the file exists, the default is `true`.
- `hostname`: The mail hostname announced to the outside.
- `port_li`: The listen port(s), which can be a single string or a list of strings (alias: `ports`). Each entry must be a valid port number.
- `max_msg_byte`: The maximum size of a single email (in bytes).
- `auth_cache_ttl_ms`: The TTL for the authentication cache (in milliseconds).
- `auth_cache_max_byte`: The maximum size of the authentication cache (in bytes).
- `outbound_concurrency`: The maximum number of concurrent outbound deliveries.
- `tls_cert_path`: The TLS certificate path for the mail service.
- `tls_key_path`: The TLS private key path for the mail service.
- `tls_enabled`: Whether to enable TLS (a boolean string).
- `mem_budget_byte`: The maximum memory budget (in bytes).
- `max_received_hops`: The maximum allowed number of `Received` hops.
- `strict_dmarc_temp_err`: Whether DMARC temporary errors are handled in strict mode (boolean string).
- `fbl_local_parts`: List of feedback loop local addresses (supports a single string or a list of strings).
- `trusted_fbl_domains`: List of trusted feedback loop domains (supports a single string or a list of strings).
- `bucket_resource_id`: Resource ID of the associated bucket.
- `forward_http_listen`: Listen address for the HTTP forwarding service (must be a valid socket address).
- `forward_http_trust_proxy`: Whether HTTP forwarding trusts reverse proxy headers (boolean string).
- `public_base_url`: Public base URL (must start with `http://` or `https://`).

## Common environment variables

- `ANYDB_CONF_DIR`: Specifies the configuration directory path; takes effect when `--conf-dir` is not passed on the command line, and defaults to `/etc/anydb` when unset.
- `ANYDB_POSTGRESQL_PASSWORD`: Sets the default PostgreSQL superuser password.
- The admin HTTP interface no longer reads static token environment variables; use the `adb1` token issued by `anydb init` or `anydb recover-root`, passed via `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
