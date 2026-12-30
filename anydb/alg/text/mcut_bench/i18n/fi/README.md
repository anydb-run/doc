# mcut_bench

Riippumaton vertailuarviointityökalu, joka vertailee samalla kielikorpuksella ja samoin kompilaation optimointiperiaattein [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) -työkalun sekä yleisimpien Rustin sanajako kirjastojen ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) suorituskykyä, käynnistysajan muistinkäyttöä ja prosessin RSS-muistin määrää.

Tämä työkalu on tarkoitettu vain paikalliseen mittaukseen ja tietojen keräämiseen; sitä ei julkaista julkisesti.

## Käyttötapa

```bash
# Suorita kaikkien moottorien itsenäisten aliprosessien muistinkäyttö- ja läpäysmittaus
cargo run --profile bench -p mcut_bench

# Tulosta JSON-mittaus tulokset SVG-kaavioiden ja dokumenttgeneraattorien käyttöön
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Luo vertailu SVG-kaavio ja tallenna se kiinalais-englanninkieliseen vertailudokumenttiin
./bench/bench.js --local

# Tulosta tyypillisten yksinkertais- ja perinteiskielisten kiinalaisten sekä kielisekaustilauseiden Precise / Search -sananjakaustulokset
cargo run --profile bench -p mcut_bench -- --sample
```

## Mittauksen suunnittelu

- Prosessieristys: oletusvalvontatilassa jokaiselle moottorille luodaan itsenäinen `--worker <engine>` aliprosessi, jotta kirjastojen sisäiset staattiset välimuistit ja lataamit sanastot eivät saasta toistensa kumulimuistia tai `Max RSS` -arvoja.
- Muistien seuranta: mukautetun `#[global_allocator]` -atomilaskurin avulla rekisteröidään reaaliajassa kumulimuistin elossa olevat tavut, kumulihuippu ja allokaatioiden määrä. Järjestelmän asukasjoukon huippuarvo (`Max RSS`) kerätään `libc::getrusage` -kutsun kautta.
- Testauskokoelmat: vertailu kattaa `mcut-stream` (oletus: suuri sanasto), `mcut-sm` (pieni sanasto), `mcut-zh` ja yleiset vertailuarvot; kohteina yksinkertaiskiinalaiset lyhyet lauseet (`zh_short`), yksinkertaiskiinalaiset pitkät tekstityöt (`zh_doc`), perinteiskieliset pitkät tekstityöt (`zht_doc`), kiinalainen hakutila (`zh_search`), japanilaiset pitkät tekstityöt (`ja_doc`), thaimaalaiset pitkät tekstityöt (`th_doc`) ja seitsemän kielen sekatietoteksti (`mixed_doc`).
- Vertailun laajuus: `charabia` käyttää offline-tilassa saatavilla olevia `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` -ominaisuuksia (ei sisällä `japanese` - ja `korean` -ominaisuuksia, jotka vaativat verkosta ladattavan suurikokoisen sanaston käännösajankohtana).
