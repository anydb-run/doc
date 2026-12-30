ಆಧಾರವಾಗಿರುವ [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) ನ ನಾಲ್ಕು ಡೇಟಾಸೆಟ್‌ಗಳ (`log`, `mesh`, `minecraft_savedata`, `mk48`; ಮೌಲ್ಯಮಾಪನ ಕೋಡ್ [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) ನಲ್ಲಿ ಲಭ್ಯ), Apple M2 Max ಮತ್ತು AMD EPYC ಎರಡೂ ಪ್ಲಾಟ್‌ಫಾರ್ಮ್‌ಗಳಲ್ಲಿ `bitcode 0.6.9` ನೊಂದಿಗೆ ಹೋಲಿಸಿದ ಜ್ಯಾಮಿತೀಯ ಸರಾಸರಿ ಫಲಿತಾಂಶ: ಮೂಲ ಎನ್‌ಕೋಡಿಂಗ್ ಗಾತ್ರ 33.2% ಕಡಿಮೆ (`zlib` 13.4% ಕಡಿಮೆ, `zstd` 9.2% ಕಡಿಮೆ), ದೀಸೆರಿಯಲೈಝೇಶನ್ ವೇಗವರ್ಧನೆ 1.25x, `zstd` ದ್ವಿತೀಯ ಕ್ಯಾಮ್‌ಪ್ರೆಶನ್ ವೇಗವರ್ಧನೆ 2.15x, ಪೂರ್ಣ ಸೀನ್‌ವಾರ ವಿವರಗಳಿಗಾಗಿ ಪಠ್ಯದ ಕೊನೆಯಲ್ಲಿರುವ 「ಪ್ರದರ್ಶನ ಮೌಲ್ಯಮಾಪನ ವಿವರಗಳು」 ಲೆಕ್ಕಿ.

![ಬಹು-ಪ್ಲಾಟ್‌ಫಾರ್ಮ್ ಸರಿಯಲೈಸೇಷನ್, ಡೀಸೀರಿಯಲೈಸೇಷನ್ ಮತ್ತು zstd ಸಂಕೋಚನ ವೇಗಗಳ ಹೋಲಿಕೆ](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![ಎನ್‌ಕೋಡಿಂಗ್ ಗಾತ್ರ ಮತ್ತು ದ್ವಿತೀಯ ಸಂಕೋಚನ ಗಾತ್ರ ಹೋಲಿಕೆ](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

ಎರಡು ಪ್ಲಾಟ್‌ಫಾರ್ಮ್‌ಗಳ ಜ್ಯಾಮಿತೀಯ ಸರಾಸರಿ ವೇಗೋತ್ಸಾಹನ ಅನುಪಾತ (`bitcode / icode`, `1.00x` ಕ್ಕಿಂತ ಹೆಚ್ಚು ಎಂದರೆ `icode` ವೇಗದಾಗಿದೆ):

| ಪ್ಲಾಟ್‌ಫಾರ್ಮ್ | ಸೀರಿಲೈಸೆಶನ್ | ದೀರ್ಘೀಕರಣ | ಬೋರ್ಯು ಡಿಕೋಡಿಂಗ್ | zstd ಸಂಕೋಚನ |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
