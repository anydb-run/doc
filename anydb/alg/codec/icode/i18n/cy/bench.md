Yn seiliedig ar bedwar set data o [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`; gweld y cod profi yn [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), ar ddwy platfform Apple M2 Max ac AMD EPYC, canlyniadau cymedr geometrig o'i gymharu â `bitcode 0.6.9`: lleihau mawrdd y codio gwreiddiol o 33.2% (`zlib` lleihau 13.4%, `zstd` lleihau 9.2%), cyflymu dadserio 1.25x, cyflymu cywasgio eilaethol `zstd` 2.15x, a manyllion llawn fesul senario yn «Manyllion Profi Perfformiad» ar ddiwedd y ddogfen.

![Cymhariaeth o gyflymder cyfanddu, datgodi a gwasgu zstd ar draws platfformau](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Cymhariaeth o faint y cod a'r maint ar ôl gwasgu am yr ail dro](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Cyfraddau cyflymiad canolrif geometrig ar y ddau blatfform (`bitcode / icode`; mae gwerth uwch na `1.00x` yn golygu bod `icode` yn gyflymach):

| Blatfform | Dadansoddi | Dadseilio | Dadgodiad benthyg | Gwasgu zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
