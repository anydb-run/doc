## Prestasjonstest

Testmiljøet var Apple M2 Max, og vi brukte `bench`-konfigurasjonsfila (optimalisert ved full lenking) i praktisk test; belastningsgraden var 0.9042, ingen innsettingar eller slettingar gjekk tapt, og vektor- og skalarresultata var identiske.

- `Vf8`-plassbruk: 1.106 B/nøkkel (om lag 8.85 bitar/nøkkel)
- `Vf8`-innsettingsgjennomstrøyming: 57.27 M op/s, slettingsgjennomstrøyming: 99.28 M op/s
- `Vf8` einpunktsspørring: vektor 533.10 M op/s, skalar 186.83 M op/s (2.85 gonger raskare)
- `Vf8` batchspørring: vektor 593.25 M op/s, skalar 209.03 M op/s (2.84 gonger raskare)
- `Vf16`-plassbruk: 2.212 B/nøkkel
- `Vf16`-innsettingsgjennomstrøyming: 55.94 M op/s, slettingsgjennomstrøyming: 99.08 M op/s
- `Vf16` einpunktsspørring: vektor 488.95 M op/s, skalar 144.43 M op/s (3.39 gonger raskare)
- `Vf16` batchspørring: vektor 530.92 M op/s, skalar 171.24 M op/s (3.10 gonger raskare)
