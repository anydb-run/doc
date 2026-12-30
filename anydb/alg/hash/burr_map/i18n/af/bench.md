## Prestasietoetsing

Die toetsomgewing is Apple M2 Max, met die `bench`-konfiguurasie (optimalisering by volledige skakeling) vir werklike meetings; onder 'n steekproef van honderdduisend sleutels is al die vektor- en skalêre resultate identies.

- 8-biswaarde (`bits=8`): 8.2557 bits/sleutel, bykomende oorhead 0.03196, konstruksie 15.92 ms
- 8-biswaarde enkelpuntnavraag: vektor 162.65 M op/s, skalêr 21.64 M op/s (versnelling 7.52 keer)
- 8-biswaarde stapelnavraag: vektor 184.05 M op/s, skalêr 21.96 M op/s (versnelling 8.38 keer)
- 32-biswaarde (`bits=32`): 32.6283 bits/sleutel, bykomende oorhead 0.01964, konstruksie 10.83 ms
- 32-biswaarde enkelpuntnavraag: vektor 67.66 M op/s, skalêr 20.95 M op/s (versnelling 3.23 keer)
- 32-biswaarde stapelnavraag: vektor 85.45 M op/s, skalêr 20.69 M op/s (versnelling 4.13 keer)
