## Samaradorlik baholash

Baholash muhiti Apple M2 Max bo'lib, `bench` sozlash fayli (to'liq ulanish yoqilganda optimallashtirilgan) yordamida amaliy sinovdan o'tkazildi; yuz mingta kalit namunasi uchun vektor va skalyar natijalar to'liq mos keldi.

- 8 bitli qiymat (`bits=8`): 8.2557 bit/kalit, qo'shimcha xarajat 0.03196, qurilish 15.92 ms
- 8 bitli qiymat uchun yagona nuqta qidiruvi: vektor 162.65 M op/s, skalyar 21.64 M op/s (7.52 barobar tezlashtirish)
- 8 bitli qiymat uchun to'plam qidiruvi: vektor 184.05 M op/s, skalyar 21.96 M op/s (8.38 barobar tezlashtirish)
- 32 bitli qiymat (`bits=32`): 32.6283 bit/kalit, qo'shimcha xarajat 0.01964, qurilish 10.83 ms
- 32 bitli qiymat uchun yagona nuqta qidiruvi: vektor 67.66 M op/s, skalyar 20.95 M op/s (3.23 barobar tezlashtirish)
- 32 bitli qiymat uchun to'plam qidiruvi: vektor 85.45 M op/s, skalyar 20.69 M op/s (4.13 barobar tezlashtirish)
