## Prestasjonstest

Testmiljøet var Apple M2 Max, med `bench`-konfigurasjonsfil (optimalisert ved full lenking). For eit utval på hundre tusen nøklar var vektor- og skalarrresultata heilt identiske.

- 8-bitars verdiar (`bits=8`): 8.2557 bits/key, ekstra overhead 0.03196, konstruksjon 15.92 ms
- Einpunktsførespurnad med 8-bitars verdiar: vektor 162.65 M op/s, skalar 21.64 M op/s (7.52 gonger raskare)
- Batchførespurnad med 8-bitars verdiar: vektor 184.05 M op/s, skalar 21.96 M op/s (8.38 gonger raskare)
- 32-bitars verdiar (`bits=32`): 32.6283 bits/key, ekstra overhead 0.01964, konstruksjon 10.83 ms
- Einpunktsførespurnad med 32-bitars verdiar: vektor 67.66 M op/s, skalar 20.95 M op/s (3.23 gonger raskare)
- Batchførespurnad med 32-bitars verdiar: vektor 85.45 M op/s, skalar 20.69 M op/s (4.13 gonger raskare)
