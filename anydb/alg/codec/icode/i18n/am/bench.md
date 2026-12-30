በ [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) ላይ የተመሠረቱ አራት የመረጃ ስብስቦችን (`log`፣ `mesh`፣ `minecraft_savedata`፣ `mk48`፤ የግምገማውን ኮድ በ [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) ይመልከቱ) በመጠቀም፣ በ Apple M2 Max እና AMD EPYC ሁለት መድረኮች ላይ ከ `bitcode 0.6.9` ጋር በተደረገ ሲነጻጸር የተገኙት የጂኦሜትሪያዊ አማካይ ውጤቶች፦ የመጀመሪያው የኮዲንግ መጠን 33.2% ቀንሷል (`zlib` 13.4%፣ `zstd` 9.2% ቀንሰዋል)፤ የዲሲሪያላይዜሽን ፍጥነት 1.25x ጨምሯል፤ `zstd` በሁለተኛ ጊዜ በመጫንም 2.15x ፍጥነት ጭማሪ አስመዝግቧል። በሙሉ የሁኔታዎች ዝርዝር ውጤቶችን በጽሑፉ መጨረሻ ላይ ባለው «የአፈጻጸም ግምገማ ዝርዝር» ይመልከቱ።

![በተለያዩ መድረኮች ላይ የሴሪያላይዜሽን፣ ዲሴሪያላይዜሽን እና zstd የመጫን ፍጥነት ሲነጻጸር](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![የኢንኮዲንግ መጠን እና በሁለተኛ ጊዜ የተጨመቀው መጠን ሲነጻጸሩ](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

በሁለቱ መድረኮች ላይ የጂኦሜትሪያዊ አማካይ የማፋጠን ሬሾ (`bitcode / icode`፤ ከ `1.00x` በላይ ከሆነ `icode` የበለጠ ፈጣን ማለት ነው)፦

| መድረክ | ሴሪያላይዜሽን | ዲሲሪያላይዜሽን | የመቅዳት ዲኮዲንግ | zstd መጨመቂያ |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
