## Testy wydajności

Środowisko testowe: Apple M2 Max, testy z plikiem konfiguracyjnym `bench` (optymalizacja przy pełnym łączeniu); obciążenie 0,9042; wszystkie operacje wstawiania i usuwania zakończyły się bez utraty danych, wyniki wektorowe i skalarne są zgodne.

- `Vf8` – zużycie pamięci: 1,106 B/klucz (ok. 8,85 bita/klucz)
- `Vf8` – przepustowość wstawiania: 57,27 M operacji/s, przepustowość usuwania: 99,28 M operacji/s
- `Vf8` – zapytania pojedyncze: wektorowe 533,10 M operacji/s, skalarne 186,83 M operacji/s (przyspieszenie 2,85-krotne)
- `Vf8` – zapytania wsadowe: wektorowe 593,25 M operacji/s, skalarne 209,03 M operacji/s (przyspieszenie 2,84-krotne)
- `Vf16` – zużycie pamięci: 2,212 B/klucz
- `Vf16` – przepustowość wstawiania: 55,94 M operacji/s, przepustowość usuwania: 99,08 M operacji/s
- `Vf16` – zapytania pojedyncze: wektorowe 488,95 M operacji/s, skalarne 144,43 M operacji/s (przyspieszenie 3,39-krotne)
- `Vf16` – zapytania wsadowe: wektorowe 530,92 M operacji/s, skalarne 171,24 M operacji/s (przyspieszenie 3,10-krotne)
