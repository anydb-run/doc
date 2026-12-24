# AnyDB Konteyner Orkestrasyonu ve Yerel Geliştirme Ortamı

AnyDB demo kümesini hızla ayağa kaldırmak ve tek noktadan yerel geliştirme ve hata ayıklama ortamı sağlamak için konteyner orkestrasyon yapılandırmaları; kutudan çıkan kalıcı veri bağlamaları ve yerleşik yönetim konsolu erişimiyle birlikte.

## Dağıtım Deposunun Klonlanması

Hemen başlamak için dağıtım dizinini genel kod barındırma deposundan klonlayın—tam kaynak kodu deposunun indirilmesine gerek yok:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

Çin merkezli ağlarda, klonlamayı AtomGit kaynağından da yapabilirsiniz:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Dizin Genel Bakışı

- `.env.example`: Demo kümesi için örnek ortam değişkeni dosyası; varsayılan görüntü etiketlerini, host döngüsel geri besleme eşlemeli portları ve örnek kimlik bilgilerini içerir
- `docker-compose.yml`: Meta veri zamanlayıcısını, anahtar-değer depolama düğümlerini ve ana hizmeti sırayla başlatan hafif demo kümesi orkestrasyon dosyası
- `conf/anydb.nt`: Konteyner içindeki ana hizmet yapılandırma şablonu; varsayılan olarak aynı ağ içindeki zamanlayıcıya bağlanacak ve uyumluluk protokol portlarını açıklayacak şekilde yapılandırılmıştır
- `conf/pd.toml`: Tek replika meta veri zamanlayıcı yapılandırması
- `conf/tikv.toml`: İkinci nesil arayüzler ve TTL tabanlı temizleme etkinleştirilmiş dağıtık depolama yapılandırması
- `conf/pgadmin/servers.json`: Önceden yapılandırılmış şifresiz bağlantı parametresi listesi; arka uç giriş şifreleri ortam değişkenleri aracılığıyla otomatik olarak enjekte edilir
- `dev/docker-compose.yml`: Demo kümesinin üzerine oturum açma gerektirmeyen bir konsol hizmeti ekleyen yerel geliştirme ve hata ayıklama orkestrasyon dosyası
- `dev/up.js`: Anahtarları ve sistem dilini başlatarak ardından tüm geliştirme hizmetlerini çalıştıran tek tıkla başlatma betiği
- `dev/down.js`: Geliştirme kümesini durduran çalışma betiği; yerel kalıcı veri dizinleri varsayılan olarak korunur

## Tek Tıkla Yerel Geliştirme Ortamı

Günlük yerel geliştirme ve entegrasyon testi için idealdir; meta veri düğümünü, depolama motorunu, ana hizmeti ve yerleşik yönetim konsolunu aynı anda başlatır:

```bash
cd dev
./up.js
```

Başlangıç betiği otomatik olarak şu yapılandırmaları gerçekleştirir:

- İlk çalıştırmada, yalnızca mevcut kullanıcı tarafından okunabilen yerel bir ortam yapılandırma dosyası oluşturur; kimlik bilgilerini komut satırı argümanlarından veya depo geçmişinden uzak tutmak için rastgele üretilmiş arka uç veritabanı ve önbellek bağlantı şifrelerini yazar
- Ana işletim sisteminin kullanıcı arayüzü dilini otomatik olarak algılar ve konsol tercihlerine yazar; böylece manuel dil değiştirme veya konsol giriş bilgilerini girme gerekliliği ortadan kalkar
- Konsolda bir bağlantı girdisi önceden yapılandırılmıştır, bu sayede ana bilgisayar adreslerini veya veritabanı şifrelerini manuel olarak doldurmadan doğrudan veritabanı ve tablo yönetimi arayüzünü açabilirsiniz
- Başlatma işlemi tamamlandığında, masaüstü ortamlarında konsolu açmak için otomatik olarak bir tarayıcı başlatılır ve tüm protokol bağlantı komutları ile önbellek erişim şifresi yazdırılır

Yaygın parametre açıklamaları:

- `--pull`: Başlatmadan önce genel kayıt defterinden en son görüntüyü çeker
- `--no-open`: Başlatma ve dil yapılandırması tamamlandıktan sonra otomatik olarak tarayıcı penceresi açmayı atlar
- `--context`: Konteyner motoru bağlam adını açıkça belirtir; belirtilmezse kullanılabilir daemon'lar otomatik olarak algılanır
- `--lang`: Kullanıcı arayüzü dil kodunu manuel olarak geçersiz kılar; belirtilmezse ana sistem diline otomatik olarak eşleşir

Geliştirme kümesini durdurun:

```bash
# Yalnızca konteynerleri durdurun ve kaldırın; kalıcı veriler ve yerel şifre yapılandırması korunur
./down.js

# Konteynerleri durdurun ve kalıcı veri dizinini de temizleyin
./down.js --clean
```

## Demo Kümesini Başlatma

Aşağıdaki orkestrasyon, minimum doğrulama veya sunucu deneme çalışmaları için uygundur; kalıcı dizinleri açıkça ana bilgisayar çalışma dizinine bağlar:

1. Kalıcı bağlama dizinini oluşturun ve arka planda başlatın:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Ana bilgisayardan konteynere veri hacmi eşlemeleri aşağıdaki gibidir:

- `./data/pd`, planlayıcı konteyner dizini `/pd-data`'ya bağlanır; küme topolojisi ve zaman damgası durumunu kalıcı olarak saklar
- `./data/tikv`, depolama konteyner dizini `/tikv-data`'ya bağlanır; alt katman anahtar-değer verilerini ve günlükleri kalıcı olarak saklar

Demo orkestrasyonu varsayılan olarak yalnızca ana bilgisayar döngü-adresine bağlanır ve ortam değişkenleri aracılığıyla şifresiz yerel hızlı deneme erişimi sağlar; halka açık hale getirmek veya üretim ortamına dağıtmak için erişim kimlik bilgilerini bağımsız olarak yapılandırmak ve şifresiz bayrağını kaldırmak üzere örnek ortam dosyasına başvurun.

3. Küme durumunu kontrol edin ve uç noktaları test edin:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Deneme için her uyumluluk protokolü portuna bağlanın:

```bash
# PostgreSQL protokolü portuna bağlanın
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# MariaDB protokol portuna bağlanın
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Valkey protokol portuna bağlanın
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. # Disk yazma işlemlerini kontrol edin, durdurun veya verileri sıfırlayın:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## Görüntü Kaynak Kodu ve Genel Sürümler

Çok mimarili hafif çalışma zamanı görüntüleri, Debian minimal yetkisiz dinamik çalışma zamanı ortamı temel alınarak paketlenmiştir. İlgili derleme betikleri ve tanımlayıcı dosyalar, ana kaynak deposunun konteyner paketleme alt dizininde tutulmaktadır: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) ve [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
