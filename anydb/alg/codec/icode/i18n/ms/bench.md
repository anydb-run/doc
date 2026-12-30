Berdasarkan empat set data daripada [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`; kod penilaian boleh didapati di [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), hasil purata geometri perbandingan dengan `bitcode 0.6.9` pada dua platform, Apple M2 Max dan AMD EPYC, menunjukkan: saiz pengekodan asal berkurang sebanyak 33.2% (`zlib` berkurang 13.4%, `zstd` berkurang 9.2%), penyahkodan menjadi 1.25x lebih pantas, dan pemampatan sekunder `zstd` menjadi 2.15x lebih pantas. Butiran lengkap mengikut senario boleh didapati di bahagian "Butiran Penilaian Prestasi" di akhir dokumen.

![Perbandingan kelajuan pengekodan, penyahsirian, dan pemampatan zstd merentas platform](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Perbandingan saiz pengekodan dan saiz pemampatan sekunder](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Nisbah pecutan purata geometri dua platform (`bitcode / icode`, nilai melebihi `1.00x` bermakna `icode` lebih pantas):

| Platform | Serialisasi | Deserialisasi | Nyahkod pinjaman | Pemampatan zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
