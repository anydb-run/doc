# mcut_bench

Nezavisan alat za benchmark procenu koji, uz isti korpus i iste postavke optimizacije kompajliranja, upoređuje protok, heap memoriju pri hladnom startu i RSS zauzeće procesa za [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) i vodeće Rust biblioteke za segmentaciju reči ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)).

Alatka služi isključivo za lokalno testiranje i prikupljanje podataka; nije namenjena za javno objavljivanje.

## Način pokretanja

```bash
# Pokretanje procene memorije i protoka za sve engine u nezavisnim podprocesima
cargo run --profile bench -p mcut_bench

# Izlaz prikupljenih rezultata u JSON formatu za SVG grafikone i generator dokumentacije
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Generisanje SVG grafikona poređenja i upis u dokumente za testiranje na kineskom i engleskom
./bench/bench.js --local

# Štampanje rezultata tokenizacije Precise / Search za uobičajene rečenice na pojednostavljenom i tradicionalnom kineskom i mešane testne rečenice
cargo run --profile bench -p mcut_bench -- --sample
```

## Dizajn testiranja

- Izolacija procesa: Podrazumevani režim mastera pokreće nezavisni `--worker <engine>` podproces za svaki engine, čime se sprečava međusobno onečišćavanje heap memorije i `Max RSS` zbog statičkih keševa ili već učitanih rečnika unutar biblioteka.
- Statistika memorije: Prilagođenim `#[global_allocator]` atomskim brojačima u realnom vremenu beleže se živi bajtovi na heapu, vršna vrednost heapa i broj alokacija, a preko `libc::getrusage` prikuplja se stvarni maksimum rezidentnog skupa (`Max RSS`).
- Pokrivenost scenarija: Istovremeno se upoređuju `mcut-stream` (podrazumevan veliki rečnik), `mcut-sm` (mali rečnik), `mcut-zh` i vodeće referentne vrednosti, pokrivajući kratke rečenice na pojednostavljenom kineskom (`zh_short`), duge tekstove na pojednostavljenom kineskom (`zh_doc`), duge tekstove na tradicionalnom kineskom (`zht_doc`), režim pretrage na kineskom (`zh_search`), duge tekstove na japanskom (`ja_doc`), duge tekstove na tajsom (`th_doc`) i mešovite duge tekstove sedam jezika (`mixed_doc`).
- Opseg poređenja: `charabia` pokreće `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` u okviru offline dostupnosti (bez `japanese` i `korean` opcija koje zahtevaju preuzimanje velikih rečnika tokom kompajliranja).
