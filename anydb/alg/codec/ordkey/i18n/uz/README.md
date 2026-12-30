# ordkey

Saqlash mexanizmlari, indeks qatlami va ob'ekt metama'lumotlari uchun tartibni saqlovchi bijektiv demet kalit kodlash kutubxonasi; `no_std` va toza xavfsiz Rust'ni qo'llab-quvvatlaydi, [fearless_simd](https://crates.io/crates/fearless_simd) yordamida nol bayt skanerlash va bitma-bit teskarilashni tezlashtiradi.

In'yektivlik, prefikssizlik va qat'iy tartibni saqlovchi izomorfizm talablarini qondiradi; istalgan demet yig'indisi yagona va teskari dekodlanadi, unda heuristik ajratgich yoki kesib tashlash taxmini yo'q.

## Xususiyatlar

- Doimiy kenglikdagi sonli to'liq tartibli akslantirish: ishorasiz butun sonlar, ishora biti teskarilangan ishorali butun sonlar, IEEE-754 to'liq tartibli suzuvchi nuqta sonlari va mantiqiy qiymatlarni qamrab oladi, shuningdek bitma-bit teskarilashga asoslangan qat'iy kamayuvchi variantlarni ham qo'llab-quvvatlaydi
- O'zgaruvchan uzunlikdagi baytlarni noldan foydalanmas kodlash: o'suvchi tartibda `0x00` ni `0x00 0xFF` ga almashtiradi va `0x00 0x00` bilan yakunlaydi, oddiy nol baytsiz kirish atigi 2 bayt qo'shimcha xarajatni o'ziga oladi, kamayuvchi tartibi esa uning aniq bitma-bit to'ldirilgan komplementi
- Aniq prefiks yuqori chegarasi: `prefix_end` va `bytes_prefix_bounds` minimal o'zaro mustaqil yuqori chegarani hisoblaydi, to'liq `0xFF` kirishda ochiq ravishda `None` qaytariladi, bu sessiz o'rab o'tishning oldini oladi
- Qat'iy standart dekodlash: `KeyCursor` va bayt dekodlagichi kesib tashlashni, nojo'ya almashtirishlarni, nojo'ya mantiqiy qiymatlarni va oxirgi qoldiq baytlarni rad etadi
- Nol `unsafe` bloksiz implementatsiya, `no_std` va `alloc` muhitida ishlashi mumkin

## Foydalanish namoyishi

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Murakkab obyekt versiyasi demetini kodlash: (soha belgisi, kovak raqami, obyekt kaliti, kamayuvchi vaqt tamg'asi).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Aniq yarim ochiq prefiks intervalini hisoblash, ajratgichlarni yig'ib sakrab skanerlashni qo'llab-quvvatlaydi.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Interfeys tavsifi

- `KeyEncoder`: zanjirli demet kodlagichi; asosiy tiplar uchun o'suvchi va kamayuvchi variantlarni, yakunlanuvchi bayt ketma-ketligini hamda yakunlanmagan prefiks yozib olishni qo'llab-quvvatlaydi
- `KeySink`: kodlagich chiqishining abstraksiyasi, standart implementatsiya `Vec<u8>`
- `KeyCursor`: nusxasiz tartibli dekodlagich, `finish` oxirida qoldiq baytlar bo'lmasligini qat'iy tekshiradi
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: mustaqil bayt maydonlarini kodlash va dekodlash funksiyalari
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: aniq yarim ochiq prefiks yuqori chegarasi, joyida oshirish, bevosita keyingi qiymat va interval hisoblash funksiyalari
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: doimiy uzunlikdagi stek massivlarini qo'shimcha ajratmasdan kodlash va dekodlash funksiyalari
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: vektorlangan bayt skanerlash va bitma-bit teskarilash yordamchi funksiyalari
- `Error`: kodlash va dekodlash xatolari enumeratori, `Display` va `core::error::Error` ni implementatsiya qiladi
