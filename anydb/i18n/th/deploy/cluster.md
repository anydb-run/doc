# คลัสเตอร์ระดับโปรดักชัน

ก้าวจากเครื่องเดี่ยวสู่คลัสเตอร์ระดับโปรดักชัน โดยไม่ต้องเปลี่ยน image หรือเพิ่มคอมโพเนนต์ประสานงานจากภายนอก

เพียงเตรียมโฟลเดอร์คอนฟิก [NestedText](https://nestedtext.org/) หนึ่งชุดต่อโฮสต์ แล้ววางที่ `/etc/anydb` ก็ติดตั้งคลัสเตอร์ HA ซิมเมตริก 3 โหนดได้ หรือแยกตามบทบาทเป็นสถาปัตยกรรมแยกสตอเรจ/คอมพิวต์

สภาพแวดล้อมระดับโปรดักชันรองรับการติดตั้งสองแบบ: ดาวน์โหลดแพ็กเกจ binary Linux ผ่าน GitHub Releases แล้วให้ systemd ดูแล หรือรันคอนเทนเนอร์จาก Docker image ทางการ

## ติดตั้ง binary (แนะนำสำหรับ bare metal ระดับโปรดักชัน)

ตัวอย่างด้านล่างดาวน์โหลดคอมเพรสแพ็กเกจของสถาปัตยกรรมที่ตรงจาก GitHub Releases และตรวจสอบ SHA-256 ให้แทนที่ `VERSION` เป็นเวอร์ชันที่เผยแพร่ (เช่น `v0.1.0`) และ `ARCH` เป็น `x86_64` หรือ `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

คอมเพรสแพ็กเกจจะแตกเข้าโฟลเดอร์ `anydb/` โดยตรง เพื่อไม่ให้ปนกับไดเรกทอรีทำงานปัจจุบัน โครงสร้างภายในมีดังนี้:

- `anydb/anydbd`: โปรแกรมหลักฝั่งเซิร์ฟเวอร์
- `anydb/anydb`: client แบบ command line และเครื่องมือปฏิบัติการ
- `anydb/conf/`: โฟลเดอร์คอนฟิกแบบเครื่องเดียว (มี `node.nt`, `obj.nt`, `pg.nt`, `s3.nt` ภายใน)
- `anydb/anydb.service`: เทมเพลต service unit ของ systemd
- `anydb/LICENSE`: ใบอนุญาตโอเพนซอร์ส

ติดตั้ง binary, โฟลเดอร์คอนฟิก และ service unit ของ systemd เข้าเส้นทางระบบ พร้อมสร้างไดเรกทอรีข้อมูล:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

ระดับโปรดักชัน ให้ตั้ง `ANYDB_POSTGRESQL_PASSWORD` ผ่าน `/etc/default/anydb` หรือไฟล์ override ของ systemd (`sudo systemctl edit anydb`) เพื่อเลี่ยงการ hard-code รหัสในไฟล์ unit; โทเคนผู้ดูแลของ root tenant `adb1` ให้ขอผ่าน `anydb init` หลังติดตั้งครั้งแรก

ความหมายฟิลด์และค่าเริ่มต้นของไฟล์คอนฟิกแต่ละตัว ดู [อ้างอิงไฟล์คอนฟิก](./config.md)

## การวางแผนพอร์ตและเครือข่าย

นอกจากพอร์ตภายนอก (`5432`, `9000`, `9187`) แล้ว การสื่อสาร QUIC ระหว่างโหนดจะกินพอร์ต UDP ต่อเนื่องสามพอร์ตเริ่มจาก `peer_listen` (ค่าเริ่มต้น `9200` ถึง `9202`)

ก่อนติดตั้ง ให้ open ชุดพอร์ต UDP นี้ที่ไฟร์วอลล์ภายในเครือข่ายคลัสเตอร์

`admin_listen` ให้บริการ health check, metrik เฝ้าดู และ interface จัดการ ระดับโปรดักชันให้ bind กับที่อยู่ภายในหรือ localhost เลี่ยงการเปิดเผยสู่ public internet

## สถานการณ์ที่ 1: คลัสเตอร์ HA ซิมเมตริก 3 โหนด

สมมติโฮสต์ภายในสามเครื่องคือ `10.0.0.1` (โหนด 1), `10.0.0.2` (โหนด 2), `10.0.0.3` (โหนด 3) ร่วมกันเป็น witness consensus 3 copy และ object pool แบบ erasure code `2+1` ทนต่อโหนดล่มเดียวโดยไม่สูญข้อมูลและบริการไม่หยุด

สร้างโฟลเดอร์คอนฟิก `./conf` บนโหนด 1 แล้วเขียนไฟล์สี่ไฟล์:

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

บนโหนด 2 และ 3 ใช้โฟลเดอร์เดียวกัน เปลี่ยนเฉพาะ `node_id`, `admin_listen` และ `peer_listen` ใน `node.nt` เป็นโหนด 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) และโหนด 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`)

