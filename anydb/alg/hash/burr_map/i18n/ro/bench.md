## Evaluarea performanței

Mediul de evaluare: Apple M2 Max, testat cu fișierul de configurare `bench` (optimizare cu legare completă activată); pe un eșantion de o sută de mii de chei, rezultatele vectoriale și scalare sunt complet identice.

- Valori pe 8 biți (`bits=8`): 8,2557 biți/cheie, overhead suplimentar 0,03196, construcție 15,92 ms
- Căutare punctuală pentru valori pe 8 biți: vector 162,65 M op/s, scalar 21,64 M op/s (accelerație de 7,52 ori)
- Căutare în lot pentru valori pe 8 biți: vector 184,05 M op/s, scalar 21,96 M op/s (accelerație de 8,38 ori)
- Valori pe 32 de biți (`bits=32`): 32,6283 biți/cheie, overhead suplimentar 0,01964, construcție 10,83 ms
- Căutare punctuală pentru valori pe 32 de biți: vector 67,66 M op/s, scalar 20,95 M op/s (accelerație de 3,23 ori)
- Căutare în lot pentru valori pe 32 de biți: vector 85,45 M op/s, scalar 20,69 M op/s (accelerație de 4,13 ori)
