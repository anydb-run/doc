# mcut

Zero-copy, nízka spotreba pamäte, vysoký prietok; tokenizačné slovníky s podporou zmiešaného viacjazyčného (zjednodušená čínčina, tradičná čínčina, japončina, thajčina atď.), určené pre fulltextové vyhľadávanie, zvýrazňovanie a scenáre s obmedzenými zdrojmi.

Nové slová a súčasné sociálne trendingové termíny sa prirodzene segmentujú bez manuálnych pravidiel (napr. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Pre medziskriptové odborné termíny ako `C++`, `Rust语言`, `GPT-4o模型` je možné pomocou predkonštruovaného `.mdict` uživateľského slovníka priamo zamknúť celé slovo.

Odhaľuje iba jednotné rozhranie na automatickú identifikáciu viacerých jazykov: globálna inštancia `MCUT` pripravená na okamžité použitie aj konfigurovateľný `Cutter::builder()` implementujú trait `Cut` s nulovými nákladmi na statickú distribúciu. Jadrový crate `mcut` je úplne oddelený od voliteľných balíčkov modelov rozdelenej podľa jazykov (predvolene je zabudovaný veľký slovník, no možno zvoliť aj malý alebo úplne odstrániť externé závislosti); všetky modely sa prostredníctvom reťazcov `&'static [u8]` načítavajú iba na čítanie a mapujú podľa potreby, takže pri studenom štarte nedochádza k žiadnemu alokovaniu na hromade. Pri inferencii sa používa rýchla cesta vyhradená výlučne pre čínske znaky na zásobníku spolu s vektorovaným určením hraníc pomocou `fearless_simd`; v stabilnom stave `cut_each` nealokuje na hromade a celý balík spĺňa `#![forbid(unsafe_code)]`.

## Vyhodnotenie výkonu

${ ./bench.md }

## Použitie a režimy tokenizácie

Nasledujúci príklad má rovnakú logiku ako [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Hneď pripravená globálna inštancia MCUT demonštruje presný, plný a hľadáci režim
  let text = "Nandžingský most Jang-c'chi";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Automatické rozpoznanie zmiešaných jazykov, tradičnej čínštiny a anglických/delených
  let mixed = "Jednotlivý test v kóde Qdrant, Rust 1.85 podporuje UTF-8 a GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Tradičná čínština a japonský test a zmesaný vyhľadávací engine Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Prívetný výstup s nulovou alokáciou zosúva, pričom sa zachovávajú byte-ofsety bielych znakov a interpunkcie
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, svet 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Prekonštruované prekrývanie používateľského slovníka .mdict s nulovou kópiou (podpora špecializovaných výrazov naprieč skriptmi, napr. jazyk Rust / model GPT-4o)
  let owned = OwnedUserDict::from_word_li(["jazyk Rust", "model GPT-4o"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Rád používam jazyk Rust na volanie modelu GPT-4o", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Pripojenie nového jazyka cez LangCut, pričom sa zachová vestojený viacjazykový zmesaný routing
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nandžing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Zobrazenie štatistík prázdneho modelu s nulovým kopírovaním
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Režimy tokenizácie

- `CutMode::Precise`: Jednopriechodové optimálne rozdelenie podľa bodových skóre hraníc, so zohľadnením ochrany tajskej TCC slabikových klastrí a tvrdých hraníc používateľského slovníka.
- `CutMode::Search`: Na základe presných slov dopĺňa 2/3-znakové podvýrazy zo slovníka pre slova s dĺžkou > 2 znakov; dlhé neznáme slová bez slovníkovej zhody sa rozkladajú podľa negatívneho prahu na slabé hranice a vypisuje sa pôvodné slovo, čím sa zvyšuje recall inverzného indexu vyhľadávača.
- `CutMode::Full`: Enumeruje všetky slovníkové prefixové zhody (vrátane inter-skriptových používateľských slovníkov), vhodné pre analýzu slovníkových zhôd; čínske znaky bez slovníkovej zhody sa delia na jednotlivé znaky, japonské na jemné skriptové úseky, tajskej TCC klastry ako spätný mechanizmus.

Jazyky bez oddelenia medzerou (kórejčina, angličtina, ruština, arabčina, gréčtina, hebrejčina, devanágari atď.) sa v režimoch Precise a Search automaticky zachovávajú vnútroslovné apostrofy, spojovníky, podčiarkovníky a oddelenie tisíctov/desatinná bodka (napr. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`); čísla sa jednotne označujú ako `TokenKind::Number`.

### Vrstvené rozdeľovanie slovníkov a strihanie feature

Modelové váhy sú rozdelené podľa „jazyk × veľkosť" do 6 nulovo závislých `#![no_std]` dátových crate, prísne bránených cez `dep:` a ťahaných na vyžiadanie; pri budúcom update len algoritmu crate nie je potrebné stiahnuť slovník znova. Ak sú pre rovnaký jazyk zároveň zapnuté veľký aj malý feature (napr. `--all-features` alebo miešané závislosti), aditívne sa priorituje veľký slovník a linker mŕtvym kódom odstraňuje malý:

| Feature / slovníkový balík | Slovník / počet slotov | Pôvodná veľkosť | Stiahnutie po kompresii (`gz`) | Zachované `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, predvolené) | 158 000 slov / 328 032 slotov | 4,15 MiB | 2,12 MiB | zjednodušené `0.9804` (hranica `0.9930`) · tradičné `0.9591` |
| `mcut_ja` (`ja`, predvolené) | 60 000 slov / 161 960 slotov | 2,09 MiB | 1,03 MiB | japonský `0.9843` (hranica `0.9943`) |
| `mcut_th` (`th`, predvolené) | 35 000 slov / 158 360 slotov | 1,99 MiB | 1,00 MiB | thajský `0.9214` (hranica `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48 000 slov / 101 360 slotov | 1,35 MiB | 0,68 MiB | zjednodušené `0.9162` (hranica `0.9695`) · tradičné `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25 000 slov / 60 328 slotov | 0,82 MiB | 0,39 MiB | japonský `0.9816` (hranica `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24 000 slov / 108 576 slotov | 1,37 MiB | 0,68 MiB | thajský `0.9015` (hranica `0.9629`) |

- Predvolené vlastnosti: `default = ["global", "lg"]` (povoliť globálne `MCUT` a veľké slovníky `zh`/`ja`/`th`, spolu tri jazyky `8,23 MiB` pôvodne / `4,15 MiB` stiahnutie `gz`).
- Lehký okrajový build: `default-features = false, features = ["global", "sm"]` (malé slovníky pre tri jazyky spolu `3.54 MiB` surové / `1.76 MiB` sťahovanie `gz`).
- Štvrťovanie a miešanie podľa jazyka: podporuje samotné `zh` alebo mix, napr. `["global", "zh", "ja-sm"]`.
- Externé nulové vloženie: `default-features = false` úplne nevloží model ani `MCUT`; s `Model::from_slice` / `UserDict::from_slice` sa priamo zero-copy mapuje bežiaci `mmap` slice; pri prekrytí daného jazyka cez `Cutter::builder().with_model(model)` sa príslušná vestojená `.rodata` stránka vôbec nečíta.

## Výsledky tokenizácie bežných čínštinských viet

Nasleduje skutočný výstup `MCUT` z `mcut_bench -- --sample` pre bežné čínske dvojzmyselné vety, trad. čínske vety a viacjazykové zmesané vety:

| Pôvodný text | Režim Precise | Režim Search |
|---|---|---|
| Nandžingský most Jang-c'chi | Mesto Nandžing / most Jang-c'chi | Nandžing / Mesto Nandžing / Jang-c'chi / most / most Jang-c'chi |
| Zosobášení a ešte nezosobášení | zosobášení / a / ešte / nie / zosobášení | zosobášení / a / ešte / nie / zosobášení |
| Výskum pôvodu života | výskum / život / - / pôvod | výskum / život / - / pôvod |
| Loptičky na ping-pong sa predali na dražbe | ping-pong / dražba / hotové | ping / ping-pong / dražba / hotové |
| Dáždivý deň nechať hosť, deň nechať ľudí, nenechať | dáždivý deň / nechať / hosť / deň / nechať ľudí / nenechať | dáždivý / daždivý deň / dáždivý deň / nechať / hosť / deň / nechať ľudí / nenechať |
| Úradníčka v odbore informatizácie a technológií každý mesiac prechádza podriadenými oddeleniami a osobne informuje o inštalačných prácach 24 prepínačov a iných technických zariadení | in / fo / úradníčka / oddelenie / každý mesiac / prechádza / podriadený / oddelenie / všetky / musí / osobne / informuje / 24 / kus / prepínač / a / technický / zariadenie / - / inštalácia / práca | in / fo / úradníčka / oddelenie / každý mesiac / prechádza / podriadený / oddelenie / všetky / musí / osobne / informuje / 24 / kus / prepojovacie / prepínač / a / technológia / technický / zariadenie / - / inštalácia / práca |
| Čínska ľudová banka oznámila zníženie sadzby povinných minimálnych rezerv | Čínska ľudová banka / oznámila / zníženie / vklady / rezervy / sadzba | Čína / čínski ľudia / ľud / banka / Číňania / Čínska ľudová banka / oznámila / zníženie / vklady / príprava / rezervy / sadzba |
| Rust 1.85 podporuje UTF-8, GPT-4o a v1.20.3 vysoko výkonné fulltextové vyhľadávanie | Rust / 1.85 / podporuje / UTF-8 / GPT-4o / a / v1.20.3 / vysoko výkonné / fulltextové / vyhľadávanie | Rust / 1.85 / podporuje / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / a / v1.20.3 / v1 / 20 / 3 / výkonné / vysoko výkonné / fulltextové / vyhľadávanie |
| Vyvíjam vyhľadávací engine v C++ a Rust | ja / používam / C / a / Rust / jazyk / vyvíjam / vyhľadávací engine | ja / používam / C / a / Rust / jazyk / vyvíjam / vyhľadávanie / index / engine / vyhľadávací engine |
| Dnes idem na Most Jang-c'chi v Nandžingu. Zajtra testujem v Tokiu. | dnes / idem / Mesto Nandžing / Most Jang-c'chi / zajtra / je / Tóquio / v / test / robí / | dnes / idem / Nandžing / Mesto Nandžing / Jang-c'chi / most / Most Jang-c'chi / zajtra / je / Tóquio / v / tes / to / test / robí / |
| Vyhľadávací engine a systém databázy umelej inteligencie v tradičnej čínštine | Tradičná / Čínština / Vyhľadávanie / Engine / A / Umelá inteligencia / Databáza / Systém | Tradičná / Čínština / Vyhľadávanie / Engine / A / Umelá / Inteligencia / Umelá inteligencia / Dáta / Databáza / Systém |
| Mestská správa v Tajpeje propaguje vysokorýchlostnú železnicu a technológie spracovania prirodzeného jazyka | Mesto Tajpej / vláda / propaguje / vysokorýchlostná železnica / a / spracovanie prirodzeného jazyka / technológia | Tajpej / Mesto Tajpej / vláda / propaguje / vysokorýchlostná / železnica / vysokorýchlostná železnica / a / prirodzený / jazyk / spracovanie prirodzeného jazyka / technológia |
| Tradičná čínština a japončina test a Rust 1.85 hybridný vyhľadávač | Tradičná / čínština / a / Japonsko / jazyk / test / a / Rust / 1.85 / hybridný / vyhľadávanie / engine | Tradičná / čínština / a / Japonsko / jazyk / tes / to / test / a / Rust / 1.85 / hybridný / vyhľadávanie / engine |

Nové výrazy aj súčasné populárne slová v sociálnych sieťach sa dajú prirodzene rozdeliť aj bez manuálnych pravidiel (napr. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Pre medziskriptové špecializované výrazy ako `C++`, `Rust语言`, `GPT-4o模型` je možné ich priamo zamknúť ako celý výraz pomocou predkonštruovaného používateľského slovníka `.mdict` (pozri predchádzajúca sekcia, krok 4).

## Algoritmus a dizajn

- Blokovo vektorizovaná bodová lineárna klasifikácia (PLC): Inšpirované [Vaporetto](https://arxiv.org/abs/2406.17185), tokenizácia sa modeluje ako lineárne skórovanie každého medziznakového priestoru, čím sa úplne eliminuje Viterbiov mriežka aj dynamické pole na kope. Štandardný priebeh využíva fixný 128slotový súvislý zásobníkový buffer a [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` s ostrihaným prefixom pre hromadné určovanie hraníc; čisté BMP čínske znakové krátke vety sa navyše dostávajú do minimálneho zásobníkového rýchleho priebehu, dešifrujú priamo s 3-bytovým krokom, predpohlcmujú bias typu `HAN4` a za predpokladu matematicky dokázaného absencie pretečenia `i16` akumulujú jednou inštrukciou `wrapping_add`, s dodatočnou prevádzkovou pamäťou ako konštantou $O(1)$. Režim `Search` opäť využíva výsledky zrážok slovnic 2/3 znakov zaznamenané do bitových másk `u64`/`u128` v fáze skórovania, čím sa vyhne sekundárnemu prehľadávaniu dlhých slov.
- 8slotový SWAR SwissTable fúzny prefixový strom (`FusedTrie`): váhy jednotlivých znakov, váhy 2/3-gramov a prefixové zhodovanie dvojvrstvovej slovníčnej hierarchie sú zoskupené do jednej statickej zero-copy štruktúry, s overovaním reznými úsekmi fixných slotových skupín v fáze načítania, čím sa eliminuje rozdelovanie a deľobná záťaž na horúcej ceste. BMP čínske znakové v horúcej zóne sa mapujú jednoznačne cez priamotlakové pole do 14-bitového kompaktného znakového ID; 4-bytová tabuľa váh jednotlivých znakov je trvalo rezidentná v L1 cache; prechodové sloty hĺbky ≥ 2 používajú súbežné porovnávanie 7-bitových štítkov SWAR bez prenosu v 8slotových skupinách `u64`, približne 95 % nezhodných dotazov sa ukončí už po načítaní jedného ovládacieho bajtu znaku bez prístupu k hlavnej slotovej tabuľke; vnútorné uzly nesú navyše 20-bitový Bloomov filter poduzlov a 2-bitové úrovňové bity sily slovníka, v kombinácii s softvérovým predstihnutým vyžiadaním 4 slov pre maskovanie latencie prístupu k pamäti.
- SIMD skenovanie vety-hraníc a inter-skriptový routing: Dokumenty bez kany sa cez `fearless_simd` `u8x16` celosegmentové rýchle rozhodnutie priamo preskočia rozdelenie na vety; CJK interpunkcia a plná-šírka symboly obídu pomalú Unicode tabuľku cez intervalový fast-path; dokumenty s kanou kombinujú kanu s 515 vzájomne exklusívnymi čínsko-japonskými znakmi (`O(1)` compile-time `[u64; 328]` bitmap lookup) a automaticky určia čínsku, japonskú alebo zmiešanú segmentovú cestu.
- Jednotný zero-cost trait abstrakcia: `Cut` spája vstupy `MCUT`, `Cutter`, `PlcSegmenter`; `LangCut` a `LangPack` rozširujú nové jazyky cez compile-time generic reťazec `LangChain<L, E>` (alebo slice/`Vec`); zero-size placeholder `NoLang::IS_EMPTY` eliminuje zbytočné odbočky v compile-time.
- Binárne formáty `.mcut` a `.mdict`: `.mcut` (80-bytový file header s 30 bajtmi dvojvrstevných slovníkových váh + typová tabuľka + `FusedTrie`) a `.mdict` (32-bytový file header + zmiešaný skript marker + Daciuk minimálny acyklický FST) – oboje nesi magic number, load-time overbound kontrolu a `ihash::hash32` checksum; po úspešnej validácii je možné zero-copy referenciu.

## Offline tréning a predkonštruované slovníky

Predkonštruované slovníky sa neustále iterujú a korpuser sa aktualizujú rýchlejšie než tradičné statické slovníky: okrem základných korpusov `Ultra-FineWeb-zh`, `FineWeb-2` a Universal Dependencies sa pripája aj [Bluesky](https://bsky.network/) s aktuálnymi výrazmi zo reálnych sociálnych sietí, vďaka čomu sa súčasné nové výrazy ako `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` dajú hneď a presne rozdeliť.

Kompletné korpustá, crawlere a tréningové nástroje sú nezávisle hostované na [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Zbieranie sociálnych korpusov na základe PageRank (`mcut_train crawl`): kombináciou live streamov a tématických semien sa konštruuje viacjazyčný graf sledovacích vzťahov; pomocou tém citlivého Personalized PageRank sa filtrujú aktívne účty (predvolené `min_follower = 10`, pre zjednodušenú aj tradičnú čínštinu bez horného limitu – zbiera sa všetko, čo ide), po odfilterovaní účtov s nízkou aktivitou a falošným sledovaním sa obsah ukladá do jazykových adresárov `data/{zh,zh-TW,ja,th}` do jedného [NestedText](https://nestedtext.org/)(`.nt`) súboru na osobu; pred zápisom sa automaticky odstránia duplikáty pôvodných príspevkov a SimHash v rámci jedného autora a podpora inkrementálnej aktualizácie z kontrolného bodu podľa `last_rkey`.
- Semantické hashovanie na odstránenie duplikátov (`mcut_train dedup`): použitie 64-bitového Charikar SimHash a 5-pásového LSH (Hammingova vzdialenosť ≤ 4 pre detekciu podobnosti) na cross-post de-duplikáciu a rozdeľovanie nezávislých viet, so synchronizovaným výstupom korpusových prúdov s autorovou identifikáciou na meranie medziazorskej distribúcie.
- Dvojpotokové bezdohľadné objavovanie nových slov (`mcut_train mine`): fúzovanie viacshardových webových korpusov a sociálnych multi-author korpusových prúdov, kombinácia Min-Split vzájomnej informácie (PMI), entropie ľavých a pravých konárov ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), počtu susedných typov ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) a korekcie absorpcie podreťazcov C-value na objavovanie nových slov, s filtráciou pomocou `filter/*.txt` a ručným auditom slovníka na odstránenie fragmentov a šumu.
- AutoPhrase hranica slovného druhu + MDL EM sebedestilácia na úrovni slov (`mcut_train em-segment`): inšpirované [AutoPhrase](https://arxiv.org/abs/1702.04457) a Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), do slovníka sa zapracúvajú iba vysoko súvislé nové slová, ktoré prejdú testom hranice slovného druhu a MDL kompresného zisku na úrovni slov, vykonaním 3 kolies EM Viterbi re-segmentácie a fúziou s OpenCC (`s2twp`/`s2hk`) a skutočnými tradičnouchínskymi sociálnymi novými slovami pre generovanie dvojúrovňového jadro/rozšíreného slovníka.
- L1-L2 lineárny SVM a orezávanie dopadu (`mcut_train train`): riešenie lineárneho SVM s L1 regularizáciou a L2 stratou prostredníctvom coordinate descent, filtrovanie vysokýzdavkových n-gramov podľa frekvenčne váhovaného dopadu $\sum |w| \cdot \sqrt{f}$ a kvantizácia a balenie do `.mcut`.

Keď je potrebné pravidelne získavať najnovšie sociálne korpustá a pretrénovať/aktualizovať slovník, vykonajte tieto kroky:

```bash
# 1. Sklonovať nezávislý repositór korpusu a tréningu
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Inkrementálny zber najnovšieho Bluesky korpusu na základe PageRank do data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semantické hash de-duplikácia, dvojpotokové objavovanie nových slov, EM re-segmentácia a pretrénovanie 6 úrovní modelov do mcut_dict
./script/train_all.sh

# 4. Audit nového OOV slovníka a porovnanie segmentácie starého a nového modelu (pridať šumové slová do filter/zh.txt a spustiť znova)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Kompilovať textový slovník do zero-copy binárneho .mdict slovníka, alebo zobraziť štatistiky modelu/slovníka
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Detaily vyhodnotenia výkonu

${ ./bench/detail.md }
