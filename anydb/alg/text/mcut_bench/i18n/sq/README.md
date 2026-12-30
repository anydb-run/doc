# mcut_bench

Mjet i pavarur benchmarkingu, i cili, nën kushte të njëjta korpusi dhe optimizimi të kompilimit, bën krahasim horizontal të prodhimtarisë, përdorimit të memorisë heap gjatë nisjes së ftohtë dhe zërit RSS të procesit për [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) dhe bibliotekat kryesore të ndarjes së fjalëve në Rust ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)).

Kjo vegël përdoret vetëm për vlerësim lokal dhe grumbullim të të dhënave; nuk publikohet jashtë.

## Mënyra e ekzekutimit

```bash
# Ekzekuton vlerësimin e rrjedhshmërisë dhe memorisë për nën-proceset e pavarura të të gjitha motoreve
cargo run --profile bench -p mcut_bench

# Del të dhënat e grumbulluara në formatin JSON për t'u konsumuar nga diagramat SVG dhe gjeneratorët e dokumenteve
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Gjen diagrama krahasuese SVG dhe i shkruan në dokumentin e vlerësimit në kinezisht dhe anglishte
./bench/bench.js --local

# Shtyp rezultatet e ndarjes fjalesh (Precise / Search) për fjali testuese të zakonshme me kinezisht të thjeshtë, tradicional dhe të përzier
cargo run --profile bench -p mcut_bench -- --sample
```

## Dizajni i vlerësimit

- Izolimi i proceseve: Në mënyrën e parazgjedhur të kontrollit kryesor, çdo motor krijon një nën-proces të pavarur `--worker <engine>`, për të shmangur ndotjen e njëpashtesë të memorisë së varrezit dhe të `Max RSS` nga keshet statike interne ose fjalorët e ngarkuar në librat e ndryshme.
- Statistikat e memorisë: Përmes numëruesit atomikë të personalizuar në `#[global_allocator]`, regjistrohet në kohë reale numri i byte-ve të gjallë të varrezit, kulmi i varrezit dhe numri i alokimeve; përmes `libc::getrusage` merret niveli më i lartë i bashkësisë rezidente aktuale të sistemit (`Max RSS`).
- Mbulesa e skenave: Krahason njëkohësisht `mcut-stream` (fjalor i madh parazgjedhur), `mcut-sm` (fjalor i vogël), `mcut-zh` me bazat kryesore, duke mbuluar fjali të shkurtra në kinezisht të thjeshtë (`zh_short`), tekste të gjata në kinezisht të thjeshtë (`zh_doc`), tekste të gjata në kinezisht tradicional (`zht_doc`), mënyrën e kërkimit në kinezisht (`zh_search`), tekste të gjata në japonishte (`ja_doc`), tekste të gjata në tailandishte (`th_doc`) dhe tekste të gjata të përzuera me shtatë gjuhë (`mixed_doc`).
- Kufijtë e krahasimit: `charabia` aktivizon veçoritë `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` në kufijtë e përdorimit offline (pa përfshirë veçoritë `japanese` dhe `korean` që kërkojnë shkarkim të fjalorëve të mëdhenj gjatë ndërimit).
