## Ytelsesvurdering

Testmiljøet er Apple M2 Max. Målinger utført med `bench`-konfigurasjonsfilen (optimalisert for full lenking) viste at vektor- og skalarresultatene var fullstendig identiske for en prøve på 100 000 nøkler.

- 8-bit-verdier (`bits=8`): 8,2557 bits/nøkkel, ekstra overhead 0,03196, bygging 15,92 ms
- 8-bit enkeltspørring: vektor 162,65 M op/s, skalar 21,64 M op/s (7,52× raskere)
- 8-bit batchspørring: vektor 184,05 M op/s, skalar 21,96 M op/s (8,38× raskere)
- 32-bit-verdier (`bits=32`): 32,6283 bits/nøkkel, ekstra overhead 0,01964, bygging 10,83 ms
- 32-bit enkeltspørring: vektor 67,66 M op/s, skalar 20,95 M op/s (3,23× raskere)
- 32-bit batchspørring: vektor 85,45 M op/s, skalar 20,69 M op/s (4,13× raskere)
