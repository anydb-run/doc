# Fonksiyon Çalışma Zamanı ve Genişletme Hizmetleri

Nesne depol

## Sunucusuz İşlev Çalışma Zamanı Katmanı

Cloudflare açık kaynak motoru [workerd](https://github.com/cloudflare/workerd), sunucusuz işlev çalışma zamanı olarak entegre edilmiştir; JavaScript ve WebAssembly kodlarının doğrudan çalıştırılmasını destekler, böylece ajanlar ve geliştiriciler iş mantığını doğrudan verinin yanında dağıtabilir.

- Aynı süreç içinde veri tabanına, nesne depolamaya ve e-postaya doğrudan erişim:

  İşlevler, AnyDB'nin aynı hizmet altyapısı içinde çalışır; yerleşik bağlamalar aracılığıyla organizasyonun veri tabanına (salt okunur veya okuma-yazma), nesne depolama kovasına ve e-posta gönderim yeteneğine doğrudan erişim sağlanır.

  İş kodu, dış bağlantı dizgileri ve üçüncü taraf API anahtarları derlemesini gerektirmez; dış ağ geçidi üzerinden ek gecikme de ortadan kalkar.

  Ayrıca şifreleme anahtar yönetimi, standart `fetch` istekleri ve çıkış yönündeki ağ politikası denetimi sunar.

- Atomik yayınlama ve işlem olay tetikleme:

  Kod paketleri, sürüm listesine göre atomik olarak yayımlanır ve geçiş yapılır; dağıtım sırasında ilişkili zamanlanmış görev yapılandırmaları otomatik olarak senkronize edilir.

  Veri tabanı işlem mektup kutusuna dayalı olay tetikleme mekanizması yerleşiktir: iş yazımı veri tabanına yapılırken tetikleyici olay aynı işlem içinde tescil edilir, böylece veri commit'i ile işlev tetikleme arasında katı tutarlılık sağlanır; teslim başarısızlığında üstel geri çekme ile otomatik yeniden deneme yapılır.

- Çok kiracılı izolasyon ve kaynak sınırları:

  V8 izole kum havuzu üzerinde çalışır; çekirdek başına eşzamanlı örnek sayısı denetlenir, tek örnek bellek sınırı (varsayılan 64 MB) ve tek çalıştırma zaman aşımı (varsayılan 30 saniye) uygulanır, böylece anormal betiklerin düğümü çökürmesi önlenir.

## Zamanlanmış Görev Katmanı

Dağıtık anahtar-değer altyapısı üzerine kurulan birleşik zamanlama katmanı; tek bir motor hem veri tabanı periyodik görevlerini hem de sunucusuz işlevlerin zamanlanmış uyandırmasını kapsar, ayrıca dış bir zamanlama sistemi dağıtmak gerekmez.

- `pg_cron` uyumluluğu ve servisler arası zamanlama:

  Veri tabanı içinde yerleşik `pg_cron` 1.6 uyumluluğu; periyodik ve tek seferlik zamanlanmış görevler standart SQL ile yönetilebilir, yürütme geçmişi sorgulanabilir.

  Aynı zamanlama motoru, takvime göre sunucusuz işlevleri veya olay akışlarını doğrudan tetikleyebilir; düzenli veri temizliği, zamanlanmış özet raporları ve ajanların zamanlanmış uyandırılması için uygundur.

- Dağıtık çift yürütme koruması ve arıza kendiliğinden iyileşmesi:

  Zamanlama durumu, dağıtık anahtar-değer bölümlerinde kalıcı hale getirilir; bölüm dönemi bariyeri ve görev kirası (varsayılan 30 saniye) ile yürütme sahiplenilir.

  Her sona eren görev, aynı anda yalnızca yasal ana düğüm tarafından bir kez sahiplenilir; yürütme düğümü yarıda çöker

- Olay tabanlı uyandırma ve eşzamanlılık kontrolü:

  Planlayıcı döngüsü, en erken vade tarihine göre hassas uyku-uyandırma yapar; yeni görev yazımı veya şart değişiminde anında yanıt vererek yüksek frekanslı boş sorgulamanın CPU tüketmesini önler. Aynı zamanda tek düğümdeki maksimum eşzamanlılığı sınırlayarak toplu tetiklemelerin altsistemleri çökertmesini engeller.

## E-posta, Sertifikalar ve DNS Çözümleme

"Tek cümleyle eksiksiz bir web sitesi yayınlama" senaryosunda, bileşenleri isteğe bağlı etkinleştirerek web sitesinin arka ucunda yaygın kullanılan ağ ve iletişim altyapısını tamamlar; tüm bileşenler aynı depolama ve çok kiracılı yetkilendirme sistemini paylaşır:

- E-posta Hizmeti: Gelen ve giden e-posta yeteneklerini isteğe bağlı etkinleştirir; sunucusuz işlevlerle e-posta işleme entegrasyonunu destekler.
- Sertifika Otomasyonu: Alan adı TLS sertifikalarını merkezi olarak doğrular, depolar ve dağıtır; çoklu alan adı HTTPS operasyonlarını kolaylaştırır.
- Yetkili DNS Çözümleme: Yerleşik UDP/TCP yetkili DNS çözümleme hizmeti, veritabanı ve nesne depolamasıyla birlikte tek noktadan site barındırma imkânı sağlar.

## Sonraki Adımlar

- [Mimari Genel Bakış](./overview.md): Katmanlı yapıyı, çok kiracılı yönetimi ve katmanlar arası bütünleşme mekanizmalarını gözden geçirir.
- [Geliştirme Ortamı](../deploy/dev.md): Docker ile tek düğüm deneyimini hızla başlatır.
- [Yapılandırma Dosyası Başvurusu](../deploy/config.md): `worker.nt`, `cron.nt`, `mail.nt` ve `dns.nt` yapılandırma açıklamalarını görüntüler.
- [İşlev Çalışma Zamanı Etkinleştirme ve Dağıtım](../fn/provision.md): İşlev yayımlama, zamanlayıcı ifade yapılandırma ve anahtar yönetimi.
- [DNS Çözümleme](../dns/provision.md): Yetkili bölgeler, kayıtlar ve dinamik bileşik kayıtlar.
- [Sertifika Otomasyonu](../cert/provision.md): Otomatik yayınlanma, yenileme ve sıfır yeniden başlatma ile sıcak yükleme.
- [E-posta Hizmeti](../mail/provision.md): E-posta hizmeti etkinleştirme, alan adı doğrulama ve yönlendirme hesabı yapılandırması.
