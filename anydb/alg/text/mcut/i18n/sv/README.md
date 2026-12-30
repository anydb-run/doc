# mcut

Nollkopiering, låg minnesanvändning, hög genomströmning och stöd för blandning av flera språk (förenklad kinesiska, traditionell kinesiska, japanska, thai m.fl.) – ett tokeniseringsbibliotek för fulltextsökning, markeringspositionering och resursbegränsade scenarier.

Nya ord och moderna sociala modeord kan segmenteras naturligt utan manuella regler (t.ex. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). För tvärskriptsdomäntermer som `C++`, `Rust语言` och `GPT-4o模型` kan hela ord låsas direkt via en förbyggd `.mdict`-användarordbok.

Exponerar endast ett enhetligt gränssnitt för automatisk identifiering av flera språk: både den färdiganvändbara globala instansen `MCUT` och den konfigurerbara `Cutter::builder()` implementerar traitet `Cut` med nollkostnad och statisk dispatch. Kärnlogikcraten `mcut` är helt frikopplad från de valfria modellpaketen som är uppdelade per språk (standard är att bädda in en stor ordlista, men man kan också välja en liten ordlista eller ta bort allt och montera externt); alla modeller mappas efter behov via skrivskyddade `&'static [u8]`-skivor med sidfel, kallstart utan heapallokering, inferens använder en snabb stackväg för enbart hanzi + `fearless_simd`-vektoriserad gränsbestämning, stabilt tillstånd `cut_each` utan heapallokering, och hela biblioteket har `#![forbid(unsafe_code)]`.

## Prestandautvärdering

${ ./bench.md }

## Användning och tokeniseringslägen

