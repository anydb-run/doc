# ultra_loglog

UltraLogLog asosiy son baholash kutubxonasi, `no_std` va `alloc` ni qoʻllab-quvvatlaydi; Otmar Ertl tomonidan VLDB 2024 da taklif qilingan 8-bitli rejistr kodlashi va yopiq shakldagi FGRA baholagichini amalga oshiradi.

Rejistr birlashtirishni vektorlash orqali tezlashtirish uchun [fearless_simd](https://crates.io/crates/fearless_simd) dan, standart kutubxonasiz matematik hisoblashlar uchun [libm](https://crates.io/crates/libm) dan, standart bayt hash uchun [ihash](https://crates.io/crates/ihash) dan foydalaniladi.

## Ishlash samaradorligi baholashi

Apple Silicon reliz buildida oʻtkazilgan asosiy baholashning amaliy natijalari quyidagicha.

Birlashtirish oʻtkazish qobiliyati (vektorlashgan va skalyar qoʻllanma implementatsiyasi taqqoslashi):

- `p=10` (1024 baytli rejistr): vektorlashgan `91.5 ns` (`11.19 GB/s`), skalyar `941.9 ns`, tezlanish `10.30x`
- `p=12` (4096 baytli rejistr): vektorlashgan `370.9 ns` (`11.04 GB/s`), skalyar `4150.9 ns`, tezlanish `11.19x`
- `p=14` (16384 baytli rejistr): vektorlashgan `1488.4 ns` (`11.01 GB/s`), skalyar `26190.1 ns`, tezlanish `17.60x`

Yagona va toʻrt yoʻl kengaytirilgan partiyali qoʻshish oʻtkazish qobiliyati (1 million tasodifiy 64-bitli hash):

- `p=10`: yagona `1.75 ns/op` (`570.5 M/s`), partiyali `1.59 ns/op` (`630.5 M/s`)
- `p=12`: yagona `2.32 ns/op` (`431.2 M/s`), partiyali `2.16 ns/op` (`463.4 M/s`)
- `p=14`: yagona `3.79 ns/op` (`263.6 M/s`), partiyali `3.44 ns/op` (`290.7 M/s`)

Aniqlik baholashi (asosiy son `100000`, 256 ta mustaqil sinov):

- `p=10` (1024 bayt xotira): oʻrtacha chetlanish `-0.034%`, amaliy nisbiy standart xato `2.304%`, nazariy qiymat `2.444%`, bir xil xotira hajmidagi HyperLogLog nazariy qiymati `3.250%`
- `p=12` (4096 bayt xotira): oʻrtacha chetlanish `-0.162%`, amaliy nisbiy standart xato `1.200%`, nazariy qiymat `1.222%`, bir xil xotira hajmidagi HyperLogLog nazariy qiymati `1.625%`

## Xususiyatlar

- Aniqlik parametri oraligʻi `4..=20` ga cheklangan; oralidan tashqariga chiqqanda yoki aniqlik mos kelmasa aniq xato qaytariladi
- Bir baytli rejistr `(k << 2) | h` boʻyicha kodlanadi; `0` boʻsh slotni bildiradi, yuqori 6 bit asosiy tartibni saqlaydi, pastki 2 bit ikkilamchi tarixiy bitlarni saqlaydi
- Qoʻshish va birlashtirish bir xil rejistr oʻtish qoidalari asosida ishlaydi; almashinuv, taslama va idempotentslik qonunlarini qanoatlantiradi
- Birlashtirish yadrosi shoxasiz vektor buyruqlari orqali amalga oshirilgan; skalyar qoʻllanma implementatsiyasiga baytma-bayt ekvivalent
- Kiriq magic son, versiya, saqlangan maydonlar va rejistr qonuniylik tekshiruviga ega serializatsiya formati; nol nusxali borrow koʻrinishi orqali toʻgʻridan-toʻgʻri baholashni qoʻllab-quvvatlaydi
- Toza xavfsiz Rust implementatsiyasi, nol `unsafe`

## Ishlatish namunasi

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Ikkita mustaqil sketch ga kesishuvga ega kalitlar toʻplamini yozing.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Vektorlashgan rejistr birlashtirishdan foydalaning.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serializatsiya qiling va nol nusxali borrow koʻrinishi orqali tekshirib oʻqing.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Interfeys tavsifi

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: aniqlik chegaralari va serializatsiya sarlavha uzunligi doimiy qiymatlari
- `UltraLogLog`: oʻzgaruvchan asosiy son baholash sketchi; `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref` ni taqdim etadi
- `UltraLogLogRef`: serializatsiya baytlari asosidagi nol nusxali faqat oʻqish koʻrinishi; `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty` ni taqdim etadi
- `merge_bytes`: vektor buyruqlari asosidagi joyida rejistr baytlarini birlashtirish funksiyasi
- `merge_bytes_scalar`, `merge_reg_scalar`: skalyar qoʻllanma birlashtirish funksiyalari, ekvivalentlik tekshiruvi va taqqoslash baholashi uchun
- `Error`: parametr tekshiruvi, birlashtirish yoki deserializatsiya muvaffaqiyatsiz boʻlganda qaytariladigan xato enumi; `Display` va `core::error::Error` ni amalga oshiradi
