## Teljesítményértékelés

A tesztelt környezet Apple M2 Max; a méréseket a `bench` konfigurációs fájllal (a teljes linkelés engedélyezésekor optimalizálva) végeztük, a terhelési arány 0,9042, minden beszúrási és törlési művelet elvesztés nélkül lezajlott, a vektoros és a skaláris eredmények pedig megegyeztek.

- A `Vf8` tárhelyigénye: 1,106 B/kulcs (kb. 8,85 bit/kulcs)
- A `Vf8` beszúrási áteresztőképessége: 57,27 M művelet/s, törlési áteresztőképessége: 99,28 M művelet/s
- A `Vf8` egyedi lekérdezése: vektoros 533,10 M művelet/s, skaláris 186,83 M művelet/s (2,85-szörös gyorsulás)
- A `Vf8` kötegelt lekérdezése: vektoros 593,25 M művelet/s, skaláris 209,03 M művelet/s (2,84-szeres gyorsulás)
- A `Vf16` tárhelyigénye: 2,212 B/kulcs
- A `Vf16` beszúrási áteresztőképessége: 55,94 M művelet/s, törlési áteresztőképessége: 99,08 M művelet/s
- A `Vf16` egyedi lekérdezése: vektoros 488,95 M művelet/s, skaláris 144,43 M művelet/s (3,39-szeres gyorsulás)
- A `Vf16` kötegelt lekérdezése: vektoros 530,92 M művelet/s, skaláris 171,24 M művelet/s (3,10-szeres gyorsulás)
