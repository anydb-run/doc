# mcut

Zero-copy, nízká spotřeba paměti, vysoký průtok – tokenizační knihovna pro smíšené vícejazykové vstupy (jednoduchá čínština, tradiční čínština, japonsština, thajština aj.), určená pro plnotextové vyhledávání, lokalizaci zvýraznění a scénáře s omezenými zdroji.

Nová a současná trendy sociální termíny lze přirozeně tokenizovat bez ručních pravidel (např. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Pro `C++`, `Rust语言`, `GPT-4o模型` a další přeskriptové oborové výrazy lze předkonstruovanými `.mdict` uživatelskými slovníky přímo uzamknout celá slova.

Zajišťuje pouze unifikované rozhraní pro automatickou detekci více jazyků: globální instance `MCUT` připravená k okamžitému použití i konfigurovatelný `Cutter::builder()` implementují trait s nulovým nákladem statické distribuce `Cut`. Jádrový crate `mcut` je zcela oddělený od volitelných modelových balíčků rozdělených podle jazyka (výchozí: vstavený velký slovník, dále lze zvolit malý slovník nebo zcela odstranit a připojit externě); všechny modely používají read-only slice `&'static [u8]` s mapováním po stránkách na požadání, studený start s nulovou alokací heapu, inference využívá čistě CJK stack fast path + vektorizovanou detekci hranic `fearless_simd`, v ustáleném režimu `cut_each` nulová alokace heapu, celá knihovna `#![forbid(unsafe_code)]`.

## Hodnocení výkonu

${ ./bench.md }

## Použití a režimy tokenizace

Níže uvedený příklad má stejnou logiku jako [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Globální instance MCUT (out-of-the-box) – ukázka přesného, plného tokenizačního a vyhledávacího režimu
  let text = "Nankingský most přes řeku Jang-c'";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Automatická detekce smíšených jazyků, tradiční čínštiny a anglických/digitálních/verzovacích identifikátorů
  let mixed = "Qdrant kód jednotkový test，Rust 1.85 podporuje UTF-8 a GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Tradiční čínština a japonština test a Rust 1.85 smíšený vyhledávač";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Streamový výstup s nulovou alokací heapu, souběžně zachovává bytová offseta mezer a interpunkce
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, svět 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Předběžně sestavená překryvná vrstva uživatelského slovníku .mdict s nulovým kopírováním (podpora mezikriptových odborných výrazů: jazyk Rust / model GPT-4o aj.)
  let owned = OwnedUserDict::from_word_li(["Rust jazyk", "GPT-4o model"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Rád používám Rust jazyk k volání GPT-4o modelu", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Připojení nového jazyka přes LangCut, s zachováním vestavěného vícejazykového smíšeného routeru
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nanking!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Zobrazení statistiky zero-copy prázdného modelu
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Režimy tokenizace

- `CutMode::Precise`: jednonáborové optimální tokenizace podle bodového skóre hranic, s ochranným zohledněním thajských TCC sylabických clusterů a tvrdých hranic uživatelského slovníku.
- `CutMode::Search`: na základě přesných slov doplňuje pro slova delší než 2 znaky podznaky o délce 2/3 znaků shodné se slovníkem; dlouhá neobsazená slova bez slovníkové shody se rozdělí na slabé hranice dle negativního prahu a vydaní původního slova, čímž se zvyšuje recall reverzních indexů vyhledávače.
- `CutMode::Full`: vyčíslení všech prefixových shod ve slovníku (včetně přeskriptových uživatelských slovníků), vhodné pro analýzu slovníkových shod; čínské znaky bez slovníkové shody se tokenizují po jednotlivých znacích, japonština po jemných skriptových segmantech, thajština po TCC klastrech (fallback).

Neseparaované mezerou jazykové rodiny (korejština, angličtina, ruština, arabština, řečtina, hebrejština, devanágari aj.) se v přesném i vyhledávacím režimu automaticky zachovávají vnitroslovní apostrofy, pomlčky, podtržítka a spojování tisícovkových/desetinných oddělovačů (např. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`); čísla se uniformně označují jako `TokenKind::Number`.

### Hierarchické rozdělení slovníků do balíčků a ořezávání funkcí

Modelové váhy jsou rozděleny podle „jazyk × velikost" do 6 nulozávislostních datových crate `#![no_std]`, přísně ovládaných přes `dep:` a načítaných podle potřeby; při budoucím upgrade pouze algoritmového crate se nemusí znovu stahovat slovníková data. Jsou-li pro stejný jazyk současně aktivní velké i malé funkce (např. `--all-features` nebo promíchané multi-závislosti), aditivně prioritně se volí větší slovník a linkér eliminuje menší slovník jako mrtvý kód:

| Funkce / slovníkový balíček | Slovník / počet slotů | Původní velikost | Komprimované stažení (`gz`) | Zachované hodnocení `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`，výchozí） | 158 000 slov / 328 032 slotů | 4.15 MiB | 2.12 MiB | zjednodušenina `0.9804` (hranice `0.9930`) · tradiční `0.9591` |
| `mcut_ja`（`ja`，výchozí） | 60 000 slov / 161 960 slotů | 2.09 MiB | 1.03 MiB | japonština `0.9843` (hranice `0.9943`) |
| `mcut_th`（`th`，výchozí） | 35 000 slov / 158 360 slotů | 1.99 MiB | 1.00 MiB | thajština `0.9214` (hranice `0.9703`) |
| `mcut_zh_sm`（`zh-sm`） | 48 000 slov / 101 360 slotů | 1.35 MiB | 0.68 MiB | zjednodušenina `0.9162` (hranice `0.9695`) · tradiční `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25 000 slov / 60 328 slotů | 0.82 MiB | 0.39 MiB | japonština `0.9816` (hranice `0.9933`) |
| `mcut_th_sm`（`th-sm`） | 24 000 slov / 108 576 slotů | 1.37 MiB | 0.68 MiB | thajština `0.9015` (hranice `0.9629`) |

- Výchozí vlastnosti: `default = ["global", "lg"]` (aktivace globálního `MCUT` a velkých slovníků pro `zh`/`ja`/`th`, celkem pro tři jazyky `8.23 MiB` nekomprimovaně / `4.15 MiB` ke stažení `gz`).
- Lehké edge sestavení: `default-features = false, features = ["global", "sm"]` (celkem pro tři jazyky malá slovníka `3.54 MiB` původních / `1.76 MiB` stažení `gz`).
- Řez a míchání podle jazyka: podpora samostatného zapnutí `zh` nebo míchání např. `["global", "zh", "ja-sm"]`.
- Externí nulové vložení: `default-features = false` zcela bez vložení modelů a `MCUT`, v kombinaci s `Model::from_slice` / `UserDict::from_slice` přímo zero-copy mapování runtime `mmap` slice; při přepsání daného jazyka přes `Cutter::builder().with_model(model)` se odpovídající vestavěné `.rodata` stránky vůbec neobsluhují.

## Výsledky tokenizace běžných čínských vět

Níže jsou změřené výstupy `MCUT` z `mcut_bench -- --sample` pro běžné čínské nejednoznačné věty, tradícní věty a vícejazykové smíšené věty:

| Původní text | Režim Precise | Režim Search |
|---|---|---|
| Nanjinský most přes Jang-c' | město Nanjing / most přes Jang-c' | Nanjing / město Nanjing / Jang-c' / most / most přes Jang-c' |
| Oženění a ti, kteří ještě ne | oženi / · / a / ještě / ne / oženi / · | oženi / · / a / ještě / ne / oženi / · |
| Výzkum původu života | výzkum / života / · / původ | výzkum / života / · / původ |
| Aukce stolního tenisu skončila | stolní tenis / aukce / dokončeno | ping-pong / stolní tenis / aukce / dokončeno |
| deštný den podržet hosty den podržet nepouštět | deštný den / podržet / host / den / zadržet hosty / nepouštět | déšť / deštný / deštný den / podržet / host / den / zadržet hosty / nepouštět |
Úřednice z odboru průmyslu a informačních technologií musí každý měsíc při návštěvách podřízených oddělení osobně předávat pokyny k instalaci technických komponentů, jako jsou 24portové switche.
| Čínská lidová banka oznámila snížení sazby povinných minimálních rezerv | Čínská lidová banka / oznámila / snížení / vkladů / povinných / rezerv / sazba | Čína / občané / lid / banka / Číňané / Čínská lidová banka / oznámila / snížení / vklady / příprava / povinné rezervy / sazba |
| Rust 1.85 podporuje UTF-8, GPT-4o a vysoce výkonné fulltextové vyhledávání ve verzi v1.20.3 | Rust / 1.85 / podporuje / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / a / vysoce výkonné / fulltextové / vyhledávání |
| Vytvářím vyhledávač pomocí jazyků C++ a Rust | Já / používám / C / a / Rust / jazyky / vytvářím / vyhledávač | Já / používám / C / a / Rust / jazyky / vytvářím / vyhledávání / index / motor / vyhledávač |
| Dnes jedu na most Jang-c’-ťiang v Nankingu. Zítra budu v Tokiu testovat. | Dnes / jet / Nanking / most Jang-c’-ťiang / zítra / は / Tokio / ve / testovat / š / mas | Dnes / jet / Nanking / Nanking / Jang-c’ / most / most Jang-c’-ťiang / zítra / は / Tokio / ve / Tes / to / testovat / š / mas |
| Systém vyhledávače v tradiční čínštině a databáze umělé inteligence | Tradiční / čínština / vyhledávání / motor / a / umělá inteligence / databáze / systém | Tradiční / čínština / vyhledávání / motor / a / umělá / inteligence / umělá inteligence / data / databáze / systém |
| Magistrát města Tchaj-pej prosazuje vysokorychlostní železnici a technologii zpracování přirozeného jazyka | Tchaj-pej / Magistrát města Tchaj-pej / vláda / prosazuje / vysokorychlostní / železnice / vysokorychlostní železnice / a / přirozený / jazyk / zpracování / technologie |
| Smíšený vyhledávač pro tradiční čínštinu, japonštinu a testy s Rustem 1.85 | Tradiční / čínština / a / japonský / jazyk / testy / a / Rust / 1.85 / smíšený / vyhledávání / motor | Tradiční / čínština / a / japonský / jazyk / Tes / to / testy / a / Rust / 1.85 / smíšený / vyhledávání / motor |

Nová slova i aktuální sociální klíčová slova lze přirozeně tokenizovat bez ručních pravidel (např. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Pro mezikriptové oborové výrazy jako `C++`, `Rust语言`, `GPT-4o模型` lze pomocí předem sestaveného uživatelského slovníku `.mdict` přímo uzamknout celý výraz jako jednotku (viz bod 4 v předchozí sekci).

## Algoritmy a návrh

- Bloková vektorizovaná bodová lineární klasifikace (PLC): Vychází z [Vaporetto](https://arxiv.org/abs/2406.17185), které modeluje tokenizaci jako lineární skórování pro každou mezitu znaků a zcela eliminuje Viterbiho mřížku i dynamická pole v kólu. Běžná cesta využívá pevný 128slotový souvislý zásobníkový buffer a [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` pro prefixové ořezání a dávkové určení hranic; krátké věty složené čistě z BMP kančí znaků se navíc dostávají do minimální zásobníkové rychlé cesty s přímým dekódováním v 3bytečných krocích, předem složeným typovým biasem `HAN4` a za předpokladu matematicky prokázané nepřekročitelnosti `i16` s jednonáročou akumulací `wrapping_add`, při konstantní dodatečné pracovní paměti $O(1)$. Režim `Search` znovu využívá výsledky zásahu 2/3-znakového slovníku z fáze skórování zapsané do
- 8slotový SWAR SwissTable fúzovaný prefixový strom (`FusedTrie`): sloučí váhy jednotlivých znaků, váhy 2/3-gramů a prefixové shody dvojúrovňového slovníku do stejné statické nulokopírovací struktury a při načítání prověří řezování podle pevných slotových skupin, čímž se vyhne segmentaci a overheadu dělení v horké cestě. Kančí znaky BMP v horké zóně se přes přímý indexovací array mapují jedním krokem na 14bitové kompaktní ID znaků; 4bajtová váhová tabulka pro jednotlivé znaky trvale reziduje v L1 cache; přechodové sloty hloubky ≥ 2 používají souběžné porovnání 7bitových štítků bez přenosu SWAR ve skupinách po 8 slotů v `u64`, přibližně 95 % neúspěšných dotazů skončí po načtení jednoznakového kontrolního bajtu, aniž by se dotkly hlavní slotové tabulky; vnitřní uzly navíc nesou 20bitový Bloomův filtr pro dětské uzly a 2bitové bity úrovně síly slovníku, ve spojení s softwarovým prefetchováním o 4 znaky napřed, které maskuje zpoždění přístupu k paměti.
- SIMD skenování hranic vět a přeskriptové routerování: dokumenty bez katanakany přes `fearless_simd` `u8x16` celouhromadové rychlé rozhodování přímé přeskočí po-satové segmentaci, CJK interpunkce a plnošířkové symboly přes intervalový fast path obejdou pomalé Unicode tabulkové dotazy; dokumenty s katanakanou kombinují katanakanu s 515 čínsko-japonskými vzájemně výhradními znaky (`O(1)` kompilační `[u64; 328]` bitmapový lookup) pro automatické rozhodování mezi čínštinou, japonštinou nebo míchaným segmentem ve větě.
- Unifikovaná nulonákladová trait abstrakce: `Cut` unifikuje vstupní body `MCUT`, `Cutter` a `PlcSegmenter`, `LangCut` a `LangPack` rozšiřují nové jazyky přes kompilační generic chain `LangChain<L, E>` (nebo slice/`Vec`), nulozměrový placeholder `NoLang::IS_EMPTY` eliminuje zbytečné větvení v kompilační fázi.
- Binární formáty `.mcut` a `.mdict`: `.mcut` (80bytes hlavička souboru obsahuje 30bytes dvoustupňové váhy slovníku + tabulka typů + `FusedTrie`) i `.mdict` (32bytes hlavička souboru + míchaný skriptový marker + Daciukův minimální acyklický FST) jsou opatřeny magic number, kontrolou překročení hranic při načítání a kontrolním součtem `ihash::hash32`; po úspěšné kontrole lze referenceovat s nulovým kopírováním.

## Offline trénink a předkonstruované slovníky

Předem sestavené slovníky se neustále aktualizují a jejich korpus je aktuálnější než u tradičních statických slovníků: kromě základního korpusu `Ultra-FineWeb-zh`, `FineWeb-2` a Universal Dependencies se současně integrují živá klíčová slova z [Bluesky](https://bsky.network/), díky čemuž jsou současná nová slova jako `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` přesně tokenizována ihned po nasazení.

Komplet korpus, crawler a tréninkové nástroje jsou nezávisle hostované v [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Sběr sociálního korpusu založený na PageRank (`mcut_train crawl`): kombinuje livestreamy a tématická semenná slova pro výstavbu vícejazyčného grafu sledujících, filtruje aktivní účty pomocí tématově citlivého Personalized PageRank (výchozí `min_follower = 10`, pro zjednodušenou i tradiční čínštinu bez horního limitu – sbírá se vše dostupné), po odstranění účtů s nízkým počtem příspěvků a farm sledujících se data ukládají do jazykových adresářů `data/{zh,zh-TW,ja,th}`, každý autor má jeden soubor [NestedText](https://nestedtext.org/) (`.nt`); před zápisem se automaticky provádí deduplikace originálních příspěvků a SimHash v rámci jednoho autora a podporuje se inkrementální aktualizace podle `last_rkey`.
- Sémantické hashování pro odstranění duplikátů (`mcut_train dedup`): 64bitový Charikar SimHash s 5segmentovým LSH (Hammingova vzdálenost ≤ 4 pro určení podobnosti) pro mezizáznamovou deduplikaci a rozdělení nezávislých vět, synchronní výstup korpusového toku s autorovými identifikátory pro měření mezi-autorské distribuce.
- Dvousměrový nehlídaný datamining nových slov (`mcut_train mine`): fúze více-shard webových dat a sociálního víceautorového toku, kombinace Min-Split vzájemné informace (PMI), levou a pravou větvovou entropii ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), počtu sousedních typů ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) a korekce C-value podřetězcové absorpce pro objevování nových slov, následné filtrování fragmentů a šumu přes `filter/*.txt` a ruční audit slovníku.
- AutoPhrase part-of-speech hranice + slovní MDL EM samoodpaření (`mcut_train em-segment`): inspirace [AutoPhrase](https://arxiv.org/abs/1702.04457) a Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), pouze vysoko koherentní nová slova, která projdou testem part-of-speech hranice a slovní MDL kompresní zisky, se začlení do slovníku; 3 kola EM Viterbi re-tokenizace a fúze s reálnými tradičně čínskými sociálními novými slovy přes OpenCC (`s2twp`/`s2hk`) generují dvoustupňový jádrový/rozšířený slovník.
- L1-L2 lineární SVM a řez dle vlivu (`mcut_train train`): koordinátní sestupné řešení L1 regularizované L2-loss lineární SVM, filtrace vysokozisku n-gramů podle frekvenčně váženého vlivu $\sum |w| \cdot \sqrt{f}$ a kvantizační balíčkování do `.mcut`.

Pro pravidelné načítání nejnovějšího sociálního korpusu a retrainování aktualizace slovníku postupujte podle následujících kroků:

```bash
# 1. Klonování nezávislého korpusu a tréninkového repozitáře
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Inkrementální načítání nejnovějšího Bluesky korpusu na základě PageRank do data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Sémantické hash deduplikace, dvousměrový datamining nových slov, EM re-tokenizace a retrain 6 úrovní modelů do mcut_dict
./script/train_all.sh

# 4. Audit nového OOV slovníku a srovnání tokenizace starého a nového modelu (přidání šumových slov do filter/zh.txt a restart)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Kompilace textového slovníku do zero-copy binárního .mdict slovníku, nebo zobrazení statistik modelu/slovníku
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Podrobnosti o testech výkonu

${ ./bench/detail.md }
