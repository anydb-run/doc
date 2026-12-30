# mcut_bench

Savarankiškas bazinis vertinimo įrankis, naudojantis tą pačią kalbos medžiagą ir kompiliavimo optimizavimo parametrus, horizontaliai lygina [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) bei populiariausias Rust žodžių skaidymo bibliotekas ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) pagal našumą, pradinio paleidimo krūvos atminties kiekį ir proceso RSS užimtumą.

Šis įrankis skirtas tik vietiniam vertinimui ir duomenų rinkimui, viešam skelbimui nepaskirtas.

## Paleidimo būdas

```bash
# Paleisti visų variklių nepriklausomų podrosių atminties ir pralaidumo vertinimą
cargo run --profile bench -p mcut_bench

# Išvesti JSON formatu surinktus rezultatus, skirtus SVG diagramoms ir dokumentų generatoriui
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Generuoti palyginamąją SVG diagramą ir užrašyti į vertinimo dokumentą kinų ir anglų kalbomis
./bench/bench.js --local

# Spausdinti tipinių paprastosios ir tradicinės kinų kalbos bei mišrių testinių sakinių „Precise / Search" žodžių skaidymo rezultatus
cargo run --profile bench -p mcut_bench -- --sample
```

## Vertinimo projektas

- Proceso izoliacija: numatytasis pagrindinio valdytojo režimas kiekvienam varikliui generuoja nepriklausomą `--worker <engine>` podrosę, kad skirtingų bibliotekų vidinės statinės talpyklos ar įkelti žodynai tarpusavyje netrėktų krūtinės atminties ir `Max RSS`.
- Atminties statistika: per prisitaikytus `#[global_allocator]` atominius skaitiklius realiuoju laiku fiksuojami gyvos krūtinės baitai, krūtinės pikas ir priskyrimų skaičius, o per `libc::getrusage` renkamas sisteminis faktinis aukščiausios pakopos rezidentinis rinkinys (`Max RSS`).
- Scenarijų apimtis: vienu metu palyginami `mcut-stream` (numatytoji didžioji žodyno lentelė), `mcut-sm` (maža žodyno lentelė), `mcut-zh` ir pagrindiniai etalonai, apimantys trumpus paprastosios kinų kalbos sakinius (`zh_short`), ilgus paprastosios kinų kalbos tekstus (`zh_doc`), ilgus tradicinės kinų kalbos tekstus (`zht_doc`), kinų kalbos paieškos režimą (`zh_search`), ilgus japonų kalbos tekstus (`ja_doc`), ilgus tailiečių kalbos tekstus (`th_doc`) ir mišrius septynių kalbų ilguosius tekstus (`mixed_doc`).
- Palyginimo ribos: `charabia` be interneto ryšio įgalina `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` (neįtraukiami `japanese` ir `korean` funkcijos, kurioms sukant reikalingas internetas didelio žodyno atsisiuntimui).
