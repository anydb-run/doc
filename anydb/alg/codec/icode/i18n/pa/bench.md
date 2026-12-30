[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) ਦੇ ਚਾਰ ਡੇਟਾਸੈੱਟ ਸਮੂਹਾਂ (`log`、`mesh`、`minecraft_savedata`、`mk48`；ਮੁਲਾਂਕਣ ਕੋਡ ਲਈ [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) ਵੇਖੋ) ਦੇ ਆਧਾਰ ’ਤੇ, Apple M2 Max ਅਤੇ AMD EPYC ਦੋਵਾਂ ਪਲੇਟਫਾਰਮਾਂ `bitcode 0.6.9` ਨਾਲ ਤੁਲਨਾ ਕਰਨ ’ਤੇ ਪ੍ਰਾਪਤ ਜਿਆਮਿਤੀ ਔਸਤ ਨਤੀਜੇ: ਮੂਲ ਕੋਡਿੰਗ ਦਾ ਆਕਾਰ 33.2% ਘਟਿਆ (`zlib` ਨੇ 13.4% ਅਤੇ `zstd` ਨੇ 9.2% ਘਟਾਇਆ), ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ 1.25x ਤੇਜ਼ ਹੋਈ, ਅਤੇ `zstd` ਨਾਲ ਦੂਜੀ ਵਾਰ ਕੰਪ੍ਰੈਸ਼ਨ 2.15x ਤੇਜ਼ ਹੋਈ; ਹਰੇਕ ਸੀਨ ਦੇ ਪੂਰੇ ਵੇਰਵੇ ਲੇਖ ਦੇ ਅੰਤ ਵਿੱਚ ਦਿੱਤੇ «ਪ੍ਰਦਰਸ਼ਨ ਮੁਲਾਂਕਣ ਦੇ ਵੇਰਵੇ» ਵਿੱਚ ਹਨ।

![ਕ੍ਰਾਸ-ਪਲੇਟਫਾਰਮ ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ, ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਅਤੇ zstd ਕੰਪ੍ਰੈਸ਼ਨ ਦੀ ਗਤੀ ਤੁਲਨਾ](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![ਕੋਡਿੰਗ ਆਕਾਰ ਤੇ ਦੋਜ਼ਮੀ ਕੰਪ੍ਰੈਸ਼ਨ ਆਕਾਰ ਤੁਲਨਾ](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

ਦੋ-ਪਲੈਟਫਾਰਮ ਜਿਓਮੈਟ੍ਰਿਕ ਔਸਤ ਤੇਜ਼ੀ ਅਨੁਪਾਤ (`bitcode / icode`, `1.00x` ਤੋਂ ਵੱਡਾ ਹੋਣਾ ਮਤਲਬ `icode` ਵੱਧ ਤੇਜ਼ ਹੈ):

| ਪਲੈਟਫਾਰਮ | ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ | ਵਿ-ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ | ਬੋਰੋ-ਡੀਕੋਡਿੰਗ | zstd ਕੰਪ੍ਰੈਸ਼ਨ |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
