## Avaluació del rendiment

L'entorn d'avaluació és un Apple M2 Max, amb proves reals mitjançant el fitxer de configuració `bench` (amb optimització activada per a l'enllaç complet); tots els camins han superat la verificació de resultats deterministes, amb empremtes digitals coincidents.

- Mida original de les mostres en bytes: 338583 B
- Mida després de la codificació en bytes: 78088 B (taxa de compressió 0,231, aproximadament 4,33 vegades més petita)
- Mida de la taula de símbols serialitzada: 1885 B
- Temps d'entrenament de la taula de símbols: 1,574 ms
- Taxa de transferència de compressió: 573,0 MB/s
- Camí de descompressió vectorial: 1532,9 MB/s
- Camí de descompressió escalar: 1210,6 MB/s (acceleració vectorial de 1,27 vegades)
