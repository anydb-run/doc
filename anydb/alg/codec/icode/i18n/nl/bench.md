Op basis van de vier datasets uit [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata` en `mk48`; de benchmarkcode staat in [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), zijn op de Apple M2 Max en AMD EPYC de geometrische gemiddelden vergeleken met `bitcode 0.6.9`: het oorspronkelijke gecodeerde volume is met 33,2% gereduceerd (`zlib` met 13,4% en `zstd` met 9,2%), de deserialisatie is 1,25x versneld en de secundaire compressie met `zstd` is 2,15x versneld. Een volledige uitsplitsing per scenario vindt u aan het einde van dit document onder «Details van de prestatietest».

![Vergelijking van serialisatie-, deserialisatie- en zstd-compressiesnelheden op verschillende platforms](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Vergelijking van codeervolume en volume na secundaire compressie](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Geometrische gemiddelde versnellingsfactoren op beide platforms (`bitcode / icode`; een waarde groter dan `1.00x` betekent dat `icode` sneller is):

| Platform | Serialisatie | Deserialisatie | Leen-decodering | zstd-compressie |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13x | 1,35x | 1,14x | 2,12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87x | 1,17x | 1,02x | 2,19x |
