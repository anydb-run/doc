## Leistungsbenchmarks

Die Testumgebung ist ein Apple M2 Max. Die Messungen wurden mit der `bench`-Konfigurationsdatei (optimiert für aktiviertes vollständiges Verknüpfen) durchgeführt. Alle Pfade wurden über die Übereinstimmung der Fingerprints deterministischer Ergebnisse verifiziert.

- Ursprüngliche Dateigröße: 338583 B
- Größe nach Kodierung: 78088 B (Kompressionsverhältnis 0,231, ca. 4,33-fach verkleinert)
- Größe der serialisierten Symboltabelle: 1885 B
- Trainingszeit der Symboltabelle: 1,574 ms
- Kompressionsdurchsatz: 573,0 MB/s
- Entpackung (Vektorpfad): 1532,9 MB/s
- Entpackung (Skalarpfad): 1210,6 MB/s (Vektorbeschleunigung: 1,27×)
