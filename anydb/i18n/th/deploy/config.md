# เอกสารอ้างอิงไฟล์การตั้งค่า

AnyDB ใช้ [NestedText](https://nestedtext.org/) (`.nt`) เป็นรูปแบบการตั้งค่าแบบไดเรกทอรี ฟิลด์ทั้งหมดจะได้รับการตรวจสอบแบบ strict mode เมื่อเริ่มทำงาน หากพบคำสะกดผิดหรือฟิลด์ที่ไม่รู้จัก ระบบจะปฏิเสธการเริ่มทำงานทันที

ลำดับความสำคัญในการ resolve ไดเรกทอรีการตั้งค่า: คำสั่งบน command line `--conf-dir` > ตัวแปรสิ่งแวดล้อม `ANYDB_CONF_DIR` > พาท์ค่าเริ่มต้น `/etc/anydb`

ในไดเรกทอรี `node.nt` เป็นไฟล์บังคับ; ไฟล์ `.nt` อื่นสามารถวางเข้าไปได้ตามต้องการเพื่อเปิดใช้งานบทบาทที่สอดคล้องกัน หรือสามารถเขียน `enabled: false` ในไฟล์เพื่อปิดใช้งาน

## บังคับ: node.nt

`node.nt` กำหนดเอกลักษณ์โหนด, ที่อยู่ listening, จำนวน core, ความปลอดภัยของ transport, topology แบบ consensus และพารามิเตอร์ runtime ส่วนกลาง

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

ฟิลด์ระดับบนสุดที่ใช้งานทั่วไป:

- `node_id`: ตัวระบุโหนดที่ไม่ซ้ำกันภายในคลัสเตอร์; `anydbd` ต้องการจำนวนเต็มที่ไม่ติดลบ ส่วน `anydb-compactd` รองรับข้อความที่ไม่เป็นตัวว่างด้วย
- `worker_core_cnt`: จำนวน core ของ worker
- `pin_cpu_li`: ตัวเลือก เป็นรายการ CPU core binding ที่แยกด้วยเครื่องหมายจุลภาค (เช่น `"1,2,3,4"`)
- `data_dir`: ไดเรกทอรีสำหรับเก็บข้อมูลและเมตาดาต้าลงดิสก์ในเครื่อง
- `keyspace_prefix`: พรีฟิกซ์แยกคั่น logical keyspace ที่ใช้ร่วมกันระหว่าง engine แต่ละตัว
- `admin_listen`: ที่อยู่ listening สำหรับ HTTP administration และ probe, ให้บริการ `/livez`, `/healthz`, `/metrics` และ interfaces สำหรับการบริหาร; ใน production environment แนะนำให้ bind กับที่อยู่ภายใน (internal) หรือ loopback
- `admin_uds`: พาท์ Unix socket สำหรับ administration ในเครื่อง (ใช้สำหรับคำสั่ง initialise และ recover)
- `node_key`: พาท์ไฟล์คีย์ HMAC signature ของโหนด
- `uds_dir`: ไดเรกทอรี Unix socket สำหรับ protocol ในเครื่อง
- `peer_listen`: ที่อยู่ listening หลักสำหรับ QUIC ระหว่างโหนด
- `peer_listen_li`: ตัวเลือก เป็นรายการที่อยู่ listening เพิ่มเติมระหว่างโหนด (ห้ามเป็นตัวว่างหรือซ้ำกัน)
- `advertise_endpoint_li`: รายการ endpoint หลายแผน (multi-plane) ที่โหนดนี้ประกาศออกภายนอก (แต่ละรายการรองรับ `addr`, `net_class` (ตัวเลือก) รับค่า `private` หรือ `public`, `planes` (ตัวเลือก) รับค่า `control` / `data` / `bulk` / `all`, `nic_group` (ตัวเลือก), `weight` (ตัวเลือก) ค่าเริ่มต้น `100`); `endpoint_li` เป็น alias ฉบับเก่า ไม่ให้ทั้งสองค่าขัดแย้งกัน
- `peer_endpoint_li`: สตริงที่อยู่อีกฝั่งของคลัสเตอร์ที่แยกด้วยเครื่องหมายจุลภาค
- `shutdown_grace_ms`: ระยะเวลา waiting window สำหรับการ graceful shutdown (มิลลิวินาที)
- `kv_enabled`: ควบคุมอย่างชัดแจ้งว่าจะเปิดใช้งานบทบาท KV หรือไม่ เมื่อไม่ได้ส่ง `--roles`
- `consensus_enabled`: ควบคุมอย่างชัดแจ้งว่าจะเปิดใช้งานบทบาท consensus หรือไม่ เมื่อไม่ได้ส่ง `--roles`
- `kv_peer_li`: รายการที่อยู่ฝั่งตรงข้าม KV สำหรับ cross-node routing
- `obj_peer_li`: รายการที่อยู่ฝั่งตรงข้าม object storage สำหรับ cross-node routing

ฟิลด์ความปลอดภัยของ transport `tls` (module แต่ละ protocol สามารถ inherit และ override ตามต้องการ):

- `tls.mode`: ระดับ TLS, รับค่า `disabled`, `allow` หรือ `require`; `tls_mode` ระดับบนสุดเป็น alias ไม่ให้ทั้งสองค่าขัดแย้งกัน
- `tls.cert`: พาท์ไฟล์ certificate chain แบบ PEM; `tls_cert` ระดับบนสุดเป็น alias
- `tls.key`: พาท์ไฟล์ private key แบบ PEM; `tls_key` ระดับบนสุดเป็น alias
- `tls.peer_ca_cert`: พาท์ไฟล์ CA สำหรับตรวจสอบ certificate chain, ใช้สำหรับ QUIC mutual TLS ระหว่างโหนด
- `tls.peer_cert`: พาท์ไฟล์ certificate chain ที่ใช้สำหรับ communication ระหว่างโหนด
- `tls.peer_key`: พาท์ไฟล์ private key ที่ใช้สำหรับ communication ระหว่างโหนด
- ฟิลด์ `peer_*` ทั้งสามด้านบนต้องตั้งค่าพร้อมกันหรือละไว้พร้อมกัน ห้ามตั้งค่าเพียงบางฟิลด์หรือเว้นว่าง; เมื่อมี endpoint ประกาศที่เข้าถึงได้จาก public network และเปิดใช้งานการตรวจสอบ ทั้งสามฟิลด์จะเป็นบังคับ

Sub-section consensus และ sharding `consensus`:

- `cluster_id`: ตัวระบุคลัสเตอร์ที่ไม่ซ้ำกันระดับ global และไม่เป็นศูนย์
- `seed_li`: รายการที่อยู่ seed node ที่ใช้เมื่อเริ่มหรือเข้าร่วมคลัสเตอร์
- `witness_li`: รายการที่อยู่ witness node (รูปแบบ `node_id@ip:port` หรือ `ip:port`)
- `consensus_peer_li`: รายการ consensus members (รูปแบบ `node_id@ip:port`)
- `learner`: เปิดใช้งานในโหมด learner (non-voting) หรือไม่
- `lease_ttl_ms`: ระยะเวลา lease ของ leader node (มิลลิวินาที)
- `heartbeat_ms`: ระยะห่าง heartbeat ของ consensus (มิลลิวินาที)
- `election_timeout_ms`: ระยะเวลา timeout สำหรับการเลือกตั้ง (มิลลิวินาที)
- `shard_count`: จำนวน shard ในช่วง bootstrap/initialisation
- `init_shard_li`: รายการหมายเลข shard ที่ระบุอย่างชัดแจ้งให้ดูแลเมื่อเริ่มทำงาน

Sub-section runtime เพิ่มเติม (ตัวเลือก):

- `storage`: ประกอบด้วย `data_dir` และ `peer_endpoint_li` ที่แยกด้วยเครื่องหมายจุลภาค
- `autoid`: การปรับแต่ง cache สำหรับ auto-increment ID, ประกอบด้วย `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`
- `usage`: กลยุทธ์การ flush ข้อมูล measurement ลงดิสก์และการ retention, ประกอบด้วย `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`

## Object Storage: obj.nt

กำหนดพาท์ NVMe physical ในเครื่อง, initial erasure coding storage pool และที่อยู่ object node ฝั่งระยะไกล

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

คำอธิบายฟิลด์:

- `enabled`: เปิดใช้งานบทบาท object storage หรือไม่, ค่าเริ่มต้นเป็น `true` เมื่อมีไฟล์
- `nvme_li`: รายการไดเรกทอรี NVMe physical หรือ raw block device ในเครื่อง, แต่ละรายการประกอบด้วย `path` (บังคับ) และตัวเลือก `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` กับ `ec_m` ต้องระบุคู่กันหรือละไว้พร้อมกัน; เมื่อละไว้จะ inherit พารามิเตอร์ geometry จาก storage pool แรก)
- `pool_li`: รายการ initial storage pool, ชื่อ pool ห้ามเป็นตัวว่างหรือซ้ำกัน แต่ละรายการประกอบด้วย:
  - `name`: ชื่อ storage pool
  - `ec`: อัตราส่วน erasure coding `K+M` (`K >= 1`, single-node direct write ใช้ `1+0`); โดยค่าเริ่มต้นกำหนดให้ `K + M <= 32`
  - `allow_wide_ec`: อนุญาตให้ใช้ erasure coding ที่จำนวน shard เกิน 32 หรือไม่ (สูงสุด `K + M <= 255`)
  - `stripe_byte`：จำนวนไบต์ของหน่วย stripe ต้องมากกว่า `0` ค่าเริ่มต้น `65536`。
  - `weight`：น้ำหนักการ scheduling การเขียน ต้องมากกว่า `0` ค่าเริ่มต้น `100`。
  - `tier`：ป้ายกำกับระดับการจัดเก็บข้อมูล ไม่สามารถเว้นว่าง ค่าเริ่มต้น `standard`。
