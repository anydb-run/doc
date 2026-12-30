![mcut va ommabop Rust tokenizatsiya kutubxonalarining xotira sarfi va koʻp tilli oʻtkazuvchanligi qiyosi](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Ҳақиқий синов платформаси: **Apple M2 Max** (`darwin · arm64 · жойли ҳақиқий синов · bench profile (LTO=fat)`), ҳар бир движок мустақил қўшимча жараёнда изоляция қилиниб маълумот тўпланади ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Dvigatel | Sovuq ishga tushirish (ms) | Doimiy Live stok (KB) | Maks RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Turgʻun holat har bir ajratish |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 marta / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 marta / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 marta / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 marta / 662424 B |

- **Nol stok doimiy xotira va juda past RSS**: `mcut-stream` / `mcut-sm` faqat `&'static [u8]` orqali oʻqishga ixtisoslashtirilgan sahifa xaritasi bilan ishlaydi, `Init Heap = 0.0 KB`, `jieba-rs` (32.5 MB stok) va `charabia` (44.7 MB stok) boʻyicha taxminan bir darajalik fizik xotira tejaydi.
- **Isli yoʻlda nol stok ajratish**: `cut_each` oqimli interfeysi har bir hujjatni boʻlishda `0` marta stok ajratishini bajaradi; `jieba-rs` va `charabia` esa har bir marta mos ravishda `1` va minglab marta stok ajratishini keltirib chiqaradi.
- **Ёнгилаштирилган ва анъанавий хитой тиллари ҳамда кўп тилларни тўлиқ қамраб олиш**: `mcut-stream` ва `mcut-sm` енгиллаштирилган хитой тили, анъанавий хитой тили, япон тили, тай тили ва етти тил аралаш матнларни аслдан қўллаб-қувватлайди; `charabia` офлайн стандарт функцияларида япон тилини қамраб олмайди, батафсил [тўлиқ баҳолаш натижалари](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md)га қаранг.
