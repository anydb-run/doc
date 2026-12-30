# mcut

Nullamásolás, alacsony memóriaigény, nagy átfolyás; kevert többnyelvű (egyszeres kínai, hagyományos kínai, japán, thai stb.) szóbontó szótár, amely teljes szövegű keresésre, kiemelési pozicionálásra és erőforrás-korlátozott környezetekre van tervezve.

Az új szavak és a kortárs közösségi média trendi kifejezések kézi szabályok nélkül is természetesen szétválaszthatók (pl. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Az írásmódköti szakmai kifejezések (pl. `C++`, `Rust语言`, `GPT-4o模型`) előre elkészített `.mdict` felhasználói szótárakkal közvetlenül egész szavak szintjén rögzíthetők.

Kizárólag egységes, többnyelvű automatikus felismerési interfészt nyújt: a készre csomagolt globális `MCUT` példány és a konfigurálható `Cutter::builder()` egyaránt megvalósítja a zero-cost statikus dispatch `Cut` trájtt. A `mcut` központi logikai crate és a nyelvenként szétválasztható opcionális modellcsomagok teljesen szétválaszthatók (alapértelmezés szerint nagy szótár ágyazva, alternatívaként kis szótár vagy teljes kivágás és külső csatolás); minden modell `&'static [u8]` csak-olvasási szeletként, kérésre történő oldalkéréses leképezéssel, hideg indításnál nulla heap-allokáció; az inferencia tisztán CJK-karakteres stacken belüli gyorsút + `fearless_simd` vektorizált határmeghatározás, steady-state `cut_each` esetén nulla heap-allokáció, az egész könyvtár `#![forbid(unsafe_code)]`.

## Performanciam-bemérés

${ ./bench.md }

## Használat és szóbontási módok

Az alábbi példa logikája megegyezik a [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs) fájléval:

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
  // 1. A készre csomagolt globális MCUT példány bemutatja a pontos, teljes és keresési módot
  let text = "Nanjing város Jangce-hídja";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Automatikus felismerés kevert nyelvek, hagyományos kínai és angol/szám/verziószám-azonosítók
  let mixed = "Qdrant kódjában egységteszt, a Rust 1.85 támogatja az UTF-8-at és a GPT-4o-t";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Hagyományos kínai és japán teszt, valamint Rust 1.85 kevert keresőmotor";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Nulla heap-allokációs streamelt output, a szóközök és írásjelek bájt-eltolódásának egyidejű megőrzésével
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, világ 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Előre elkészített .mdict nullakópiás felhasználói szótár-felülírás (Rust nyelvi / GPT-4o modell stb. szkripteken átívelő szakszavak támogatása)
  let owned = OwnedUserDict::from_word_li(["Rust nyelv", "GPT-4o modell"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Szeretem Rust nyelvvel hívni a GPT-4o modellt", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Új nyelvi csatlakoztatás a LangCut révén, a beépített többnyelvű kevert útválasztás megőrzésével
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nanjing város!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Nulla-másolású üres modell statisztikájának megtekintése
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Szóbontási módok

- `CutMode::Precise`: Pontos határelemzési pontszám alapján egyetlen átmenetű optimális szétválasztás, figyelemmel a thai TCC szillabuszklaszterek megőrzésére és a felhasználói szótár merev határaira.
- `CutMode::Search`: A pontos szavak alapján a 2 karakternél hosszabb szavaknál szótárból talált 2/3 karakters hosszú részsavakat kiegészít; a szótárban nem talált, hosszú nem-reisztrált szavakat negatív küszöbérték alapján gyenge határon szétbontva az eredeti szót adja ki, javítva a keresőmotor inverz indexének recall értékét.
- `CutMode::Full`: Minden szótári előtag-egyeztetés felsorolása (írásmódköti felhasználói szótárak is), szótárallás-elemzéshez ajánlott; szótárban nem talált CJK-karakterek egyenként, japán a finom írásmódcsoportok szerint, thai TCC klaszterek szerint kerülnek visszaállításra.

A nem szóközzel szétválasztott nyelvcsoportok (koreai, angol, orosz, arab, görög, héber, devanágari stb.) pontos és keresési módban automatikusan megőrzik a szavakon belüli apostroft, kötőjelet, alácsont és az ezresek/vessző jeleket (pl. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), a számok egységesen `TokenKind::Number` jelölést kapnak.

### Szótárcsomagok rétegzett felbontása és feature-kimarás

A modell súlyok a „nyelv × méret" szerint 6 null függésű `#![no_std]` adatkretbe vannak szétválaszthatva, a `dep:` szigorú kapuzással kérésre töltődnek be; későbbi algoritmus-kretfrissítésnél nincs szükség a szótáradatok újratöltésére. Ha ugyanahhoz a nyelvhöz tartozó nagy/kicsi feature egyszerre van bekapcsolva (pl. `--all-features` vagy több oldalsó függőség keverése), a nagy szótár additív prioritással kerül kiválasztásra, és a linkelő halott kód-eltávolítás a kis szótárat elhagyja:

| Feature / szótárcsomag | Szótár / slot méret | Eredeti méret | Tömörített letöltés (`gz`) | Megőrzött `word_F1` értékelés |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, alapértelmezett) | 158 000 szó / 328 032 slot | 4,15 MiB | 2,12 MiB | Egyszerűsített kínai `0,9804` (határ `0,9930`) · Hagyományos kínai `0,9591` |
| `mcut_ja` (`ja`, alapértelmezett) | 60 000 szó / 161 960 slot | 2,09 MiB | 1,03 MiB | Japán `0,9843` (határ `0,9943`) |
| `mcut_th` (`th`, alapértelmezett) | 35 000 szó / 158 360 slot | 1,99 MiB | 1,00 MiB | Thai `0,9214` (határ `0,9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48 000 szó / 101 360 slot | 1,35 MiB | 0,68 MiB | Egyszerűsített kínai `0,9162` (határ `0,9695`) · Hagyományos kínai `0,8863` |
| `mcut_ja_sm` (`ja-sm`) | 25 000 szó / 60 328 slot | 0,82 MiB | 0,39 MiB | Japán `0,9816` (határ `0,9933`) |
| `mcut_th_sm` (`th-sm`) | 24 000 szó / 108 576 slot | 1,37 MiB | 0,68 MiB | Thai `0,9015` (határ `0,9629`) |

- Alapértelmezett funkció: `default = ["global", "lg"]` (globális `MCUT` és `zh`/`ja`/`th` nagy szótárak engedélyezése, három nyelven összesen `8,23 MiB` nyers / `4,15 MiB` `gz` letöltés).
- Könnyű perifériás build: `default-features = false, features = ["global", "sm"]` (3 nyelv kis szótárak összesen: `3.54 MiB` eredeti / `1.76 MiB` `gz` letöltés).
- Nyelvenkénti csökkentés és keverés: egyedi `zh` bekapcsolás, vagy kevert konfiguráció, pl. `["global", "zh", "ja-sm"]`.
- Külső nulla-beágyazás: `default-features = false` esetén a modell és az `MCUT` teljesen nem van beágyazva; a `Model::from_slice` / `UserDict::from_slice` közvetlen nulla-másolású futásidőbeli `mmap` szelet-leképezéshez; a `Cutter::builder().with_model(model)` valamely nyelv felülbírálásakor a hozzá tartozó beépített `.rodata` oldal teljesen el van szegálva.

## Kínai nyelvi gyakori mondatok szóbontási eredménye

Az alábbiak a `mcut_bench -- --sample` alapján mért `MCUT` outputja gyakori kínai egyértelmű mondatok, hagyományos kínai mondatok és kevert többnyelvű mondatok esetén:

| Eredeti szöveg | Precise mód | Search mód |
|---|---|---|
| Nanjing város Jangce-hídja | Nanjing város / Jangce-híd | Nanjing / Nanjing város / Jangce / híd / Jangce-híd |
| A házas és a még nem házas | házas / a / és / még nem / házas / a | házas / a / és / még nem / házas / a |
| Az élet eredetének kutatása | kutatás / élet / az / eredet | kutatás / élet / az / eredet |
| A pingponglabdák elárverezve | pingponglabda / árverés / befejezve | pingpong / pingponglabda / árverés / befejezve |
| Esős napon vendégmarasztalás, ég marasztal, ember nem marasztal | esős nap / marasztal / vendég / ég / marasztal embert / nem marasztal | eső / esős nap / esős nap / marasztal / vendég / ég / marasztal embert / nem marasztal |
| A Ipari és Informatikai Minisztérium szűz női tisztviselője minden hónapban az alárendelt osztályokon áthaladva személyesen adja elő a 24 portos switch és más technikai eszközök telepítési munkáját | ipar / info / szűz / tisztviselő / minden hónap / áthalad / alárendelt / osztály / mind / kell / személyesen / előad / 24 / port / switch / stb. / technikai / eszköz / a / telepítés / munka | ipar / info / szűz / tisztviselő / minden hónap / áthalad / alárendelt / osztály / mind / kell / személyesen / előad / 24 / port / csere / switch / stb. / technika / technikai / eszköz / a / telepítés / munka |
| A Kínai Népi Bank bejelenti a tartalékráta csökkentését | Kínai Népi Bank / bejelent / csökkent / betét / tartalék / ráta | Kína / kínai ember / nép / bank / kínai / Kínai Népi Bank / bejelent / csökkent / betét / tartalék / ráta |
| Rust 1.85 támogatja az UTF-8-at, a GPT-4o-t és a v1.20.3 nagy teljesítményű teljes szövegű keresést | Rust / 1.85 / támogat / UTF-8 / GPT-4o / és / v1.20.3 / nagy teljesítményű / teljes szöveg / keresés | Rust / 1.85 / támogat / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / és / v1.20.3 / v1 / 20 / 3 / teljesítmény / nagy teljesítményű / teljes szöveg / keresés |
| C++ és Rust nyelvvel fejlesztek keresőmotort | én / használ / C / és / Rust / nyelv / fejleszt / keresőmotor | én / használ / C / és / Rust / nyelv / fejleszt / keresés / index / motor / keresőmotor |
| Ma Nanjing városának Jangce-hídjára megyek. Holnap Tokióban tesztelem. | ma / megyek / Nanjing városának / Jangce-híd / holnap / wa / Tokió / de / teszt / shi / masu | ma / megyek / Nanjing / Nanjing városának / Jangce / híd / Jangce-híd / holnap / wa / Tokió / de / tesz / to / teszt / shi / masu |
| Hagyományos kínai keresőmotor és mesterséges intelligencia adatbázis rendszer | hagyományos / kínai / keresés / motor / és / mesterséges intelligencia / adatbázis / rendszer | hagyományos / kínai / keresés / motor / és / mesterséges / intelligencia / mesterséges intelligencia / adat / adatbázis / rendszer |
| Taipei városi önkormányzat előmozdítja a nagysebességű vasutat és a természetes nyelvfeldolgozást | Taipei város / önkormányzat / előmozdít / nagysebességű vasút / és / természetes nyelv / feldolgozás / technológia | Taipei / Taipei város / önkormányzat / előmozdít / nagysebesség / vasút / nagysebességű vasút / és / természetes / nyelv / természetes nyelv / feldolgozás / technológia |
| Hagyományos kínai és japán nyelvű teszt, valamint Rust 1.85-ös kevert keresőmotor | hagyományos / kínai / és / japán / nyelvű / teszt / valamint / Rust / 1.85 / kevert / kereső / motor | hagyományos / kínai / és / japán / nyelvű / tesz / to / teszt / valamint / Rust / 1.85 / kevert / kereső / motor |

Az új szavak és a kortárs közösségi médiás sleng szavak szintén manuális szabályok nélkül, természetes szegmensekbe bonthatóak (pl. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). A szkriptet átnyúló szakkifejezések, mint `C++`, `Rust语言`, `GPT-4o模型` esetén az előre megépített `.mdict` felhasználói szótárral közvetlenül teljes szóként rögzíthetők (lásd a fenti szekció 4. lépését).

## Algoritmus és tervezés

- Blokkvektorizált szorzatos lineáris klaszterezés (PLC): A [Vaporetto](https://arxiv.org/abs/2406.17185) megközelítésére építve a tokenizálást minden karakterközti pozíció lineáris pontozásaként modellezi, teljes mértékben kiküszöbölve a Viterbi-rácsot és a heap-allokációs dinamikus tömböket. A szabványos útvonal rögzített 128 slotos folyamatos stack-buffert és [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` prefix-levágó batch határelemzést alkalmaz; a tiszt BMP kanji rövidmondatok továbbá a minimális stack gyorsútra kerülnek, ahol közvetlenül 3 bájtos léptekkel történik a dekódolás, előre összehajtott `HAN4` típus-eltozással, és a matematikailag bizonyítottan nem fellépő `i16`-árteljesedés esetén egyetlen utasítású `wrapping_add` halmozással, a plusz munkamemória konstans $O(1)$. A `Search` mód a pontozási fázisban `u64`/`u128` bitmaszkba rögzített 2/3 karakteres szótár-találatokat újrahasznosítja, elkerülve a hosszú szavak másodlagos szótárlekérdezését.
- 8 slotos SWAR SwissTable fúziós prefixfa (`FusedTrie`): a karakter súlyokat, a 2/3-gram súlyokat és a kétszintű szótár prefix-egyeztetését egyetlen statikus, nullamásolású struktúrába olvasztja, a betöltési fázisban rögzített slotcsoport-szeletek ellenőrzésével, elkerülve a forró útvonal szegmentációs és osztási overheadjét. A forró zóna BMP kanji karakterei közvetlen indexelésű tömbön keresztül egy lépésben 14 bites kompakt karakterazonosítóba leképeződnek; a 4 bájtos karakter-súlytábla az L1 cache-ben tartósan elhelyezkedik; a ≥ 2 mélységű átmeneti slotok csoportonként 8 elemű `u64` hordásmentes SWAR 7 bites címkével párhuzamos összehasonlítást alkalmaznak, ahol a lekeresések kb. 95% esetében már a karaktervezérlőbájt beolvasását követően lezárul a fő slottábla érintése nélkül; a belső csomópontok további 20 bites leszármazott Bloom-szűrőt és 2 bites szótár-erősségi szintbiteket tartalmaznak, 4 karakteres szoftveres prefetchtel a memóriahozzáférés késleltetésének leplezésére.
- SIMD mondat-határ-szkenelés és írásmódköti útválasztás: Kana-mentes dokumentumoknál a `fearless_simd` `u8x16` egész szegmensen belüli gyors eldöntés közvetlenül áthagyja a mondatonkénti felbontást, a CJK írásjelek és a full-width szimbólumok intervallum gyorsúton kerülik el a Unicode lassú táblázat-keresést; kana-val rendelkező dokumentumoknál a kana és 515, kínai–japán kölcsönös kizárású CJK-karakter (`O(1)` fordításidős `[u64; 328]` bitkép-táblázat) alapozza meg a kínai, japán vagy monaton belüli kevert szegmentációs útválasztás automatikus eldöntését.
- Egységes zero-cost trait absztrakció: A `Cut` egységesíti az `MCUT`, `Cutter`, `PlcSegmenter` belépési pontokat; a `LangCut` és `LangPack` fordításidős generikus lánc `LangChain<L, E>` (vagy slice/`Vec`) révén bővíthető új nyelvekkel, a zero-size `NoLang::IS_EMPTY` fordításidőben eliminálja a felesleges ágakat.
- `.mcut` és `.mdict` bináris formátumok: a `.mcut` (80 bájt fájlfej, amely 30 bájt kétszintű szótár-súlyt + típus-táblázatot + `FusedTrie`-t tartalmaz) és a `.mdict` (32 bájt fájlfej + kevert írásmód-jelölés + Daciuk minimális ciklus-mentes FST) mind magonúmeroszkódot, betöltési korlát-ellenőrzést és `ihash::hash32` ellenőrzőösszeget tartalmaznak; sikeres ellenőrzés után nulla-másolású referenciázás lehetséges.

## Offline tanítás és előre elkészített szótárak

Az előre megépített szótár folyamatosan iterálódik, a korpusz frissítése a hagyományos statikus szótáraknál gyorsabb: az `Ultra-FineWeb-zh`, a `FineWeb-2` és a Universal Dependencies alapkorpuszokon túl be van kötve a [Bluesky](https://bsky.network/) valós közösségi hálózatok valós idejű trendi szavai, így a `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` kortárs új szavak azonnal, kiállításkész állapotban pontosan szegmentálhatók.

A teljes korpusz, a crawler és a tanító eszközök külön [mcut_train](https://atomgit.com/i18n-site/mcut_train) repóban vannak:

- PageRank-alapú közösségi korpuszgyűjtés (`mcut_train crawl`): élő közvetítési streamek és témamagok kombinálásával többnyelvű követési hálózati grafot épít, témaérzékeny Personalized PageRank szűréssel választja ki az aktív fiókokat (alapértelmezett `min_follower = 10`, egyszerűsített és hagyományos kínai esetén nincs felső határ – amennyit lehet, azt legyűjti), az alacsony posztmennyiségű és follow-spam fiókok szűrése után `data/{zh,zh-TW,ja,th}` nyelvi alkönyvtárakba, felhasználónként egy [NestedText](https://nestedtext.org/) (`.nt`) fájlban tárolja; írás előtt automatikusan SimHash-alapú, egyedi szerzőn belüli eredeti poszt- és duplikátum-eltávolítást végez, és `last_rkey` alapján checkpoint-alapú inkrementális frissítést támogat.
- Semantikus hash-alapú duplikálás (`mcut_train dedup`): 64 bites Charikar SimHash és 5 szegmenses LSH (Hamming-távolság ≤ 4 esetén hasonló) alapján tartalékon belüli deduplikálás és külön mondat-szegmensekre szétbontás, szerzőazonosítóval ellátott korpusz-áramot kinyitva a szerzők közti eloszlás mérésére.
- Kétáramú, felügyeletlen új szavak felfedezése (`mcut_train mine`): Több shardos webkorpusz és közösségi multi-szerző korpusz-áram ötvözésével, Min-Split mutual information (PMI), bal-jobb ágak entropiája ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), szomszédos szavak változatossága ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) és C-value részszelekció-val korrigálva fedez fel új szavakat, majd `filter/*.txt` és emberi szótár-audit által szűri a töredékeket és a zajt.
- AutoPhrase POS-határ + szószintű MDL EM szelf-disztiláció (`mcut_train em-segment`): A [AutoPhrase](https://arxiv.org/abs/1702.04457) és Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)) mintájára kizárólag a POS-határ- és szószintű MDL tömörítési nyereség-tesztet áthaladó, magas koherenciájú új szavakat illeszt be a szótárba, 3 forduló EM Viterbi újraszegmensezést futtató és OpenCC (`s2twp`/`s2hk`) valamint valódi hagyományos kínai közösségi új szavak ötvözésével kétszintű mag/terjesztett szótárat generálva.
- L1-L2 lineáris SVM és hatáscsökkentés (`mcut_train train`): Koordinátacsökkentéssel oldja meg az L1 reguláris L2-loss lineáris SVM-et, frekvenciával súlyozott hatáscsökkenési $\sum |w| \cdot \sqrt{f}$ alapján szűri ki a magas hasznosságú n-gram-okat és kvantálva `.mcut` csomagba csomagolja.

Amikor a legfrissebb közösségi korpusz rendszeres letöltése és a szótár újatanítása szükséges, a következő lépéseket hajtsa végre:

```bash
# 1. A különálló korpusz és tanítási repó klonálása
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. PageRank-alapú inkrementális letöltés a legfrissebb Bluesky korpusz data/{zh,zh-TW,ja,th} könyvtárba
./script/crawl.sh

# 3. Semantikus hash-alapú duplikálás, kétáramú új szavak felfedezése, EM újraszegmensezés és 6 modell frissítése mcut_dict-be
./script/train_all.sh

# 4. Az új OOV szótár auditálása és régi/új modell szögénes összehasonlítása (a zaj-szavak filter/zh.txt-be szúrás után újrafuttatható)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. A szöveges szótár nulla-másolású .mdict bináris szótárra fordítása, vagy modell/szótár statisztika megtekintése
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Performanciam-bemérés részletei

${ ./bench/detail.md }
