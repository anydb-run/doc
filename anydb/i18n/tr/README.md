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

  Her an oluşturulup uzun süre uykuda kalan sınırsız mikro veritabanları karşısında hem donanım hem fatura hesap tutmuyor.

- İşletim ve bakım karmaşıklığı yüksek:

  Geliştirme maliyetlerinin sürekli düşmesiyle "tek cümleyle bir web sitesi yapmak" artık sıradan bir durum.

  Akıllı etmenler için ortam kurmak ve anahtar yapılandırmak, yeni bir işletim ve bakım maliyeti hâline geliyor.

  Veritabanları, nesne depolama, alan adları, sertifikalar, e-posta ve zamanlanmış görevler; daha nicesi.

  Çok sayıda hizmet kendi başına hareket ediyor, bakım maliyeti yüksek.

- Ölçeklenebilirlik sınırlı:

  [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) gibi çözümler SQLite ve nesne depolama üzerine inşa edilmiştir; başlangıcı hafif olsa da tek veritabanı kapasite sınırı yalnızca 10 GB'tır ve yazma işlemleri tek noktalı seri işleme ile sınırlıdır.

  Rastgele oluşturulan bir uygulamanın trafiği patladığında ve verisi hızla arttığında, kısa sürede kapasite ve işlem gücü açısından mimarinin tavanına çarpar.

Yeni bir çağ, yeni bir mimari gerektirir.

AnyDB bu amaçla, Rust üzerinde sıfırdan inşa edilmiştir.

## Teknik Mimari

AnyDB = Nesne depolama + Veritabanı + Sunucusuz fonksiyon çalışma zamanı + Zamanlanmış görevler + E-posta sunucusu + Sertifika otomatik başvurusu + Alan adı çözümlemesi + …

### Nesne Depolama Katmanı

Nesne depolama katmanı, tüm sistemin kalıcı depolama temeli olup eş düğüm tasarımı benimsenmiştir; dış hizmetlere bağımlı olmadan fikir birliği kurulabilir. Veriler silme kodu ve katmanlı şeffaf sıkıştırma ile depolanır; hizmet kesintisi olmadan çevrimiçi sıcak ekleme desteklenir.

#### S3 Protokolü Uyumu

- Standart arayüzler kutudan çıktığı gibi kullanılabilir:

  Dışarıya yönelik olarak S3 protokolüyle yerel uyumluluk sağlar; imzalı kimlik doğrulama, parçalı yükleme, sürüm kontrolü, sunucu tarafı şifreleme, erişim politikaları, alanlar arası yapılandırma ve yaşam döngüsü otomatik sonlandırma temizlemesini destekler.

  Mevcut her dildeki S3 istemcileri ve araçları herhangi bir değişiklik gerektirmeden doğrudan bağlanabilir.

- Büyük ve küçük nesnelerin entegre optimizasyonu:

  Küçük nesneler yazılmadan önce otomatik olarak paketlenip birleştirilir, böylece çok sayıda küçük dosyanın dizini aşırması önlenir; büyük nesneler ise akış tabanlı okuma-yazma kullanır, tüm dosya bellekte önbelleğe alınmaz.

  Depolama kovası ve nesne meta verileri dağıtık anahtar-değer katmanını yeniden kullanır; gerçek veri blokları doğrudan nesne depolama katmanına yazılır.

#### Silme Kodu ile Depolama

- Küme ölçeğine göre esnek yapılandırma:

  Silme kodu, bir veriyi `K` adet veri bloğuna bölerek `M` adet doğrulama bloğu hesaplar; toplamda `K+M` parça üretilir ve bunlar farklı düğümlere veya disklere dağıtılır.

  İster veri blokları ister doğrulama blokları hasar görsün, aynı anda en fazla `M` parça bozulduğunda, geri kalan herhangi `K` parçadan orijinal veri eksiksiz olarak yeniden hesaplanabilir.

  Örneğin `2+1` toplam 3 parça; herhangi 1'i bozulduğunda kalan 2 parça ile kurtarma yapılabilir. `4+2` toplam 6 parça; aynı anda herhangi 2'si bozulsa bile tam kurtarma mümkündür.

  Tek makinede varsayılan olarak doğrudan yazma (`1+0`), ek yedeklilik yoktur.

  Kümedeki düğüm sayısı arttıkça doğrulama blokları daha fazla veri bloğuna yayılır ve birim başına etkin depolama maliyeti düşer.

  3 düğümlü küçük kümeler `2+1` yapılandırılabilir; yalnızca 1,5 kat alan yeter, üç kopyalı depolamaya göre %50 disk tasarrufu sağlar. 6 veya daha fazla diskte `4+2` yapılandırılabilir; aynı 1,5 kat alanda iki disk arızasına eşzamanlı dayanılır. 10 veya daha fazla diske sahip büyük kümelerde `8+2` veya `16+4` yapılandırılabilir; yalnızca 1,25 kat alan yeter, üç kopyalı depolamaya göre %58'den fazla disk tasarrufu sağlar.

- Yavaş diskleri atlama ve eşzamanlı okuma:

  Sistem her diskin sağlık durumunu gerçek zamanlı izler; yavaş veya arızalı disklere otomatik olarak atlanır.

  Okuma sırasında birden fazla diskten eşzamanlı veri çekilir; `K` parça tamamlandığı anda tam veri birleştirilir, tek bir yavaş disk tüm yanıt süresini yavaşlatmaz.

- Arka plan kendi kendini onarma ve otomatik öncelik devri:

  Arka plan düzenli olarak denetim yapar ve hasarlı veya eksik veri parçalarını onarır.

  Çevrimiçi okuma-yazma trafiğinin yoğun olduğu tespit edildiğinde kendi kendini onarma görevi otomatik olarak yavaşlatılır ve iş trafiğine öncelik verilir.

#### Katmanlı Şeffaf Sıkıştırma

- Sıcak-soğuk veri sınıflandırmasına göre sıkıştırma:

  Alt katman, tamamen Rust ile uygulanan `mzstd` (Zstandard) ve LZ4'ü entegre eder.

  Sıcak veriler gecikmeyi korumak için ultra hızlı sıkıştırma kullanır; ılık-soğuk veriler yüksek sıkıştırma oranına sahip `mzstd` ile sıkıştırılır ve paylaşılan sözlükleri destekler. Veritabanı kayıtları, JSON, günlük ve metin gibi yaygın veriler için genellikle %50 ila %75 ek alan tasarrufu sağlar.

- Sıkıştırılamayan verileri otomatik atlama:

  JPEG, PNG, WebP, MP4, GZIP gibi önceden sıkıştırılmış biçimleri ve şifrelenmiş yüksek entropili verileri otomatik olarak tanır; sıkıştırılamayanlar doğrudan orijinal hâliyle diske yazılır, CPU israfı önlenir. Sıkıştırma getirisi çok düşük olduğunda da orijinal metin saklanır.

