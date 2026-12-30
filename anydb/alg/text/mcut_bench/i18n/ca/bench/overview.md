![Comparació de memòria i rendiment en múltiples idiomes entre mcut i les biblioteques de tokenització Rust més destacades](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Plataforma de proves reals: **Apple M2 Max** (`darwin · arm64 · proves locals · perfil de benchmark (LTO=fat)`), cada motor s'ha aïllat i recollit en un subprocés independent ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motor | Arrencada en fred (ms) | Memòria resident viva (KB) | RSS màx. (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Assignacions per operació en règim estacionari |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 vegades / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 vegades / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 vegada / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 vegades / 662424 B |

- **Memòria resident zero i RSS extremadament baix**: `mcut-stream` / `mcut-sm` només fan servir mapeig de pàgines només-lectura per a `&'static [u8]`, amb `Init Heap = 0.0 KB`, cosa que estalvia aproximadament un ordre de magnitud de memòria física en comparació amb `jieba-rs` (32.5 MB de memòria) i `charabia` (44.7 MB de memòria).
- **Cap assignació de memòria al camí calent**: la interfície en flux `cut_each` executa `0` assignacions de memòria en cada partició de document; `jieba-rs` i `charabia` produeixen `1` i més de mil assignacions de memòria, respectivament, en cada operació.
- **Cobertura completa del xinès simplificat i tradicional, així com de diversos idiomes**: `mcut-stream` i `mcut-sm` admeten de manera nativa el xinès simplificat, el xinès tradicional, el japonès, el tailandès i textos que combinen set idiomes; `charabia` no inclou japonès amb les opcions predeterminades fora de línia. Per a més detalls, consulteu el [resum complet de les proves](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
