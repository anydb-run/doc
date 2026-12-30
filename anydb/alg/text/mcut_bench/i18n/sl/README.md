# mcut_bench

Samostojno orodje za referenčno testiranje, ki ob enakem besedilnem korpusu in enakih nastavitvah optimizacije prevajanja primerja prenosno zmogljivost, porabo pomnilnika med hladnim zagonom ter porabo procesa (RSS) orodja [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) z vodilnimi knjižnicami za razčlenjevanje besedila v Rustu ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)).

Orodje je namenjeno izključno lokalnemu merjenju in zbiranju podatkov; ni namenjeno javni objavi.

## Način zagona

```bash
# Zagon klicnostnega merjenja pomnilnika in pretoka v ločenih podprocesih za vse motorje
cargo run --profile bench -p mcut_bench

# Izpis zbranih podatkov v JSON za SVG grafiko in generator dokumentacije
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Generiranje primerjalnih SVG grafikonov in zapis v evalvacijsko dokumentacijo v kitajščini in angleščini
./bench/bench.js --local

# Izpis rezultatov razdeljevanja besed (Precise / Search) za pogoste testne stavke v preprosti in tradicionalni kitajščini ter v zmešanih stavkih
cargo run --profile bench -p mcut_bench -- --sample
```

## Zasnova merjenja

- Izolacija procesov: Privzeti nadzorni način za vsak motor odvija ločen podproces `--worker <engine>`, da se prepreči medsebojno onesnaževanje pomnilniškega sklopa in `Max RSS` zaradi internih statičnih predpomnikov ali naloženih rarnikov posameznih knjižnic.
- Statistika pomnilnika: Z lastnim `#[global_allocator]` atomnim števcem v realnem času beleži število živih bajtov sklopa, vrh sklopa in število dodelitev; prek `libc::getrusage` zbirajo dejansko vrhunsko rezidentno množico sistema (`Max RSS`).
- Pokrivanje scenarijev: Hkrati primerja `mcut-stream` (privzeti velik rarnik), `mcut-sm` (majhen rarnik), `mcut-zh` in vodilne bazne črte, s pokritjem preproste kitajščine – kratki stavki (`zh_short`), preprosta kitajščina – dolgi dokumenti (`zh_doc`), tradicionalna kitajščina – dolgi dokumenti (`zht_doc`), način iskanja v kitajščini (`zh_search`), japonski dolgi dokumenti (`ja_doc`), tajski dolgi dokumenti (`th_doc`) in zmešani dolgi dokumenti sedmih jezikov (`mixed_doc`).
- Razpoloček primerjave: `charabia` omogoča funkcije `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` v obsegu, ki je na voljo brez omrežja (brez funkcij `japanese` in `korean`, ki zahtevata prenos velikih rarnikov prek omrežja med gradnjo).
