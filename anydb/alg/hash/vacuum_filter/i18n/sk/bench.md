## Testovanie výkonu

Testovacie prostredie je Apple M2 Max, merané s konfiguračným súborom `bench` (optimalizácia pri zapnutom úplnom prepojení), zaťaženie 0,9042; všetky operácie vloženia aj odstránenia prebehli bez straty, výsledky vektorových aj skalárnych operácií sú konzistentné.

- Priestorová náročnosť `Vf8`: 1,106 B/kľúč (približne 8,85 bitu/kľúč)
- Priepustnosť vloženia `Vf8`: 57,27 M operácií/s, priepustnosť odstránenia: 99,28 M operácií/s
- Jednotlivý dopyt `Vf8`: vektor 533,10 M operácií/s, skalár 186,83 M operácií/s (zrýchlenie 2,85-krát)
- Hromadný dopyt `Vf8`: vektor 593,25 M operácií/s, skalár 209,03 M operácií/s (zrýchlenie 2,84-krát)
- Priestorová náročnosť `Vf16`: 2,212 B/kľúč
- Priepustnosť vloženia `Vf16`: 55,94 M operácií/s, priepustnosť odstránenia: 99,08 M operácií/s
- Jednotlivý dopyt `Vf16`: vektor 488,95 M operácií/s, skalár 144,43 M operácií/s (zrýchlenie 3,39-krát)
- Hromadný dopyt `Vf16`: vektor 530,92 M operácií/s, skalár 171,24 M operácií/s (zrýchlenie 3,10-krát)
