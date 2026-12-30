# Etkinleştirme ve Dağıtım

AnyDB sertifik otomasyonu modülü, 「veritabanı durum tablosu + SQL tetikleyici + zamanlanmış tarama + işlev çalışma zamanı」altyapısına dayanarak uçtan uca otomatik imzalama ve yenileme işlemlerini gerçekleştirir; sertifikaları e-posta hizmeti ile veritabanının sıfır yeniden başlatma sıcak yüklemesi için `anydb.tls_cert_store` deposuna yazar.

Modül kaynak kodu `proto/cert/` konumundadır; akış durumu tamamen veritabanı tablolarında kalıcılaştırılır, görev durumu için belleğe bağımlı değildir; işlem yeniden başlatıldığında otomatik olarak geri yüklenir.

## Bileşenler ve Bağımlılıklar

- `pg_cron`: `cron.nt` etkinleştirildikten sonra zamanlanmış görevlerle tam taramanın (`worker:///cert/scan`) periyodik olarak uyarılması sağlanır.
- İşlev çalışma zamanı: `worker.nt` etkinleştirilir, sertifika otomasyonu işlevleri dağıtılır ve veritabanına bağlanır.
- Etkin alan adı DNS arayüzü: Aliyun, Huawei Cloud ve Tencent Cloud bulut DNS API'leri üzerinden ACME `DNS-01` doğrulama `TXT` kayıtlarının otomatik okuma/yazma ve temizlenmesi desteklenir.

## Dağıtım Adımları

1. Hedef veritabanında `proto/cert/sql/` altındaki başlatma betiklerini (tablo oluşturma, durum işlevleri, tetikleyiciler ve zamanlanmış tarama görevleri) içe aktarın.
   - Tetikleyiciler fonksiyonları `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` ve `anydb.invoke('/cert/alert')` ile uyandırır; ayrıntılar için bk. [Tetikleyicilerin Fonksiyon Çağrımı](../fn/trigger.md).
   - Zamanlanmış görev betiği `50_cron.sql`, her dakika bir tarama görevi kaydeder:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Sertifika otomasyon fonksiyonunu (`proto/cert/package/worker/`) dağıtın; `anydb.invoke`'ın kullandığı yolların aynı fonksiyon giriş noktasına eşlendiğinden emin olun ve [Açma ve Dağıtım](../fn/provision.md) bölümüne uygun olarak fonksiyon anahtarlarını yapılandırın (bulut DNS kimlik bilgileri ve ACME hesap anahtarı zarf şifrelemesiyle saklanır, kod paketine yazılmaz).
3. `cert.*` durum tablolarında, otomatik sertifika yönetimi gerektiren alan adlarını ve bunlara karşılık gelen DNS hesaplarını kaydedin.

`proto/cert/deploy.js`, yukarıda belirtilen SQL içe aktarma ve fonksiyon dağıtım işlemlerini kapsar; otomatik dağıtım girişi olarak doğrudan referans alınabilir.

## Sertifikasyon ve Temizleme Durum Makinesi

- Sertifika düzenleme: sırasıyla yeni sipariş oluşturma, DNS zorlamasının yürürlüğe girmesini bekleme, ACME siparişini sorgulama, CSR iletimi ve sertifikanın kaydedilmesi adımlarından geçer; başarısızlık durumunda üstel geri çekilmeye geçilir, yeniden denemeler tükendikten sonra `ops.err_log`'a yazılır ve uyarı fonksiyonu tetiklenir.
- DNS zorlama temizliği: doğrulama kaydı süresi dolduğunda otomatik olarak temizleme kuyruğuna alınır; DNS kayıtları değiştirilmeden önce sahiplik kaydı doğrulanır, bu sistemin yönetmediği `TXT` kayıtlarının yanlışlıkla silinmesi önlenir.

## Sonraki Adımlar

- [Sıcak Yükleme ve Çok Noktalı İtileme](./sync.md): Sertifikaların e-posta hizmetine nasıl sıcak yüklendiğini, bulut CDN'ye veya TCP hedeflerine nasıl itildiğini öğrenin.
- [E-posta Açma ve Alan Adı Doğrulama](../mail/provision.md): E-posta hizmetinde otomatik olarak düzenlenmiş TLS sertifikalarını yeniden kullanın.
