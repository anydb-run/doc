## Evaluarea performanței

Mediul de evaluare este Apple M2 Max, testat cu fișierul de configurare `bench` (cu optimizare activată pentru legarea completă), cu o rată de încărcare de 0,9042; toate operațiile de inserare și ștergere s-au finalizat fără pierderi, iar rezultatele vectoriale și scalare au fost identice.

- `Vf8` Utilizare spațiu: 1,106 B/cheie (aproximativ 8,85 biți/cheie)
- `Vf8` Debit de inserare: 57,27 M op/s, debit de ștergere: 99,28 M op/s
- `Vf8` Interogare unică: vector 533,10 M op/s, scalar 186,83 M op/s (accelerare de 2,85 ori)
- `Vf8` Interogare în lot: vector 593,25 M op/s, scalar 209,03 M op/s (accelerare de 2,84 ori)
- `Vf16` Utilizare spațiu: 2,212 B/cheie
- `Vf16` Debit de inserare: 55,94 M op/s, debit de ștergere: 99,08 M op/s
- `Vf16` Interogare unică: vector 488,95 M op/s, scalar 144,43 M op/s (accelerare de 3,39 ori)
- `Vf16` Interogare în lot: vector 530,92 M op/s, scalar 171,24 M op/s (accelerare de 3,10 ori)
