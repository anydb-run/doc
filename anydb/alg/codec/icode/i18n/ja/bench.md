[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) に基づく4つのデータセット（`log`、`mesh`、`minecraft_savedata`、`mk48`。評価コードは [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) を参照）を用い、Apple M2 Max と AMD EPYC の2つのプラットフォームで `bitcode 0.6.9` と比較した幾何平均の結果：生コードのサイズが33.2%削減（`zlib` は13.4%削減、`zstd` は9.2%削減）、逆シリアル化が1.25倍高速化、`zstd` による二次圧縮が2.15倍高速化。各シナリオの詳細な結果は、文末の「性能評価詳細」をご参照ください。

![クロスプラットフォームにおけるシリアル化、逆シリアル化、zstd 圧縮の速度比較](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![コードサイズと2次圧縮後サイズの比較](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

2プラットフォームの幾何平均高速化率（`bitcode / icode`。`1.00x` 超で `icode` の方が高速）：

| プラットフォーム | シリアライズ | 逆シリアライズ | 借用デコード | zstd 圧縮 |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
