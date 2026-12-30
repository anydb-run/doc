# mcut

Bêtekopîkirin, bîra kêm, derbasbûna bilind, piştgiriya jihevbehatina pirzimanî (Çînî sade, Çînî klasîk, Japonî, Taylandî û hwd.) pirtûka xanîbûnê, ji bo lêgerîna tekstê tevahî, xweşkirina cih û senaryoyên çavkanî-sînordar.

Gava nû û gotinên germ ên torên civakî yên nûjmar bêyî rêçikên destanî bi xwezayî xanî dibin (mînak `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`，`新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`，`这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Ji bo gotinên taybet ên qada navber-alfabe mîna `C++`, `Rust语言`, `GPT-4o模型`, dikarin bi pirtûka bikarhêner a pêşhatî ya `.mdict` rasterast wek gotina tevahî werin girtin.

Tenê rûbera yekgirtî ya nasîna otomatîk a pirzimanî tê destnîşankirin: mînakê ji-dor-bayê ya global `MCUT` û `Cutter::builder()` ya sazbarbar her du jî trait-a belavbûna statîk a bêqursiyê `Cut` temam dikin. Crate-a mantîka bingehîn `mcut` û pakêtên bijartî li gorî zimanê veqetandî temam ji hev veqetandin (bi xweber lîsteya mezin a daxasandî, lê bijarte lîsteya biçûk an jî pakêta derve ya temam jêbirî); hemû model bi qatiyên tenê xwendina `&'static [u8]` bi hewl-ve-bûnê werin nexşekirin, destpêka sar bê-vekirîniya kûpiyê, berçavkirin bi rêya bilez a li ser qutîya kanijî-çînî + `fearless_simd` ji bo texmîna sînorê vektorî, rewşa sabîtkirî ya `cut_each` bê-vekirîniya kûpiyê, tevahî lîsteyek `#![forbid(unsafe_code)]`.

## Nîqaşa Performansê

${ ./bench.md }

## Bikaranîn û modên xanîbûnê

Mînakên li jêr bi [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs) re di warê mantiqê de yek in:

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
  // 1. Demoya mînakê ji-dor-bayê ya global `MCUT` ku modên rast, xanîbûna tevahî û lêgerînê nîşan dide
  let text = "Pira Çemê Jangcî ya Nancîng";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Nasîna otomatîk a zimanên jihevbehatî, Çînî klasîk û nîşandên Ingilî / hejmar / hejmarên vînyonê
  let mixed = "Testa yekane bi koda Qdrant, Rust 1.85 piştgirî UTF-8 û GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Çînî klasîk û testê Japonî û motorê lêgerîna jihevbehatî ya Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Berdana rêbarber a bê-vekirîniya kûpiyê, bi heman demê ve cihgirtina valahî û nîşanên binpêlê bi lûtikên xwe re dihesê
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, Cîhan 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Pirtûka bikarhêner a pêşhatî ya `.mdict` bi bêtekopîkirinê (piştgiriya gotinên taybet ên navber-alfabe mîna `Rust语言` / `GPT-4o模型` hwd.)
  let owned = OwnedUserDict::from_word_li(["Zimanê Rust", "Modela GPT-4o"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Ez ji zimanê Rust ve modela GPT-4o bi kar tînim", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Bi rêya `LangCut` zimanê nû girêbidin, rêwîtiya jihevbehatina pirzimanî ya daxasandî bi domandinê
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Şehra Nancîng!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Dîtina agahiyên amînkirinê yên modela vala bi bêtekopîkirinê
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Modên xanîbûnê

- `CutMode::Precise`: Xanîbûna yek-dem-a herî baş li gorî xalên texmîna sînorên xalî, li ber çavan parastina grûpa hejarên TCC ên Tayî û sînorên hişk ên pirtûka bikarhêner.
- `CutMode::Search`: Li ser bingeha gotinên rast, ji bo gotinên dirêjtir ji 2 pîvanan, perçeyên 2/3 pîvanî yên li pirtûkê hatin dîtin têne zêdekirin; gotinên dirêj ên ne-têketinî yên ku li perçeyên pirtûkê nayên dîtin bi sînorên lawaz ên astengî-nerînî tên qetandin û gotina orîjînal tê derxistin, lêgerîna vegerandina îndeksa berevajî ya motorê lêgerînê baştir dike.
- `CutMode::Full`: Hejmarbûna hemû li-hevhatinên bingeha pirtûkê (tevî pirtûkên bikarhêner ên navber-alfabe), guncav ji bo analîza li-hevhatina pirtûkê; kanijî-çînî- yên bê-li-hevhatina pirtûkê bi pîvanek tena xanî dibin, Japonî bi perçeyên tenk ên alfabe, Tayî bi grûpa TCC wek veqetiya dawî.

Malbatên zimanî yên ne-bijartinê-valahî (Koreyî, Ingilî, Rusî, Arabî, Yunanî, Ibrî, Devanagarî û hwd.) di modên rast û lêgerînê de bi xweber nîşanên nav-gotina sîvî, xetên qutkirinê, xetên jêrîn û girêdanên veqetînerê hezar / xala desîmalî diparêzin (mîna `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), hejmar bi awayekî yekgirtî wek `TokenKind::Number` tên nîşankirin.

### Dabeşkirina serekeya lîsteyê û paqijkirina taybetmendiyan

Bingehên modelê li gorî "ziman × mezinahî" di 6 crateên daneyên `#![no_std]` bê-girêdan de tên dabeşkirin, bi `dep:` bi qatî têne xwestin; dema tenê crate-a algorîtmaya nûvekirinê were nûvekirin, pêdivî bi dakêşandina daneyên lîsteyê tune ye. Dema taybetmendiya mezin/ biçûk a heman zimanê her du jî vekirî ne (mîna `--all-features` an têkiliya pir-alî), lîsteya mezin bi temamî tê hilbijartin û lîsteya biçûk bi jêbirina kodek mirî ya lînkera ve tê deastekirin:

| Taybetmendî / Pakêta lîsteyê | Lîsteya / Mezinahiya valahî | Mezinahiya orîjînal | Dakêşandina şikandî (`gz`) | `word_F1` ya amînkirinê ya mayî |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`，bi awayê bingehîn） | 158,000 peya / 328,032 cih | 4.15 MiB | 2.12 MiB | sadekirî `0.9804`（sînor `0.9930`）· berfireh `0.9591` |
| `mcut_ja`（`ja`，bi awayê bingehîn） | 60,000 peya / 161,960 cih | 2.09 MiB | 1.03 MiB | japonî `0.9843`（sînor `0.9943`） |
| `mcut_th`（`th`，bi awayê bingehîn） | 35,000 peya / 158,360 cih | 1.99 MiB | 1.00 MiB | thailî `0.9214`（sînor `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48,000 peya / 101,360 cih | 1.35 MiB | 0.68 MiB | sadekirî `0.9162`（sînor `0.9695`）· berfireh `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25,000 peya / 60,328 cih | 0.82 MiB | 0.39 MiB | japonî `0.9816`（sînor `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24,000 peya / 108,576 cih | 1.37 MiB | 0.68 MiB | thailî `0.9015`（sînor `0.9629`） |

- Taybetmendiya bingehîn: `default = ["global", "lg"]`（çalakirina `MCUT` ya gîranî û ferhengê mezin ê `zh`/`ja`/`th`，bi tevahiya sê ziman `8.23 MiB` xwe / `4.15 MiB` daxûzanîna `gz`）.
- Avakirina sivik a li sînorê: `default-features = false, features = ["global", "sm"]` (komê lîsteyên biçûk ên sê zimanan `3.54 MiB` orîjînal / `1.76 MiB` dakêşandina `gz`).
- Kêmkirin û jihevbehatina li gorî ziman: piştgiriya vekirina tena `zh`, an jî jihevbehatin mîna `["global", "zh", "ja-sm"]`.
- Daxasandina derve ya sifir: `default-features = false` temam model û `MCUT`-yê naxasîne, bi `Model::from_slice` / `UserDict::from_slice` rasterast qatiyên `mmap`-yê car-keriyê bi bêtekopîkirinê nexşekir; bi `Cutter::builder().with_model(model)` dema zimanek were guhertin, rûpelên `.rodata`-yê daxasandî yên têkildar temam nayên destgirtin.

## Bandora xanîbûna gotinên bijûk ên Çînî

Jêrîn berdana rastîn a `mcut_bench -- --sample` ye ku nîşan dade ka `MCUT` li ser gotinên ne zelal ên Çînî, gotinên klasîk û gotinên jihevbehatî yên pirzimanî çi derdixe:

| Orîjînal | Moda Rast | Moda Lêgerîn |
|---|---|---|
| Pira Çemê Jangcî ya Nancîng | Şehra Nancîng / Pira Çemê Jangcî | Nancîng / Şehra Nancîng / Çemê Jangcî / Pîr / Pira Çemê Jangcî |
| Ew yên zewicîbûyî û yên hîn zewicî nebûyî | zewicîbûn / -ê / û / hîn na / zewicîbûn / -ê | zewicîbûn / -ê / û / hîn na / zewicîbûn / -ê |
| Lihêvîna çavkaniya jiyan | lêkolîn / jiyan / -ê / destpêk | lêkolîn / jiyan / -ê / destpêk |
| Frosê pelengê hat firotan | pelenga frosê / firotana berê / qediya | peleng / pelenga frosê / firotana berê / qediya |
| Roja baranê mêvanan dike, roja mêvanan na dike | roja baranê / -diş / mêvan / -ê / mêvanan dike / na dike | baran / roja baranê / roja baranê / -diş / mêvan / -ê / mêvanan dike / na dike |
| Karûkariya sazkirina parçeyên teknîkî wek 24 pîlên destûrên her meha serokê beşê binî yê wezareta pîşesazî û agahdariyê | pîşesazî / agahdarî / kuzîn / kar / her meha / derbas / bin / beş / hemû / divê / bi devê xwe / destûr / 24 / yekî / pîl / hwd. / teknîkî / parçe / -ê / sazkirin / kar | pîşesazî / agahdarî / kuzîn / kar / her meha / derbas / bin / beş / hemû / divê / bi devê xwe / destûr / 24 / yekî / dest / pîl / hwd. / teknolijî / teknîkî / parçe / -ê / sazkirin / kar |
| Banka Navendî ya Çînê jêrkirina rêje bîrara amade ya para tomarkirî ragihand | Banka Navendî ya Çînê / ragihand / jêrkirin / para tomarkirî / bîrara amade / rêje / Çîn / çînan / gel / bank / çînan / Banka Navendî ya Çînê / ragihand / jêrkirin / para tomarkirî / amade / bîrara amade / rêje |
| Rust 1.85 piştgiriya lêgerîna tekstê tevahî ya bi lezgendiya bilind a UTF-8, GPT-4o û v1.20.3 | Rust / 1.85 / piştgirî / UTF-8 / GPT-4o / û / v1.20.3 / lezgendiya bilind / tekstê tevahî / lêgerîn | Rust / 1.85 / piştgirî / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / û / v1.20.3 / v1 / 20 / 3 / lezgendi / lezgendiya bilind / tekstê tevahî / lêgerîn |
| Ez bi C++ û zimanê Rust ve motorê lêgerînê çêkirim | ez / bi / C / û / Rust / ziman / çêkirin / motorê lêgerînê | ez / bi / C / û / Rust / ziman / çêkirin / lêgerîn / îndeksa / motor / motorê lêgerînê |
| Îro diçim Pira Çemê Jangcî ya Nancîng. Sibê li Tōkyō testê dikim. | îro / diçim / Şehra Nancîng / Pira Çemê Jangcî / sibê / -ê / Tōkyō / de / test / -e / -e | îro / diçim / Nancîng / Şehra Nancîng / Çemê Jangcî / Pîr / Pira Çemê Jangcî / sibê / -ê / Tōkyō / de / tes / to / test / -e / -e |
| Sîstema bingeha daneyan a zihniyeta sunî û motorê lêgerîna Çînî klasîk | klasîk / Çînî / lêgerîn / motor / û / zihniyeta sunî / bingeha daneyan / sîstem / klasîk / Çînî / lêgerîn / motor / û / sunî / zihniyet / zihniyeta sunî / daneyên / bingeha daneyan / sîstem |
| Hikûmeta Şehra Tâîpê pêşxistina reliya bilez a rêwîhatinê û teknîkên çareserkirina zimanê xwezayî dike | Şehra Tâîpê / hikûmet / pêşxistin / reliya bilez / û / zimanê xwezayî / çareserkirin / teknîk / Tâîpê / Şehra Tâîpê / hikûmet / pêşxistin / bilez / rê / reliya bilez / û / xwezayî / ziman / zimanê xwezayî / çareserkirin / teknîk |
| Berfireh Çînî û Japonî Test û Rust 1.85 Lêgerîna Gîrkirî ya Motor | Berfireh / Çînî / û / Japon / ziman / test / û / Rust / 1.85 / gîrkirî / lêgerîn / motor | Berfireh / Çînî / û / Japon / ziman / テス / スト / テスト / û / Rust / 1.85 / gîrkirî / lêgerîn / motor |

Peyên nû û peyên germ ên civaknaskî yên nûjînan jî bêyî qalikên destan bi awayekî xwezayî qut dibin（mînak `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`）. Ji bo peyên teknîkî yên navberzimanî yên wek `C++`、`Rust ziman` û `GPT-4o model`，dikare bi ferhengê bikarhênerê `.mdict` yê pê-avakirî rasterast bi peyekî temam veqetîn（b. beşa jorîn，gava 4）.

## Algorîsma û sêwbûn

- Dasyîna xêzikî ya per-tîp a blok-vektirî (PLC): Li gorî [Vaporetto](https://arxiv.org/abs/2406.17185), şikandina peywan wekî nirxandina xêzikî li her navbera tîpan tê modelkirin, û şebekeya Viterbi û rêzeya dînamîk a heapê bi temamî jê têbirin. Rêya asayî bîfera stûkî ya domdar a 128 cihê bi [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` bi kurtkirina pêşgirtî ya koma sînorî ve bikar tîne; peyvên kurt ên tenê-BMP-Çînî hûrgirtî di rêya zû a stûkî ya herî sade de diçin, rasterast bi gava 3-byteyî şifrekerî dikin, biasa tiştê `HAN4` pêş-dihewînin, û li ser bingeha ku bi rêya matematîkî wergirtîbûn êrê `i16` nayê şikandin, bi yek-ferman `wrapping_add` kom dikin; bîra xebatê zêde sabît $O(1)$ e. Moda `Search` encamên dîtina peyva 2/3-ê ya li xatên bîtê yên `u64`/`u128` di qonaxa nirxandinê de tomar kirî, jê dibe serbest ji lêgerîna duemîn a peyvên dirêj.
- Riya pêşgirtî ya SWAR SwissTable ya 8 cihê yekbûyî (`FusedTrie`): giranîya tîpa tenê, giranîya 2/3-gram û wekhevkirina pêşgirtî ya xatên peyvên du-qatî di heman avaya statîk ya bê-kopî de tevnûve kirin, û di qonaxa barkirinê de bi qutiyên komên cihê sabît ve tên kontrolkirin, ji segmentasyon û dermaneya dabeşkirinê ya rêya germ dûr dikeve. Tîpên Çînî yên BMP-ê yên herêma germ bi rêya rêzeya rasterast bi yek gavê ve tên guheztin bo ID-yên tîpa kompakt a 14-bit; xata giraniyên tîpa tenê ya 4-byteyî di L1-cache de dimîne; cihên veguhastinê yên derenga ≥ 2 bi nîşankirinên SWAR 7-bit bê-geh yên `u64` li komên 8 cihê bi hev re tên berhevkirin, nêzîkî 95% lêgerînên bê-dîtin piştî barkirina byte-ya kontrolê ya tîpa tenê digihîjin dawîyê bêyî ku li xata sereke ya cihên de dest bidin; goşeyên navxweyî jî filtera Bloom a 20-bit a goşeyên zarok û bîtên 2-bit ên qat-guhertoya xata peyvan xwe dihînin, bi pêş-barkirina software ya 4 peyvên pêş ve dermaneya leha bîra xebatê vedişêrin.
- Şopandina sînorên bîra SIMD û rêwîtiya navber-alfabe: Dawîhatinên bê-kanî bi `fearless_simd` `u8x16` ya rasterast-komî bi lezgînî tên dîtin da ku xanîbûna bi bî ve rasterast were derbasbûn, nîşanên CJK û nîşanên tevahî-pêl bi rêya xalî-întervale ve lîsteya hêdî ya Unicode radiwerin; dawîhatinên bi kanî ve bi kanî û 515 kanijî-çînî- Japonî-çînî-yên li hev natevlihev (`O(1)` li ser car-kirinê `[u64; 328]` lûtika bit-mapa) otomatîk diyar dikin ka Çînî, Japonî an jî rêwîtiya xanîbûna nav-bî jihevbehatî ye.
- Fekera trait-a yekgirtî ya bê-qurs: `Cut` daneyên `MCUT`, `Cutter`, `PlcSegmenter` yekdîr dike, `LangCut` û `LangPack` bi zincîra jenerîk a car-kirinê `LangChain<L, E>` (an qat/`Vec`) zimanên nû fireh dike, cihgira `NoLang::IS_EMPTY` ya mezinahiya sifir şaxên zêde di car-kirinê de dikeve neyînê.
- Fermata bîner a `.mcut` û `.mdict`: `.mcut` (serûka pelê 80-byte ya lûtika du-serekeya pirtûkê 30-byte + lîsteya tiyan + `FusedTrie`) û `.mdict` (serûka pelê 32-byte + nîşana alfabe-yên jihevbehatî + FST-a bê-xalçeyî ya herî biçûk a Daciuk) her du jî lûtikên jado, lêkûxana derve-sînorê dema barkirinê û kontrola `ihash::hash32` hildigirin; dema kontrol derbas bibe, referansa bêtekopîkirinê tê gihandina.

## Nûnerandina derve û pirtûkên pêşhatî

Ferhengê pê-avakirî nûjenbûna domdar didomîne；korpûs ji ferhengên statîk ên kevnbê zûtir nûjen tê：ji bilî korpûsa bingehîn a `Ultra-FineWeb-zh`、`FineWeb-2` û Universal Dependencies，heman demê de peyên germ ên rast-dem ên tora civaknaskî ya rastîn [Bluesky](https://bsky.network/) tê vebirin，da ku peyên nû yên nûjînan wek `嘉豪`、`情绪价值`、`硬控`、`草台班子`、`打工人`、`大模型`、`小红书`、`脆友`、`松弛感`、`智能体`、`豆包`、`青鳥` dema destpêkirinê rasterast bi awayekî rast werin qutkirin.

Bingeha temam, çepikan û amûrên nûnerandinê bi awayekî serbixwe li [mcut_train](https://atomgit.com/i18n-site/mcut_train) tên mizandin:

- Komkirina korpûsa civaknaskî li ser bingeha PageRank（`mcut_train crawl`）：bi kombûna rêwîşên zindî û tomanên mijûrî，nexşeya têgihiştinê ya pirzimanî tê avakirin，bi Personalized PageRank a hessasî li mijûrî，hesabên çalak tên tomarkirin（bi awayê bingehîn `min_follower = 10`，ji bo çînî sadekirî û berfireh sînorekî jorîn tune，her çend hebe ew qas tê girtin），piştî tomarkirina hesabên bi nêzîkekên kêm û hesabên nêzîkekirinê yên kûr，li gorî `data/{zh,zh-TW,ja,th}` di peldankên zimanî de，ji bo her kesekî yek [NestedText](https://nestedtext.org/)（`.nt`）tê depokirin；berî nivîsînê，tomarkirina nêzîka orîjînal a di nav yek awanok de û SimHash bi xweber tê kirin û nûjenbûna zêdekirî li ser qutbûna `last_rkey` tê piştgirî kirin.
- Jêbirina dubareya bi hash-a wateyî (`mcut_train dedup`): Bi 64-bit-a Charikar SimHash û 5-beşa LSH (dûrahiya Hamming ne zêdetir ji 4 wek wekhevî tê diyarkirin) li ser nivîsandina nav-postan dubare jêdide û beşdariya bîyên serbixwe dike, heman demê bingeha bi nîşana nivîsgerê ve derdixe da belavbûna nav-nivîsgeran were pîvandin.
- Kavilkirina gotinên nû yên bê-sero-serûstoya du-şopa (`mcut_train mine`): Bi bingeha web a pir-şorik û bingeha civakî ya pir-nivîsger ve, bi awayekî giştî Min-Split-a agahiyê hevpar (PMI), entropiya şaxên çep-rast ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), hejmara cûreyên nêzîk ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) û rastkirina wergirtina bin-bîna C-value bi kar tîne da gotinên nû bibîne, û bi `filter/*.txt` û lêkûxana destanî ya lîsteyê parçeyên biçûk û dengê zêde dipaqije.
- Sînorê cêr-çiraya AutoPhrase + distîlasyona xweyî ya EM-a MDL-a asta-gotina (`mcut_train em-segment`): Bi [AutoPhrase](https://arxiv.org/abs/1702.04457) û Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)) ve, tenê gotinên nû yên ku ji lêkûxana sînorê cêr-çira û wergirtina MDL-a asta-gotina derbas dibin di lîsteyê de tên tevlihevkirin, 3 gerdûna Viterbi-a EM-a xanîbûna dubare dike û bi OpenCC (`s2twp`/`s2hk`) û gotinên nû yên rastîn ên Çînî klasîk- civakî tevlihevkirinê lîsteyên du-sereke yên bingehîn/firehtir çêdike.
- SVM-a xetî ya L1-L2 û paqijkirina bandorê (`mcut_train train`): Deryakirina koordînan SVM-a xetî ya L1-regex-î L2-wextbûnê çareser dike, bi bandora giraniy-veqetandî $\sum |w| \cdot \sqrt{f}$ n-gramên bi wergirtina bilind dihewîne û kuantîze û wek `.mcut` tê pakkirin.

Dema hewce ye ku bingeha civakî ya nûjmar bi bernameyî bigire û pirtûkan nûve bike / nûnerîne, gavên jêrîn bişopînin:

```bash
# 1. Anbarê bingeh û nûnerandina serbixwe bi kopî bike
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Bi PageRank-ê ve bingeha nû ya Bluesky bi qetandinê bigire bo data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Jêbirina dubareya hash-a wateyî, kavilkirina gotinên nû yên du-şopa, xanîbûna dubare ya EM û nûnerandina 6-reş modelan bo mcut_dict
./script/train_all.sh

# 4. Lêkûxana lîsteya OOV ya nû-zêdekirî û berawirdkirina xanîbûna modelên kevn/nû (gotinên dengê zêde zêde bike bo filter/zh.txt û dîsa bişopîne)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Pirtûka nivîsî bi bêtekopîkirinê `.mdict` pirtûka bîner de bike, an agahiyên amînkirina model/pirtûkê bigere
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Perçeyên nîqaşa performansê

${ ./bench/detail.md }
