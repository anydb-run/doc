## Testovanie výkonu

Testovacie prostredie: Apple M2 Max, merané s konfiguračným súborom `bench` (optimalizácia pri zapnutom úplnom prepojení); všetky cesty prešli overením deterministických výsledkov a ich odtlačky sú zhodné.

- Pôvodná veľkosť vzorky: 338583 B
- Veľkosť po kódovaní: 78088 B (pomér kompresie 0,231, približne 4,33-násobné zmenšenie)
- Veľkosť serializovanej tabuľky symbolov: 1885 B
- Čas trénovania tabuľky symbolov: 1,574 ms
- Priepustnosť kompresie: 573,0 MB/s
- Cesta dekompresie s vektorizáciou: 1532,9 MB/s
- Cesta dekompresie so skalárnym spracovaním: 1210,6 MB/s (1,27-násobné zrýchlenie vektorizácie)
