# mcut

Brez kopiranja, nizka poraba pomnilnika, visoka pretočnost, podpira mešanico več jezikov (poenostavljena kitajščina, tradicionalna kitajščina, japonski, tajski ipd.) za razcep besed, namenjen iskanju po celotnem besedilu, poudarjanju položaja in scenarijem z omejenimi viri.

Nove besede in sodobni družbeni termini se naravno razcepijo brez ročnih pravil (npr. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Za medpisavne strokovne termine, kot so `C++`, `Rust语言`, `GPT-4o模型`, je mogoče s predzgrajenim uporabniškim slovarjem `.mdict` neposredno zakleniti celo besedo.

Izklopljena je samo enotna večjezična samodejna prepoznavna vmesnica: takoj uporabna globalna instanca `MCUT` in konfigurabilni `Cutter::builder()` sta implementirana z zero-cost statično razporejenim traitom `Cut`. Osnovni logični crate `mcut` je popolnoma ločen od pojezikovno razdeljenih izbirnih paketov modelov (privzeto vgrajen velik slovar, na voljo tudi majhen slovar ali popolna odstranitev z zunanjim priključkom); vsi modeli se prek samo-za-branje rezinov `&'static [u8]` preslikajo po potrebi s paged memory mapping, hladni zagon brez dodelitev na kopici, zaključevanje uporablja čisto steklovno hitro pot za CJK znake + vektorsko določanje mej s `fearless_simd`, stabilno stanje `cut_each` brez dodelitev na kopici, celotna knjižnica `#![forbid(unsafe_code)]`.

## Izvlog zmogljivosti

${ ./bench.md }

## Uporaba in načini razcepanja

Spodnji primer je logično skladno z [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Takoj uporabna globalna instanca MCUT demonstrira natančni, popoln in iskalni način
  let text = "Mestni most Nanjing čez Jangce";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Samodejno prepoznavanje mešanih jezikov, tradicionalne kitajščine in angloških/številčnih/različničnih identifikatorjev
  let mixed = "Enotni test s kodo Qdrant, Rust 1.85 podpira UTF-8 in GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Mešani iskalni motor za tradicionalno kitajščino, japonski in Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Tokovni izpis brez dodelitev na kopici, hkrati ohranjanje byte odmikov presledkov in ločkov
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Pozdravljeni, svet 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Predhodno ustvarjen .mdict uporabniški slovar z ničelnim kopiranjem (podpira posebne izraze med skripti, kot sta Rust in model GPT-4o)
  let owned = OwnedUserDict::from_word_li(["Rust语言", "GPT-4o模型"]).expect("veljaven uporabniški slovar");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Rad uporabljam Rust za klic modela GPT-4o", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Pripeljava novega jezika prek LangCut, ohranjanje vgrajenega večjezičnega mešanega usmerjanja
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Pozdravljeni ສະບາຍດີ Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Ogled statistike praznega modela brez kopiranja
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Načini razcepanja

- `CutMode::Precise`: Enopreletno optimalno razcepovanje po točkovnih mejnih ocenah, hkrati upošteva zaščito tajskega TCC slogovskih clusterjev in trde mej uporabniškega slovarja.
- `CutMode::Search`: Na podlagi natančnih besed doda za besede z dolžino večjo od 2 znakov slovarsko zadetke 2/3-znakovne podbesede; dolge izven-slovarje besede, ki nimajo slovarskih podbesed, se po negativnem pragu razcepijo na šibke meje in izpišejo originalno besedo, kar izboljša povratnost povratnega indeksa iskalnega okolja.
- `CutMode::Full`: Prešteje vse prefix ujemanja slovarja (vključno s medpisavnimi uporabniškimi slovarji), primerno za analizo slovarskih zadetkov; CJK znaki brez slovarskih zadetkov se razcepijo po posameznih znakih, japonski po finih pisavah, tajščina po TCC clusterjih.

Jeziki, ki ni loči s presledki (korejski, angleški, ruski, arabski, grški, hebrejski, devanagari ipd.), v natančnem in iskalnem načinu samodejno ohranijo črtice, veznice, podčrtanja in tisojnike/desetinske ločila znotraj besed (npr. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), številke pa se enotno označijo kot `TokenKind::Number`.

### Nadgradna razdelitev slovarjev po velikosti in pojasitev značilnosti

Modelne uteži so razdeljene po »jezik × velikost« v 6 crateov podatkov brez odvisnosti `#![no_std]`, s strogim `dep:` omejevanjem za vlečenje po potrebi; kasnejša samo nadgradnja algoritmičnega cratea ne zahteva ponovnega prenašanja slovarskih podatkov. Ko sta za isti jezik hkrati vklopljena velika/majhna značilnost (npr. `--all-features` ali mešani odvisnosti več strani), se aditivno prednostno izbere velik slovar in povezovalec z mrtvo kodo odstrani majhen slovar:

| Značilnost / paket slovarja | Velikost slovarja / slotov | Iščna velikost | Stiskani prenos (`gz`) | Ohranjena ocena `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, privzeto) | 158.000 besed / 328.032 celic | 4.15 MiB | 2.12 MiB | poenščinjeno `0.9804` (rob `0.9930`) · klasično `0.9591` |
| `mcut_ja` (`ja`, privzeto) | 60.000 besed / 161.960 celic | 2.09 MiB | 1.03 MiB | japonski `0.9843` (rob `0.9943`) |
| `mcut_th` (`th`, privzeto) | 35.000 besed / 158.360 celic | 1.99 MiB | 1.00 MiB | tajski `0.9214` (rob `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48.000 besed / 101.360 celic | 1.35 MiB | 0.68 MiB | poenščinjeno `0.9162` (rob `0.9695`) · klasično `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25.000 besed / 60.328 celic | 0.82 MiB | 0.39 MiB | japonski `0.9816` (rob `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24.000 besed / 108.576 celic | 1.37 MiB | 0.68 MiB | tajski `0.9015` (rob `0.9629`) |

- Privzete lastnosti: `default = ["global", "lg"]` (vklop globalnega `MCUT` in velikih slovarjev za `zh`/`ja`/`th`, skupno za tri jezike `8.23 MiB` izvirno / `4.15 MiB` `gz` prenos).
- Lahek robovi gradnja: `default-features = false, features = ["global", "sm"]` (majhni slovarji treh jezikov skupaj `3,54 MiB` išno / `1,76 MiB` `gz` prenos).
- Pojezikovno krčenje in mešanje: podpira izključno `zh` ali mešanico, npr. `["global", "zh", "ja-sm"]`.
- Zunanja nič-vgradnja: `default-features = false` popolnoma ne vgrajuje modela in `MCUT`, v kombinaciji s `Model::from_slice` / `UserDict::from_slice` neposredno preslika tekoči `mmap` rezini brez kopiranja; kadar se s `Cutter::builder().with_model(model)` prekrije določen jezik, ustreznice vgrajene `.rodata` strani se popolnoma ne obiščejo.

## Razcep pogostih kitajskih stavkov

Spodaj so dejanski izpisi `MCUT` s `mcut_bench -- --sample` na pogostih kitajskih dvoumnih stavkih, tradicionalnih stavkih in večjezičnih mešanih stavkih:

| Izvirnik | Način Precise | Način Search |
|---|---|---|
| Mestni most Nanjing čez Jangce | Mestni / most / Nanjing / čez / Jangce | Mestni / Nanjing / most / Nanjing / čez / Jangce / Mestni most / Nanjing čez Jangce |
| Poročeni in še neporočeni | Poročeni / in / še / neporočeni | Poročeni / in / še / neporočeni |
| Raziskovanje izvorov življenja | Raziskovanje / izvorov / življenja | Raziskovanje / izvorov / življenja |
| Tenisna krogla je prodana | Tenisna / krogla / prodana | Tenis / Tenisna / krogla / prodana |
| V deževnem dnevu gost ostane ali ne | V / deževnem / dnevu / gost / ostane / ali / ne | dež / deževnem / V / deževnem / dnevu / gost / ostane / ali / ne |
| Nezašvaljena uradnica ministrstva za industrijo in informacije mesečno v podrejenih oddelkih osebno pojasni namestitev 24 stikalo tehničnih komponent | Industrija / informacije / nezašvaljena / uradnica / mesečno / prehod / podrejenih / oddelkov / vse / mora / osebno / pojasniti / 24 / stikalo / in / drugih / tehničnih / komponent / namestitev / delo | Industrija / informacije / nezašvaljena / uradnica / mesečno / prehod / podrejenih / oddelkov / vse / mora / osebno / pojasniti / 24 / stikalo / stikalo / in / tehnika / tehničnih / komponent / namestitev / delo |
| Ljudska banka Kitajske napove znižanje depozitne rezerve | Ljudska / banka / Kitajske / napove / znižanje / depozitne / rezerve / stopnje | Kitajska / Kitajec / Ljudska / banka / Ljudska Kitajska / Ljudska banka Kitajske / napove / znižanje / depozitne / rezerve / rezerve / stopnje |
| Rust 1.85 podpira UTF-8, GPT-4o in v1.20.3 visokozmogljivo celotno-besedilno iskanje | Rust / 1.85 / podpira / UTF-8 / GPT-4o / in / v1.20.3 / visokozmogljivo / celotno / besedilno / iskanje | Rust / 1.85 / podpira / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / in / v1.20.3 / v1 / 20 / 3 / zmogljivost / visokozmogljivo / celotno / besedilno / iskanje |
| Jaz z C++ in Rust razvijam iskalni motor | Jaz / z / C / in / Rust / razvijam / iskalni / motor | Jaz / z / C / in / Rust / razvijam / iskanje / indeks / motor / iskalni / motor |
| Danes na mestni most Nanjing čez Jangce. Jutri v Tokiu testiramo. | Danes / na / mestni / most / Nanjing / čez / Jangce / jutri / v / Tokiu / testiramo | Danes / na / Nanjing / mestni / most / Nanjing / čez / Jangce / jutri / v / Tokiu / tes / to / test / ra / mo |
| Iskalni motor in sistem umetne inteligence za tradicionalno kitajščino | Tradicionalna / kitajščina / iskalni / motor / in / umetna / inteligenca / baza / podatkov / sistem | Tradicionalna / kitajščina / iskanje / motor / in / umetna / inteligenca / umetna / inteligenca / podatki / baza / podatkov / sistem |
| Mestna vlada Tajpeja spodbuja hitro železnico in tehnologijo obdelave naravnega jezika | Tajpej / vlada / spodbuja / hitra / železnica / in / naravni / jezik / obdelava / tehnologija | Tajpej / Mesto / Tajpej / vlada / spodbuja / hitra / železnica / hitra / železnica / in / naraven / jezik / naravni / jezik / obdelava / tehnologija |
| Tradicionalni kitajski in japonski test in Rust 1.85 hibridni iskalni pogon | Tradicionalni / kitajski / in / japonski / test / in / Rust / 1.85 / hibridni / iskalni / pogon | Tradicionalni / kitajski / in / japonski / te / st / test / in / Rust / 1.85 / hibridni / iskalni / pogon |

Nove besede in sodobni družbeni vrhunski izrazi se prav tako naravno razdelijo brez ročnih pravil (npr. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Za medpisavne strokovne izraze, kot so `C++`, `Rust jezik`, `GPT-4o model`, s predkonstruiranimi `.mdict` uporabniškimi slovarji neposredno določimo celotno besedo (glej 4. korak zgoraj).

## Algoritem in zasnova

- Blokno vektorsko točkovno linearno razvrščanje (PLC): navdihnjeno z [Vaporetto](https://arxiv.org/abs/2406.17185), ki modelira tokenizacijo kot linearno oceno na vsakem vrzelcu med znaki in popolnoma odpravi Viterbijevo mrežje ter dinamična polja na kopici. Običajna pot uporablja fiksni zvezni stopenjski odsež s 128 cevmi ter [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` za odrezanje predpon in sklopčno določanje mej; čisti krajši BMP znaki dodatno padejo v ultra-minimalno stopenjsko hitro pot z neposrednim dekodiranjem s korakom 3 bajta, predzloženim odmikom tipa `HAN4`, ter – pod matematično dokazano predpostavko odsotnosti preobsega `i16` – seštevanjem z enim samim ukazom `wrapping_add`, pri čemer je dodatni delovni pomnilnik konstanten $O(1)$. Način `Search` ponovno uporabi rezultate zadetkov 2/3-značnih leksikonskih vnosov, zapisanih v bitne maske `u64`/`u128` med ocensko fazo, s čimer odpravi ponovni poizkisk za dolge besede.
- 8-cevni SWAR SwissTable zlit predponni indeks (`FusedTrie`): uteži posameznih znakov, uteži 2/3-gramov in dvonivojsko leksikonsko ujemanje predpon so zliti v isto statično strukturo brez kopiranja; ob nalaganju se preverjajo po fiksni skupini cevi, kar prepreči segmentacijo in deljenje na vroči poti. BMP znaki vročega območja se z neposrednim poljem v enem koraku preslikajo v 14-bitni kompakten ID znaka; 4-bajtna tabela uteži posameznih znakov stalno prebiva v L1 predpomnilniku; prehodi z globino ≥ 2 uporabljajo 8-cevno skupinsko `u64` SWAR 7-bitno označevanje brez prenosa za sočasno primerjavo, približno 95 % neuspešnih povpraševanj se konča po nalaganju nadzornega bajta posameznega znaka, brez dotika glavne cevične tabele; notranji vozli nosijo dodatno 20-bitni Bloom-filter za podvozle in 2-bitno stopnjo moči leksikona, v kombinaciji s 4-bajtno programsko predizvedbo, ki zakrije latenco dostopa do pomnilnika.
- SIMD stavejno mejno iskanje in medpisavno usmerjanje: Dokumenti brez hiragane prek `fearless_simd` `u8x16` celotnega odseka hitro določijo in neposredno preskočijo stavejno razcepanje, CJK ločila in polni-znak simboli prek intervalne hitre poti obidejo Unicode počasne tabele; dokumenti s hiragano v kombinaciji s hiragano in 515 CJK/japonskimi medsebojno izključnimi znaki (`O(1)` prevozna `[u64; 328]` bitno tabelo) samodejno določijo kitajsko, japonsko ali stavejno mešano razcepanje usmerjanja.
- Enotna zero-cost trait abstrakcija: `Cut` poenoti vhode `MCUT`, `Cutter`, `PlcSegmenter`; `LangCut` in `LangPack` s prevoznim generaliziranim nizom `LangChain<L, E>` (ali rezini/`Vec`) širijo na nove jezike, nič-vzorčni placeholder `NoLang::IS_EMPTY` na prevoznem nivoju odprvi odvečne veji.
- `.mcut` in `.mdict` binarni formati: `.mcut` (80-bajtne glava datoteke z 30-bajtno dvojnivojsko slovarsko utežjo + tipovno tabelo + `FusedTrie`) in `.mdict` (32-bajtne glava datoteke + mešano-pisavna oznaka + Daciukova minimalna brezkrožja FST) imajo magic številke, preverjanje meje ob nalaganju in `ihash::hash32` kontrolno vsoto; po uspešni preverbi je možno neposredno brez-kopiranje referenca.

## Offline trening in predzgrajeni slovarji

Predkonstruirani slovarji se nenehno izpopolnjujejo, korpusi pa so hitreje posodobljeni kot pri tradicionalnih statičnih slovarjih: poleg osnovnih korpusov `Ultra-FineWeb-zh`, `FineWeb-2` in Universal Dependencies so povezani tudi z družbenim omrežjem [Bluesky](https://bsky.network/) za v realnem času aktualne izraze, kar omogoča natančno razdeljevanje sodobnih novih besed, kot so `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥`, takoj po namestitvi.

Kompletne kopracije, crawlerji in treniri so ločeno gostovani na [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Zbiranje družbenega korpusa na osnovi PageRank (`mcut_train crawl`): kombinacija livestreamov in tematskih semen za gradnjo večjezičnega grafa sledenj, izbiro aktivnih računov prek tematsko občutljivega Personalized PageRank (privzeto `min_follower = 10`, za poenščinjeno in klasično kitajščino brez zgornje meje – vse, kar je mogoče, se pobere), filtriranje računov z nizkim številom objav in nabiranjem sledilcev, shranjevanje po jezikovnih imenikih `data/{zh,zh-TW,ja,th}` ena [NestedText](https://nestedtext.org/) (`.nt`) datoteka na osebo; pred zapisom samodejno odstranjevanje podvojenih vsebin (izvirne objave in SimHash) znotraj enega avtorja ter podpora za inkrementalno posodobitev s prekinitveno točko `last_rkey`.
- Semantično hash de-duplikacija (`mcut_train dedup`): Uporablja 64-bitni Charikar SimHash in 5-segmentni LSH (Hammingova razdalja ne več kot 4 za ugotovitev podobnosti) za med-dob de-duplikacijo in ločevanje neodvisnih stavkov, hkrati izpisuje koprati tok z avtorsko oznako za merjenje med-avtorske porazdelitve.
- Dvostranski nenadzorovan rudarjenje novih besed (`mcut_train mine`): Združuje več-shard spletni koprati in socialni več-avtorski koprati tok, z Min-Split medsebojno informacijo (PMI), levo/desno entropijo veja ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), število sosednjih vrst ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) in C-vrednostno podnizkorno korekcijo odkrije nove besede, nato s `filter/*.txt` in ročnim slovarskim pregledom filtrira fragmente in šum.
- AutoPhrase slovnično meja + besedno MDL EM samoodvajanju (`mcut_train em-segment`): Vdhnjeno [AutoPhrase](https://arxiv.org/abs/1702.04457) in Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), vključi samo tiste nove besede z visoko kohezijo, ki uspešno preverijo slovnično mejo in besedno MDL stiskanje dobiček, izvedi 3 kroge EM Viterbijeva ponovnega razcepanja in prek OpenCC (`s2twp`/`s2hk`) z dejanskimi tradicionalno kitajskimi socialnimi novimi besedami združi v dvojnivojsko jedro/razširjen slovar.
- L1-L2 linearni SVM in vplivno rezanje (`mcut_train train`): Koordinski spust za reševanje L1 regulariziranega L2-gubico linearnega SVM, po frekvenčno uteženem vplivu $\sum |w| \cdot \sqrt{f}$ izbere visoke-dobičke n-gram in kvantno zloži v `.mcut`.

Kadar je treba redno pobrati najnovejše socialne koprati in ponovno trenirati posodobitev slovarja, izvedite spodnje korake:

```bash
# 1. Klonirajte ločeni koprati in treniri repo
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. S PageRank incrementno pobirajte najnovejše Bluesky koprati v data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semantično hash de-duplikacijo, dvostransko rudarjenje novih besed, EM ponovno razcepanje in ponovni trening 6 modelov v mcut_dict
./script/train_all.sh

# 4. Poglejte novo OOV slovar in primerjavo razcepanja starih/novih modelov (šumne besede dodajte v filter/zh.txt in ponovno zaženite)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Prevodite tekstualni slovar v brez-kopiranja .mdict binarni slovar ali ogledujte statistiko modela/slovarja
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Podroben pregled zmogljivosti

${ ./bench/detail.md }
