# Production Cluster

Scale from a single node to a production cluster without swapping images or introducing external coordination components.

Simply prepare a [NestedText](https://nestedtext.org/) configuration directory on each host and place it under `/etc/anydb` to deploy a three-node symmetric high-availability cluster, or further split it into a storage-compute separation architecture by role.

Production environments support two installation methods: download the Linux binary package from GitHub Releases and manage it with systemd, or run containers directly with the official Docker image.

## Installing the Binary (Recommended for Production Bare Metal)

The following example downloads the archive for your architecture from GitHub Releases and verifies the SHA-256 digest. Replace `VERSION` with the target release version (e.g., `v0.1.0`) and `ARCH` with `x86_64` or `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

The archive is unpacked into the `anydb/` subdirectory to keep the current working directory clean. The internal structure is as follows:

- `anydb/anydbd`: the server daemon
- `anydb/anydb`: the command-line client and operational tooling
- `anydb/conf/`: the default single-node configuration directory (containing `node.nt`, `obj.nt`, `pg.nt`, and `s3.nt`)
- `anydb/anydb.service`: the systemd service unit template
- `anydb/LICENSE`: the open-source license

Install the binaries, configuration directory, and systemd service unit to system paths, and create the data directory:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

In production, set `ANYDB_POSTGRESQL_PASSWORD` via `/etc/default/anydb` or a systemd override file (`sudo systemctl edit anydb`) to avoid hard-coding the password into the unit file; obtain the root tenant `adb1` management token after initial deployment via `anydb init`.

See [Configuration File Reference](./config.md) for field meanings and default values in each configuration file.

## Port and Network Planning

Besides the externally facing ports (`5432`, `9000`, `9187`), inter-node QUIC communication occupies three consecutive UDP ports starting from `peer_listen` (default `9200` through `9202`).

Before deployment, open this range of UDP ports on the cluster internal firewall.

`admin_listen` provides health checks, monitoring metrics, and management APIs. In production, bind it to an internal or loopback address to avoid direct public exposure.

## Scenario 1: Three-Node Symmetric High-Availability Cluster

Assume three internal hosts: `10.0.0.1` (node 1), `10.0.0.2` (node 2), `10.0.0.3` (node 3), forming a three-replica witness quorum and a `2+1` erasure-coded object pool that tolerates a single-node failure without data loss or service interruption.

On node 1, create the configuration directory `./conf` and write the following four files:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 10.0.0.1:9187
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

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

On nodes 2 and 3, use the same directory structure, changing only `node_id`, `admin_listen`, and `peer_listen` in `node.nt` to node 2 values (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) and node 3 values (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`), respectively.

Start the service on all three hosts using either of the following methods.

Method A: Bare-metal systemd startup

Copy the configuration to `/etc/anydb`, write the database password into `/etc/default/anydb`, then start the service:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

You can also verify the startup command directly in the foreground:

```sh
anydbd --conf-dir /etc/anydb
```

Method B: Docker container startup

On each of the three hosts, mount the local configuration and data directories, and start the container in host network mode:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

After all three nodes have started, verify node readiness and witness quorum status:

First obtain management credentials from the one-time root tenant `adb1` token returned by a node, then run the following management API queries.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

At this point, writing data to port `5432` or `9000` on any node is automatically persisted across nodes via shard routing and the object layer; on the application side, front a standard Layer-4 load balancer to expose a unified entry point.

## Scenario 2: Storage-Compute Separation by Role

As business throughput continues to grow, you can decouple stateful storage from stateless compute entry points and scale each layer independently.

- Standalone stateless protocol gateway (e.g., node 4 at `10.0.0.4`):

  Disable local storage and consensus in `node.nt`, keep only a routing list pointing to the backend cluster, and place only `pg.nt` or `s3.nt` in the configuration directory.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 10.0.0.4:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Standalone async compaction node:

  Configure `compact.nt` on low-cost machines and run `anydbd --roles compact` or the standalone daemon `anydb-compactd`.

  Offload LSM merging and garbage collection from online query nodes.

- Cross-datacenter mutual TLS hardening:

  When nodes communicate over the public internet, you must configure the full `peer_ca_cert`, `peer_cert`, and `peer_key` in the `tls` section of `node.nt` to enable inter-node QUIC mutual authentication and encryption.

- Linux bare NVMe direct write:

  Production storage nodes can declare a raw block device path in `nvme_li` under `obj.nt`.

  When first initializing a blank raw disk, you must explicitly confirm device identity via `--roles obj --init-raw-cluster <32-digit hex cluster ID> --init-raw-device <major:minor:bytes>` to prevent accidental writes to the system disk.

## Next Steps

- [Initialization and Credential Management](./init.md): Complete unified full-engine initialization on cluster nodes via `admin_uds` and `anydb init`.
- [Provisioning PostgreSQL and Permissions](../pg/provision.md): Connect to the database, manage multi-organization resources, use built-in extensions, and query usage.
- [Provisioning and Deploying Object Storage](../storage/provision.md): Obtain access keys and read/write objects via AWS CLI or SDK.
- [Object Storage Online Scaling & Operations](../storage/ops.md): pre-checks, hot scaling, weighted traffic shifting, and graceful drain.
- [Function Runtime Provisioning & Deployment](../fn/provision.md): deploy functions, manage keys, and configure triggers.
- [Configuration File Reference](./config.md): complete documentation for all `.nt` configuration files and environment variables.
- [Architecture Overview](../arch/overview.md): Understand the layered design, multi-tenant governance, and how each layer integrates (see [Object Storage Layer](../arch/storage.md) and [Relational Database Layer](../arch/db.md)).
