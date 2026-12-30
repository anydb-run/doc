## Ydeevnevurdering

Testmiljøet er Apple M2 Max, hvor `bench`-konfigurationen (optimeret ved fuld linkning) er anvendt i faktisk test, og ved en prøve på 100.000 nøgler stemmer alle vektor- og skalarresultater fuldstændigt overens.

- 8-bit-værdier (`bits=8`): 8,2557 bits/nøgle, ekstra overhead 0,03196, opbygning 15,92 ms
- 8-bit-værdier, enkeltspørgsmål: vektor 162,65 M op/s, skalar 21,64 M op/s (7,52x hurtigere)
- 8-bit-værdier, batch-spørgsler: vektor 184,05 M op/s, skalar 21,96 M op/s (8,38x hurtigere)
- 32-bit-værdier (`bits=32`): 32,6283 bits/nøgle, ekstra overhead 0,01964, opbygning 10,83 ms
- 32-bit-værdier, enkeltspørgsmål: vektor 67,66 M op/s, skalar 20,95 M op/s (3,23x hurtigere)
- 32-bit-værdier, batch-spørgsler: vektor 85,45 M op/s, skalar 20,69 M op/s (4,13x hurtigere)
