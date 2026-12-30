# Onlayn klaster

Yakkadan onlayn klasterga o'tishda obrazni almashtirish yoki tashqi koordinatsiya komponentini joriy etish shart emas.

Har bir xost uchun [NestedText](https://nestedtext.org/) sozlamalar katalogini tayyorlab `/etc/anydb` ga joylashtirish kifoya bo'ladi - shunda uch tugunli simmetrik yuqori tayyorlik klasterini joylash mumkin yoki ro'yxat asosida saqlash va hisoblashni ajratgan arxitekturaga bo'lish mumkin.

Onlayn muhitda ikki xil o'rnatish usuli bir vaqtda qo'llab-quvvatlanadi: GitHub Releases orqali Linux ikkilik paketini yuklab olib systemd'ga topshirish yoki rasmiy Docker obrazidan foydalanib konteyner ishga tushirish.

## Ikkilik faylni o'rnatish (onlayn yalqin mashina uchun tavsiya etiladi)

Quyidagi misolda GitHub Releases dan mos arxitektura uchun arxiv fayl yuklab olinadi va SHA-256 xulosasi tekshiriladi. `VERSION` o'rniga maqsadli chiqarilgan versiya raqamini (masalan, `v0.1.0`), `ARCH` o'rniga `x86_64` yoki `aarch64` ni kiriting:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Arxiv fayl bitta `anydb/` qo'shimcha katalogiga ochiladi, joriy ish katalogini ifloslanishdan saqlanadi. Ichki tuzilishi quyidagicha:

- `anydb/anydbd`: server tomonidagi asosiy dastur
- `anydb/anydb`: buyotlar qatoridagi mijoz dasturi va operatsion qo'llash vositalari
- `anydb/conf/`: yakkadan ishlash rejasi uchun standart sozlamalar katalogi (`node.nt`, `obj.nt`, `pg.nt`, `s3.nt` ichida)
- `anydb/anydb.service`: xizmat birligi shabloni
- `anydb/LICENSE`: ochiq manba litsenziyasi

Ikkilik fayl, sozlamalar katalogi va xizmat birligini tizim yo'lagiga o'rnatib, ma'lumotlar katalogini yarating:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Ishlab chiqarish muhitida `ANYDB_POSTGRESQL_PASSWORD` ni `/etc/default/anydb` orqali yoki systemd ustidan yozuv fayli (`sudo systemctl edit anydb`) orqali sozlang va parolni birlik fayliga kodlangan holda qo'ymaslikka e'tibor bering; ildiz ijarachi `adb1` boshqaruv tokenini birinchi joylashdan keyin `anydb init` orqali oling.

Har bir sozlamalar fayli maydonlari ma'nosi va standart qiymatlari haqida [Sozlamalar fayli qo'llanmasi](./config.md) ga qarang.

## Portlar va tarmoq rejalashtirishi

Tashqi portlardan (`5432`, `9000`, `9187`) tashqari, tugunlararo QUIC aloqa `peer_listen` dan boshlab uzluksiz uchta UDP portini band qiladi (standart `9200` dan `9202` gacha).

Joylashdan oldin klaster ichki tarmoq to'rtinuvchi qopqovida ushbu UDP portlar uchun o'tishni ruxsat eting.

`admin_listen` salomatlik tekshiruvi, kuzatuv ko'rsatkichlari va boshqaruv interfeysini ta'minlaydi. Onlayn muhitda uni ichki tarmoq yoki lokal manzilga bog'lang va to'g'ridan-to'g'ri ochiq internetga ochib qo'ymang.

## Birinchi holat: uch tugunli simmetrik yuqori tayyorlik klasteri

Uchta ichki tarmoq xosti mos ravishda `10.0.0.1` (tugun 1), `10.0.0.2` (tugun 2), `10.0.0.3` (tugun 3) deb faraz qilinsa, ular bitta uch nusxali guvoh konsensus va `2+1` xato tuzatish kodi obyektlar havuzini tuzadi - bitta tugun ishga to'xtaganda ham ma'lumotlar yo'qolmaydi va xizmat uzilmaydi.

Tugun 1 da `./conf` sozlamalar katalogini yaratib, quyidagi to'rtta faylni yozing:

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

