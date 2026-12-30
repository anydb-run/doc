## Leistungsbewertung

Testumgebung: Apple M2 Max. Gemessen mit der `bench`-Konfigurationsdatei (optimiert bei aktivierter vollständiger Verknüpfung), Auslastung 0,9042. Alle Einfüge- und Löschvorgänge verliefen ohne Datenverlust, die Vektor- und Skalarergebnisse stimmten überein.

- Speicherbedarf `Vf8`: 1,106 B/Key (ca. 8,85 Bits/Key)
- Einfüge-Durchsatz `Vf8`: 57,27 M op/s, Lösch-Durchsatz: 99,28 M op/s
- Einzelpunktabfrage `Vf8`: Vektor 533,10 M op/s, Skalar 186,83 M op/s (2,85-fache Beschleunigung)
- Batch-Abfrage `Vf8`: Vektor 593,25 M op/s, Skalar 209,03 M op/s (2,84-fache Beschleunigung)
- Speicherbedarf `Vf16`: 2,212 B/Key
- Einfüge-Durchsatz `Vf16`: 55,94 M op/s, Lösch-Durchsatz: 99,08 M op/s
- Einzelpunktabfrage `Vf16`: Vektor 488,95 M op/s, Skalar 144,43 M op/s (3,39-fache Beschleunigung)
- Batch-Abfrage `Vf16`: Vektor 530,92 M op/s, Skalar 171,24 M op/s (3,10-fache Beschleunigung)
