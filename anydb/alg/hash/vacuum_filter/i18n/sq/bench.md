## Vlerësimi i performancës

Mjedisi i vlerësimit është Apple M2 Max, i testuar me konfigurimin `bench` (optimizim me lidhje të plotë), me shkallë ngarkese 0.9042; të gjitha futjet dhe fshirjet pa humbje, dhe rezultatet vektoriale dhe skalarë ishin të njëjta.

- Përdorimi i hapësirës së `Vf8`: 1.106 B/çelës (rreth 8.85 bitë/çelës)
- Përpunimi i futjeve të `Vf8`: 57.27 M op/s; përpunimi i fshirjeve: 99.28 M op/s
- Kërkim me një pikë i `Vf8`: vektorial 533.10 M op/s, skalar 186.83 M op/s (përshpejtim 2.85-fish)
- Kërkim në grupe i `Vf8`: vektorial 593.25 M op/s, skalar 209.03 M op/s (përshpejtim 2.84-fish)
- Përdorimi i hapësirës së `Vf16`: 2.212 B/çelës
- Përpunimi i futjeve të `Vf16`: 55.94 M op/s; përpunimi i fshirjeve: 99.08 M op/s
- Kërkim me një pikë i `Vf16`: vektorial 488.95 M op/s, skalar 144.43 M op/s (përshpejtim 3.39-fish)
- Kërkim në grupe i `Vf16`: vektorial 530.92 M op/s, skalar 171.24 M op/s (përshpejtim 3.10-fish)