- `obj_peer_li`：รายการที่อยู่โหนด object storage ปลายทางเพิ่มเติม。

## โปรโตคอล PostgreSQL：pg.nt

เปิดใช้งานการรับฟังโปรโตคอลสาย (wire protocol) ของ PostgreSQL。

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

คำอธิบายฟิลด์：

- `enabled`：เปิดใช้เกตเวย์ PostgreSQL หรือไม่ ค่าเริ่มต้นเป็น `true` เมื่อมีไฟล์。
- `plain_listen`：ที่อยู่รับฟัง TCP แบบ plain。
- `tls_listen`：ที่อยู่รับฟัง TLS แยกอิสระ เมื่อกำหนดค่าแล้ว ต้องมีโหมด TLS ที่ใช้งานได้เป็น `allow` หรือ `require` และต้องมีทั้ง `cert` กับ `key`。
- `uds_dir`：ทับค่าที่วาง directory Unix socket ของ `node.nt`。
- `tls`：บล็อก TLS ครอบคลุมแยกอิสระ อนุวัติค่าเริ่มต้นจาก `tls` ใน `node.nt`。
- `default_org_timeout`：ขีดจำกัดการหมดเวลาเริ่มต้นของคำสั่ง (มิลลิวินาที)。

## เกตเวย์ object storage S3：s3.nt

