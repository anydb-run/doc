# AnyDB Konteynerleştirilmiş Dağıtım ve İmaj Yayını

AnyDB için çok mimarili konteyner imajları, yerel demo orkestrasyon kümesi ve halka açık yayın araçları sağlar.

İmajlar, minimal dinamik çalışma zamanı üzerine paketlenmiştir; kompakt boyut ile harici genişletilebilirliği dengeler. Kurulduğu andan itibaren TiKV kümelerine bağlanarak PostgreSQL, MariaDB ve Valkey protokol hizmetlerini deneyimlemenizi sağlar.

## Dizin Açıklamaları

- `.dockerignore`: Derleme bağlamı beyaz listesi; yalnızca derleme çıktıları ve varsayılan yapılandırma dizinlerine izin verir
- `.env`: Demo orkestrasyonda kullanılan varsayılan imaj etiketleri ve ana makine eşleşme portlarına ilişkin ortam değişkenleri
- `Dockerfile`: Çapraz mimari ürün paketlemesi için hafif çalışma zamanı imajı tanımı
- `Dockerfile.source`: Çapraz derleme ortamı olmayan bağımsız çok aşamalı kaynak kodu derleme tanımı
- `dist.js`: Bun tabanlı çapraz mimari derleme ve halka açık depo yükleme betiği
- `docker-compose.yml`: Tek düğümlü demo kümesi orkestrasyon dosyası; kalıcı veri dizinini açıkça bağlar
- `conf/anydb.nt`: Konteyner içindeki ana hizmet yapılandırma şablonu; varsayılan olarak aynı ağdaki PD düğümlerine bağlanır
- `conf/pd.toml`: Tek kopyalı PD hizmeti yapılandırması
- `conf/tikv.toml`: İkinci nesil arayüzü ve TTL'yi etkinleştiren TiKV depolama yapılandırması

## İmaj Seçimi ve Derleme Stratejisi

- Çalışma temeli olarak [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) ayrıcalıksız sürümü kullanılır; yalnızca minimal çalışma zamanı dinamik kütüphaneleri ve sertifikalar korunur, komut yorumlayıcıları ve paket yöneticileri kaldırılır. Bu sayede boyut azaltılırken harici PostgreSQL uzantılarını dinamik olarak yükleme yeteneği korunur
- Derleme sırasında tam bağlantı zamanı optimizasyonları, tek derleme birimi, istisnaların doğrudan sonlandırılması ve sembol kesimi etkinleştirilir. Ana makinede çapraz derleme ile çift mimarili yürütülebilir dosyalar oluşturulduktan sonra doğrudan temel imaja yüklenir
- İşlemci komut seti taban çizgisi açısından, masaüstü ve sunucu platformlarının AVX2 ve AES komut setlerini desteklemesi; gömülü ve yüksek yoğunluklu sunucu platformlarının ise genişletilmiş şifreleme ve vektör komut setlerini desteklemesi gerekir

## Demo Kümeyi Başlatma

Aşağıdaki orkestrasyon; meta veri yönlendirme düğümünü, dağıtık anahtar-değer depolama düğümünü ve ana hizmeti aynı anda başlatır, kalıcı veri dizinini ise doğrudan ana makinenin çalışma dizinine bağlar. Bu, disk yazmalarını gözlemlemeyi ve konteyner yeniden oluşturulduktan sonra durumu korumayı kolaylaştırır.

1. Ana makinede kalıcı bağlama dizinini oluşturun ve kümeyi arka planda başlatın:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Ana makine ile konteyner veri birimleri arasındaki eşleşme aşağıdaki gibidir:

- `./data/pd`, küme topolojisini ve zaman damgası atama durumunu kalıcı olarak saklamak üzere yönlendirme düğümündeki `/pd-data` dizinine bağlanır
- `./data/tikv`, alt katman anahtar-değer ve günlük verilerini kalıcı olarak saklamak üzere depolama düğümündeki `/tikv-data` dizinine bağlanır

3. Kümenin sağlık durumunu ve yerleşik denetim uç noktalarını kontrol edin:

