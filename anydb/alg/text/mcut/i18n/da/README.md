# mcut

Zero-copy, lav hukommelsesforbrug, høj gennemstrømning, understøtter blandedt flersproget (forenklet kinesisk, traditionel kinesisk, japansk, thai m.fl.) segmentering, rettet mod fuldtekstsøgning, højlysning og ressourcebegrænsede scenarier.

Nye ord og kontemporære sociale trendord segmenteres naturligt uden manuelle regler (fx `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). For skrifttværsnende fagspecifikke termer som `C++`, `Rust语言`, `GPT-4o模型` kan forudbyggede `.mdict`-brugerordbøger låse hele ord direkte.

Udsletter kun et samlet auto-detektionsinterface til flere sprog: den færdigudviklede globale instans `MCUT` og den konfigurerbare `Cutter::builder()` implementerer begge zero-cost statisk distribueret trait `Cut`. Kernalogik-crate `mcut` er fuldstændig adskilt fra valgfri modelpakker opdelt efter sprog (standardindstilling indbygger stort ordforråd; alternativt småt ordforråd eller fuldstændig fjernelse med eksternt montering); alle modeller mappes via `&'static [u8]` read-only slices fault-on-demand, nul heap-allokering ved kolddstart, inferens bruger ren CJK-stak-snedvej + `fearless_simd` vektoriseret grænsebetingelse, steady-state `cut_each` nul heap-allokering, hele biblioteket `#![forbid(unsafe_code)]`.

## Præstationsevurdering

${ ./bench.md }

## Brugsvejledning og tokeniserings tilstande

Nedenstående eksempel følger samme logik som [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Den færdigudviklede globale instans MCUT demonstrerer præcis, fuldstændig opdeling og søgetilstand
  let text = "Nanjings Yangtze-flodbro";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Automatisk genkendelse af blandede sprog, traditionel kinesisk og engelske/tallige/versionsnumre-identifikatorer
  let mixed = "Enkelttest i Qdrant-kode, Rust 1.85 understøtter UTF-8 og GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Traditionel kinesisk og japansk test samt Rust 1.85 blandedt søgemaskine";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Nul heap-allokering strømsudgave med bevaring af mellemrum og tegns byte-afstande
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hej, verden 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Forudbygget .mdict zero-copy brugerordbogsoverridering (understøtter tværskriftspecialter som Rust-sprog / GPT-4o-model)
  let owned = OwnedUserDict::from_word_li(["Rust-sprog", "GPT-4o-model"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Jeg kan lide at bruge Rust til at opkalde GPT-4o-model", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Tilslut nye sprog via LangCut, bevar indbygget multilingvialt blandet rute
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hej ສະບາຍດີ Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Vis zero-copy tom model statistik
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Tokeniserings tilstande

- `CutMode::Precise`: Enkelt-basis optimal opdeling baseret på punktvis grænsepoint, med beskyttelse af thai TCC-sylabe-klaser og brugerordbogs hårde grænser.
- `CutMode::Search`: På baggrund af præcise ord suppleres ord med længde over 2 tegn med ordbogstreffende 2/3-tegn delord; lange uindtægnede ord uden ordbogsdeltreffet opdeles ved negativ tærskel og de svage grænser, hvorefter det oprindelige ord udsendes for at forbedre søgemaskinens inverterede indeksdækning.
- `CutMode::Full`: Enumerer alle ordbogsprefixmatch (inkl. tværskriftbrugerordbøger), egnet til ordbogstreffeanalyse; CJK-tegn uden ordbogstreffet opdeles som enkelte tegn, japansk som fine skriftsegmenter, thai som TCC-klaser.

Ikke-mellemrumssepareret sprogfamilier (koreansk, engelsk, russisk, arabisk, græsk, hebraisk, devanagari m.fl.) bevarer automatisk apostroffer, bindestreger, understreger og tusindtals/decimalpunktsforbindelser inden for ord i præcis og søgetilstand (f.eks. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`); tal markeres ensartet som `TokenKind::Number`.

### Hierarkisk opdeling af ordforråd og feature-trimming

Modelvejede opdeles efter »sprog × størrelse« i 6 zero-afhængige `#![no_std]` data-crates, streng gate-styring via `dep:` efter behov; senere opgradering af kun algoritme-crate kræver ikke gen-nedlasting af ordbogsdata. Når samme sprogs store/små features er aktiveret samtidigt (f.eks. `--all-features` eller blandede afhængigheder), prioriteres det store ordforråd additivt og linkeren fjerner det lille via dead code elimination:

| Feature / ordbogspakke | Ordforråd / slot-størrelse | Oprindelig størrelse | Komprimeret download (`gz`) | Bevaret evaluering `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, forvalgt） | 158.000 ord / 328.032 slots | 4,15 MiB | 2,12 MiB | Forenklet `0,9804`（grænse `0,9930`）· Traditionel `0,9591` |
| `mcut_ja`（`ja`, forvalgt） | 60.000 ord / 161.960 slots | 2,09 MiB | 1,03 MiB | Japansk `0,9843`（grænse `0,9943`） |
| `mcut_th`（`th`, forvalgt） | 35.000 ord / 158.360 slots | 1,99 MiB | 1,00 MiB | Thai `0,9214`（grænse `0,9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48.000 ord / 101.360 slots | 1,35 MiB | 0,68 MiB | Forenklet `0,9162`（grænse `0,9695`）· Traditionel `0,8863` |
| `mcut_ja_sm`（`ja-sm`） | 25.000 ord / 60.328 slots | 0,82 MiB | 0,39 MiB | Japansk `0,9816`（grænse `0,9933`） |
| `mcut_th_sm`（`th-sm`） | 24.000 ord / 108.576 slots | 1,37 MiB | 0,68 MiB | Thai `0,9015`（grænse `0,9629`） |

- Standardfunktioner: `default = ["global", "lg"]` (aktiverer globalt `MCUT` samt store ordbøger for `zh`/`ja`/`th`; totalt for alle tre sprog `8,23 MiB` rå / `4,15 MiB` `gz`-download).
- Letvægtskantopbygning: `default-features = false, features = ["global", "sm"]` (tre sprog små ordbøger i alt `3.54 MiB` rå / `1.76 MiB` `gz`-download).
- Sprog-specifik reducering og blanding: understøtter enkelt `zh` eller blanding som f.eks. `["global", "zh", "ja-sm"]`.
- Ekstern zero-embedding: `default-features = false` indbygger ingen model og ingen `MCUT`, kombineret med `Model::from_slice` / `UserDict::from_slice` for direkte zero-copy mapping af kører_tid `mmap` slices; ved overstyring af et sprog via `Cutter::builder().with_model(model)` tilsvarende indbyggede `.rodata` sider bliver slet ikke adspurgt.

## Tokeniseringsresultater for almindelige kinesiske sætninger

Følgende er faktisk målt `MCUT`-output fra `mcut_bench -- --sample` på almindelige kinesiske tvetydige sætninger, traditionelle sætninger og multilingvialt blandede sætninger:

| Originaltekst | Precise-tilstand | Search-tilstand |
|---|---|---|
| Nanjings Yangtze-flodbro | Nanjing / Yangtze-flodbro | Nanjing / Nanjing / Yangtze / storbro / Yangtze-flodbro |
| De gifte og de endnu ugifte | gifte / de / og / endnu / ugifte / de | gifte / de / og / endnu / ugifte / de |
| Forskning i livets oprindelse | forskning / livets / oprindelse | forskning / livets / oprindelse |
| Bordtennis-auktionen er afsluttet | bordtennis / auktion / afsluttet | bord / bordtennis / auktion / afsluttet |
| Regndagen holder gæsten, dagholderen holder ikke | regndag / hold / gæst / dag / hold person / ikke hold | regn / regndag / regndag / hold / gæst / dag / hold person / ikke hold |
| IT-afdelingens unge kontorchef giver hver måned mundtligt instrukser om installation af 24 skiftstransformatorer og tekniske komponenter | IT / afdelingens / unge / kontorchef / hver / måned / giver / under / afdelinger / skal / mundtligt / instrukser / 24 / stk. / skiftstransformatorer / mm. / tekniske / komponenter / installation / arbejde | IT / afdelingens / unge / kontorchef / hver / måned / giver / under / afdelinger / skal / mundtligt / instrukser / 24 / stk. / skift / skiftstransformatorer / mm. / teknik / tekniske / komponenter / installation / arbejde |
| Kinas Folkebank annoncerer nedsættelse af reservekravsprocenten | Kinas Folkebank / annoncerer / nedsættelse af / indlån / reserver / sats | Kina / kinas / folk / bank / kineser / Kinas Folkebank / annoncerer / nedsættelse af / indlån / reserve / reserver / sats |
| Rust 1.85 understøtter UTF-8, GPT-4o og v1.20.3 højtydende fuldtekstsøgning | Rust / 1.85 / understøtter / UTF-8 / GPT-4o / og / v1.20.3 / højtydende / fuldtekst / søgning | Rust / 1.85 / understøtter / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / og / v1.20.3 / v1 / 20 / 3 / ydeevne / højtydende / fuldtekst / søgning |
| Jeg udvikler søgemaskine med C++ og Rust-sprog | jeg / bruger / C / og / Rust / sprog / udvikler / søgemaskine | jeg / bruger / C / og / Rust / sprog / udvikler / søg / indeks / motor / søgemaskine |
| I dag går jeg til Nanjings Yangtze-flodbro. I morgen tester vi i Tokyo. | i dag / går / Nanjing / Yangtze-flodbro / i morgen / - / Tokyo / - / test / -er / - | i dag / går / Nanjing / Nanjing / Yangtze / storbro / Yangtze-flodbro / i morgen / - / Tokyo / - / tes / t / test / -er / - |
| Traditionel kinesisk søgemaskine og kunstig intelligens database-system | traditionel / kinesisk / søge / maskine / og / kunstig intelligens / database / system | traditionel / kinesisk / søge / maskine / og / kunstig / intelligens / kunstig intelligens / data / database / system |
| Taipeh bystyre fremmer hurtigtog og naturlig sprogbehandling | Taipeh / bystyre / fremmer / hurtigtog / og / naturlig sprogbehandling / teknik | Taipei / Taipeh / bystyre / fremmer / hurtig / tog / hurtigtog / og / naturlig / sprog / naturlig sprogbehandling / behandling / teknik |
| Traditionelt kinesisk og japansk test samt Rust 1.85 blandet søgemaskine | Traditionelt / kinesisk / og / japansk / sprog / test / samt / Rust / 1.85 / blandet / søge / maskine | Traditionelt / kinesisk / og / japansk / sprog / テス / スト / テスト / samt / Rust / 1.85 / blandet / søge / maskine |

Nye ord samt samtidsmæssige sociale medier-begreber kan ligeledes segmenteres naturligt uden manuelle regler (f.eks. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). For skrifttværende fagudtryk som `C++`, `Rust语言` og `GPT-4o模型` kan helord sikres direkte via forudkonstruerede `.mdict`-brugerordbøger (se punkt 4 i forrige afsnit).

## Algoritme og design

- Blok-vektorisering, punktvis lineær klassifikation (PLC): Inspireret af [Vaporetto](https://arxiv.org/abs/2406.17185) modellerer metoden tokenisering som lineær scoring i hver karakterafstand og eliminerer Viterbi-gitter samt dynamiske heap-arrays fuldstændigt. Den almindelige sti bruger en fast 128-slot kontinuerlig stakbuffer sammen med [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` prefix-klip til batchegransebestemmelse; rene BMP-kinesiske kort sætninger falder yderligere ind på en minimal stak-hurtigsti, hvor decoding sker direkte i 3-byte steg, `HAN4` typebias forudfolding udføres, og single-instruction `wrapping_add`-akkumulation anvendes under den matematisk beviste forudsætning om fravær af `i16`-overflow — konstant ekstra arbejdsminde $O(1)$. `Search`-tilstand genbruger 2/3-ords leksikon-hits, indskrevet i `u64`/`u128` bitmasker under scoringfasen, og undgår dermed sekundær opslagning for lange ord.
- 8-slot SWAR SwissTable-fusioneret prefixtræ (`FusedTrie`): Fusionerer enskilte tegnvægte, 2/3-gram-vægte og to-niveaus leksikon prefix-match i én statisk zero-copy-struktur og validerer ved faste slotgruppe-skiver under indlæsning, så segmentering og divisions-overhead i den varme sti undgås. BMP-kinesiske tegn i varmesonen mapper med ét træk fra en direkte adgangs-array til 14-bit kompakte karakter-ID'er; den 4-byte enskilte tegnvægttabel er permanent placeret i L1-cache; overgangsslotte med dybde ≥ 2 bruger `u64` carry-free SWAR 7-bit etiketsamlet sammenligning pr. gruppe på 8 slotte, hvor ca. 95 % af de utilsatte opslag afsluttes efter læsning af det enkelte kontrol-byte uden at røre hovedslottetabelen; indre noder er yderligere udstyret med 20-bit barn-node Bloom-filter og 2-bit leksikon-styrke-hivebit, kombineret med software-prefetching 4 ord i forvejen for at maskere hukommelsesadgangsforsinkelse.
- SIMD sætninggrænse scanning og tværskrift rute: Dokumenter uden kana detekteres hurtigt via `fearless_simd` `u8x16` hele-segment hurtig afgørelse og springer over sætningsopdeling; CJK tegn og fulde-bredde symboler via interval-snedvej undgår langsom Unicode tabellookup; dokumenter med kana kombineres kana med 515 Japan-Kina udelukkende CJK-tegn (`O(1)` kompiltid `[u64; 328]` bitmappetabel) automatisk afgør kinesisk, japansk eller intra-sætning blanding rute.
- Samlet zero-cost trait-abstraktion: `Cut` unificerer `MCUT`, `Cutter`, `PlcSegmenter` indgange; `LangCut` og `LangPack` udvider nye sprog via kompiltid generic kæde `LangChain<L, E>` (eller slice/`Vec`); zero-size placeholder `NoLang::IS_EMPTY` eliminerer overflødige grene ved kompilation.
- `.mcut` og `.mdict` binærformater: `.mcut` (80-byte filheader med 30-byte to-lags ordbogsvægte + typetabel + `FusedTrie`) og `.mdict` (32-byte filheader + mixed-skript markør + Daciuk minimal acyclisk FST) bærer alle magic numbers, load-tid out-of-bounds validering og `ihash::hash32` checksum; ved validering gennemgik kan zero-copy referencer bruges direkte.

## Offline træning og forudbyggede ordbøger

De forudkonstruerede ordbøger itereres løbende, og korpusset opdateres mere tidligt end traditionelle statiske ordbøger: Ud over de grundlæggende korpora `Ultra-FineWeb-zh`, `FineWeb-2` og Universal Dependencies tilsluttes også [Bluesky](https://bsky.network/) som kilde til reelle sociale medier-keywords i realtid, så samtidsmæssige nye ord som `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包` og `青鳥` segmenteres korrekt fra start.

Det fulde korpus, crawlere og træningsværktøjer er uafhængigt hostet på [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- PageRank-baseret indsamling af socialt korpus (`mcut_train crawl`): Bygger flersprogede følgernetværk ved at kombinere live-streams med emnefokuserede frø, hvorefter aktive konti identificeres via emnefølsom Personalized PageRank (standard: `min_follower = 10`; ingen øvre grænse for forenklet/traditionel kinesisk – der samles så meget som muligt). Efter filtrering af konti med lav aktivitet og fake-følger opdeles dataen i sprogmappe efter `data/{zh,zh-TW,ja,th}`, med en [NestedText](https://nestedtext.org/)(`.nt`)-fil pr. person. Før indskrivning udføres automatisk dedupliering af oprindelige indlæg og SimHash inden for hver forfatter, samt støttes inkrementelle opdateringer via `last_rkey`.
- Semantisk hash-deduplikation (`mcut_train dedup`): Bruger 64-bit Charikar SimHash og 5-segments LSH (Hamming-afstand ikke over 4) til tværgående indlægsdeduplikation og opdeling i uafhængige sætningsstykker, med samtidigt output af korpusstrøm med forfatteridentifikation for at måle tværførende forfordeling.
- Dobbeltstrøms overvåget nyordudgravning (`mcut_train mine`): Fusionerer multi-shard webkorpus og socialt multi-forfatter korpusstrøm, anvender Min-Split mutuel information (PMI), venstre/højre forgreningsentropi ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), naboskilleder ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) og C-value undertekst-absorptionskorrektion til at opdage nye ord, og filtrerer fragmenter og støj via `filter/*.txt` og manuel ordbogsaudit.
- AutoPhrase part-of-speech-grænser + ordniveau MDL EM selvdistillation (`mcut_train em-segment`): Inspireret af [AutoPhrase](https://arxiv.org/abs/1702.04457) og Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), indlemmes kun højkohæsive nye ord der passerer part-of-speech-grænse- og ordniveau MDL-kompressionsgevinst-test i ordbogen, udføres 3 runder EM Viterbi re-segmentering, og genereres to-hjersede kerne/ekspansion ordbøger via fusion med OpenCC (`s2twp`/`s2hk`) og reelle traditionel kinesisk sociale nye ord.
- L1-L2 lineær SVM og indflydelsesbeskærivelse (`mcut_train train`): Koordinatdescent-løsning af L1-regulær L2-loss lineær SVM, filtrerer højtgevinstige n-gram baseret på frekvensvægtet indflydelse $\sum |w| \cdot \sqrt{f}$ og kvantiseres/pakkes som `.mcut`.

Når du skal hente den nyeste sociale korpus og gen-træne for at opdatere ordbøger, udfør følgende trin:

```bash
# 1. Klon uafhængigt korpus- og træningsrepo
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. PageRank-baseret inkrementel indsamling af nyeste Bluesky-korpus til data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semantisk hash-deduplikation, dobbeltstrøms nyordudgravning, EM re-segmentering og gen-træning af 6 modelniveauer til mcut_dict
./script/train_all.sh

# 4. Audit af nye OOV-ordbøger og segmenteringssammenligning mellem gamle og nye modeller (tilføj støjord til filter/zh.txt og kør igen)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Kompilér tekstordbog til zero-copy .mdict binær ordbog, eller vis model/ordbog statistik
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Præstationsevurdering detaljer

${ ./bench/detail.md }