เปิดใช้งานเกตเวย์ HTTP object storage ที่เข้ากันได้กับ S3。

```nt
enabled: true
listen: 0.0.0.0:9000
```

คำอธิบายฟิลด์：

- `enabled`：เปิดใช้เกตเวย์ S3 หรือไม่ ค่าเริ่มต้นเป็น `true` เมื่อมีไฟล์。
- `listen`：ที่อยู่รับฟัง HTTP ของ S3 (เป็นชื่อเรียกอื่นของ `plain_listen` ไม่สามารถขัดแย้งกันหากกำหนดพร้อมกัน)。
- `plain_listen`：ที่อยู่รับฟัง plain ที่ระบุชัดเจน。
- `virtual_host_domain_li`：รายการโดเมนสำหรับโหมด virtual host เกตเวย์แบบฝังตัวปัจจุบันรองรับโดเมนที่ไม่เว้นว่างได้มากสุด 1 ชื่อ。

ฟิลด์ต่อไปนี้ถูกนิยามใน schema การตั้งค่าแล้ว แต่เกตเวย์ S3 แบบฝังตัวปัจจุบันยังไม่ได้สนับสนุน หากกรอกค่าที่ไม่เว้นว่างขณะระบบเริ่มจะได้รับการปฏิเสธ：`tls_listen`、`tls`、`region`、`inline_max_byte`、`pack_volume_byte`、`storage_class_li` (ค่าย่อยประกอบด้วย `name`、`pool`、`ec`、`allow_wide_ec`)。

## Compaction เบื้องหลัง：compact.nt

เปิดใช้งานบทบาทการ merge LSM แบบ stateless และการเก็บกู้ไฟล์ที่หลงเหลือเบื้องหลัง。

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

