# fsst_str

FSST статик тэмдэгтийн хүснэгтийн алгоритмд суурилсан богины мөрний шахалтын сан бөгөөд нэг тусгаар өгөгдлийг тусгайлан тайлж, стандарт сангүй орчинд ажиллахыг дэмждэг.

URL, файлын зам, түншний түлхүүр болон логийн талбар зэрэг давтамж өндөртэй богины текстэд тохиромжтой.

[fearless_simd](https://crates.io/crates/fearless_simd)-ийн тусламжтайгаар эскейп байтуудыг сканлалж, эскейпгүй өгөгдлийн блокуудад салаагүй тэмдэгт хуулалтын замыг ашиглана.

${ ./bench.md }

## Үзүүлэлтүүд

- Нэг богины мөрөөг санамсаргүй тусгайлан тайлах боломжтой, өгөгдлийн бүх хэсгийг тайлах шаардлагагүй
- Олон давталтаар статик тэмдэгтийн хүснэгтийг сургаж, ашиг тусын үзүүлэлтээр өндөр давтамжтай богины мөрнүүдийг шилж сонгоно
- Тогтвортой, нягт тэмдэгтийн хүснэгтийг сериалчлан хатуу формат шалгалт хийнэ; гэмтсэн оролтын үед алдаа буцааж, сүйрэлд хүргэхгүй
- Эскейп сканлалт нь зөөврийн, аюулгүй SIMD ашиглана; анхдагчаар гүйцэтгэх үеийн зааврын багсыг илрүүлэхийг идэвхжүүлсэн бөгөөд анхдагч үзүүлэлтийг унтраасны дараа стандарт сангүй орчинд ашиглах боломжтой
- Аюулгүй бус кодгүй, нэмэлт гүйцэтгэлийн хамааралгүй

## Хэрэглээний жишээ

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

  // Жишээ өгөгдлөөс статик тэмдэгтийн хүснэгтийг сургах
  let compressor = Compressor::train(&sample_li);
  // Тэмдэгтийн хүснэгтийг сериалчлан, десериалчлалыг хатуу шалгах
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Гаралтын буферийг дахин ашиглан шахалт болон тайлалт хийх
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

## Интерфейсийн тайлбар

### Compressor

- `train`: Жишээ өгөгдлийн хэсгийг хүлээн авч, олон давталтаар сургаж, шахуурыг бүтээнэ
- `compress`: Гаралтын буферыг цэвэрлэсний дараа шахсан байтны урсгалыг бичнэ; давтан ашиглахад тохиромжтой
- `compress_vec`: Шахаж, шинээр зарцуулсан байтын массив буцаана
- `decompressor`: Нэг тэмдэгтийн хүснэгтийг хуваалцсан тусгаар тайлагчийг үүсгэнэ
- `symbol_count`: Одоогийн тэмдэгтийн хүснэгтэд багтсан тэмдэгтийн тоог буцаана

### Decompressor

- `to_bytes`: Тэмдэгтийн хүснэгтийг тогтвортой байтны дараалал болгон экспортолно
- `from_bytes`: Магийн тоог, хувилбар, урт болон ачааллын хилийг шалгасны дараа тэмдэгтийн хүснэгтийг ачаална
- `decompress`: Гаралтын буферыг цэвэрлэсний дараа нэг тусгаар өгөгдлийг тайлна
- `decompress_vec`: Тайлж, шинээр зарцуулсан байтын массив буцаана
- `symbol_count`: Одоогийн тэмдэгтийн хүснэгтэд багтсан тэмдэгтийн тоог буцаана

### Error

- `InvalidFormat`: Магийн тоо, хувилбар эсвэл сүүлний байтын байрлал зөв биш
- `Truncated`: Хүснэгтийн метадата, ачаалал эсвэл эскейп байтны урсгал тасарсан
- `InvalidSymbolCode`: Шахсан урсгал нь одоогийн тэмдэгтийн хүснэгтийн хүрээнд багтахгүй код руу лавлана
- `InvalidTable`: Сериалчилсан тэмдэгтийн хүснэгт нь зөв бус тэмдэгтийн уртыг мэдэгдсэн
