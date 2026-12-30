# mcut_bench

Offlin mesurydd safonol sy'n cymharu'n llorweddol, o dan yr un deunydd testun a'r un gosodiadau optimeiddio cyfieithu, berfformiad [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) â phrif lyfrau gweithredu rhannu geiriau Rust ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) o ran trwyddiant, defnydd cof stack wrth gychwyn o oer, a defnydd RSS y broses.

Defnyddir yr offeryn hwn at bwrpas arholiad a chasglu data lleol yn unig; ni chaiff ei gyhoeddio allanol.

## Manylion Gweithredu

```bash
# Cysylltu gweithrediad hafn a chynnyrdd sub-proses annibynnol i bob einjin
cargo run --profile bench -p mcut_bench

# Allfori canlyniadau casglu JSON ar gyfer defnydd y diagramau SVG a'r generadur dogfennau
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Creu diagramau cymhariaeth SVG a'u hysgrifennu i ddogfennau arholi Saesneg a Chinese
./bench/bench.js --local

# Darglwyddo canlyniadau segmentu Precise / Search ar gyfer sentensiau profi Cytsineg syml, traddodiadol a chymysg
cargo run --profile bench -p mcut_bench -- --sample
```

## Dyluniad yr Arholiad

- Unigrywdd proses: y modd gweinyddwr rhagosodiadol yw darfu prosesau `--worker <engine>` annibynnol ar gyfer pob einjin, gan atal i gaffey gytol tu mewn i'r llyfrau neu ddathgyddion wedi eu llwytho gael effaith gwrthwyneb ar hafn hafnar a `Max RSS`.
- Ystadegau hafn: trwy gyfrifynnydd atomig `#[global_allocator]` addasol, cofnodi'n byw bythdegydd hafn, pig hafn a nifer y ganiatâd, ac trwy `libc::getrusage` casglu set presenol lefel uchaf y system (`Max RSS`).
- Cloi'r senariau: cymharu ar yr un pryd `mcut-stream` (dathgair fawr rhagosodiadol), `mcut-sm` (dathgair bychan), `mcut-zh` a'r sail linellol, gan gloi sentensiau byr Cytsineg syml (`zh_short`), dogfennau hir Cytsineg syml (`zh_doc`), dogfennau hir Cytsineg traddodiadol (`zht_doc`), modd chwilio Cytsineg (`zh_search`), dogfennau hir Japaneg (`ja_doc`), dogfennau hir Tâileg (`th_doc`) a ddogfen hir gymysg saith iaith (`mixed_doc`).
- Ystod cymharu: `charabia` yn galluog `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` yn ystod gweithredu all-lein (heb gynnwys nodweddion `japanese` a `korean` sydd angen lawrlwytho dathgyddion mawr drwy'r rhwydwaith yn ystod cynllunio).
