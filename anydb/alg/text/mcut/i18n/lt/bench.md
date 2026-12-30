![mcut ir pagrindinių Rust tokenizavimo bibliotekų atminties suvartojimo bei daugiakalbio pralaidumo palyginimas](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Išbandymų platforma: **Apple M2 Max** (`darwin · arm64 · vietinis bandymas · bench profile (LTO=fat)`), kiekvienas variklis izoliuotai renka duomenis atskirame subprocesuose ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Variklis | Šaltas paleidimas (ms) | Nuolatinis Live karkasas (KB) | Maks. RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stacionaraus režimo skyrimai per kartą |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 kartų / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 kartų / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 kartas / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 kartai / 662424 B |

- **Nulinis nuolatinis karkasas ir itin žemas RSS**: `mcut-stream` / `mcut-sm` naudoja tik `&'static [u8]` tik skaitymui skirtą trūkstančių puslapių žemėlapiavimą, `Init Heap = 0.0 KB`, sutaupo apie vieną dydžio tvarką fizinės atminties, palyginti su `jieba-rs` (32,5 MB karkasas) ir `charabia` (44,7 MB karkasas).
- **Nuliniai karkaso skyrimai karštame kelyje**: `cut_each` srauto sąsaja per kiekvieno dokumento skaidymą atlieka `0` karkaso skyrimų; `jieba-rs` ir `charabia` kiekvieną kartą atitinkamai sukuria `1` ir tūkstančius karkaso skyrimų.
- **Visapusiška paprastosios ir tradicinės kinų bei kelių kalbų aprėptis**: `mcut-stream` ir `mcut-sm` natyviai palaiko paprastąjį kinų, tradicinį kinų, japonų, tajų bei septynių kalbų mišrius tekstus; `charabia` neveiklio režimo numatytuosiuose funkcionalumuose neapima japonų kalbos, išsamiau – [išsamios vertinimo detalės](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
