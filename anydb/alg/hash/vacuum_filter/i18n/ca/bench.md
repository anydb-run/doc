## Avaluació de rendiment

L'entorn d'avaluació és un Apple M2 Max, amb el fitxer de configuració `bench` (optimitzat quan s'activa l'enllaç complet) en proves reals; la taxa de càrrega és de 0.9042, cap inserció ni esborrament va ser perdut, i els resultats vectorials i escalars coincideixen.

- Espai ocupat per `Vf8`: 1.106 B/key (aproximadament 8.85 bits/key)
- Rendiment d'inserció de `Vf8`: 57.27 M op/s; rendiment d'esborrament: 99.28 M op/s
- Consultes puntuals de `Vf8`: vectorials 533.10 M op/s, escalars 186.83 M op/s (acceleració de 2.85 vegades)
- Consultes per lots de `Vf8`: vectorials 593.25 M op/s, escalars 209.03 M op/s (acceleració de 2.84 vegades)
- Espai ocupat per `Vf16`: 2.212 B/key
- Rendiment d'inserció de `Vf16`: 55.94 M op/s; rendiment d'esborrament: 99.08 M op/s
- Consultes puntuals de `Vf16`: vectorials 488.95 M op/s, escalars 144.43 M op/s (acceleració de 3.39 vegades)
- Consultes per lots de `Vf16`: vectorials 530.92 M op/s, escalars 171.24 M op/s (acceleració de 3.10 vegades)
