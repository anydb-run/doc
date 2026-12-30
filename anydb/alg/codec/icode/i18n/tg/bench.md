Дар асоси чор маҷмӯаи додаҳо аз [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`; рамзи арзёбиро дар [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) бинед), натиҷаҳои миёнаи геометрӣ дар ду платформаи Apple M2 Max ва AMD EPYC дар муқоиса бо `bitcode 0.6.9`: ҳаҷми рамзгузории аслӣ 33.2% коҳиш ёфт (`zlib` 13.4% ва `zstd` 9.2% коҳиш ёфтанд), декодкунӣ 1.25 баробар тезтар шуд ва фишурдани дуюмдараҷаи `zstd` 2.15 баробар тезтар гардид; тафсилоти пурраи арзёбӣ дар ҳар як сценарий дар охири матн дар бахши «Тафсилоти арзёбии самаранокӣ» оварда шудааст.

![Муқоисаи суръати рамзгузорӣ, дезрамзгузорӣ ва фишурдасозии zstd дар платформаҳои гуногун](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Муқоисаи ҳаҷми рамзгузорӣ ва ҳаҷми фишурдасозии дуюмдараҷа](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Нисбати миёнаи геометрии афзоиши суръат дар ду платформа (`bitcode / icode`; агар аз `1.00x` зиёд бошад, маънои онро дорад, ки `icode` зудтар аст):

| Платформа | Сериализатсия | Десериализатсия | Декодсозии borrow | Фишурдасозии zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
