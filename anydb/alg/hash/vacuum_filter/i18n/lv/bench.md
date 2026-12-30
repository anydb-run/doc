## Veiktspējas novērtējums

Novērtēšanas vide: Apple M2 Max, izmantojot `bench` konfigurācijas failu (optimizācija, ieslēdzot pilno saistīšanu); slodzes koeficients 0.9042; visi ievietošanas un dzēšanas darījumi izpildīti bez datu zudumiem, un vektoru un skaitlisko rezultātu vērtības sakrīt.

- `Vf8` Aizņemtā atmiņas vieta: 1.106 B/key (aptuveni 8.85 bits/key)
- `Vf8` Ievietošanas caurlaide: 57.27 M op/s, dzēšanas caurlaide: 99.28 M op/s
- `Vf8` Viena punkta meklēšana: vektors 533.10 M op/s, skaitlis 186.83 M op/s (paātrinājums 2.85 reižu)
- `Vf8` Partiju meklēšana: vektors 593.25 M op/s, skaitlis 209.03 M op/s (paātrinājums 2.84 reižu)
- `Vf16` Aizņemtā atmiņas vieta: 2.212 B/key
- `Vf16` Ievietošanas caurlaide: 55.94 M op/s, dzēšanas caurlaide: 99.08 M op/s
- `Vf16` Viena punkta meklēšana: vektors 488.95 M op/s, skaitlis 144.43 M op/s (paātrinājums 3.39 reižu)
- `Vf16` Partiju meklēšana: vektors 530.92 M op/s, skaitlis 171.24 M op/s (paātrinājums 3.10 reižu)
