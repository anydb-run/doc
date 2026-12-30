## Jõudluse hindamine

Hindamiskeskkonnaks oli Apple M2 Max, mõõtmised tehti `bench`-konfiguratsiooniga (optimeeritud täieliku linkimise korral). Kõik teed läbisid deterministlike tulemuste sõrmejälje kooskõlakontrolli.

- Algsed baidid: 338583 B
- Kodeeritud baidid: 78088 B (kompressioonisuhe 0.231, ligikaudu 4.33 korda väiksem)
- Seerialiseeritud sümbooltabeli suurus: 1885 B
- Sümbooltabeli õppimise aeg: 1.574 ms
- Kompressiooni läbilaskevõime: 573.0 MB/s
- Dekompressiooni vektoritee: 1532.9 MB/s
- Dekompressiooni skalaartee: 1210.6 MB/s (vektorite kiirendus 1.27 korda)