```bash
# Konteyner çalışma ve sağlık denetimi durumunu görüntüleyin
docker compose ps

# Yerleşik teşhis aracını çalıştırarak meta veri düğümü, depolama motoru ve protokol dinleme bağlantısını doğrulayın
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Yönetim arayüzündeki sağlık ve canlılık denetim uç noktalarına erişin
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Okuma-yazma deneyimi için çeşitli protokol dinleme portlarına bağlanın:

```bash
# PostgreSQL protokol portuna bağlanın
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# MariaDB protokol portuna bağlanın
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Valkey protokol portuna bağlanın
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Kalıcı dizinleri görüntüleyin, durdurun ve verileri sıfırlayın:

```bash
# Ana makinedeki bağlı dizinlerdeki kalıcı veri dosyalarını kontrol edin
ls -lh data/tikv data/pd

# Yalnızca konteyneri durdurun ve ayırın; ana makinedeki disk verilerini bir sonraki kurtarma işlemi için koruyun
docker compose down

# Yepyeni bir küme başlatmanız gerektiğinde yerel veri dizinini temizleyin
rm -rf data/pd data/tikv
```

Ana makinede adlandırılmış bağımsız daemon bağlamı etkinleştirilmişse, orkestrasyon komutunu çalıştırmadan önce `--context` parametresini ekleyin veya ilgili ortam değişkenini dışa aktarın.

## Derleme ve Halka Açık Yayın

### Ortam Gereksinimleri

- Yayın betiğini çalıştırmak için gerekli Bun çalışma zamanı
- Araç zinciri, belirli bir sürümdeki gece derlemesi Rust derleyicisi ve standart kütüphane kaynak kodu bileşenlerini belirtir
- Çapraz mimari derleme için Zig ve paketleme derleyicisi
- Hedef halka açık imaj deposu kimlik doğrulaması önceden tamamlanmış konteyner motoru ortamı

### Tek Tıkla Yayın Süreci

Konteyner dizinine girdikten sonra ihtiyaca göre önizleme, resmi halka açık yükleme veya yerel tek mimarili doğrulama işlemlerini gerçekleştirebilirsiniz:

```bash
cd anydb/docker/anydb

# Tanımlanan bağlamı, depo adını, sürüm numarasını ve yürütülecek komut dizisini önizleyin
./dist.js --dry-run

# Çift mimarili ürünleri çapraz derleyin, karma manifestolu imajı oluşturun ve halka açık depoya yükleyin
./dist.js

# Yalnızca yerel olarak mevcut mimari imajını derleyin ve doğrulayın; halka açık depoya yükleme yapmayın
./dist.js --no-push --platforms linux/arm64
```

Sık kullanılan betik seçeneklerinin açıklamaları:

- `--image`: Hedef imaj depo adını geçersiz kılar; belirtilmezse öncelikle ortam değişkeni veya şu anda oturum açılmış hesabın varsayılan deposu okunur
- `--tag`: Belirtilen imaj etiketini ekler; varsayılan olarak sürüm etiketi, sürüm artı commit özet etiketi ve varsayılan en son etiket birlikte yayınlanır
- `--platforms`: Hedef derleme platformları listesini geçersiz kılar; varsayılan olarak yaygın masaüstü ve bulut sunucusu işlemci mimarilerini kapsar
- `--glibc`: Hedef temel kütüphanenin minimum uyumluluk sürüm sonecini geçersiz kılar
- `--context`: Konteyner motoru bağlam adını açıkça belirtir; belirtilmezse çalışan düğümleri otomatik olarak tek tek tespit eder
- `--builder`: Çok mimarili derleyici örneği adını geçersiz kılar
- `--skip-build`: Derleyici derleme adımını atlar ve doğrudan yerel hedef dizindeki mevcut sürüm ürünlerini yeniden paketler
- `--no-push`: Halka açık yükleme işlemini devre dışı bırakır; tek platformlu derlemede imajı doğrudan yerel imaj kütüphanesine yükler
- `--dry-run`: Yalnızca ayrıştırma sonuçlarını ve komut planını yazdırır; gerçek derleme veya imaj yükleme işlemi başlatmaz

### Bağımsız Kaynak Kodu Çok Aşamalı Derleme

Önceden yüklenmiş çapraz derleyici bulunmayan sürekli entegrasyon ortamlarında, kod çalışma alanının kök dizininde standart çok aşamalı tanım dosyasını çalıştırarak paketleme ve yükleme işlemini tamamlayabilirsiniz:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
