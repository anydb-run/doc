# AnyDB Konteyner Görüntüsü Derlemesi ve Halka Açık Yayınlama

AnyDB için çok mimarili konteyner görüntü tanımları, temel servis yapılandırmaları ve otomatik derleme-yükleme araçları sağlar.

Görüntü, son derece sade bir dinamik çalışma zamanı temelinden paketlenmiştir; boyutu küçültürken harici genişletme modüllerini dinamik olarak yükleme yeteneğini korur. Kurulduğu andan itibaren dağıtık anahtar-değer depolama kümelerine bağlanabilir ve uyumlu protokol hizmetleri sunabilir.

## Dizin Açıklamaları

- `.dockerignore`: Derleme bağlamı beyaz listesi; yalnızca çapraz derleme çıktıları ve varsayılan yapılandırma dizinlerine izin verir
- `Dockerfile`: Çapraz mimari ürün paketlemesi için hafif çalışma zamanı imajı tanımı
- `Dockerfile.source`: Çapraz derleme ortamı olmayan bağımsız çok aşamalı kaynak kodu derleme tanımı
- `dist.js`: Bun tabanlı çapraz mimari derleme, halka açık depoya yükleme ve tanıtım sayfası senkronizasyon betiği
- `conf/anydb.nt`: Görüntüye paketlenen varsayılan sunucu yapılandırma şablonu

## Konteyner Kümesini Hızla Başlatma

Dağıtım deposu, PD ve TiKV imajlarının oluşturulmasından ve yayımlanmasından sorumludur. AnyDB imajı yalnızca kendi sunucu bileşenini, istemci bileşenini ve varsayılan yapılandırmayı paketler. Küme başlatmak için dağıtım deposunu klonlamak yeterlidir.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# En temel demo kümesini başlatın (veriler ./data/pd ve ./data/tikv konumlarında saklanır)
./up.js

# Şifresiz pgAdmin ve phpMyAdmin konsollarını içeren tek tıkla yerel geliştirme ortamını başlatın (sistem diline otomatik uyum sağlar)
./dev.js
```

GitHub'a erişilemiyorsa AtomGit adresi kullanılarak klonlanabilir: `https://atomgit.com/anydb/docker.git`. Daha fazla dizin ve seçenek açıklaması için [Konteyner Dağıtım Deposu](https://github.com/anydb-run/docker) adresine bakın.

## İmaj Seçimi ve Derleme Stratejisi

- Çalışma zamanı temeli, [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) ayrıcalıksız varyantını kullanır; yalnızca en küçük çalışma zamanı dinamik kütüphaneleri ve sertifikaları korunur, komut yorumlayıcısı ve paket yöneticisi kaldırılır, ancak harici genişletmeleri dinamik olarak yükleme yeteneği muhafaza edilir
- Derleme sırasında tam bağlantı zamanı optimizasyonları, tek derleme birimi, istisnaların doğrudan sonlandırılması ve sembol kesimi etkinleştirilir. Ana makinede çapraz derleme ile çift mimarili yürütülebilir dosyalar oluşturulduktan sonra doğrudan temel imaja yüklenir
- İşlemci komut seti taban çizgisi açısından, masaüstü ve sunucu platformlarının AVX2 ve AES komut setlerini desteklemesi; gömülü ve yüksek yoğunluklu sunucu platformlarının ise genişletilmiş şifreleme ve vektör komut setlerini desteklemesi gerekir

## Derleme ve Halka Açık Yayın

### Ortam Gereksinimleri

- Yayın betiğini çalıştırmak için gerekli Bun çalışma zamanı
- Araç zinciri, belirli bir sürümdeki gece derlemesi Rust derleyicisi ve standart kütüphane kaynak kodu bileşenlerini belirtir
- Çapraz mimari derleme için Zig ve paketleme derleyicisi
- Hedef halka açık imaj deposu kimlik doğrulaması önceden tamamlanmış konteyner motoru ortamı

### Tek Tıkla Yayın Süreci

Görüntü paketleme dizinine girdikten sonra, ihtiyaca göre önizleme, resmi halka açık yayına yükleme, yalnızca tanıtım sayfasını güncelleme veya yerel tek mimarili doğrulama işlemlerini gerçekleştirebilirsiniz:

```bash
cd anydb/docker/anydb

# Tanımlanan bağlamı, depo adını, sürüm numarasını ve yürütülecek komut dizisini önizleyin
./dist.js --dry-run

# Çapraz derleme ile çift mimari çıktı oluştur, karma manifestli görüntü hazırla, halka açık depoya yükle ve İngilizce tanıtım sayfasını senkronize et
./dist.js

# Yalnızca depo İngilizce tanıtım sayfasını Docker Hub'a senkronize et; görüntü derlemesi ve yüklemesi tetikleme
./dist.js --readme-only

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
- `--readme`: Docker Hub depo tanıtım sayfasını güncellemek için kullanılacak belge yolunu açıkça belirtir (varsayılan olarak öncelikle dağıtım deposunun kök belgesi kullanılır; sınırı aşarsa yerleşik yalnızca İngilizce kaynak belgeye geri dönülür)
- `--readme-only`: Yalnızca Docker Hub depo tanıtım sayfasını senkronize edip güncelle; derleme ve görüntü yüklemesini atla
- `--no-readme`: Görüntüyü yükledikten sonra Docker Hub depo tanıtım sayfası senkronizasyonunu atla
- `--dry-run`: Yalnızca ayrıştırma sonuçlarını ve komut planını yazdırır; gerçek derleme veya imaj yükleme işlemi başlatmaz

### Bağımsız Kaynak Kodu Çok Aşamalı Derleme

Önceden yüklenmiş çapraz derleyici bulunmayan sürekli entegrasyon ortamlarında, ana kod çalışma alanının kök dizininde standart çok aşamalı betik dosyasını çalıştırarak paketleme ve yükleme işlemini tamamlayabilirsiniz:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
