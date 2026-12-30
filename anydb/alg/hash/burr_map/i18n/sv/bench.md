## Prestandaomvärdering

Testmiljön är Apple M2 Max. Med `bench`-profilen (optimerad för fullständig länkning) visade vektor- och skalära resultat fullständig överensstämmelse vid 100 000 nycklar.

- 8-bitarsvärden (`bits=8`): 8.2557 bits/nyckel, tilläggskostnad 0.03196, byggning 15.92 ms
- Punktfråga för 8-bitarsvärden: vektor 162.65 M op/s, skalär 21.64 M op/s (7.52 ggr snabbare)
- Batchfråga för 8-bitarsvärden: vektor 184.05 M op/s, skalär 21.96 M op/s (8.38 ggr snabbare)
- 32-bitarsvärden (`bits=32`): 32.6283 bits/nyckel, tilläggskostnad 0.01964, byggning 10.83 ms
- Punktfråga för 32-bitarsvärden: vektor 67.66 M op/s, skalär 20.95 M op/s (3.23 ggr snabbare)
- Batchfråga för 32-bitarsvärden: vektor 85.45 M op/s, skalär 20.69 M op/s (4.13 ggr snabbare)
