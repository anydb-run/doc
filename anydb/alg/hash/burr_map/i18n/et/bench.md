## Tootsuse hindamine

Hindamiskeskkonnaks oli Apple M2 Max. `bench` konfiguratsioonifailiga (optimeeritud täieliku linkimise korral) teostatud testides olid saja tuhande võtmega valimi puhul vektor- ja skaalatulemused täielikult kooskõlas.

- 8-bitised väärtused (`bits=8`): 8.2557 bits/key, lisakulu 0.03196, koostamine 15.92 ms
- 8-bitiste väärtuste punktotsing: vektor 162.65 M op/s, skaal 21.64 M op/s (kiirendus 7.52 korda)
- 8-bitiste väärtuste massiotsing: vektor 184.05 M op/s, skaal 21.96 M op/s (kiirendus 8.38 korda)
- 32-bitised väärtused (`bits=32`): 32.6283 bits/key, lisakulu 0.01964, koostamine 10.83 ms
- 32-bitiste väärtuste punktotsing: vektor 67.66 M op/s, skaal 20.95 M op/s (kiirendus 3.23 korda)
- 32-bitiste väärtuste massiotsing: vektor 85.45 M op/s, skaal 20.69 M op/s (kiirendus 4.13 korda)
