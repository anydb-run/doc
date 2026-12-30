[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) -projektin neljän tietojoukon (`log`, `mesh`, `minecraft_savedata`, `mk48`) perusteella (arviointikoodi löytyy osoitteesta [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)) Apple M2 Max - ja AMD EPYC -alustoilla `bitcode 0.6.9` -versioon verrattuna saadut geometriset keskiarvot: alkuperäinen koodauksen kokonaisvolyymi pieneni 33,2 % (`zlib` 13,4 % ja `zstd` 9,2 %), deserialisointi nopeutui 1,25-kertaiseksi ja `zstd`-toisekompressio 2,15-kertaiseksi. Täydelliset tiedot eri käyttötapauksista löytyvät artikkelin lopusta kohdasta ”Suorituskykyarvioinnin yksityiskohdat”.

![Alustojenvälinen serialisoinnin, deserialisoinnin ja zstd-kompression nopeusvertailu](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Koodausvolyymien ja toisekompression volyymien vertailu](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Molempien alustojen geometriset keskiarvot nopeutussuhteesta (`bitcode / icode`; arvo yli `1.00x` tarkoittaa, että `icode` on nopeampi):

| Alusta | Serialisointi | Deserialisointi | Viittauksilla dekoodaus | zstd-kompressio |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13x | 1,35x | 1,14x | 2,12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87x | 1,17x | 1,02x | 2,19x |
