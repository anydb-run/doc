Remiantis keturiomis duomenų rinkinių grupėmis iš [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`; vertinimo kodas pateiktas [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), gauti geometriniai vidurkiai, palyginti su `bitcode 0.6.9`, dviejose platformose – Apple M2 Max ir AMD EPYC: pradinio kodavimo apimtis sumažėjo 33,2 % (`zlib` – 13,4 %, `zstd` – 9,2 %), deserializavimo sparta padidėjo 1,25 karto, o antrinis `zstd` kompresavimas – 2,15 karto. Išsamią informaciją apie kiekvieną scenarijų rasite straipsnio pabaigoje esančiame skyriuje „Išsamus našumo vertinimas“.

![Kelių platformų serializavimo, deserializavimo ir zstd suspaudimo spartos palyginimas](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Kodavimo apimties ir pakartotinio kompresavimo apimties palyginimas](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Geometriniai spartos padidėjimo rodikliai abiejose platformose (`bitcode / icode`; vertė didesnė nei `1.00x` reiškia, kad `icode` yra spartesnis):

| Platforma | Serializavimas | Deserializavimas | Dekodavimas be kopijavimo | zstd kompresavimas |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13 karto | 1,35 karto | 1,14 karto | 2,12 karto |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87 karto | 1,17 karto | 1,02 karto | 2,19 karto |
