## Pomiar wydajności

Środowisko pomiarowe: Apple M2 Max; mierząc przy użyciu profilu `bench` (optymalizacja przy pełnym łączeniu) na próbce 100 000 kluczy, uzyskano pełną zgodność wyników wektorowych i skalaranych.

- Wartości 8-bitowe (`bits=8`): 8,2557 bity/klucz, dodatkowy narzut 0,03196, budowanie 15,92 ms
- Zapytanie punktowe dla wartości 8-bitowych: wektor 162,65 M op/s, skalar 21,64 M op/s (przyspieszenie 7,52×)
- Zapytanie wsadowe dla wartości 8-bitowych: wektor 184,05 M op/s, skalar 21,96 M op/s (przyspieszenie 8,38×)
- Wartości 32-bitowe (`bits=32`): 32,6283 bity/klucz, dodatkowy narzut 0,01964, budowanie 10,83 ms
- Zapytanie punktowe dla wartości 32-bitowych: wektor 67,66 M op/s, skalar 20,95 M op/s (przyspieszenie 3,23×)
- Zapytanie wsadowe dla wartości 32-bitowych: wektor 85,45 M op/s, skalar 20,69 M op/s (przyspieszenie 4,13×)
