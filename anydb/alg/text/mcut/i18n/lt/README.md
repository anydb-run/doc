# mcut

Nulio kopijavimo, mažos atminties poreikio, didelio pralaidumo žodžių skaidymo žodynas, palaikantis mišrias kalbas (paprasčiaji kinų, tradicinis kinų, japonų, tajų ir kt.), skirtas pilno teksto paieškai, paryškimo pozicionavimui ir ištekliams apribotoms aplinkoms.

Nauji žodžiai ir šiuolaikiniai socialinio tinklo populiarūs terminai gali būti natūraliai skaidomi be rankinių taisyklių (pvz., `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Kiekvienam `C++`, `Rust语言`, `GPT-4o模型` ir kitiems skirtingų raštų sistemų terminams galima naudoti iš anksto sukurtą `.mdict` vartotojo žodyną, kad tiesiogiai užfiksuotumėte visą žodį.

Atskleidžiamas tik vieningas daugiakalbis automatinio atpažinimo interfeisas: iškart pasirengusi globali instancija `MCUT` ir konfigūruojamas `Cutter::builder()` abu implementuoja nulinių kaštų statinio išsiuntimo trait `Cut`. Pagrindinė logikos crate `mcut` ir pagal kalbą padalinti pasirenkami modelių paketai visiškai atskirti (numatyta įterpta didelė žodynų lentelė, taip pat galima pasirinkti mažą žodyną arba visiškai pašalinti ir prijungti iš išorės); visi modeliai per `&'static [u8]` tik skaitymui sklendes per puslapio klaidą atkreipia pagal poreikį, šalto paleidimo nulinis kiaušinėlio priskyrimas, rezionavimas naudoja gryną kančių kalbos stoko greičio kelią + `fearless_simd` vektorizuotą sienų nustatymą, stabilaus `cut_each` nulinis kiaušinėlio priskyrimas, visa biblioteka `#![forbid(unsafe_code)]`.

## Vertinimo rezultatai

${ ./bench.md }

## Naudojimas ir skaidymo režimai

Žemiau pateiktas pavyzdys atitinka [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs) logiką:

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
  // 1. Iškart pasirengusi globali instancija MCUT demonstruoja tikslų, viso skaidymo ir paieškos režimus
  let text = "Nandžingo Čangdžiang tiltas";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Automatiškai atpažįsta mišrias kalbas, tradicinį kinų ir anglų/skaitmenų/versijos numerio identifikatorius
  let mixed = "Qdrant kodo vienetinis testas, Rust 1.85 palaiko UTF-8 ir GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Trudusioji kinų ir japonų kalbos testas bei Rust 1.85 mišrus paieškos variklis";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Nulinio kiaušinėlio priskyrimo srautinė išvestis, tuo pačiu išsaugo tarpų ir skyrybos ženklų baitų poslinkius
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, pasaulis 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Išankstinis .mdict nulio kopijavimo vartotojo žodyno perklojimas (palaiko Rust kalba / GPT-4o modelis ir kitus tarp rašmenų specialistiškus žodžius)
  let owned = OwnedUserDict::from_word_li(["Rust kalba", "GPT-4o modelis"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Man patinka naudoti Rust kalbą GPT-4o modeliui kviečiant", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Per LangCut prijungia naują kalbą, toliau išsaugo įterptą daugiakalbį mišrą maršrutavimą
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nandžino mieste!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Peržiūri nulio kopijavimo tuščio modelio statistinę informaciją
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Skaidymo režimai

- `CutMode::Precise`: vieno praėjimo optimalus skaidymas pagal taškinių sienų vertes, vienu metu saugo tailandų TCC silabinių grupių ir vartotojo žodyno kietas sienas.
- `CutMode::Search`: tikslų žodžių pagrindu, ilgesniems nei 2 raide žodžiams papildo žodyno sutapimų 2/3 raidžių požodžius; ilgi žodyno nepopuliari žodžiai, nesiutę žodyno požodžių, skaidomi pagal neigiamą slenkstinę vertę silpnomis sienom ir išvedami originalus žodis, gerina paieškos variklio atvirkštinio indekso pritraukimą.
- `CutMode::Full`: išvardija visus žodyno prefikso sutapimus (įskaitant tarp rašmenų vartotojo žodyną), tinka žodyno sutapimų analizei; kančių žodžiai be žodyno sutapimo skaidomi po vieną raide, japonų po smulkiais rašto segmentais, tailandų po TCC grupėmis.

Ne tarpais skiriamos kalbų šeimos (korų, angliškų, rusų, arabiškų, graikų, hebrajiškų, devanagari ir kt.) tikslaus ir paieškos režimuose automatiškai išsaugo žodžio viduje kabutelius, brūkšnius, pabraukinius ir tūkstančių/decimalinių taškų sujungimus (pvz. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), skaičiai vienodai žymimi kaip `TokenKind::Number`.

### Žodynų hierarchinis padalijimas ir savybių karpymas

Modelių svoriai pagal „kalba × dydis" padalinti į 6 nulinių priklausomybių `#![no_std]` duomenų crate, griežtai `dep:` vartomis pagal poreikį atkreipiamos; ateityje atnaujinus tik algoritmo crate nebūtina perkelti žodyno duomenis. Kai tos pačios kalbos didelio/mažo dydžio savybės įjungtos vienu metu (pvz. `--all-features` arba daugelio priklausomybių mišrus vartojimas), adityviai prioritetas didesnei žodynui ir ryšio programos negyvą kodą pašalinti mažesnę žodyną:

| Savybė / žodynų paketas | Žodynų / lizdų dydis | Pradinis dydis | Suspaustas atsisiuntimas (`gz`) | Išlaikytas vertinimas `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, numatyta) | 158,000 žodžių / 328,032 lizdai | 4.15 MiB | 2.12 MiB | Supaprastintasis `0.9804` (ribos `0.9930`) · Tradicinis `0.9591` |
| `mcut_ja` (`ja`, numatyta) | 60,000 žodžių / 161,960 lizdai | 2.09 MiB | 1.03 MiB | Japonų `0.9843` (ribos `0.9943`) |
| `mcut_th` (`th`, numatyta) | 35,000 žodžių / 158,360 lizdai | 1.99 MiB | 1.00 MiB | Tais `0.9214` (ribos `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48,000 žodžių / 101,360 lizdai | 1.35 MiB | 0.68 MiB | Supaprastintasis `0.9162` (ribos `0.9695`) · Tradicinis `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25,000 žodžių / 60,328 lizdai | 0.82 MiB | 0.39 MiB | Japonų `0.9816` (ribos `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24,000 žodžių / 108,576 lizdai | 1.37 MiB | 0.68 MiB | Tais `0.9015` (ribos `0.9629`) |

- Numatytosios savybės: `default = ["global", "lg"]` (įgalinta globali `MCUT` ir `zh`/`ja`/`th` didieji žodynai, bendras trijų kalbų dydis – `8.23 MiB` pradinis / `4.15 MiB` `gz` atsisiuntimas).
- Lengvas kraštinis surinkimas: `default-features = false, features = ["global", "sm"]` (trys kalbos mažieji žodynai iš viso `3.54 MiB` pirmtiniai / `1.76 MiB` `gz` atsisiuntimas).
- Pagal kalbą karpiama ir mišri: palaikomas tik `zh` atskirai, arba mišrus pvz. `["global", "zh", "ja-sm"]`.
- Išorinis nulio įterpimas: `default-features = false` visiškai neįterpia modelio ir `MCUT`, kartu su `Model::from_slice` / `UserDict::from_slice` tiesiog nulio kopijavimo žymuo veikimo `mmap` sklendes; per `Cutter::builder().with_model(model)` perrašius konkrečią kalbą, atitinkama įterpta `.rodata` puslapis visiškai nebus pasiekiamas.

## Dabartinio kinų kalbos dažnų sakinių skaidymo poveikis

Žemiau pateikta `mcut_bench -- --sample` tikrinama `MCUT` dažniausiuose kinų dviprasmiškumo sakiniuose, tradicinių sakiniuose ir daugiakalbiuose mišriuose sakiniuose išvestis:

| Originalas | Precise režimas | Search režimas |
|---|---|---|
| Nandžingo Čangdžiang tiltas | Nandžino miestas / Čangdžiang tiltas | Nandžin / Nandžino miestas / Čangdžiang / tiltas / Čangdžiang tiltas |
| Vedingieji ir dar neveidingieji | Vedingieji / ir / dar / neveidingieji | Vedingieji / ir / dar / neveidingieji |
| gyvybės kilmės tyrimas | tyrimas / gyvybė / -ės / kilmė | tyrimas / gyvybė / -ės / kilmė |
| ping pongo aukcionas baigtas | ping pongas / aukcionas / baigtas | ping / ping pongas / aukcionas / baigtas |
| lydžio dieną svečias lieka ar nelieka | lyja / lietaus oras / lyja dieną / lieka / svečias / oras / svečias lieka / nelieka | lyja / lietaus / lyja dieną / lieka / svečias / oras / svečias lieka / nelieka |
| Informacinės komunikacijos skyriaus vadovė kas mėnesį per pavaldinius skyrius visada turi asmeniškai nurodyti 24 komutatorių ir kitų techninių prietaisų montavimo darbus | darbas / informacija / mergaitė / vadovas / kas mėnesį / per / pavaldus / skyrius / visada / turi / asmeniškai / nurodyti / 24 / komutatoriai / ir / techniniai / prietaisai / -ų / montavimas / darbai | darbas / informacija / mergaitė / vadovas / kas mėnesį / per / pavaldus / skyrius / visada / turi / asmeniškai / nurodyti / 24 / komutavimas / komutatoriai / ir / technika / techniniai / prietaisai / -ų / montavimas / darbai |
| Centrinis Liaudies bankas paskelbė indėlių rezervų normos sumažinimą | Centrinis / Liaudies / bankas / paskelbė / mažina / indėlių / rezervų / normą | Kinija / Kinijos / Liaudies / bankas / Kinijos / Centrinis / Liaudies / bankas / paskelbė / mažina / indėlių / rezervas / rezervų / normą |
| Rust 1.85 palaiko UTF-8, GPT-4o ir v1.20.3 aukšto našumo visapusišką teksto paiešką | Rust / 1.85 / palaiko / UTF-8 / GPT-4o / ir / v1.20.3 / aukšto / našumo / visapusišką / teksto / paiešką | Rust / 1.85 / palaiko / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / ir / v1.20.3 / v1 / 20 / 3 / našumas / aukšto / našumo / visapusišką / teksto / paiešką |
| Aš naudoju C++ ir Rust kalbą, kad sukurtumei paieškos variklį | aš / naudoti / C++ / ir / Rust / kalba / kurti / paieškos variklis | aš / naudoti / C++ / ir / Rust / kalba / kurti / paieška / indeksas / variklis / paieškos variklis |
| Šiandien einu į Nandžingo Čangdžiang tiltą. Rytoj Tokijuje atliksiu testą. | šiandien / eiti / Nandžino miestas / Čangdžiang tiltas / rytoj / Tokijas / testas / atlikti | šiandien / eiti / Nandžin / Nandžino miestas / Čangdžiang / tiltas / Čangdžiang tiltas / rytoj / Tokijas / tes / to / testas / atlikti / atliktas |
| Trudusioji kinų kalbos paieškos variklis ir dirbtinio intelekto duomenų bazės sistema | trudusioji / kinų / paieška / variklis / ir / dirbtinis intelektas / duomenų bazė / sistema | trudusioji / kinų / paieška / variklis / ir / dirbtinis / intelektas / dirbtinis intelektas / duomenys / duomenų bazė / sistema |
| Taibeio miesto valdžia skatina greitojo geležinkelio ir natūralios kalbos apdorojimo technologijas | Taibeio miestas / valdžia / skatinti / greitasis geležinkelias / ir / natūrali kalba / apdorojimas / technologija | Taibei / Taibeio miestas / valdžia / skatinti / greitas / geležinkelias / greitasis geležinkelias / ir / natūrali / kalba / natūrali kalba / apdorojimas / technologija |
| Tradicinės kinų kalbos ir japonų kalbos testas bei Rust 1.85 hibridinė paieškos sistema | tradicinė / kinų kalba / ir / japonų / kalba / testas / bei / Rust / 1.85 / hibridinė / paieškos / sistema | tradicinė / kinų kalba / ir / japonų / kalba / tes / tas / testas / bei / Rust / 1.85 / hibridinė / paieškos / sistema |

Nauji žodžiai ir šiuolaikiniai socialiniai populiariai terminai taip pat natūraliai skaidomi be rankinių taisyklių (pvz., `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Tarp kalbų rašybos terminologiniams žodžiams, pvz., `C++`, `Rust语言`, `GPT-4o模型`, galima tiesiogiai fiksuoti visą žodį naudojant iš anksto paruoštą `.mdict` vartotojo žodyną (žr. ankstesnės skilties 4 žingsnį).

## Algoritmas ir dizainas

- Blokų vektorizuota taškinė linijinė klasifikacija (PLC): pasisemant iš [Vaporetto](https://arxiv.org/abs/2406.17185), žodžių skaidymą modeliuojant kaip linearų vertinimą kiekviename simbolių tarpe, visiškai panaikinant Viterbi tinklelį ir dinamines eilutės masyvus. Standartinis kelias naudoja fiksuotą 128 langų nuoseklią eilutės buferį ir [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` prefikso kirpimą paketais ribų nustatymui; gryni BMP kančių trumpi sakiniai toliau pereina į minimaliai paprastą eilutės greitąjį kelią, tiesiogiai dekoduojant 3 baitų žingsniu, iš anksto sulenkant `HAN4` tipo poslinkį ir, esant matematiškai įrodytam `i16` perpildymo nebuvimui, kaupiant vienkomande `wrapping_add`, papildoma veikimo atmintis konstanti $O(1)$. `Search` režimas pakartotinai naudoja vertinimo etape į `u64`/`u128` bitų kaukes įrašytus 2/3 raidžių žodyno sutapimų rezultatus, atleidžiant ilgų žodžių antrą kartą žodyno paiešką.
- 8 langų SWAR SwissTable sujungta prefiksų medis (`FusedTrie`): vienetinių žodžių svoriai, 2/3-gramų svoriai ir dviejų lygmenų žodyno prefiksų atitikimas sujung
- SIMD sakinio sienų skenavimas ir tarp rašmenų maršrutavimas: dokumentai be kana per `fearless_simd` `u8x16` visos srities greitą nustatymą tiesiogiai praleidžia sakiniais skaidymą, CJK skyrybos ir pilno platio simboliai per intervalų greičio kelią apeina lėtą Unicode lentelės paiešką; dokumentai su kana, naudojant kana ir 515 Kinijos-Japonijos viena kitą išskiriančius kančių raides (`O(1)` kompiliavimo metu `[u64; 328]` bitų matricos lentelė), automatiškai nustato kinų, japonų arba sakinio viduje mišrą skaidymo maršrutą.
- Vieningas nulinių kaštų trait abstrakcija: `Cut` vieno `MCUT`, `Cutter`, `PlcSegmenter` įėjimai, `LangCut` ir `LangPack` per kompiliavimo metu bendrinimo grandinę `LangChain<L, E>` (arba sklendę/`Vec`) praplečia naujas kalbas, nulinio dydžio užimtasis `NoLang::IS_EMPTY` kompiliavimo metu pašalina perteklius šakas.
- `.mcut` ir `.mdict` dvejetainiai formatai: `.mcut` (80 baitų failo antraštė su 30 baitų dviejų lygmenų žodyno svoriais + tipų lentelė + `FusedTrie`) ir `.mdict` (32 baitų failo antraštė + mišrų rašto žyma + Daciuk minimali be ciklų FST) abu turi magiją, įkėlimo metu ribų viršijimo patikra ir `ihash::hash32` kontrolės sumą, patikra praėjus galima nulio kopijavimo nuoroda.

## Neprisijungto mokymo ir išankstiniai žodynai

Iš anksto paruoštas žodynas nuolat tobulinamas, korpusas atnaujinamas greičiau nei tradiciniai statiniai žodynai: be `Ultra-FineWeb-zh`, `FineWeb-2` ir Universal Dependencies bazinio korpuso, taip pat integruojami [Bluesky](https://bsky.network/) realaus laiko socialiniai populiariai terminai, kad `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` ir kiti šiuolaikiniai žodžiai būtų tiksliai skaidomi iškart po įdiegimo.

Pilni korpusai, skiaukai ir mokymo įrankiai atskirai hostinti [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Pagal PageRank pagrįstas socialinio korpuso rinkimas (`mcut_train crawl`): derinant tiesioginio srauto transliacijas ir temines sėklas, sukuriamas daugiakalbė sekančiųjų ryšių grafikas; per teminį jautrumą turintį Personalized PageRank atrenbamos aktyvios paskyros (numatyta `min_follower = 10`, supaprastintai ir tradiciniam kinų kalbai viršutinės ribos nėra – kuo daugiau, tuo geriau), pašalinus žemo skelbimų kiekio ir sekėjų pučymo paskyras, duomenys pagal `data/{zh,zh-TW,ja,th}` kalbos katalogus saugomi po vieną [NestedText](https://nestedtext.org/) (`.nt`) failą kiekvienam autoriui; prieš rašant automatiškai atliekamas vieno autoriaus originalių įrašų ir SimHash deduplikavimas, taip pat palaikomas `last_rkey` perkrovimo taško prastovinis atnaujinimas.
- Semantinis hešavimo de-duplikavimas (`mcut_train dedup`): naudojamas 64 bitų Charikar SimHash ir 5 segmentų LSH (Hamingo atstumas ne didesnis nei 4 – panašumo kriterijus) atliekamas tarpinių įrašų de-duplikavimas ir nepriklausmų sakinio fragmentų skaidymas, vienu metu generuojamas autorius pažymėtas korpusų srautas, kad būtų matuojamas tarp autorių pasiskirstymas.
- Dviejų srautų negyvūninė naujų žodžių paieška (`mcut_train mine`): sujungiant daugybinių shard web korpusą ir socialinį daugelio autorių korpusų srautą, naudojant Min-Split tarpinę informaciją (PMI), kairės/dešinės šakų entropiją ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), gretimų rūšių skaičių ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) ir C-value podrašų absorbcijos korekciją – atrandami nauji žodžiai, po to per `filter/*.txt` ir rankinį žodyno auditą filtruojami fragmentai ir triukšmas.
- AutoPhrase žodžio klasės ribos + žodžio lygio MDL EM savaimiškas destiliavimas (`mcut_train em-segment`): remiantis [AutoPhrase](https://arxiv.org/abs/1702.04457) ir Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), tik tie nauji žodžiai, kurie praeina per žodžio klasės ribų ir žodžio lygio MDL kompresijos pelno patikrą, įtraukiami į žodyną – didelio kohesingumo žodžiams atliekamas 3 ratų EM Viterbi perkaitas ir per OpenCC (`s2twp`/`s2hk`) su tikrų tradicinio kinų socialinių naujų žodžių integracija generuojamas dviejų lygių branduolio/pratęstas žodynas.
- L1-L2 tiesinė SVM ir įtakos kirtimas (`mcut_train train`): koordinačių kritimas sprendžia L1 reguliarizuotą L2 praradimo tiesinę SVM, pagal dažnumu svertą įtakos laipsnį $\sum |w| \cdot \sqrt{f}$ atrinkiami didelio pelso n-gram ir kvantizuojami pakavimo į `.mcut`.

Kai reikia periodiškai susiekti naujausią socialinį turinį ir permokyti atnaujintą žodyną, vykdykite šiuos žingsnius:

```bash
# 1. Klonuoti atskirą korpuso ir mokymo repositvarą
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Pagrindus PageRank kaupiamai susiekti naujausią Bluesky turinį į data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semantinis hešavimo de-duplikavimas, dviejų srautų naujų žodžių paieška, EM perkaitas ir 6 modelių pakopų permokymas į mcut_dict
./script/train_all.sh

# 4. Naujų OOV žodžių sąrašo ir senų/naujų modelių skaidymo palyginimo auditas (priedus triukšmo žodžius į filter/zh.txt ir paleisti iš naujo)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Kompiliuoti tekstinį žodyną į nulio kopijavimo .mdict binarinį žodyną arba peržiūrėti modelio/žodyno statistinę informaciją
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Vertinimo rezultatų detalės

${ ./bench/detail.md }
