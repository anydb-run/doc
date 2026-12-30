# Baytlarni yulduzcha bilan moslashtirish

Istalgan baytlar ketma-ketligini, shu jumladan nol bayt va nojo‘ya UTF-8 ni ham bevosita moslashtiradi, belgini dekodlash talab qilinmaydi. Kalitlarni saralash, mezbon qoidalari hamda SQL `LIKE` tekshiruvi uchun mos. Moslashtirish butun kirishni qamrab oladi va jarayon davomida xotira ajratilmaydi.

## Bayt yulduzchalari

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` katta-kichik harflarni farqlaydi. `*` istalgan uzunlikni, `?` esa bitta baytni moslashtiradi. `[a-z]` va `[z-a]` bir xil oraliqni bildiradi, boshidagi `^` to‘plamni inkor etadi. Orqa chiziq keyingi baytni eskayp qiladi, yopilmagan chap qavs esa so‘zma-so‘z moslashtiriladi.

## SQL `LIKE`

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % istalgan miqdordagi belgini, _ esa bitta bayt emas, bitta belgini moslashtiradi.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Faqat lotin alifbosidagi katta-kichik harflar tenglashtiriladi.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' keyin keladigan foiz belgisini so‘zma-so‘z qiymatga aylantiradi.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Naqsh eskayp belgisi bilan tugashi mumkin emas.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: katta-kichik harflarni farqlaydi, standart holatda orqa chiziq eskayp belgisi sifatida ishlatiladi.
- `like_match_ci`: lotin alifbosidagi katta-kichik harflarni farqlamaydi, standart holatda orqa chiziq eskayp belgisi sifatida ishlatiladi.
- `like_match_with`: eskayp belgisini o‘zgartirish mumkin; `None` berilsa, eskayp o‘chiriladi, `Fold::Ascii` orqali lotin harflari tenglashtiriladi.

`_` Unicode kod nuqtalari bo‘yicha hisoblanadi: bitta xitoy ieroglifi yoki bitta emojiga bittadan `_` to‘g‘ri keladi. Eskayp tekshiruvi yulduzcha tekshiruvidan oldin bajariladi, shuning uchun `ESCAPE '%'` so‘zma-so‘z foiz belgisini moslashtira oladi. To‘liq Unicode katta-kichik harflar tenglashtirish kerak bo‘lsa, avval ikkala tomonni kichik harflarga aylantirib, so‘ngra `like_match` dan foydalaning.

## Tanlovlar

`LIKE` faqat so‘nggi `%` uchun orqaga qaytish pozitsiyasini saqlaydi va orqaga qaytish faqat oldinga siljiydi. Naqsh o‘zgarmas bo‘lsa, sarf vaqti matn uzunligiga chiziqli bog‘liq bo‘lib, eng yomon holatda matn uzunligi va naqsh uzunligi ko‘paytmasidan oshmaydi. Boshidagi so‘zma-so‘z qism bitta kesma taqqoslash bilan tekshiriladi, `%` dan keyingi katta-kichik harflar farqlanadigan uzluksiz so‘zma-so‘z qism esa bitta belgi qidiruvi orqali aniqlanadi.

Bayt yulduzchalari ham faqat so‘nggi o‘zgaruvchan uzunlikdagi yulduzcha pozitsiyasini yozib qo‘yadi, biroq orqaga qaytish paytida naqsh oxirgi qismi takroran taqqoslanishi mumkin; uzun naqshlar va takrorlanuvchi kirishlar vaqt sarfini oshiradi.

Har ikkalasi ham qisqa naqshlar va qisqa matnlar uchun mo‘ljallangan. Bir xil naqshni juda uzun matnda qayta-qayta moslashtirish kerak bo‘lsa, aks indeks yoki oldindan kompilyatsiya qilingan muntazam ifodadan foydalanish lozim.
