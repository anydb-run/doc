## Avaluació del rendiment

L'entorn d'avaluació és un Apple M2 Max, amb proves reals mitjançant el fitxer de configuració `bench` (amb optimització activada per a l'enllaç complet); en una mostra de cent mil tecles, els resultats vectorials i escalars són totalment coincidents.

- Valors de 8 bits (`bits=8`): 8.2557 bits/key, sobrecàrrega addicional 0.03196, construcció en 15.92 ms
- Consultes puntuals amb valors de 8 bits: vector 162.65 M op/s, escalar 21.64 M op/s (acceleració de 7.52 vegades)
- Consultes per lots amb valors de 8 bits: vector 184.05 M op/s, escalar 21.96 M op/s (acceleració de 8.38 vegades)
- Valors de 32 bits (`bits=32`): 32.6283 bits/key, sobrecàrrega addicional 0.01964, construcció en 10.83 ms
- Consultes puntuals amb valors de 32 bits: vector 67.66 M op/s, escalar 20.95 M op/s (acceleració de 3.23 vegades)
- Consultes per lots amb valors de 32 bits: vector 85.45 M op/s, escalar 20.69 M op/s (acceleració de 4.13 vegades)
