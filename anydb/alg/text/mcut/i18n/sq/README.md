# mcut

Pa kopjim, me konsumim të ulët memorie, me përpjekje të lartë, me mbështetje për miksim shumëgjuhësh (kinezë e thjeshtë, kinezë e tradicionale, japoniz, thaj, etj.) ndarje fjalësh, e orientuar për kërkim në tekst të plotë, vendosje me theksim dhe skena me burime të kufizuara.

Fjalët e reja dhe termet e nxehta sociale kontemporane ndahen natyrshëm pa rregulla manuale (p.sh. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Për terma specifikë ndër-skripet si `C++`, `Rust语言`, `GPT-4o模型`, fjalat e tëra mund të fiksohen direkt përmes fjalorit të përdoruesit `.mdict` të parakompiluar.

Të ekspozohet vetëm një ndërfaqe e unifikuar e njehjes automatike shumëgjuhëshe: instanca globale `MCUT` gati për përdorim dhe `Cutter::builder()` e konfigurueshme, të dyja zbatojnë trait `Cut` me shpërndarje statike pa kosto. Crate-ja e logjikës qendrore `mcut` është plotësisht e shkëputur nga paketat e modeli opsionale të ndarura sipas gjuhës (parazgjedhja: fjalor i madh i integruar; opsione: fjalor i vogël ose heqje e plotë me ngarkim të jashtëm); të gjitha modelet përdoren përmes fërgjesesh vetëm-mësimi `&'static [u8]` me mapim faqe-në-kërkesë, zero alokime në gracka gjatë nisjes së ftohtë, inferenca përdor rrugë të shpejtë në stak për kanëzine + përcaktim vektorizuar kufishish me `fearless_simd`, `cut_each` në regjim të qëndrueshëm me zero alokime në gracka, e gjithë libreria `#![forbid(unsafe_code)]`.

## Vlerësimi i performancës

${ ./bench.md }

## Përdorimi dhe mënyrat e ndarjes

Shembulli më poshtë ka të njëjtën logjikë me [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Instanca globale MCUT gati për përdorim demonstron mënyrat e saktë, të plotë dhe kërkimit
  let text = "Udhëkryqi i Zi i Nanjing";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Njehje automatike e gjuhëve të përziera, kinezes tradicionale dhe identifikuesve anglisht/numra/numra versioni
  let mixed = "Test unitar me kodin Qdrant, Rust 1.85 mbështet UTF-8 dhe GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Motor kërkimi i përzierë kinez tradicional dhe japoniz me Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Dalje rrjedhje me zero alokime në gracka, duke ruajtur zhvendosjet bajtore të hapirave dhe simboleve
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, Bote 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Mbulesa e parakonstruuar .mdict pa kopim për fjalorin e përdoruesit (mbështet fjalë specializuara ndër shkrime si gjuha Rust / modelet GPT-4o)
  let owned = OwnedUserDict::from_word_li(["Gjuha Rust", "Modelet GPT-4o"]).expect("fjalor i vlefshëm i përdoruesit");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Më pëlqen të përdor gjuhën Rust për të thirrur modelin GPT-4o", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Përdorimi i LangCut për të përfshirë gjuhë të reja, duke ruajtur router-in e integruar të përzieses shumëgjuhësh
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello Sabaidee Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Shikimi i statistikave të modelit bosh me zero kopjim
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Mënyrat e ndarjes

- `CutMode::Precise`: Ndarje optimale me një kalim bazuar në piket kufishish, duke marrë parasysh mbrojtjen e klasterëve silabik TCC të thajes dhe kufijtë e ngurtë të fjalorit të përdoruesit.
- `CutMode::Search`: Bazuar në fjalët e sakta, shton nënfjalë 2/3-karakterë që godasin në fjalor për fjalë më të gjata se 2 karaktere; fjalët e pazbuluara të gjata që nuk godasin nënfjalë në fjalor ndahen sipas pragjeve negative të kufijsh të dobët dhe dalin fjala origjinale, duke përmirësuar rikthimin e invertuar të motorit kërkues.
- `CutMode::Full`: Numëron të gjitha përputhjet e prefikseve të fjalorit (përfshirë fjalorin ndër-skripet të përdoruesit), e përshtatshme për analizën e goditjeve të fjalorit; kanëzinat pa goditje fjalori kthehen në karaktere të vetme, japonizi në segmente të hollë skripti, thaji në grupe TCC.

Familjet gjuhësore pa ndarje me hapir (korean, anglisht, rus, arabe, greq, hebrej, devanagari, etj.) në mënyrat Precise dhe Search ruajnë automatikisht tharret, shenjat e nyjes, nënvijat dhe lidhjet e mijësisë/pikës dhjesore brenda fjalës (p.sh. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), numrat etiketohen njësisht si `TokenKind::Number`.

### Shkëputja hierarkike e fjalorit dhe prerja e veçorive

Pesat e modelit ndahen sipas "gjuhë × madhësi" në 6 crate të të dhënave me zero varësi `#![no_std]`, të tërhequra sipas kërkesës përmes kthellastrit të ngurtë `dep:`; më pas, ngritja e vetëm e crate-ve algoritme nuk kërkon ripërpunim të të dhënave të fjalorit. Kur veçoritë e mëdha/të vogla të të njëjtës gjuhë janë të aktivizuara njëherësh (p.sh. `--all-features` ose përdorim i përzier i varësish shumëpalëshe), fjalori i madh preferohet me shtesë dhe fjalori i vogël eliminohet nga lidhësi si kod i vdekur:

| Veçoria / Paketi i fjalorit | Madhësia e fjalorit / vendet | Volumi origjinal | Shkarkim i ngjeshur (`gz`) | `word_F1` i ruajtur në vlerësim |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, parazgjedhur） | 158,000 fjalë / 328,032 slot | 4.15 MiB | 2.12 MiB | kinezja thjeshtuar `0.9804`（kufi `0.9930`）· kinezja tradicionale `0.9591` |
| `mcut_ja`（`ja`, parazgjedhur） | 60,000 fjalë / 161,960 slot | 2.09 MiB | 1.03 MiB | japonishte `0.9843`（kufi `0.9943`） |
| `mcut_th`（`th`, parazgjedhur） | 35,000 fjalë / 158,360 slot | 1.99 MiB | 1.00 MiB | tajishte `0.9214`（kufi `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48,000 fjalë / 101,360 slot | 1.35 MiB | 0.68 MiB | kinezja thjeshtuar `0.9162`（kufi `0.9695`）· kinezja tradicionale `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25,000 fjalë / 60,328 slot | 0.82 MiB | 0.39 MiB | japonishte `0.9816`（kufi `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24,000 fjalë / 108,576 slot | 1.37 MiB | 0.68 MiB | tajishte `0.9015`（kufi `0.9629`） |

- Veçori parazgjedhur: `default = ["global", "lg"]`（aktivizon `MCUT` global dhe fjaloritë e mëdha `zh`/`ja`/`th`, gjithsej `8.23 MiB` brut / `4.15 MiB` `gz` për shkarkim）.
- Ndërtim i lehtë kufitar: `default-features = false, features = ["global", "sm"]` (fjaloret e vogla për tre gjuhët total `3.54 MiB` origjinal / `1.76 MiB` shkarkim `gz`).
- Prerje dhe përzierje sipas gjuhës: mbështet aktivizim vetëm `zh`, ose përzierje si `["global", "zh", "ja-sm"]`.
- Zero integrim i jashtëm: `default-features = false` nuk integron fare modelin dhe `MCUT`, përdorur me `Model::from_slice` / `UserDict::from_slice` për mapim direkt me zero kopjim i fërgjesëve `mmap` në kohë ekzekutimi; kur mbulohet një gjuhë përmes `Cutter::builder().with_model(model)`, faqet e integruara `.rodata` përkatëse nuk përdoren fare.

## Efekti i ndarjes për fraza të zakonshme kineze

Më poshtë është dalja e matur me `mcut_bench -- --sample` për `MCUT` në fraza kineze me ambiguitet, fraza tradicionale dhe fraza shumëgjuhëshe të përziera:

| Origjinali | Mënyra Precise | Mënyra Search |
|---|---|---|
| Udhëkryqi i Zi i Nanjing | Nanjing / Udhëkryqi i Zi | Nanjing / Nanjing / Zi / Udhëkryq / Udhëkryqi i Zi |
| I martuari dhe ai që s'ka martuar ende | i martuar / -i / dhe / ende / i palumtur / -i | i martuar / -i / dhe / ende / i palumtur / -i |
| Hulumtimi i origjinës së jetës | hulumtim / jetë / -ja / origjinë | hulumtim / jetë / -ja / origjinë |
| Subota e topit të ping-pongit u mbyll | top ping-pong / subota / u mbyll | ping-pong / top ping-pong / subota / u mbyll |
| Diturën e shiut mbaj vizitorin a e lë të shkojë | ditë shiu / mbaj / vizitor / ditë / mbaj njeri / nuk mbaj | shi / ditë shiu / ditë shiu / mbaj / vizitor / ditë / mbaj njeri / nuk mbaj |
| Punonjeshja e departamentit të industri dhe informacionit çdo muaj kalon nëpër seksionet nënshtruese dhe duhet vetë të dorëzojë dokumentacionin për 24 komutatorë dhe komponentë teknikë tjerë | punë / informacion / punonjeshje / krye / çdo muaj / kalon nëpër / nënshtrues / seksion / të gjitha / duhet / me gojën / dorëzon / 24 / komutator / etj. / teknik / komponent / -i / montim / punë | punë / informacion / punonjeshje / krye / çdo muaj / kalon nëpër / nënshtrues / seksion / të gjitha / duhet / me gojën / dorëzon / 24 / komutator / komut / komutator / etj. / teknologji / teknik / komponent / -i / montim / punë |
| Banka Popullore e Kinës njoftoi uljen e normës së rezervës së depozitave | Banka Popullore e Kinës / njoftoi / ulje / depozita / rezerva / normë / Kinë / qytetar / popull / bankë / qytetari i Kinës / Banka Popullore e Kinës / njoftoi / ulje / depozita / përgatitje / rezerva / normë |
| Rust 1.85 mbështet kërkim të tekstit të plotë me efikasitet të lartë UTF-8, GPT-4o dhe v1.20.3 | Rust / 1.85 / mbështet / UTF-8 / GPT-4o / dhe / v1.20.3 / efikasitet i lartë / tekst i plotë / kërkim | Rust / 1.85 / mbështet / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / dhe / v1.20.3 / v1 / 20 / 3 / efikasitet / efikasitet i lartë / tekst i plotë / kërkim |
| Unë përdor C++ dhe gjuhën Rust për të zhvilluar motor kërkimi | unë / përdor / C / dhe / Rust / gjuhë / zhvillim / motor kërkimi | unë / përdor / C / dhe / Rust / gjuhë / zhvillim / kërkim / indeks / motor / motor kërkimi |
| Sot shkoj te Udhëkryqi i Zi i Nanjing. Ndomë kryej provë në Tokjo. | sot / shkoj / Nanjing / Udhëkryqi i Zi / nesër / (particle) / Tokjo / në / provë / bërë / (ndihmës) | sot / shkoj / Nanjing / Nanjing / Zi / Udhëkryq / Udhëkryqi i Zi / nesër / (particle) / Tokjo / në / pro / vë / provë / bërë / (ndihmës) |
| Motor kërkimi kinez tradicional dhe sistem bazë të dhënash i inteligjencës artificiale | tradicional / kinez / kërkim / motor / dhe / inteligjencë artificiale / bazë të dhënash / sistem | tradicional / kinez / kërkim / motor / dhe / i artë / urti / inteligjencë artificiale / të dhëna / bazë të dhënash / sistem |
| Qeveria e qytetit Taipei nxit hekurunën me shpejtësi të lartë dhe teknologjinë e trajtimit të gjuhës natyrore | Taipei / qeveria / nxit / hekurunë me shpejtësi të lartë / dhe / gjuhë natyrore / trajtim / teknologji | Taipei / qyteti Taipei / qeveria / nxit / me shpejtësi / hekurunë / hekurunë me shpejtësi të lartë / dhe / natyrore / gjuhë / gjuhë natyrore / trajtim / teknologji |
| Motor i kërkimit të përzierur për kinezishten tradisionale, testin në japonisht dhe Rust 1.85 | tradisionale / kineze / dhe / japonëze / gjuhë / テスト / dhe / Rust / 1.85 / e përzierur / kërkim / motor | tradisionale / kineze / dhe / japonëze / gjuhë / テス / ト / テスト / dhe / Rust / 1.85 / e përzierur / kërkim / motor |

Fjalat e reja dhe termat e ngrohtë të kohës tashme sociale ndahen natyrshëm edhe pa rregulla manuale (p.sh. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Për terma specifike ndërskript si `C++`, `Rust语言`, `GPT-4o模型`, mund t'iu fiksuar si fjalë të tëra përmes fjalorit të përdoruesit `.mdict` të parakompiluar (shih hapin 4 më sipër).

## Algoritmi dhe dizajni

- Klasifikim lineer në çdo pikë vektorizuar me blloqe (PLC): Bazuar në [Vaporetto](https://arxiv.org/abs/2406.17185), ndarja e fjalëve modelizohet si pikësim linear në çdo hap mes shenjave, duke hequr plotësisht llatcën e Viterbi dhe vargjet dinamike në grumbull. Rruga e zakonshme përdor një bufere stk vazhduese me 128 gjilza të fiksuar dhe përcaktim të kufijve në lote me prerje prefiksi `i16x8` nga [fearless_simd](https://crates.io/crates/fearless_simd); shprehjet e shkurtra me vetëm karaktere BMP bien më tej në rrugën e shpejtë minimale të stk, duke dekoduar direkt me hap 3 byte, me zhvendosjen e tipit `HAN4` të parathethëzuar, dhe duke akumuluar me një komandë `wrapping_add` nën kushtin e vërtetuar matematikisht se nuk ka tejkalim `i16`, me kujtesë shtesë pune konstante $O(1)$. Modaliteti `Search` ripërdor rezultatet e goditjeve 2/3-karakteresh në fjalor të regjistruara në maska bitiesh `u64`/`u128` gjatë fazës së pikësimit, duke hequr nevojën për kërkim të dytë në fjalor për fjalët e gjata.
- Pemë prefiksi fuzionuar SwissTable SWAR me 8 gjilza (`FusedTrie`): Peshat e karakterit të vetëm, peshat 2/3-gram dhe përputhja e prefiksve të fjalorit me dy nivele të fuzionuar në strukturë statike pa kopjim, me verifikim sipas pjeshave të grupeve fiksare gjatë fazës së ngarkimit, duke shmangur segmentimin dhe kostot e pjesëtimesit në rrugën e nxehtë. Hanzi BMP në zonën e nxehtë hartohen me një hap përmes tabelës së adresimit të drejtpërdrejtë në ID karakteresh kompaktë 14-bit; tabela e peshave 4 byte për karakterin e vetëm rezidon në kesh L1; gjilzat e kalimit me thellësi ≥ 2 përdorin krahasim paralel të etiketave 7-bit SWAR pa mbulim `u64` me 8 gjilza për grup, ku rreth 95% e pyetjeve pa goditje përfundojnë pas ngarkimit të byte-t kontrollues të karakterit të vetëm pa prekur tabelën kryesore të gjilzave; nyjet e brendshme mbartin gjithashtu filtrë Bloom 20-bit për nën-nodat dhe bitet 2-bit të nivelit fort/tu të fjalorit, të kombinuar me ngarkim paraprak me software 4 fjalë para për të fshehur vonesën e aksesit të kujtesës.
- Skanim i kufijshë frazash me SIMD dhe routerim ndër-skripet: Dokumentet pa hiragana përmes `fearless_simd` `u8x16` përcaktojnë shpejt të gjithë segmentin duke e anashkaluar ndarjen sipas frazash, simbolet CJK dhe simbolet plotë-bajt ecin me rrugë të shpejtë intervali duke e anashkaluar kërkimin e ngadaltë Unicode; dokumentet me hiragana, bashkuara me hiragana dhe 515 kanëzine kundërshtuese kinezo-japoneze (tabela bitme `[u64; 328]` me kohë kompilimi `O(1)`), përcaktojnë automatikisht routerimin e segmenteve kineze, japoneze ose të përziera brenda frazës.
- Abstraksion i trait-ve me zero kosto: `Cut` unifikon hyrjet `MCUT`, `Cutter`, `PlcSegmenter`; `LangCut` dhe `LangPack` zgjerojnë gjuhë të reja përmes zinxhirit generic të kohës së kompilimit `LangChain<L, E>` (ose fërgjesi/`Vec`), vendndodhja me zero madhësi `NoLang::IS_EMPTY` eliminon degët e tepërta në kohën e kompilimit.
- Formatet binare `.mcut` dhe `.mdict`: `.mcut` (krye skedare 80 bajtesh që përfshin 30 bajte pesa fjalori dyfishtë + tabelë tipeve + `FusedTrie`) dhe `.mdict` (krye skedare 32 bajtesh + shenja skripti i përzier + FST minimal pa cikël Daciuk) të dyja me numër magjik, validim të kufijsh në kohën e ngarkimit dhe shumë `ihash::hash32`; pas validimit të suksesshëm, referohet me zero kopjim.

## Trajnim offline dhe fjalor i parakompiluar

Fjaloritë e parakompiluara vazhdojnë të iterojnë; korpusi përditësohet më shpejt se fjalorit statikë tradicionalë: përveç `Ultra-FineWeb-zh`, `FineWeb-2` dhe korpusit bazë Universal Dependencies, integrohen gjithashtu terma të ngrohtë në kohë reale nga rrjeti social [Bluesky](https://bsky.network/), duke e bërë që fjalët e reja kontemporane si `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` të ndahen saktësisht natyrshëm që nga ana e parë.

Korpusi i plotë, crawler-i dhe mjetet e trajnimit janë të menaxhuara veçmas në [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Mblidhje korpusi social bazuar në PageRank (`mcut_train crawl`): Ndërtim i grafit të ndjekjes shumëgjuhëse duke kombinuar rryzat direkte (livestream) dhe gjurpe tematike, filtrim i llogarive aktive me Personalized PageRank i ndjeshëm ndaj temës (parazgjedhur `min_follower = 10`, kinezja thjeshtuar dhe tradicionale pa kufi — mblidhet sa ekziston), pastaj filtrim i llogarive me postime të ulëta dhe ndjekës të rremë, ruajtje sipas direktorisë gjuhësore `data/{zh,zh-TW,ja,th}` me një skedar [NestedText](https://nestedtext.org/)（`.nt`）për secilën person; para shkruarit bëhet deduplikim automatik brenda autorit (postimet origjinale dhe SimHash) dhe mbështetet përditësimi inkremental sipas `last_rkey` nga pika e ndërprerjes.
- Heqje duplikimi me hash semantik (`mcut_train dedup`): Përdor Charikar SimHash 64-bit dhe 5 segmente LSH (distancë Hamming ≤ 4 për të caktuar se është e ngjashme) për heqje duplikimi ndërsjelljeje dhe ndarje në fraza të pavarura, me dalje të korpusit me identifikim autori për të matur shpërndarjen ndërautore.
- Minierim i panevrazuar i fjalëve të reja me dy rrugë (`mcut_train mine`): Bashkon korpus web me shumë sharde dhe flux korpusi social me shumë autorë, kombino Min-Split informacioni mutual (PMI), entropi degëzimi majtas/djathtas ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), numri i llojeve të fqinjëve ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) dhe korrigjim me C-value për zbulim fjalësh të reja, me filtrim të fragmenteve dhe zhurmës përmes `filter/*.txt` dhe auditim manual të fjalorit.
- Kufij fjalëzshmërie AutoPhrase + vetë-destilim EM nivel fjalori me MDL (`mcut_train em-segment`): Inspiruar nga [AutoPhrase](https://arxiv.org/abs/1702.04457) dhe Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), vetëm terma të rinj me kohezion të lartë që kalojnë provën e kufijve fjalëzshmërie dhe fituesit të kompresimit MDL në nivel fjalori integrohen në fjalor, ekzekutohen 3 runde rishkëputje EM Viterbi dhe fushëzot me OpenCC (`s2twp`/`s2hk`) me terma të rinj social kinez tradicional vërtetë për të gjeneruar fjalor të dyfishtë bazë/zgjerues.
- SVM linear L1-L2 me prerje sipas ndikimit (`mcut_train train`): Zgjidhje me zbritje koordinateshme për SVM linear me L1 regularizim dhe L2 humbje, filtrim i n-gram me fitim të lartë sipas ndikimit të ponderuar me frekuencë $\sum |w| \cdot \sqrt{f}$ dhe kuantizim-paketim në `.mcut`.

Kur kërkohet mbledhje periodike e korpusit social më të ri dhe ripërpunim i fjalorit, ekzekutoni hapat më poshtë:

```bash
# 1. Klononi repozitorin e pavarur të korpusit dhe trajnimit
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Mbledhje inkrementale me PageRank e korpusit më të ri Bluesky në data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Heqje duplikimi me hash semantik, minierim i fjalëve të reja me dy rrugë, rishkëputje EM dhe ripërpunim i 6 modeleve në mcut_dict
./script/train_all.sh

# 4. Auditim i fjalorit OOV të ri dhe krahasim ndarje midis modeleve të vjetra dhe të rinjve (shtoni terma zhurmë në filter/zh.txt dhe ripërpunoni)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Kompiloni fjalorin e tekstuar në fjalor binar .mdict me zero kopjim, ose shikoni statistikat e modelit/fjalorit
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Detaje vlerësimi i performancës

${ ./bench/detail.md }
