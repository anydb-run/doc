# mcut

Nullkopiering, låg minnebruk, høg gjennomstrøyming, fleirspråkleg kombinasjonsstøtte (einfaldt kinesisk, tradisjonell kinesisk, japansk, thai m.m.) for ordsplitting, retta mot fulltekstsjuk, uthevingsposisjonering og ressursavgrensa scenarier.

Nye ord og samtidige sosiale treningsord blir skorne ut naturleg utan manueller reglar (til dømes `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). For kross-skript fagord som `C++`, `Rust语言`, `GPT-4o模型`, kan heileord låsingast direkte via forbygde `.mdict`-brukarleksik.

Berre eitt samla fleirspråkleg automatiskgjenkjenningssnitt: utboksen globalt instans `MCUT` og konfigurerbar `Cutter::builder()` implementerer begge nullkostnad statisk distribusjon trait `Cut`. Kjernelogikk-crate `mcut` og valfrå modelppakkar delt på språk er heilt kopla frå kvarandre (standard innbygd stordatabase, kan òg velje litedatabase eller fullstendig fjerna ekstern montering); alle modeller via `&'static [u8]` berre-lesande skiver med trengd sideavvik-mapping, kald oppstart med null høgtilordning, inferens bruker rein kinesiske-stakk hurtigsti + `fearless_simd` vektorisert grenjeavgjering, stegetilstand `cut_each` null høgtilordning, heile biblioteket `#![forbid(unsafe_code)]`.

## Prestasjonstest

${ ./bench.md }

## Bruk og ordsplittingmodus

Følgjande døme følgjer same logikk som [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

```rust
use mcut::{
  Cut, CutMode, CutOption, Cutter, Lang, LangCut, MCUT, Model, OwnedUserDict, Token, UserDict,
};

struct LaoCut;

impl LangCut for LaoCut {
  fn matches(&self, ch: char) -> bool {
    matches!(ch as u32, 0x0E80..=0x0EFF)
  }

  fn cut_run<'a, F: FnMut(Token<'a>)>(&self, run: &'a str, _mode: CutMode, mut emit: F) {
    emit(Token::word(run, 0, run.len()));
  }
}

fn main() {
  // 1. Utboksen globalt instans MCUT demonstrerer presis, fullskjering og søkmodus
  let text = "Nanjing by Yangtze-elva bru";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Automatisk gjenkjenning av blanda språk, tradisjonell kinesisk og engelsk/tal/versjonsnummer-identifikatorar
  let mixed = "Qdrant-kode einingstest，Rust 1.85 støttar UTF-8 og GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Tradisjonell kinesisk og japansk test og Rust 1.85 blanda søkjemotor";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Null høgtilordning strekmut, held samstundes blank og interpunktjon byte-avvik
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, verda 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Forhåndsbygd nullkopierings-overskriving av .mdict-brukarordbok (støttar fagord på tvers av skriftspråk, til dømes Rust-språket / GPT-4o-modellen)
  let owned = OwnedUserDict::from_word_li(["Rust-språk", "GPT-4o-modell"]).expect("gyldig brukarordbok");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Eg likar å bruke Rust-språket til å kalla GPT-4o-modellen", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Tilkople nytt språk via LangCut, halde fram med innebygd fleirspråkleg blanda routing
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello hei Nanjing by!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Sjå nullkopiering tom-modell statistikk
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Ordsplittingmodus

- `CutMode::Precise`: Eitt-pass optimalt skjering med punktvis grenjeskår, med omsyn til thai TCC sylabelkluster-vern og brukarleksik harde grenser.
- `CutMode::Search`: På grunnlag av presise ord, supplerer ordbok-treff på 2/3-undreord for ord lengre enn 2 karakterar; lange uløyste ord utan ordbok-treffer vert splitte ved negativ terskel for svake grenser før originalet utkastast, aukar søkjamojekens invertera treffrate.
- `CutMode::Full`: Enumerer alle ordbok prefix-treff (inkludert kross-skript brukarleksik), henta for ordbok-treff analyse; uhan-karakterar utan ordbok-treff fellar attende til enkarakter, japansk til fin skriptsegment, thai til TCC-kluster.

Ikkje-mellomromsdelte språkfamiliar (koreansk, engelsk, russisk, arabisk, gresk, hebraisk, devanagari m.m.) held automatisk ordindre apostrofar, bindestrek, understrek og tusental/desimaltall-sambinding (t.d. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`) i presis og søkmodus; tal merkest samla som `TokenKind::Number`.

### Ordbok lagsvis pakkdeling og eigenskapskapp

Modellvektar er delt på «språk × skala» i 6 nullavhengig `#![no_std]` data-crate, strengt porta med `dep:` og trekt inn etter behov; i framtida trengst ikkje ordbokdata lasta på nytt når berre algoritme-crate vert oppdatert. Når same språks stor/lit eigenskap er slått på samstundes (t.d. `--all-features` eller blanda fleir-party avhengigheit), vert stor ordbok vald med additiv prioritet og linker dødekode-eliminering fjernar liti ordbok:

| Eigenskap / ordbokpakke | Ordbok / spalte-skala | Opprinnleg storleik | Kompakt nedlasting (`gz`) | Bevart evaluerings `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, standard） | 158,000 ord / 328,032 slår | 4.15 MiB | 2.12 MiB | enkl kinesisk `0.9804`（grense `0.9930`）· tradisjonell kinesisk `0.9591` |
| `mcut_ja`（`ja`, standard） | 60,000 ord / 161,960 slår | 2.09 MiB | 1.03 MiB | japansk `0.9843`（grense `0.9943`） |
| `mcut_th`（`th`, standard） | 35,000 ord / 158,360 slår | 1.99 MiB | 1.00 MiB | thailandsk `0.9214`（grense `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48,000 ord / 101,360 slår | 1.35 MiB | 0.68 MiB | enkl kinesisk `0.9162`（grense `0.9695`）· tradisjonell kinesisk `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25,000 ord / 60,328 slår | 0.82 MiB | 0.39 MiB | japansk `0.9816`（grense `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24,000 ord / 108,576 slår | 1.37 MiB | 0.68 MiB | thailandsk `0.9015`（grense `0.9629`） |

- Standard egenskapar: `default = ["global", "lg"]` (aktiverer global `MCUT` og store ordbøker for `zh`/`ja`/`th`; dei tre språka til saman gir `8.23 MiB` rå / `4.15 MiB` `gz`-nedlasting).
- Lette kantarbygge: `default-features = false, features = ["global", "sm"]` (tre språk litedatabase samla `3.54 MiB` opprinnleg / `1.76 MiB` `gz` nedlasting).
- Språksnedre og blanding: støttar å slå på berre `zh`, eller blande som `["global", "zh", "ja-sm"]`.
- Eksternt null-innbygd: `default-features = false` innbygger heilt ingen model og `MCUT`, saman med `Model::from_slice` / `UserDict::from_slice` nullkopiering mapping av køyringstidas `mmap`-skiver; når ein overraskar eit språk via `Cutter::builder().with_model(model)`, vert tilhørande innebygd `.rodata`-side heilt ikkje tilgjeengeleg.

## Ordsplittingeffekt for vanlege kinesiske setningar

Føljande er `mcut_bench -- --sample` målt `MCUT` output under vanlege kinesiske tvetydige setningar, tradisjonelle setningar og fleirspråklege blanda setningar:

| Opprinnleg | Precis modus | Søkmodus |
|---|---|---|
| Nanjing by Yangtze-elva bru | Nanjing by / Yangtze-elva bru | Nanjing / Nanjing by / Yangtze / bru / Yangtze-elva bru |
| Dei gifte og dei som enno ikkje er gifte | gifte / dei / og / enno ikkje / gifte / dei | gifte / dei / og / enno ikkje / gifte / dei |
| Forsking på livets opphav | forsking / liv / sitt / opphav | forsking / liv / sitt / opphav |
| Bordtennisball-auksjonen er over | bordtennisball / auksjon / over | pingpong / bordtennisball / auksjon / over |
| Regnvêrsdag held gjesten, himmelen held ein ikkje | regnvêrsdag / held / gjest / himmel / held person / held ikkje | regnar / regnvêr / regnvêrsdag / held / gjest / himmel / held person / held ikkje |
| Kvar månad når kvinnelege funksjonærar i industri- og informasjonsteknologiavdelinga passerer underordna seksjonar, må dei personleg forklare installasjonen av teknisk komponent som 24-ports svitsj osv. | industri / informasjon / kvinneleg / funksjonær / kvar månad / passerer / underordna / seksjon / alle / må / personleg / forklare / 24 / port / svitsj / osv. / teknisk / komponent / av / installasjon / arbeid | industri / informasjon / kvinneleg / funksjonær / kvar månad / passerer / underordna / seksjon / alle / må / personleg / forklare / 24 / port / veksling / svitsj / osv. / teknologi / teknisk / komponent / av / installasjon / arbeid |
| Kinas folkebank kunngjer senking av innskotsreserverenta | Kinas folkebank / kunngjer / senkjer / innskot / reserve / rate | Kina / landsmenn / folk / bank / kinesarar / Kinas folkebank / kunngjer / senkjer / innskot / førebuing / reserve / rate |
| Rust 1.85 støttar UTF-8, GPT-4o og v1.20.3 høg yting fulltekstsøk | Rust / 1.85 / støttar / UTF-8 / GPT-4o / og / v1.20.3 / høg yting / fulltekst / søk | Rust / 1.85 / støttar / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / og / v1.20.3 / v1 / 20 / 3 / yting / høg yting / fulltekst / søk |
| Eg brukar C++ og Rust-språket til å utvikle søkjemotor | eg / brukar / C / og / Rust / språk / utviklar / søkjemotor | eg / brukar / C / og / Rust / språk / utviklar / søk / indeks / motor / søkjemotor |
| I dag går til Nanjing by Yangtze-elva bru. I morgon er test i Tokyo. | i dag / går / Nanjing by / Yangtze-elva bru / i morgon / er / Tokyo / i / test / gjer / høfleg | i dag / går / Nanjing / Nanjing by / Yangtze / bru / Yangtze-elva bru / i morgon / er / Tokyo / i / test / del / test / gjer / høfleg |
| Tradisjonell kinesisk søkjemotor og kunstig intelligens database system | tradisjonell / kinesisk / søk / motor / og / kunstig intelligens / database / system | tradisjonell / kinesisk / søk / motor / og / kunstig / intelligens / kunstig intelligens / data / database / system |
| Taipei byregjering fremjar høghastigheitsjernbane og naturleg språkhandsamingsteknologi | Taipei by / regjering / fremjar / høghastigheitsjernbane / og / naturleg språk / handsaming / teknologi | Taipei / Taipei by / regjering / fremjar / høghastigheit / jernbane / høghastigheitsjernbane / og / naturleg / språk / naturleg språk / handsaming / teknologi |
| Blanda søkemotor for tradisjonell kinesisk, japansk テスト og Rust 1.85 | Tradisjonell / kinesisk / og / japansk / språk / テスト / samt / Rust / 1.85 / blanda / søke / motor | Tradisjonell / kinesisk / og / japansk / språk / テス / スト / テスト / samt / Rust / 1.85 / blanda / søke / motor |

Nyord og aktuelle sosiale nøkkelord kan likegjein skiljast naturleg utan manuelle reglar (til dømes `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). For fagord som spenner over fleire skriftsystem, som `C++`, `Rust语言`, `GPT-4o模型` m.m., kan ein direkte låse heile orda ved hjelp av førebygde `.mdict`-brukarleksikon (sjå steg 4 i avsnittet ovanfor).

## Algoritme og design

- Blokkvektorisert punktvis lineær klassifisering (PLC): med inspirasjon frå [Vaporetto](https://arxiv.org/abs/2406.17185) modellerer vi tokenisering som lineær skåring for kvart teikngap, og fjernar heilt Viterbi-gitteret og dei dynamiske arrayane på heapen. Den ordinære vegen nyttar ein fast, samanhengande stackbuffer med 128 spor og batchvis grensefastsetjing med `i16x8`-prefiksklypping frå [fearless_simd](https://crates.io/crates/fearless_simd); korte setningar med berre BMP-hanzi fell vidare inn i ein minimalistisk stacksnøggveg, blir dekodde direkte i steg på 3 byte, med HAN4-typebias førehandsfolda, og nyttar, etter matematisk prov på at det ikkje oppstår `i16`-overflyt, enkeltinstruksjonsakkumulering med `wrapping_add`, med konstant ekstra arbeidsminne $O(1)$. `Search`-modusen brukar på nytt treffa frå ordboka for 2/3 teikn som vart lagra i `u64`/`u128`-bitmasker i skåringsfasen, og slepp dermed eit nytt tabelloppslag for lange ord.
- 8-spors SWAR SwissTable-samansmelta prefikstre (`FusedTrie`): slår saman enkeltteiknvekter, 2/3-gramvekter og to-nivå-ordboksprefiksmatching i éin statisk nullkopistruktur, og validerer ved lasting i utdrag etter faste sporgrupper, noko som unngår segmenterings- og divisjonskostnader i den heite vegen. BMP-hanzi i heite soner blir kartlagde i eitt steg til ein kompakt 14-bit teikn-ID via ein direkteindeksert array; ein 4-byte enkeltteiknvektstabell ligg fast i L1-cache; overgangsspor med djupne ≥ 2 nyttar parallell samanlikning av carryfrie SWAR 7-bit-etikettar i `u64`, med 8 spor per gruppe, og om lag 95 % av oppslaga utan treff blir avslutta så snart kontrollbyten for enkeltteiknet er lasta, utan å røra hovudsporstabellen; indre nodar har i tillegg eit 20-bit Bloom-filter for barneknutar og 2-bit-nivåbitar for sterkt/svakt hierarki i ordlista, kombinert med programvareprefetch fire teikn framover for å maskere minnetilgangslatens.
- SIMD setninggren-skanning og kross-skript routing: Dokument utan kana verkar via `fearless_simd` `u8x16` heilsegment hurtigavgjering som direkte hoppar over setningsvis kutting, CJK-interpunksjon og breisymbol via intervall hurtigsti som unngår Unicode lagslågtabell; dokument med kana kombinerer kana og 515 kinesisk-japansk eksklusive karakterar (`O(1)` kompiltertid `[u64; 328]` bitmap-oppslag) for automatisk avgjering av kinesisk, japansk eller blanda setningssegment routing.
- Samla nullkostnad trait-abstraksjon: `Cut` samla `MCUT`, `Cutter`, `PlcSegmenter` inngangar, `LangCut` og `LangPack` utvidar nye språk via kompiltertid generisk kjede `LangChain<L, E>` (eller skive/`Vec`), nullstorleik plassholdar `NoLang::IS_EMPTY` eliminerer overflødig greining ved kompiltertid.
- `.mcut` og `.mdict` binærformat: `.mcut` (80-byte filhovud med 30-byte dobbeltsjikt ordbok-vektar + typetabell + `FusedTrie`) og `.mdict` (32-byte filhovud + blanda skriptmarker + Daciuk minimal ringfri FST) har alle magisk tal, lastetids ut-området kontroll og `ihash::hash32` kontrollsum, ved godkjend kontroll kan nullkopiering refererast.

## Avline-trening og forbygde leksik

Dei førebygde leksikona itererast kontinuerleg, og korpusdata oppdaterast raskare enn tradisjonelle statiske ordbøker: ut over grunnlagssorpus frå `Ultra-FineWeb-zh`, `FineWeb-2` og Universal Dependencies vert det også kopla inn sanntidsnøkkelord frå [Bluesky](https://bsky.network/), det sanne sosiale nettverket, slik at samtidsnyord som `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` blir skilt presist rett ut av boksen.

Fullstendig korpus, crawler og treningsverktøy er uavhengig hosta på [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Sosial korpusinnsamling basert på PageRank (`mcut_train crawl`): Bygger fleirspråklege følgjerelasjonsgrafar ved å kombinere sanntidstrømingar og temaseed, filtrerer aktive konton med temasensitiv Personalized PageRank (standard `min_follower = 10`; enkla og tradisjonell kinesisk utan øvre grense – så mykje ein kan hente), og etter at lågaktivitet og følgjarsving er filtra vekk, lagrar ein eitt [NestedText](https://nestedtext.org/)-fil (`.nt`) per person i språkskilte mappar etter `data/{zh,zh-TW,ja,th}`; før skriving vert duplikat originalinnlegg og SimHash automatisk fjerna innanfor same forfattar, og inkrementell oppdatering frå avbrutingspunkt etter `last_rkey` er støtta.
- Semantisk hashing-deduplikasjon (`mcut_train dedup`): Brukar 64-bit Charikar SimHash og 5-segment LSH (Hamming-avstand ikkje over 4 for likt) for kryss-innlegg dedup og splitting i uavhengige setningar, samstundes utkast korpusstraum med forfattaridentitet for å måla tvers-forfattar distribusjon.
- Tostraum uovervaka nyord-gruving (`mcut_train mine`): Smeltar flersjard nettstadeskorpus og sosial fleir-forfattar korpusstraum, kombinera Min-Split gjensidig informasjon (PMI), venstre/høgre grein-entropi ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), nabo-kont ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) og C-value undertekst absorpsjon korreksjon for å oppdaga nye ord, og via `filter/*.txt` og manual ordbok-oditt filtrera fragment og støy.
- AutoPhrase ordklasse-grense + ordnivå MDL EM sjølvdestilling (`mcut_train em-segment`): Bygger på [AutoPhrase](https://arxiv.org/abs/1702.04457) og Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), berre høg kohesjonn nye ord som går gjennom ordklasse-grense og ordnivå MDL kompresjonsvinn-test vert innslaga i ordbok, køyrer 3 rundar EM Viterbi om-skjering og via OpenCC (`s2twp`/`s2hk`) og sanne tradisjonelt kinesisk sosialt nyord fusjon generera dobbeltsjikt kjernen/utvida ordbok.
- L1-L2 lineær SVM og innverknadskapp (`mcut_train train`): Koordinatefall for å løyse L1-regularisert L2-tap lineær SVM, frekvensvekta innverknadsgrad $\sum |w| \cdot \sqrt{f}$ for å filtrera høgvinande n-gram og kvantisera pakka som `.mcut`.

Når ein må periodisk henta nyaste sosialt korpus og om-trena for å oppdatere leksik, følgjer ein stega under:

```bash
# 1. Klon uavhengig korpus og treningsrepo
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. PageRank-basert inkrementell henta nyaste Bluesky korpus til data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semantisk hashing-dedup, tostraum nyord-gruving, EM om-skjering og om-trena 6 nivå modell til mcut_dict
./script/train_all.sh

# 4. Oditt nyaste OOV-ordbok og gamal/nye modell ordsplitting samanlikning (legg støyord til filter/zh.txt og køyr om)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Kompiler tekstleksik til nullkopiering .mdict binærleksik, eller sjå modell/leksik statistikk
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Prestasjonstest detaljar

${ ./bench/detail.md }
