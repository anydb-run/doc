![Comparació del consum de memòria i del rendiment multilingüe de mcut amb les principals biblioteques de tokenització de Rust](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Plataforma de proves real: **Apple M2 Max** (`darwin · arm64 · proves locals · bench profile (LTO=fat)`), amb cada motor aïllat i amb dades recopilades en processos fills independents ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motor | Arranq en fred (ms) | Heap Live resident (KB) | RSS màx. (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Assignacions per operació en règim estacionari |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 vegades / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 vegades / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 vegada / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 vegades / 662424 B |

- **Zero resident de heap i RSS extremadament baix**: `mcut-stream` / `mcut-sm` només mitjançant mapeig de pàgines de solament lectura de `&'static [u8]`, amb `Heap d'inicialització = 0,0 KB`, estalvien aproximadament un ordre de magnitud de memòria física respecte a `jieba-rs` (32,5 MB de heap) i `charabia` (44,7 MB de heap).
- **Zero assignacions de heap al camí calent**: la interfície en flux de `cut_each` executa `0` assignacions de heap a cada segmentació de document; `jieba-rs` i `charabia` generen respectivament `1` i milers d'assignacions de heap per operació.
- **Cobertura completa del xinès simplificat i tradicional, així com de diversos idiomes**: `mcut-stream` i `mcut-sm` admeten de manera nativa el xinès simplificat, el xinès tradicional, el japonès, el tailandès i textos que combinen set idiomes; `charabia` no inclou el japonès amb les característiques predeterminades fora de línia. Consulteu el [resum complet de les proves](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
