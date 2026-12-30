## Ishlab chiqarish samaradorligini baholash

Baholash muhiti Apple M2 Max bo‘lib, `bench` konfiguratatsiyasi (to‘liq ulanishni yoqilganda optimallashtirilgan) asosida amaliy sinovdan o‘tkazildi; yuklama darajasi 0.9042, barcha kiritish va o‘chirish amallari yo‘qotilishsiz bajarildi, vektor va skalyar natijalar bir-biriga mos keldi.

- `Vf8` joy egallashi: 1.106 B/key (taxminan 8.85 bits/key)
- `Vf8` kiritish unumdorligi: 57.27 M op/s, o‘chirish unumdorligi: 99.28 M op/s
- `Vf8` yagona nuqta so‘rovi: vektor 533.10 M op/s, skalyar 186.83 M op/s (tezlik 2.85 baravar oshirilgan)
- `Vf8` to‘plamli so‘rov: vektor 593.25 M op/s, skalyar 209.03 M op/s (tezlik 2.84 baravar oshirilgan)
- `Vf16` joy egallashi: 2.212 B/key
- `Vf16` kiritish unumdorligi: 55.94 M op/s, o‘chirish unumdorligi: 99.08 M op/s
- `Vf16` yagona nuqta so‘rovi: vektor 488.95 M op/s, skalyar 144.43 M op/s (tezlik 3.39 baravar oshirilgan)
- `Vf16` to‘plamli so‘rov: vektor 530.92 M op/s, skalyar 171.24 M op/s (tezlik 3.10 baravar oshirilgan)
