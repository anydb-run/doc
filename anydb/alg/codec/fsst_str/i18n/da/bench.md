## Performanceevaluering

Evalueringen blev udført på en Apple M2 Max med `bench`-konfigurationen (optimering ved fuld linkning aktiveret). Alle stier gennemgik deterministisk resultatvalidering med konsistente fingeraftryk.

- Rå samplebytes: 338583 B
- Bytes efter kodning: 78088 B (komprimeringsforhold 0,231, ca. 4,33 gange mindre)
- Størrelse på serialiseret symboltabel: 1885 B
- Tid til træning af symboltabel: 1,574 ms
- Komprimeringsgennemstrømning: 573,0 MB/s
- Dekomprimeringsgennemstrømning (vektorsti): 1532,9 MB/s
- Dekomprimeringsgennemstrømning (skalarsti): 1210,6 MB/s (vektoracceleration 1,27 gange)
