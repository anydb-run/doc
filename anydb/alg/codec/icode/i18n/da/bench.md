Baseret på de fire datasæt fra [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata` og `mk48`; testkoden findes i [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)) viser det geometriske gennemsnit sammenlignet med `bitcode 0.6.9` på platformene Apple M2 Max og AMD EPYC følgende resultater: Den oprindelige kodningsstørrelse reduceres med 33,2 % (`zlib` reducerer den med 13,4 %, `zstd` med 9,2 %), deserialiseringen accelereres 1,25 gange, og sekundær komprimering med `zstd` accelereres 2,15 gange. Se »Detaljer om ydeevnetest« i slutningen af dokumentet for en fuldstændig opdeling efter scenarie.

![Sammenligning af tværplatformshastigheder for serialisering, deserialisering og zstd-komprimering](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Sammenligning af kodningsstørrelse og sekundærkomprimeringsstørrelse](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Det geometriske gennemsnit af hastighedsforøgelsen på de to platforme (`bitcode / icode`; værdier over `1.00x` betyder, at `icode` er hurtigere):

| Platform | Serialisering | Deserialisering | Lånt afkodning | zstd-komprimering |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13x | 1,35x | 1,14x | 2,12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87x | 1,17x | 1,02x | 2,19x |
