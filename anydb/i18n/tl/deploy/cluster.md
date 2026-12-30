# Online na Klaster

Mula sa single-node hanggang sa online na klaster, walang kailangang palitan na image o dagdag na external coordination component.

Sagadat lamang ang isang [NestedText](https://nestedtext.org/) configuration directory para sa bawat host at ilagay sa `/etc/anydb`, at maaaring i-deploy ang three-node symmetric high-availability klaster, o higit pa, itabi ayon sa role para sa storage-compute separation architecture.

Sa online environment, parehong sinusuportahan ang dalawang paraan ng pag-install: i-download ang Linux binary package sa pamamagitan ng GitHub Releases at payagan ng systemd, o gamitin ang opisyal na Docker image para sa pagpapatakbo ng container.

## Pag-install ng Binary (Recomendado para sa Online na Bare Metal)

Ang sumusunod na halimbawa ay i-download ang compressed archive na angkop sa architecture mula sa GitHub Releases at i-verify ang SHA-256 checksum. Palitan ang `VERSION` sa target release version number (hal. `v0.1.0`) at ang `ARCH` sa `x86_64` o `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Tiisang i-extract ang compressed archive sa `anydb/` subdirectory upang maiwasan ang pag-aapekto sa kasalukuyang working directory. Ang internal na istruktura ay nasa ibaba:

- `anydb/anydbd`: Pangunahing serbisyo ng server
- `anydb/anydb`: Command-line client at operational tools
- `anydb/conf/`: Default na single-node configuration directory (naka-include ang `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: Template ng systemd service unit
- `anydb/LICENSE`: Open-source license

I-install ang binary, configuration directory, at systemd service unit sa system path, at lumikha ng data directory:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Sa production environment, i-configure ang `ANYDB_POSTGRESQL_PASSWORD` sa pamamagitan ng `/etc/default/anydb` o systemd override file (`sudo systemctl edit anydb`), upang maiwasan ang pag-hardcode ng password sa unit file; ang admin token ng root tenant `adb1` ay kuwenta gamit ang `anydb init` pagkatapos ng unang deployment.

Ang kahulugan ng bawat field at default values sa mga configuration file ay nasa [Configuration File Reference](./config.md).

## Port at Network Planning

Bukod sa public ports (`5432`, `9000`, `9187`), ang inter-node QUIC communication ay gumagamit ng tatlong consecutive UDP ports simula sa `peer_listen` (default `9200` hanggang `9202`).

Bago mag-deploy, i-allow ang mga UDP ports na ito sa cluster internal network firewall.

Ang `admin_listen` ay naglalabas ng health checks, monitoring metrics, at admin interfaces. Sa online environment, i-bind sa internal network o localhost address, upang maiwasan ang direktang pag-expose sa public internet.

## Scenario 1: Tatlong-Node Symmetric High-Availability Klaster

Ipag-isip na ang tatlong internal network hosts na `10.0.0.1` (Node 1), `10.0.0.2` (Node 2), at `10.0.0.3` (Node 3) ay magkakasama upang bumuo ng three-replica witness consensus at `2+1` erasure-coded object pool, na tumatanggap sa pag-down ng isa lang node nang walang pagkawala ng data at walang pagwawakas ng serbisyo.

Sa Node 1, lumikha ng configuration directory na `./conf` at isulat ang apat na file na nasa ibaba:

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

Sa Node 2 at Node 3, gamitin ang parehong directory, ngunit palitan lang ang `node_id`, `admin_listen`, at `peer_listen` sa `node.nt` para sa Node 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) at Node 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Patakbuhin ang serbisyo sa tatlong hosts gamit ang alinman sa mga paraang nasa ibaba.

Paraan A: Bare-metal na systemd pagpapatakbo

Kopyahin ang configuration sa `/etc/anydb`, isulat ang database password sa `/etc/default/anydb`, at patakbuhin:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Pwede ring direktang i-verify ang start command sa foreground:

