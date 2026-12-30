# mcut

Nulles kopēšanas, zema atmiņas lietošana, augsta caurlaide, atbalsta daudzvalodu sajauktu (vienkāršo ķīniešu, tradicionālo ķīniešu, japāņu, tailandu u.c.) vārdšķalšanas vārdnīcu, paredzētu pilnteksta meklēšanai, izcelšanas lokālizācijai un resursu ierobežotām videi.

Jauni vārdi un mūsdienīgie sociālo tīklu karos vārdi tiek dabiski nošķelti bez manuāliem noteikumiem (piem., `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Attiecībā uz `C++`, `Rust语言`, `GPT-4o模型` u.c. starpskriptu saimes vārdiem, tos var tieši fiksēt kā veselus vārdus, izmantojot iepriekš sagatavoto `.mdict` lietotāja vārdnīcu.

Tiek piedāvāts tikai vienots daudzvalodu automātās atpazīšanas interfeiss: gatavs lietošanai globālais instances `MCUT` un konfigurējams `Cutter::builder()` abi īsteno nulle izmaksu statisko sadalīšanas trait `Cut`. Pamatloģikas crate `mcut` un valodas atsevišķi dalītie opcionālie modeļu pakotnes ir pilnībā atdalīti (noklusēti iekļautas lielās vārdnīcas, pieejamas arī mazās vārdnīcas vai pilnīga izslēgšana ar ārēju pievienošanu); visi modeļi caur `&'static [u8]` tiklasām šķēlumi tiek pēc nepieciešamības lapu-kartēti, aukstā starta nulles kaudzes alokācijas, izmantāšanas laiks izmanto tīra kanzi kops ātro ceļu + `fearless_simd` vektorizētu robežu noteikšanu, stacionārā `cut_each` nulles kaudzes alokācijas, visa bibliotēka `#![forbid(unsafe_code)]`.

## Veiktspējas novērtējums

${ ./bench.md }

## Lietošana un vārdšķalšanas režīmi

Turpmākais piemērs atbilst [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs) loģikai:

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
  // 1. Gatavs lietošanai globālais instances MCUT demonstrē precīzo, pilno šķēlēšanu un meklēšanas režīmu
  let text = "Nankinas pilsētas Jandzes upes tilts";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Automātiski atpazīst sajauktas valodas, tradicionālo ķīniešu un angļu valodas/skaitļus/versijas identificētājus
  let mixed = "Vienību testi Qdrant kodā, Rust 1.85 atbalsta UTF-8 un GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Tradicionālās ķīniešu un japāņu valodas testi un Rust 1.85 hibrīdais meklēšanas dzinējs";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Nulles kaudzes alokācijas straumes izvade, vienlaikus saglabājot atstarpju un interpunkcijas bajtu nobīdes
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Sveiki, pasaule 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Iepriekš izveidota .mdict lietotāja vārdnīca ar null-copy pārrakstīšanu (atbalsta Rust valodu / GPT-4o modeli un citus skriptiem specifiskus terminus)
  let owned = OwnedUserDict::from_word_li(["Rust valoda", "GPT-4o modelis"]).expect("derīga lietotāja vārdnīca");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Man patīk izmantot Rust valodu, lai izsauktu GPT-4o modeli", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Izmantojot LangCut, pievieno jaunu valodu, vienlaikus saglabājot iebūvēto daudzvalodu sajaukto maršrutēšanu
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Sveiki, sveiki, Nankina!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Apskatīt nulles kopēšanas tukša modeļa statistiku
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Vārdšķalšanas režīmi

- `CutMode::Precise`: vienas pārlidošanas optimālā šķēlēšana, balstoties uz punktu robežu punktiem, vienlaikus ņemot vērā tailandu TCC zilā zīmolu aizsardzību un lietotāja vārdnīcas cietās robežas.
- `CutMode::Search`: precīzu vārdu pamatā vārdiem, kas garāki par 2 zīmēm, papildina vārdnīcas trāpītos 2/3 zīmju apakšvārdus; vārdnīcā netraipīti garie netraipīti vārdi tiek sadalīti ar negatīvu slieksni vājās robežās, pēc tam izvada sākotnējo vārd, uzlabojot meklēšanas dzinēja apgrieztās indeksa atpazīšanu.
- `CutMode::Full`: izskaita visas vārdnīcas priekšskaita sakritības (ieskaitot starpskriptu lietotāja vārdnīcas), piemērots vārdnīcas trāpījuma analīzei; vārdnīcā netraipīti kanzi tiek apstrādāti kā vienas zīmes, japāņu kā smalki skriptu segmenti, tailandu kā TCC zīmolu klasteri atpakaļejošā ceļā.

Ne telpu atdalītas valodu saimes (korešu, angļu, krievu, arābu, grieķu, hebrešu, devanagari u.c.) precīzajā un meklēšanas režīmā automātiski saglabā vārdā esošos apostrofus, defisus, pasvītrojumus un tūkstošu/decimāldalījuma punktu savienojumus (piem., `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), skaitļi tiek vienoti marķēti kā `TokenKind::Number`.

### Vārdnīcas slāņu sadalīšana pakotnēs un funkciju apgriešana

Modeļa svara koeficienti atbilstoši "valoda × mērogs" ir sadalīti 6 nulles atkarības `#![no_std]` datu crates, kas tiek stingri kontrolēti ar `dep:` un pieprasīti pēc nepieciešamības; nākotnē, pilnveidojot tikai algoritma crate, vārdnīcas dati netiks lejupielādēti vēlreiz. Ja tā pašas valodas lielo/mazo funkciju apzīmējumi ir vienlaikus ieslēgti (piem., `--all-features` vai daudzu atkarību sajaukta lietošana), aditīvi prioritāti saņem lielā vārdnīca, un saistītāja mirušās koda izslēgšana novērš mazās vārdnīcas:

| Funkcija / Vārdnīcas pakotne | Vārdnīca / slotu mērogs | Izvirks izmērs | Saspiedīta lejupielāde (`gz`) | Saglabāta novērtējuma `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, noklusija) | 158,000 vārdi / 328,032 sloti | 4.15 MiB | 2.12 MiB | vienkāršais `0.9804` (robeža `0.9930`) · tradicionālais `0.9591` |
| `mcut_ja` (`ja`, noklusija) | 60,000 vārdi / 161,960 sloti | 2.09 MiB | 1.03 MiB | japāņu `0.9843` (robeža `0.9943`) |
| `mcut_th` (`th`, noklusija) | 35,000 vārdi / 158,360 sloti | 1.99 MiB | 1.00 MiB | tiešu `0.9214` (robeža `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48,000 vārdi / 101,360 sloti | 1.35 MiB | 0.68 MiB | vienkāršais `0.9162` (robeža `0.9695`) · tradicionālais `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25,000 vārdi / 60,328 sloti | 0.82 MiB | 0.39 MiB | japāņu `0.9816` (robeža `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24,000 vārdi / 108,576 sloti | 1.37 MiB | 0.68 MiB | tiešu `0.9015` (robeža `0.9629`) |

- Noklusiestās īpašības: `default = ["global", "lg"]` (iekļauts globālais `MCUT` un `zh`/`ja`/`th` lielo vārdnīcu kopa; trīs valodas kopā `8.23 MiB` sākotnējais / `4.15 MiB` `gz` lejupielāde).
- Viegla malas apkope: `default-features = false, features = ["global", "sm"]` (trīs valodu mazās vārdnīcas kopā `3.54 MiB` izvirks / `1.76 MiB` `gz` lejupielāde).
- Sadalīšana pa valodu un sajaukšana: atbalsta vienas valodas `zh` ieslēgšanu vai sajaukšanu, piem., `["global", "zh", "ja-sm"]`.
- Ārēja nulles iekļaušana: `default-features = false` pilnībā neiekļauj modeļus un `MCUT`, kopā ar `Model::from_slice` / `UserDict::from_slice` tieši nulles kopēšanas mapēšanas darbības laikā `mmap` šķēlumi; izmantojot `Cutter::builder().with_model(model)` kādai valodai, attiecīgās iebūvētās `.rodata` lapas netiek piekļautas.

## Biežu ķīniešu teikumu vārdšķalšanas efekts

Zemāk ir `mcut_bench -- --sample` faktiskais `MCUT` izeja biežos ķīniešu divnozīmīgajos teikumos, tradicionālo ķīniešu teikumos un daudzvalodu sajauktajos teikumos:

| Sākums | Precīzā režīmā | Meklēšanas režīmā |
|---|---|---|
| Nankinas pilsētas Jandzes upes tilts | Nankinas pilsēta / Jandzes upes tilts | Nankina / Nankinas pilsēta / Jandze / lielais tilts / Jandzes upes tilts |
| Precējušies un vēl neprecējušies | precējušies / kas / un / vēl nav / precējušies / kas | precējušies / kas / un / vēl nav / precējušies / kas |
| Pētīt dzīvības izcelsmi | pētīt / dzīvības / kas / izcelsmi | pētīt / dzīvības / kas / izcelsmi |
| Galda tenisa izsole ir beigusies | galda teniss / izsole / pabeigta | galda / galda teniss / izsole / pabeigta |
| Lietainā dienā viesi tiek aicināti palikt; debesis paliek, cilvēks nepaliek | lietaina diena / palikt / viesis / debesis / aizturēt cilvēku / nepalikt | lietains / lietaina diena / lietaina diena / palikt / viesis / debesis / aizturēt cilvēku / nepalikt |
| Rūpniecības un informācijas tehnoloģiju nodaļas jaunā lietvede katru mēnesi, apmeklējot padotās nodaļas, personīgi izskaidro 24 komutatoru un citu tehnisko komponenšu uzstādīšanas darbus | rūpniecība / informācija / jaunava / lietvede / katru mēnesi / apmeklējot / padotās / nodaļas / visas / vajag / personīgi / izskaidrot / 24 / ports / komutators / utt. / tehnisks / komponente / kas / uzstādīšana / darbs | rūpniecība / informācija / jaunava / lietvede / katru mēnesi / apmeklējot / padotās / nodaļas / visas / vajag / personīgi / izskaidrot / 24 / ports / komutācija / komutators / utt. / tehnoloģija / tehnisks / komponente / kas / uzstādīšana / darbs |
| Ķīnas Tautas Banka paziņo par noguldījumu rezervju likmes samazināšanu | Ķīnas Tautas Banka / paziņo / samazina / noguldījumi / rezerves / likme | Ķīna / valsts iedzīvotāji / tauta / banka / ķīnietis / Ķīnas Tautas Banka / paziņo / samazina / noguldījumi / sagatavošana / rezerves / likme |
| Rust 1.85 atbalsta UTF-8, GPT-4o un v1.20.3 augstas veiktspējas pilnteksta meklēšanu | Rust / 1.85 / atbalsta / UTF-8 / GPT-4o / un / v1.20.3 / augstas veiktspējas / pilnteksts / meklēšana | Rust / 1.85 / atbalsta / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / un / v1.20.3 / v1 / 20 / 3 / veiktspēja / augstas veiktspējas / pilnteksts / meklēšana |
| Es izstrādāju meklēšanas dzinēju, izmantojot C++ un Rust valodu | es / izmantojot / C / un / Rust / valoda / izstrādāt / meklēšanas dzinējs | es / izmantojot / C / un / Rust / valoda / izstrādāt / meklēšana / indekss / dzinējs / meklēšanas dzinējs |
| Šodien dodos uz Nankinas pilsētas Jandzes upes tiltu. Rīt testēšu Tokijā. | šodien / doties / Nankinas pilsēta / Jandzes upes tilts / rīt / は / Tokija / で / tests / darīt / ます | šodien / doties / Nankina / Nankinas pilsēta / Jandze / lielais tilts / Jandzes upes tilts / rīt / は / Tokija / で / テス / スト / tests / darīt / ます |
| Tradicionālās ķīniešu valodas meklēšanas dzinējs un mākslīgā intelekta datubāzes sistēma | tradicionālā / ķīniešu valoda / meklēšana / dzinējs / un / mākslīgais intelekts / datubāze / sistēma | tradicionālā / ķīniešu valoda / meklēšana / dzinējs / un / mākslīgs / intelekts / mākslīgais intelekts / dati / datubāze / sistēma |
| Taipejas pilsētas valdība veicina ātrgaitas dzelzceļa un dabiskās valodas apstrādes tehnoloģiju | Taipejas pilsēta / valdība / veicināt / ātrgaitas dzelzceļš / un / dabiskā valoda / apstrāde / tehnoloģija | Taipei / Taipejas pilsēta / valdība / veicināt / ātrgaitas / dzelzceļš / ātrgaitas dzelzceļš / un / dabiska / valoda / dabiskā valoda / apstrāde / tehnoloģija |
| Tradicionālās ķīniešu valodas un japāņu valodas tests un Rust 1.85 jaukta meklēšanas programma | Tradicionālā / ķīniešu / un / japāņu / valoda / tests / un / Rust / 1.85 / jaukts / meklēšana / programma | Tradicionālā / ķīniešu / un / japāņu / valoda / tesu / suto / tests / un / Rust / 1.85 / jaukts / meklēšana / programma |

Jaunie vārdi un modernie sociālo tīklu termini arī bez rokām izstrādātajiem noteikumiem tiek dabiski sadalīti (piemēram, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Attiecībā uz starpkriptu nozares terminiem, piemēram, `C++`, `Rust语言`, `GPT-4o模型`, tos var tieši fiksēt kā veselus vārdus, izmantojot iepriekš izveidoto `.mdict` lietotāja vārdnīcu (skatīt iepriekšējā sadaļā, 4. solis).

## Algoritms un dizains

- Bloku vektorizēta punktu lineārā klasifikācija (PLC): balstoties uz [Vaporetto](https://arxiv.org/abs/2406.17185), vārdšķēlšana tiek modelēta kā lineāra punktu piešķiršana katrā simbolu robežā, pilnībā izslēdzot Viterbi režģi un krājuma dinamiskos masīvus. Parastais ceļš izmanto fiksētu 128 slotu nepārtrauktu steka buferi un [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` priekšnosaukuma apgriezto partijas robežu noteikšanu; tīri BMP kanbiešu simbolu īsie teikumi papildus nonāk minimālajā steka ārajā ceļā, tieši dekodējot ar 3 bajtu soli, priekšsalokot `HAN4` tipa nobīdi un, pie matemātiski pierādītas `i16` pārpildes neesamības, izmantojot vienas komandas `wrapping_add` kumulēšanu, ar papildu darba atmiņu kā konstanti $O(1)$. `Search` režīms atkārtoti izmanto punktu piešķiršanas fāzē `u64`/`u128` bitu maskās reģistrētos 2/3 burtu vārdnīcas trāpījumu rezultātus, novēršot ilgo vārdu sekundāro tabulas meklēšanu.
- 8 slotu SWAR SwissTable saplūdinātais prefiksa koks (`FusedTrie`): viensimbolu svaru, 2/3-gramu svaru un divlīmeņu vārdnīcas prefiksa saskaņošanas saplūdināšana vienā statiskā nulles kopijas struktūrā, validējot pēc fiksētu slotu grupu šķelieniem ielādes laikā, lai izvairītos no karā ceļa šķelšanas un dalīšanas izmaksām. Karās zonas BMP kanbiešu simbolu tiešā indeksojuma masīvs vienā solī attēlo uz 14 bitu kompaktu simbolu ID; 4 bajtu viensimbolu svara tabula pastāvīgi atrodas L1 kešatmiņā; pārejas sloti dziļumā ≥ 2 izmanto grupās pa 8 slotiem `u64` bez nesauna SWAR 7 bitu etiķešu konkurento salīdzināšanu, aptuveni 95 % neatbilstošo pieprasījumu beidzas pēc viensimbolu kontroles bajta ielādes, neaizskarot galveno slotu tabulu; iekšējie mezgli papildus nes 20 bitu bērnu Bloom filtru un 2 bitu vārdnīcas stipra/vāja līmeņa bitus, kombinācijā ar 4 simbolu attālumā veikto programmatisko iepriekšapgūšanu, kas maskē atmiņas piekļuves latenci.
- SIMD teikuma robežu skenēšana un starpskriptu maršrutēšana: dokumenti bez kana ar `fearless_simd` `u8x16` visu kopumu ātri noteidzen, tieši izlaižot teikuma šķēlēšanu, CJK interpunkcija un pilna leņķa simboli caur intervāla ātro ceļu izkļūst no Unicode lēnās tabulas meklēšanas; dokumenti ar kana kombinēti ar kana un 515 ķīniešu-japāņu savstarpēji izslēdzošām kanzi (`O(1)` kompilācijas perioda `[u64; 328]` bitu kartes meklēšana) automātiski noteidzen ķīniešu, japāņu vai teikuma iekšienē sajaukta šķēlēšanas maršrutēšanu.
- Viengodīgā nulles izmaksu trait abstrakcija: `Cut` apvieno `MCUT`, `Cutter`, `PlcSegmenter` ieejas punktus, `LangCut` un `LangPack` caur kompilācijas perioda ģenēriskās ķēdi `LangChain<L, E>` (vai šķēlumu/`Vec`) paplašina jaunas valodas, nulles izmēra `NoLang::IS_EMPTY` kompilācijas periodā novērš liekos zarus.
- `.mcut` un `.mdict` binārie formāti: `.mcut` (80 baišu faila galviņa, ieskaitot 30 baišu dubultlīmeņu vārdnīcas svara koeficientus + tipu tabulu + `FusedTrie`) un `.mdict` (32 baišu faila galviņa + sajaukta skriptu marķēji + Daciuk minimālais bezcikliem FST) abi ar maģiskajiem skaitļiem, ielādes perioda robežu pārbaudēm un `ihash::hash32` pārbaudes summu, pārbaudes izpildes gadījumā var tieši nulles kopēšanas atsauce.

## Nostalīga apmācība un iepriekš sagatavotās vārdnīcas

Iepriekš izveidotās vārdnīcas pastāvīgi tiek iterētas, un korpusi tiek atjaunināti savlaicīgāk nekā tradicionālās statiskās vārdnīcas: papildus pamatkorpusiem `Ultra-FineWeb-zh`, `FineWeb-2` un Universal Dependencies tiek pieslēgts arī [Bluesky](https://bsky.network/) – īsts sociālais tīkls ar reālā laika populāriem terminiem, lai `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` un citi modernie jaunie vārdi tiktu precīzi sadalīti tieši no kastes.

Pilns korpus, vilktājs un apmācības rīki ir atsevišķi mitināti [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Uz PageRank balstīta sociālo korpusu vākšana (`mcut_train crawl`): kombinējot tiešraides plūsmas ar tematu sēklām, tiek veidots daudzvalodīgs sekotāju attiecību grafs; ar tematu jutīgu Personalized PageRank tiek atlasīti aktīvie konti (noklusējuma `min_follower = 10`, vienkāršajai un tradicionālajai ķīniešu valodai robeža netiek noteikta – tiek savākts viss, ko var); pēc zemās aktivitātes un viltus sekotāju kontu filtrēšanas dati tiek glabāti valodas katalogos `data/{zh,zh-TW,ja,th}`, katrai personai atsevišķā [NestedText](https://nestedtext.org/) (`.nt`) failā; pirms rakstīšanas tiek automātiski veikta dublikātu noņemšana (oriģinālie ieraksti un SimHash) viena autora iekšienē, un ir pieejama inkrementāla atjaunināšana no pārtraukuma punkta pēc `last_rkey`.
- Semantiskās hēšs deduplikācija (`mcut_train dedup`): izmanto 64-bitu Charikar SimHash un 5 segmentu LSH (Haminga attālums ≤ 4 nosaka līdzību), starpprakšu deduplikācija un neatkarīgu teikumu sadalīšana, vienlaikus izvada autora identifikāciju esošu korpusa plūsmu, lai mērītu starpautoru sadalījumu.
- Divplūsmu bezuzзора jaunvārdu izrakšana (`mcut_train mine`): apvienojot multi-sharp tīmekļa korpusu un sociālo daudzu autoru korpusa plūsmu, kombinē Min-Split savstarpējo informāciju (PMI), kreiso/labo zaru entropiju ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), kaimiņu šķiru skaitu ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) un C-value apakšvārda absorbcijas korekciju, lai atklātu jaunvārdus, un pēc `filter/*.txt` un manuālas vārdnīcas audita filtrē fragmentus un troksni.
- AutoPhrase leksiskās robežas + vārdlīmeņa MDL EM pašaustināšana (`mcut_train em-segment`): iedvesmots no [AutoPhrase](https://arxiv.org/abs/1702.04457) un Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), tikai jaunos vārdus ar augstu kohēziju, kas iziet leksisko robežu un vārdlīmeņa MDL saspiešanas ieguvuma pārbaudi, iekļauj vārdnīcā, veic 3 EM Viterbi pārgrozīšanu un caur OpenCC (`s2twp`/`s2hk`) un reālo tradicionālo ķīniešu sociālo jaunvārdu integrāciju ģenerē dubultlīmeņu kodol/paplašinātās vārdnīcas.
- L1-L2 lineāra SVM un ietekmes apgriešana (`mcut_train train`): koordinātas krituma risinājums L1 regulāri L2 zudumu lineāram SVM, ar frekvences svara koeficientu ietekmes $\sum |w| \cdot \sqrt{f}$ izvēloties augta ieguvuma n-gram un kvantējot, iepakojot `.mcut`.

Ja ir nepieciešams regulāri savākt jaunāko sociālo korpusu un pārapmācīt, lai atjauninātu vārdnīcu, veiciet sekojošos soļus:

```bash
# 1. Klonēt atsevišķo korpusa un apmācības repo
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Balstoties uz PageRank, pakāpeniski savākt jaunāko Bluesky korpusu uz data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semantiskās hēšs deduplikācija, divplūsmu jaunvārdu izrakšana, EM pārgrozīšana un 6 līmeņu modeļu pārapmācīšana uz mcut_dict
./script/train_all.sh

# 4. Audita jaunie OOV vārdnīcas un veco/jauno modeļu vārdšķalšanas salīdzinājums (pievienojot troksnīgo vārdus filter/zh.txt, tad pārrisina)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Teksta vārdnīcu kompilēt nulles kopēšanas .mdict bināro vārdnīcu, vai apskatīt modeļu/vārdnīcu statistiku
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Veiktspējas novērtējuma detalizācija

${ ./bench/detail.md }
