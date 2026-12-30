# mcut

Llyfrgell segmentu geiriau heb gopïo, â chof isel, trwybwn uchel, ac yn cefnogi cymysgedd amlieithog (Tsieinëeg Syml, Tsieinëeg Traddodiadol, Japaneg, Thai, ac ati), wedi'i hanelu at chwilio testun llawn, lleoli amlygiadau a senarios â hadnoddau cyfyngedig.

Mae geiriau newydd a thermau cymdeithasol poblogaidd cyfoes yn cael eu segmentu'n naturiol heb reolau â llaw (e.e. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Ar gyfer termau traws-sgript penodol i'r maes fel `C++`, `Rust语言`, `GPT-4o模型`, gellir cloi'r gair cyfan yn syth trwy eiriadur defnyddiwr `.mdict` a adeiladwyd ymlaen llaw.

Dim ond un rhyngwyneb unedig ar gyfer adnabod ieithoedd yn awtomatig a ddangosir: mae'r enghraifft fyd-eang barod i'w defnyddio `MCUT` a'r `Cutter::builder()` cyfluniadwy ill dau yn gweithredu nodwedd `Cut` o ddosbarthu statig heb gost. Mae'r crate rhesymeg graidd `mcut` wedi'i ddatgysylltu'n llwyr oddi wrth y pecynnau model dewisol a rannwyd fesul iaith (yn ymgorffori geirfa fawr yn rhagosodedig, neu'n dewis geirfa fach neu'n tynnu popeth allan i'w osod yn allanol); mae pob model yn cael eu mapio ar goll ar alw trwy dafelli darllen-yn-unig `&'static [u8]`, dim dyrannu ar y pentwr ar gychwyn oer, mae casglu'n defnyddio llwybr cyflym ar y stac ar gyfer cymeriadau Han pur + penderfynu ffiniau fectoraidd `fearless_simd`, mae `cut_each` yn y cyflwr sefydlog yn dyrannu dim ar y pentwr, a'r llyfrgell gyfan `#![forbid(unsafe_code)]`.

## Gwerthuso perfformiad

${ ./bench.md }

## Defnydd a dulliau segmentu

Yr enghraifft isod sy'n gyson â logeg [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Enghraifft fyd-eang MCUT sy'n barod i'w defnyddio yn dangos y moddau manwl, segmentu llawn a chwilio
  let text = "Pont Afon Yangtze Nanjing";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Adnabod yn awtomatig ieithoedd cymysg, Tsieinëeg Draddodiadol a dynodwyr Saesneg/rhifau/rhifau fersiwn
  let mixed = "Prawf uned yng nghod Qdrant, Rust 1.85 yn cefnogi UTF-8 a GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Tsieinëeg Traddodiadol a phrawf Japaneg a pheiriant chwilio cymysg Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Allbwn ffrydiol heb ddyrannu ar y pentwr, gan gadw'r bylchau a'r dadleoliadau beit atalnodi
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, Byd 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Gwledur geiriadur defnyddiwr .mdict par-adlewyrched heb gopïo (yn cefnogi geiriau arbenigol traws-sgript fel iaith Rust / model GPT-4o)
  let owned = OwnedUserDict::from_word_li(["iaith Rust", "model GPT-4o"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Rwy'n hoffi defnyddio iaith Rust i alw model GPT-4o", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Defnyddio LangCut i integreiddio iaith newydd, gan gadw'r llwybro cymysg amlieithog mewnol
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Gweld ystadegau model gwag heb gopïo
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Moddau segmentu

- `CutMode::Precise`: gwneud segmentu gorau un-pas yn seiliedig ar sgôr ffin bwyntiol, gan gydbwyso amddiffyn clwstwr sillaf TCC Thai a ffiniau caled geiriadur defnyddiwr.
- `CutMode::Search`: ar sail geiriau manwl, ar gyfer geiriau sy'n hwy na 2 gymeriad, ychwanegir is-eiriau 2/3 cymeriad sy'n taro'r geiriadur; mae geiriau hir heb eu cofrestru nad ydynt yn taro is-eiriau geiriadur yn cael eu rhannu yn ôl trothwy negyddol ar ffiniau gwan ac yna'n allbynnu'r gair gwreiddiol, gan wella adalw mynegai gwrthdro.
- `CutMode::Full`: rhifo holl gyfatebiadau rhagddodiad geiriadur (gan gynnwys geiriaduron defnyddiwr traws-sgript), addas ar gyfer dadansoddi taro geiriadur; mae cymeriadau Han heb daro geiriadur yn cwympo'n ôl i un cymeriad, Japaneg i segmentau sgript mân, a Thai i glwstwr TCC.

Mae ieithoedd heb wahaniad â gofod (Coreeg, Saesneg, Rwseg, Arabeg, Groeg, Hebraeg, Devanagari, ac ati) yn y moddau manwl a chwilio yn cadw'n awtomatig apostroffau, cysylltnodau, tanlinellau a chysylltiadau miloedd/bwynt degol o fewn geiriau (fel `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), ac mae rhifau'n cael eu marcio'n unffurf fel `TokenKind::Number`.

### Rhannu geirfa'n haenau a thocio nodweddion

Mae pwysau modelau wedi'u rhannu yn ôl “iaith × maint” yn 6 crate data `#![no_std]` heb ddibyniaethau, yn cael eu tynnu ar alw trwy gating llym `dep:`; yn y dyfodol, wrth uwchraddio crate algorithm yn unig, nid oes angen ail-lawrlwytho data geiriadur. Pan fydd nodweddion mawr/bach yr un iaith wedi'u galluogi ar yr un pryd (fel `--all-features` neu gymysgedd o ddibyniaethau lluosog), rhoddir blaenoriaeth i'r geirfa fawr yn ôl addadwyedd ac mae'r linker yn dileu'r geirfa fach fel cod marw:

| Nodwedd / Pecyn geirfa | Maint geirfa / slot | Maint crai | Lawrlwytho cywasgedig (`gz`) | `word_F1` gwerthuso a gadwyd |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, rhagosodedig） | 158,000 geir / 328,032 slot | 4.15 MiB | 2.12 MiB | Symplifedig `0.9804`（fffin `0.9930`）· Traddodiadol `0.9591` |
| `mcut_ja`（`ja`, rhagosodedig） | 60,000 geir / 161,960 slot | 2.09 MiB | 1.03 MiB | Japaneg `0.9843`（fffin `0.9943`） |
| `mcut_th`（`th`, rhagosodedig） | 35,000 geir / 158,360 slot | 1.99 MiB | 1.00 MiB | Thai `0.9214`（fffin `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48,000 geir / 101,360 slot | 1.35 MiB | 0.68 MiB | Symplifedig `0.9162`（fffin `0.9695`）· Traddodiadol `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25,000 geir / 60,328 slot | 0.82 MiB | 0.39 MiB | Japaneg `0.9816`（fffin `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24,000 geir / 108,576 slot | 1.37 MiB | 0.68 MiB | Thai `0.9015`（fffin `0.9629`） |

- Nodweddion rhagosodedig: `default = ["global", "lg"]`（galluogir `MCUT` cyffredinol a rhestrau geiriau mawr `zh`/`ja`/`th`, cyfanswm tair iaith `8.23 MiB` gwreiddiol / `4.15 MiB` lawrlwythiad `gz`).
- Adeilad ymyl ysgafn: `default-features = false, features = ["global", "sm"]` (cyfanswm geirfaoedd bach y tair iaith `3.54 MiB` crai / `1.76 MiB` lawrlwytho `gz`).
- Torri i lawr a chymysgu yn ôl iaith: cefnogi `zh` ar ei ben ei hun, neu gymysgedd fel `["global", "zh", "ja-sm"]`.
- Dim ymgorffori allanol: `default-features = false` heb ymgorffori model na `MCUT` o gwbl, gyda `Model::from_slice` / `UserDict::from_slice` i fapio'n uniongyrchol darniadau `mmap` amser rhedeg heb gopïo; wrth ddefnyddio `Cutter::builder().with_model(model)` i ddiystyru iaith benodol, nid yw'r dudalen `.rodata` fewnol gyfatebol yn cael ei chyrchu o gwbl.

## Effaith segmentu ar frawddegau Tsieineeg cyffredin

Dyma'r allbwn mesuredig o `mcut_bench -- --sample` ar gyfer `MCUT` ar frawddegau Tsieineeg amwys cyffredin, brawddegau Tsieineeg Traddodiadol a brawddegau cymysg amlieithog:

| Testun gwreiddiol | Modd Precise | Modd Search |
|---|---|---|
| Pont Afon Yangtze Nanjing | Nanjing / Pont Afon Yangtze | Nanjing / Nanjing / Afon Yangtze / Pont / Pont Afon Yangtze |
| y rhai sy'n briod a'r rhai heb briodi eto | priodi / y / a / heb eto / priodi / y | priodi / y / a / heb eto / priodi / y |
| astudio tarddiad bywyd | astudio / bywyd / y / tarddiad | astudio / bywyd / y / tarddiad |
| tenis bwrdd arwerthu wedi gorffen | tenis bwrdd / arwerthu / wedi gorffen | tenis / tenis bwrdd / arwerthu / wedi gorffen |
| diwrnod glawog yn cadw gwestai, y nef yn cadw pobl, heb gadw | diwrnod glawog / cadw / gwestai / diwrnod / cadw pobl / heb gadw | glaw / diwrnod glawog / diwrnod glawog / cadw / gwestai / diwrnod / cadw pobl / heb gadw |
| Mae'r clerc benywaidd yn adran Diwydiant a Thechnoleg Gwybodaeth yn mynd trwy'r adrannau is bob mis ac yn rhoi cyfarwyddyd wyneb yn wyneb ar gyfer gosod 24 o gyfnewidwyr a chydrannau technegol eraill | diwydiant / gwybodaeth / gwyryf / clerc / bob mis / mynd trwy / is / adrannau / i gyd / angen / wyneb yn wyneb / cyfarwyddo / 24 / ceg / cyfnewidwyr / ac ati / technegol / cydrannau / y / gosod / gwaith | diwydiant / gwybodaeth / gwyryf / clerc / bob mis / mynd trwy / is / adrannau / i gyd / angen / wyneb yn wyneb / cyfarwyddo / 24 / ceg / cyfnewid / cyfnewidwyr / ac ati / technoleg / technegol / cydrannau / y / gosod / gwaith |
| Banc Pobl Tsieina yn cyhoeddi gostyngiad yn y gymhareb cronfa wrth gefn | Banc Pobl Tsieina / cyhoeddi / gostwng / cronfa / wrth gefn / cyfradd | Tsieina / pobl Tsieina / pobl / banc / Tsieineaidd / Banc Pobl Tsieina / cyhoeddi / gostwng / cronfa / paratoi / cronfa wrth gefn / cyfradd |
| Rust 1.85 yn cefnogi UTF-8, GPT-4o a v1.20.3 chwilio testun llawn perfformiad uchel | Rust / 1.85 / cefnogi / UTF-8 / GPT-4o / a / v1.20.3 / perfformiad uchel / testun llawn / chwilio | Rust / 1.85 / cefnogi / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / a / v1.20.3 / v1 / 20 / 3 / perfformiad / perfformiad uchel / testun llawn / chwilio |
| Rwy'n defnyddio C++ ac iaith Rust i ddatblygu peiriant chwilio | Rwy'n / defnyddio / C / a / Rust / iaith / datblygu / peiriant chwilio | Rwy'n / defnyddio / C / a / Rust / iaith / datblygu / chwilio / mynegai / peiriant / peiriant chwilio |
| Heddiw yn mynd i Bont Afon Yangtze Nanjing. Yfory yn profi yn Tokyo. | Heddiw / mynd / Nanjing / Pont Afon Yangtze / Yfory / yn / Tokyo / yn / profi / yn | Heddiw / mynd / Nanjing / Nanjing / Afon Yangtze / Pont / Pont Afon Yangtze / Yfory / yn / Tokyo / yn / profi / ymlaen / profi / yn |
| System cronfa ddata peiriant chwilio Tsieinëeg Traddodiadol a deallusrwydd artiffisial | Tsieinëeg Traddodiadol / Tsieinëeg / chwilio / peiriant / a / deallusrwydd artiffisial / cronfa ddata / system | Tsieinëeg Traddodiadol / Tsieinëeg / chwilio / peiriant / a / artiffisial / deallusrwydd / deallusrwydd artiffisial / data / cronfa ddata / system |
| Llywodraeth Dinas Taipei yn hyrwyddo rheilffordd gyflym a thechnoleg prosesu iaith naturiol | Taipei / llywodraeth / hyrwyddo / rheilffordd gyflym / a / iaith naturiol / prosesu / technoleg | Taipei / Dinas Taipei / llywodraeth / hyrwyddo / cyflym / rheilffordd / rheilffordd gyflym / a / naturiol / iaith / iaith naturiol / prosesu / technoleg |
| Testiau Tsieinëeg Traddodiadol a Japaneg a pheiriant chwilio cymysg Rust 1.85 | Tsieinëeg Traddodiadol / Tsieinëeg / a / Japan / iaith / Test / a / Rust / 1.85 / Cymysg / Chwilio / Peiriant | Tsieinëeg Traddodiadol / Tsieinëeg / a / Japan / iaith / Tes / tro / Test / a / Rust / 1.85 / Cymysg / Chwilio / Peiriant |

Mae geiriau newydd a thermau poblogaidd cymdeithasol cyfoes hefyd yn cael eu segmentu'n naturiol heb reolau llaw (e.e. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Ar gyfer termau technegol croes-sgrifet fel `C++`, `Rust语言`, `GPT-4o模型`, gellir cloi'r gair cyfan yn uniongyrch drwy ddefnyddio geiriadur defnyddiwr `.mdict` ailddeiliedig (gweler adran 4 uchod).

## Algorithm a dyluniad

- Dosbarthiad llinol pwynt-wedi'i gyfwbr wedi'i fectorio yn bloci (PLC): Ar sail [Vaporetto](https://arxiv.org/abs/2406.17185), mae modelu rhannu tokeni fel scoreadu llinol ar gyfer pob bwlch cymeriad, gan gael Viterbi grid a chyfresi ffini ffini ffini ffini ffini yn llwyr. Mae'r llwybr arferol yn defnyddio bwystr stac parhaus 128-slot cyson gyda thaniwysiad ffini parth `i16x8` [fearless_simd](https://crates.io/crates/fearless_simd); mae sentences Caneuol BMP pur yn cael eu rhoi hefyd i'r llwybr cyflym stac iselaf, gan ddisodeicio'n uniongyrchol yn gamoedd 3 beit, gyda bridd math `HAN4` wedi'i gyfleo yn flaen, a defnyddio cyd-accúm `wrapping_add` un-gorchymyn o dan ddangos arbrofol nad oes gorfflosiad `i16`, gyda chymgedd o gof gwaith cyson $O(1)$. Mae modd `Search` yn ail-ddefnyddio canlyniadau taro geiriadur 2/3 geir a gofnodwyd mewn masgiau bit `u64`/`u128` ym mharc scoreadu, gan orsefnyddu ail-gwilio ar gyfer geir hir.
- Trawiannwr blaenffix cyfunedig (FusedTrie) 8-slot SWAR SwissTable: Cymhwyso pwysoedd unair, pwysoedd 2/3-gram a chymhwyso blaenffix geiriadur ddwy lefel mewn un strwythur statig sero-copi, a dilysu gan ddarnio grwpiau slot cyson ym mharc llwytho, gan orsefnyddu rhaniad a cholau gweithredu ar y llwybr poeth. Mae cymeriadau Caneuol BMP yn y rhig poeth yn mapio i un gam trwy arheg uniongyrchol i ID cymeriad cywasedig 14-bit; mae tabeul pwysoedd unair 4 beit reolwg yng nghyfleu L1; mae sloti trosglwyddo dwysedd ≥ 2 yn defnyddio cymhareb gyfochrog 7-bit SWAR heb gyrru `u64` mewn grwpiau 8-slot, mae tua 95% o ymgeisiau methu'n gorffen ar unwaith yn lwytho bit rheolydd unair heb gysylltu tabeul slot prif; mae nodiadau mewnol yn cario hefyd hidlydd Bloom 20-bit ar gyfer nodiadau plentyn a bitiau lefel cryf/gedd 2-bit y geiriadur, gyda chyd-ymgymryd llyw 4-geir ar y gwead i guddio oedi mynediad cof.
- Sganio ffiniau brawddegau SIMD a llwybro traws-sgript: mae dogfennau heb kana yn cael eu hosgoi rhag segmentu fesul brawddeg trwy farnu cyflym cyfan `u8x16` `fearless_simd`; mae atalnodi CJK a symbolau lled llawn yn osgoi chwilio araf tabl Unicode trwy lwybr cyflym amrediad; mae dogfennau sy'n cynnwys kana yn cyfuno kana a 515 o gymeriadau Han Tsieineaidd/Japaneg cynhwysol (`O(1)` amser llunio `[u64; 328]` chwiliad bitmap) i benderfynu'n awtomatig ar lwybro segmentu Tsieineaidd, Japaneg neu gymysg o fewn brawddeg.
- Abstraction nodwedd unedig heb gost: mae `Cut` yn uno mynedfeydd `MCUT`, `Cutter`, `PlcSegmenter`; mae `LangCut` a `LangPack` yn estyn ieithoedd newydd trwy gadwyn generig amser llunio `LangChain<L, E>` (neu darniad/`Vec`), ac mae'r dalfan maint sero `NoLang::IS_EMPTY` yn dileu canghennau diangen ar amser llunio.
- Fformatau deuaidd `.mcut` a `.mdict`: mae `.mcut` (penn ffeil 80 beit yn cynnwys pwysau geiriadur dau haen 30 beit + tabl mathau + `FusedTrie`) a `.mdict` (penn ffeil 32 beit + marc sgript gymysg + FST ddigylchred lleiaf Daciuk) ill dau yn cynnwys rhif hud, dilysu allan o ffiniau ar adeg llwytho a swm gwirio `ihash::hash32`; unwaith y bydd y dilysu'n llwyddo, gellir cyfeirio atynt heb gopïo.

## Hyfforddi all-lein ac adeiladu geiriaduron ymlaen llaw

Mae geiriadur ailddeiliedig yn parhau i iteru, gyda deunydd wedi'i ddiweddaru'n ddyfnadwrach nag geiriaduron statig traddodiadol: yn ogystal â deunydd sylfaenol `Ultra-FineWeb-zh`, `FineWeb-2` a Universal Dependencies, mae'n cysylltu â thermau poblogaidd amser real o [Bluesky](https://bsky.network/) rhwydwaith cymdeithasol go iawn, gan wneud i `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` a geiriau newydd cyfoes eraill gael eu segmentu'n gywir o'r dechrau.

Mae corpws cyflawn, cropiwr a phecynnau hyfforddi wedi'u lletya ar wahân yn [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Casgliad deunydd cymdeithasol yn seiliedig ar PageRank (`mcut_train crawl`): adeiladu graff berthynasau dilyn aml-iaith drwy gyfuno llifoedd byw a sêdau pync; hidlo cyfrifon gweithredol drwy Personalized PageRank sy'n sensitif at bync (rhagosodedig: `min_follower = 10`, heb derfyn uwch ar gyfer Cyneg Syml a Chyneg Traddodiadol — casglu mor sawel â phosib); ar ôl hidlo cyfrifon is-gyhoeddi a chyfrifon sy'n gyfio dilynigion, storio mewn ffolderiaid iaith `data/{zh,zh-TW,ja,th}` â un ffeil [NestedText](https://nestedtext.org/) (`.nt`) ar gyfer pob defnyddiwr; cyn ysgrifennu, tynnu dyblygiadau o bostiau gwreiddiol a SimHash o fewn un awdur yn awtomatig, a chynnal diweddariadau cynwysol yn ôl `last_rkey`.
- Diddymu dyblygiad trwy hash semantig (`mcut_train dedup`): yn defnyddio Charikar SimHash 64-bit a LSH 5 rhan (pellter Hamming heb fod dros 4 yn dynodi tebygrwydd) i ddileu dyblygiadau ar draws postiadau a rhannu brawddegau annibynnol, gan allbynnu ar yr un pryd ffrwd corpus gyda nod adnabod yr awdur i fesur dosbarthiad ar draws awduron.
- Mwyngloddio geiriau newydd di-oruchwyliaeth dwy ffrwd (`mcut_train mine`): yn cyfuno corpora gwe aml-shard a ffrydiau corpus cymdeithasol aml-awdur, gan gyfuno gwybodaeth gydanghynhyrchiol Min-Split (PMI), entropi canghennau chwith/dde ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), nifer y mathau cyfagos ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) a chyfarwyddyd wrth-ragfarn trwy amsugno islinynnau C-value i ddarganfod geiriau newydd, ac yn hidlo tameidiau a sŵn trwy `filter/*.txt` ac archwiliad geirfa â llaw.
- Ffiniau rhan ymadrodd AutoPhrase + hunan-ddistyllu MDL EM ar lefel gair (`mcut_train em-segment`): gan ddysgu oddi wrth [AutoPhrase](https://arxiv.org/abs/1702.04457) ac Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), dim ond geiriau newydd hynod gydlynol sy'n pasio'r prawf ffin rhan ymadrodd a mantais cywasgu MDL ar lefel gair sy'n cael eu hymgorffori yn y geirfa; gweithredir 3 rownd o ailddosranu Viterbi EM a thrwy OpenCC (`s2twp`/`s2hk`) a chyfuno â geiriau newydd cymdeithasol Tsieineeg Draddodiadol go iawn i gynhyrchu geirfa graidd/estynedig dau haen.
- SVM llinol L1-L2 a thocio dylanwad (`mcut_train train`): disgyniad cyfesurynnau i ddatrys SVM llinol colled-L2 â rheoliad L1, hidlo n-gramau â chyfradd uchel yn ôl dylanwad wedi'i bwysoli gan amlder $\sum |w| \cdot \sqrt{f}$ a'u pecynnu'n feintiol fel `.mcut`.

Pan fydd angen cronni'r corpus cymdeithasol diweddaraf yn rheolaidd ac ailhyfforddi i ddiweddaru'r geiriadur, dilynwch y camau isod:

```bash
# 1. Clonio'r ystorfa gorpus a hyfforddi annibynnol
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Cronni'n gynyddol y corpus Bluesky diweddaraf i data/{zh,zh-TW,ja,th} yn seiliedig ar PageRank
./script/crawl.sh

# 3. Diddymu dyblygiad trwy hash semantig, mwyngloddio geiriau newydd dwy ffrwd, ailddosranu EM ac ailhyfforddi 6 model i mcut_dict
./script/train_all.sh

# 4. Archwilio'r geirfa OOV newydd a chymharu segmentu rhwng modelau hen a newydd (ychwanegwch eiriau sŵn at filter/zh.txt ac ail-redeg)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Crynhoi'r geiriadur testun yn eiriadur deuaidd .mdict heb gopïo, neu weld ystadegau model/geiriadur
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Manylion gwerthuso perfformiad

${ ./bench/detail.md }
