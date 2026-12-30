Na základe štyroch súborov údajov z projektu [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata` a `mk48`; testovací kód pozri v [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)) boli na platformách Apple M2 Max a AMD EPYC porovnané geometrické priemery s `bitcode 0.6.9`: objem pôvodne kódovaných údajov sa znížil o 33,2 % (`zlib` o 13,4 %, `zstd` o 9,2 %), deserializácia zrýchlila 1,25-krát a sekundárna kompresia pomocou `zstd` zrýchlila 2,15-krát. Úplné podrobnosti pre jednotlivé scenáre uvádzame na konci dokumentu v časti „Podrobnosti hodnotenia výkonu“.

![Porovnanie rýchlosti serializácie, deserializácie a kompresie zstd naprieč platformami](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Porovnanie objemu kódovaných údajov a objemu po sekundárnej kompresii](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Geometrické priemerné zrýchlenie na oboch platformách (`bitcode / icode`; hodnota väčšia než `1.00x` znamená, že `icode` je rýchlejší):

| Platforma | Serializácia | Deserializácia | Dekódovanie cez referencie | Kompresia zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13-krát | 1,35-krát | 1,14-krát | 2,12-krát |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87-krát | 1,17-krát | 1,02-krát | 2,19-krát |
