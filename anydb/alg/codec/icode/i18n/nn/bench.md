Basert på fire datasett frå [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata` og `mk48`; testkoden finst i [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), viser det geometriske gjennomsnittet av samanlikningar med `bitcode 0.6.9` på plattformane Apple M2 Max og AMD EPYC ei reduksjon i den opphavlege kodingsvolumen på 33,2 % (`zlib` reduserte han med 13,4 % og `zstd` med 9,2 %), ei 1,25 gonger raskare deserialisering og ei 2,15 gonger raskare sekundærkomprimering med `zstd`. Fullstendige detaljar for kvar testscenario finst i «Detaljar om ytelsestestinga» på slutten av teksten.

![Samanlikning av serialiseringsfart, deserialiseringsfart og zstd-komprimeringsfart på tvers av plattformar](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Samanlikning av kodingsvolum og volum etter sekundærkomprimering](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Geometrisk gjennomsnittleg akselerasjonsforhold på dei to plattformane (`bitcode / icode`; verdiar over `1.00x` tyder at `icode` er raskare):

| Plattform | Serialisering | Deserialisering | Låneavkoding | zstd-komprimering |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13x | 1,35x | 1,14x | 2,12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87x | 1,17x | 1,02x | 2,19x |
