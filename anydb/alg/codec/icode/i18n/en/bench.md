Based on the four datasets from [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, and `mk48`; evaluation code is in [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), here are the geometric mean results comparing against `bitcode 0.6.9` on both Apple M2 Max and AMD EPYC platforms: raw encoding size was reduced by 33.2% (`zlib` reduced it by 13.4%, and `zstd` by 9.2%); deserialization speed increased 1.25x; and secondary compression with `zstd` accelerated 2.15x. For full per-scenario details, see the "Performance Evaluation Details" section at the end.

![Cross-platform comparison of serialization, deserialization, and zstd compression speeds](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Comparison of encoded size and recompressed size](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Geometric mean speedups across both platforms (`bitcode / icode`; values greater than `1.00x` indicate that `icode` is faster):

| Platform | Serialization | Deserialization | Borrowed decoding | zstd compression |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
