## Prestandatestning

Testmiljön är Apple M2 Max, med `bench`-konfigurationen (optimerad vid fullständig länkning). Alla sökvägar verifierades via deterministiska resultat med identiska fingeravtryck.

- Rådatastorlek: 338583 B
- Storlek efter kodning: 78088 B (komprimeringsförhållande 0,231, ca 4,33 ggr mindre)
- Storlek på serialiserad symboltabell: 1885 B
- Tid för symboltabellsträning: 1,574 ms
- Komprimeringsgenomströmning: 573,0 MB/s
- Avkomprimeringsgenomströmning, vektorsökväg: 1532,9 MB/s
- Avkomprimeringsgenomströmning, skalarsökväg: 1210,6 MB/s (vektoracceleration: 1,27 ggr)
