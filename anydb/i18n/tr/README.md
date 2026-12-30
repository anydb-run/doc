<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="AnyDB dağıtık veritabanını denemek için tıklayın" />
    </picture>
  </a>
</p>

# AnyDB

Yapay zeka çağında veritabanlarının başlıca kullanıcıları, insanlardan akıllı etmenlere dönüşmektedir.

Bir diyalog, bir görev, bir uygulama oluşturulması; veritabanları her an her yerde oluşturulur ve sürekli büyür.

Bu sınırsız veritabanı modelinin yeni paradigması, geleneksel veritabanı mimarisini doğrudan altüst eder:

- Dayanılmaz miktarda mikro veritabanı:

  Geleneksel veritabanları örnek başına işlem, paylaşılan bellek ve bağlantı havuzu tahsis eder; boşta çalışırken bile yüksek miktarda bellek kaplar.

  İsteğe bağlı olarak her an oluşturulup uzun süre uykuda kalan sınırsız sayıda mikro veritabanı karşısında donanım yetersiz kalır, çaresizliğe mahkûmdur.

- İşletim ve bakım karmaşıklığı yüksek:

  Geliştirme maliyetlerinin sürekli düşmesiyle "tek cümleyle bir web sitesi yapmak" artık sıradan bir durum.

  Akıllı etmenler için ortam kurmak ve anahtar yapılandırmak, yeni bir işletim ve bakım maliyeti hâline geliyor.

  Veritabanları, nesne depolama, alan adları, sertifikalar, e-posta ve zamanlanmış görevler; daha nicesi.

  Çok sayıda hizmet kendi başına hareket ediyor, bakım maliyeti yüksek.

- Ölçeklenebilirlik sınırlı:

  [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) gibi çözümler SQLite ve nesne depolama üzerine inşa edilmiştir; başlangıcı hafif olsa da tek veritabanı kapasite sınırı yalnızca 10 GB'tır ve yazma işlemleri tek noktalı seri işleme ile sınırlıdır.

  Rastgele oluşturulan bir uygulamanın trafiği patladığında ve verisi hızla arttığında, kısa sürede kapasite ve işlem gücü açısından mimarinin tavanına çarpar.

Yeni bir çağ, yeni bir mimari gerektirir.

AnyDB tam da bu amaçla doğdu: Rust tabanlı, sıfırdan inşa edilmiş, yapay zekâ çağı için sonsuz veritabanını destekleyen tam yığın bir altyapı olarak tasarlandı.

AnyDB = Nesne depolama + Veritabanı + Sunucusuz fonksiyon çalışma zamanı + Zamanlanmış görevler + E-posta sunucusu + Sertifika otomatik başvurusu + Alan adı çözümlemesi + …

## Mimari Avantajlar

### Sonsuz veritabanı ve sonsuz tablo desteği

Geleneksel veritabanlarında her yeni veritabanı veya tablo oluşturulduğunda dosya sisteminde yeni dizinler ve birden fazla fiziksel dosya açılır, sistem kataloğu kopyalanır; bu da birkaç MB disk alanı ile önemli miktarda bellek ve dosya tanıtıcısı tüketir. On binlerce tabloya ulaşıldığında düğüm tamamen çöker.

AnyDB'de her organizasyon, veritabanı ve tablo yalnızca birleşik anahtar uzayında hafif bir numaralandırılmış önektir; fiziksel dosya oluşturmaz, bağımsız süreç veya sabit bellek havuzu tahsis etmez.

Boş bir organizasyon veya veritabanı oluşturulduğunda diskte yalnızca yaklaşık 1 KB meta veri eklenir; boş bir tablo oluşturulduğunda ise sadece birkaç yüz bayt meta veri eklenir.

Veriler ve meta veriler isteğe göre yüklenir, boşta kaldığında otomatik olarak elenir: Kümede milyonlarca ajan tarafından oluşturulmuş ve uzun süredir uykuda olan veritabanları ve tablolar bulunsa bile, istek olmadığı sürece bellek tüketimi neredeyse sıfırdır; istek geldiğinde anında yanıt verir.

### Tek Altyapı Tüm Yığını Kapsar, İşletme Maliyetlerini Düşürür

Tek bir imaj, tam bir web sitesi arka ucunun gerektirdiği tüm yetenekleri tek çatı altında toplar; istenildiği gibi etkinleştirilir:

