Bazuar në katër grupet e të dhënave nga [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`; kodi i vlerësimit shihet në [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), në dy platforma, Apple M2 Max dhe AMD EPYC, rezultati i mesatares gjeometrike krahasuar me `bitcode 0.6.9` është: volumi i kodimit fillestar u zvogëlua me 33.2% (`zlib` me 13.4%, `zstd` me 9.2%), deshifrimi u përshpejtua 1.25x, ndërsa kompresimi dytësor me `zstd` u përshpejtua 2.15x. Detajet e plota sipas skenarëve gjenden në fund të tekstit, në seksionin «Detajet e vlerësimit të performancës».

![Krahasim i shpejtësisë së serializimit, deserializimit dhe kompresimit me zstd mbi platforma të ndryshme](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Krahasimi i volumit të kodimit dhe të kompresimit dytësor](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Raporti i përshpejtimit sipas mesatares gjeometrike në të dy platformat (`bitcode / icode`; vlera më e madhe se `1.00x` tregon se `icode` është më i shpejtë):

| Platforma | Serializim | Deserializim | Dekodim me huazim | Kompresim me zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