คำอธิบายฟิลด์：

- `enabled`：เปิดใช้บทบาท compaction หรือไม่ ค่าเริ่มต้นเป็น `true` เมื่อมีไฟล์。
- `work_dir`：ไม่บังคับ โฟลเดอร์ชั่วคราวสำหรับการเรียงลำดับ compaction ระดับท้องถิ่น (หากกรอกแล้วต้องไม่เว้นว่าง)。
- `poll_ms`：ช่วงเวลาการ poll งาน (มิลลิวินาที) ต้องมากกว่า `0` ค่าเริ่มต้น `1000`。
- `heartbeat_ms`：ช่วงเวลา heartbeat ของ lease (มิลลิวินาที) ต้องมากกว่า `0` ค่าเริ่มต้น `2000`。
- `lease_timeout_ms`：เวลาหมดอายุของ lease (มิลลิวินาที) ต้องมากกว่า `heartbeat_ms` อย่างเข้มงวด ค่าเริ่มต้น `10000`。
- `gc_grace_ms`：ระยะเวลาพักใจสำหรับเก็บกู้ SST ที่หมดอายุอย่างปลอดภัย (มิลลิวินาที) ต้องมากกว่า `0` ค่าเริ่มต้น `60000`。
- `max_job_cnt`：จำนวนงาน compaction พร้อมกันสูงสุดต่อรอบ ต้องมากกว่า `0` ค่าเริ่มต้น `4`。
- `bottommost_level`：ระดับ LSM ต่ำสุดที่เป็นเป้าหมายของการ compaction ต้องมากกว่า `0` ค่าเริ่มต้น `6`。

## Runtime ฟังก์ชัน serverless：worker.nt

กำหนดค่ารั้วทรัพยากรสำหรับอินสแตนซ์ฟังก์ชัน serverless ที่แยกอิสระ。

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

คำอธิบายฟิลด์：

- `enabled`：เปิดใช้ runtime ฟังก์ชันหรือไม่ ค่าเริ่มต้นเป็น `true` เมื่อมีไฟล์。
- `max_workers`：จำนวนอินสแตนซ์พร้อมกันสูงสุดต่อคอร์ ต้องมากกว่า `0` ค่าเริ่มต้น `8`。
- `mem_limit_mb`：ขีดจำกัดหน่วยความจำต่ออินสแตนซ์ (MiB) ต้องมากกว่า `0` ค่าเริ่มต้น `64`。
- `timeout_ms`：ขีดจำกัดการหมดเวลาต่อการรันหนึ่งครั้ง (มิลลิวินาที) ต้องมากกว่า `0` ค่าเริ่มต้น `30000`。

## งานตามตารางเวลา：cron.nt

กำหนดค่าพารามิเตอร์ลูป scheduling งานตามเวลาแบบกระจาย。

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

คำอธิบายฟิลด์：

- `enabled`：เปิดใช้ตัว scheduler ตามเวลาหรือไม่ ค่าเริ่มต้นเป็น `true` เมื่อมีไฟล์。
- `tick_ms`：ระยะเดินของลูปตรวจสอบ scheduling (มิลลิวินาที) ต้องมากกว่า `0` ค่าเริ่มต้น `1000`。
- `max_concurrent`：จำนวนงานที่ถูกเรียกพร้อมกันสูงสุดต่ออินสแตนซ์ ต้องมากกว่า `0` ค่าเริ่มต้น `16`。

## การ resolve โดเมนแบบ authoritative：dns.nt

เปิดใช้งานบริการ resolve โดเมนแบบ authoritative UDP/TCP ที่ฝังในตัว。

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

คำอธิบายฟิลด์：

- `enabled`：เปิดใช้บริการ resolve โดเมนหรือไม่ ค่าเริ่มต้นเป็น `true` เมื่อมีไฟล์。
- `listen_addr`：ที่อยู่ IP สำหรับรับฟัง。
- `listen_port`：พอร์ตสำหรับรับฟัง。
- `max_udp_payload`：จำนวนไบต์สูงสุดของ payload ตอบกลับ UDP。
- `rrl_per_sec`：ขีดจำกัดอัตราตอบกลับ (ต่อวินาที)。
- `cache_max_byte`：ขีดจำกัดหน่วยความจำ cache (ไบต์)。
- `soa_mname`：ชื่อเซิร์ฟเวอร์ DNS หลักของ SOA (MNAME)。
- `soa_rname`：โดเมนอีเมลผู้ดูแลของ SOA (RNAME)。
- `soa_serial`：หมายเลขลำดับของ SOA。
- `soa_refresh`：ช่วงเวลา refresh ของ SOA (วินาที)。
- `soa_retry`：ช่วงเวลา retry ของ SOA (วินาที)。
- `soa_expire`：เวลาหมดอายุของ SOA (วินาที)。
- `soa_minimum`：TTL ขั้นต่ำของ cache ปฏิเสธของ SOA (วินาที)。
- `root_base`：คำหน้าของโดเมนราก。