- Dağıtık ilişkisel veritabanı (PostgreSQL uyumlu, yerleşik vektör ve tam metin aramalı)
- Valkey anahtar-değer okuma/yazma, Lua betikleri ve salt okunur replikalar (isteğe bağlı etkinleştirme)
- S3 uyumlu nesne depolama
- Sunucusuz fonksiyon çalışma zamanı
- Dağıtık zamanlanmış görevler
- E-posta sunucusu
- Sertifikaların otomatik başvurusu
- Yetkili alan adı çözümlemesi

Artık onlarca harici bulut hizmeti arasında anahtarları tekrar tekrar yapılandırmaya gerek kalmaz; tek bir kuruluş etrafında yetkilendirme, kotalama ve tek tıkla geri alma işlemleri merkezi olarak yönetilir.

Sunucusuz fonksiyon çalışma zamanını, veritabanı motorunu ve nesne depolamayı tek bir süreçte birleştirmek, hizmetler arası iletişim maliyetini doğrudan ortadan kaldırarak kayda değer bir performans artışı sağlar:

- Çoklu atlama ve ağ geçidi maliyetlerini ortadan kaldırır:

  Geleneksel bulut mimarisinde bir fonksiyonun veritabanına erişimi ağ üzerinden TLS el sıkışması ve bağlantı havuzu vekili aracılığıyla gerçekleşir (aynı veri merkezinde genellikle 1–5 ms, bölgeler arası veya HTTP ağ geçidi üzerinden 10–30 ms); fonksiyonların veya veritabanının bulut nesne depolamasına okuma/yazma işlemleri de HTTPS, imzalı kimlik doğrulama ve ağ geçidi yönlendirme yoluyla yürütülür (tek seferde 10–50 ms, uzun kuyrukta 50–150 ms'e kadar çıkabilir).

  Bir iş isteği yalnızca birkaç veritabanı sorgusu ve bir-iki dosya okuma/yazma işlemi içerdiğinde bile, hizmetler arası ağ gidiş-dönüşü onlarca ila yüzlerce milisaniye tüketebilir.

- Süreç içi doğrudan bağlantıyla uçtan uca belirgin hızlanma:

  AnyDB, gömülü `workerd` fonksiyon çalışma zamanını, veritabanı motorunu ve nesne depolamayı aynı süreçte birleştirir ve hepsi aynı `hio` olay döngüsünü paylaşır. Fonksiyonlar, kendi düğümündeki veritabanına, nesne depolamaya ve olay tetikleyicilere doğrudan süreç içi kanallardan erişir: sıfır HTTP, sıfır ek şifreleme el sıkışması, sıfır harici ağ geçidi yönlendirmesi.

  Kendi düğüm içinde tek bir veritabanı sorgusu ile nesne okuma/yazma 0,1–0,5 ms seviyesine iner (küme içi düğümler arası iç ağ QUIC doğrudan bağlantısı bile yalnızca 0,5–2 ms).

  Geleneksel çoklu hizmet mimarisine kıyasla, tek bir depolama ve veritabanı sorgusu iletişim gecikmesi 10 ila 50 kat azaltılabilir; bir istek içinde ardışık veritabanı sorgusu, dosya okuma/yazma ve geri çağırma tetikleme içeren tipik API ve ajan görevlerinde uçtan uca yanıt hızı genellikle 5 ila 20 kat artar, yüksek eşzamanlılıktaki uzun kuyruk gecikmeleri de belirgin biçimde daralır.

### Depolama Maliyetlerinde Büyük Düşüş

- Nesne depolama: Silme kodu ve katmanlı şeffaf sıkıştırma

  Geleneksel üç kopya yönteminin 3 kat disk alanı gerektirmesine karşılık, silme kodu yalnızca 1,5 kat (küçük kümelerde `2+1`, `4+2`) hatta 1,25 kat (büyük kümelerde `8+2`, `16+4`) alan kullanır; yalnızca yedeklilik yöntemi sayesinde %50–%58'den fazla alan tasarrufu elde edilir.

  Üstüne tamamen Rust ile yazılmış `mzstd` ve LZ4 katmanlı şeffaf sıkıştırma eklenince, günlük, JSON ve metin tabanlı nesnelerde genellikle ek olarak %50–%75 tasarruf sağlanır (zaten sıkıştırılmış ses/video ve görseller otomatik olarak atlanır, işlem gücü boşa harcanmaz).

- İlişkisel veritabanı: Geleneksel PostgreSQL üç kopya yöntemine kıyasla maliyette ciddi düşüş

  Geleneksel yüksek kullanılabilirlikli PostgreSQL genellikle bir ana ve iki yardımcı düğümden oluşan üç kopyalı bir dağıtım kullanır; tablo verileri, dizinler ve günlükler üçer kopya halinde saklanır.

  Bunun yanı sıra PostgreSQL, varsayılan olarak yalnızca 2 KB'ı aşan büyük alanlar için tek değerli sıkıştırmayı (TOAST, `pglz` veya `lz4` kullanır) tetikler; tipik iş tablolarındaki çok sayıda küçük satır, kısa metin ve dizin sayfaları neredeyse hiç sıkıştırılmaz.

  AnyDB, tabloları ve dizinleri veri blokları halinde bütünsel olarak katmanlı sıkıştırmaya tabi tutar (sıcak katmanda LZ4, ılık-soğuk katmanda daha yüksek sıkıştırma oranına sahip `mzstd` kullanılır ve paylaşılan sözlük desteği sunulur), ardından silme kodu (1,5 kat veya 1,25 kat) ile diske yazar; arka planda yalnızca tek bir birleştirme işlemi yapılır.

  Sıkıştırma oranı ile silme kodu avantajının birleşimiyle: İş yükü büyük ölçüde metin tabanlı olsa bile (PostgreSQL'in TOAST sıkıştırmasını tetiklediği durumlar) toplam disk kullanımı genellikle geleneksel üç kopya yöntemine göre üçte bir ile beşte bir arasında kalır; tipik küçük satır ve çoklu dizin ağırlıklıysa disk kullanımı beşte bire hatta onda bire kadar düşebilir.

### Tek Veritabanı Üst Sınırını Aşma ve Sorunsuz Yatay Genişletme

- Çok hafif başlangıç, veri artışı sırasında veritabanı taşıma gerekmez:

  AnyDB'nin altyapısı doğal olarak dağıtık parçalı depolamaya dayanır.

  Kolayca oluşturulan mikro veritabanları trafik aniden arttığında otomatik olarak parçalar ve düğümler arası genişler; kesinti gerektiren bölme veya motorlar arası taşıma işlemi gerekmez.

- Durumsuz hesaplama katmanı:

  Tüm kalıcı veriler nesne depolama katmanında tutulur; hesaplama düğümlerinde yalnızca istendiğinde anında atılabilecek hızlandırma önbellekleri yer alır.

  Hesaplama düğümleri trafiğe göre her an artırılıp azaltılabilir; beklenmedik bir çökme yaşansa bile yerel diski kurtarmaya gerek kalmaz, kira süresi dolduğunda (varsayılan 15 sn, isteğe bağlı yapılandırılabilir) diğer düğümler otomatik olarak devralır ve onaylanmış işlemlerde sıfır veri kaybı yaşanır.

- Sıcak ekleme desteği:

  Depolama düğümleri ve depolama havuzları, hizmet kesintisi olmadan çevrimiçi olarak genişletilebilir; veritabanını durdurup aktarmaya veya eski verileri yeniden oluşturmaya gerek yoktur.

  Örneğin başlangıçta 3 makineyle `2+1` depolama havuzu oluşturulduysa, veri artışıyla yeni makineler eklenince daha az alan kullanan `8+2` oranıyla yeni bir havuz doğrudan bağlanabilir; yeni havuzun ağırlığı artırılarak yeni verilerin otomatik olarak bu havuza akması sağlanır.

  Eski makineleri hizmet dışı bırakmak gerektiğinde, eski havuzun ağırlığı 0'a düşürülür; arka plan işlemi otomatik olarak hızı sınırlayarak eski verileri yeni havuza taşır ve çevrimiçi okuma/yazma işlemlerine öncelik tanır. Taşınma tamamlandığında eski havuz güvenle emekli edilebilir.

- Arka plan birleştirme ile çevrimiçi sorgulamanın ayrılması:

  Disk yoğun veri birleştirme ve çöp toplama işlemleri, bağımsız düşük maliyetli makinelerde asenkron olarak çalıştırılabilir; bu sayede çevrimiçi sorguların işlem gücü ve disk bant genişliği işgal edilmez, yüksek eşzamanlılık altında gecikmenin stabil kalması sağlanır.

### Kendi geliştirdiğimiz altyapı çalışma zamanı ve bağlantı uyku modu

- Kendi geliştirdiğimiz asenkron çalışma zamanı ve ağ kütüphanesi:

  Altyapı, kendi geliştirdiğimiz [hio](https://atomgit.com/anydb/hio) kütüphanesine dayanır; asenkron zamanlama, dosya G/Ç ile TCP, UDP, TLS, HTTP ve QUIC ağ yığınlarını tam kapsar. Linux üzerinde varsayılan olarak `io_uring` etkinleştirilir ve `epoll` ile otomatik uyumluluk sağlanır.

  Çekirdek başına tek iş parçacığı mimarisi benimsenir; iş parçacıkları CPU çekirdekleriyle bire bir eşlenir, her çekirdek bağımsız bir olay döngüsü ve bellek havuzuna sahiptir. Bu sayede sıcak yollardaki çekirdekler arası kilit rekabeti ve bağlam değiştirme ortadan kaldırılır.

  11 farklı platformdaki gerçek makinelerde ve 103 referans senaryosunda yapılan karşılaştırmada, yaygın Rust asenkron çalışma zamanlarına kıyasla ortalama ×1,4 hız artışı sağlanmıştır.

- Çok sayıda boşta bağlantı neredeyse hiç bellek tüketmez:

  Linux üzerinde yapılan ölçümlerde 20.000 adet boşta TCP bağlantısı yalnızca 311,2 KiB yığın belleği kullanmıştır; bu da bağlantı başına 15 bayta denk gelmektedir.

  Bir bağlantı boşta kaldığında sistem, okuma/yazma önbelleklerini ve yürütme bağlamını serbest bırakır; yalnızca portu dinleyen çok küçük bir işaretçi kalır, artık boş yere bellek tüketilmez.

  Uzun süre hareketsiz kalan bağlantıların oturum durumları daha da merkezi olarak paketlenir; boşalan fiziksel bellek düzenli olarak toparlanıp işletim sistemine iade edilir.

  İstemci yeni bir istek gönderdiğinde sistem anında uyanır ve durumu eski haline getirir; iş yükü bunu fark etmez.

## Hızlı başlangıç

Kalıcı birimle tek düğümlü bir örneği tek bir Docker komutuyla başlatın (şifre alanını kendi şifrenizle değiştirin):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Daha fazla yerel geliştirme, sağlık kontrolü ve Compose düzenlemesi için [Geliştirme Ortamı](./deploy/dev.md) bölümüne; üretim ortamında fiziksel makineye ikili dosya kurulumu ve yüksek kullanılabilirlikli küme için [Çevrimiçi Küme](./deploy/cluster.md) bölümüne bakın.

`ANYDB_POSTGRESQL_PASSWORD` yalnızca varsayılan PostgreSQL parolasını ayarlamak için kullanılır; S3 nesne depolama erişim anahtarlarını da başlatmanız gerekiyorsa [Başlatma ve Kimlik Bilgisi Yönetimi](./deploy/init.md) bölümüne bakın.

## Dokümantasyon gezintisi

- [Mimari genel bakış](./arch/overview.md): Tam yığın katman konumlandırması, çok kiracılı yönetişim ve katmanlar arası aynı süreç entegrasyon mekanizması.
- [Nesne depolama katmanı](./arch/storage.md): S3 protokolü uyumluluğu, düzeltme kodu, katmanlı sıkıştırma, sıcak genişletme, fikir birliği yönlendirmesi ve ham disk doğrudan yazma.
- [İlişkisel veritabanı katmanı](./arch/db.md): PostgreSQL uyumluluğu, nesne yönelimli depolama için anahtar-değer motoru, iki katmanlı önbellek, durumsuz hesaplama ve dağıtık işlemler.
- [İşlev çalışma zamanı ve genişletme hizmetleri](./arch/runtime.md): Yerleşik `workerd` işlev çalışma zamanı, dağıtık zamanlanmış görevler, e-posta, sertifika ve alan adı çözümlemesi.
- [Geliştirme ortamı](./deploy/dev.md): Docker ile tek düğüm hızlı başlatma, kalıcılık doğrulaması, çoklu kuruluş yönetimi ve Compose orkestrasyonu.
- [Çevrimiçi küme](./deploy/cluster.md): Linux ikili kurulum paketleri ve systemd dağıtımı, üç düğümlü yüksek kullanılabilirlik ile hesaplama-depolama ayrımı kümeleri.
- [Başlatma ve kimlik bilgisi yönetimi](./deploy/init.md): Tek makine parolası, tüm motorların başlatılması (PostgreSQL ve S3 anahtarları) ve kök yönetici kurtarma.
- [Yönetim katmanı görev dağılımı ve tokenlar](./deploy/control.md): Veritabanı ve HTTP arayüzü görev dağılımı, yerel rol yetkilendirmesi ve birleşik token modeli.
- [PostgreSQL etkinleştirme ve izinler](./pg/provision.md): Çoklu kuruluş ve çoklu veritabanı yönetimi, rol yetkilendirmesi ve yerleşik uzantılar.
- [Valkey kurulumu ve yetkilendirmesi](./valkey/provision.md), [bağlantı ve okuma/yazma](./valkey/usage.md), [Lua betikleri yürütme](./valkey/lua.md), [salt okunur replikalar](./valkey/replica.md) ve [kullanım sorgulama](./valkey/metering.md) içerir.
- [Nesne depolama etkinleştirme ve dağıtımı](./storage/provision.md): Depolama havuzu, erişim anahtarı, istemci erişimi ve çevrimiçi genişletme.
- [İşlev çalışma zamanı etkinleştirme ve dağıtımı](./fn/provision.md): İşlev yayınlama, tetikleyici çağrıları ve süreç içi bağlama.
- [Yapılandırma dosyası referansı](./deploy/config.md): `node.nt` ve isteğe bağlı rollerin `.nt` dosyaları ile ortam değişkenlerinin tam açıklaması.
- [Alan adı çözümlemesi](./dns/provision.md): Otorite alanları ve kayıtları, e-posta dinamik sentezleme kayıtları.
- [Sertifika otomasyonu](./cert/provision.md): ACME otomatik düzenleme ve yenileme, sıcak yükleme ve çoklu uç gönderimi.
- [E-posta hizmeti](./mail/provision.md): E-posta alan adı etkinleştirme, DKIM, yönlendirme ve gönderen hesaplar.

## Kaynak kodundan derleme

İkili dosya boyutunu role göre küçültmek veya çekirdek geliştirmesine katılmak isterseniz, açık kaynak `anydb` deposunu doğrudan klonlayarak derleyebilirsiniz (önceden Rust araç zinciri ve [Bun](https://bun.sh) kurulumu gereklidir):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Kilitlenmiş sürümde bağımsız workerd'yi çekin (uygulama çalışma alanı bağımlılıklarını çözümlemek için gereklidir)
./sync.js

# Sunucu tarafını (anydbd) ve komut satırı aracını (anydb) derleyin
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Varsayılan derleme PostgreSQL, S3, nesne depolama, dağıtık anahtar-değer, fikir birliği, zamanlanmış görevler, alan adı çözümlemesi ve e-posta yeteneklerini içerir; Bazel kurulumu gerekmez. Sunucusuz işlev çalışma zamanını (`workerd`) da dahil etmek isterseniz, Bazel'i kurduktan sonra `worker_workerd` özelliğini etkinleştirmeniz yeterlidir.

Rollere göre bağımsız derleme örnekleri:

```sh
# Yalnızca depolama altyapısını (nesneler, anahtar-değer, konsensüs ve sıkıştırma) derle
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Yalnızca PostgreSQL ve S3 ağ geçidini derle
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Geliştirmeye katılmak ve test paketini çalıştırmak isterseniz, önce `./init.sh` ile paylaşılan geliştirme betiklerini kurun, ardından `./test.sh` komutunu çalıştırın; derlemeden önce çalışma alanı dizinini ön denetlemek için `./sync.js --dry-run` komutunu da kullanabilirsiniz. Daha fazla çalışma alanı doğrulaması, modül bazlı test ve çevrimdışı derleme talimatı için [Tek depo derleme ve test](https://atomgit.com/anydb/anydb/blob/main/BUILD.md) belgesine bakın.

## İlgili depolar ve ek okumalar

- [Docker Hub resmi imajı](https://hub.docker.com/r/anydb/anydb): Linux AMD64 ve ARM64 için çift mimarili önceden derlenmiş imajlar.
- [Konteyner orkestrasyonu ve tek tıkla geliştirme ortamı](https://github.com/anydb-run/docker): Tek makine ve çift depolu geliştirme orkestrasyonu, yerel PostgreSQL karşılaştırma ortamı ve web konsolu.
- [Uyumluluk test paketi](https://atomgit.com/anydb/compat): Gerçek sürücüler ve açık kaynak uygulamalar için uçtan uca uyumluluk doğrulaması.
- [Performans değerlendirme çalışma alanı](https://atomgit.com/anydb/bench): YCSB, TPC-H ve nesne depolama karma yükleri için temel testler.
