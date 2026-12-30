# Üretim Kümesi

Tek makineden üretim kümesine geçiş için görüntü değiştirmek veya dış bir koordinasyon bileşeni getirmek gerekmez.

Her ana bilgisayar için bir [NestedText](https://nestedtext.org/) yapılandırma dizini hazırlayıp `/etc/anydb` altına yerleştirmek yeterlidir; böylece üç düğümlü simetrik yüksek kullanılabilirlik kümesi dağıtılabilir veya rol bazında depolama-hesaplama ayrımı mimarisine geçilebilir.

Üretim ortamı iki kurulum yöntemini eşzamanlı destekler: GitHub Releases üzerinden Linux ikili paketini indirip systemd ile yönetmek veya resmi Docker görüntüsünü doğrudan çalıştırarak konteyner yürütmek.

## İkili Dosyayı Yükleme (Üretimde Yalın Donanım İçin Önerilir)

Aşağıdaki örnekte GitHub Releases'ten ilgili mimariye ait sıkıştırılmış paket indirilir ve SHA-256 özü doğrulanır; `VERSION` alanını hedef sürüm numarasıyla (ör. `v0.1.0`), `ARCH` alanını `x86_64` veya `aarch64` ile değiştirin:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Sıkıştırılmış paket `anydb/` alt dizinine çıkarılır; böylece mevcut çalışma dizini bozulmaz. İç yapı aşağıdadır:

- `anydb/anydbd`: Sunucu tarafı ana program
- `anydb/anydb`: Komut satırı istemcisi ve operasyonel araçlar
- `anydb/conf/`: Varsayılan tek makine yapılandırma dizini (`node.nt`, `obj.nt`, `pg.nt`, `s3.nt` içerir)
- `anydb/anydb.service`: systemd servis ünitesi şablonu
- `anydb/LICENSE`: Açık kaynak lisans

İkili dosyayı, yapılandırma dizinini ve systemd servis ünitesini sistem yollarına yükleyin, veri dizinini oluşturun:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Üretim ortamında `ANYDB_POSTGRESQL_PASSWORD` değerini `/etc/default/anydb` veya systemd birim dosyası geçersiz kılma dosyası (`sudo systemctl edit anydb`) üzerinden ayarlayın; şifreyi birim dosyasına sabit kod olarak yazmaktan kaçının. Kök kiracı `adb1` yönetici belirtecini ilk dağıtımdan sonra `anydb init` komutuyla alın.

Yapılandırma dosyalarındaki alan anlamları ve varsayılan değerler için [Yapılandırma Dosyası Referansı](./config.md)'na bakın.

## Port ve Ağ Planlaması

Dışa dönük portların (`5432`, `9000`, `9187`) yanı sıra, düğümler arası QUIC iletişimi `peer_listen` adresinden başlayan ardışık üç UDP portunu kullanır (varsayılan: `9200` ila `9202`).

Dağıtımdan önce küme iç ağı duvarlığında bu UDP port grubunu açın.

`admin_listen`, sağlık denetimi, izleme metrikleri ve yönetici arabirimlerini sağlar; üretim ortamında iç ağ veya yerel makine adresine bağlayın, doğrudan herkese açık ağa maruz bırakmaktan kaçının.

## Senaryo 1: Üç Düğümlü Simetrik Yüksek Kullanılabilirlik Kümesi

Üç iç ağ ana bilgisayarının sırasıyla `10.0.0.1` (Düğüm 1), `10.0.0.2` (Düğüm 2) ve `10.0.0.3` (Düğüm 3) olduğunu varsayalım; bu düğümler birlikte üç kopyalı tanıklık uzlaşması ve `2+1` hata düzeltme kodlu nesne havuzunu oluşturarak tek düğüm arızasında veri kaybı olmadan ve servis kesintisi yaşamadan çalışmayı sağlar.

Düğüm 1'de `./conf` yapılandırma dizinini oluşturun ve aşağıdaki dört dosyayı yazın:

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

Düğüm 2 ve Düğüm 3'te aynı dizini kullanın; yalnızca `node.nt` içindeki `node_id`, `admin_listen` ve `peer_listen` değerlerini sırasıyla Düğüm 2 için (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) ve Düğüm 3 için (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`) olarak değiştirin.

Üç ana bilgisayarda hizmeti aşağıdaki yöntemlerden herhangi biriyle başlatın.

Yöntem A: Yalın donanım üzerinde systemd ile başlatma

Yapılandırmayı `/etc/anydb` altına kopyalayın, `/etc/default/anydb` dosyasına veritabanı şifresini yazdıktan sonra başlatın:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Başlatma komutunu önde plan doğrulamak için doğrudan da çalıştırabilirsiniz:

```sh
anydbd --conf-dir /etc/anydb
```

Yöntem B: Docker konteyneriyle başlatma

Üç ana bilgisayarda yerel yapılandırma ve veri dizinlerini ayrı ayrı bağlayın, konteynerleri ana bilgisayar ağı modunda başlatın:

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

Üç düğümün tamamı başlatıldıktan sonra düğüm hazır durumunu ve tanıklık uzlaşma durumunu doğrulayın:

Önce düğüm yanıtındaki tek kullanımlık kök kiracı `adb1` belirtecinden yönetici kimlik bilgilerini alın, ardından aşağıdaki yönetici arabirimi sorgularını çalıştırın.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Bu aşamada herhangi bir düğümün `5432` veya `9000` portuna veri yazıldığında, veri parçalama yönlendirmesi ve nesne katmanı aracılığıyla düğümler arası kalıcılık otomatik olarak sağlanır; iş tarafı ön uca standart bir L4 yük dengeleyici bağlayarak dışarıya yönelik tek giriş noktası sunabilir.

## Senaryo 2: Rol Bazında Depolama-Hesaplama Ayrımı Kümesi

İşlem hacmi artmaya devam ettikçe, durumlu depolamayı ve durumsuz hesaplama giriş noktalarını ayrı ayrı dağıtıp her katmanı bağımsız ölümleyebilirsiniz.

- Bağımsız durumsuz protokol geçidi (ör. Düğüm 4 `10.0.0.4`):

  `node.nt` içinde yerel depolamayı ve uzlaşmayı kapatın, yalnızca arka uç kümeye yönlendiren yönlendirme listesini tutun ve yapılandırma dizinine yalnızca `pg.nt` veya `s3.nt` yerleştirin.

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

- Bağımsız eşzamanlı sıkıştırma düğümü:

  Düşük maliyetli bir makinede `compact.nt` yapılandırmasını ayarlayın, `anydbd --roles compact` veya bağımsız arka plan süreci `anydb-compactd` çalıştırın.

  LSM birleştirme ve çöp toplama işlemlerini çevrimiçi sorgu düğümlerinden çıkarın.

- Veri merkezi arası çift yönlü TLS güçlendirmesi:

  Düğümler herkese açık ağ üzerinden iletişim kurarken, `node.nt` dosyasındaki `tls` bölümünde `peer_ca_cert`, `peer_cert` ve `peer_key` alanlarını eksiksiz olarak yapılandırmak zorunludur; bu sayede düğümler arası QUIC çift yönlü kimlik doğrulama ve şifreleme etkinleştirilir.

- Linux ham NVMe doğrudan yazma:

  Üretim depolama düğümleri, `obj.nt` içindeki `nvme_li` alanında ham blok aygıtı yolunu beyan edebilir.

  Boş ham diskin ilk kez başlatılmasında, aygıt kimliğini açıkça doğrulamak ve sistem diskinin yanlışlıkla üzerine yazılmasını önlemek için `--roles obj --init-raw-cluster <32 haneli onaltılık küme kimliği> --init-raw-device <ana_cihaz_no:yardımcı_cihaz_no:byte_sayısı>` komutlarını kullanın.

## Sonraki Adımlar

- [Başlatma ve Kimlik Bilgisi Yönetimi](./init.md): Küme düğümlerinde `admin_uds` ve `anydb init` komutları aracılığıyla tüm motorlar için birleşik başlatma işlemini tamamlayın.
- [PostgreSQL Erişimi ve İzinler](../pg/provision.md): Veritabanına bağlantı kurma, çoklu kuruluş kaynaklarını yönetme, yerleşik uzantıları kullanma ve kullanım sorgusu.
- [Nesne Depolama Erişimi ve Dağıtımı](../storage/provision.md): Erişim anahtarlarını edinme ve AWS CLI veya SDK üzerinden nesne okuma/yazma.
- [Nesne Depolama Çevrimiçi Genişletme ve Operasyon](../storage/ops.md): Ön denetim, sıcak genişletme, ağırlık tabanlı trafik yönlendirme ve düzgün tahliye.
- [İşlev Çalışma Zamanı Erişimi ve Dağıtımı](../fn/provision.md): İşlev dağıtma, anahtar yönetimi ve tetikleyici yapılandırma.
- [Yapılandırma Dosyası Referansı](./config.md): Tüm `.nt` yapılandırma dosyaları ve ortam değişkenlerinin eksiksiz açıklaması.
- [Mimari Genel Bakış](../arch/overview.md)：Katmanlı tasarım, çok kiracılı yönetim ve katmanlar arası entegrasyon yaklaşımlarını öğrenin (ayrıntılı bilgi için [Nesne Depolama Katmanı](../arch/storage.md) ve [İlişkisel Veritabanı Katmanı](../arch/db.md) bölümlerine bakın).
