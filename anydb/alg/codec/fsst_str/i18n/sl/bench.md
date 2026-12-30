## Ocenjevanje zmogljivosti

Ocenjevalno okolje je Apple M2 Max, meritev je bila izvedena s konfiguracijsko datoteko `bench` (z optimizacijo ob vklopu polnega povezovanja); vse poti so prešle preverjanje s determinističnimi rezultati, prstni odtisi so skladni.

- Izvirna velikost vzorca: 338583 B
- Velikost po kodiranju: 78088 B (razmerje stiskanja 0,231, približno 4,33-krat manjša)
- Velikost serializirane tabele simbolov: 1885 B
- Čas usposabljanja tabele simbolov: 1,574 ms
- Preklopna zmogljivost stiskanja: 573,0 MB/s
- Hitrost dekompresije – vektorska pot: 1532,9 MB/s
- Hitrost dekompresije – skalarna pot: 1210,6 MB/s (vektorska pospešitev 1,27-krat)
