## Procjena performansi

Okruženje za procjenu: Apple M2 Max, konfiguracijska datoteka `bench` (optimizirano pri potpunom povezivanju). Koeficijent opterećenja 0.9042; sva umetanja i brisanja provedena su bez gubitka zapisa, a rezultati vektora i skalarne vrijednosti usklađeni su.

- `Vf8` zauzimanje prostora: 1.106 B/ključ (otprilike 8.85 bita/ključ)
- `Vf8` propusnost umetanja: 57.27 M operacija/s, propusnost brisanja: 99.28 M operacija/s
- `Vf8` pojedinačni upit: vektor 533.10 M operacija/s, skalar 186.83 M operacija/s (ubrzanje 2.85 puta)
- `Vf8` grupni upit: vektor 593.25 M operacija/s, skalar 209.03 M operacija/s (ubrzanje 2.84 puta)
- `Vf16` zauzimanje prostora: 2.212 B/ključ
- `Vf16` propusnost umetanja: 55.94 M operacija/s, propusnost brisanja: 99.08 M operacija/s
- `Vf16` pojedinačni upit: vektor 488.95 M operacija/s, skalar 144.43 M operacija/s (ubrzanje 3.39 puta)
- `Vf16` grupni upit: vektor 530.92 M operacija/s, skalar 171.24 M operacija/s (ubrzanje 3.10 puta)
