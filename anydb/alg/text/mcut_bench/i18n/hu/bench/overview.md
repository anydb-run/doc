![mcut és a vezető Rust tokenizáló könyvtárak memóriahasználatának és többnyelvű átbocsátásának összehasonlítása](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Tesztplatform: **Apple M2 Max** (`darwin · arm64 · helyi mérés · bench profile (LTO=fat)`), az egyes motorok elkülönített alprocesszekben izoláltan gyűjtve ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motor | Hidegindítás (ms) | Állandó élő heap (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Művelethonkénti allokáció (stabil állapotban) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 alkalom / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 alkalom / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 alkalom / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 alkalom / 662424 B |

- **Nulla heap-állandó és rendkívül alacsony RSS**: a `mcut-stream` / `mcut-sm` kizárólag `&'static [u8]` csakolvasó lap-hibázásos leképezésen keresztül működik, `Init Heap = 0.0 KB`, mintegy egy nagyságrenddel kevesebb fizikai memóriát használ, mint a `jieba-rs` (32,5 MB heap) és a `charabia` (44,7 MB heap).
- **Nulla heap-allocáció a forró útvonalon**: a `cut_each` stream interfész minden dokumentumszegmentálásnál `0` heap-allocációt hajt végre; a `jieba-rs` és a `charabia` minden alkalommal `1` illetve több ezer heap-allocációt generál.
- **Teljes lefedettség a hagyományos és egyszerűsített kínai, valamint a többnyelvű tartalom esetén**: a `mcut-stream` és a `mcut-sm` natívan támogatja az egyszerűsített kínai, a hagyományos kínai, a japán, a thai és a hét nyelv kevert szövegét; a `charabia` offline alapértelmezett funkciói nem tartalmazzák a japán nyelvet, részletekért lásd a [teljes értékelési részleteket](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
