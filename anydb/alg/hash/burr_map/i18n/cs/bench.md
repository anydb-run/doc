## Hodnocení výkonu

Hodnocení probíhalo na Apple M2 Max s konfiguračním souborem `bench` (optimalizováno pro plné propojování), naměřeno. U vzorku 100 000 klíčů byly výsledky vektorové i skalární metody zcela shodné.

- 8bitové hodnoty (`bits=8`): 8,2557 bitů/klíč, přídavná nákladnost 0,03196, konstrukce 15,92 ms
- 8bitové hodnoty – bodový dotaz: vektor 162,65 M op/s, skalár 21,64 M op/s (zrychlení 7,52×)
- 8bitové hodnoty – hromadný dotaz: vektor 184,05 M op/s, skalár 21,96 M op/s (zrychlení 8,38×)
- 32bitové hodnoty (`bits=32`): 32,6283 bitů/klíč, přídavná nákladnost 0,01964, konstrukce 10,83 ms
- 32bitové hodnoty – bodový dotaz: vektor 67,66 M op/s, skalár 20,95 M op/s (zrychlení 3,23×)
- 32bitové hodnoty – hromadný dotaz: vektor 85,45 M op/s, skalár 20,69 M op/s (zrychlení 4,13×)
