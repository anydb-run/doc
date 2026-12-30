# fsst_str

FSST statik sembol tablosu algoritmasına dayalı, tekil bağımsız açma işlemini ve standart kütüphane gerektirmeyen ortamları destekleyen kısa dize sıkıştırma kütüphanesi.

URL'ler, dosya yolları, kiracı anahtarları ve günlük alanları gibi tekrarlanma oranı yüksek kısa metinler için uygundur.

[fearless_simd](https://crates.io/crates/fearless_simd) aracılığıyla kaçış baytlarını tarayarak, kaçış içermeyen veri bloklarında dallanmasız sembol kopyalama yolunu kullanır.

${ ./bench.md }

## Özellikler

- Tüm veri bloğunun açılmasına gerek kalmadan tek bir kısa dizenin rastgele açılması
- Statik sembol tablosunun çoklu yinelemeli eğitimi ve kazanca göre yüksek frekanslı kısa dizelerin filtrelenmesi
- Deterministik ve kompakt sembol tablosu serileştirmesi ile katı biçim doğrulaması; bozuk girdilerde çökme yerine hata döndürülür
- Kaçış taraması için taşınabilir ve güvenli SIMD kullanılır; varsayılan olarak çalışma zamanı komut seti algılaması etkinleştirilidir, varsayılan özellikler devre dışı bırakıldığında standart kütüphane gerektirmeyen ortamlarda kullanılabilir
- Sıfır güvensiz kod, sıfır ek çalışma zamanı bağımlılığı

## Kullanım Örneği

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // Örneklerden statik sembol tablosunu eğitin
  let compressor = Compressor::train(&sample_li);
  // Sembol tablosunu serileştirin ve ters serileştirmeyi katı bir şekilde doğrulayın
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Sıkıştırma ve açma işlemleri için çıktı tamponunu yeniden kullanın
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## Arayüz Açıklamaları

### Compressor

- `train`: Örnek dilimlerini alarak çoklu yinelemeli eğitim gerçekleştirir ve sıkıştırıcıyı oluşturur
- `compress`: Çıktı tamponunu temizledikten sonra sıkıştırılmış bayt akışını yazar; döngüsel yeniden kullanımı kolaylaştırır
- `compress_vec`: Sıkıştırır ve yeni tahsis edilmiş bir bayt dizisini döndürür
- `decompressor`: Aynı sembol tablosunu paylaşan bağımsız bir açma işlemcisi oluşturur
- `symbol_count`: Mevcut sembol tablosunda bulunan sembol sayısını döndürür

### Decompressor

- `to_bytes`: Sembol tablosunu deterministik bir bayt dizisi olarak dışa aktarır
- `from_bytes`: Sihirli sayıyı, sürümü, uzunluğu ve yük sınırlarını doğruladıktan sonra sembol tablosunu yükler
- `decompress`: Çıktı tamponunu temizledikten sonra tekil bir bağımsız açma işlemi gerçekleştirir
- `decompress_vec`: Açma işlemi gerçekleştirir ve yeni tahsis edilmiş bir bayt dizisini döndürür
- `symbol_count`: Mevcut sembol tablosunda bulunan sembol sayısını döndürür

### Error

- `InvalidFormat`: Sihirli sayı, sürüm veya son bayt düzeni geçersizdir
- `Truncated`: Tablo meta verileri, tablo yükü veya kaçış bayt akışı kesilmiştir
- `InvalidSymbolCode`: Sıkıştırılmış akış, mevcut sembol tablosu kapsamı dışındaki bir kodu referans gösterir
- `InvalidTable`: Serileştirilmiş sembol tablosu geçersiz bir sembol uzunluğu belirtir
