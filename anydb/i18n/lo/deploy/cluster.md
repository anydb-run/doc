# ຄລັສເຕີເດີມ

ຈາກມາຊິນດຽວໆສູງຂຶ້ນເປັນຄລັສເຕີເດີມ ໂດຍບໍ່ຕ້ອງປ່ຽນເອີເມຈ ຫຼື ເພີ່ມອົງປະກອບປະສານການພາຍນອກ.

ພຽງແຕ່ທຳການ ລະບຽບ [NestedText](https://nestedtext.org/) ຕາມທຳນຽບແຕ່ລະມາຊິນ ແລະ ບັນທຶກໄວ້ທີ່ `/etc/anydb` ກໍສາມາດຕິດຕັ້ງຄລັສເຕີໄຮ ເອີວ ແບບສາມໂຊດ໌ທີ່ຄືກັນ ຫຼື ແບ່ງອອກຕາມບົດບາດເປັນສາຍໂຄງສ້າງແຍກສະຖານທີ່ເກັບຮັກສາກັບສະຖານທີ່ຄິດໄລ່.

ແນວຕາມເດີມຮອງຮັບຮູບແບບການຕິດຕັ້ງສອງຢ່າງ: ດາວໂຫລດແບບ Linux ຈາກ GitHub Releases ແລະ ໃຫ້ systemd ດູແລ ຫຼື ໃຊ້ເອີເມຈ Docker ທາງການເພື່ອດຳເນີນຕຳແໜ່ງ.

## ຕິດຕັ້ງ binary (ແນະນຳໃຫ້ໃຊ້ໃນແນວຕາມເດີມ ແບບ bare metal)

ຕົວຢ່າງລຸ່ມນີ້ ດາວໂຫລດ compressed ຈາກ GitHub Releases ຕາມຕັກກິດສະໄຕ ແລະ ກວດສອບ SHA-256 checksum. ກະລຸນາແທນ `VERSION` ເປັນ version ທີ່ຕ້ອງການ (ເຊັ່ນ `v0.1.0`) ແລະ `ARCH` ເປັນ `x86_64` ຫຼື `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

compressed ທຸກອັນ ແກຜ່ວໄວ້ໃນ `anydb/` ຕາມພາຍໃນ ເພື່ອບໍ່ໃຫ້ເກີດບັນຫາກັບ working directory ທີ່ໃຊ້ງານ, ໂຄງສ້າງພາຍໃນແບ່ງຄັດເຊັ່ນ:

- `anydb/anydbd`: ໂປຣກຣາມຫຼັກດ້ານເຊີເວີ
- `anydb/anydb`: command-line client ແລະ ອຸປະກອນດຳເນີນງານ
- `anydb/conf/`: ໂທລະການຕັ້ງຄ່າດ້ວຍຕົນເອງສຳລັບມາຊິນດຽວ (ປະກອບມີ `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: ໂທລະການ template ຂອງ systemd service unit
- `anydb/LICENSE`: ແຄມການ open-source

ບັນທຶກ binary, ຕາມພາຍໃນ configuration, ແລະ systemd service unit ເຂົ້າໄປໃນ system paths, ແລະ ສ້າງ data directory:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

ໃນ production, ຕັ້ງ `ANYDB_POSTGRESQL_PASSWORD` ຜ່ານ `/etc/default/anydb` ຫຼື systemd override file (`sudo systemctl edit anydb`), ເພື່ອບໍ່ໃຫ້ password ຖືກ hard-coded ເຂົ້າໃນ unit file; root tenant `adb1` admin token ຕ້ອງໄດ້ຮັບຜ່ານ `anydb init` ຫຼັງຈາກການຕິດຕັ້ງຄັ້ງທຳອິດ.

ຄຳອະທິບາຍຂອງຕົວເລກໃນ configuration file ແລະ ຕົວເລກດຳເນີນງານຕາມດີເດີດ ລາຍລະອຽດໃນ [Configuration Reference](./config.md).

## ຕັ້ງຄ່າ port ແລະ network plan

ຕົວເລກ port ທີ່ສະແດງໃຫ້ເຫັນ (`5432`, `9000`, `9187`), ສຳລັບ communication ລະຫວ່າງ nodes ຜ່ານ QUIC ຈະໃຊ້ UDP ports ທີ່ຕິດຕໍ່ກັນ 3 ຕົວ ຕັ້ງແຕ່ `peer_listen` (ດຳເນີນງານຕາມດີເດີດ `9200` ຫາ `9202`).

ກ່ອນ deploy, ກະລຸນາ ການແຈ່ໄວ້ UDP ports ງານຕ່າງໆໃນ internal cluster firewall.

`admin_listen` ສະເໜີ health check, metrics ແລະ admin interface. ໃນ production, ກະລຸນາ bind ກັບ internal ຫຼື local address, ເພື່ອບໍ່ໃຫ້ expose ໄປ public internet.

## ແບບ 1: ສາມ nodes ສາມາດແກ້ໄຂໄດ້ແບບສົມດຸນ

ເມື່ອມີ internal hosts ສາມຕົວ ຄື `10.0.0.1` (node 1), `10.0.0.2` (node 2), `10.0.0.3` (node 3), ທັງສາມໂຊດ໌ຈະເຮັດໜ້າທີ່ເປັນ three-replica witness consensus ແລະ 2+1 erasure coding object pool, ບໍ່ສູນເສຍ data ແລະ ບໍ່ຢຸດ service ເມື່ອມີ node ຕົວດຽວ stop.

ສ້າງຕາມພາຍໃນ `./conf` ໃນ node 1, ແລະ ຂຽນ files ລຸ່ມນີ້:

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

ໃນ node 2 ແລະ node 3 ໃຊ້ຕາມພາຍໃນດຽວກັນ, ພຽງແຕ່ປ່ຽນ `node_id`, `admin_listen` ແລະ `peer_listen` ໃນ `node.nt` ເປັນ node 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) ແລະ node 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

