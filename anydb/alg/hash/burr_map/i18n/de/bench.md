## Leistungsbewertung

Die Testumgebung ist ein Apple M2 Max. Die Messungen wurden mit der `bench`-Konfigurationsdatei (Optimierung bei aktivierter vollständiger Verknüpfung) durchgeführt; bei einem Stichprobensatz von 100.000 Tasten stimmen die Vektor- und Skalarergebnisse vollständig überein.

- 8-Bit-Werte (`bits=8`): 8,2557 bits/key, zusätzlicher Overhead 0,03196, Erstellung 15,92 ms
- 8-Bit-Werte – Einzelabfrage: Vektor 162,65 M op/s, Skalar 21,64 M op/s (Beschleunigung um das 7,52-fache)
- 8-Bit-Werte – Stapelabfrage: Vektor 184,05 M op/s, Skalar 21,96 M op/s (Beschleunigung um das 8,38-fache)
- 32-Bit-Werte (`bits=32`): 32,6283 bits/key, zusätzlicher Overhead 0,01964, Erstellung 10,83 ms
- 32-Bit-Werte – Einzelabfrage: Vektor 67,66 M op/s, Skalar 20,95 M op/s (Beschleunigung um das 3,23-fache)
- 32-Bit-Werte – Stapelabfrage: Vektor 85,45 M op/s, Skalar 20,69 M op/s (Beschleunigung um das 4,13-fache)
