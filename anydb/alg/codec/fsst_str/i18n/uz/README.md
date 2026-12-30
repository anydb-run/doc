# fsst_str

FSST statik belgilar jadvali algoritmi asosidagi qisqa satrlar siqish kutubxonasi; bitta satrni mustaqil ajratib olish va standart kutubxonasiz muhitni qo‘llab-quvvatlaydi.

URL, fayl yo‘llari, tenant kalitlari va log maydonlari kabi takrorlanuvchanligi yuqori qisqa matnlarga mos.

[fearless_simd](https://crates.io/crates/fearless_simd) yordamida eskayplangan baytlarni skanerlaydi va eskayp bo‘lmagan ma’lumotlar bloklarida shoxlanmagan belgilar nusxalash yo‘lidan o‘tadi.

${ ./bench.md }

## Xususiyatlar

- Bitta qisqa satrni tasodifiy ajratib olish, butun blokni ajratib olish shart emas
- Bir necha iteratsiya davomida statik belgilar jadvalini o‘qitish va samaradorlik asosida ko‘p uchraydigan qisqa satrlarni saralash
- Deterministik ixcham belgilar jadvalini serialallashtirish va qat’iy format tekshiruvi; shikastlangan kirishda crash emas, xato qaytariladi
- Eskayp skanerlashi uchun portativ xavfsiz SIMD qo‘llaniladi; standart tarzda ish vaqti buyicha instruktsiya to‘plamini aniqlash yoqilgan, standart xususiyat o‘chirilganda standart kutubxonasiz muhitda ishlatish mumkin
- Xavfsiz bo‘lmagan kod yo‘q, qo‘shimcha ish vaqti bog‘liqliklari yo‘q

## Ishlatish namoyishi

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

  // Namunalardan statik belgilar jadvalini o‘qitish
  let compressor = Compressor::train(&sample_li);
  // Belgilar jadvalini serialallashtirish va deserializatsiyani qat’iy tekshirish
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Siqish va ajratib olish uchun chiqish buferidan qayta foydalanish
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

## Interfeys tushuntirmasi

### Compressor

- `train`: namunalar kesimini qabul qilib, bir necha iteratsiya o‘qitishini bajaradi va kompressorni yaratadi
- `compress`: chiqish buferini tozalab, siqilgan bayt oqimini yozadi; aylanma qayta foydalanish uchun qulay
- `compress_vec`: siqadi va yangi ajratilgan bayt massivini qaytaradi
- `decompressor`: bir xil belgilar jadvalini ulashadigan mustaqil ajratib olish vositasini yaratadi
- `symbol_count`: joriy belgilar jadvalidagi belgilar sonini qaytaradi

### Decompressor

- `to_bytes`: belgilar jadvalini deterministik bayt ketma-ketligi sifatida eksport qiladi
- `from_bytes`: magik son, versiya, uzunlik va yuklama chegaralarini tekshirib, belgilar jadvalini yuklaydi
- `decompress`: chiqish buferini tozalab, alohida bitta satrni ajratib oladi
- `decompress_vec`: ajratib oladi va yangi ajratilgan bayt massivini qaytaradi
- `symbol_count`: joriy belgilar jadvalidagi belgilar sonini qaytaradi

### Error

- `InvalidFormat`: magik son, versiya yoki oxirgi baytlar joylashuvi noqonuniy
- `Truncated`: jadval metama’lumotlari, jadval yuklamasi yoki eskayplangan bayt oqimi to‘satdan tugagan
- `InvalidSymbolCode`: siqilgan oqim joriy belgilar jadvalidan tashqaridagi kodni havola qiladi
- `InvalidTable`: serialallashtirilgan belgilar jadvalida noqonuniy belgi uzunligi ko‘rsatilgan
