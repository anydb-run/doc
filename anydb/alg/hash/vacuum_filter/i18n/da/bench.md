## Performanceevaluering

Testmiljøet er Apple M2 Max. Målinger udført med `bench`-konfigurationen (optimeret med fuld linkning aktiv). Belastning: 0,9042. Alle indsætninger og sletninger uden tab, og vektor- og skalarresultater er identiske.

- `Vf8` pladsforbrug: 1,106 B/nøgle (ca. 8,85 bit/nøgle)
- `Vf8` indsætningsrate: 57,27 M op/s, sletningsrate: 99,28 M op/s
- `Vf8` enkeltspørgning: vektor 533,10 M op/s, skalar 186,83 M op/s (2,85 gange hurtigere)
- `Vf8` batchspørgning: vektor 593,25 M op/s, skalar 209,03 M op/s (2,84 gange hurtigere)
- `Vf16` pladsforbrug: 2,212 B/nøgle
- `Vf16` indsætningsrate: 55,94 M op/s, sletningsrate: 99,08 M op/s
- `Vf16` enkeltspørgning: vektor 488,95 M op/s, skalar 144,43 M op/s (3,39 gange hurtigere)
- `Vf16` batchspørgning: vektor 530,92 M op/s, skalar 171,24 M op/s (3,10 gange hurtigere)
