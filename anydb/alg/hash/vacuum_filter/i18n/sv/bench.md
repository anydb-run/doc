## Prestandatestning

Testmiljön är Apple M2 Max. Mätningar utfördes med `bench`-konfigurationen (optimerad vid fullständig länkning). Belastningsgrad 0,9042. Alla insättningar och raderingar utan förluster, och vektor- samt skaläresultat stämmer överens.

- `Vf8` utrymmesanvändning: 1,106 B/nyckel (ca 8,85 bitar/nyckel)
- `Vf8` insättningsgenomsättning: 57,27 M op/s, raderingsgenomsättning: 99,28 M op/s
- `Vf8` enskild punktfråga: vektor 533,10 M op/s, skalär 186,83 M op/s (2,85 gånger snabbare)
- `Vf8` batchfråga: vektor 593,25 M op/s, skalär 209,03 M op/s (2,84 gånger snabbare)
- `Vf16` utrymmesanvändning: 2,212 B/nyckel
- `Vf16` insättningsgenomsättning: 55,94 M op/s, raderingsgenomsättning: 99,08 M op/s
- `Vf16` enskild punktfråga: vektor 488,95 M op/s, skalär 144,43 M op/s (3,39 gånger snabbare)
- `Vf16` batchfråga: vektor 530,92 M op/s, skalär 171,24 M op/s (3,10 gånger snabbare)
