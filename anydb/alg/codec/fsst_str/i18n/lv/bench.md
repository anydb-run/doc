## Veiktspējas novērtējums

Testēšanas vide ir Apple M2 Max; izmantojot `bench` konfigurācijas profilu (optimizācija, ja ieslēgta pilnā saistīšana) veikti faktiskie mērījumi; visi ceļi ir izietuši noteiktu rezultātu validāciju ar saskaņotiem pirkstu nospiedumiem.

- Sākotnējā parauga baiti: 338583 B
- Pēc kodēšanas baiti: 78088 B (kompresijas koeficients 0,231, aptuveni 4,33 reizes mazāks)
- Serializētās simbolu tabulas izmērs: 1885 B
- Simbolu tabulas apmācības laiks: 1,574 ms
- Kompresijas caurlaides plūsma: 573,0 MB/s
- Atspakošanas vektora ceļš: 1532,9 MB/s
- Atspakošanas skalāra ceļš: 1210,6 MB/s (vektora paātrinājums 1,27 reizes)
