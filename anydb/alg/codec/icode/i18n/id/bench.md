Berdasarkan empat set data dari [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`; kode evaluasi ada di [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), hasil rata-rata geometris perbandingan dengan `bitcode 0.6.9` pada dua platform, Apple M2 Max dan AMD EPYC: ukuran pengodean mentah berkurang 33,2% (`zlib` berkurang 13,4%, `zstd` berkurang 9,2%), deserialisasi 1,25x lebih cepat, dan kompresi sekunder `zstd` 2,15x lebih cepat. Rincian lengkap per skenario ada di bagian akhir teks, pada “Rincian Evaluasi Kinerja”.

![Perbandingan kecepatan serialisasi, deserialisasi, dan kompresi zstd lintas platform](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Perbandingan volume pengodean dan volume kompresi sekunder](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Rasio percepatan rata-rata geometris pada dua platform (`bitcode / icode`; nilai di atas `1,00x` berarti `icode` lebih cepat):

| Platform | Serialisasi | Deserialisasi | Dekode Pinjaman | Kompresi zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13x | 1,35x | 1,14x | 2,12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87x | 1,17x | 1,02x | 2,19x |
