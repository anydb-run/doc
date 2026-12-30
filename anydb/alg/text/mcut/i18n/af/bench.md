![Vergeliking van mcut met hoofstroom Rust-tokeniseringsbibliotekes: geheugebruik en veeltaaldeurlaatvermoë](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Werklike toetsplatform: **Apple M2 Max** (`darwin · arm64 · plaaslike toets · bench profile (LTO=fat)`), elke enjin word in 'n afsonderlike subproses geïsoleer gemeet ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Enjin | Koue aanstart (ms) | Gevestigde Live-stapel (KB) | Maks RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stabiele toestand: toewysing per keer |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 keer / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 keer / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 keer / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 keer / 662424 B |

- **Nul-stapelgevestig en ekstremie lae RSS**: `mcut-stream` / `mcut-sm` word slegs deur 'n slegs-lees, vraggebaseerde `&'static [u8]`-bladsykaart toegewys; `Init Heap = 0.0 KB`, ongeveer een grootteorde fisiese geheue bespaar teenoor `jieba-rs` (32.5 MB stapel) en `charabia` (44.7 MB stapel).
- **Warm-pad nul-stapeltoewysing**: die `cut_each`-stroomkoppelvlak voer `0` staptatoewysings uit per dokumentsegmentasie; `jieba-rs` en `charabia` lewer `1` resp. duisende staptatoewysings per keer.
- **Volledige dekking van vereenvoudigde en tradisionele Chinese sowel as meerlinguate**: `mcut-stream` en `mcut-sm` ondersteun ingebou vereenvoudigde Chinese, tradisionele Chinese, Japannese, Thaise en gemengde teks met sewe tale; `charabia` bevat nie Japannese nie onder sy aflyn-verstek-eienskappe. Sien die [volledige toetsbesonderhede](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
