Li ser bingeha çar komên daneyan ên [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`、`mesh`、`minecraft_savedata`、`mk48`; ji bo koda nirxandinê binêre [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), li ser her du platformên Apple M2 Max û AMD EPYC, encamên navgîniya geometrîk ên berawirdkirinê bi `bitcode 0.6.9` ev in: mezinahiya kodkirina bingehîn 33.2% kêm bû (`zlib` 13.4% kêm bû、`zstd` 9.2% kêm bû), dekodkirin 1.25x bileztir bû, kompresyona duyemîn a `zstd` 2.15x bileztir bû; hûrguliyên temam ên her senaryoyê di dawiya nivîsê de di beşa «Hûrguliyên Nirxandina Performansê» de ne.

![Berawirdkirina leza serialîzekirin、dekovalîzekirin û kompresyona zstd li ser platformên cuda](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Berawirdkirina qebareya kodkirinê û qebareya kompresyona duyemîn](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Rêjeya bileztirbûna navgîniya geometrîk a her du platforman（`bitcode / icode`，heke ji `1.00x` mezintir be wateya wê ew e ku `icode` bileztir e）：

| Platform | Serialîzekirin | Deserialîzekirin | Vekodkirina deynkirî | Kompresyona zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