- Kademeli maliyet düşürme:

  Silme kodu ile şeffaf sıkıştırma birlikte kullanıldığında, geleneksel sıkıştırılmamış üç kopyalı depolama çözümüne kıyasla yaygın metin ve yapılandırılmış verilerin disk kullanımı genellikle orijinalinin dörtte birine ila sekizde birine iner.

#### Çevrimiçi Sıcak Ekleme ve Zarif Kapatma

- Yeni havuzun çevrimiçi yükseltilmesi (ör. `2+1`'den `8+2`'ye):

  Mevcut depolama havuzundaki `K+M` parçalar diske kilitlenir; ekleme işlemi için eski disklerin sökülüp verilerin yeniden hesaplanması gerekmez.

  Küme küçük ölçekten genişletildiğinde, yeni makineler daha az alan kaplayan geniş oranlara (ör. `8+2`) göre yeni bir havuz olarak yapılandırılır. Sistem tüm yeni düğümlerin çevrimiçi olduğunu, disk sayılarının eşleştiğini ve adres çakışması olmadığını ön denetimle doğruladıktan sonra anında çevrimi alır; süreç boyunca hizmet kesintisi olmaz.

  Her düğüm arka planda küme topolojisindeki değişiklikleri sürekli izler; düğüm ekleme, silme veya adres değiştirme işlemlerinde bağlantılar otomatik olarak sıcak yenilenir, hizmetin yeniden başlatılmasına gerek kalmaz.

- Ağırlıklara göre yeni verilerin yönlendirilmesi:

  Her havuzun yazma ağırlığı bağımsız olarak ayarlanabilir. Yeni havuz çevrimi alındığında ağırlığı artırılarak yeni veriler otomatik olarak daha az alan kaplayan yeni havuza akar; eski veriler mevcut havuzda kalarak normal şekilde okunmaya devam eder.

- Hız sınırlamasıyla boşaltma ve eski havuzların güvenli emekliliği:

  Eski `2+1` havuzunu emekliye ayırmak veya eski makineleri çıkarmak gerektiğinde, eski havuzun ağırlığı 0'a ayarlanarak boşaltma moduna alınır.

  Arka plan, eski verileri yeni havuza hız sınırlamasıyla taşır; kesinti noktasından devam etme ve içerik doğrulama desteklenir. İndeks değiştirildikten sonra eski veriler silinir; eşzamanlı yazma işlemleri otomatik olarak atlanır. Taşıma tamamlandıktan sonra eski havuz güvenli şekilde emekliye ayrılabilir veya eski makineler geri alınabilir.

#### Fikir Birliği Protokolü ve Tutarlı Yönlendirme

- QuePaxa Tanıklık Fikir Birliği:

  Kendi geliştirdiğimiz [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) protokolüyle küme üyeliği, parça aidiyeti ve ana-yedek geçişi yönetilir; bağımsız bir meta veri kümesine bağımlılık yoktur.

  Normal koşullarda bir ağ gidiş-dönüşüyle onaylama yapılır; ağ dalgalanmaları veya düğüm arızaları durumunda otomatik olarak uyum sağlanır ve beyin bölünmesi önlenir.

- MementoHash Tutarlı Yönlendirme:

  [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) protokolüyle parçalar düğümlere eşit şekilde eşlenir; hantal sanal düğüm halkası yönetmek gerekmez.

  Yeni düğüm eklendiğinde veya mevcut düğüm çevrimdışı alındığında yalnızca etkilenen küçük veri bölümü taşınır; böylece ekleme işlemi tüm ağda büyük veri taşımasına neden olmaz.

#### Yerel Dizin ve Linux Ham Disk Doğrudan Yazma

Geliştirme ve hafif dağıtımlar için doğrudan yerel dizinlere okuma-yazma yapılır, kutudan çıktığı gibi kullanıma hazırdır.

Linux üretim kümeleri doğrudan ham diskleri devralabilir ve dosya sistemini atlayarak ek yükü azaltabilir.

### İlişkisel Veritabanı Katmanı

Nesne depolama katmanının üzerine, PostgreSQL ile yerel uyumlu dağıtık bir ilişkisel veritabanı inşa edilir; hem tek makine hafifliği hem de yatay ölçeklenebilirlik sağlanır.

#### PostgreSQL Uyumluluğu

- Yerel protokol ve ekosistem uyumluluğu:

  PostgreSQL'in satır protokolüyle doğrudan uyumludur; `psql` ve çeşitli dillerdeki mevcut sürücülerle iş kodunu yeniden yazmaya gerek kalmadan sorunsuz bağlantı kurulabilir.

  Tam işlemler, sorgu optimizasyonu, çevrimiçi tablo değişikliği ve mantıksal replikasyon desteklenir; bağımsız bir ana veritabanı olarak çalışmanın yanı sıra, yedekleme, salt okunur trafik dağıtımı veya sorunsuz geçiş için mevcut PostgreSQL mantıksal replikasyon akışlarına da abone olunabilir.

