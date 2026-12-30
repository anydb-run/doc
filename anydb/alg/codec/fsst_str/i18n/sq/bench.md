## Vlerësimi i performancës

Ambienti i vlerësimit është Apple M2 Max, me përdorimin e skedarit të konfigurimit `bench` (me optimizim kur aktivizohet lidhja e plotë) për testim real; të gjitha rrugët kanë kaluar verifikimin e rezultateve deterministe me fingerprints të njëjta.

- Byte-të e kampionit fillestar: 338583 B
- Byte-të pas kodimit: 78088 B (raporti i kompresimit 0.231, rreth 4.33 herë më i vogël)
- Përmasa e tabelës së simboleve të serializuara: 1885 B
- Koha e trajnimit të tabelës së simboleve: 1.574 ms
- Kapaciteti i kompresimit: 573.0 MB/s
- Rruga e dekomprimimit vektorial: 1532.9 MB/s
- Rruga e dekomprimimit skalar: 1210.6 MB/s (përshpejtim vektorial 1.27 herë)
