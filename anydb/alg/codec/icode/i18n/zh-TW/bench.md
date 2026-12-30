基於 [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) 的四組數據集（`log`、`mesh`、`minecraft_savedata`、`mk48`，評測代碼見 [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)），在 Apple M2 Max 與 AMD EPYC 雙平台上，與 `bitcode 0.6.9` 對比的幾何平均結果：原始編碼體積減小 33.2%（`zlib` 減小 13.4%、`zstd` 減小 9.2%），反序列化加速 1.25x，`zstd` 二次壓縮加速 2.15x，完整分場景明細見文末「效能評測明細」。

![跨平台序列化、反序列化與 zstd 壓縮速度對比](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![編碼體積與二次壓縮體積對比](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

雙平台幾何平均加速比（`bitcode / icode`，大於 `1.00x` 表示 `icode` 更快）：

| 平台 | 序列化 | 反序列化 | 借用解碼 | zstd 壓縮 |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
