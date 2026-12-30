## Prestatie-evaluatie

De evaluatieomgeving is Apple M2 Max, met het `bench`-configuratiebestand (geoptimaliseerd bij volledige linkinschakeling) in meetcondities; bij een steekproef van honderd duizend toetsen zijn de vector- en scalarresultaten volledig identiek.

- 8-bitswaarden (`bits=8`): 8,2557 bits/toets, extra overhead 0,03196, constructie 15,92 ms
- Enkelvoudige zoekopdracht met 8-bitswaarden: vector 162,65 M op/s, scalar 21,64 M op/s (7,52× versnelling)
- Batchzoekopdracht met 8-bitswaarden: vector 184,05 M op/s, scalar 21,96 M op/s (8,38× versnelling)
- 32-bitswaarden (`bits=32`): 32,6283 bits/toets, extra overhead 0,01964, constructie 10,83 ms
- Enkelvoudige zoekopdracht met 32-bitswaarden: vector 67,66 M op/s, scalar 20,95 M op/s (3,23× versnelling)
- Batchzoekopdracht met 32-bitswaarden: vector 85,45 M op/s, scalar 20,69 M op/s (4,13× versnelling)
