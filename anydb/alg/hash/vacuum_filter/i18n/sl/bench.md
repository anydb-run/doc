## Ocenjevanje zmogljivosti

Ocenjevalno okolje je Apple M2 Max; meritve so bile izvedene s konfiguracijsko datoteko `bench` (z optimizacijo ob vklopu polnega povezovanja), obremenitev 0,9042; pri vseh vstavljanjih in brisanjih ni bilo izgub, rezultati vektorjev in skalarjev pa so bili skladni.

- Prostorska poraba `Vf8`: 1,106 B/ključ (približno 8,85 bitov/ključ)
- Prepustnost vstavljanja `Vf8`: 57,27 M operacij/s, prepustnost brisanja: 99,28 M operacij/s
- Poizvedba za en element z `Vf8`: vektorji 533,10 M operacij/s, skalarji 186,83 M operacij/s (pospešitev 2,85×)
- Masovna poizvedba z `Vf8`: vektorji 593,25 M operacij/s, skalarji 209,03 M operacij/s (pospešitev 2,84×)
- Prostorska poraba `Vf16`: 2,212 B/ključ
- Prepustnost vstavljanja `Vf16`: 55,94 M operacij/s, prepustnost brisanja: 99,08 M operacij/s
- Poizvedba za en element z `Vf16`: vektorji 488,95 M operacij/s, skalarji 144,43 M operacij/s (pospešitev 3,39×)
- Masovna poizvedba z `Vf16`: vektorji 530,92 M operacij/s, skalarji 171,24 M operacij/s (pospešitev 3,10×)
