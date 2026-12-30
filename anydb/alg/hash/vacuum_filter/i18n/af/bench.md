## Prestasie-evaluering

Die toetse is uitgevoer op ’n Apple M2 Max met die `bench`-konfigurasie (geoptimaliseer wanneer volledige skakeling aangeskakel is), met ’n belastinggraad van 0.9042. Geen invoeg- of verwyderingsoperasies het verloor geraak nie, en die vektor- en skalêre resultate was identies.

- `Vf8` ruimtebeslag: 1.106 B/sleutel (ongeveer 8.85 bits/sleutel)
- `Vf8` invoegdeurset: 57.27 M op/s; verwyderingsdeurset: 99.28 M op/s
- `Vf8` enkelpuntsoektog: vektor 533.10 M op/s, skalêr 186.83 M op/s (2.85× versnelling)
- `Vf8` batchsoektog: vektor 593.25 M op/s, skalêr 209.03 M op/s (2.84× versnelling)
- `Vf16` ruimtebeslag: 2.212 B/sleutel
- `Vf16` invoegdeurset: 55.94 M op/s; verwyderingsdeurset: 99.08 M op/s
- `Vf16` enkelpuntsoektog: vektor 488.95 M op/s, skalêr 144.43 M op/s (3.39× versnelling)
- `Vf16` batchsoektog: vektor 530.92 M op/s, skalêr 171.24 M op/s (3.10× versnelling)
