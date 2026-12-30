# mcut

Senkopia, malalta memuzo, alta fluto, subtenanta multlingvan miksaĵon (simpla ĉina, tradicia ĉina, japanalingvo, tailandalingvo ktp.) por vortpartiga vortaro; celanta plentekstan serĉadon, lumigan lokigon kaj resurslimititajn scenarojn.

Novaj vortoj kaj kontempaj sociaj varmegaj vortoj povas nature esti partigitaj sen manaj regoj (ekz. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`，`新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`，`这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Por inter-skriptaj domajnaj vortoj kiel `C++`, `Rust语言`, `GPT-4o模型`, ili rekte fikseblas kiel tutvortoj per antaŭkonstruitaj `.mdict` uzantovortaroj.

Ekzporas nur unuigitan plurlingvan aŭtomatan identigan interfacon: la uz-preta globala ekzemplero `MCUT` kaj la agordigebla `Cutter::builder()` ambaŭ implementas la senkostan statan dissendan trait-on `Cut`. La kerna logika kargo `mcut` estas tute malkuplita de la laŭlingvaj elekteblaj modelpakaĵoj (defaŭte enmetas grandan vortliston, eblas ankaŭ elekti malgrandan vortliston aŭ tute forigi kaj ekstere almeti); ĉiuj modeloj estas nur-legaj feroj per `&'static [u8]` mapitaj laŭ bezono per paĝo-eraroj, nula kruda memoruojdonado je malvarma komenco, infero uzas puran kan-han-karakteran stack-rapidan vojon + `fearless_simd` vektorizitan liman determinon, stabila `cut_each` nul-kruda memoruojdonado, tuta kargo `#![forbid(unsafe_code)]`.

## Rendimento-evaluo

${ ./bench.md }

## Uzado kaj vortigreĝimoj

Jen ekzemplo kun logiko kongrua al [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. La uz-preta globala ekzemplero MCUT demonstras precizan, tutan vortigadon kaj serĉan reĝimon
  let text = "Nankina urbestra Jangdzjo-ponto";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Aŭtomata identigo de miksitaj lingvoj, tradiciida ĉina kaj anglaj/numeraj/versionaj identigiloj
  let mixed = "Qdrant-kodo per unuopa testo, Rust 1.85 subtenas UTF-8 kaj GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Tradiciida ĉina kaj japana testo kaj Rust 1.85 miksa serĉilo";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Nul-kruda memoruojdonada ŝirma eliro, samtempe konservante blankaĵojn kaj punktarajn bajtaĵojn
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Saluton, mondo 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Antaŭkonstruita .mdict nul-kopia uzanto-vortlisto kovrado (subtenas trans-skriptajn specialvortojn kiel Rust-lingvo / GPT-4o-modelo)
  let owned = OwnedUserDict::from_word_li(["Rust-lingvo", "GPT-4o-modelo"]).expect("valida uzanto-vortlisto");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Mi ŝatas uzi Rust-lingvon voki GPT-4o-modelon", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Per LangCut alnovi lingvon, daŭre konservante enkonstruan plurlingvan miksan ŝiradon
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Saluton ສະບາຍດີ Nankino!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Rigi nul-kopian malplenmodelan statosinformon
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Vortigreĝimoj

- `CutMode::Precise`: faras unupasan optimuman tranĉadon laŭ punktaj limaj punktoj, kun atendo al tajlanda TCC silaba klustro-protekto kaj uzanto-vortlistaj hardaj limoj.
- `CutMode::Search`: baze sur la precizaj vortoj, aldonas vortlist-mitrajn 2/3-literajn subvortojn por vortoj pli longaj ol 2 literoj; longaj ne-registeredaj vortoj sen vortlist-subvort-mitro estas dividitaj laŭ malfavora limvaloro por malfortaj limoj antaŭ ol eliri la originalan vorton, plibonigante la invertitan indeksan rekuron de serĉiloj.
- `CutMode::Full`: enumeras ĉiujn vortlistajn prefiks-mitrojn (inkluzive trans-skriptajn uzanto-vortlistojn), taŭga por vortlist-mitran analizon; kan-han literoj sen vortlist-mitro falas al singla litero, japana falas al detalan skripton, tajlanda falas al TCC-klustro.

Ne-spaco-disdivitaj lingvofamilioj (korea, angla, rusa, araba, greka, hebrea, devanagari ktp.) aŭtomate konservas vort-internajn apostrofojn, kreskligilojn, substreketojn kaj millojn/komajn ligojn (kiel `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`) en preciza kaj serĉa reĝimo; ciferoj estas unue markitaj kiel `TokenKind::Number`.

### Hierarkia vortlisto-pakaĵigo kaj trajto-tranĉado

Modelaj pezoj estas dividitaj laŭ «lingvo × skalo» en 6 nula-dependaj `#![no_std]` datumaj kargoj, strege pordigitaj per `dep:` por laŭ-bezona alveno; poste, ĉe nur algoritma kargo-ŝprado, nenecenas denove elŝuti vortlistajn datumojn. Kiam la samlingvaj grandaj/malgrandaj trajtoj estas samtempe aktivigitaj (kiel `--all-features` aŭ multparta dependa mikso), pliigeble preferatas la granda vortlisto kaj la ligilo mortig-kodas la malgrandan:

| Trajto / Vortlisto-pakaĵo | Vortlisto / Slot-skalo | Origina volumo | Kompresita elŝuto (`gz`) | Konservita evaluo `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`，defaŭlte） | 158,000 vortoj / 328,032 slotoj | 4.15 MiB | 2.12 MiB | Simpla skribo `0.9804`（limoj `0.9930`）· Tradicia skribo `0.9591` |
| `mcut_ja`（`ja`，defaŭlte） | 60,000 vortoj / 161,960 slotoj | 2.09 MiB | 1.03 MiB | Japanlingva `0.9843`（limoj `0.9943`） |
| `mcut_th`（`th`，defaŭlte） | 35,000 vortoj / 158,360 slotoj | 1.99 MiB | 1.00 MiB | Tajlingva `0.9214`（limoj `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48,000 vortoj / 101,360 slotoj | 1.35 MiB | 0.68 MiB | Simpla skribo `0.9162`（limoj `0.9695`）· Tradicia skribo `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25,000 vortoj / 60,328 slotoj | 0.82 MiB | 0.39 MiB | Japanlingva `0.9816`（limoj `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24,000 vortoj / 108,576 slotoj | 1.37 MiB | 0.68 MiB | Tajlingva `0.9015`（limoj `0.9629`） |

- Defaŭltaj ecoj: `default = ["global", "lg"]`（aktivigas tutgloban `MCUT` kaj `zh`/`ja`/`th` grandvortarojn; tri lingvoj entute `8.23 MiB` kruda / `4.15 MiB` `gz` elŝuto）。
- Leta randa konstruo: `default-features = false, features = ["global", "sm"]` (tri lingvoj malgrandaj vortaroj komsume `3.54 MiB` originala / `1.76 MiB` `gz` elŝuta).
- Laŭ-lingva tranĉado kaj mikso: subtenas nur `zh`, aŭ mikson kiel `["global", "zh", "ja-sm"]`.
- Ekstera nula enmetado: `default-features = false` tute ne enmetas modelojn kaj `MCUT`; kun `Model::from_slice` / `UserDict::from_slice` rekte nul-kopia mapsadas ekzektempajn `mmap`-ferojn; kiam kovras certan lingvon per `Cutter::builder().with_model(model)`, la korespondaj enkonstruitaj `.rodata`-paĝoj tute ne estas alirataj.

## Vortigadefiko de ofte citataj ĉinlingvaj frazoj

Jene estas la mezurita eliro de `MCUT` per `mcut_bench -- --sample` sub oftaj ĉinlingvaj duoblaj frazoj, tradiciidaj frazoj kaj plurlingvaj miksitaj frazoj:

| Originalo | Precise-reĝimo | Search-reĝimo |
|---|---|---|
| Nankina urbestra Jangdzjo-ponto | Nankino-urbo / Jangdzjo-ponto | Nankino / Nankino-urbo / Jangdzjo / granda ponto / Jangdzjo-ponto |
| Geedziĝintaj kaj ankoraŭ ne geedziĝintaj | Geedziĝintaj / kaj / ankoraŭ / ne / geedziĝintaj | Geedziĝintaj / kaj / ankoraŭ / ne / geedziĝintaj |
| Studoj pri la origin de vivo | studi / vivo / de / origino | studi / vivo / de / origino |
| Teniso-aŭkcio finiĝis | teniso / aŭkcio / finiĝis | ten / teniso / aŭkcio / finiĝis |
| Pluvtago gaston tagon gaston ne gaston | pluvo-tago / las / gasto / tago / las-personon / ne-las | pluvo / tago / pluvo-tago / las / gasto / tago / las-personon / ne-las |
| Ministra informa junulino-funkciulo ĉiumonate pasis suban sekcion kaj ĉiuj devas per propra buŝo instrui 24 buŝojn de komutiloj kaj aliajn teknikajn aparatojn instali | ministro / informo / junulino / funkciulo / ĉiumonate / pasis / suba / sekcio / ĉiuj / devas / propra buŝo / instrui / 24 / buŝo / komutilo / ktp. / teknika / aparato / de / instali / laboro | ministro / informo / junulino / funkciulo / ĉiumonate / pasis / suba / sekcio / ĉiuj / devas / propra buŝo / instrui / 24 / buŝo / komut / komutilo / ktp. / tekniko / teknika / aparato / de / instali / laboro |
| La Popola Banko de Ĉinio anoncis la malaltigon de la deponeja rezerva proporcio | La / Popola / Banko / de / Ĉinio / anoncis / la / malaltigon / de / la / deponeja / rezerva / proporcio | La / popola / banko / de / Ĉinio / ĉinano / popola / banko / / anoncis / la / malaltigon / de / la / deponeja / rezerva / deponeja / proporcio |
| Rust 1.85 subtenas UTF-8, GPT-4o kaj v1.20.3 altrendementan plentekstan serĉadon | Rust / 1.85 / subtenas / UTF-8 / GPT-4o / kaj / v1.20.3 / altrendementa / plenteksta / serĉado | Rust / 1.85 / subtenas / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / kaj / v1.20.3 / v1 / 20 / 3 / rendimento / altrendementa / plenteksta / serĉado |
| Mi uzas C++ kaj Rust-lingvon por evoluigi serĉilan motoron | mi / uzas / C / kaj / Rust / lingvo / evoluigi / serĉilo | mi / uzas / C / kaj / Rust / lingvo / evoluigi / serĉo / indekso / motoro / serĉilo |
| Hodiaŭ mi iras al Nankina urbestra Jangdzjo-ponto. Morgaŭ Tokio-teston faras. | hodiaŭ / iri / Nankino-urbo / Jangdzjo-ponto / morgaŭ / ha / Tokio / de / testo / shi / mas | hodiaŭ / iri / Nankino / Nankino-urbo / Jangdzjo / granda ponto / Jangdzjo-ponto / morgaŭ / ha / Tokio / de / tes / to / testo / shi / mas |
| Tradiciida ĉina serĉilo kun arta inteligenteco datumara sistemo | tradiciida / ĉina / serĉo / motoro / kaj / arta inteligenteco / datumaro / sistemo | tradiciida / ĉina / serĉo / motoro / kaj / arta / inteligenteco / arta inteligenteco / datumo / datumaro / sistemo |
| Tajpeja urbestro antaŭenpuŝas rapidan fervojon kaj naturalan lingvan traktadon | Tajpej-urbo / registaro / antaŭenpuŝi / rapidan fervojon / kaj / naturalan lingvon / traktado / tekniko | Tajpej / Tajpej-urbo / registaro / antaŭenpuŝi / rapida / fervojo / rapidan fervojon / kaj / natura / lingvo / naturala lingvo / traktado / tekniko |
| Tradicia ĉina kaj japana testo kaj Rust 1.85 miksa serĉilo | Tradicia / ĉina / kaj / Japanio / lingvo / testo / kaj / Rust / 1.85 / miksa / serĉo / ilo | Tradicia / ĉina / kaj / Japanio / lingvo / tes / to / testo / kaj / Rust / 1.85 / miksa / serĉo / ilo |

Novaj vortoj kaj aktuala socia trendvortoj ankaŭ nature dividendas sen manualaj reguloj（kie `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`）。Por interekrana domena specialvortoj kiel `C++`、`Rust语言`、`GPT-4o模型`, oni povas rekte fiksi tutan vorton per antaŭkonstruita `.mdict` uzanta vortaro（vidu la 4-an paŝon de la antaŭa sekcio）。

## Algoritmo kaj desegno

- Blokvekurigita punkta lineara klasifiko (PLC): Prenante ekzemplon de [Vaporetto](https://arxiv.org/abs/2406.17185), modeligas vokpartigon kiel linearan punktigon ĉe ĉiu karakterintervalo, tute forigante la Viterbi-raton kaj heapajn dinamikajn arangojn. La normala vojo uzas fiksan 128-slolan kontinuan staplan buferon, kun [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` prefiga tuizado por ĉefa limdeklarado; puraj BMP-ĉinaj karakteraj mallongaj frazoj plu falas en minimumalan staplan rapidvojon, rekte dekodante per 3-byta paŝo, prefaldante la `HAN4`-tipan deklivon, kaj uzante unu-instruksan `wrapping_add`-akumuladon surbaze de matematika pruvo pri manko de `i16`-supraŝovo; la aldona labora memo estas konstante $O(1)$. La `Search`-reĝimo reuzas la 2/3-karakterajn leksikajn konatiĝojn registritajn en `u64`/`u128` bitmasoj dum la punktiga fazo, forigante la duoblan tablerserĉon por longaj vortoj.
- 8-slola SWAR SwissTable fuziita prefigarbo (`FusedTrie`): Fuzias singlavortajn pezojn, 2/3-gramajn pezojn kaj duĉiutan leksikan prefigan konatiĝon en sama statika nul-kaŝstrukturo, kaj verifikas per fiksoj slolaj grupoj dum la ŝarĝa fazo, evitante segmentadon kaj dividadon en la varma vojo. Varzonalaj BMP-ĉinaj karakteroj rekta adreso mapas en unu paŝo al 14-bitaj kompaktaj karakter-ID-aroj; 4-byta singlavorta peza tablo restas en L1-kaŝmemo; transiro-sloloj kun profundo ≥ 2 uzas `u64`-n senportan SWAR 7-bitajn etikedojn per grupoj de 8 sloloj por konkura komparo, kaj ĉirkaŭ 95 % de nenecitaj demandoj finiĝas post ŝarĝo de la singlavorta kontrola bajto, ne tuŝante la ĉefan slolan tablon; internaj nodoj plu portas 20-bitajn subnodajn Bloom-filtrilojn kaj 2-bitajn vortarajn forta/fora nivelajn bitojn, kombinitaj kun programara antaŭŝarĝo 4 karakterojn antaŭe por kaŝi la aliron al la memo-reno.
- SIMD-fraglimaj skanaĵoj kaj trans-skriptaj ŝiradoj: sen-hangulaj dokumentoj per `fearless_simd` `u8x16` tuta-frag-rapida determino rekte saltas la per-frag vortigadon; CJK-punktaroj kaj plen-anĝaj simboloj per intervalaj rapidaj vojetoj evitas Unicode-najn malrapidajn tabulkonsultojn; hangul-havantaj dokumentoj kun hanguloj kaj 515 ĉin-japanaj reciproke ekskluzivaj kan-hanoj (`O(1)` kompiltempa `[u64; 328]` bitmapa tabulkonsulto) aŭtomate determinas ĉinan, japanan aŭ fraĝ-internan miksaŭron.
- Unuigita senkosta trait-abstrakto: `Cut` unuigas la enirojn de `MCUT`, `Cutter`, `PlcSegmenter`; `LangCut` kaj `LangPack` etendas novajn lingvojn per kompiltempa ĝenerila ĉeno `LangChain<L, E>` (aŭ fero/`Vec`), nula-granda okupanto `NoLang::IS_EMPTY` forigas superfluajn branĉojn je kompiltempo.
- `.mcut` kaj `.mdict` binaraj formatoj: `.mcut` (80-bajta dosierkapo enhavanta 30-bajtajn du-hierarkiajn vortlistajn pezojn + tipon tabelon + `FusedTrie`) kaj `.mdict` (32-bajta dosierkapo + miksa-skripta markilo + Daciuk-plej-malgranda sen-cikla FST) ambaŭ havas magian nombron, ŝarĝtempajn transliman kontrolon kaj `ihash::hash32` kontrolsumon; pasinte la kontrolon, nul-kopia referencado eblas.

## Forreta trejnado kaj antaŭkonstruitaj vortlistoj

La antaŭkonstruita vortaro daŭre iteras; la korpuso pli rapide ĝisdatiĝas ol tradiciaj stataj vortaroj: krom la bazaj korpuso de `Ultra-FineWeb-zh`、`FineWeb-2` kaj Universal Dependencies, ankaŭ estas enigitaj realatemaj trendvortoj el [Bluesky](https://bsky.network/) realaj sociaj retoj, tiel ke `嘉豪`、`情绪价值`、`硬控`、`草台班子`、`打工人`、`大模型`、`小红书`、`脆友`、`松弛感`、`智能体`、`豆包`、`青鳥` kaj aliaj nuntempaj novvortoj ekde la komenco tute ĝuste dividendas.

Kompleta korpuso, kraŝiloj kaj trejniloj estas sendepende gastigitaj ĉe [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Socia korpuso-kolekto bazita sur PageRank（`mcut_train crawl`）: kun vivo-fluoj kaj temaj semoj, konstrui multlingvan sekvadografiemon; per tema-sensiva Personalized PageRank selekti aktivajn kontuojn（defaŭlte `min_follower = 10`; simpla kaj tradicia ĉina sen suprema limo — kolekti ĉion kio disponeblas）; post filtrigo de kontoj kun malmultaj mesaĝoj kaj artefaritaj sekvaloj, stori en laŭlingvaj katalogoj `data/{zh,zh-TW,ja,th}` kun po unu [NestedText](https://nestedtext.org/)（`.nt`）dosiero por ĉiu; antaŭ skribo aŭtomate forigi dublojn de originalaj alprovoj ene de unu aŭtoro kaj per SimHash, kaj subteni daŭrigo-punktan inkrementan ĝisdatigon laŭ `last_rkey`.
- Semantika haŝa duobligelekto (`mcut_train dedup`): uzante 64-bitan Charikar SimHash-on kaj 5-sekcan LSH-on (Hamminga distanco ne superanta 4 determinas similecon) por inter-posta duobligelekto kaj dividado en sendependajn frazojn; samtempe eldonante korpusfluon kun aŭtoraj markoj por mezuri inter-aŭtoran distribuaĵon.
- Duobla-flua sen-supervizia nova-vorta minado (`mcut_train mine`): fuziante mult-shard-an retpaĝan korpuson kaj socian mult-aŭtoran korpusfluon, kombine min-Split mutuan informon (PMI), maldekstran/dekstran branĉan entropion ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), najbaran specan nombron ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) kaj C-value subŝnuran absorbadan korekton por malkovi novajn vortojn; kaj per `filter/*.txt` kaj mana vortar-aŭdita filtrado forigante fragmentojn kaj bruon.
- AutoPhrase vort-speca rando + vorta MDL EM aŭto-distilado (`mcut_train em-segment`): kun [AutoPhrase](https://arxiv.org/abs/1702.04457) kaj Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), nur altkoherezaj novaj vortoj, kiuj pasas la vort-specan randan kaj vort-nivela MD-ŝpruvon, estas aldonitaj al la vortaro; ekigante 3 rondojn da EM Viterbi re-partigo kaj per OpenCC (`s2twp`/`s2hk`) kaj realaj tradicia-ĉinaj sociaj novaj vortoj fuziite generante du-nivelan karan/ekstensan vortaron.
- L1-L2 lineara SVM kaj influeca tranĉado (`mcut_train train`): per koordinata descendo solvante L1 regulizan L2-perdon linearan SVM, laŭ frekvence pezetan influon $\sum |w| \cdot \sqrt{f}$ elektante altrendementajn n-gramojn kaj kvantizante pakuante kiel `.mcut`.

Kiam necesas regulare kraŝi la plej novan socian korpuson kaj re-trejni por ĝisdatigi la vortaron, ekzecu la jenajn paŝojn:

```bash
# 1. Kloni la sendependan korpuson kaj trejnan deponejon
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Per PageRank inkrementale kraŝi la plej novan Bluesky-korpuson ĝis data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semantika haŝa duobligelekto, duobla-flua nova-vorta minado, EM re-partigo kaj re-trejno de 6 niveloj da modeloj al mcut_dict
./script/train_all.sh

# 4. Aŭditi la novajn OOV-vortarojn kaj kompari partigon inter novaj kaj malnovaj modeloj (aldonante bruitajn vortojn al filter/zh.txt kaj reekzecute suffiĉas)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Kompili la tekst-vortaron kiel senkopian .mdict binaran vortaron, aŭ rigardi modelan/vortaran statistikojn
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Rendimento-evalua detalo

${ ./bench/detail.md }
