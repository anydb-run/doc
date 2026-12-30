Az [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) négy adathalmaza (`log`, `mesh`, `minecraft_savedata`, `mk48`; mérési kódbázis: [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)) alapján, az Apple M2 Max és az AMD EPYC platformokon a `bitcode 0.6.9`-hez képest meghatározott geometriai átlag eredmények: az eredeti kódolási méret 33,2%-kal csökkent (`zlib` esetén 13,4%-kal, `zstd` esetén 9,2%-kal), a deszerializáció 1,25-szer, a `zstd` másodlagos tömörítése 2,15-szer gyorsabb. A forgatókönyvönkénti teljes bontásért lásd a szöveg végén a „Teljesítmény-mérési részletek" részt.

![Platformok közötti szerializálási, deszerializálási és zstd-tömörítési sebesség összehasonlítása](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Kódolási méret és másodlagos tömörítési méret összehasonlítása](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Kétplatformos geometriai átlag szerinti gyorsulási arány (`bitcode / icode`; ha az érték nagyobb, mint `1,00x`, az azt jelenti, hogy az `icode` gyorsabb):

| Platform | Szerializáció | Deszerializáció | Kölcsönzéses dekódolás | zstd-tömörítés |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13x | 1,35x | 1,14x | 2,12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87x | 1,17x | 1,02x | 2,19x |
