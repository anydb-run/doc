# fsst_str

FSST statik simvollar cədvəli alqoritminə əsaslanan qısa string sıxılma kitabxanası; tək stringin müstəqil açılmasını və standart kitabxanasız mühiti dəstəkləyir.

URL-lər, fayl yolları, tenant açarları və loq sahələri kimi təkrarlanma səviyyəsi yüksək olan qısa mətnlər üçün uyğundur.

[fearless_simd](https://crates.io/crates/fearless_simd) vasitəsilə qaçış baytlarını skan edir və qaçışsız məlumat bloklarında budaqlanmasız simvol kopyalama yolundan istifadə edir.

${ ./bench.md }

## Xüsusiyyətlər

- Tək qısa stringin təsadüfi açılması; bütün məlumat blokunun açılmasına ehtiyac yoxdur
- Çoxturlu iterativ öyrətmə ilə statik simvollar cədvəlinin inkişafı; gəlirliliyə görə yüksək tezlikli qısa stringlərin seçilməsi
- Determinativ və yığcam simvollar cədvəlinin seriyalaşdırılması, eləcə də ciddi format yoxlaması; zədələnmiş giriş xəta qaytarır, çökməyə səbəb olmur
- Qaçış skanlaşdırması portativ və təhlükəsiz SIMD-dən istifadə edir; işləmə zamanı təlimat dəstinin aşkarlanması default olaraq aktivdir, standart xüsusiyyətlər söndürüldükdə no_std mühitində işləyə bilər
- Sıfır təhlükəsizlik riski daşıyan kod, sıfır əlavə işləmə zamanı asılılığı

## İstifadə nümunəsi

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

  // Nümunələr əsasında statik simvollar cədvəlini öyrətmək
  let compressor = Compressor::train(&sample_li);
  // Simvollar cədvəlini seriyalaşdırmaq və deserializasiyanı ciddi şəkildə yoxlamaq
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Sıxılma və açılma əməliyyatları üçün çıxış buferindən yenidən istifadə etmək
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

## Arayüz izahı

### Compressor

- `train`: nümunə dilimlərini qəbul edir, çoxturlu iterativ öyrətmə aparır və sıxma alətini yaradır
- `compress`: çıxış buferini təmizləyib sıxılmış bayt axınını yazır; dövri yenidən istifadəni asanlaşdırır
- `compress_vec`: sıxır və yeni ayrılmış bayt massivini qaytarır
- `decompressor`: eyni simvollar cədvəlindən istifadə edən müstəqil açma aləti yaradır
- `symbol_count`: cari simvollar cədvəlindəki simvolların sayını qaytarır

### Decompressor

- `to_bytes`: simvollar cədvəlini determinativ bayt ardıcıllığı kimi ixrac edir
- `from_bytes`: maqik nömrəni, versiyanı, uzunluğu və yükün sərhədlərini yoxladıqdan sonra simvollar cədvəlini yükləyir
- `decompress`: çıxış buferini təmizləyib tək bir stringi müstəqil açır
- `decompress_vec`: açır və yeni ayrılmış bayt massivini qaytarır
- `symbol_count`: cari simvollar cədvəlindəki simvolların sayını qaytarır

### Error

- `InvalidFormat`: maqik nömrə, versiya və ya son baytların düzülüşü qeyri-qanunidir
- `Truncated`: cədvəl metadatası, cədvəl yükü və ya qaçış baytları axını kəsilib
- `InvalidSymbolCode`: sıxılmış axın cari simvollar cədvəlinin əhatə dairəsindən kənardakı kodu istinad edir
- `InvalidTable`: seriyalaşdırılmış simvollar cədvəli qeyri-qanuni simvol uzunluğu bildirir
