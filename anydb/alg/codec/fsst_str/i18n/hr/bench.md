## Procjena performansi

Procjena je izvršena na okruženju Apple M2 Max s konfiguracijskom datotekom `bench` (optimizacija pri uključivanju potpunog povezivanja); svi se putovi potvrdili usklađenim determinističkim otiskom rezultata.

- Bajtovi izvornog uzorka: 338583 B
- Bajtovi nakon kodiranja: 78088 B (omjer kompresije 0.231, smanjenje za otprilike 4,33×)
- Veličina serializirane tablice simbola: 1885 B
- Vrijeme treniranja tablice simbola: 1.574 ms
- Propusnost kompresije: 573.0 MB/s
- Put dekompresije (vektorski): 1532.9 MB/s
- Put dekompresije (skalarski): 1210.6 MB/s (vektorsko ubrzanje 1.27×)
