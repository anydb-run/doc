# burr_map

Statik faqat o‘qishga mo‘ljallangan kalit-qimmatlik akslantirishlari uchun Bumped Ribbon Retrieval (BuRR) implementatsiyasi: istalgan bitli qimmatlik saqlash (1 dan 64 bitgacha), axborot nazariyasi quyi chegarasiga yaqin joy xarajati, moslashtirish talab qilmaydigan nol ko‘chirishli ko‘rinish hamda `fearless_simd` asosidagi tasmaviy GF(2) vektorli skalyar ko‘paytma so‘rovlarini qo‘llab-quvvatlaydi.

${ ./bench.md }

## Xususiyatlar

- To‘liq `no_std` + `alloc` asosida ishlab chiqilgan, `unsafe` kod yo‘q
- Bir nechta qatlamli tasmaviy chiziqli tizim va guruhli oshirib yuborish chegarasi (bump threshold) dan foydalanadi; oxirgi elementlar tartiblangan aniq qaytish zonasiga tushib, yagona kalitlar to‘plamining muvaffaqiyatli tuzilishini ta’minlaydi
- Yoziladigan qimmatlik bitli kengligiga mos maska orqali avtomatik qisqartiriladi; ro‘yxatda bo‘lmagan kalit so‘ralganda shu bitli kenglikdagi ixtiyoriy qimmatlik qaytariladi
- Qat’iy versiyalangan serializatsiya formati: dekodlashda magik son, versiya, bitli kenglik, joylashuv, to‘ldirish bitlari va oxirgi ortiqcha ma’lumotlar to‘liq tekshiriladi; istalgan bayt moslashtirishdagi kesimlardan nol ko‘chirishli qarz olishni qo‘llab-quvvatlaydi
- Keng tarqalgan bayt moslashtirilgan bitli kengliklar (8, 16, 32, 64 bit) uchun shoxlanmagan SIMD skalyar ko‘paytma va to‘rt yo‘nalishli o‘zaro joylashtirilgan ommaviy so‘rovlarni taqdim etadi; `no_std` muhitida kompilyatsiya paytidagi bazaviy vektor darajasiga qaytadi

## Foydalanish namoyishi

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // 8 bitli qimmatlik kengligi bilan statik faqat o‘qish akslantirishini tuzish
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Serializatsiyadan keyin ko‘rinishni bevosita nol ko‘chirish orqali qarz olib so‘rov bajarish
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Interfeys tushuntirmasi

### BurrMap

- `from_pairs`: oldindan gibshlangan `(hash, val)` juftliklaridan akslantirish tuzadi; takroriy gibshlar va me’yordan tashqari bitli kengliklarni rad etadi
- `from_key_vals`: bayt kalitlarni `ihash::hash64` yordamida gibshlab akslantirish tuzadi
- `get_hash` / `get_key`: bitta kalit bo‘yicha so‘rov
- `get_batch`: ommaviy gibsh so‘rovi; kirish va chiqish kesimlarining umumiy prefiksigacha yozadi
- `len` / `is_empty` / `bits`: kalitlar soni, bo‘shligi va qimmatlik bitli kengligini qaytaradi
- `bytes` / `overhead_ratio`: to‘liq serializatsiyalangan baytlar soni va ideal quyi chegara nisbatan qo‘shimcha joy ulushini qaytaradi
- `to_bytes` / `from_bytes`: qat’iy tekshiruvdan o‘tgan ikkilik formatni kodlash va dekodlash
- `as_ref`: nol ko‘chirishli `BurrMapRef` ko‘rinishini qarzga oladi

### BurrMapRef

- `from_bytes`: yordamchi yig‘im ajratmasdan bayt kesimini tekshirib qarzga oladi; moslashtirish talab etilmaydi
- `get_hash` / `get_key` / `get_batch`: `BurrMap` bilan bir xil so‘rov interfeyslari
- `len` / `is_empty` / `bits`: kalitlar soni, bo‘shligi va qimmatlik bitli kengligini qaytaradi

### Error

- `DuplicateKey`: kirishda takroriy kalit gibshi mavjud
- `InvalidBits`: qimmatlik bitli kengligi `1..=64` diapazoniga kirmaydi
- `InvalidFormat`: magik son, versiya, zaxira belgilar, to‘ldirish bitlari yoki oxirgi baytlar nojo‘ya
- `Truncated`: kirish buferi oldindan tugab qolgan
- `InvalidLayout`: bosh qism, qatlam parametrlari yoki qaytish zonasining cheklovlari buzilgan

## Tegishli bog‘liqliklar

- [ihash](https://crates.io/crates/ihash): deterministik, yuqori tezlikdagi 64 bitli shifrlanmagan gibsh
- [fearless_simd](https://crates.io/crates/fearless_simd): `unsafe` kod talab qilmaydigan platformalararo SIMD abstraksiyasi