```sh
anydbd --conf-dir /etc/anydb
```

Paraan B: Docker container pagpapatakbo

Sa bawat isa ng tatlong hosts, i-mount ang local configuration at data directories, at patakbuhin ang container gamit ang host network mode:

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

Pagkatapos nakatakbo na ang lahat ng tatlong node, i-verify ang node readiness status at witness consensus status:

Kuwenta muna ang admin credentials mula sa one-time root tenant `adb1` token sa response ng node, bago patakbuhin ang mga admin interface queries na nasa ibaba.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Sa panahong ito, ang pag-write ng data sa `5432` o `9000` port ng kahit anong node ay awtomatikong magagawa ang cross-node persistence sa pamamagitan ng sharding router at object layer; sa business side, sapat na ang pag-attach ng regular na Layer 4 load balancer sa front-end upang magbigay ng unified entry point.

## Scenario 2: Klaster na Itabi Ayon sa Role para sa Storage-Compute Separation

Kapag patuloy na lumalaki ang business throughput, maaaring hiwalay-hiwalay na i-deploy ang stateful storage at stateless compute entry points, at mag-ayon na mag-scale-up o scale-down ng bawat layer.

- Hiwalay na stateless protocol gateway (hal. Node 4 `10.0.0.4`):

  Sa `node.nt`, patayin ang local storage at consensus, at panatilihin lamang ang routing list na tumutukoy sa backend klaster, at ilagay lamang ang `pg.nt` o `s3.nt` sa configuration directory.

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

- Hiwalay na asynchronous compaction node:

  Sa low-cost machine, i-configure ang `compact.nt`, patakbuhin ang `anydbd --roles compact` o standalone daemon na `anydb-compactd`.

  Ilipat ang LSM merge at garbage collection mula sa online query nodes.

- Cross-datacenter Mutual TLS Hardening:

  Kapag nag-uugnay ang mga node sa pamamagitan ng public internet, kailangang i-configure ang kumpletong `peer_ca_cert`, `peer_cert`, at `peer_key` sa `tls` section ng `node.nt`, upang i-enable ang inter-node QUIC mutual authentication at encryption.

- Linux Raw NVMe Direct Write:

  Ang production storage nodes ay maaaring ideklara ang raw block device path sa `nvme_li` ng `obj.nt`.

  Sa unang pag-init ng blank na raw disk, kailangang gamitin ang `--roles obj --init-raw-cluster <32-bit hex cluster ID> --init-raw-device <major:minor:bytes>` upang eksplistong apatuhin ang device identity at maiwasan ang aksidenteng pag-write sa system disk.

## Susunang Hakbang

- [Initialization at Credential Management](./init.md): Sa klaster node, i-complete ang unified initialization ng lahat ng engine gamit ang `admin_uds` at `anydb init`.
- [PostgreSQL Provisioning at Permissions](../pg/provision.md): Konektahan ang database, pamahalaan ang multi-organization resources, gamitin ang built-in extensions at i-query ang usage.
- [Object Storage Provisioning at Deployment](../storage/provision.md): Kuwenta ang access keys at gamitin ang AWS CLI o SDK para sa pagbabasa at pagsulat ng objects.
- [Object Storage Online Scaling at Operations](../storage/ops.md): Pre-check, hot scaling, weighted traffic diversion, at graceful drain.
- [Function Runtime Provisioning at Deployment](../fn/provision.md): I-deploy ang functions, pamahalaan ang keys, at i-configure ang triggers.
- [Configuration File Reference](./config.md): Tingnan ang kumpletong paliwanag ng lahat ng `.nt` configuration files at environment variables.
- [Pangkalahatang Arkitektura](../arch/overview.md): Alamin ang layered design, multi-tenant governance, at ang mga paraan ng integrasyon ng bawat layer (para sa detalye, tingnan ang [Object Storage Layer](../arch/storage.md) at [Relational Database Layer](../arch/db.md)).