## บริการอีเมล：mail.nt

เปิดใช้งานการรับอีเมลขาเข้า การส่งอีเมลขาออก และอินเทอร์เฟซ HTTP สำหรับการ forward。

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

คำอธิบายฟิลด์：

- `enabled`：เปิดใช้บริการอีเมลหรือไม่ ค่าเริ่มต้นเป็น `true` เมื่อมีไฟล์。
- `hostname`：ชื่อโฮสต์อีเมลที่ประกาศต่อภายนอก。
- `port_li`：พอร์ตสำหรับรับฟัง รองรับทั้งสตริงเดียวหรือรายการสตริง (ชื่ออื่นคือ `ports`) แต่ละรายการต้องเป็นหมายเลขพอร์ตที่ถูกต้อง。
- `max_msg_byte`：จำนวนไบต์สูงสุดต่ออีเมลหนึ่งฉบับ。
- `auth_cache_ttl_ms`：อายุการใช้งานของ cache การยืนยันตัวตน (มิลลิวินาที)。
- `auth_cache_max_byte`：ขีดจำกัด cache การยืนยันตัวตน (ไบต์)。
- `outbound_concurrency`：จำนวนการส่งพร้อมกันสูงสุดของงานขาออก。
- `tls_cert_path`：เส้นทางใบรับรอง TLS ของบริการอีเมล。
- `tls_key_path`：เส้นทางกุญแจส่วนตัว TLS ของบริการอีเมล。
- `tls_enabled`：เปิดใช้ TLS หรือไม่ (สตริง boolean)。
- `mem_budget_byte`：ขีดจำกัดงบประมาณหน่วยความจำ (ไบต์)。
- `max_received_hops`：จำนวน hops ของ `Received` สูงสุด。
- `strict_dmarc_temp_err`：ระบุว่าข้อผิดพลาดชั่วคราวของ DMARC จะถูกประมวลผลตามโหมดเข้มงวดหรือไม่ (สตริงบูลีน)
- `fbl_local_parts`：รายการ address ท้องถิ่นของ feedback loop (รองรับสตริงเดียวหรือรายการสตริง)
- `trusted_fbl_domains`：รายการโดเมน feedback loop ที่ได้รับความไว้วางใจ (รองรับสตริงเดียวหรือรายการสตริง)
- `bucket_resource_id`：รหัสทรัพยากรของ storage bucket ที่เกี่ยวข้อง
- `forward_http_listen`：address ที่รับฟังของบริการ forward HTTP (ต้องเป็น address ซ็อกเก็ตที่ถูกต้อง)
- `forward_http_trust_proxy`：ระบุว่าบริการ forward HTTP จะเชื่อถือ header ของ reverse proxy หรือไม่ (สตริงบูลีน)
- `public_base_url`：URL รากสำหรับเข้าถึงจากภายนอก (ต้องขึ้นต้นด้วย `http://` หรือ `https://`)

## ตัวแปร environment ที่ใช้บ่อย

- `ANYDB_CONF_DIR`：กำหนดเส้นทางไดเรกทอรีคอนฟิก มีผลเมื่อไม่ได้ส่ง `--conf-dir` ผ่าน command line และเมื่อไม่ได้ตั้งค่าจะอ่านจาก `/etc/anydb` เป็นค่าเริ่มต้น
- `ANYDB_POSTGRESQL_PASSWORD`：ตั้งค่ารหัสผ่านของ superuser PostgreSQL เป็นค่าเริ่มต้น
- HTTP interface สำหรับการจัดการจะไม่อ่านตัวแปร environment ของ static token อีกต่อไป โปรดใช้โทเคน `adb1` ที่ออกโดย `anydb init` หรือ `anydb recover-root` และส่งผ่าน `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`
