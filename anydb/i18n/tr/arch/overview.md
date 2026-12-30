# Mimari Genel Bakış

AnyDB, protokol entegrasyonunu, işlev çalışma zamanını, ilişkisel veritabanını ve eşit hata düzeltmeli nesne depolamayı tek bir süreç temelinde birleştirir ve ihtiyaç halinde bağımsız olarak ölçeklenebilir rol düğümlerine ayrılır.

```mermaid
flowchart TD
  subgraph app["İşlev Çalışma Zamanı ve Genişletilmiş Hizmetler"]
    direction LR
    WEB["DNS / Sertifikalar / E-posta<br>İhtiyaç halinde etkinleştirilir"]
    WK["İşlev Çalışma Zamanı<br>Gömülü workerd"]
    CRON["Zamanlanmış Görevler<br>pg_cron / tetikleyiciler"]
  end

  subgraph db["Veritabanı ve Arayüz Katmanı"]
    direction LR
    PG["PostgreSQL Protokolü<br>pgvector / Tam Metin Arama"]
    KV["Dağıtık Anahtar-Değer ve İşlemler<br>LSM / İki Kademeli Karma Önbellek"]
    S3["S3 Nesne Geçidi<br>9000"]
  end

  subgraph obj["Nesne Depolama Katmanı"]
    direction LR
    OBJ[("Eşit Hata Düzeltmeli Nesne Depolama<br>Katmanlı Sıkıştırma / Çevrimiçi Sıcak Ölçeklendirme")]
    CON["QuePaxa İttifakı<br>MementoHash Yönlendirme"]
  end

  subgraph base["Alta Katman Motoru"]
    direction LR
    HIO["hio Asenkron Çalışma Zamanı<br>io_uring / Çekirdek Bağlama / Bağlantı Uyku"]
    DISK["Depolama Ortamı<br>Yerel Dizin / Linux Ham NVMe"]
  end

  WEB --> WK
  CRON -. Uyandırma .-> WK
  WK ==>|SQL Okuma/Yazma| PG
  WK ==>|Nesne Okuma/Yazma| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Topoloji Üyesi .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Katmanlı Belge Navigasyonu

- [Nesne Depolama Katmanı](./storage.md): S3 protokolü uyumlu, eşit hata düzeltmeli depolama, katmanlı sıkıştırma, sıcak ölçeklendirme, ittifak yönlendirme ve ham disk doğrudan yazma.
- [İlişkisel Veritabanı Katmanı](./db.md): PostgreSQL uyumlu, nesne odaklı depolama anahtar-değer motoru, iki kademeli önbellek, durumdan bağımsız hesaplama ve dağıtık işlemler.
- [İşlev Çalışma Zamanı ve Genişletilmiş Hizmetler](./runtime.md): Gömülü `workerd` işlev çalışma zamanı, dağıtık zamanlanmış görevler, e-posta, sertifikalar ve alan adı çözümlemesi.

## Katmanlar Nasıl Birleştirilir

Katmanlaştırmak, birden fazla mikroservis arasında ileri-geri yönlendirme anlamına gelmez. AnyDB, tüm yetkinlikleri bir bütün olarak birleştirmek için iki mekanizma kullanır.

- Aynı süreçte doğrudan bağlantı ve düğümler arası şeffaf geçiş:

  Tek makine dağıtımında katmanlar aynı süreç içinde doğrudan çağrılır, ağ seriye alma maliyeti yoktur.

  Birden fazla makineye ayrıldıktan sonra aynı arayüzler otomatik olarak düğümler arası QUIC ağ çağrılarına geçer (dahili ağda varsayılan olarak şifresiz + CRC32C doğrulamasıyla maliyet düşürülür, kamuya yayılan ağda çift yönlü TLS şifreli kimlik doğrulama etkinleştirilir), üst katman mantığı değişmez.

- İhtiyaca göre budama ve dizin tabanlı rol orkestrasyonu:

  Sunucu tarafı derleme aşamasında modülleri ihtiyaçlarına göre budamayı destekler; çalışma zamanında yalnızca yapılandırma dizinine uygun `.nt` dosyasını koyarak bu düğümün rolünü belirlemeye yeter.

  Aynı imaj, hem tüm yeteneklere sahip tek bir düğüm olarak başlatılabilir hem de yalnızca depolama düğümü, ittifak tanık düğümü, arka plan birleştirme düğümü veya durumdan bağımsız protokol geçidi olarak ayrı düğümlere bölünebilir.

## Çok Kiracılı Yönetim

Bütünleşik çok kiracılı mekanizma tüm protokollerde geçerlidir ve çok sayıda kuruluşun aynı kümeyi güvenle paylaşmasını sağlar.

- Hafif izolasyon: Veri alanı ve yetkiler kuruluş ve veritabanı düzeyinde izole edilir; boşta olan kuruluşlar neredeyse hiç kalıcı iş parçacığı ve bellek kullanmaz.
- Zaman aşımı ve kota: Kuruluş, veritabanı, rol ve oturum olmak üzere dört düzeyde zaman aşımı sınırı desteklenir; PostgreSQL ve S3 kaynak kotaları bir biçimde kısıtlanır.
- Gerçek zamanlı ölçüm: Kuruluş bazında hesaplama, okuma-yazma ve depolama kullanımı sürekli olarak istatistiklendirilir; doğrudan faturalandırma ve maliyet paylaşımına entegrasyonu kolaylaştırır.

## Sonraki Adım

- [Nesne Depolama Katmanı](./storage.md): Kalıcı altyapı tasarımını derinlemesine keşfedin.
- [İlişkisel Veritabanı Katmanı](./db.md): Dağıtık işlemler ve önbellek mekanizmasını derinlemesine keşfedin.
- [İşlev Çalışma Zamanı ve Genişletilmiş Hizmetler](./runtime.md): İşlev çalışma zamanı ve zamanlanmış görevleri derinlemesine keşfedin.
- [Geliştirme Ortamı](../deploy/dev.md): Docker ile bu makinede tek düğüm örneğini hızla başlatın.
