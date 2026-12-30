Basert på fire datasett fra [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata` og `mk48`; testkoden finnes i [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), viser geometrisk gjennomsnitt sammenlignet med `bitcode 0.6.9` på plattformene Apple M2 Max og AMD EPYC følgende resultater: Den opprinnelige kodingsvolumet ble redusert med 33,2 % (`zlib` reduserte det med 13,4 % og `zstd` med 9,2 %), deserialiseringen ble 1,25 x raskere, og sekundær komprimering med `zstd` ble 2,15 x raskere. Fullstendige detaljer for hvert scenarie finnes i «Detaljer om ytelsestesten» på slutten av dokumentet.

![Sammenligning av serialiserings- og deserialiseringshastigheter samt zstd-komprimeringshastighet på tvers av plattformer](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Sammenligning av kodestørrelse og størrelse etter sekundærkomprimering](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Geometrisk gjennomsnittlig hastighetsforhold på de to plattformene (`bitcode / icode`; verdier over `1.00x` betyr at `icode` er raskere):

| Plattform | Serialisering | Deserialisering | Avkoding med låner | zstd-komprimering |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