เปิดบริการบนโฮสต์สามเครื่องด้วยวิธีใดวิธีหนึ่ง:

แบบ A: เปิดผ่าน systemd บน bare metal

คัดลอกคอนฟิกเข้า `/etc/anydb` ใส่รหัสผ่าน DB ใน `/etc/default/anydb` แล้วเปิด:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

หรือ verify คำสั่งเปิดแบบ foreground โดยตรง:

```sh
anydbd --conf-dir /etc/anydb
```

แบบ B: เปิดผ่าน Docker container

บนโฮสต์สามเครื่อง mount โฟลเดอร์คอนฟิกและข้อมูล local แล้วเปิดคอนเทนเนอร์ใน host networking mode:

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

เมื่อโหนดสามเครื่องเปิดครบ ให้ verify สถานะ readiness ของโหนดและสถานะ witness consensus:

ก่อนอื่นรับ credential ผู้ดูแลจากโทเคน root tenant `adb1` แบบใช้ครั้งเดียวใน response ของโหนด แล้วรัน query interface จัดการ:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

ตอนนี้เขียนข้อมูลเข้าพอร์ต `5432` หรือ `9000` ของโหนดใดก็ได้ จะถูก persist ข้ามโหนดโดยอัตโนมัติผ่าน sharding route และ object layer; ฝั่งธุรกิจแค่ต่อ L4 load balancer ธรรมดาก็ให้ entry point รวมต่อภายนอกได้

## สถานการณ์ที่ 2: แยกตามบทบาทเป็นคลัสเตอร์แยกสตอเรจ/คอมพิวต์

เมื่อ throughput ธุรกิจโตขึ้นเรื่อยๆ แยก deploy storage ที่มี state กับ stateless compute entry ออกจากกัน ให้แต่ละเลเยอร์ scale อิสระ

- Protocol gateway แบบ stateless ที่แยก (เช่น โหนด 4 `10.0.0.4`):

  ปิด local storage และ consensus ใน `node.nt` เหลือแค่ route list ชี้ไปคลัสเตอร์หลัง และในโฟลเดอร์คอนฟิกวางเฉพาะ `pg.nt` หรือ `s3.nt`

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

- โหนด compact แบบ async ที่แยก:

  บนเครื่องต้นทุนต่ำ ตั้งค่า `compact.nt` รัน `anydbd --roles compact` หรือ daemon แยก `anydb-compactd`

  ย้าย LSM compaction และ GC ออกจากโหนด query แบบ online

- เสริม mutual TLS ข้าม data center:

  เมื่อโหนดสื่อสารข้าม public internet ต้องตั้ง `peer_ca_cert`, `peer_cert` และ `peer_key` ครบในเซคชัน `tls` ของ `node.nt` เพื่อเปิด mutual auth และ encrypt บน QUIC ระหว่างโหนด

- เขียนตรงลง raw NVMe บน Linux:

  โหนดสตอเรจระดับโปรดักชันระบุเส้นทาง raw block device ใน `nvme_li` ของ `obj.nt` ได้

  init raw disk ว่างครั้งแรก ต้องยืนยันตัวตนอุปกรณ์ผ่าน `--roles obj --init-raw-cluster <รหัสคลัสเตอร์ hex 32 บิต> --init-raw-device <อุปกรณ์หลัก:อุปกรณ์รอง:จำนวนไบต์>` อย่างชัดเจน เพื่อไม่ให้เขียนผิดดิสก์ระบบ

## ขั้นตอนถัดไป

- [การ init และจัดการ credential](./init.md): บนโหนดคลัสเตอร์ใช้ `admin_uds` และ `anydb init` เพื่อ init engine ทุกตัวแบบรวม
- [เปิดใช้และสิทธิ์ PostgreSQL](../pg/provision.md): เชื่อม DB, จัดการ resource ของหลายองค์กร, ใช้ extension ในตัวและ query usage
- [เปิดใช้และติดตั้ง object storage](../storage/provision.md): รับ access key แล้วอ่าน/เขียน object ผ่าน AWS CLI หรือ SDK
- [ขยายและดูแล object storage แบบ online](../storage/ops.md): pre-check, hot scale, weighted traffic และ graceful drain
- [เปิดใช้และติดตั้ง function runtime](../fn/provision.md): deploy function, จัดการ key และตั้ง trigger
- [อ้างอิงไฟล์คอนฟิก](./config.md): ดูคำอธิบายครบของไฟล์ `.nt` ทุกตัวและ environment variables
- [ภาพรวมสถาปัตยกรรม](../arch/overview.md)：เข้าใจการออกแบบแบบหลายชั้น การกำกับดูแลแบบมัลติเทนแนนต์ และวิธีการบูรณาการของแต่ละชั้น（ดูเพิ่มเติมที่ [ชั้นการจัดเก็บข้อมูลแบบอ็อบเจกต์](../arch/storage.md) และ [ชั้นฐานข้อมูลเชิงสัมพันธ์](../arch/db.md)）。
