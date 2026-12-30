[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) ଉପରେ ଆଧାରିତ ଚାରିଟି ଡାଟାସେଟ୍‌ର (`log`、`mesh`、`minecraft_savedata`、`mk48`，ମୂଲ୍ୟାୟନ କୋଡ୍ ପାଇଁ [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) ଦେଖନ୍ତୁ) Apple M2 Max ଓ AMD EPYC—ଏହି ଦୁଇଟି ପ୍ଲାଟଫର୍ମରେ `bitcode 0.6.9` ସହ ତୁଳନା କରାଯାଇଥିବା ଜ୍ୟାମିତିକ ହାରାହାରି ଫଳାଫଳ: ମୂଳ ଏନ୍‌କୋଡିଂ ଆକାର 33.2% ହ୍ରାସ ପାଇଛି (`zlib` 13.4% ହ୍ରାସ, `zstd` 9.2% ହ୍ରାସ), ଡିସିରିଆଲାଇଜେସନ୍ 1.25x ଦ୍ରୁତ ହୋଇଛି, `zstd` ଦ୍ୱିତୀୟ ଥର କମ୍ପ୍ରେସନ୍ 2.15x ଦ୍ରୁତ ହୋଇଛି; ସମସ୍ତ ପରିଦୃଶ୍ୟର ପୂର୍ଣ୍ଣ ବିବରଣୀ ପାଇଁ ଶେଷରେ ଥିବା «ପ୍ରଦର୍ଶନ ମୂଲ୍ୟାୟନ ବିବରଣୀ» ଦେଖନ୍ତୁ।

![ବିଭିନ୍ନ ପ୍ଲାଟଫର୍ମରେ ସିରିଆଲାଇଜେସନ୍、ଡିସିରିଆଲାଇଜେସନ୍ ଓ zstd କମ୍ପ୍ରେସନ୍ ଗତି ତୁଳନା](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![ଏନ୍‌କୋଡିଂ ଆକାର ଓ ଦ୍ୱିତୀୟ କମ୍ପ୍ରେସନ୍ ଆକାରର ତୁଳନା](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

ଦୁଇଟି ପ୍ଲାଟଫର୍ମର ଜ୍ୟାମିତିକ ହାରାହାରି ତ୍ୱରଣ ଅନୁପାତ (`bitcode / icode`, `1.00x` ଠାରୁ ଅଧିକ ହେଲେ `icode` ଅଧିକ ଦ୍ରୁତ ବୋଲି ବୁଝାଯାଏ):

| ପ୍ଲାଟଫର୍ମ | ସିରିଆଲାଇଜେସନ୍ | ଡିସିରିଆଲାଇଜେସନ୍ | ବୋରୋ ଡିକୋଡିଂ | zstd କମ୍ପ୍ରେସନ୍ |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
