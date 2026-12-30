## Veiktspēju izvērtējums

Izmēģinājumu vide: Apple M2 Max, izmantojot `bench` konfigurācijas failu (optimizēts pilnās saites režīmā) – reālos testos ar simta tūkstošu atslēgu paraugu vektoru un skalāru rezultāti pilnībā sakrīt.

- 8 bitu vērtības (`bits=8`): 8,2557 biti/atslēga, papildu izmaksas 0,03196, izveide 15,92 ms
- 8 bitu vērtību vienreizējs vaicājums: vektors 162,65 M op/s, skalārs 21,64 M op/s (paātrinājums 7,52 reizes)
- 8 bitu vērtību partijas vaicājums: vektors 184,05 M op/s, skalārs 21,96 M op/s (paātrinājums 8,38 reizes)
- 32 bitu vērtības (`bits=32`): 32,6283 biti/atslēga, papildu izmaksas 0,01964, izveide 10,83 ms
- 32 bitu vērtību vienreizējs vaicājums: vektors 67,66 M op/s, skalārs 20,95 M op/s (paātrinājums 3,23 reizes)
- 32 bitu vērtību partijas vaicājums: vektors 85,45 M op/s, skalārs 20,69 M op/s (paātrinājums 4,13 reizes)
