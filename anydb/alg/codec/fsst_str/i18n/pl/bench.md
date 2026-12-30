## Testy wydajności

Środowisko testowe: Apple M2 Max. Testy wykonano z profilem konfiguracyjnym `bench` (optymalizacja przy pełnym linkowaniu). Wszystkie ścieżki przeszły weryfikację spójności odcisków deterministycznych wyników.

- Rozmiar oryginalnej próbki: 338583 B
- Rozmiar po zakodowaniu: 78088 B (współczynnik kompresji 0,231, zmniejszenie ok. 4,33×)
- Rozmiar zserializowanej tabeli symboli: 1885 B
- Czas trenowania tabeli symboli: 1,574 ms
- Przepustowość kompresji: 573,0 MB/s
- Ścieżka dekompresji wektorowej: 1532,9 MB/s
- Ścieżka dekompresji skalarnej: 1210,6 MB/s (przyspieszenie wektorowe 1,27×)
