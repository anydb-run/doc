# mcut_bench

Neatkarīgs veiktspējas testēšanas rīks, kas, izmantojot vienu un to pašu tekstu kopu un kompilācijas optimizācijas parametrus, horizontāli salīdzina [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) ar populārākajām Rust valodas teksta sadalīšanas bibliotēkām ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)), analizējot to caurlaides spēju, aukstās palaišanas kaudzes atmiņas patēriņu un procesa RSS aizņemtību.

Šis rīks ir paredzēts tikai lokālai novērtēšanai un datu savākšanai; to neizdod ārpusē.

## Palaišanas veids

```bash
# Palaist visu dzinēju neatkarīgo apakšprocesa atmi un caurlaidas atskaite
cargo run --profile bench -p mcut_bench

# Izved JSON savāktos rezultātus SVG diagrammu un dokumentu ģeneratoriem apstrādei
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Ģenerē salīdzinošas SVG diagrammas un ieraksta tās ķīniešu-angļu valodu novērtēšanas dokumentos
./bench/bench.js --local

# Izdruka Precise / Search vārdu sadalīšanas rezultātus par bieži sastopamiem vienkāršās un tradicionālās ķīniešu valodas un jauktiem testu teikumiem
cargo run --profile bench -p mcut_bench -- --sample
```

## Novērtēšanas dizains

- Procesu izolācija: noklusējumā vadības režīms katram dzinējam izveido neatkarīgu `--worker <engine>` apakšprocesu, lai novērstu dažādu bibliotēku iekšējo statisko kešatmiņu vai ielādēto vārdnīcu savstarpēju kaudes atmi un `Max RSS` piesārņojumu.
- Atmi statistika: pielāgots `#[global_allocator]` ar atomārskaitītājiem reāllaikā fiksē dzīvās kaudes bāzes, kaudes maksimumu un piešķieršanas reižu skaitu, savukārt `libc::getrusage` savāc sistēmas faktiskā augstā līmeņa rezidento kopa (`Max RSS`).
- Scenāriju pārklājums: vienlaicīgi salīdzina `mcut-stream` (noklusējumā liela vārdnīca), `mcut-sm` (maza vārdnīca), `mcut-zh` un izplatītās atskaite, aptverot vienkāršās ķīniešu valodas īsos teikumus (`zh_short`), vienkāršās ķīniešu valodas garos dokumentus (`zh_doc`), tradicionālās ķīniešu valodas garos dokumentus (`zht_doc`), ķīniešu valodas meklēšanas režīmu (`zh_search`), japāņu valodas garos dokumentus (`ja_doc`), thai valodas garos dokumentus (`th_doc`) un septiņu valodu jauktus garus dokumentus (`mixed_doc`).
- Salīdzinājuma diapazons: `charabia` bezsaistes pieejamajā diapazonā aktivizē `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` (neieskaitot `japanese` un `korean` īpašības, kas kompilācijas laikā prasa interneta pieslēgumu lielu vārdnīcu lejupielādei).
