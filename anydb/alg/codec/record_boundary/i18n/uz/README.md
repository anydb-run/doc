# Blok orasidagi yozuv chegaralarini skanerlash

Ixtiyoriy ajratilgan bayt oqimidan to'liq yozuvlarni aniqlash. Skeneryer maydon boshlanishini, sitata va qochirish holatini saqlaydi, kirish ma'lumotlarini saqlamaydi va xotira ajratmaydi. Blokma-block ajratgichli matn o'qish yoki kodlangan yozuvlarni qatorma-qator yuborish uchun mos.

## Ishlatish

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` ajratgich, sitata belgisi va qochirish belgisini ketma-ket qabul qiladi. Faqat maydon boshidagi sitata belgisi sitata rejimini yoqadi. Sitata belgisi qochirish belgisi bilan bir xil bo'lsa, ketma-ket ikkita sitata belgisi matndagi sitatani bildiradi. Bu baytlar turli ma'lumot bloklariga tegishli bo'lsa ham to'g'ri aniqlanadi. `Scanner::text` qochirish belgisidan keyingi bir baytni o'tkazib yuboradi.

`feed` faqat hali skanerlanmagan qismni qabul qiladi. Qaytariladigan uzunlik joriy kesma boshidan hisoblanadi va yakunlovchi satr almashinuvini o'z ichiga oladi. Chegaraga yetilganda holat avtomatik qayta o'rnatiladi, qolgan kesmani uzluksiz uzatish mumkin. `None` qaytarilishi joriy blok tugashini bildiradi; holat saqlanib, keyingi blok uzatiladi. Joriy yozuvdan voz kechilganda `reset` chaqiriladi.

`split` to'liq buferdagi yozuvlarni bevosita o'zlashtiradi, satr oxirini va satr almashinuvisi bo'lmagan so'nggi qismni saqlab qoladi. U faqat chegaralarni ajratadi. Kirish tugaganda no'qis sitatalarni qabul qilish va maydon xatolarini qanday bildirish yuqori darajadagi tahlilchi tomonidan belgilanadi.
