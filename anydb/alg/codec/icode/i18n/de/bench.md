Basierend auf den vier Datensätzen aus [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`; der Benchmark-Code befindet sich in [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)) wurden auf den beiden Plattformen Apple M2 Max und AMD EPYC die geometrischen Mittelwerte im Vergleich zu `bitcode 0.6.9` ermittelt: Das ursprüngliche Kodierungsvolumen wurde um 33,2 % reduziert (`zlib` um 13,4 %, `zstd` um 9,2 %), die Deserialisierung beschleunigte sich um das 1,25-fache, und die sekundäre Kompression mit `zstd` beschleunigte sich um das 2,15-fache. Detaillierte Ergebnisse für alle Szenarien finden Sie am Ende dieses Dokuments unter „Detaillierte Leistungsbewertung“.

![Vergleich der Geschwindigkeit von plattformübergreifender Serialisierung, Deserialisierung und zstd-Komprimierung](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Vergleich des Kodierungsvolumens und des Volumens nach sekundärer Kompression](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Geometrische Mittelwerte der Beschleunigung auf beiden Plattformen (`bitcode / icode`; Werte über `1,00x` bedeuten, dass `icode` schneller ist):

| Plattform | Serialisierung | Deserialisierung | Dekodierung per Borrowing | zstd-Kompression |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13x | 1,35x | 1,14x | 2,12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87x | 1,17x | 1,02x | 2,19x |
