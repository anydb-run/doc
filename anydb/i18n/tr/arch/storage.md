# Nesne Depolama Katmanı

Nesne depolama katmanı, sistemin kalıcı temelidir. Eşit düğüm tasarımı benimser, dış servis bağımlılığı olmadan uzlaşı kurar, veri saklama işlemlerini erasure kodu ve katmanlı şeffaf sıkıştırma üzerine inşa eder ve kesintisiz çevrimiçi sıcak genişletmeyi destekler.

## S3 Protokolüyle Uyumlu

- Standart arayüzler kutudan çıkar çıkmaz kullanıma hazır:

  Dışa açık S3 protokolüyle yerel uyumluluk; imza tabanlı kimlik doğrulama, parçalı yükleme, sürüm kontrolü, sunucu tarafı şifreleme, erişim politikası, çapraz alan yapılandırması ve yaşam döngüsü otomatik zaman aşımı temizleme desteklenir.

  Mevcut çeşitli dillerdeki S3 istemcileri ve araçlar hiçbir değişiklik gerektirmeden doğrudan entegre edilebilir.

- Büyük ve küçük nesnelerde bütüncül optimizasyon:

  Küçük nesneler yazılmadan önce otomatik olarak paketlenip birleştirilir, böylece külfetli dosya indeksi şişmesi önlenir; büyük nesneler için akan okuma/yazma kullanılır, tüm dosya bellekte önbelleğe alınmaz.

  Havuz ve nesne üstveri bilgileri dağıtık anahtar-değer katmanından yararlanılır, asıl veri blokları doğrudan nesne depolama katmanına yazılır.

## Erasure Kodu Depolama

- Küme ölçeğine göre esnek yapılandırma:

  Erasure kodu, bir veri birimini `K` veri bloğuna böler, ardından `M` parite bloğu hesaplar; toplam `K+M` parça farklı düğümlere veya disklere dağıtılır.

  Hasar gören veri bloğu olsun ya da parite bloğu, aynı anda en fazla `M` parça bozulduğunda, kalan herhangi `K` parçadan orijinal veri eksiksiz olarak geri hesaplanabilir.

  Örneğin `2+1` toplam 3 parça; herhangi 1 parça bozulsa kalan 2 parçadan kurtarma yapılabilir. `4+2` toplam 6 parça; herhangi 2 parça eşzamanlı bozulsa bile tam kurtarma sağlanabilir.

  Tek düğüm varsayılanı doğrudan yazma (`1+0`), sıfır ek yedeklilik.

  Kümedeki düğüm sayısı arttıkça, parite blokları daha fazla veri bloğuna dağıtılır ve birim başına geçerli depolama maliyeti düşer.

  3 düğümlü küçük küme `2+1` olarak yapılandırılabilir; yalnızca 1,5 kat alan gerektirir, üç kat yedekliğe göre %50 disk tasarrufu sağlar. 6 disk ve üzeri için `4+2` yapılandırılabilir; aynı 1,5 kat alanda iki diskin eşzamanlı arızasına dayanır. 10 disk ve üzeri büyük kümeler için `8+2` veya `16+4` yapılandırılabilir; yalnızca 1,25 kat alan gerektirir, üç kat yedekliğe göre %58'den fazla disk tasarrufu sağlar.

- Yavaş disk atlaması ve eşzamanlı okuma:

  Sistem her diskin sağlığını gerçek zamanlı izler; yavaş veya arızalı diski otomatik olarak atlar.

  Okuma sırasında birden fazla diskten eşzamanlı veri çekilir; `K` parça toplanır toplanmaz tam veri birleştirilir, tek yavaş disk genel yanıt süresini yavaşlatmaz.

- Arka plan kendiliğinden iyileştirme ve otomatik yol verme:

  Arka planda düzenli denetim gerçekleştirilir, bozuk veya eksik veri parçaları onarılır.

  Çevrimiçi okuma/yazma yoğunluğu algılandığında, iyileştirme işi otomatik olarak yavaşlatılarak iş birimi bant genişliği koruma altına alınır.

## Katmanlı Şeffaf Sıkıştırma

- Soğuk/sıcak kadrolu sıkıştırma:

  Alt katmanda saf Rust ile yazılmış `mzstd` (Zstandard) ve LZ4 birleştirilmiştir.

  Sıcak veriler gecikmeyi düşük tutmak için yüksek hızlı sıkıştırma ile işlenir; ılık-soğuk veriler yüksek sıkıştırma oranlı `mzstd` ile sıkıştırılır ve ortak sözlük desteği sunar. Veritabanı kayıtları, JSON, günlük ve metin gibi yaygın veri türlerinde ek olarak %50–%75 alan tasarrufu elde edilebilir.

- Otomatik sıkıştırılamayan veri atlama:

  JPEG, PNG, WebP, MP4, GZIP gibi halihazırda sıkıştırılmış biçimler ile şifreli yüksek entropili veriler otomatik olarak tanınır; sıkıştırılamayan veriler doğrudan olduğu gibi diske yazılır, CPU israf edilmez; sıkıştırma getirisi çok azsa da otomatik olarak orijinal içerik saklanır.

