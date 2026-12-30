[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark)-д суурилсан дөрвөн өгөгдлийн багц (`log`, `mesh`, `minecraft_savedata`, `mk48`; үнэлгээний кодыг [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)-оос үзнэ үү)-ийг Apple M2 Max болон AMD EPYC хоёр платформ дээр `bitcode 0.6.9`-тэй харьцуулсан геометрийн дундаж үр дүн: анхны кодын хэмжээ 33.2%-иар багассан (`zlib` 13.4%, `zstd` 9.2%-иар багассан), десериалчлал 1.25 дахин хурдассан, `zstd`-ээр дахин шахалт хийх 2.15 дахин хурдассан. Нөхцөл тус бүрийн дэлгэрэнгүй мэдээллийг баруун талын «Гүйцэтгэлийн үнэлгээний дэлгэрэнгүй» хэсэгт үзнэ үү.

![Платформ хоорондын сериалчлал，десериалчлал болон zstd шахалтын хурдны харьцуулалт](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Кодын хэмжээ болон давхар шахалтын хэмжээний харьцуулалт](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Хоёр платформын геометрийн дундаж хурдны харьцаа (`bitcode / icode`; `1.00x`-ээс их утга нь `icode` илүү хурдан гэсэн үг):

| Платформ | Сериалчлал | Десериалчлал | Зээлэн тайлбарлах | zstd шахалт |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
