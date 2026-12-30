Batay sa apat na set ng data mula sa [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`; tingnan ang [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) para sa evaluation code), ang geometric mean na resulta ng paghahambing sa `bitcode 0.6.9` sa dalawang platform—Apple M2 Max at AMD EPYC—ay: nabawasan ng 33.2% ang orihinal na laki ng encoded data (13.4% ang bawas sa `zlib` at 9.2% sa `zstd`), bumilis ng 1.25x ang deserialization, at bumilis ng 2.15x ang pangalawang compression gamit ang `zstd`. Para sa kumpletong detalye ayon sa bawat senaryo, tingnan ang “Mga Detalye ng Performance Evaluation” sa dulo ng dokumento.

![Paghahambing ng bilis ng serialization, deserialization, at zstd compression sa cross-platform](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Paghahambing ng laki ng encoding at laki ng pangalawang compression](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Geometric mean na speedup ratio sa dalawang platform (`bitcode / icode`; kung mas mataas sa `1.00x`, mas mabilis ang `icode`):

| Platform | Serialization | Deserialization | Borrowed Decoding | zstd Compression |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
