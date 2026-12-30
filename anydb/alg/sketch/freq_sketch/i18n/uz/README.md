# Oqimli chastota baholash

`freq_sketch` bayt kalitlarining uchrash sonini belgilangan joydan foydalanib baholaydi. Xom kalitlarni saqlash shart emas, bir marta yozishda takroriy sonni qo‘shishni qo‘llab-quvvatlaydi va bir xil konfiguratsiyadagi turli bo‘laklarni birlashtira oladi.

## Foydalanish

Misolda ikkita bo‘lakdagi bir xil mahsulotning uchrash soni hisoblanadi.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Parametrlarni tanlash

- `Sketch<W, D>` D ta qator, har qatorda W ta ishorasiz hisoblagichdan iborat bo‘lib, 4 × W × D bayt hisoblash maydonini egallaydi. Qator kengligi birdan katta ikkining darajasi, qatorlar soni esa musbat bo‘lishi kerak. Barcha qator indekslari jami ko‘pi bilan 64 bitdan foydalanadi, o‘lchamlar kompilyatsiya vaqtida tekshiriladi.
- `add` va `estimate` kalit uchun hashni faqat bir marta hisoblaydi. Har bir qator bir-biriga to‘g‘ri kelmaydigan bit maydonlari bilan uyani tanlaydi, so‘rov har bir qatorning eng kichik hisobini oladi. Hash to‘qnashuvlari natijani yuqoriroq qilishi mumkin. Qatorlar soni o‘zgarmas bo‘lganda qator kengligini oshirish odatda to‘qnashuvlarni kamaytiradi.
- `add_hash` va `estimate_hash` mavjud bir xil hashdan qayta foydalanadi. Ketma-ket raqamlarni to‘g‘ridan-to‘g‘ri hash sifatida ishlatib bo‘lmaydi. Barcha bo‘laklar, so‘rovlar va yangilanishlar bir xil kodlash, hash algoritmi va urug‘dan foydalanishi kerak.
- `merge` uyalar bo‘yicha qo‘shadi, bo‘laklardagi bir xil kalitning og‘irliklari qo‘shiladi. Takroriy birlashtirish hisobni takrorlaydi. Bitta uya `u32::MAX` ga yetgach o‘sishdan to‘xtaydi, bu qiymatdan oshgan chastotalar kam baholanishi mumkin. `total` umumiy og‘irlikni mustaqil jamlaydi, `u64::MAX` ga yetgach o‘sishdan to‘xtaydi.

Yangilash va so‘rovlar har biri D ta uyaga murojaat qiladi, birlashtirish butun hisob jadvalini kezib chiqadi.

## Saqlash va tiklash

`write` bayt buferiga umumiy og‘irlik, hisob kengligi va guruhlangan hisoblarni qo‘shadi. Har sakkizta uya uchun bir bayt nol bo‘lmagan o‘rinlarni belgilaydi, faqat nol bo‘lmagan qiymatlar yoziladi, butun jadval maksimal qiymatga qarab bir dan to‘rt baytgacha kichik-endian kodlashni tanlaydi.

`read` to‘liq snapshotni o‘qib, uzunlik va har bir qatorning og‘irligini tekshiradi. Hisob to‘yingandan keyin qatorlar yig‘indisi umumiy og‘irlikdan past bo‘lishi mumkin. Snapshot chegaralarini yozib borish, qatorlar soni, qator kengligi, kalit kodlash va hash algoritmini bir xil saqlash chaqiruvchi tomonidan amalga oshiriladi. Tiklangandan keyin ham yangilash va birlashtirishni davom ettirish mumkin.
