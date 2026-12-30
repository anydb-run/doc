## Testování výkonu

Testovací prostředí: Apple M2 Max. Měření proběhlo pomocí konfiguračního souboru `bench` (optimalizace při zapnutém úplném propojování); všechny cesty prošly ověřením shody otisků deterministických výsledků.

- Původní velikost vzorku: 338583 B
- Velikost po kódování: 78088 B (poměr komprese 0,231, zmenšení přibližně 4,33×)
- Velikost serializované tabulky symbolů: 1885 B
- Doba trénování tabulky symbolů: 1,574 ms
- Průtok komprese: 573,0 MB/s
- Průtok dekomprese (vektorová cesta): 1532,9 MB/s
- Průtok dekomprese (skalární cesta): 1210,6 MB/s (vektorové zrychlení 1,27×)
