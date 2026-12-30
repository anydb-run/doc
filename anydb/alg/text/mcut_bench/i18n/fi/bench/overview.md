![mcutin ja suosituimpien Rust-tokenisointikirjastojen muistinkäytön ja monikielisen läpimenon vertailu](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testialusta: **Apple M2 Max** (`darwin · arm64 · paikallinen testaus · bench profile (LTO=fat)`), kunkin moottorin tulokset kerätään eristetyissä aliprosesseissa ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Moottori | Kylmä käynnistys (ms) | Pysyvä Live-pinno (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Vakiintuneen tilan allokaatiot/kutsu |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 kertaa / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 kertaa / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 kerta / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 kertaa / 662424 B |

- **Pysyvä pinno nollana ja erittäin matala RSS**: `mcut-stream` / `mcut-sm` käyttävät ainoastaan `&'static [u8]` -lukukartoitusta sivutustekniikalla, `Init Heap = 0.0 KB`, mikä säästää noin yhden kertaluokan fyysistä muistia verrattuna `jieba-rs` (32,5 MB pinno) ja `charabia` (44,7 MB pinno).
- **Kuumapolulla nolla pino-allokaatiota**: `cut_each` -virtoittavan rajapinnan avulla jokaisessa dokumentin pilkkomisessa suoritetaan `0` pino-allokaatiota; `jieba-rs` ja `charabia` tuottavat jokaisella kerralla vastaavasti `1` ja tuhansia pino-allokaatioita.
- **Täysi kattavuus yksinkertaiselle ja perinteiselle kiinalle sekä monikieliselle tekstille**: `mcut-stream` ja `mcut-sm` tukevat natiivisesti yksinkertaistettua kiinaa, perinteistä kiinaa, japania, thaita ja seitsemän kielen sekoitettuja tekstejä; `charabia` ei sisällä japania oletusominaisuuksillaan offline-tilassa, ks. [täydelliset arviointiyksityiskohdat](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
