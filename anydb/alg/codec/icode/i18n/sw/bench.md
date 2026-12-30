Kwa kutumia seti nne za data kutoka [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`; msimbo wa tathmini uko katika [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), matokeo ya wastani wa kijiometri ya kulinganisha na `bitcode 0.6.9` kwenye majukwaa mawili, Apple M2 Max na AMD EPYC, ni haya: ukubwa wa uwekaji msimbo wa awali ulipungua kwa 33.2% (`zlib` ulipungua kwa 13.4%, `zstd` kwa 9.2%), upatanishaji uliokithiri kwa 1.25x, na ukandamizaji wa pili kwa `zstd` uliokithiri kwa 2.15x. Maelezo kamili ya tathmini kwa kila hali yako katika sehemu ya mwisho ya hati hii, “Maelezo ya Tathmini ya Utendaji”.

![Ulinganisho wa kasi ya usirishaji, uundaji upya na ukombozi wa zstd kwenye majukwaa mbalimbali](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Ulinganisho wa ukubwa wa uwekaji msimbo na ukubwa baada ya upakaji mara ya pili](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Uwiano wa kasi wa wastani wa kijiometri kwenye majukwaa mawili (`bitcode / icode`; thamani zaidi ya `1.00x` zinaonyesha kwamba `icode` ni ya haraka zaidi):

| Jukwaa | Uwekaji msimbo | Upatanishaji | Ufumbuzi wa mkopo | Upakaji zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
