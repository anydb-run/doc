![Ulinganisho wa matumizi ya kumbukumbu na upitishaji wa lugha nyingi kati ya mcut na maktaba kuu za tokeni za Rust](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Jukwaa la majaribio halisi: **Apple M2 Max**（`darwin · arm64 · majaribio ya ndani · bench profile (LTO=fat)`），injini kila moja inakusanywa kwa utulivu ndani ya mchakato mdogo tofauti（[mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)）：

| Injini | Anzao baridi (ms) | Kumbukumbu Kudumu Hai (KB) | RSS ya Juu (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Upatanisho wa kila hali ya ustari |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 mara / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 mara / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 mara / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 mara / 662424 B |

- **Kumbukumbu Kudumu Sifuri na RSS ya Chini Sana**: `mcut-stream` / `mcut-sm` hutumia kupanda ukurasa wa kusoma tu kupitia `&'static [u8]`, `Init Heap = 0.0 KB`, inakiata takriban daraja moja la kumbukumbu halisi ukilinganishwa na `jieba-rs` (kumbukumbu 32.5 MB) na `charabia` (kumbukumbu 44.7 MB).
- **Njia ya Moto: Upatanisho wa Kumbukumbu Sifuri**: Kikosi cha mtiririko cha `cut_each` hufanya upatanisho `0` wa kumbukumbu katika kila kugawanywa kwa nyaraka; `jieba-rs` na `charabia` husababisha upatanisho `1` na zaidi ya maelfu ya upatanisho wa kumbukumbu kila wakati.
- **Ufafanuzi kamili wa Kichina cha Urahisi, Kichina cha Kitamaduni na lugha nyingi**：`mcut-stream` na `mcut-sm` zinaweza kwa asili Kichina cha Urahisi, Kichina cha Kitamaduni, Kijapani, Kithai na maandishi yanayochanganya lugha saba；`charabia` chini ya sifa za chaguo-msingi za nje ya mtandao haina Kijapani，tazama[tafti kamili za tathmini](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
