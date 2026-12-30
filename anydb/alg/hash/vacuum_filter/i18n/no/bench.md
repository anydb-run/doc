## Ytelsesmåling

Testmiljøet er Apple M2 Max, med `bench`-konfigurasjonsfilen (optimalisert når full lenking er aktivert). Målt belastning 0,9042; alle innsettinger og slettinger fullførte uten tap, og vektor- og skalarresultatene var identiske.

- `Vf8`-plassbruk: 1,106 B/nøkkel (ca. 8,85 bit/nøkkel)
- `Vf8`-innsettingsgjennomstrømning: 57,27 M op/s, slettingsgjennomstrømning: 99,28 M op/s
- `Vf8`-enkelpunktsforespørsler: vektor 533,10 M op/s, skalar 186,83 M op/s (2,85× raskere)
- `Vf8`-batchforespørsler: vektor 593,25 M op/s, skalar 209,03 M op/s (2,84× raskere)
- `Vf16`-plassbruk: 2,212 B/nøkkel
- `Vf16`-innsettingsgjennomstrømning: 55,94 M op/s, slettingsgjennomstrømning: 99,08 M op/s
- `Vf16`-enkelpunktsforespørsler: vektor 488,95 M op/s, skalar 144,43 M op/s (3,39× raskere)
- `Vf16`-batchforespørsler: vektor 530,92 M op/s, skalar 171,24 M op/s (3,10× raskere)
