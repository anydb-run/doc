# mcut

Een zero-copy tokenisatiebibliotheek met laag geheugengebruik en hoge doorvoer, die meertalige gemengde segmentatie (Vereenvoudigd Chinees, Traditioneel Chinees, Japans, Thai, enz.) ondersteunt, gericht op volledige-tekstzoekopdrachten, markering/lokalisatie en resourcebeperkte scenario's.

Nieuwe woorden en hedendaagse sociale trendingtermen worden zonder handmatige regels op natuurlijke wijze gesegmenteerd (bijv. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Voor cross-script domeintermen zoals `C++`, `Rust语言`, `GPT-4o模型` kunnen via een vooraf gebouwd `.mdict`-gebruikerswoordenboek direct als geheel woord worden vastgezet.

Enkel een uniforme multi-tale auto-detectie-interfaces blootstelt: de out-of-the-box globale instantie `MCUT` en de configureerbare `Cutter::builder()` implementeren beide de zero-cost static dispatch trait `Cut`. De kernlogica-crate `mcut` en de per taal opgesplitse optionele model-pakketten zijn volledig decoupled (standaard large vocabulary ingebed, optioneel small vocabulary of volledig extern gemounted); alle modellen worden via read-only slices van `&'static [u8]` on-demand pagemap-geheven, met zero heap-allocatie bij cold start. Inferentie gebruikt een pure Han stack fast path + `fearless_simd` vectorisatie voor boundary detection, steady-state `cut_each` met zero heap-allocatie, gehele library `#![forbid(unsafe_code)]`.

## Prestatietest

${ ./bench.md }

## Gebruik en tokenize-modi

Het onderstaande voorbeeld volgt dezelfde logica als [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. De out-of-the-box globale instantie MCUT demonstreert de exacte, volledige segmentatie- en zoekmodus
  let text = "De Yangtzebrug van Nanjing-stad";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Automatisch herkennen van gemengde talen, traditioneel Chinees en Engels/cijfers/versienummer identifiers
  let mixed = "Qdrant-code met unittest, Rust 1.85 ondersteunt UTF-8 en GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Traditioneel Chinees en Japanse test en Rust 1.85 gemengde zoekmachine";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Zero-heap-allocatie streaming output, met behoud van whitespace en punctuatie byte-offsets
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hallo, wereld 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Vooraf gebouwde .mdict zero-copy-override van de gebruikerswoordenlijst (ondersteunt cross-script specialistische termen zoals de Rust-taal / het GPT-4o-model, enz.)
  let owned = OwnedUserDict::from_word_li(["Rust-taal", "GPT-4o-model"]).expect("geldig gebruikerslexicon");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Ik gebruik Rust-taal om GPT-4o-model aan te roepen", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Nieuwe talen koppelen via LangCut, met behoud van ingebouwde multi-tale mixed routing
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hallo ສະບາຍດີ Nanjing-stad!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Zero-copy leeg model statistieken bekijken
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Tokenize-modi

- `CutMode::Precise`: een-bypass optimale segmentatie op basis van puntvormige boundary scores, met bescherming van Thaise TCC syllable-clusters en harde user-woordenboek boundaries.
- `CutMode::Search`: gebaseerd op exacte woorden, aanvullen met 2/3-karakter subwords uit het woordenboek voor woorden langer dan 2 karakters; lange OOV-woorden zonder woordenboeksubword worden aan zwakke boundaries gesplitst op negatieve drempelwaarde en het oorspronkelijke woord wordt output om de inverse-index recall van zoekmachines te verbeteren.
- `CutMode::Full`: enumereert alle woordenboekprefix matches (inclusief cross-script user-woordenboeken), geschikt voor woordenboek-treffersanalyse; Han-karakters zonder woordenboomatch per enkel karakter, Japanse per fijne script-segment, Thaise per TCC-cluster als fallback.

Niet-ruimte-gescheiden taalfamilies (Koreaanse, Engelse, Russische, Arabische, Griekse, Hebreeuwse, Devanagari, etc.) bewaren in exacte en zoekmodus automatisch in-woorde apostrofen, koppeltekens, underscores en duizendtal/decimale puntverbindingen (zoals `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), cijfers worden uniform gelabeld als `TokenKind::Number`.

### Vocabularium gelaagd opsplitsten en feature-afkapping

Modelgewichten zijn per "taal × schaal" opgesplitst in 6 zero-dependency `#![no_std]` data-crate's, strikt gated via `dep:` en on-demand getrokken; bij een toekomstige upgrade van alleen de algorithmic crate is geen herdownload van vocabulary data nodig. Wanneer zowel large als small features voor dezelfde taal tegelijk actief zijn (bv. `--all-features` of multi-dependency mixing), wordt additief het large vocabulary prioritair geselecteerd en wordt het small vocabulary door de linker dead-code-eliminated:

| Feature / Vocab-pakket | Vocab / slot-schaal | Oorspronkelijk volume | Gecomprimeerde download (`gz`) | Behouden evaluatie `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, standaard) | 158,000 woorden / 328,032 slots | 4.15 MiB | 2.12 MiB | Vereenvoudigd `0.9804` (rand `0.9930`) · Traditioneel `0.9591` |
| `mcut_ja` (`ja`, standaard) | 60,000 woorden / 161,960 slots | 2.09 MiB | 1.03 MiB | Japanse `0.9843` (rand `0.9943`) |
| `mcut_th` (`th`, standaard) | 35,000 woorden / 158,360 slots | 1.99 MiB | 1.00 MiB | Thailandse `0.9214` (rand `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48,000 woorden / 101,360 slots | 1.35 MiB | 0.68 MiB | Vereenvoudigd `0.9162` (rand `0.9695`) · Traditioneel `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25,000 woorden / 60,328 slots | 0.82 MiB | 0.39 MiB | Japanse `0.9816` (rand `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24,000 woorden / 108,576 slots | 1.37 MiB | 0.68 MiB | Thailandse `0.9015` (rand `0.9629`) |

- Standaardfuncties: `default = ["global", "lg"]` (schakelt globaal `MCUT` en de grote woordenlijsten van `zh`/`ja`/`th` in; totaal over drie talen `8.23 MiB` origineel / `4.15 MiB` `gz` download).
- Lichtgewicht edge-build: `default-features = false, features = ["global", "sm"]` (kleine woordenlijsten voor de drie talen samen `3,54 MiB` ruw / `1,76 MiB` `gz`-download).
- Per taal afkappen en mixen: ondersteunt alleen `zh` activeren, of mixen zoals `["global", "zh", "ja-sm"]`.
- Extern zero-embed: `default-features = false` embedt helemaal geen modellen en `MCUT`, in combinatie met `Model::from_slice` / `UserDict::from_slice` voor directe zero-copy mapping van runtime `mmap` slices; bij override van een taal via `Cutter::builder().with_model(model)` worden de bijbehorende ingebouwde `.rodata` pagina's helemaal niet aangesproken.

## Tokenisatie van gangbare Chinese zinnen

De onderstaande output is gemeten van `mcut_bench -- --sample` met `MCUT` op gangbare Chinese ambiguïteitszinnen, traditionele Chinese zinnen en multi-tale mixed zinnen:

| Origineel | Precise-modus | Search-modus |
|---|---|---|
| De Yangtzebrug van Nanjing-stad | Nanjing-stad / Yangtzebrug | Nanjing / Nanjing-stad / Yangtze / Brug / Yangtzebrug |
| de gehuwde en de ongehuwde | gehuwd / de / en / nog-niet / gehuwd / de | gehuwd / de / en / nog-niet / gehuwd / de |
| Onderzoek de oorsprong van het leven | Onderzoek / Leven / de / Oorsprong | Onderzoek / Leven / de / Oorsprong |
| Table-tennis auctie is voltooid | Table-tennis / Auctie / Voltooid | Ping / Table-tennis / Auctie / Voltooid |
| Regenachtige dag houdt gasten, dag houdt mensen of niet | Regenachtige dag / Houden / Gast / Dag / Mensen houden / Niet houden | Regen / Regenachtig / Regenachtige dag / Houden / Gast / Dag / Mensen houden / Niet houden |
| Ministerie van industrie en informatisering, maagd-ambtenaar maandelijks door sub-afdelingen mondeling 24-poort schakelaars en technische apparaten installatiewerk | Min / Info / Maagd / Ambtenaar / Maandelijks / Door / Sub / Afdeling / Alle / Moet / Mondeling / Uitleggen / 24 / Poort / Schakelaar / Etc. / Technisch / Apparaat / De / Installatie / Werk | Min / Info / Maagd / Ambtenaar / Maandelijks / Door / Sub / Afdeling / Alle / Moet / Mondeling / Uitleggen / 24 / Poort / Wissel / Schakelaar / Etc. / Technologie / Technisch / Apparaat / De / Installatie / Werk |
| De Volksbank van China kondigt verlaging van de depositoreserveratio aan | Volksbank-van-China / kondigt / aan / verlaging / depositoreserve / ratio | China / volk / s / bank / Chinees / Volksbank-van-China / kondigt / aan / verlaging / deposito / reserve / ratio |
| Rust 1.85 ondersteunt UTF-8, GPT-4o en v1.20.3 snelle voltedoorzoek | Rust / 1.85 / ondersteunt / UTF-8 / GPT-4o / en / v1.20.3 / prestaties / voltexte / doorzoek | Rust / 1.85 / ondersteunt / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / en / v1.20.3 / v1 / 20 / 3 / prestatie / prestaties / voltexte / doorzoek |
| Ik ontwikkel een zoekmachine met C++ en Rust-taal | Ik / Gebruik / C / En / Rust / Taal / Ontwikkel / Zoekmachine | Ik / Gebruik / C / En / Rust / Taal / Ontwikkel / Zoeken / Index / Engine / Zoekmachine |
| Vandaag naar de Yangtzebrug van Nanjing-stad. Morgen test ik in Tokio. | Vandaag / Naar / Nanjing-stad / Yangtzebrug / Morgen / Is / Tokio / In / Test / Doe / - | Vandaag / Naar / Nanjing / Nanjing-stad / Yangtze / Brug / Yangtzebrug / Morgen / Is / Tokio / In / Tes / To / Test / Doe / - |
| Traditioneel Chinees zoekmachine en kunstmatige intelligentie databank-systeem | Traditioneel / Chinees / Zoeken / Engine / En / Kunstmatige intelligentie / Databank / Systeem | Traditioneel / Chinees / Zoeken / Engine / En / Kunstmatige / Intelligentie / Kunstmatige intelligentie / Data / Databank / Systeem |
| Taïpeh-stads gouvernement bevordert hogesnelheidsrail en natuurlijke taalverwerkingstechnologie | Taïpeh-stad / Government / Bevordert / Hogesnelheidsrail / En / Natuurlijke taal / Verwerking / Technologie | Taïpeh / Taïpeh-stad / Government / Bevordert / Hoogsnel / Rail / Hogesnelheidsrail / En / Natuurlijk / Taal / Natuurlijke taal / Verwerking / Technologie |
| Traditioneel Chinees en Japanse taal test en Rust 1.85 hybride zoekmachine | Traditioneel / Chinees / en / Japanse / taal / test / en / Rust / 1.85 / hybride / zoek / machine | Traditioneel / Chinees / en / Japanse / taal / te / st / test / en / Rust / 1.85 / hybride / zoek / machine |

Nieuwe woorden en hedendaagse socialemediabegrippen kunnen eveneens zonder handmatige regels natuurlijk worden gesplitst (bijv. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Voor scriptoverschrijdende vaktermen zoals `C++`, `Rust语言` en `GPT-4o模型` kan via een voorafgebouwde `.mdict`-gebruikerswoordenlijst de hele term direct vastgelegd worden (zie stap 4 in de vorige sectie).

## Algoritme en design

- Blockgevectoriseerde puntlineaire classificatie (PLC): naar voorbeeld van [Vaporetto](https://arxiv.org/abs/2406.17185) wordt segmentatie gemodelliseerd als lineaire score per karaktergap, waardoor Viterbi-lattices en dynamische heap-arrays volledig worden geëlimineerd. Het reguliere pad gebruikt een vaste continue stackbuffer van 128 slabs in combinatie met `i16x8`-prefixbesnoeiing via [fearless_simd](https://crates.io/crates/fearless_simd) voor batch-grensbeslissingen; korte zinnen in puur BMP-Han-karakters vallen verder op een ultraminnimale stackfastpath, met directe 3-byte-stapdecodering, voorafgevouwen `HAN4`-typebias en, onder de wiskundig bewezen voorwaarde dat geen `i16`-overflow optreedt, één-instructie `wrapping_add`-accumulatie, met extra werkgeheugen constant $O(1)$. `Search`-modus hergebruikt de trefresultaten van 2/3-karakterswoordenboeken die tijdens de scorefase in `u64`/`u128`-bitmaskers zijn opgeslagen, waardoor een tweede lookup voor lange woorden wordt gespaard.
- 8-slab SWAR SwissTable gefuseerde prefixboom (`FusedTrie`): eencaractergewichten, 2/3-gram-gewichten en tweelagenwoordenboekprefixmatching zijn gefuseerd in dezelfde statische zero-copystructuur, met verificatie via vaste slabgroeppartities tijdens de laadfase, waardoor segmentatie- en delingsoverhead op het heet pad wordt vermeden. BMP-Han-karakters in de hotzone worden in één stap via een directe array afgebeeld naar een compacte 14-bit karakter-ID; de 4-byte eencaractergewichtstabel is permanent in de L1-cache resident; overgangsslabs met diepte ≥ 2 gebruiken per groep van 8 slabs `u64`-carry-vrije SWAR-concurrente 7-bit-labelvergelijking, waarbij ongeveer 95% van de niet-treffende queries stopt na het laden van de eencaracter controlebyte zonder de hoofdsrabtabel aan te raken; interne knoesten dragen additioneel een 20-bit kindknoop-Bloomfilter en 2-bit woordenboeksterktelaag-bits, gecombineerd met softwareprefetching 4 karakters vooruit om geheugenacceslatentie te maskeren.
- SIMD sentence-boundary scanning en cross-script routing: documents zonder hiragana worden via `fearless_simd` `u8x16` whole-segment fast check direct over sentence splitting geskipped, CJK punctuation en fullwidth symbolen via interval fast path om Unicode slow-table lookup te omzeilen; documents met hiragana gebruiken een combinatie van hiragana en 515 Japanse/Chinese mutually exclusive Han-karakters (`O(1)` compile-time `[u64; 328]` bitmap lookup) om automatisch Chinese, Japanse of intra-sentence mixed segment routing te bepalen.
- Uniforme zero-cost trait abstractie: `Cut` uniformeert de `MCUT`, `Cutter`, `PlcSegmenter` entry points, `LangCut` en `LangPack` expanderen nieuwe talen via compile-time generic chain `LangChain<L, E>` (of slice/`Vec`), zero-size placeholder `NoLang::IS_EMPTY` elimineert overtollige branches op compile-time.
- `.mcut` en `.mdict` binaire formaten: `.mcut` (80-byte file header met 30-byte dubbellagig vocabulary-weights + type-table + `FusedTrie`) en `.mdict` (32-byte file header + mixed-script marker + Daciuk minimal acyclic FST) beide met magic number, load-time out-of-bounds validatie en `ihash::hash32` checksum, bij geslaagde validatie direct zero-copy referenced.

## Offline training en pre-built woordenboeken

De voorafgebouwde woordenlijsten worden voortdurend bijgewerkt; de corpus is sneller up-to-date dan traditionele statische woordenboeken: naast de basiscorpora van `Ultra-FineWeb-zh`, `FineWeb-2` en Universal Dependencies worden tevens real-time trending termen uit [Bluesky](https://bsky.network/) opgenomen, zodat hedendaagse nieuwe woorden zoals `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包` en `青鳥` direct uit de doos exact worden gesplitst.

De volledige corpora, crawlers en trainingstools worden afzonderlijk gehost in [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Sociale corpusverzameling op basis van PageRank (`mcut_train crawl`): door live-streams en themaseeds te combineren wordt een meertalig volgingsrelatienetwerk opgebouwd; via themagevoelig Personalized PageRank worden actieve accounts geselecteerd (standaard `min_follower = 10`, voor vereenvoudigd en traditioneel Chinees is er geen limiet — zoveel mogelijk wordt verzameld). Na het filteren van accounts met weinig posts en volgingsfraude wordt per taalmappenstructuur in `data/{zh,zh-TW,ja,th}` per persoon één [NestedText](https://nestedtext.org/)- (`.nt`)-bestand opgeslagen; voor het schrijven wordt automatisch per auteur de-duplicatie van originele posts en SimHash uitgevoerd en wordt incrementele bijwerking per `last_rkey`-controlpoint ondersteund.
- Semantische-hashdeduplicatie (`mcut_train dedup`): gebruikt 64-bits Charikar SimHash en 5-segment LSH (Hammingafstand niet groter dan 4 wordt als vergelijkbaar beschouwd) om over berichten heen te dedupliceren en onafhankelijke zinnen te splitsen; tegelijk wordt een corpusstroom met auteursidentificatie uitgevoerd om de verdeling over auteurs te meten.
- Tweestroomse niet-gesuperviseerde mijnbouw van nieuwe woorden (`mcut_train mine`): combineert webcorpora uit meerdere shards met sociale corpusstromen van meerdere auteurs, ontdekt nieuwe woorden op basis van Min-Split mutual information (PMI), linker- en rechtervertakkingsentropie ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), het aantal aangrenzende typen ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) en C-value-deelstringabsorptie met bijsturing, en filtert fragmenten en ruis via audits met `filter/*.txt` en handmatige woordenlijsten.
- AutoPhrase POS-grenzen + zelfdestillatie met woordniveau-MDL-EM (`mcut_train em-segment`): geïnspireerd op [AutoPhrase](https://arxiv.org/abs/1702.04457) en Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)) worden alleen hoogcohesieve nieuwe woorden die de toets op POS-grenzen en compressiewinst op woordniveau-MDL doorstaan aan de woordenlijst toegevoegd; er worden 3 rondes EM Viterbi-hersegmentatie uitgevoerd en via OpenCC (`s2twp`/`s2hk`) en fusie met echte nieuwe sociale woorden in Traditioneel Chinees wordt een tweelaagse kern-/uitgebreide woordenlijst gegenereerd.
- L1-L2 lineaire SVM en invloedsgebaseerde snoeiing (`mcut_train train`): coördinatafdaling lost een lineaire SVM met L1-regularisatie en L2-loss op, selecteert hoogrenderende n-grammen op basis van frequentiegewogen invloed $\sum |w| \cdot \sqrt{f}$ en kwantiseert en verpakt ze als `.mcut`.

Voer de volgende stappen uit wanneer u regelmatig de nieuwste sociale corpora wilt crawlen en de woordenboeken opnieuw wilt trainen en bijwerken:

```bash
# 1. Kloon de afzonderlijke corpus- en trainingsrepository
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Crawl incrementeel de nieuwste Bluesky-corpora op basis van PageRank naar data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semantische-hashdeduplicatie, tweestroomse nieuwe-woordextractie, EM-hersegmentatie en hertrain de 6 modelvarianten naar mcut_dict
./script/train_all.sh

# 4. Audit de nieuw toegevoegde OOV-woordenlijst en vergelijk de segmentatie tussen oude en nieuwe modellen (voeg ruiswoorden toe aan filter/zh.txt en voer opnieuw uit)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Compileer het tekstwoordenboek tot een zero-copy .mdict-binair woordenboek, of bekijk model-/woordenboekstatistieken
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Prestatietest details

${ ./bench/detail.md }