Tugun 2 va tugun 3 da xuddi shu katalogdan foydalanib, faqat `node.nt` ichidagi `node_id`, `admin_listen` va `peer_listen` qiymatlarini mos ravishda tugun 2 uchun (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) va tugun 3 uchun (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`) o'zgartiring.

Uchta xostdagi xizmat quyidagi usullardan birida ishga tushiriladi.

A usuli: yalqin mashina orqali xizmat boshlash

Sozlamalarni `/etc/anydb` ga nusxalang, `/etc/default/anydb` ga ma'lumotlar bazasi parolini kiriting va ishga tushiring:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Ishga tushirish buyrug'ini oldindagi qismda tekshirish ham mumkin:

```sh
anydbd --conf-dir /etc/anydb
```

B usuli: Docker konteyner orqali ishga tushirish

Uchta xostda lokal sozlamalar va ma'lumotlar kataloglarini mos ravishda ulanib, konteynerlarni xost tarmoq rejimida ishga tushiring:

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

Uch tugun ham to'liq ishga tushgandan so'ng, tugun tayyor holati va guvoh konsensus holati tekshiriladi:

Avval tugun javobida bir martalik ildiz ijarachi `adb1` tokenidan boshqaruv ma'lumotnomasini oling, so'ng quyidagi boshqaruv interfeysi so'rovlarini bajaring.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Shu paytda istalgan tugunning `5432` yoki `9000` portiga ma'lumot yozilsa, u bo'lak routerlash va obyekt qatlami orqali avtomatik ravishda tugunlararo doimiy saqlashga ega bo'ladi; biznes tomonida old qismga oddiy to'rt qatlamli yukni tenglashtiruvchini ulasangiz, tashqi birlik kirish nuqtasi ta'minlanadi.

## Ikkinchi holat: ro'yxat asosida saqlash va hisoblashni ajratgan klaster

Biznes orqali o'tish oqimi ortib borsa, holatli saqlash va holatsiz hisoblash kirish nuqtalarini alohida joylash mumkin - har bir qatlam mustaqil kengaytiriladi yoki qisqartiriladi.

- Mustaqil holatsiz protokol shaxbani (masalan, tugun 4 `10.0.0.4`):

  `node.nt` da lokal saqlash va konsensusni o'chiring, faqat orqa klasterga yo'nalgan yo'l ro'yxatini qoldiring va sozlamalar katalogida faqat `pg.nt` yoki `s3.nt` ni joylashtiring.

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

- Mustaqil asinxron siqish tuguni:

  Arzon qurilmada `compact.nt` ni sozlang va `anydbd --roles compact` yoki mustaqil xizmat `anydb-compactd` ni ishga tushiring.

  LSM birlashtirish va axirof chiqarishni onlayn so'rov tugunidan olib tashlang.

- Korpuslararo ikkala tomonlama TLS mustahkamlash:

  Tugunlar ochiq internet orqali muloqot qilganda, `node.nt` ning `tls` bo'limida to'liq `peer_ca_cert`, `peer_cert` va `peer_key` ni sozlash shart - shu yo'ldan tugunlararo QUIC ikkala tomonlama tasdiqlash va shifrlash yo'lga qo'yiladi.

- Linux da yalqin NVMe to'g'ridan-to'g'ri yozish:

  Ishlab chiqarish saqlash tuguni `obj.nt` ning `nvme_li` maydonida yalqin blok qurilma yo'lini e'lon qilishi mumkin.

  Birinchi marta bo'sh yalqin diski boshlanganda, `--roles obj --init-raw-cluster <32 xonali o'nta ikkilik klaster identifikatori> --init-raw-device <asosiy qurilma raqami:ikkilamchi raqami:bayt soni>` orqali qurilma identifikatorini aniq tasdiqlash kerak - tizim diskiga teskari yozib tashlashdan saqlanish uchun.

## Keyingi qadam

- [Boshlash va ma'lumotnomalar boshqaruvi](./init.md): klaster tugunida `admin_uds` va `anydb init` orqali barcha dvigatel uchun birlashtirilgan boshlashni yakunlang.
- [PostgreSQL ochish va huquqlar](../pg/provision.md): ma'lumotlar bazasiga ulaning, bir nechta tashkilot resurslarini boshqaring, ichki kengaytmalardan foydalaning va so'rovi hajmini so'rang.
- [Obyekt saqlash ochish va joylash](../storage/provision.md): kirish kalitlarini oling va AWS CLI yoki SDK orqali obyektlarni o'qing va yozing.
- [Obyekt saqlash onlayn kengaytirish va operatsion xizmat](../storage/ops.md): oldindan tekshiruv, issiq kengaytirish, og'izlikni yo'naltirish va nozik bo'shatib chiqarish.
- [Funksiya ishlash muhitini ochish va joylash](../fn/provision.md): funksiyalarni joylashtiring, kalitlarni boshqaring va triggerlarni sozlang.
- [Sozlamalar fayli qo'llanmasi](./config.md): barcha `.nt` sozlamalar fayllari va atrof-muhit o'zgaruvchilari to'liq tavsifi bilan tanishing.
- [Arxitektura muqovisasi](../arch/overview.md): qatlamli dizayn, koʻp ijarachi boshqaruvi va qatlamlararo integratsiya usullari bilan tanishing (batafsil [Obekt saqlash qatlami](../arch/storage.md) va [Relatsion maʼlumotlar bazasi qatlami](../arch/db.md) boʻlimlariga qarang).