- Kullanıma hazır yerleşik eklentiler:

  Aşağıdaki yaygın PostgreSQL eklentilerini Rust ile yeniden yazarak motorun içine doğrudan yerleştirdik; harici dinamik kütüphaneler kurmaya gerek kalmadan `CREATE EXTENSION` komutuyla etkinleştirilebilirler:

  - [pgvector](https://github.com/pgvector/pgvector): Vektör depolama ve benzerlik sorgulama; akıllı ajan hafızası ve anlamsal arama için kullanılır.
  - [pg_cron](https://github.com/citusdata/pg_cron): Veritabanı içi zamanlanmış görevler; standart Cron sözdizimiyle SQL'i periyodik olarak yürütür.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Üçlü tabanlı metin bulanık eşleştirme ve benzerlik sorgulama.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Hashleme, şifreleme ve şifre özetleri gibi yaygın şifreleme/şifre çözme fonksiyonları.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Çeşitli standart formatlarda küresel olarak benzersiz UUID'ler oluşturur.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Büyük/küçük harf farkını göz ardı eden dize türü; genellikle e-posta adresleri ve kullanıcı adları için kullanılır.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Çok dilli karakterlerin aksan işaretlerini kaldırarak birleşik sorgulamayı kolaylaştırır.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Dize düzenleme mesafesini ve okunuş benzerliğini hesaplar.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Tek bir sütun içinde hafif anahtar-değer çifti koleksiyonları depolar.

  Ayrıca motor, Çince ve çok dilli tam metin aramayı yerel olarak destekler; aynı zamanda yerel C uzantı uyumluluk katmanı sunarak gerektiğinde harici PostgreSQL eklentilerinin yüklenmesine olanak tanır.

#### Nesne Depolama Üzerine Kurulan Anahtar-Değer Motoru

- Nesne depolamaya yönelik dağıtık motor ([SlateDB](https://github.com/slatedb/slatedb) referanslı):

  Geleneksel veritabanları tabloları ve dizinleri doğrudan bir dizi yerel dosya olarak yazar; bu da tek makine kapasitesi ve dosya tanımlayıcı sayısıyla sınırlıdır.

  AnyDB, [SlateDB](https://github.com/slatedb/slatedb) yaklaşımını referans alarak dağıtık LSM motorunu doğrudan nesne depolama katmanının üzerine kurar: Yazılar önce öncelikle yazma günlüğüne düşer, veriler diske yazıldıktan sonra değişmez sıralı veri dosyaları ve sürüm listeleri oluşturulur ve tamamı nesne depolama katmanında kalıcı olarak saklanır.

  Geleneksel üç kopyalı dağıtık veritabanlarına (veriler üç kopya halinde saklanır, üç kopya da bağımsız olarak tekrar tekrar birleştirilir) kıyasla, doğrudan nesne depolama katmanına yerleşmek silme kodu ve şeffaf sıkıştırma avantajlarını doğal olarak miras alır; disk alanı kullanımını yarıdan fazla azaltır ve çoklu kopyaların tekrarlayan birleştirilmesinden kaynaklanan ek yazma ile işlem gücü israfını ortadan kaldırır.

  Arka plan veri dosyası birleştirme ve çöp toplama işlemleri yalnızca bir kez yürütülür; ayrıca bu işlemler `anydb-compactd` adlı bağımsız bir işleme bölünerek ucuz makinelerde asenkron olarak tamamlanabilir ve çevrimiçi sorguların CPU ile disk bant genişliği işgal edilmez.

- Nesne depolama ile veritabanı motorunun entegrasyonu, uzak çağrı yükünü ortadan kaldırır:

  Piyasadaki yaygın "veritabanı artı bulut nesne depolama" çözümlerinde, her günlük yazma veya soğuk veri geri getirme işlemi, alan adı çözümlemesi, şifreli el sıkışma, imzalı kimlik doğrulama ve ağ geçidi aktarımı gibi adımlardan geçerek harici S3 hizmetine HTTPS üzerinden çağrı yapar; tek bir istek genellikle 10 ila 50 milisaniye sürer, uzun kuyruklu gecikmeler ise 50 ila 150 milisaniyenin üzerine çıkabilir. Yüksek frekanslı yazmalar ayrıca önemli miktarda arayüz çağrı faturası oluşturur.

  AnyDB, nesne depolama ile veritabanı motorunu tek bir sistemde birleştirerek harici S3 ağ geçidi zincirini tamamen devre dışı bırakır:

  Tek makine veya hesaplama-depolama karışık düğümlerinde, veritabanı motoru aynı işlem içinde nesne depolama katmanını doğrudan çağırır; sıfır ağ serileştirme yüküyle doğrudan yerel NVMe okuma/yazma işlemleri gerçekleştirilir ve tek bir gidiş-dönüş 0,1 ila 0,5 milisaniye seviyesindedir.

  Çok düğümlü kümelerde, makineler arası okuma/yazma yapılsa bile düğümler arası iletişim hafif QUIC ikili uzun süreli bağlantılar üzerinden doğrudan gerçekleşir (yerel ağda varsayılan olarak şifrelenmemiş doğrudan aktarım ve CRC32C doğrulaması kullanılır; kamu ağı üzerinden geçişte ise isteğe bağlı olarak çift yönlü TLS şifreli kimlik doğrulaması etkinleştirilir); yerel ağ içinde gidiş-dönüş süresi genellikle 0,5 ila 2 milisaniye civarındadır.

  Kapsamlı bir tahminle, harici bulut nesne depolama mimarisine kıyasla AnyDB, işlem günlüğü senkronizasyonu ve soğuk sorgu geri getirme gibi iki temel yolda gecikmeyi genellikle 10 ila 50 kat azaltabilir (onlarca milisaniyeden milisaniye altı veya 1 ila 2 milisaniyeye) ve aynı zamanda harici nesne depolamanın isteğe bağlı kullanım ücretlerini tamamen ortadan kaldırır.

  8 çekirdekli YCSB temel ölçüm testlerinde, uçtan uca SQL nokta sorgularının medyan gecikmesi yaklaşık 0,13 milisaniye, okuma-yazma karışık yüklerinin medyan gecikmesi ise yaklaşık 0,86 milisaniye olarak ölçülmüştür; genel yanıt süresi yerel veritabanı seviyesine yakındır.

#### İki Kademeli Hibrit Önbellek ve İsteğe Bağlı Soğuk Okuma

- Bellek artı yerel diskten oluşan iki kademeli hibrit önbellek ([foyer](https://github.com/foyer-rs/foyer) referanslı):

  Nesne depolamanın düşük maliyetini ve sınırsız kapasitesini, yerel veritabanının düşük gecikmesiyle birleştirmek için motor, [foyer](https://github.com/foyer-rs/foyer) yaklaşımını referans alarak her çekirdek için kilitsiz iki kademeli hibrit önbellek uygulamıştır.

  İlk kademe olarak bellek içinde `S3-FIFO` önbelleği, ikinci kademe olarak ise yerel NVMe alan diski önbelleği kullanılır; frekans filtresi sayesinde yalnızca tekrar tekrar erişilen sıcak veri bloklarının diske yazılması sağlanır, böylece nadir görülen büyük tablo taramalarının sıcak önbelleği boşaltması engellenir.

  Aynı veri bloğuna yönelik eşzamanlı geri getirme istekleri de otomatik olarak birleştirilerek yinelenenler ortadan kaldırılır; bu sayede sıcak blokların geçersiz hale gelmesinin neden olabileceği önbellek çökmesi önlenir.

- İnce taneli, isteğe bağlı soğuk okuma:

  Soğuk bir sorgu önbellekte bulunmadığında, tüm veri dosyasını indirmeye gerek yoktur.

  Nokta sorgular, varsayılan 16 KB'lık veri blokları (4 KB ila 64 KB arasında ayarlanabilir) üzerinden hassas aralıkla çekilir; soğuk bir dosyanın son kısmı ilk kez okunduğunda dizin ve filtreler 64 KB'lık bloklar halinde birleştirilerek geri getirilir.

  Aralık taraması, komşu blokları otomatik olarak en fazla 1 MB'lık ardışık okuma birimlerine birleştirerek soğuk başlangıç gecikmesi ile sıralı iş hacmi arasında denge kurar.

#### Durumsuz hesaplama ve kalıcılık garantisi

- Hesaplama katmanı durumsuzdur; istenildiği an ölçeklendirilebilir, çökme durumunda ek yük oluşturmaz:

  Bağlantı ve sorgu yürütmesinden sorumlu SQL ağ geçidi tamamen durumsuzdur, yerel olarak hiçbir kalıcı veri tutmaz ve trafiğe göre düğüm sayısı istenildiği an artırılıp azaltılabilir.

  Parçacık okuma-yazma işlemlerini üstlenen anahtar-değer hesaplama düğümleri de yetkili verileri yerel diske kaydetmeye güvenmez: bellek yazma tamponları ve iki seviyeli önbellek yalnızca istenildiği an atılabilecek hızlandırma katmanlarıdır; düğümler parçacıkları yalnızca kira sözleşmeli münhasır haklarla yönetir.

  Herhangi bir hesaplama düğümünün beklenmedik şekilde güç kaybetmesi, sonlandırılması veya doğrudan çevrimdışı bırakılması durumunda manuel kurtarma veya yerel disk kopyalama işlemi gerekmez.

  Eski düğümün kira süresi dolduğunda (varsayılan 15 saniye, isteğe göre yapılandırılabilir) veya devir için aktif olarak kapatıldığında, kümedeki diğer düğümler parçacığı otomatik olarak devralır: Önce nesne depolama katmanında atomik olarak artan bir dönem numarası oluşturarak bir bariyer kurulur ve eski düğümün olası gecikmeli yazma işlemleri doğrudan reddedilerek beyin bölünmesi önlenir; ardından nesne depolamadan en son envanter okunur ve diske yazılmamış günlükler yeniden oynatılarak hizmet hızla geri yüklenir.

- Kalıcılık garantisi (onaylanmış işlemlerde sıfır veri kaybı):

  İlişkisel veritabanındaki tüm işlem onayları —ister tek parçacık ister parçacıklar arası olsun— zorunlu olarak senkron grup onayı yolundan geçer: Birden fazla eşzamanlı işlemin ön yazma günlükleri toplu olarak birleştirilir ve yalnızca nesne depolama katmanına kalıcı olarak yazılıp onay alındıktan sonra istemciye işlem başarılı mesajı gönderilir.

  Çok düğümlü kümelerde günlükler, alt katmandaki çoklu makine yedekliliği üzerinden diske yazılır; istemci `COMMIT` başarılı mesajını aldığı sürece, hesaplama düğümü bir sonraki milisaniyede güç kaybına uğrasa bile onaylanmış veriler asla kaybolmaz (sıfır veri kaybı). Onaylanmamış işlemler ise arıza kurtarma sonrasında otomatik olarak geri alınır.

  Alt katmandaki anahtar-değer motoru ayrıca, çok kısa süreli veri kaybına tolerans gösterip en yüksek iş hacmini hedefleyen önbellek benzeri senaryolar için isteğe bağlı asenkron toplu yazma modunu da sunar; standart SQL işlemleri ise varsayılan olarak senkron yazmayı kesin olarak garanti eder.

#### Dağıtık işlem uygulaması

- Merkezi olmayan zamanlama ve çoklu sürüm anlık görüntüleri:

  AnyDB, bağımsız bir merkezi zamanlama sunucusuna güvenmez; bu sayede merkezi tek hata noktası darboğazından ve düğümler arası zaman damgası alma için gereken ek gidiş-dönüş gecikmesinden kaçınılır.

  Her düğüm, küresel olarak artan sürüm zaman damgaları oluşturmak için karma mantıksal saat (HLC) kullanır. Tüm veriler anahtara ek olarak zaman damgasıyla çoklu sürüm halinde saklanır; okuma istekleri doğrudan ilgili anlık görüntü sürümünü okur, bu nedenle okuma ve yazma işlemleri birbirini engellemez.

- Yerel yazma tamponu ve hafif kaydetme noktaları:

  İşlem yürütülmesi sırasındaki değişiklikler önce yerel örtü katmanında tamponlanır ve onaylanmadan önce alt katman depolamayı etkilemez.

  İç içe `SAVEPOINT` ve yerel geri alma işlemleri yalnızca ilgili alt işlemin kendi değiştirdiği anahtarları geri alır; maliyeti alt işlemin değişiklik miktarıyla orantılıdır ve karmaşık iş mantığı ile hata yönetimi senaryoları için uygundur.

- Tek parçacıkta koordinasyonsuz hızlı yol:

  Çoğu tek veritabanı veya tek parçacık işlemi, karmaşık iki aşamalı onayı başlatmak zorunda değildir.

  Onaylama sırasında tüm değişiklikler aynı parçacık içindeyse, motor parçacık içinde yazma çakışmalarını ve ön koşulları sırayla doğrular, tek bir senkron grup onayıyla günlüğe yazar ve atomik olarak etkinleştirir; ek işlem durumu kaydı veya düğümler arası koordinasyon maliyeti olmaz.

- Parçacıklar arası isteğe bağlı iki aşamalı onay:

  Bir işlem aynı anda birden fazla parçacığı değiştirdiğinde, otomatik olarak birincil anahtarı tek atomik onay noktası olarak kullanan iki aşamalı onaya yükseltilir:

  Birinci aşama (hazırlık): Katılımcı tüm parçacıklara eşzamanlı olarak kalıcı niyet kilitleri (birincil anahtar konumu ve son kullanma süresi kaydedilir) ve beklemedeki kayıtlar yazılır, ardından diske senkronize edilir; herhangi bir parçacık çakışma tespit ederse işlem derhal durdurulur ve niyet kilitleri temizlenir.

  İkinci aşama (birincil anahtar atomik onayı): Birincil anahtarın bulunduğu parçacığa onaylanmış durum ve onay zaman damgası yazılır ve diske senkronize edilir. Bu adım başarılı olduğu anda tüm dağıtık işlem atomik olarak etkinleşmiş sayılır; koordinasyon düğümü bu anda çökse bile, daha sonra kalan niyet kilitlerini okuyan istekler otomatik olarak birincil anahtar durumunu sorgulayarak onayı ilerletir veya süresi dolmuş kilitleri temizler.

  Üçüncü aşama (ikincil parçacıklarda etkinleştirme): Diğer katılımcı parçacıklardaki niyet kilitleri eşzamanlı olarak resmi veri sürümlerine dönüştürülür ve kilit kayıtları temizlenir.

- Tam izolasyon seviyeleri ve karamsar satır kilitleri:

  PostgreSQL standartlarına uygun `READ COMMITTED` (varsayılan, her ifade en son onaylanmış anlık görüntüyü okur), `REPEATABLE READ` (işlem düzeyinde anlık görüntü izolasyonu) ve dağıtık `SERIALIZABLE` (onaylama sırasında okuma kümesi ve predikat dönemini doğrulayarak yazma sapmasını önler) seviyelerini yerel olarak destekler.

  Ayrıca `SELECT ... FOR UPDATE` ve `FOR SHARE` karamsar satır kilitlerini de destekler; yüksek rekabetli sıcak satır güncellemeleri doğrudan kilit kuyruğuna alınarak karamsar yeniden denemelerin boşa harcanmasını önler.

#### Sonsuz veritabanı ve sonsuz tablo

Standart PostgreSQL'de her veritabanı veya tablo oluşturulduğunda, dosya sisteminde yeni bir dizin ve birden fazla fiziksel dosya oluşturulur, sistem dizinleri kopyalanır; bu da birkaç MB disk alanı, önemli miktarda kalıcı bellek ve dosya tanımlayıcısı tüketir, on binlere ulaşıldığında düğümü yavaşlatır.

AnyDB'de her organizasyon, veritabanı ve tablo, birleşik ve sıralı bir anahtar uzayındaki hafif numaralandırılmış bir önekten ibarettir; tüm satır verileri, dizinler ve sistem katalogları birleşik bir anahtar-değer kodlamasıyla saklanır.

Veritabanı ve tablo oluşturma işlemleri fiziksel dosya oluşturmaz, bağımsız süreç veya sabit bellek havuzu tahsis etmez: Boş bir organizasyon veya veritabanı oluşturulduğunda diskte yalnızca yaklaşık 1 KB meta veri eklenir; boş bir tablo oluşturulduğunda ise yalnızca birkaç yüz baytlık tablo yapısı meta verisi eklenir.

Çalışma zamanı meta verileri ve veri blokları isteğe göre yüklenir, boşta kalanlar otomatik olarak temizlenir. Kümede milyonlarca akıllı ajan tarafından oluşturulmuş ve uzun süre uyku modunda kalmış veritabanı ve tablo bulunsa bile, istek olmadığında bellek tüketimi neredeyse sıfırdır; istek geldiğinde anında yanıt verir, iş hacminde ani artışlar olduğunda aynı alt katman parçacık mekanizması otomatik olarak yatay ölçeklenir.

#### Uzun vadeli planlama

Gelecekte aynı temel altyapı üzerinde Valkey, MariaDB ve Oracle protokol desteği genişletilecektir.

Bu, yalnızca birden fazla veritabanını aynı sürece sığdırmak anlamına gelmez; aksine alt katmandaki ayrıştırılmış tasarımdan kaynaklanır:

- Protokol ve depolama-yürütme ayrıştırması:

  Nesne depolama, dağıtık işlem anahtar-değer motoru, dizinler, tam metin arama ve genel SQL sorgu planlama ile yürütme bileşenlerinin tümü, belirli veritabanı hat protokollerinden ayrıştırılmıştır.

  Yeni bir veritabanı protokolü entegre etmek için yalnızca ilgili ağ protokolü ve sözdizimi uyarlamasını uygulamak yeterlidir; doğrulanmış depolama ve yürütme çekirdeği doğrudan yeniden kullanılabilir.

- Birleşik çoklu kiracı ve anahtar uzayı izolasyonu:

  Ağ dinleme, organizasyon izolasyonu, yetki doğrulaması ve gerçek zamanlı kullanım ölçümü, tasarım aşamasından itibaren motor türüne göre soyutlanmıştır; farklı protokoller verilerini bağımsız anahtar uzayı öneklerinde saklar ve birbirini etkilemez.

  Gelecekte birden fazla veritabanı protokolü etkinleştirildiğinde, her veritabanı için ayrı ayrı dağıtım ve yedekleme yapmaya gerek kalmadan yalnızca tek bir depolama kümesi ve işletim-bakım sistemi sürdürülecektir.

### Sunucusuz fonksiyon çalışma zamanı katmanı

Cloudflare'in açık kaynaklı motoru [workerd](https://github.com/cloudflare/workerd) entegre edilerek sunucusuz fonksiyon çalışma zamanı sağlanır; akıllı ajanlar ve geliştiriciler, iş mantığını doğrudan verilerin yanına dağıtabilir.

- Aynı süreç içinde veritabanına, nesne depolamaya ve e-postaya doğrudan bağlantı:

  Fonksiyonlar AnyDB'nin aynı hizmet sistemi içinde çalışır ve yerleşik bağlamalar aracılığıyla kendi organizasyonlarındaki veritabanına (salt okunur veya okuma-yazma), nesne depolama kovalarına ve e-posta gönderme yeteneklerine doğrudan erişebilir.

  İş kodunun artık harici bağlantı dizgisi ve üçüncü taraf API anahtarları birleştirmesine gerek kalmaz; dış ağ geçidi üzerinden ek gecikme de ortadan kalkar.

  Aynı zamanda şifreleme anahtarı yönetimi, standart `fetch` istekleri ve giden ağ politikası kontrolü de sunulur.

- Atomik yayınlama ve işlem olay tetikleme:

  Kod paketleri sürüm envanteriyle atomik olarak yayınlanır ve değiştirilir; dağıtım sırasında ilişkili zamanlanmış görev yapılandırmaları otomatik olarak senkronize edilir.

  Veritabanı işlem posta kutusuna dayalı yerleşik olay tetikleme mekanizması: İş mantığı veritabanına yazarken aynı işlem içinde tetikleyici olayları kaydeder; bu, veri onayı ile fonksiyon tetiklenmesinin kesin olarak tutarlı olmasını sağlar. Teslimat başarısızlıklarında üstel geri çekilme ile otomatik yeniden deneme yapılır.

- Çoklu kiracı izolasyonu ve kaynak koruma bariyerleri:

  V8 izolasyon kumbarası üzerinde çalışır; çekirdek başına eşzamanlı örnek sayısını sınırlar ve tek örneğin bellek kullanımını (varsayılan 64 MB) ile tek çalıştırma zaman aşımını (varsayılan 30 sn) kısıtlayarak anormal betiklerin düğümü çökertmesini engeller.

### Zamanlanmış Görev Katmanı

Dağıtık anahtar-değer altyapısı üzerine kurulan birleşik zamanlama katmanıdır; tek bir motor hem veritabanı periyodik görevlerini hem de sunucusuz fonksiyonların zamanlanmış uyanışlarını kapsar, ayrıca harici bir zamanlama sistemi kurmaya gerek kalmaz.

- `pg_cron` ve hizmetler arası zamanlama ile uyumludur:

  Veritabanı içinde `pg_cron` 1.6 ile yerel uyumluluk sağlar; standart SQL ile periyodik ve tek seferlik zamanlanmış görevleri yönetebilir, yürütme geçmişini sorgulayabilirsiniz.

  Aynı zamanlama motoru, planlamaya göre doğrudan sunucusuz fonksiyonları veya olay akışlarını da tetikleyebilir; periyodik veri temizliği, zamanlı rapor özetleri ve ajanların zamanlanmış uyanışı için uygundur.

- Dağıtık tekrar çalıştırma önleme ve arıza kendini onarma:

  Zamanlama durumu dağıtık anahtar-değer parçalarında kalıcı olarak saklanır; parça zaman damgası bariyeri ve görev kiralama (varsayılan 30 sn) mekanizmasıyla yürütme hakkı devralınır.

  Süresi dolan her görev aynı anda yalnızca yetkili ana düğüm tarafından bir kez devralınır; yürütme düğümü yarı yolda arızalanırsa kiralama süresi dolduktan sonra başka bir düğüm otomatik olarak devralır; ne görev atlanır ne de tekrar yürütülür.

- Olay güdümlü uyanış ve eşzamanlılık kontrolü:

  Zamanlama döngüsü en erken süresi dolan göreve göre hassas biçimde uyur-uyanır; yeni görev yazıldığında veya parça geçişinde anında yanıt vererek sık boş sorgulama kaynaklı CPU tüketimini önler; aynı zamanda tek makinenin maksimum eşzamanlılık sayısını sınırlayarak toplu tetiklemelerin alt katmanları çökertmesini engeller.

### E-posta, Sertifika ve Alan Adı Çözümlemesi

"Tek komutla tam bir web sitesi yayına alma" senaryosuna yönelik; isteğe bağlı olarak etkinleştirildiğinde web sitesi arka ucunda sık kullanılan ağ ve iletişim altyapısını tamamlar, aynı depolama ve çok kiracılı izin sistemini paylaşır:

- E-posta hizmeti: İsteğe bağlı olarak gelen ve giden e-posta yetenekleri etkinleştirilebilir; e-posta işleme için sunucusuz fonksiyonlarla koordineli çalışma desteklenir.
- Sertifika otomatik başvurusu: Alan adı TLS sertifikaları merkezi olarak doğrulanır, saklanır ve dağıtılır; çoklu alan adı HTTPS işletimi basitleştirilir.
- Otoriter alan adı çözümlemesi: Dahili UDP/TCP otoriter alan adı çözümleme hizmeti, veritabanı ve nesne depolamayla birlikte tek noktadan site barındırma sağlar.

### Çok Kiracılı Yönetim Katmanı

Birleşik çok kiracılı mekanizma tüm protokoller boyunca uzanarak çok sayıda kuruluşun aynı kümeyi güvenli şekilde paylaşmasını sağlar.

- Hafif izolasyon:

  Veri alanları ve izinler kuruluş ve veritabanı bazında izole edilir; boşta olan kuruluşlar neredeyse hiç kalıcı iş parçacığı veya bellek tüketmez.

- Zaman aşımı ve kota:

  Kuruluş, veritabanı, rol ve oturum olmak üzere dört seviyeli zaman aşımı sınırlaması desteklenir; PostgreSQL ve S3 kaynak kotaları birleşik olarak yönetilir.

- Gerçek zamanlı ölçüm:

  Kuruluş bazında hesaplama, okuma/yazma ve depolama kullanımı sürekli istatistiklenir; bu, doğrudan faturalandırma ve maliyet paylaştırma ile entegrasyonu kolaylaştırır.

### Katmanlar Nasıl Entegre Edilir

Katmanlı yapı, birden fazla mikroservisin karşılıklı yönlendirme yapması anlamına gelmez. AnyDB, iki mekanizma aracılığıyla tüm yetenekleri tek bir bütün halinde birleştirir.

- Aynı işlem içi doğrudan bağlantı ve düğümler arası şeffaf geçiş:

  Tek makine kurulumunda katmanlar aynı işlem içinde doğrudan çağrılır; ağ serileştirme ek yükü bulunmaz.

  Birden fazla makineye ayrıldığında aynı arayüz, düğümler arası QUIC ağ çağrılarına otomatik olarak geçer (dahili ağda varsayılan olarak şifreleme olmadan + CRC32C doğrulama ile ek yük azaltılır, genel ağ üzerinden geçişte çift yönlü TLS şifreli kimlik doğrulaması etkinleştirilir); üst katman mantığı değişmez.

- İsteğe bağlı modül kesimi ve dizin tabanlı rol düzenleme:

  Sunucu tarafı derleme zamanında modülleri isteğe bağlı olarak kesmeyi destekler; çalışma zamanında yapılandırma dizinine ilgili `.nt` dosyalarını eklemek yeterlidir, bu makinenin rolü belirlenir.

  Aynı imaj hem çok yönlü tek düğüm olarak başlatılabilir hem de yalnızca depolama düğümü, fikir birliği tanık düğümü, arka plan birleştirme düğümü veya durumsuz protokol ağ geçidi olarak ayrılabilebilir.

## Mimari Avantajlar

### Yüksek Yoğunluklu Mikro Veritabanları ve Çok Düşük Boşta Kalma Maliyeti

- Tek çekirdekte çok düşük temel gürültü:

  Altyapı, kendi geliştirdiğimiz çekirdek başına tek iş parçacıklı çalışma zamanı [hio](https://atomgit.com/anydb/hio) üzerine kuruludur; tek çekirdekte kalıcı bellek tüketimi 64 KB'ın altındadır ve çekirdek içi kilit içermeyen zamanlama kullanılır.

  11 farklı platformdaki gerçek makinelerde ve 103 referans senaryosunda yapılan karşılaştırmada, yaygın Rust asenkron çalışma zamanlarına kıyasla ortalama ×1,4 hız artışı sağlanmıştır.

- Çok sayıda boşta bağlantı neredeyse hiç bellek tüketmez:

  Linux üzerinde yapılan testlerde 20.000 boşta TCP bağlantısı yalnızca 311,2 KiB yığın belleği kullanmıştır; bu, bağlantı başına 15 bayta denk gelmektedir (bkz. [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Uzun süre boşta kalan oturumlar otomatik olarak susuzlaştırılarak uykuya alınır ve boşta kalan fiziksel bellek işletim sistemine geri verilir.

- Boşta mikro veritabanlarında kalıcı süreç yoktur:

  Kuruluşlar ve veritabanları birleşik anahtar uzayında hafif şekilde izole edilir; boşta olan veritabanları için ayrı süreçler veya sabit bellek havuzları tahsis edilmez, bu da tek bir makinenin çok sayıda uyuyan veritabanını barındırmasını sağlar.

### Depolama Maliyetlerinde Büyük Düşüş

- Silme kodu ve şeffaf sıkıştırmanın birleşimi:

  Silme kodu, geleneksel üç kopya yöntemine göre %50 ila %58'den fazla disk alanı tasarrufu sağlarken, `mzstd` ve LZ4 katmanlı şeffaf sıkıştırmasıyla birleştiğinde yapılandırılmış ve metin tabanlı verilerin gerçek disk kullanımı, geleneksel sıkıştırılmamış üç kopya yöntemine göre dörtte bire ila sekizde bire düşebilir.

- Harici nesne depolama faturalarından kurtulma:

  Veriler doğrudan kendi disklerinize yazılır; harici bulut nesne depolama hizmetlerinin istek ücretleri ve dışa aktarma trafik ücretlerinden tasarruf sağlanır.

### Tek Veritabanı Üst Sınırını Aşma ve Sorunsuz Yatay Genişletme

- Çok hafif başlangıç, veri artışı sırasında veritabanı taşıma gerekmez:

  10 GB sınırı ve tek noktalı yazma kısıtlamalarına tabi tek veritabanı çözümlerinin aksine, AnyDB'nin altyapısı doğası gereği dağıtık parçalı depolama üzerine kuruludur.

  Kolayca oluşturulan mikro veritabanları trafik aniden arttığında otomatik olarak parçalar ve düğümler arası genişler; kesinti gerektiren bölme veya motorlar arası taşıma işlemi gerekmez.

- Arka plan birleştirme ile çevrimiçi sorgulamanın ayrılması:

  Yoğun disk kullanımı gerektiren veri birleştirme ve geri kazanım işlemleri bağımsız düşük maliyetli makinelerde çalıştırılabilir; bu, yüksek eşzamanlılık altında sorgu gecikmesinin istikrarlı kalmasını sağlar.

### Tek Altyapı Tüm Yığını Kapsar, İşletme Maliyetlerini Düşürür

- Birden fazla harici hizmetin bir araya getirilmesine veda:

  Tek bir imaj; veritabanı (vektör ve tam metin araması dahil), S3 nesne depolaması, isteğe bağlı olarak etkinleştirilebilen alan adı çözümlemesi, sertifika otomatik başvurusu, e-posta, zamanlanmış görevler ve sunucusuz fonksiyon çalışma zamanını bir arada barındırır.

  Artık onlarca harici bulut hizmeti arasında anahtarları tekrar tekrar yapılandırmaya gerek kalmaz; tek bir kuruluş etrafında yetkilendirme, kotalama ve tek tıkla geri alma işlemleri merkezi olarak yönetilir.

- Yerel koruma ve kullanım bazlı ölçüm:

  Dört seviyeli zaman aşımı kontrolü, kaynak kotası ve gerçek zamanlı kullanım ölçümü tüm protokolleri kapsar; hem kontrolden çıkan görevleri engeller hem de doğrudan fiili tüketime göre faturalandırmayı kolaylaştırır.

## Tek Makine Geliştirme Eğitimi

Resmi imaj [Docker Hub](https://hub.docker.com/r/anydb/anydb) üzerinde yayınlanmıştır (`anydb/anydb`); Linux AMD64 ve ARM64 mimarileri için sunulur, ayrıcalıksız `distroless` temelinden oluşturulmuştur.

İmaj, `anydbd` sunucusu, `anydb` istemcisi ve varsayılan tek düğüm yapılandırmasını içerir; başlatıldığında nesne depolama, PostgreSQL, S3 ağ geçidi ile yönetim ve izleme arayüzleri otomatik olarak etkinleşir.

### Tek Komutla Başlatma

İmajı çekin ve kalıcı birimle tek düğümlü bir örnek başlatın; parolayı kendi şifrenizle değiştirin:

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

Varsayılan olarak açılan yerel portlar şunlardır:

- `127.0.0.1:5432`: PostgreSQL protokolü giriş noktası; varsayılan kullanıcı adı ve veritabanı adı `anydb`'dir.
- `127.0.0.1:9000`: S3 nesne depolama giriş noktası; varsayılan olarak SigV4 imza doğrulaması açıktır.
- `127.0.0.1:9187`: İşletim ve yönetim giriş noktası; `/livez` canlılık denetimi, `/healthz` hazır olma denetimi ve `/metrics` izleme metrikleri sunar.

Verileri doğrudan ana makine dizinine bağlamak isterseniz, ayrıcalıksız konteynerin (varsayılan UID `65532`) yetersiz yazma izni sorununu önlemek için mevcut kullanıcıyla aynı `--user` ayarını iletmeniz önerilir:

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Düğüm Sağlık Durumunu Kontrol Etme

Düğümün hazır olduğunu doğrulayın ve metrik çıktısını görüntüleyin:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

PostgreSQL protokol yığınını test etmek için doğrudan imajın dahili teşhis komutunu çalıştırabilirsiniz:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Veritabanına bağlanın ve kalıcılığı doğrulayın

İmaj, ana makinede `psql` kurulu olmasa bile doğrudan tablo oluşturup sorgu yapmanıza olanak tanıyan dahili `anydb` istemcisini içerir:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Yerel makinede `psql` veya herhangi bir dil için PostgreSQL sürücüsü kuruluysa, standart yöntemiyle doğrudan bağlanın:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Konteyneri yeniden başlatın ve verilerin alt katmandaki nesne segmenti depolamasına kalıcı olarak yazıldığını doğrulayın:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Çoklu organizasyon yönetimi ve S3 ağ geçidini deneyimleyin

Dahili istemciyi kullanarak bir organizasyon oluşturun ve organizasyon listesini görüntüleyin:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Aynı düğümdeki S3 ağ geçidi portunu test edin. Kök dizine anonim erişim, S3 standardına uygun olarak `403 AccessDenied` döndürecektir; bu, kimlik doğrulama zincirinin etkinleştiğini gösterir:

```sh
curl -i http://127.0.0.1:9000/
```

Organizasyon için bir erişim anahtarı oluşturduktan sonra, herhangi bir S3 uyumlu SDK veya komut satırı aracının uç noktasını `http://127.0.0.1:9000` adresine yönlendirerek aynı örnekte nesneleri okuyup yazabilirsiniz.

### Compose ile yerel geliştirme ortamını düzenleyin

Uzun süreli yerel geliştirme için parola, veri birimleri ve sağlık denetimlerini yönetmek üzere `compose.yaml` kullanılması önerilir:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Başlatın ve sağlık denetiminin geçmesini bekleyin:

```sh
docker compose up -d --wait
docker compose ps
```

Parolasız web konsolu (pgAdmin 4, DbGate vb.) veya yerel PostgreSQL karşılaştırma ortamı içeren tek tıkla düzenleme gerekiyorsa, doğrudan bağımsız [Konteyner Dağıtım Deposu](https://github.com/anydb-run/docker) kullanılabilir (Yerel yansıma: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Küme dağıtım rehberi

Tek düğümden kümeye geçiş için imajı değiştirmeniz veya harici koordinasyon bileşenleri eklemeniz gerekmez.

Her ana makine için bir [NestedText](https://nestedtext.org/) yapılandırma dizini hazırlayıp `/etc/anydb` konumuna bağlamanız yeterlidir; böylece üç düğümlü yüksek kullanılabilirlik kümesi veya daha ileri düzeyde depolama-hesaplama ayrımı mimarisi oluşturulabilir.

### Port ve ağ planlaması

Dışa açık portların (`5432`, `9000`, `9187`) yanı sıra, düğümler arası QUIC iletişimi `peer_listen` adresinden başlayan ardışık üç UDP portunu (varsayılan olarak `9200` ila `9202`) kullanır.

Dağıtımdan önce küme içi ağ güvenlik duvarında bu UDP port grubuna izin verin.

### Senaryo 1: Üç düğümlü simetrik yüksek kullanılabilirlik kümesi

Üç dahili ana makinenin sırasıyla `10.0.0.1` (Düğüm 1), `10.0.0.2` (Düğüm 2) ve `10.0.0.3` (Düğüm 3) olduğunu varsayalım. Bu düğümler, üç kopyalı tanıklık konsensüsü ve `2+1` silme kodlu nesne havuzunu oluşturarak tek bir düğümün çökmesi durumunda veri kaybı veya hizmet kesintisi yaşamadan dayanıklılık sağlar.

Düğüm 1 üzerinde `./conf` yapılandırma dizinini oluşturun ve aşağıdaki dört dosyayı yazın:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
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

Düğüm 2 ve Düğüm 3'te aynı dizini kullanın; yalnızca `node.nt` dosyasındaki `node_id` ve `peer_listen` değerlerini sırasıyla `2` / `10.0.0.2:9200` ve `3` / `10.0.0.3:9200` olarak değiştirin.

Üç ana makine de yerel yapılandırma ve veri dizinlerini bağlayarak konteyneri ana makine ağ modunda başlatın:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Üç düğüm de başlatıldıktan sonra, düğümlerin hazır durumunu ve tanıklık konsensüsü üyelerini doğrulayın:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Bu noktada herhangi bir düğümün `5432` veya `9000` portuna yazılan veriler, parçalama yönlendirmesi ve nesne katmanı aracılığıyla düğümler arası kalıcı olarak otomatik senkronize edilir; iş tarafı, tek bir dış giriş noktası sağlamak için ön uca standart bir katman 4 yük dengeleyici bağlayabilir.

### Senaryo 2: Rollere göre depolama-hesaplama ayrımı kümesi

İş yükü artmaya devam ettiğinde, durumlu depolama ile durumsuz hesaplama girişlerini ayrı ayrı dağıtarak her katmanı bağımsız olarak ölçeklendirebilirsiniz.

- Bağımsız durumsuz protokol ağ geçidi (örneğin Düğüm 4 `10.0.0.4`):

  `node.nt` dosyasında yerel depolama ve konsensüsü devre dışı bırakın; yalnızca arka uç kümesine yönlendirme listesini koruyun ve yapılandırma dizininde sadece `pg.nt` veya `s3.nt` dosyalarını bulundurun.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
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

- Bağımsız asenkron sıkıştırma düğümü:

  Düşük maliyetli bir makinede `compact.nt` yapılandırın ve `anydbd --roles compact` veya bağımsız `anydb-compactd` arka plan sürecini çalıştırın.

  LSM birleştirme ve çöp toplama işlemlerini çevrimiçi sorgu düğümlerinden ayırın.

- Veri merkezi arası çift yönlü TLS koruması:

  Düğümler internet üzerinden iletişim kurarken, düğümler arası QUIC çift yönlü kimlik doğrulaması ve şifrelemeyi etkinleştirmek için `node.nt` dosyasının `tls` bölümünde tam `peer_ca_cert`, `peer_cert` ve `peer_key` yapılandırmaları belirtilmelidir.

- Linux üzerinde doğrudan NVMe yazma:

  Üretim depolama düğümleri, `obj.nt` dosyasının `nvme_li` bölümünde ham blok aygıt yollarını tanımlayabilir.

  Boş bir ham diski ilk kez başlatırken, sistem diskine yanlışlıkla yazmayı önlemek için `--roles obj --init-raw-cluster <32 bit onaltılık küme kimliği> --init-raw-device <ana aygıt numarası:ikincil aygıt numarası:bayt sayısı>` komutuyla aygıt kimliğinin açıkça onaylanması gerekir.

### Yapılandırma seçenekleri hızlı referans

`node.nt` dosyasındaki yaygın alanların açıklamaları:

- `node_id`: Küme içinde benzersiz düğüm numarası.
- `worker_core_cnt`: Çalışma çekirdeği sayısı. Sistem, her çalışma çekirdeğine bağımsız bir olay döngüsü bağlar ve altyapı çekirdeklerini arka plan geri dönüşümü ile değişiklik akışlarını işlemek üzere ayırır.
- `pin_cpu_li`: İsteğe bağlı CPU çekirdeği bağlama listesi (örneğin `1,2,3,4`), üretim ortamlarında çekirdekler arası izolasyon için kullanılır.
- `keyspace_prefix`: Tüm motorlar tarafından paylaşılan anahtar uzayı mantıksal ön eki.
- `data_dir`: Yerel nesne segmentleri ve dizin meta verilerinin diske yazılacağı yol.
- `admin_listen`: Sağlık denetimi, izleme metrikleri ve yönetim arayüzü dinleme adresi.
- `peer_listen`: Düğümler arası QUIC iç kanal dinleme adresi.
- `consensus`: Küme kimliği `cluster_id`, konsensüs üyeleri `consensus_peer_li`, tohum adresler `seed_li`, tanık listesi `witness_li` ve başlangıç parça sayısı `shard_count`.
- `tls`: İstemci ve düğümler arası iletim güvenliği yapılandırması; `mode` (`disabled`, `allow`, `require`), `cert`, `key` ile düğümler arası çift yönlü kimlik doğrulama için `peer_ca_cert`, `peer_cert` ve `peer_key` içerir.
- İsteğe bağlı rol dosyaları: Aynı dizin içinde `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` ve `mail.nt` dosyaları ihtiyaca göre eklenebilir veya kaldırılabilir.

## Kaynak kodundan derleme

İkili dosya boyutunu rollere göre küçültmek veya çekirdek geliştirmesine katkıda bulunmak isterseniz, ana depo kök dizininde başlatma ve derleme yapabilirsiniz:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Rollere göre bağımsız derleme örnekleri:

```sh
# Yalnızca depolama altyapısını (nesneler, anahtar-değer, konsensüs ve sıkıştırma) derle
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Yalnızca PostgreSQL ve S3 ağ geçidini derle
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Tek depo çalışma alanı doğrulaması, modül bazlı test çalıştırma ve çevrimdışı derleme talimatları için [Tek Depo Derleme ve Test](https://atomgit.com/anydb/anydb/blob/main/BUILD.md) bölümüne bakın.

## İlgili depolar ve ek okumalar

- [Docker Hub resmi imajı](https://hub.docker.com/r/anydb/anydb): Linux AMD64 ve ARM64 için çift mimarili önceden derlenmiş imajlar.
- [Konteyner orkestrasyonu ve tek tıkla geliştirme ortamı](https://github.com/anydb-run/docker): Tek makine ve çift depolu geliştirme orkestrasyonu, yerel PostgreSQL karşılaştırma ortamı ve web konsolu.
- [Uyumluluk test paketi](https://atomgit.com/anydb/compat): Gerçek sürücüler ve açık kaynak uygulamalar için uçtan uca uyumluluk doğrulaması.
- [Performans değerlendirme çalışma alanı](https://atomgit.com/anydb/bench): YCSB, TPC-H ve nesne depolama karma yükleri için temel testler.
