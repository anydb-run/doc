![Vergelyking van mcut se geheuegebruik en multilinguistiese deurslaangte met hoofstroom Rust-woordsplitsingsbiblioteke](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Toetsplatform: **Apple M2 Max** (`darwin · arm64 · plaaslike werklike meting · bench profile (LTO=fat)`), elke enjin word in 'n afsonderlike subproses geïsoleer en gemeet ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Koue start (ms) | Permanente Live-heap (KB) | Maksimum RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Steatoestand per toekenning |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 keer / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 keer / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 keer / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 keer / 662424 B |

- **Geen permanente heap en uiters lae RSS**: `mcut-stream` / `mcut-sm` maak slegs gebruik van `&'static [u8]` slegs-lees bladskaart, `Init Heap = 0.0 KB`, wat ongeveer een grootteorde fisiese geheue bespaar in vergelyking met `jieba-rs`（32.5 MB heap）en `charabia`（44.7 MB heap）.
- **Nul-heap-toekenning op die hitpad**: Die stroomingstelsel `cut_each` voer `0` heap-toekenninge per dokument-tokenisering uit; `jieba-rs` en `charabia` veroorsaak onderskeidelik `1` en duisende heap-toekenninge per keer.
- **Volledige dekking van vereenvoudigde en tradisionele Chinees sowel as meertalige tekste**: `mcut-stream` en `mcut-sm` ondersteun inheems Vereenvoudigde Chinees, Tradisionele Chinees, Japannees, Thai en gemengde tekste in sewe tale; `charabia` bevat nie Japannees nie onder die verstek-aflynkenmerke; sien [volledige evalueringsbesonderhede](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
