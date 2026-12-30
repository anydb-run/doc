基于 [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) 的四组数据集（`log`、`mesh`、`minecraft_savedata`、`mk48`，评测代码见 [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)），在 Apple M2 Max 与 AMD EPYC 双平台上，与 `bitcode 0.6.9` 对比的几何平均结果：原始编码体积减小 33.2%（`zlib` 减小 13.4%、`zstd` 减小 9.2%），反序列化加速 1.25x，`zstd` 二次压缩加速 2.15x，完整分场景明细见文末「性能评测明细」。

![跨平台序列化、反序列化与 zstd 压缩速度对比](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![编码体积与二次压缩体积对比](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

双平台几何平均加速比（`bitcode / icode`，大于 `1.00x` 表示 `icode` 更快）：

| 平台 | 序列化 | 反序列化 | 借用解码 | zstd 压缩 |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
