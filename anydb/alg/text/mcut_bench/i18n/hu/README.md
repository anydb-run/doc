# mcut_bench

Önálló benchmarking-eszközzel, azonos szöveganyagon és azonos fordítási optimalizálási beállítások mellett vetjük össze párhuzamosan a [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) teljesítményét a Rust nyelv népszerű szótöredező könyvtáraival ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) a terhelésbírás, a hidegindítási halommemória-igény és a folyamat RSS-felhasználása szempontjából.

Ez az eszköz kizárólag helyi méréshez és adatgyűjtéshez szolgál; nem nyilvános kiadásra készül.

## Futtatási mód

```bash
# Futtatja az összes motor önálló alprocesszus-memória- és átfutási mérését
cargo run --profile bench -p mcut_bench

# JSON formátumban kimeneti eredmények, az SVG-diagramok és a dokumentumgenerátor által felhasználhatók
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Hasonlítós SVG-diagramok generálása és a kínai–angol mérési dokumentumba írás
./bench/bench.js --local

# Kiírja a gyakori egyszerűsített és hagyományos kínai, valamint kevert tesztlakulatok Precise / Search szövegbontási eredményeit
cargo run --profile bench -p mcut_bench -- --sample
```

## Mérés felépítése

- Folyamatszigetelés: az alapértelmezett fővezérlési módban minden motorhoz egy önálló `--worker <engine>` alprocesszust hoz létre, hogy a különböző könyvtárak belső statikus gyorsítótárai vagy betöltött szótárai ne ronthassák egymás halommemóriáját és a `Max RSS` értékét.
- Memóriaszámok: egyedi `#[global_allocator]` atomi számlálók segítségével valós időben rögzíti a halomban élő bájtokat, a halomcsúcst és a foglalási műveletek számát; a `libc::getrusage` függvénnyel pedig a rendszer tényleges maximum RSS-értékét (`Max RSS`) gyűjti.
- Színtér-lefedettség: egyidejűleg összehasonlítja a `mcut-stream` (alapértelmezett nagy szótár), `mcut-sm` (kis szótár), `mcut-zh` és a népszerű referenciamérőket; lefedve az egyszerűsített kínai rövid mondatokat (`zh_short`), az egyszerűsített kínai hosszú szövegeket (`zh_doc`), a hagyományos kínai hosszú szövegeket (`zht_doc`), a kínai keresési módot (`zh_search`), a japán hosszú szövegeket (`ja_doc`), a thai hosszú szövegeket (`th_doc`) és a hét nyelv kevert hosszú szövegét (`mixed_doc`).
- Hasonlító határok: a `charabia` offline-alapú keretén belül a `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` funkciókat használja (a `japanese` és `korean` funkciók nélkül, amelyek fordítási időben internetes csatlakozással töltenek le nagy szótárat).
