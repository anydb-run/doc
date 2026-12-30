# Binar sahələrin mətn kodlanması və dekodlanması

PostgreSQL-in binar sahələrindəki onaltılıq mətni və köhnə tipli qaçış mətnini oxumaq. Adı girişdə ilkin dilim birbaşa istifadə olunur, qaçış girişdə isə çağıranın buferi yenidən istifadə olunur. Binar protokol dəyərinə göndərilərkən ilkin baytlar birbaşa ötürülə bilər.

## İstifadə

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

`write` mövcud buferə `\x` prefiksi ilə kiçik hərfli onaltılıq mətn əlavə edir. `encode` yeni sətir qaytarır. Prefiks tələb olunmursa `write_hex` və ya `encode_hex` istifadə oluna bilər. Mövcud sətirə prefikssiz rəqəm əlavə etmək üçün `append_hex` istifadə olunur.

`decode` `\x` və ya `\X` prefiksini qəbul edir; hər bayta ardıcıl iki onaltılıq rəqmin mütləq müvafiq gəlməsini, boşluqların atlanmamasını tələb edir. Prefiks yoxdursa, iki ardıcıl geri mülhəz tək bir geri mülhəzi ifadə edir, üç rəqəmli səkkizlik qaçış yalnız `\000` ilə `\377` aralığında ola bilər. Xəta aşkarlandığı zaman müvəqqəti saxlanan məzmun təmizlənir, sığım isə saxlanılır.

Nəticəni müstəqil saxlamaq üçün `decode_owned` istifadə olunur. Tək başına prefikssiz onaltılıq rəqəmləri emal etmək üçün `decode_hex` istifadə olunur. Massivlər və import faylları xarici qaçışı artıq emal etmiş ola bilər, çağıran sahənin hansı kodlama təbəqəsində olduğunu əvvəlcə müəyyən etməlidir.

Fayla və ya terminala prefikssiz onaltılıq mətn yazılarkən, `write_hex_to` yığıda qismən kodlayır, hər dəfədə maksimum 512 bayt yazılır, yazma xətası olduqda dərhal qayıdır. Yalnız tək və ya iki rəqəmli onaltılıq rəqimin qaçışının icazə verildiyi təhlil zamanı `hex_digit` tək simvolu oxumaq üçün istifadə olunur, böyük və kiçik hərflər qəbul edilir.
