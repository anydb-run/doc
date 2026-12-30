[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) හි සමුදා සමූහ හතරක් (`log`, `mesh`, `minecraft_savedata`, `mk48` ඇසුරින් — මිලදී ගැනීමේ කේතය [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) හි දැක්වේ) භාවිත කරමින්, Apple M2 Max සහ AMD EPYC යන වේදිකා දෙක මත `bitcode 0.6.9` සමඟ සංසන්දනය කළ ජ්‍යාමිතික මධ්‍යන්‍ය ප්‍රතිඵල: මුල් කේතනයේ ප්‍රමාණය 33.2%කින් අඩු වී ඇත (`zlib` විසින් 13.4%කින්, `zstd` විසින් 9.2%කින් අඩු වී ඇත), ප්‍රතිකේතනය 1.25xකින් වේගවත් වී ඇත, `zstd` හි දෙවන පරිමාණ සම්පීඩනය 2.15xකින් වේගවත් වී ඇත. සම්පූර්ණ අවස්ථා-විශේෂිත විස්තර ලිපියේ අවසානයේ ඇති «කාර්යසාධන මිලදී ගැනීමේ විස්තර» කොටසෙහි දැක්වේ.

![වේදිකා-පාලිත කේතනය, ප්‍රතිකේතනය සහ zstd කොම්ප්‍රෙෂන් වේග සංසන්දනය](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![කේතන ප්‍රමාණය සහ ද්විතීය සම්පීඩන ප්‍රමාණය සංසන්දනය](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

වේදිකා දෙකේ ජ්‍යාමිතික සාමාන්‍ය වේගවර්ධන අනුපාතය (`bitcode / icode`; `1.00x` ඉක්මවන අගයක් `icode` වඩා වේගවත් බවින් දැක්වේ):

| වේදිකාව | කේතනය | අසංකේතනය | උපාංගික විකේතනය | zstd සම්පීඩනය |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
