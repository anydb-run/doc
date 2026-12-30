# mcut_bench

Zana huru ya kufanya tathmini za kulinganisha, chini ya seti ileile ya maandishi na viwango vya uboreshaji wa utafsiri, inalinganisha kwa upana [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) na maktaba maarufu za Kirusi za kugawanya maandishi ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) kwa kuzingatia kasi ya utendaji, kiasi cha kumbukumbu ya heap wakati wa kuanza kwa baridi na matumizi ya RSS ya mchakato.

Zana hii hutumika kwa ukaguzi wa ndani na ukusanyaji wa data pekee; haitolewi nje.

## Mbinu za uendeshaji

```bash
# Uendeshaji wa ukaguzi wa ramu na uwezo wa kutoa wa vitambuli vya ndani vya enjinizo zote
cargo run --profile bench -p mcut_bench

# Kutoa matokeo ya kukusanya JSON kwa matumizi ya chati za SVG na mtengaji wa hati
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Kutengeneza chati za kulinganisha za SVG na kuandika katika hati za ukaguzi za Kichina na Kiingereza
./bench/bench.js --local

# Kuonyesha matokeo ya kusagata maneno ya Precise / Search ya senteni za kawaida za Kichina cha chini, cha juu, na mchanganyiko
cargo run --profile bench -p mcut_bench -- --sample
```

## Mpangilio wa ukaguzi

- Utengano wa mzunguko: Mienendo ya utawala ya chaguo-msingi ni kuzalisha `--worker <engine>` ya vitambuli vya ndani kwa kila enjinizo, ili kujikinga na ukungu wa ramu ya stack na `Max RSS` kati ya maktaba tofauti.
- Hesabu ya ramu: Kupitia `#[global_allocator]` ya kujitegemea na hesabu ya atomiki, inarekodi kimwendo mabaiti hai ya stack, kilele cha stack na idadi ya ugawaji, na kupitia `libc::getrusage` inakusanya seti ya kukaa ya ngazi ya juu ya kiwanda (`Max RSS`).
- Mwingiliano wa matukio: Kwa wakati mmoja inalinganisha `mcut-stream` (orodha kubwa ya maneno ya chaguo-msingi), `mcut-sm` (orodha ndogo ya maneno), `mcut-zh` na misingi ya kawaida, ikiwazia maneno mafupi ya Kichina cha chini (`zh_short`), maandiko marefu ya Kichina cha chini (`zh_doc`), maandiko marefu ya Kichina cha juu (`zht_doc`), mienendo ya utafutaji wa Kichina (`zh_search`), maandiko marefu ya Kijapani (`ja_doc`), maandiko marefu ya Kithai (`th_doc`) na maandiko marefu ya lugha saba mchanganyiko (`mixed_doc`).
- Mwanga wa kulinganisha: `charabia` inawasha `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` katika uwepo wa nje ya mtandao (haina sifa za `japanese` na `korean` zinazohitaji kuunganisha mtandaoni kulaza orodha kubwa ya maneno wakati wa ujenzi).
