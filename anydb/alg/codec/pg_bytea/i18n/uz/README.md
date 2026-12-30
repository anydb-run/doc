# Binar maydonlarning matnli kodlash va dekodlash

PostgreSQL binar maydonlaridagi oʻn oltilik matn va eski usuldagi qochirishli matnni oʻqish. Oddiy kirishda asl sliceʼdan bevosita foydalaniladi, qochirishli kirishda esa chaqiruvchi tomonidan berilgan bufer qayta ishlatiladi. Binar protokol qiymatlarini yuborishda asl baytlarni toʻgʻridan-toʻgʻri uzatish mumkin.

## Ishlatish

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` mavjud buferga `\x` prefiksi bilan boshlanadigan kichik harfli oʻn oltilik matnni qoʻshadi. `encode` yangi stringni qaytaradi. Prefiks kerak boʻlmasa, `write_hex` yoki `encode_hex` dan foydalanish mumkin. Mavjud stringga prefikssiz sonlarni qoʻshish uchun `append_hex` dan foydalaniladi.

`decode` `\x` yoki `\X` prefikslarini qabul qiladi; har bir bayt ketma-ket ikkita oʻn oltilik raqamga mos kelishi kerak, boʻshliqlar tashlab yuborilmaydi. Prefiks boʻlmasa, ikkita teskari qoʻshiqcha bitta teskari qoʻshiqchani bildiradi, uch xonali sakkizlik qochirish esa faqat `\000` dan `\377` gacha boʻlishi mumkin. Xato yuz bersa, vaqtinchalik saqlangan maʼlumotlar tozalanadi, biroq sigʻim saqlanib qoladi.

Natijani mustaqil ravishda oʻzlashtirish kerak boʻlsa, `decode_owned` dan foydalaniladi. Prefikssiz oʻn oltilik sonlarni alohida qayta ishlash uchun `decode_hex` dan foydalaniladi. Massivlar va import qilingan fayllarda tashqi qochirishlar allaqachon qayta ishlangan boʻlishi mumkin, shuning uchun chaqiruvchi avval maydon qaysi kodlash qatlamida ekanini aniqlashi kerak.

Fayl yoki terminalga prefikssiz oʻn oltilik matnni chiqarishda `write_hex_to` stakda qismlarga ajratib kodlashni amalga oshiradi; har safar koʻpi bilan 512 bayt yoziladi, yozishda xato yuz bersa darhol qaytariladi. Tahlilda faqat bitta yoki ikkita oʻn oltilik raqamli qochirishga ruxsat etilsa, bitta belgini oʻqish uchun `hex_digit` dan foydalaniladi; katta yoki kichik harf boʻlishi farq qilmaydi.
