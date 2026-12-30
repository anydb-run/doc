[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) projesinden alınan dört veri setine (`log`, `mesh`, `minecraft_savedata`, `mk48`; değerlendirme kodu için [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) adresine bakın) dayanarak, Apple M2 Max ve AMD EPYC platformlarında `bitcode 0.6.9` ile karşılaştırıldığında elde edilen geometrik ortalama sonuçlar: ham kodlama boyutu %33,2 oranında azaldı (`zlib` %13,4, `zstd` %9,2 azaldı), ters serileştirme hızı 1,25 kat arttı, `zstd` ile ikinci kez sıkıştırma hızı ise 2,15 kat arttı. Senaryolara göre ayrıntılı performans verileri için metnin sonundaki "Performans Değerlendirmesi Ayrıntıları" bölümüne bakınız.

![Platformlar arası serileştirme, ters serileştirme ve zstd sıkıştırma hızı karşılaştırması](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Kodlama boyutu ile ikincil sıkıştırma boyutu karşılaştırması](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Her iki platformda geometrik ortalama hızlanma oranı (`bitcode / icode`; `1.00x`'den büyük olması `icode`'un daha hızlı olduğunu gösterir):

| Platform | Serileştirme | Ters Serileştirme | Ödünç Alarak Çözme | zstd Sıkıştırma |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13x | 1,35x | 1,14x | 2,12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87x | 1,17x | 1,02x | 2,19x |
