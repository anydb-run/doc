## Teljesítményteszt

A tesztelt környezet Apple M2 Max, a `bench` konfigurációs fájllal（teljes kapcsolódás esetén optimalizálva）mérve, százezer kulcsos mintánál a vektors és skalárs eredmények mind megegyeztek.

- 8 bites értékek（`bits=8`）: 8.2557 bites/kulcs, túlköltség 0.03196, build 15.92 ms
- 8 bites pontkérdezés: vektor 162.65 M op/s, skalár 21.64 M op/s（gyorsítás 7.52-szer）
- 8 bites tömegkérdezés: vektor 184.05 M op/s, skalár 21.96 M op/s（gyorsítás 8.38-szer）
- 32 bites értékek（`bits=32`）: 32.6283 bites/kulcs, túlköltség 0.01964, build 10.83 ms
- 32 bites pontkérdezés: vektor 67.66 M op/s, skalár 20.95 M op/s（gyorsítás 3.23-szer）
- 32 bites tömegkérdezés: vektor 85.45 M op/s, skalár 20.69 M op/s（gyorsítás 4.13-szer）
