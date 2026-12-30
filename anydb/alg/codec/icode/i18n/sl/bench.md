Na podlagi štirih sklopov podatkov iz [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata` in `mk48`; koda za merjenje je na voljo v [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)) so bila na platformah Apple M2 Max in AMD EPYC izračunana geometrijska povprečja primerjave z `bitcode 0.6.9`: obseg prvotno kodiranih podatkov se je zmanjšal za 33,2 % (`zlib` za 13,4 %, `zstd` za 9,2 %), deserializacija je bila 1,25-krat hitrejša, sekundarna kompresija z `zstd` pa 2,15-krat hitrejša. Celoten pregled rezultatov po posameznih scenarijih je naveden na koncu besedila v razdelku »Podrobnosti meritev zmogljivosti«.

![Primerjava hitrosti serializacije, deserializacije in kompresije z zstd med platformami](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Primerjava velikosti kodiranih podatkov in podatkov po sekundarni kompresiji](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Geometrijska povprečna pospešitva na dveh platformah (`bitcode / icode`; vrednost nad `1.00x` pomeni, da je `icode` hitrejši):

| Platforma | Serializacija | Deserializacija | Dekodiranje (posojilo) | Kompresija z zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13× | 1,35× | 1,14× | 2,12× |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87× | 1,17× | 1,02× | 2,19× |