ສາມ hosts ທັງສາມ ຕ້ອງໄດ້ເລີ່ມ service ໂດຍຮູບແບບໃດໃນຕົວເລກລຸ່ມນີ້.

ແບບ A: ເລີ່ມໂດຍ systemd ໃນ bare metal

copy ຕາມພາຍໃນໄປໃຫ້ `/etc/anydb`, ຂຽນ database password ໃນ `/etc/default/anydb` ກ່ອນເລີ່ມ:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

ເກັດໄດ້ກວດສອບເລີ່ມ command ໃນ foreground ໄດ້ໂດຍກົງ:

```sh
anydbd --conf-dir /etc/anydb
```

ແບບ B: ເລີ່ມໂດຍ Docker container

ໃນ hosts ທັງສາມ, mount ຕາມພາຍໃນ ແລະ data ຕາມພາຍໃນ ເຂົ້າໄປໃນ container, ເລີ່ມ container ໃນ host network mode:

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

ຫຼັງຈາກ nodes ທັງສາມເລີ່ມຂຶ້ນ, ກວດສອບ node ready state ແລະ witness consensus state:

ກ່ອນ ຮັບ admin credentials ຈາກ one-time root tenant `adb1` token ໃນ node response, ຈາກນັ້ນ ຕັ້ງ admin query ລຸ່ມນີ້.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

ຫຼັງຈາກນີ້, ຖ້າຂຽນ data ໄປໃນ `5432` ຫຼື `9000` port ຂອງ node ໃດກໍໄດ້, ມັນຈະຜ່ານ sharding route ແລະ object layer ເພື່ອ auto-persist ທັງໄປ nodes ອື່ນໆ; application layer ໃຊ້ four-layer load balancer ເພື່ອສະເໜີ unified entrance.

## ແບບ 2: ແບ່ງຕາມບົດບາດເປັນ cluster ແຍກສະຖານທີ່ເກັບຮັກສາກັບສະຖານທີ່ຄິດໄລ່

