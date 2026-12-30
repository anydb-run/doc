# İlişkisel Veritabanı Katmanı

Nesne depolama katmanının üzerine, PostgreSQL ile yerel uyumlu dağıtık ilişkisel veritabanı; hem tek makine hafifliğini hem de yatay ölçekleme yeteneğini bir arada sunar.

## PostgreSQL Uyumluğu

- Yerel protokol ve ekosistem uyumu:

  Doğrudan PostgreSQL hat protokolü ile uyumludur; `psql` ve her dildeki mevcut sürücülerle sorunsuz bağlantı kurulabilir, iş kodu yeniden yazılmaya gerek kalmaz.

  Tam işlem desteği, sorgu optimizasyonu, çevrimiçi şema değişikliği ve mantıksal replikasyon desteklenir; bağımsız birincil olarak çalıştırılabileceği gibi, mevcut PostgreSQL mantıksal replikasyon akışına abone olarak yedekleme, salt okunur dağıtım veya sorunsuz geçiş için de kullanılabilir.

- Kutudan çıkınca çalışan yerleşik eklentiler:

  Aşağıdaki yaygın PostgreSQL eklentilerini Rust ile yeniden yazdık; motorun içine doğrudan yerleştirildi, harici dinamik kütüphane kurulumu gerekmez, `CREATE EXTENSION` çalıştırılarak etkinleştirilir:

  - [pgvector](https://github.com/pgvector/pgvector): Vektör depolama ve benzerlik arama; ajan hafızası ve anlamsal arama için kullanılır.
  - [pg_cron](https://github.com/citusdata/pg_cron): Veritabanı içi zamanlanmış görevler; standart Cron sözdizimiyle SQL'i periyodik olarak çalıştırır.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Trigram tabanlı metin bulanık eşleştirme ve benzerlik arama.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Hash, şifreleme ve parola özeti gibi yaygın şifrele/şifre çözme işlevleri.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Çeşitli standart biçimlerde küresel benzersiz kimlik (UUID) üretir.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Büyük/küçük harfe duyarsız dize türü; e-posta ve kullanıcı adlarında yaygın olarak kullanılır.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Çok dilli karakterlerden sesli işaretlerini kaldırarak birleşik aramayı kolaylaştırır.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Dize düzenleme mesafesi ve telaffuz benzerliğini hesaplar.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Tek bir sütun içinde hafif anahtar-değer çifti kümeleri saklar.

  Ayrıca motor Çince ve çok dilli tam metin aramayı yerel olarak destekler; yerel C eklenti uyumluluk katmanı sunarak dış PostgreSQL eklentilerinin gerektiğinde yüklenmesine olanak tanır.

## Nesne Depolamaya Kurulmuş Anahtar-Değer Motoru

- Nesne depolamaya yönelik dağıtık motor ([SlateDB](https://github.com/slatedb/slatedb) referanslı):

  Geleneksel veritabanları tabloları ve dizinleri doğrudan bir dizi yerel dosya olarak yazar; tek makine kapasitesi ve dosya tutamacı sayısı sınırlarına takılı kalırlar.

  AnyDB, [SlateDB](https://github.com/slatedb/slatedb) yaklaşımından ilham alarak dağıtık LSM motorunu doğrudan nesne depolama katmanının üzerine kurar: Yazımlar önce önceden yazma günlüğüne düşer; veri diske yazıldıktan sonra değişmez sıralı veri dosyaları ve sürüm listeleri oluşur, tümü nesne depolama katmanına birikir.

  Geleneksel üç kopyalı dağıtık veritabanlarına (verinin üç kopyasında tutulması, kopyaların her birinin bağımsız olarak birleştirilmesi) kıyasla, doğrudan nesne depolama katmanına yazmak; hat düzeltme kodu ve şeffaf sıkıştırmanın avantajlarını doğal olarak devralır, disk kullanımını yüzde elli'den fazla azaltır ve çoklu kopya birleştirmesinden kaynaklanan ek yazım ile hesaplama yükünü ortadan kaldırır.

  Arka plan veri dosyası birleştirme ve çöp toplama yalnızca bir kez uygulanır; ayrıca bağımsız `anydb-compactd` sürecine bölünerek ucuz makinelerde asenkron olarak tamamlanabilir, böylece çevrimiçi sorguların CPU ve disk bant genişliğine baskı yapmaz.

- Nesne depolama ile veritabanı motorunun birleşmesi, uzak çağrı maliyetini ortadan kaldırır:

  Piyasada yaygın olan "veritabanı + bulut nesne depolama" çözümlerinde her günlük yazma veya soğuk veri geri okuması HTTPS üzerinden dış S3 hizmetine istek atar; etki alanı çözümleme, şifreli el sıkışma, imza kimlik doğrulama ve geçit yönlendirme aşamalarından geçer. Tek bir istek genellikle 10-50 ms sürer, kuyruk gecikmeleri 50-150 ms'i aşabilir; yüksek yoğunluklu yazımlar ayrıca ciddi API çağrı faturaları oluşturur.

  AnyDB, nesne depolamayı ve veritabanı motorunu tek bir sistemde birleştirerek dış S3 geçit zincirini tamamen atlar:

  Tek makine veya depolama-hesaplama karışık düğümlerde veritabanı motoru, aynı süreç içinde nesne depolama katmanını doğrudan çağırır; sıfır ağ serializasyon maliyetiyle yerel NVMe üzerinden okuma/yazma yapılır, tek yönlü gecikme 0,1-0,5 ms seviyesindedir.

  Çoklu düğüm kümelerinde makine arası okuma/yazma olsa bile düğümler arası iletişim, hafif QUIC ikili uzun bağlantılar üzerinden doğrudan kurulur (dahili ağda varsayılan olarak şifresiz doğrudan aktarım + CRC32C doğrulama; halka ağda ihtiyaca göre karşılıklı TLS şifreleme/kanıtlayma). Yerel ağ içi gecikme genellikle 0,5-2 ms civarındadır.

  Genel hesaplamaya göre dış bulut nesne depolama mimarisine kıyasla AnyDB, işlem günlüğü eşzamanlı yazma ve soğuk sorgu geri okuma olmak üzere bu iki kritik yolda gecikmeyi genellikle 10-50 kat azaltır (onlarca ms'den alt-milisaniyeye veya 1-2 ms'ye) ve aynı zamanda dış nesne depolamanın istek başına ücretini tamamen ortadan kaldırır.

  8 çekirdekli YCSB benchmark ölçümünde uçtan uca SQL nokta sorgu medyan gecikmesi yaklaşık 0,13 ms, okuma-yazma karışık yükte medyan gecikme yaklaşık 0,86 ms; genel yanıt süreleri yerel veritabanı seviyesine yakındır.

## İki Kademeli Hibrit Önbellek ve İsteğe Bağlı Soğuk Okuma

- Bellek + yerel disk iki kademeli hibrit önbellek ([foyer](https://github.com/foyer-rs/foyer) referanslı):

  Nesne depolamanın düşük maliyeti ve sınırsız kapasitesiyle yerel veritabanına özgü düşük gecikmeyi bir arada sunmak amacıyla motor, [foyer](https://github.com/foyer-rs/foyer)'den ilham alarak çekirdek başına kilit gerektirmeyen iki kademeli hibrit önbellek gerçekleştirmiştir.

  Birinci kademede bellek içi `S3-FIFO` önbellek, ikinci kademede yerel NVMe bölge disk önbellek kullanılır; sıklık filtresi sayesinde yalnızca tekrarlayan erişim gören sıcak veri blokları diske yazılır, böylece rastgele büyük tablo taramaları sıcak önbelleği boşaltmaz.

  Aynı veri bloğu için eşzamanlı geri okuma istekleri otomatik olarak birleştirilip tekilleştirilir; bu, sıcak kaynağın geçersizleşmesinden kaynaklanan önbellek kırılmasını önler.

- İnce taneli isteğe bağlı soğuk okuma:

  Soğuk sorgu önbellekten tutunamazsa tüm veri dosyasının indirilmesi gerekmez.

  Nokta sorgu varsayılan 16 KB veri bloğu (4 KB-64 KB arası ayarlanabilir) ile hassas aralık çekimi yapar; soğuk dosyanın sonu ilk okunduğunda indeks ve filtreler 64 KB'lık tek bir çekimle birleştirilerek geri getirilir.

  Aralık taraması komşu blokları otomatik olarak en fazla 1 MB'lık kesintisiz okuma birleşmesine çevirerek soğuk başlangıç gecikmesiyle sıralı aktarım bant genişliği arasında denge kurar.

## Durumsuz Hesaplama ve Kalıcılık Garantisi

- Hesaplama katmanı stateless'tır; dilediğiniz an ölçeklendirilebilir, kesinti durumunda ek yük taşımaz:

  Bağlantı ve sorgu yürütmeden sorumlu SQL geçidi tamamen stateless'tır; yerelde hiçbir kalıcı veri tutulmaz, trafiğe göre istenilen an düğümler eklenip çıkarılabilir.

  Shard okuma/yazma işlemlerini taşıyan anahtar-değer hesaplama düğümleri de yetkili veriyi yerel diskte tutmak zorunda değildir: bellek yazma tamponu ve iki kademeli önbellek yalnızca anında atılabilen hızlandırma katmanlarıdır; düğümler shard'ı yalnızca kira (lease) tabanlı münhasır sahiplik üzerinden servis eder.

  Herhangi bir hesaplama düğümünde beklenmedik güç kesintisi, süreç sonlandırma veya doğrudan çevrimdışı kalma durumunda manuel kurtarma ya da yerel disk kopyalama gerekmez.

  Eski düğümün kirası (lease) süresi dolduğunda (varsayılan 15 sn, ihtiyaca göre yapılandırılabilir) ya da aktif durdurma devri sonrasında, kümedeki diğer düğümler shard'ı otomatik olarak devralır: önce nesne depolama katmanında epoch numarası atomik olarak artırılarak bir fence (barikat) kurulur; eski düğümden kalma gecikmeli yazmalar doğrudan reddedilerek split-brain önlenir. Ardından nesne depolamadan en güncel manifest okunur ve diske yazılmamış loglar yeniden oynatılarak hizmet hızla geri yüklenir.

- Kalıcılık garantisi (commit edilmiş işlemlerde sıfır kayıp):

  İlişkisel veritabanındaki tüm işlem commitleri—tek shard ya da çoklu shard olsun—zorunlu olarak senkron grup commit yolu üzerinden yürütülür: birden fazla eşzamanlı işlemin pre-write logları (AHL) toplu hâle getirilir; kalıcı yazım nesne depolama katmanına tamamlanıp onay alınmadan istemciye commit başarılı dönmez.

  Çok düğümlü kümede loglar alt düzeyde çok makine yedeklemesiyle disk'e atılır; istemci `COMMIT` başarısını aldığında, hesaplama düğümü bir sonraki milisaniyede güç kesintisi yaşasa bile commit edilmiş veri asla kaybolmaz (sıfır veri kaybı). Commit edilmemiş işlemler ise arıza kurtarması sonrasında otomatik olarak rollback edilir.

  Alt düzey anahtar-değer motoru, isteğe bağlı asenkron toplu disk yazma modunu da destekler; bu mod, çok kısa bir pencerede veri kaybına tolerans gösterip maksimum throughput hedefleyen önbellek türü senaryolar için kullanılabilir. Standart SQL işlemleri ise varsayılan olarak katı bir şekilde senkron disk yazma garantisi verir.

## Dağıtık işlem (transaction) uygulaması

- Merkezi zaman kaynağı ve çok sürümlü snapshot kullanılmadan:

  AnyDB, bağımsız bir merkezi zaman sunucusuna bağlı değildir; böylece merkezî tek noktadan arıza (SPOF) darboğazı ve düğümler arası zaman damgası alma için ek gidiş-dönüş maliyeti ortadan kalkar.

  Her düğüm, küresel olarak monoton artan sürüm zaman damgaları üretmek için Hibrit Mantıksal Saat (HLC) kullanır. Tüm veriler anahtar + zaman damgası üzerinden çok sürümlü olarak saklanır; okuma istekleri ilgili snapshot sürümünü doğrudan okur, okuma ile yazma birbirini engellemez.

- Yerel yazma tamponu ve hafif savepoint (kontrol noktası):

  İşlem yürütme sırasındaki değişiklikler önce yerel overlay (üst katman)da önbelleğe alınır; commit öncesi alt düzey depolama kirletilmez.

  İç içe `SAVEPOINT` ve yerel rollback, yalnızca o alt işlem tarafından değiştirilen anahtarları geri alır; maliyet alt işlemin değişiklik hacmiyle doğru orantılıdır. Karmaşık iş mantığı ve istisna yönetimi için uygundur.

- Tek shard, sıfır koordinasyon hızlı yolu:

  Tek veritabanı ya da tek shard işlemlerinin büyük çoğunluğu, karmaşık iki aşamalı commit prosedürünü başlatmak zorunda değildir.

  Commit sırasında tüm değişiklikler aynı shard'a düşüyorsa, motor shard içinde yazma çakışmalarını ve ön koşulları seri olarak doğrular; tek bir senkron grup commit log yazımıyla atomik olarak geçerlilik kazanır. Ek işlem durum kaydı ya da düğümler arası koordinasyon maliyeti yoktur.

- Shard'lar arası, isteğe bağlı iki aşamalı commit:

  Bir işlem birden fazla shard'ı aynı anda değiştirdiğinde, birincil anahtarı (primary key) tek atomik commit noktası olarak kullanan iki aşamalı commit prosedürüne otomatik olarak yükseltilir:

  Birinci aşama (hazırlık): Tüm katılımcı shard'lara kalıcı niyet kilitleri (primary key konumu ve son kullanma zamanı ile) ve bekleyen kayıtlar eşzamanlı olarak yazılır ve senkron disk'e atılır. Herhangi bir shard'da çakışma tespit edilirse işlem anında sonlandırılır ve niyet kilitleri temizlenir.

  İkinci aşama (primary key atomik commit): Birincil anahtarın bulunduğu shard'a commit edilmiş durumu ve commit zaman damgası yazılır, senkron disk'e atılır. Bu adım başarılı olduğunda, tüm dağıtık işlem atomik olarak geçerli sayılır. Koordinatör düğümü bu sırada çökse bile, arta kalan niyet kilitlerini okuyan sonraki istekler primary key durumunu otomatik olarak sorgulayarak commit'i ilerletir ya da süresi dolmuş kilitleri temizler.

  Üçüncü aşama (yan shard'larda geçersiz kılma): Diğer katılımcı shard'lardaki niyet kilitleri eşzamanlı olarak resmi veri sürümlerine dönüştürülür ve kilit kayıtları temizlenir.

- Tam izolasyon seviyeleri ve pesimistik satır kilitleri:

  PostgreSQL standartlarında yerleşik destek: `READ COMMITTED` (varsayılan; her ifade en güncel commit edilmiş snapshot'ı okur), `REPEATABLE READ` (işlem düzeyinde snapshot izolasyonu) ve dağıtık `SERIALIZABLE` (commit sırasında okuma seti ve predicate epoch doğrulanarak write skew önlenir).

  `SELECT ... FOR UPDATE` ve `FOR SHARE` pesimistik satır kilitleri de desteklenir; yüksek rekabet içeren sıcak satır güncellemeleri doğrudan kilit kuyruğuna alınır, böylece optimistik yeniden deneme döngüsündeki boş çalışma (spin) önlenir.

## Sınırsız veritabanı ve sınırsız tablo

Yerleşik PostgreSQL'de her yeni veritabanı ya da tablo oluşturulduğunda, dosya sisteminde yeni dizinler, çok sayıda fiziksel dosya ve sistem kataloğu kopyaları üretilir; bu, birkaç MB disk alanı ve belirgin miktarda sabit bellek ile dosya tutamaçları tüketir. On binlerce birim oluşturulduğunda düğüm çöker.

AnyDB'de her organizasyon, veritabanı ve tablo, birleşik sıralı anahtar uzayındaki hafif numaralı bir önektir. Tüm satır verileri, endeksler ve sistem kataloğu, birleşik anahtar-değer kodlamasıyla saklanır.

Veritabanı ve tablo oluşturulurken fiziksel dosya üretilmez, bağımsız süreç ya da sabit bellek havuzu ayrılmaz: Yeni bir boş organizasyon veya boş veritabanı oluşturulduğunda diske yalnızca ~1 KB meta veri eklenir; yeni bir boş tablo oluşturulduğunda yalnızca birkaç yüz bayt tablo şeması meta verisi eklenir.

Çalışma zamanı meta verileri ve veri blokları ihtiyaç duyulduğunda yüklenir, boşta kaldığında otomatik olarak elenir. Kümede milyonlarca agent tarafından oluşturulduktan sonra uzun süre uykuda bekleyen veritabanı ve tablo olsa bile, istek yokken bellek overhead'i neredeyse sıfırdır; istek geldiğinde anında yanıt verilir; iş yükü ani olarak arttığında, aynı alt düzey shard mekanizması otomatik olarak yatay ölçekleme yapar.

## Uzun vadeli yol haritası

Daha sonra aynı altyapı üzerinde Valkey, MariaDB ve Oracle protokol desteği eklenecektir.

Bu, birden fazla veritabanını aynı süreç içine basitçe sıkıştırmak değildir; alt düzeydeki decoupling (ayrıştırma) tasarımından kaynaklanır:

- Protokol ile depolama-yürütme ayrımı:

  Nesne depolama, dağıtık işlem anahtar-değer, endeksler, tam metin arama ve genel SQL sorgu planlayıcı ile yürütücüsü, tümü belirli bir veritabanı wire protokolünden bağımsızdır.

  Yeni bir veritabanı protokolü entegrasyonu için yalnızca ilgili ağ protokolü ve söz dizimi diyalekt uyarlaması yeterlidir; doğrulanmış depolama ve yürütme çekirdeği doğrudan yeniden kullanılır.

- Birleşik çok kiracılı (multi-tenant) yapı ve anahtar uzayı izolasyonu:

  Ağ dinleme, organizasyon izolasyonu, yetki doğrulama ve gerçek zamanlı kullanım ölçümü, tasarımın en başından itibaren motor türüne göre soyutlanmıştır. Farklı protokoller, bağımsız anahtar uzayı önekleri altında veri saklar ve birbirini etkilemez.

  Gelecekte birden fazla veritabanı protokolü etkinleştirildiğinde bile, yalnızca aynı depolama kümesi ve operasyon sistemi sürdürülmesi yeterlidir; her veritabanı için ayrı dağıtım ve yedekleme gerekmez.

## Sıradaki adımlar

- [Fonksiyon çalışma zamanı ve eklenti hizmetleri](./runtime.md): Aynı süreç içindeki sunucusuz (serverless) fonksiyonlar, zamanlanmış görevler ve web sitesi arka uç altyapısı hakkında bilgi edinin.
- [PostgreSQL etkinleştirme ve yetkiler](../pg/provision.md): Organizasyon, veritabanı ve rol oluşturma; yerleşik eklentilerin etkinleştirilmesi.
- [Bağlantı ve günlük kullanım](../pg/usage.md): `psql`, dil sürücüleri, vektör araması, zamanlanmış görevler ve fatura sorguları.
- [Üretim kümesi](../deploy/cluster.md): Üç düğümlü yüksek kullanılabilirlik ya da depolama-hesaplama ayrımı (disaggregated) kümesi dağıtımı.
