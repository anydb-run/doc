# mcut_bench

Samostalan alat za referentno testiranje, koji pod istim uvjetima korpusa i optimizacije kompajliranja uspoređuje protok, memorijski otisak pri hladnom pokretanju i RSS zauzetost procesa za [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) te popularne Rust biblioteke za segmentaciju teksta ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)).

Alat se koristi isključivo za lokalna mjerenja i prikupljanje podataka, a ne objavljuje se.

## Način pokretanja

```bash
# Izvođenje mjerenja memorije i propusne sposobnosti za sve engineove u zasebnim podprocesima
cargo run --profile bench -p mcut_bench

# Izlaz: JSON rezultati mjerenja za SVG grafike i generator dokumentacije
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Generiranje usporednih SVG grafika i upis u evaluacijsku dokumentaciju na kineskom i engleskom jeziku
./bench/bench.js --local

# Prikaz rezultata segmentacije (Precise / Search) za uobičajene testne rečenice na pojednostavljenom, tradicionalnom i mješovitom kineskom
cargo run --profile bench -p mcut_bench -- --sample
```

## Dizajn mjerenja

- Izolacija procesa: U zadani način rada s glavnim procesom pokreće se zaseban `--worker <engine>` podproces za svaki engine, čime se izbjegava međusobno onečišćavanje sjećala i `Max RSS` putem statičkih keševa ili učitanih rječnika unutar biblioteka.
- Statistika memorije: Kroz prilagođeni `#[global_allocator]` s atomskim brojanjem, u stvarnom vremenu bilježe se aktivni bajti sjećala, vršna vrijednost sjećala i broj alokacija, a putem `libc::getrusage` prikuplja se stvarni visoki vodostaj rezidentnog skupa (`Max RSS`).
- Obuhvat scenarija: Uspoređuju se `mcut-stream` (zadani veliki leksikon), `mcut-sm` (mali leksikon), `mcut-zh` i vodeće referentne vrijednosti, uz pokrivanje kratkih rečenica na pojednostavljenom kineskom (`zh_short`), dugog teksta na pojednostavljenom kineskom (`zh_doc`), dugog teksta na tradicionalnom kineskom (`zht_doc`), režima pretrage kineskog (`zh_search`), dugog japanskog teksta (`ja_doc`), dugog tajskog teksta (`th_doc`) i mješovitog teksta na sedam jezika (`mixed_doc`).
- Opseg usporedbe: `charabia` u offline dostupnom opsegu aktivira `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` (bez `japanese` i `korean` značajki koje u fazi izgradnje zahtijevaju preuzimanje velikih rječnika s mreže).
