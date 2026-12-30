[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) əsasında hazırlanmış dörd dəst məlumat toplusu (`log`, `mesh`, `minecraft_savedata`, `mk48`; qiymətləndirmə kodu üçün [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) səhifəsinə baxın) üzrə Apple M2 Max və AMD EPYC platformalarında `bitcode 0.6.9` ilə müqayisədə əldə edilmiş həndəsi orta nəticələr: ilkin kodlaşdırma həcmi 33,2% azalıb (`zlib` 13,4%, `zstd` 9,2% azalıb), deserializasiya sürəti 1,25 dəfə artıb, `zstd` ilə ikinci mərhələ sıxışdırma sürəti isə 2,15 dəfə artıb. Müxtəlif ssenarilərə dair tam təfərrüatlar məqalənin sonunda yerləşən «Performans qiymətləndirməsinin təfərrüatları» bölməsində təqdim olunur.

![Platformalararası serializasiya, deserializasiya və zstd sıxılma sürətlərinin müqayisəsi](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Kodlaşdırma həcmi ilə ikincili sıxılma həcminin müqayisəsi](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

İki platformada həndəsi orta sürətlənmə əmsalı (`bitcode / icode`; `1.00x`-dən böyük qiymət `icode`-in daha sürətli olduğunu göstərir):

| Platforma | Serializasiya | Deserializasiya | Borclanmış deserializasiya | zstd sıxılması |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
