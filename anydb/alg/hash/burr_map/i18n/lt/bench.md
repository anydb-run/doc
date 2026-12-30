## Našumo vertinimas

Vertinimo aplinka – Apple M2 Max, naudojant `bench` konfigūracijos failą (optimizuota, kai įgalintas visiškas susiejimas), faktiškai išbandžius šimto tūkstančių raktų pavyzdį, vektoriški ir skaliariniai rezultatai visiškai sutampa.

- 8 bit reikšmės (`bits=8`): 8,2557 bit/raktis, papildoma sąnauda 0,03196, statymas 15,92 ms
- 8 bit reikšmių punktinė užklausa: vektorinė 162,65 M op/s, skalinė 21,64 M op/s (7,52 karto pagreitis)
- 8 bit reikšmių masinė užklausa: vektorinė 184,05 M op/s, skalinė 21,96 M op/s (8,38 karto pagreitis)
- 32 bit reikšmės (`bits=32`): 32,6283 bit/raktis, papildoma sąnauda 0,01964, statymas 10,83 ms
- 32 bit reikšmių punktinė užklausa: vektorinė 67,66 M op/s, skalinė 20,95 M op/s (3,23 karto pagreitis)
- 32 bit reikšmių masinė užklausa: vektorinė 85,45 M op/s, skalinė 20,69 M op/s (4,13 karto pagreitis)
