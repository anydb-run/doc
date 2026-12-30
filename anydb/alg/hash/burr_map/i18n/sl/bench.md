## Testiranje zmogljivosti

Testno okolje: Apple M2 Max, uporabljen je konfiguracijski profil `bench` (optimiziran za celovito povezovanje). Meritve so izvedene na vzorcu sto tisoč ključev – vektorski in skalarni rezultati so bili povsem skladni.

- 8-bitne vrednosti (`bits=8`): 8,2557 bitov/ključ, dodatni strošek 0,03196, gradnja 15,92 ms
- 8-bitne vrednosti – poizvedba enega ključa: vektorska 162,65 M op/s, skalarne 21,64 M op/s (pospešitev 7,52-krat)
- 8-bitne vrednosti – množično iskanje: vektor 184,05 M op/s, skalar 21,96 M op/s (8,38-kratno pospešitev)
- 32-bitne vrednosti (`bits=32`): 32,6283 bita/ključ, dodatna poraba 0,01964, izdelava 10,83 ms
- 32-bitne vrednosti – iskanje posameznega elementa: vektor 67,66 M op/s, skalar 20,95 M op/s (3,23-kratno pospešitev)
- 32-bitne vrednosti – množično iskanje: vektor 85,45 M op/s, skalar 20,69 M op/s (4,13-kratno pospešitev)
