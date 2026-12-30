# mcut_bench

Sjálfstætt viðmiðunar- og grundvallarmatstæki sem borar saman [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) og helstu orðaskiptibækur í Rust ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) í gægnastreymi, hleðsluminni við kalda ræsingu og RSS-álagi ferlis, undir sömu skilyrðum varðandi textasafn og flutningshæfingu.

Verkfærið er aðeins notað til innri staðlaðurmælinga og gögnasöfnunar og er ekki gefið út ytri.

## Notkun

```bash
# Keyra sjálfstæða undirferlis- og gagnafarmælingu fyrir allar vélar
cargo run --profile bench -p mcut_bench

# Sýna JSON-gögn fyrir SVG-myndbönd og skjalagerð
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Mynda samanburðar-SVG-myndbönd og skrá í ensk- og kínversk mælingarskjöl
./bench/bench.js --local

# Sýna Precise / Search orðaskipti fyrir almennt einfaldað og hefðbundit kínverskt og blandað prufuskilaboð
cargo run --profile bench -p mcut_bench -- --sample
```

## Mælingahönnun

- Skipting ferla: Sjálfgefin stjórnunarpáska sér til sérstaks `--worker <engine>` undirferlis fyrir hverja vél, til að koma í veg fyrir að statísk geymsla eða hlaðnar orðabækur í kjarnanum skuli drepa á þotuhólfis og `Max RSS`.
- Minnisupplýsingar: Með sjálfgerðum `#[global_allocator]` atómtöflum er rakið í rauntíma gildar þotuhólfismörg, þotuþungmörk og skiptingar, og með `libc::getrusage` er tekið inntak á raunverulegum hámarks-vistfjölda kerfis (`Max RSS`).
- Tilfelli: Samtímagreining á `mcut-stream` (sjálfgefin stór orðabók), `mcut-sm` (lítil orðabók), `mcut-zh` og helstu grundvallarmörk, sem nær yfir stuttar setningar á einföldu kínversku (`zh_short`), langan texta á einföldu kínversku (`zh_doc`), langan texta á hefðbundnu kínversku (`zht_doc`), leitgildi á kínversku (`zh_search`), langan texta á japönsku (`ja_doc`), langan texta á thai (`th_doc`) og blandaðan langan texta á sjö tungum (`mixed_doc`).
- Samanburðarsvið: `charabia` virkjar `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` innan þátta sem virka án nettengingar (ekki innifalið `japanese` og `korean` eiginleika sem krefjast nettengingar við samstilling til að sækja stórar orðabækur).