Följande exempel har samma logik som [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Den färdiganvändbara globala instansen MCUT demonstrerar exakt, full och sökläge
  let text = "Nanjings Yangtze-flodbro";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Identifierar automatiskt blandade språk, traditionell kinesiska samt engelska/siffror/versionsnummer-identifierare
  let mixed = "Qdrant-kod enhetstest, Rust 1.85 stöder UTF-8 och GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Traditionell kinesiska och japanska test samt Rust 1.85 blandad sökmotor";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Strömmande utdata utan heapallokering, som samtidigt bevarar byte-offset för blanksteg och skiljetecken
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, världen 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Förbuildad .mdict nollkopierings-användarlexikonöverskridning (stöder skriftövergripande specialtermer som Rust-språk / GPT-4o-modell etc.)
  let owned = OwnedUserDict::from_word_li(["Rust-språk", "GPT-4o-modell"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Jag gillar att använda Rust-språk för att anropa GPT-4o-modell", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Anslut nya språk via LangCut och behåll samtidigt den inbyggda blandade routing för flera språk
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello hej Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Visa statistik för nollkopierade tomma modeller
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Tokeniseringslägen

- `CutMode::Precise`: gör en enkelpass optimal segmentering baserat på punktvisa gränspoäng, med hänsyn till både thailändsk TCC-stavelseklusterskydd och användarordbokens hårda gränser.
- `CutMode::Search`: baserat på exakta ord kompletteras ord längre än 2 tecken med 2/3-teckensunderord som träffar i ordboken; långa okända ord vars underord inte träffar ordboken delas upp vid svaga gränser enligt negativa trösklar och det ursprungliga ordet skrivs ut, vilket förbättrar sökmotorers inverterade index-återkallning.
- `CutMode::Full`: räknar upp alla ordboksprefixmatchningar (inklusive tvärskriptsanvändarordboken), lämpligt för analys av ordboksträffar; hanzi utan ordboksträff faller tillbaka på enskilda tecken, japanska på fina skriptsegment och thai på TCC-kluster.

I icke-blankstegsseparerande språkfamiljer (koreanska, engelska, ryska, arabiska, grekiska, hebreiska, devanagari m.fl.) bevaras automatiskt apostrofer, bindestreck, understreck samt tusentals-/decimalpunktsanslutningar inom ord i exakt- och sökläge (t.ex. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), och siffror markeras enhetligt som `TokenKind::Number`.

### Skiktad uppdelning av ordlistor och funktionsborttagning

Modellvikter delas upp efter "språk × storlek" i 6 nollberoende `#![no_std]`-datacrates, som hämtas vid behov via strikt gating med `dep:`; framöver behöver ordboksdata inte laddas ner igen när endast algoritmcraten uppgraderas. När både stor/liten funktion för samma språk är aktiverad samtidigt (t.ex. `--all-features` eller blandade beroenden från flera håll) prioriteras den stora ordlistan på grund av additivitet, och den lilla ordlistan elimineras av länkarens dead code-eliminering:

| Funktion / ordlistepaket | Ordlista / slotstorlek | Rå storlek | Komprimerad nedladdning (`gz`) | Bevaren utvärdering `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, standard) | 158,000 ord / 328,032 platser | 4.15 MiB | 2.12 MiB | förenklad kinesiska `0.9804` (gräns `0.9930`) · traditionell kinesiska `0.9591` |
| `mcut_ja` (`ja`, standard) | 60,000 ord / 161,960 platser | 2.09 MiB | 1.03 MiB | japanska `0.9843` (gräns `0.9943`) |
| `mcut_th` (`th`, standard) | 35,000 ord / 158,360 platser | 1.99 MiB | 1.00 MiB | thailändska `0.9214` (gräns `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48,000 ord / 101,360 platser | 1.35 MiB | 0.68 MiB | förenklad kinesiska `0.9162` (gräns `0.9695`) · traditionell kinesiska `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25,000 ord / 60,328 platser | 0.82 MiB | 0.39 MiB | japanska `0.9816` (gräns `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24,000 ord / 108,576 platser | 1.37 MiB | 0.68 MiB | thailändska `0.9015` (gräns `0.9629`) |

- Standardfunktioner: `default = ["global", "lg"]` (aktiverar globala `MCUT` och de stora ordlistorna för `zh`/`ja`/`th`; de tre språken uppgår till `8.23 MiB` rå / `4.15 MiB` `gz`-nedladdning).
- Lättviktsbygge för edge: `default-features = false, features = ["global", "sm"]` (de tre språkens små ordlistor uppgår sammanlagt till `3,54 MiB` rådata / `1,76 MiB` `gz`-nedladdning).
- Per-språklig borttagning och blandning: stöder enbart `zh`, eller blandning som `["global", "zh", "ja-sm"]`.
- Extern nollinbäddning: `default-features = false` bäddar inte in modeller eller `MCUT` alls, och med `Model::from_slice` / `UserDict::from_slice` mappas körtidens `mmap`-skivor direkt med nollkopiering; när en språkmodell överlagras via `Cutter::builder().with_model(model)` accessas motsvarande inbyggda `.rodata`-sida inte alls.

## Tokeniseringseffekt för vanliga kinesiska meningar

Nedan följer `mcut_bench -- --sample`s uppmätta utdata från `MCUT` för vanliga kinesiska tvetydiga meningar, traditionella kinesiska meningar och flerspråkigt blandade meningar:

| Originaltext | Precise-läge | Search-läge |
|---|---|---|
| Nanjing Yangtze River Bridge | Nanjing / Yangtze River Bridge | Nanjing / Nanjing / Yangtze / Bridge / Yangtze River Bridge |
| De som är gifta och de som ännu inte är gifta | Gifta /s / och / ännu inte / gifta /s | Gifta /s / och / ännu inte / gifta /s |
| Att studera livets ursprung | Studera / livets / ursprung | Studera / livets / ursprung |
| Bordtennisracketen är slutsåld | Bordtennis / auktion / slutsåld | Pingpong / bordtennis / auktion / slutsåld |
| Regniga dagar håller gästen kvar, men himlen håller inte kvar personen | Regnig dag / hålla / gäst / himlen / hålla person / inte hålla | Regn / regndag / regnig dag / hålla / gäst / himlen / hålla person / inte hålla |
| Varje månad, när hon passerar underordnade avdelningar, måste kvinnliga tjänstemannen från industri- och informationsdepartementet personligen instruera om installationen av 24-portarsväxlar och andra tekniska komponenter | Industri- / informationsdepartementet / kvinnlig / tjänsteman / varje månad / passera / underordnad / avdelning / alla / måste / personligen / instruera / 24 / portars / växel / och / andra / tekniska / komponenter /s / installation / arbete | Industri- / informationsdepartementet / kvinnlig / tjänsteman / varje månad / passera / underordnad / avdelning / alla / måste / personligen / instruera / 24 / portars / växel / växel / och / andra / teknik / tekniska / komponenter /s / installation / arbete |
Kinas centralbank meddelar sänkning av reservkravet för insättningar
Rust 1.85 stöder UTF-8, GPT-4o och v1.20.3 för högpresterande fulltextsökning
Jag utvecklar en sökmotor med C++ och Rust
Idag åker jag till Yangtze-flodens bro i Nanjing. Imorgon testar jag i Tokyo.
Sökmotor för traditionell kinesiska och databassystem med artificiell intelligens
Taipeis stadspushar höghastighetståg och teknik för naturlig språkbehandling
Hybrid sökmotor för traditionell kinesiska, japanska tester och Rust 1.85

Nya ord och samtida sociala trendord segmenteras också naturligt utan manuella regler (t.ex. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). För domänspecifika ord över skript som `C++`, `Rust语言`, `GPT-4o模型` kan hela ordet låsas direkt via en förbyggd `.mdict`-användarordbok (se steg 4 i föregående avsnitt).

## Algoritm och design

- Blockvisuell vektoriserad punktvis linjär klassificering (PLC): Inspirerad av [Vaporetto](https://arxiv.org/abs/2406.17185) modelleras segmentering som linjär poängsättning vid varje teckenmellanrum, vilket helt eliminerar Viterbi-rutnätet och dynamiska arrays i heap. Den vanliga sökvägen använder en fast 128-slot kontinuerlig stackbuffert med [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8`-prefixtrimning för batchade gränslägen; rena BMP CJK-kortfaser faller ytterligare in i en minimal stack-snabbväg med direkt 3-bytesskede-avkodning, förutfällad `HAN4`-typbias och eninstruktionens `wrapping_add`-ackumulering under förutsättning av matematiskt bevisad avsaknad av `i16`-overflow, med extra arbetsminne konstant $O(1)$. `Search`-läget återanvänder 2/3-ordlexikonträffar som noterats i `u64`/`u128`-bitmasker under poängsättningsfasen, vilket undviker sekundär uppslagning för långa ord.
- 8-slot SWAR SwissTable-fusionerat prefixträd (`FusedTrie`): Fuserar enskilda tecken vikter, 2/3-gram-vikter och tvånivålexikon prefixmatchning i en statisk zero-copy-struktur, med validering enligt fasta slotgruppslicar vid laddningstid för att undvika segmentering och divisionskostnad på het sökväg. BMP CJK-tecken i het zonen kartläggs i ett steg via direktindexerad array till 14-bitars kompakt tecken-ID; 4-bytars enskild-tecken-vikttabell är resident i L1-cache; övergångsslots med djup ≥ 2 använder per 8-slot-grupp `u64` bärarleds SWAR 7-bitars etiketter för parallell jämförelse, så att ca 95 % av missade förfrågningar avslutas efter laddning av enskilt tecken kontrolbyte utan att beröra huvudslottstabellen; interna noder bär dessutom 20-bitars barnnode-Bloomfilter och 2-bitars ordlistans stark/svag nivåbitar, med 4-ords software-prefetching som maskerar minneslatens.
- SIMD-meninggränsskanning och tvärskriptsrouting: dokument utan kana hoppar direkt över meningsuppdelning genom snabb helhetsbedömning med `fearless_simd` `u8x16`; CJK-skiljetecken och fullbreddstecken kringgår Unicodes långsamma tabellslagning via en snabb intervallväg; dokument med kana kombinerar kana och 515 ömsesidigt uteslutande kinesiska/japanska hanzi (`O(1)` kompileringstidsuppslag i bitmapp `[u64; 328]`) för att automatiskt bestämma routing för kinesiska, japanska eller blandad segmentering inom meningen.
- Enhetlig nollkostnads-traitabstraktion: `Cut` förenar ingångarna `MCUT`, `Cutter` och `PlcSegmenter`; `LangCut` och `LangPack` utökar med nya språk via en kompileringstidsgenerisk kedja `LangChain<L, E>` (eller slice/`Vec`), och den nollstora platshållaren `NoLang::IS_EMPTY` eliminerar överflödiga grenar vid kompilering.
- Binärformat för `.mcut` och `.mdict`: `.mcut` (80-byte filhuvud med 30-byte dubbelnivåordboksvikter + typtabell + `FusedTrie`) och `.mdict` (32-byte filhuvud + blandad skriptmarkör + Daciuks minimala acykliska FST) har båda magiska tal, gränskontroll vid laddning och `ihash::hash32`-kontrollsumma; när kontrollen godkänns kan de refereras med nollkopiering.

## Offlineträning och förbyggda ordböcker

Förbyggda ordböcker hålls kontinuerligt uppdaterade och korpusen är mer aktuell än traditionella statiska ordlistor: förutom baskorpusarna `Ultra-FineWeb-zh`, `FineWeb-2` och Universal Dependencies integreras även realtidstrendord från det verkliga sociala nätverket [Bluesky](https://bsky.network/), så att samtida nyord som `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` segmenteras korrekt direkt ur lådan.

Den fullständiga korpusen, crawlers och träningsverktyg finns separat hostade på [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- PageRank-baserad insamling av sociala korpusar (`mcut_train crawl`): kombinerar liveströmmar och ämnesfrön för att bygga en flerspråkig följargraf, filtrerar aktiva konton med ämneskänslig Personalized PageRank (standard `min_follower = 10`, ingen övre gräns för förenklad och traditionell kinesiska – allt som finns samlas in), filtrerar bort konton med låg postfrekvens och massföljande konton och lagrar sedan i språkseparerade kataloger `data/{zh,zh-TW,ja,th}` med en [NestedText](https://nestedtext.org/)-fil (`.nt`) per person; före skrivning dedupliceras automatiskt originalinlägg inom samma författare och med SimHash, och inkrementell uppdatering från brytpunkt via `last_rkey` stöds.
- Semantisk hash-deduplicering (`mcut_train dedup`): använder 64-bitars Charikar SimHash och 5-segments LSH (Hammingavstånd högst 4 bedöms som lika) för deduplicering över inlägg och delar upp i oberoende meningar, och skickar samtidigt ut en korpusström med författar-ID för att mäta fördelning över författare.
- Tvåströms oövervakad nyordsutvinning (`mcut_train mine`): smälter samman webkorpus från flera shards med sociala korpusströmmar från flera författare, kombinerar Min-Split mutual information (PMI), vänster/höger branchningsentropi ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), antal angränsande typer ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) och C-value-delsträngsabsorption för korrigering för att upptäcka nya ord, och filtrerar fragment och brus via `filter/*.txt` och manuell ordlistegranskning.
- AutoPhrase-ordklassgräns + ordnivå-MDL EM-självdestillation (`mcut_train em-segment`): med inspiration från [AutoPhrase](https://arxiv.org/abs/1702.04457) och Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)) infogas endast högkohesiva nyord som klarar testet med ordklassgräns och ordnivå-MDL-komprimeringsvinst i ordlistan, och 3 omgångar EM Viterbi-omtokenisering körs och via OpenCC (`s2twp`/`s2hk`) och verkliga traditionellt kinesiska sociala nyord fusioneras en dubbelnivå kärn-/utökningsordlista.
- L1-L2 linjär SVM och påverkansbaserad beskärning (`mcut_train train`): koordinatnedstigning löser L1-regulär L2-loss linjär SVM, väljer högavkastande n-gram efter frekvensviktad påverkan $\sum |w| \cdot \sqrt{f}$ och kvantiserar och paketerar dem som `.mcut`.

När du regelbundet behöver hämta den senaste sociala korpusen och träna om för att uppdatera ordböckerna, följ stegen nedan:

```bash
# 1. Klona det separata korpus- och träningsarkivet
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Hämta inkrementellt den senaste Bluesky-korpusen till data/{zh,zh-TW,ja,th} baserat på PageRank
./script/crawl.sh

# 3. Semantisk hash-deduplicering, tvåströms nyordsutvinning, EM-omtokenisering och omträning av 6 modellnivåer till mcut_dict
./script/train_all.sh

# 4. Granska den nya OOV-ordlistan och jämför tokenisering mellan nya och gamla modeller (lägg till brusord i filter/zh.txt och kör om)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Kompilera textordboken till en nollkopierad `.mdict`-binärordbok, eller visa statistik för modell/ordbok
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Prestandautvärderingsdetaljer

${ ./bench/detail.md }
