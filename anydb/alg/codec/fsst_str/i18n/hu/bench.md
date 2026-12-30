## Teljesítményértékelés

A tesztelési környezet Apple M2 Max, a mérés a `bench` konfigurációs fájllal (teljes linkelés bekapcsolásával végzett optimalizálással) történt; az összes elérési út determinisztikus eredményellenőrzésénél egyező ujjlenyomatot adott.

- Eredeti minta mérete: 338583 B
- Kódolt méret: 78088 B (kompressziós arány: 0,231, kb. 4,33-szoros csökkentés)
- Sorozatos szimbólumtábla mérete: 1885 B
- A szimbólumtábla betanításának időigénye: 1,574 ms
- Kompressziós átviteli sebesség: 573,0 MB/s
- Dekompressziós vektoros elérési út: 1532,9 MB/s
- Dekompressziós skaláris elérési út: 1210,6 MB/s (vektoros gyorsítás: 1,27-szeres)
