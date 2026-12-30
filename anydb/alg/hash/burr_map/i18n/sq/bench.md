## Vlerësimi i performancës

Mjedisi i vlerësimit është Apple M2 Max, i testuar me konfigurimin `bench` (optimizuar me lidhjen e plotë); me mostrë 100,000 çelëse, rezultatet vektoriale dhe skalare u përputhën plotësisht.

- Vlera 8-bit (`bits=8`): 8.2557 bits/key, kosto shtesë 0.03196, ndërtim 15.92 ms
- Kërkim individual për vlera 8-bit: vektor 162.65 M op/s, skalar 21.64 M op/s (nxitje 7.52 herë)
- Kërkim me grup për vlera 8-bit: vektor 184.05 M op/s, skalar 21.96 M op/s (nxitje 8.38 herë)
- Vlera 32-bit (`bits=32`): 32.6283 bits/key, kosto shtesë 0.01964, ndërtim 10.83 ms
- Kërkim individual për vlera 32-bit: vektor 67.66 M op/s, skalar 20.95 M op/s (nxitje 3.23 herë)
- Kërkim me grup për vlera 32-bit: vektor 85.45 M op/s, skalar 20.69 M op/s (nxitje 4.13 herë)
