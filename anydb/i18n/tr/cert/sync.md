# Sıcak Yükleme ve Çoklu Nokta İtmesi

Sertifikanın verilmesi veya yenilenmesi tamamlandıktan sonra AnyDB, sertifikayı otomatik olarak dahili hizmetlere ve dış kenar düğümlerine dağıtır; böylece özel anahtarın elle kopyalanması veya çevrimiçi sürecin yeniden başlatılması gereksinimi ortadan kalkar.

## E-posta Servisiyle Sıfır Yeniden Başlatma Entegrasyonu

AnyDB e-posta servisi (`465` implisit TLS ve `587` eksplisit STARTTLS modları), şifreli saklanan sertifika ve özel anahtarı doğrudan `anydb.tls_cert_store` sistem tablosundan okur:

- Sertifika otomasyon akışı, verilme veya yenileme tamamlandıktan sonra en güncel sertifikayı `anydb.tls_cert_store` tablosuna yazar.
- E-posta servisi, sertifika sürümünün güncellendiğini algıladığında otomatik olarak sıcak yüklemeyi devreye alır; çevrimiçi bağlantılar kesilmez ve süreç yeniden başlatılmaz.
- Sertifikayı elle ya da dış bir boru hattı üzerinden yazmak isterseniz, yönetim uç noktası arayüzü `POST /api/v1/tls-cert/upsert` çağrılabilir (gelecek sürümlerde şifreli SQL fonksiyonu da eşzamanlı olarak sunulacaktır; ayrıntılar için bkz. [Kontrol Düzeyi Görev Bölüşümü ve Jeton](../deploy/control.md)).

## Bulut CDN Bağlaması ve TCP İtmesi

- CDN bağlaması: Sertifika eklendiğinde veya güncellendiğinde, tetikleyici tüm etkin CDN bağlamaları için yeni nesil görevler oluşturur; Alibaba Cloud CDN/ESA, Cloudflare SaaS ve Tencent EdgeOne üzerinden sertifikaların otomatik eşitlemesi ve süresi dolmuş bulut sertifikalarının günlük olarak temizlenmesi sağlanır.
- TCP itmesi: Sertifikaların yapılandırılmış dış hedef uç noktalara itilmesini destekler; hedef etkinleştirildiğinde veya sertifika güncellendiğinde, tetikleyici `anydb.invoke('/cert/push')` çağrısıyla itme akışı otomatik olarak devreye alınır.

## Uyarılar ve Arıza Giderme

- Verilme, itme veya günlük temizlik görevleri yeniden deneme limitini tükettiğinde, olay `ops.err_log` tablosuna kaydedilir ve tetikleyici `anydb.invoke('/cert/alert')` çağrısıyla uyarı fonksiyonu devreye alınarak bildirim gönderilir.
- Fonksiyon geçici olarak kullanılamıyorsa, kayıtlı zamanlanmış tarama görevi `cert-scan`, fonksiyon tekrar kullanılır hale geldikten sonra bekleyen görevleri otomatik olarak devralır.
- Tetikleyici iletimine özgü başarısızlıklar veya döngü koruması (circuit-breaker) kayıtları, [Tetikleyici Fonksiyon Çağrıları](../fn/trigger.md) üzerinden `anydb.trigger_error` tablosundan sorgulanabilir.

## Sonraki Adımlar

- [Kurulum ve Dağıtım](./provision.md): Sertifika durum tablosu, tetikleyici ve zamanlanmış görevlerin dağıtım adımlarına göz atın.
- [E-posta Kurulumu ve Alan Adı Doğrulama](../mail/provision.md): Otomatik olarak hazır hale getirilen alan adı sertifikasını kullanarak şifreli e-posta gönderme ve alma işlevini etkinleştirin.