ເມື່ອ throughput ຂອງ business ເຕີບໃຫຍ່ສືບຕໍ່, ສາມາດແຍກ stateful storage ແລະ stateless compute entrance ອອກຈາກກັນໄດ້, ຕະກັບໃນແຕ່ລະລັດສາມາດ scale ເຂົ້າ-ອອກໄດ້ເອງ.

- Stateless protocol gateway ທາງດຽວ (ເຊັ່ນ node 4 `10.0.0.4`):

  ໃນ `node.nt`, ເຊື່ອມ local storage ແລະ consensus, ຫ້າມສະເໜີ route list ທີ່ເບິ່ງຫຼັງ cluster, ແລະ ໃນຕາມພາຍໃນ ຫ້າມ position ພຽງແຕ່ `pg.nt` ຫຼື `s3.nt`.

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

- Async compaction node ທາງດຽວ:

  ໃນ machine ທີ່ມີ cost ຕ່ຳ, ຕັ້ງ `compact.nt`, ໃຊ້ `anydbd --roles compact` ຫຼື standalone daemon `anydb-compactd`.

  LSM compaction ແລະ garbage collection ຖືກ shift ອອກຈາກ online query nodes.

- ການເພີ່ມຄວາມປອດໄພ mutual TLS ລະຫວ່າງ data center:

  ເມື່ອ nodes ຕ້ອງ communication ຜ່ານ public internet, ຕ້ອງ configuration `peer_ca_cert`, `peer_cert` ແລະ `peer_key` ໃນ `tls` section ຂອງ `node.nt`, ເພື່ອເຊີດວິດໄຫວ nodes ທີ່ communication ຜ່ານ QUIC ດ້ວຍ mutual authentication ແລະ encryption.

- Linux bare NVMe direct write:

  Production storage nodes ສາມາດ declare bare block device path ໃນ `nvme_li` ຂອງ `obj.nt`.

  Initialization ຂອງ bare disk ທີ່ຍັງບໍ່ມີ data, ຕ້ອງໄດ້ຮັບຜ່ານ `--roles obj --init-raw-cluster <32-hex cluster id> --init-raw-device <major:minor:bytes>` ເພື່ອ verify device identity, ເພື່ອບໍ່ໃຫ້ write ທີ່ຜິດຕົວເກີດຂຶ້ນໃນ system disk.

## ຂັ້ນຕອນຕໍ່ໄປ

- [Initialization and credential management](./init.md): ໃນ cluster nodes ແບ່ງໃຊ້ `admin_uds` ແລະ `anydb init` ເພື່ອຈັດການ initialization ຕາມເຄື່ອງມືລວມທຸກ engine.
- [PostgreSQL provision and access control](../pg/provision.md): ຕໍ່ database, ດູແລ multi-org resources, ໃຊ້ built-in extensions ແລະ ກວດສອບ usage.
- [Object storage provision and deploy](../storage/provision.md): ຮັບ access keys ແລະ ການດຳເນີນງານ object storage ຜ່ານ AWS CLI ຫຼື SDK.
- [Object storage online expansion and operations](../storage/ops.md): pre-check, hot expansion, weight distribution, ແລະ graceful drain.
- [Function runtime provision and deploy](../fn/provision.md): ຕິດຕັ້ງ functions, ດູແລ keys ແລະ configuration triggers.
- [Configuration Reference](./config.md): ຍອດທຸກ `.nt` configuration files ແລະ environment variables ທັງໝົດ.
- [ລາຍວິໄນໂຄງສ້າງ](../arch/overview.md): ເຂົ້າໃຈການອອກແບບແບບຊັ້ນ, ການປົກຄອງແບບຫຼາຍເຈົ້າຂອງ ແລະ ວິທີການປະສົມເຊື່ອມຕໍ່ຂອງແຕ່ລະຊັ້ນ (ເບິ່ງລະອຽດ [ຊັ້ນເກັບຮັກສາອັບເຈັກ](../arch/storage.md) ແລະ [ຊັ້ນບ່າງຂໍ້ມູນແບບສໍາພັນ](../arch/db.md)).
