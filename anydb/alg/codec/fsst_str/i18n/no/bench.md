## Ytelsesmåling

Måleplattformen er Apple M2 Max, ved bruk av `bench`-konfigurasjonsfil (optimalisert når full lenking er aktivert). Alle stier er verifisert mot deterministiske resultater med identiske fingeravtrykk.

- Opprinnelig samplestørrelse: 338583 B
- Størrelse etter koding: 78088 B (komprimeringsforhold 0,231, omtrent 4,33 ganger mindre)
- Størrelse på serialisert symboltabell: 1885 B
- Tid for trening av symboltabell: 1,574 ms
- Komprimeringsgjennomstrømning: 573,0 MB/s
- Dekodingsgjennomstrømning (vektorsti): 1532,9 MB/s
- Dekodingsgjennomstrømning (skalarsti): 1210,6 MB/s (vektorsti er 1,27 ganger raskere)
