![Ulinganisho wa mcut na maktaba za kawaida za Rust za kutenganisha maneno: utumiaji wa kumbukumbu na mwendo wa lugha nyingi](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Jukwaa la majaribio: **Apple M2 Max** (`darwin · arm64 · majaribio ya ndani · bench profile (LTO=fat)`), injini kila moja imekusanywa kwa kuzingirika katika mchakato mdogo tofauti ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Injini | Mwagizo wa baridi (ms) | Heap ya hai ya kudumu (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Usambazaji kwa kila kazi hali ya utulivu |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 mara / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 mara / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 mara / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 mara / 662424 B |

- **Kumbukumbu ya kudumu sifuri na RSS ya chini sana**: `mcut-stream` / `mcut-sm` zinatumia tu upakiaji wa kusomaa kupitia `&'static [u8]`, `Init Heap = 0.0 KB`, zikikwepa takriban daraja moja la kumbukumbu ya kimwili ikilinganishwa na `jieba-rs` (heap ya MB 32.5) na `charabia` (heap ya MB 44.7).
- **Usambazaji sifuri wa heap kwenye njia ya moto**: Kioleso cha mtiririko `cut_each` hufanya usambazaji `0` wa heap kila mara ya kupiga neno kati; `jieba-rs` na `charabia` zinatengeneza usambazaji `1` na maelfu ya heap kwa kila kazi.
- **Ufadhili kamili wa Kichina cha Urahisi, cha Kitamaduni na lugha nyingi**: `mcut-stream` na `mcut-sm` zinafadhili kwa asili Kichina cha Urahisi, Kichina cha Kitamaduni, Kijapani, Kithai na maandishi yaliyochanganyikiwa kwa lugha saba; `charabia` haina Kijapani chini ya sifa asilia za nje ya mtandao, angalia [maelezo kamili ya tathmini](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
