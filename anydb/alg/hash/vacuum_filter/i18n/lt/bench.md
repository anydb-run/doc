## Našumo vertinimas

Vertinimo aplinka – Apple M2 Max, naudojant `bench` konfigūracijos failą (optimizacija su įjungtu visišku susiejimu), atlikus realius matavimus. Apkrovos koeficientas – 0.9042; visi įterpimai ir šalinimai atlikti be duomenų praradimo, o vektoriniai ir skaliariniai rezultatai sutapo.

- `Vf8` užimama vieta: 1.106 B/key (maždaug 8.85 bits/key)
- `Vf8` įterpimo pralaidumas: 57.27 M op/s, šalinimo pralaidumas: 99.28 M op/s
- `Vf8` vieno elemento užklausa: vektorinė 533.10 M op/s, skaliarinė 186.83 M op/s (pagreitis 2.85 karto)
- `Vf8` partinė užklausa: vektorinė 593.25 M op/s, skaliarinė 209.03 M op/s (pagreitis 2.84 karto)
- `Vf16` užimama vieta: 2.212 B/key
- `Vf16` įterpimo pralaidumas: 55.94 M op/s, šalinimo pralaidumas: 99.08 M op/s
- `Vf16` vieno elemento užklausa: vektorinė 488.95 M op/s, skaliarinė 144.43 M op/s (pagreitis 3.39 karto)
- `Vf16` partinė užklausa: vektorinė 530.92 M op/s, skaliarinė 171.24 M op/s (pagreitis 3.10 karto)
