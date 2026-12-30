## Tootsuse hindamine

Hindamiskeskkonnaks oli Apple M2 Max, kasutades `bench`-konfiguratsiooni (optimeeritud täieliku linkimise korral) tehtud praktilistes testides; koormustegur oli 0,9042, üheski sisestuses ega kustutuses ei tekkinud andmekadu ning vektor- ja skaalatulemused olid ühtlased.

- `Vf8` ruumikasutus: 1,106 B/võti (ligikaudu 8,85 bitti/võti)
- `Vf8` sisestusläbipuhang: 57,27 M op/s, kustutusläbipuhang: 99,28 M op/s
- `Vf8` üksikpäring: vektor 533,10 M op/s, skaala 186,83 M op/s (kiirendus 2,85 korda)
- `Vf8` partii­päring: vektor 593,25 M op/s, skaala 209,03 M op/s (kiirendus 2,84 korda)
- `Vf16` ruumikasutus: 2,212 B/võti
- `Vf16` sisestusläbipuhang: 55,94 M op/s, kustutusläbipuhang: 99,08 M op/s
- `Vf16` üksikpäring: vektor 488,95 M op/s, skaala 144,43 M op/s (kiirendus 3,39 korda)
- `Vf16` partii­päring: vektor 530,92 M op/s, skaala 171,24 M op/s (kiirendus 3,10 korda)
