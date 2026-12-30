# Tartiblangan kalitlar gistogrammasi

`ord_histogram` tartiblanadigan kalitlarni qayta ishlaydi. Bir martalik tartiblash orqali har bir kalitning chastotasi, asl joylashuvi va kalit tartibi bilan korrelyatsiya koeffitsiyenti aniqlanadi; shuningdek, turli qutilar soniga koʻra gistogramma tuzish qoʻllab-quvvatlanadi. Bayt ketma-ketliklari, butun sonlar va murakkab kalitlar uchun mos keladi.

## Ishlatish usuli

Bir xil kalitlar doimo bitta qutada joylanadi. Hatto faol kalitlar maqsadli quti chegarasini kesib oʻtsa ham, ularning chastotasi toʻliq saqlanib qoladi.

```rust
use std::{
  num::NonZeroUsize,
  ops::Bound::{Included, Unbounded},
};

use ord_histogram::Ranked;

fn main() {
  let data = Ranked::new(vec![3, 1, 2, 2, 2]);
  let hist = data.histogram(NonZeroUsize::new(2).unwrap());
  assert_eq!(hist.selectivity_eq(&2), 0.6);
  assert_eq!(hist.selectivity_range(Included(&2), Unbounded), 0.8);
  assert_eq!(data.into_counts(), [(1, 1), (2, 3), (3, 1)]);
}
```

## Baholash usullari

- `Ranked::new` kalitlar boʻyicha tartiblaydi, teng kalitlar uchun oʻrtacha rang olinadi. Chastotalar bir xil buferda siqiladi, kovariatsiya guruhlar boʻyicha yigʻiladi. Boʻsh namuna va doimiy qiymatlar uchun korrelyatsiya koeffitsiyenti kelishuvga muvofiq birlikka teng qabul qilinadi.
- `histogram` qolgan qatorlar soni va qutilar soniga qarab maqsadni sozlaydi; har bir qutada kamida bitta turli kalit saqlanadi. Har bir qutada ikki chetdagi kalitlar va ularning chastotalari, yigʻindi qatorlar soni hamda quta ichidagi turli qiymatlar soni yozib olinadi.
- `selectivity_eq` qutilarni ikkilik qidiruv orqali aniqlaydi. Quta chegaralaridagi chastotalar aniq boʻladi, qutalar orasidagi boʻshliqlar uchun esa nol qaytariladi. Quta ichidagi boshqa kalitlar uchun ikki chetdagi kalitlar chiqarib tashlangandan keyingi oʻrtacha chastota ishlatiladi, bu esa mavjud boʻlmagan kalitlarni ortiqcha baholashga olib kelishi mumkin.
- `selectivity_range` `Bound` orqali ochiq va yopiq oraligʻini ajratib turadi, ikkita ikkilik qidiruv bilan yechiladi. Toʻliq qutalar va maʼlum chegaralar haqiqiy qatorlar soniga koʻra hisoblanadi. Kalitlarda faqat tartib mavjud boʻlsa, quta ichidagi masofani aniqlab boʻlmaydi; bitta nomaʼlum chegaraga ichki oʻrtacha rang beriladi, ikki turli chegaralar bitta qutada boʻlsa, ular oʻrtacha joylashuvga asoslangan kutilgan oraliq boʻyicha baholanadi. Qiyshaygan yoki tor oraligʻlarda qutilar sonini koʻpaytirish yoki aniq hisobni saqlab qolish kerak.

## Xotira va murakkablik

Namunani tartiblash O(n log n) vaqt oladi, tartiblangandan soʻng qutalarga boʻlish turli kalitlar soniga nisbatan chiziqli kechadi. Gistogramma faqat chegaraviy kalitlarni nusxalaydi, soʻrov vaqti O(log b) boʻladi, bunda b — qutilar soni. `into_counts` tartiblash buferini topshiradi. `retain_frequent` avval tanlashni, keyin tartiblashni bajaradi; chastotasi yuqoriroq boʻlganlarni, bir xil chastotali kalitlar orasida esa kichikroq kalitlarni ustunlik qilib, boshlangʻich qismni saqlab qoladi. Ikkalasi ham dastlabki sigʻimni saqlaydi; uzoq vaqt davomida kichik natijalar saqlansa, ularni ehtiyojga koʻra qisqartirish mumkin.

## Yigʻilgan chastotalar

Kalitlar boʻyicha qatʼiy oʻsib boruvchi musbat butun sonli chastotalar mavjud boʻlsa, `Histogram::from_counts` yordamida gistogrammani bevosita tuzish mumkin. Vaqt turli kalitlar soniga nisbatan chiziqli oʻsadi, vaznlarga koʻra kengaytirilmaydi. Tartibsizlik, takroriy kalitlar, nol vazn yoki umumiy sonning oshib ketishi holatlarida `None` qaytariladi.

`compact_counts` yonma-yon joylashgan kalitlarning vaznlarini guruh ichidagi eng katta kalitga qoʻshib yuboradi; bu chegaralangan diapazon statistikasining saqlash hajimini kamaytirish uchun mos keladi. Sigʻim birdan katta boʻlsa, eng kichik va eng katta kalitlar saqlanib qoladi, umumiy vazn esa oʻzgarmaydi. Qaytariladigan qiymat — ushbu biriktirish bosqichida yuzaga kelgan yigʻindi qatorlar sonining maksimal xatosi. Koʻp marta siqishda xato yuqori chegarasini yigʻib borish kerak. Siqilgandan keyingi vaznlardan bitta kalitning aniq chastotasi sifatida foydalanib boʻlmaydi.
