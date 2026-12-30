![mcut és a vezető Rust tokenizálókönyvtárak memóriahasználata és többnyelvű áttérezése összehasonlítása](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Tesztplatform: **Apple M2 Max** (`darwin · arm64 · helyi teszt · bench profile (LTO=fat)`), az egyes motorok egymástól elkülönített alprocesszekben kerültek mérésre ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motor | Hidegindítás (ms) | Állandó Live heap (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stabil allokálás (hívásonként) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 alkalom / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 alkalom / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 alkalom / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 alkalom / 662424 B |

- **Nulla heap-foglaltalom és rendkívül alacsony RSS**: a `mcut-stream` / `mcut-sm` kizárólag `&'static [u8]` csakolvasási fájlmappalást használ, `Init Heap = 0,0 KB`, így a `jieba-rs` (32,5 MB heap) és a `charabia` (44,7 MB heap) viszonyítában nagyjából egy nagyságrenddel kevesebb fizikai memóriát foglal.
- **Nulla heap-allocáció a forró úton**: a `cut_each` streamelt interfész minden dokumentum-vágás során `0` heap-allocációt végez; a `jieba-rs` és a `charabia` viszont alkalmonként `1` illetve több ezer heap-allocációt generál.
- **Teljes körű egyszerűsített, hagyományos kínai és többnyelvű lefedettség**: a `mcut-stream` és a `mcut-sm` natívan támogatja az egyszerűsített kínai, hagyományos kínai, japán, thai, valamint hét nyelvet összemosó vegyes szövegeket; a `charabia` alap offline profilja nem tartalmaz japán támogatást. Részletekért lásd a [teljes értékelési adatokat](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
