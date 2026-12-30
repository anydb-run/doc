## Suorituskykyarvostelu

Ympäristönä käytettiin Apple M2 Maxia ja `bench`-määritystiedostoa (optimoitu täydellisen linkkauksen kanssa). Satatuhannen avaimen otoksessa vektorin ja skalaarin tulokset olivat täysin identtiset.

- 8-bittiset arvot (`bits=8`): 8,2557 bittiä/avain, lisäkuormitus 0,03196, rakentaminen 15,92 ms
- 8-bittisten arvojen yksittäishaku: vektori 162,65 M op/s, skalaari 21,64 M op/s (7,52-kertainen nopeutus)
- 8-bittisten arvojen erähaku: vektori 184,05 M op/s, skalaari 21,96 M op/s (8,38-kertainen nopeutus)
- 32-bittiset arvot (`bits=32`): 32,6283 bittiä/avain, lisäkuormitus 0,01964, rakentaminen 10,83 ms
- 32-bittisten arvojen yksittäishaku: vektori 67,66 M op/s, skalaari 20,95 M op/s (3,23-kertainen nopeutus)
- 32-bittisten arvojen erähaku: vektori 85,45 M op/s, skalaari 20,69 M op/s (4,13-kertainen nopeutus)
