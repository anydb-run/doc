Ar bhonn ceithre shraith shonraí ó [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`; tá cód measúnaithe le feiceáil ag [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), ar dhá phlatfórm, Apple M2 Max agus AMD EPYC, na toraidh meánghéiméadracha i gcomparáid le `bitcode 0.6.9`: laghdú 33.2% ar mhéid an chódaithe amh (`zlib` laghdaithe 13.4%, `zstd` laghdaithe 9.2%), luasú 1.25x ar dhíchódú, agus luasú 2.15x ar bhrú dar gcéile `zstd`; tá mionsonraí iomlána de réir cásanna le feiceáil ag deiread an tseicne, 「Mionsonraí ar Mheasúnú Feidhmíochta」。

![Comparáid idir-ardán ar luas sraitheála, díshraitheála agus comhbhrú zstd](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Comparáid idir méid an chódaithe agus méid an dara comhbhrú](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Coibhneas meán-geoiméadrach an mhéadaithe ar an dá ardán (`bitcode / icode`; is brí le luach níos mó ná `1.00x` go bhfuil `icode` níos tapúla):

| Ardán | Siondrúchán | Díshiondrúchán | Díchódú iasachta | Comhbhrú zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
