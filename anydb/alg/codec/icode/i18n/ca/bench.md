Basat en els quatre conjunts de dades de [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata` i `mk48`; el codi de benchmarking es troba a [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), els resultats de la mitjana geomètrica comparats amb `bitcode 0.6.9` a les plataformes Apple M2 Max i AMD EPYC: la mida de la codificació original es redueix un 33,2% (`zlib` el redueix un 13,4% i `zstd` un 9,2%); la deserialització s’accelera 1,25 vegades, i la segona compressió amb `zstd` s’accelera 2,15 vegades. Per a les dades detallades de cada escenari, consulteu la secció «Detalls de l’avaluació de rendiment» al final del document.

![Comparació de velocitats de serialització, deserialització i compressió amb zstd entre plataformes](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Comparació de la mida codificada i la mida de compressió secundària](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Ràtio d'acceleració de la mitjana geomètrica de les dues plataformes (`bitcode / icode`; un valor superior a `1,00x` indica que `icode` és més ràpid):

| Plataforma | Serialització | Deserialització | Decodificació per referència | Compressió zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13x | 1,35x | 1,14x | 2,12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87x | 1,17x | 1,02x | 2,19x |
