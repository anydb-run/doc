## Suorituskykyarvostelu

Arvosteluympäristönä käytettiin Apple M2 Maxia, ja testissä hyödynnettiin `bench`-määritystiedostoa (optimoitu täydellisen linkkauksen kanssa). Mittaukset tehtiin kuormitustasolla 0,9042; kaikissa lisäyksissä ja poistoissa tietoa ei menetetty, ja vektorin sekä skalaarin tulokset olivat samat.

- `Vf8`-tilankäyttö: 1,106 B/avain (noin 8,85 bittiä/avain)
- `Vf8`-lisäyspäästymäärä: 57,27 M op/s, poistopäästymäärä: 99,28 M op/s
- `Vf8`-yksittäishaku: vektori 533,10 M op/s, skalaari 186,83 M op/s (2,85-kertainen nopeutus)
- `Vf8`-erähaku: vektori 593,25 M op/s, skalaari 209,03 M op/s (2,84-kertainen nopeutus)
- `Vf16`-tilankäyttö: 2,212 B/avain
- `Vf16`-lisäyspäästymäärä: 55,94 M op/s, poistopäästymäärä: 99,08 M op/s
- `Vf16`-yksittäishaku: vektori 488,95 M op/s, skalaari 144,43 M op/s (3,39-kertainen nopeutus)
- `Vf16`-erähaku: vektori 530,92 M op/s, skalaari 171,24 M op/s (3,10-kertainen nopeutus)
