Op grond van die vier datastelle van [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata` en `mk48`; die evaluasiekode is beskikbaar by [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), is die geometriese gemiddelde resultate van vergelykings met `bitcode 0.6.9` op die Apple M2 Max- en AMD EPYC-platforms soos volg: die oorspronklike kodeeringsgrootte is met 33,2% verminder (`zlib` het dit met 13,4% verminder en `zstd` met 9,2%); deserialisering is 1,25x versnel; en sekondêre kompressie met `zstd` is 2,15x versnel. Volledige besonderhede vir elke scenario verskyn aan die einde van die dokument onder “Prestasie-evaluasiebesonderhede”.

![Vergelyking van serialiserings-, deserialiserings- en zstd-kompressiespoed oor platforms](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Vergelyking van kodeervolume en sekondêre kompressievolume](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Geometriese gemiddelde versnellingsverhoudings op die twee platforms (`bitcode / icode`; `1.00x` of hoër beteken dat `icode` vinniger is):

| Platform | Serialisering | Deserialisering | Geleende ontkodering | zstd-kompressie |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
