# mcut_bench

'n Onafhanklike benchmark-evalueringsinstrument wat onder identiese korpus- en kompiloptymiseringsoptimiseringskriteria 'n horisontale vergelyking tussen [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) en die gewilde Rust-woordsegmentasiebiblioteke ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) met betrekking tot deputs, koue-start-stapelgeheue en prosessie-RSS-geheuebeslag voer.

Hierdie tool is uitsluitlik vir plaaslike evaluasie en dataverwerking bedoel; dit word nie buite-aan gepubliseer nie.

## Uitvoeringsmetode

```bash
# Voer die geheue- en deurgangstesting van alle enjin se onafhanklike subprosesse uit
cargo run --profile bench -p mcut_bench

# Gee JSON-gevoegde resultate uit vir SVG-graafieke en dokumentgegenereerders
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Genereer vergelykende SVG-graafieke en skryf dit in die Chinaans-Engelse evaluasiedokument
./bench/bench.js --local

# Druk die Precise / Search-tokeniseringstresultate vir algemene vereenvoudigde en tradisionele Chinaanse asook gemengde toetssinne uit
cargo run --profile bench -p mcut_bench -- --sample
```

## Evaluasieontwerp

- Proses-afskerming: Die verstekbeheermodus laat elke enjin 'n onafhanklike `--worker <engine>` subproses aflei om te verhoed dat interne statiese houe of gelaai woordelyste in verskillende biblioteke die stapherug en `Max RSS` met mekaar besmet.
- Geheuestatistiek: Deur 'n aangepaste `#[global_allocator]` atoomtelling word tydelik lewende stapherug, stapherugpiek en toewysingstel in regtyd ingewen, en deur `libc::getrusage` word die stelselaktuele hoogwatermerk-residente versameling (`Max RSS`) versamel.
- Skenaudekking: Tegnelyk word `mcut-stream` (verstek groot woordelys), `mcut-sm` (klein woordelys), `mcut-zh` en die hoofstroom-baselines vergelyk, met dekking van vereenvoudigde Chinaanse kort sinne (`zh_short`), vereenvoudigde Chinaanse lang stukke (`zh_doc`), tradisionele Chinaanse lang stukke (`zht_doc`), Chinaanse soekmodus (`zh_search`), Japanse lang stukke (`ja_doc`), Taise lang stukke (`th_doc`) en sewe-taal gemengde lang stukke (`mixed_doc`).
- Verwysingsreikwys: `charabia` aktiveer `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` binne die aflyn beskikbare reikwys (sonder die `japanese` en `korean` eienskappe wat tydens bou 'n groot woordelys van die internet moet laai).
