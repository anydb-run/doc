Na základě čtyř sad dat z [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`; benchmarkovací kód viz [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)) byly na platformách Apple M2 Max a AMD EPYC porovnány geometrické průměry s `bitcode 0.6.9`: objem původního kódu se snížil o 33,2 % (`zlib` o 13,4 %, `zstd` o 9,2 %), deserializace zrychlila 1,25× a sekundární komprese pomocí `zstd` o 2,15×. Úplné podrobnosti pro jednotlivé scénáře najdete na konci dokumentu v části „Podrobnosti výkonového testování“.

![Porovnání rychlostí serializace, deserializace a komprese zstd napříč platformami](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Porovnání objemu kódu a objemu po sekundární kompresi](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Geometrické průměry zrychlení na obou platformách (`bitcode / icode`, hodnota větší než `1.00x` znamená, že `icode` je rychlejší):

| Platforma | Serializace | Deserializace | Deserializace s vypůjčením | Komprese zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13× | 1,35× | 1,14× | 2,12× |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87× | 1,17× | 1,02× | 2,19× |
