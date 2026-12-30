## Prestatie-evaluatie

Testomgeving: Apple M2 Max, gemeten met het `bench`-configuratiebestand (geoptimaliseerd voor volledige symbolkoppeling). Belasting: 0,9042; alle in- en verwijderoperaties zijn zonder verlies uitgevoerd en de vector- en scalaire resultaten zijn identiek.

- `Vf8` geheugengebruik: 1,106 B/key (ca. 8,85 bits/key)
- `Vf8` invoegdoorvoer: 57,27 M op/s, verwijderdoorvoer: 99,28 M op/s
- `Vf8` enkelvoudige query: vector 533,10 M op/s, scalair 186,83 M op/s (2,85× sneller)
- `Vf8` batchquery: vector 593,25 M op/s, scalair 209,03 M op/s (2,84× sneller)
- `Vf16` geheugengebruik: 2,212 B/key
- `Vf16` invoegdoorvoer: 55,94 M op/s, verwijderdoorvoer: 99,08 M op/s
- `Vf16` enkelvoudige query: vector 488,95 M op/s, scalair 144,43 M op/s (3,39× sneller)
- `Vf16` batchquery: vector 530,92 M op/s, scalair 171,24 M op/s (3,10× sneller)