- Kademeli maliyet düşürme:

  Erasure kodu ile şeffaf sıkıştırma birleştiğinde, geleneksel sıkıştırılmamış üç kat yedekleme yöntemine kıyasla, yaygın metin ve yapılandırılmış verilerin disk kullanımı genellikle orijinalin dörtte birine veya sekizde birine indirilebilir.

## Çevrimiçi Sıcak Genişletme ve Zarif Çevrimdışı Geçiş

- Yeni havuz çevrimiçi yükseltme (örn. `2+1`'den `8+2`'ye):

  Mevcut depolama havuzunun `K+M` diske yazımı kilitlenmiştir; genişletme işlemi için eski diskleri sıfırlayıp veri yeniden hesaplama gerektirmez.

  Küme küçük ölçekten büyütüldüğünde, yalnızca yeni makineyi daha az alan kullanan geniş orana (örn. `8+2`) göre yeni bir havuz olarak tanımlamak yeterlidir. Sistem tüm yeni düğümlerin çevrimiçi olduğunu, disk sayısının eşleştiğini ve adres çakışması olmadığını ön denetimden geçirdikten sonra atomik olarak çevrimiğe alır, tüm süreç kesinti olmadan işler.

  Her düğüm arka planda küme topolojisi değişimini sürekli izler; düğüm eklenmesi, kaldırılması veya adres değişikliği durumunda bağlantılar otomatik olarak sıcak yenilenir, servis yeniden başlatma gerekmez.

- Ağırlığa göre yeni veri yönlendirme:

  Her havuz için bağımsız yazma ağırlığı ayarlanabilir. Yeni havuz çevrimiye alındıktan sonra ağırlığı artırmak yeterlidir; yeni veriler otomatik olarak daha az alan kullanan yeni havuza akar, eski veriler mevcut havuzunda okunmaya devam eder.

- Hız sınırlı boşaltma ve eski havuzun güvenli emekliliği:

  Eski `2+1` havuzunun emekli edilmesi veya eski makinelerin devre dışı bırakılması gerektiğinde, eski havuzun ağırlığını 0'a ayarlayarak boşaltma durumuna geçirin.

  Arka plan, eski verileri yeni havuza hız sınırlı olarak taşır; kesintisiz yeniden başlatma ve içerik doğrulama desteklenir. İndeks değiştirilip eski veriler silinir; eşzamanlı yazma algılandığında otomatik olarak geri çekilir, taşıma tamamlandığında eski havuz güvenle emekli edilebilir veya eski makine geri alınabilir.

## Uzlaşı Protokolü ve Tutarlı Yönlendirme

- QuePaxa Tanık Uzlaşısı:

  Özelleştirilmiş [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) ile küme üyeliği, parça sahipliği ve ana/yedek geçişi yönetilir; bağımsız bir üstveri kümesi gerektirmez.

  Normal koşullarda tek ağ turu atışıyla onaylanabilir; ağ dalgalanması veya düğüm arızası durumunda otomatik olarak yakınsama sağlanır, beyin bölünmesi önlenir.

- MementoHash Tutarlı Yönlendirme:

  Özelleştirilmiş [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) ile parçalar tüm düğümlere eşit olarak eşlenir; ağır sanal düğüm halkası sürdürmek gerekmez.

  Düğüm eklenmesi veya kaldırılmasında yalnızca etkilenen sınırlı veri kümeleri taşınır, genişletme nedeniyle küme çapında veri göçü yaşanmaz.

## Yerel Dizin ve Linux Ham Disk Doğrudan Yazma

Geliştirme ve hafif kurulum senaryolarında yerel dizine doğrudan okuma/yazma yapılır, kutudan çıkar çıkmaz kullanıma hazırdır.

Linux üretim kümesi ham disklere doğrudan hükmedebilir, dosya sistemini atlayarak ek maliyetten kaçınır.

## Bir Sonraki Adım

- [İlişkisel veritabanı katmanı](./db.md): Nesne depolama üzerine inşa edilmiş dağıtık anahtar-değer motoru, iki katmanlı önbellek ve PostgreSQL uyumlu uygulama hakkında bilgi edinin.
- [Nesne depolama kurulumu ve dağıtımı](../storage/provision.md): Depolama havuzlarını ve erişim anahtarlarını yapılandırın.
- [Okuma/yazma ve istemci entegrasyonu](../storage/usage.md): AWS CLI ve SDK ile nesne okuma/yazma yapın.
- [Çevrimiçi genişletme ve işletme](../storage/ops.md): Ön denetim, yeni havuz montajı, ağırlık tabanlı yönlendirme ve eski havuzun boşaltılması.
- [Yapılandırma dosyası referansı](../deploy/config.md): `obj.nt` ve `s3.nt` için tam yapılandırma öğeleri açıklamasını görüntüleyin.
