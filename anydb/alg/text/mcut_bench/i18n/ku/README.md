# mcut_bench

Amûreke serbixwe ya nirxandina benchmarkê ye ku di bin şertên heman korpusê û optimîzasyona derxistinê de, bi awayekî asoyî [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) bi pirtûkxaneyên sereke yên parçekirina peyvên Rustê ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) li aliyê kapasîteya dermankirinê, bîra heapê ya destpêka sar û xerckirina RSS a pêvajoyê berawird dike.

Ev amûr tenê ji bo pîvîn û berhevkirina daneyan li cihê xwe ye, nayê belavkirin.

## Rêbaza Çalakkirinê

```bash
# Pîvîna bîr û lêçûna pêvajoyên binî yên serbixwe ji bo hemû motoran
cargo run --profile bench -p mcut_bench

# Derxistina encamên berhevkirina JSON ji bo karûbariya nexşeyên SVG û çêkerên belgeyê
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Çêkirina nexşeyên beraweriya SVG û nivîsandina wan di belgeyên pîvînê de bi Çînî û Îngilî
./bench/bench.js --local

# Çapkirina encamên parçeyandina peyvî ya Precise / Search ji bo gotinên testê yên gelemperî yên Çîniya sade, Çîniya klasîk û tevlihevî
cargo run --profile bench -p mcut_bench -- --sample
```

## Sêjaneya Pîvînê

- Veqetandina pêvajoyê: Di moda sereke ya berê de, ji bo her motorê pêvajoyeke binî ya serbixwe ya `--worker <engine>` tê afirandin, da ku cache'ên statîk ên navxweyî yên pirtûkxaneyan an fêrbûyên barikirî bîra heap û `Max RSS` ne xerab bikin.
- Hesabkirina bîr: Bi hejmarbira atomî ya `#[global_allocator]` ya xwerû, biyanîya zindî ya heap, lûtkeya heap û hejmara belavkirinê bi awayê rastîn tên tomarkirin, û bi `libc::getrusage` koma mayandina asta bilind a rastîn a sîstemê (`Max RSS`) tê berhevkirin.
- Girtina senaryoyan: Bi hev re beraweriya `mcut-stream` (fêrbûya mezin a berê de), `mcut-sm` (fêrbûya biçûk), `mcut-zh` û baskanên standard, ku qada gotinên kurt ên Çîniya sade (`zh_short`), nivîsarên dirêj ên Çîniya sade (`zh_doc`), nivîsarên dirêj ên Çîniya klasîk (`zht_doc`), moda lêgerîna Çîni (`zh_search`), nivîsarên dirêj ên Japoneyî (`ja_doc`), nivîsarên dirêj ên Taylandî (`th_doc`) û nivîsarên dirêj ên tevlihevî yên hez ziman (`mixed_doc`) digire.
- Qada beraweriya: `charabia` di çerçeweya bê-internetê de xwediyê `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` dike (xasiyetên `japanese` û `korean` ku di dema avakirinê de hewceyî dakêşîna fêrbûyên mezin ji torê in, nayên têxinê).
