## Testování výkonu

Testovací prostředí: Apple M2 Max. Měření provedeno s konfiguračním souborem `bench` (optimalizace pro režim úplného propojení), zatížení 0,9042; všechny operace vkládání i odstraňování proběhly bez ztráty dat a výsledky vektorových i skalárních dotazů byly shodné.

- `Vf8` – spotřeba paměti: 1,106 B/key (cca 8,85 bitů/key)
- `Vf8` – propustnost vkládání: 57,27 M op/s, propustnost odstraňování: 99,28 M op/s
- `Vf8` – jednotkový dotaz: vektor 533,10 M op/s, skalár 186,83 M op/s (zrychlení 2,85×)
- `Vf8` – hromadný dotaz: vektor 593,25 M op/s, skalár 209,03 M op/s (zrychlení 2,84×)
- `Vf16` – spotřeba paměti: 2,212 B/key
- `Vf16` – propustnost vkládání: 55,94 M op/s, propustnost odstraňování: 99,08 M op/s
- `Vf16` – jednotkový dotaz: vektor 488,95 M op/s, skalár 144,43 M op/s (zrychlení 3,39×)
- `Vf16` – hromadný dotaz: vektor 530,92 M op/s, skalár 171,24 M op/s (zrychlení 3,10×)
