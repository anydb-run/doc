## Leistungsbewertung

Die nachfolgende Zusammenfassung zeigt die querpлатформенная geometrischen Mittelwerte der Leistung auf sechs testierten Hosts (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U). Die vollständige Rangliste aller 16 Algorithmengruppen und die Fehlerliste finden Sie in [smhasher3](https://crates.io/crates/smhasher3).

Details zu den einzelnen Plattformen sowie die Diagramme finden Sie am Ende des Dokuments unter [Leistungsanalyse im Detail](#Leistungsanalyse im Detail).

![Vergleich des Durchsatzes (geometrisches Mittel) über alle Plattformen](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Die Vergleichsbibliotheken umfassen [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES-Version `lh_aes` und rein arithmetische Version `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` und `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) und die Standardbibliothek `std`.

Geometrischer Mittelwert des Durchsatzes über alle Hosts in Slice-Szenarien (Einheit GiB/s, höher ist schneller):

| Algorithmus   | Kurze Slices 4..=128 B | Lange Slices 256 B..=256 KiB | Zufällige kurze Slices | Geometrisches Mittel |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                   6.92 |                        39.40 |                   4.15 |                17.66 |
| gxhash4       |                   6.26 |                        37.50 |                   4.02 |                16.42 |
| foldhash_fast |                   5.31 |                        13.77 |                   3.51 |                 8.87 |
| lh_aes        |                   2.30 |                        27.62 |                   1.85 |                 8.76 |
| lanehash64    |                   2.94 |                        19.97 |                   2.11 |                 8.25 |
| xxh3          |                   4.04 |                        13.93 |                   2.59 |                 7.86 |
| ahash         |                   4.20 |                        13.00 |                   3.30 |                 7.71 |

Geometrischer Mittelwert des Durchsatzes über alle Hosts für `HashMap` mit mehreren Schlüsseltypen (10.000 Schlüssel, inkl. 32..=59 B URL, Einheit Mop/s, höher ist schneller):

| Hasher           | u64 Lese/Schreib | Kurze Strings Lese/Schreib | URL Lese/Schreib | Gesamtes geometrisches Mittel |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |            139.0 |                       33.6 |             24.6 |                          48.6 |
| ihash            |            128.6 |                       33.3 |             24.9 |                          47.4 |
| foldhash_fast    |            122.4 |                       33.0 |             23.7 |                          45.7 |
| ahash            |            110.7 |                       30.8 |             23.6 |                          43.2 |
| foldhash_quality |            111.3 |                       31.3 |             22.4 |                          42.7 |
| gxhash4          |            105.9 |                       29.8 |             23.1 |                          41.8 |
| rapidhash        |            106.9 |                       29.6 |             21.3 |                          40.7 |
| std              |             61.6 |                       26.3 |             16.4 |                          29.9 |

Qualität und Szenario-Hinweise:

- `gxhash4` hat 4 Prüfungen von `SMHasher3` nicht bestanden (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` und `foldhash_fast` haben den Avalanche-Finalizer für beschleunigtes Lesen/Schreiben kurzer Schlüssel weggelassen oder vereinfacht und die `SMHasher3`-Prüfung nicht bestanden. Die vollständige Fehlerliste finden Sie in [smhasher3](https://crates.io/crates/smhasher3).
- Alle 32-/64-/128- und 256-Bit-Varianten von `ihash` bestanden sämtliche 20 Prüfungssätze fehlerfrei, Details siehe [Hashqualität](#Hashqualität).
