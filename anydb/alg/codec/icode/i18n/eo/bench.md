Laŭ la kvar datumaj aroj (`log`, `mesh`, `minecraft_savedata`, `mk48`) de [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (provokodo: [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), sur la du platformoj Apple M2 Max kaj AMD EPYC, la geometriaj mezumoj komparitaj kun `bitcode 0.6.9`: kruda kodata grandeco reduktita je 33.2% (`zlib` je 13.4%, `zstd` je 9.2%), deserialigo akcelita 1.25-xe, dua-nivela kompresado per `zstd` akcelita 2.15-xe; plenaj detaloj laŭ scenoj en la sekcio „Efikecaj Taksoj – Detaloj" ĉe la fino.

![Komparo de rapidecoj de platformtransira serado, deserado kaj zstd-kunpremado](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Komparo de la kod volumeno kaj la dua komprima volumeno](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Geometriaj mezaj rapidiĝaj proporcioj sur la du platformoj (`bitcode / icode`; valoro pli granda ol `1.00x` signifas, ke `icode` estas pli rapida):

| Platformo | Serializado | Deserializado | Prunta malkodado | zstd-komprimado |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13-oble | 1,35-oble | 1,14-oble | 2,12-oble |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87-oble | 1,17-oble | 1,02-oble | 2,19-oble |
