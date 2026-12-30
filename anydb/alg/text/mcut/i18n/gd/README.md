# mcut

Copachas niallach, cuimhne ìosal, sruth àrd, leabharlann sgeadachaidh fhaclan a tha a' cur taic ris an ioma-chànanachd measgaichte (Sionais shimplidh, Sionais thraidiseanta, Iapanais, Taise, msb.), airson lorg teacsa-iomlan, suidheachadh soillsicheach, agus suidheachaidhean cuingichte le goireasan.

Faodar faclan ùra agus facal-tuiteam sòisealach an latha a sgeadachadh gu nàdarra gun riaghaltan làimhe (m.e. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`，`新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`，`这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Anns na teirmean raon-tar-eis-sgrìobhaidh mar `C++`, `Rust语言`, `GPT-4o模型`, faodar an glacadh mar fhacal slàn gu dìreach tro dhàilichean-labhairt `.mdict` ro-thogte.

Cha nochdar ach eadar-aghaidh aithne fèin-ghluasadach ioma-chànanach aon-ghnèitheach: bidh an t-sampla cruinne `MCUT` (a chleachdar sa bhad) agus `Cutter::builder()` (a ghabhas a chumail) a' cur an cèill an trait `Cut` sgaoileadh staitigeach gun chosgais. Tha an crate loidsig cridhe `mcut` air a bhriseadh gu tur bho phacaidichean modal roghaill a rèir chànan (leabhar-cainnt mhòr le còd a-steach gu dìreach mar àbhaist, no leabhar-cainnt bheag no a h-uile càil air a thoirt air falbh le ceangal a-muigh); bidh a h-uile modal a' mapadh sliseagan sgrìobhadh-dhìreach `&'static [u8]` air dòigh a dh'fheumar le mapadh duilleig a chaidh a chall, toiseach fuadain gun sgeulachd stòc, is modh fheumachd le slighe luaidh stac fìor-Sionais + `fearless_simd` tomhas-sròin bhectoraithe, `cut_each` ann an staid chumhachdach gun sgeulachd stòc, a h-uile leabharlann `#![forbid(unsafe_code)]`.

## Deuchainnsan Frithealachd

${ ./bench.md }

## Cleachdadh agus Modhan Sgeadachaidh Fhaclan

Tha an eisimpleir gu h-ìosal co-chòrdail ann an loidsig ri [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. An t-sampla cruinne MCUT a chleachdar sa bhad a' sealltainn modh mionaideach, sgeadachadh iomlan is modh lorg
  let text = "An Drochaid Mhòir Yangtze ann an Nèan Ciang";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Aithne fèin-ghluasadach air cànanan measgaichte, Sionais thraidiseanta agus aithnichearan Beurla / àireamhan / àireamh-tùs
  let mixed = "Deuchainnean aonadach le còd Qdrant, Rust 1.85 a' taic ri UTF-8 is GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Inneal lorg meataichte Rust 1.85, Cèin Tradiseanta is deuchainn chànan na Iapan";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Àrd-mhìneachadh srutha gun sgeulachd stòc, a' cumail oifisean bhaidh air fhàinnean is puingean aig an aon àm
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Halò, an t-Saoghal 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Sgrìobhadh thairis air leabhar-lann cleachdaiche .mdict gun chopaigeadh ro-thogte (a’ toirt taic do dh’fhacail shònraichte thar sgriobtichean, leithid cànan Rust / modail GPT-4o)
  let owned = OwnedUserDict::from_word_li(["cànan Rust", "modail GPT-4o"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Tha mi a' fuasgladh modail GPT-4o le cànan Rust", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Cuir cànan ùr an sàs tro LangCut, a' cumail riaghladh ioma-chànanach measgaichte a-staigh
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Halò ສະບາຍດີ Nèan Ciang!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Seall dàta staitistigeil air modal falamh copachas niallach
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Modhan Sgeadachaidh Fhaclan

- `CutMode::Precise`: Sgeadachadh as fheàrr aon-thuras a rèir sgòr chrìoch-puing, a' gabhail cùram do dhìon clùst fònaichean TCC Taise is crìochan càraid dàilichean-labhairt.
- `CutMode::Search`: Air a bhunas nan facal mionaideach, cuiridh e fo-fhacalan 2/3 litir a chithear sa chàraid a dh'fheasgachadh do fhacalan nas fhaide na 2 litir; chaidh facalan gun chlàradh fada nach eil a' bualadh fo-fhacal càraid a sgaradh aig crìochan lag a rèir threshold àicheil an uair sin an facal tùsail air a lìbhrigeadh, a' leasachadh togail inbh-atharraichte nan einnleasan lorg.
- `CutMode::Full`: Liostaich a h-uile bhuaidh ro-riaghailt càraid (a' gabhail a-staigh dàilichean-labhairt tar-eis-sgrìobhaidh), freagairt air miona-sgrùdadh bhuaidh càraid; chan eil facalan gun bhuaidh càraid: Sionais le facal singilte, Iapanais le sgeamaichean sgrìobhaidh mearainn, Taise le clùst TCC a' tilleadh.

Tha teannasan cànanach nach eil air an sgaradh le spàs (Coralach, Beurla, Ruis, Araib, Griogais, Èibhir, Devanagari, msb.) a' cumail gu fèin-ghluasadach barr-ghlèid, creutag, fo-loidhne is ceanglaichean mìle/desimal a-staigh nan facal ann am modhan Precise is Search (m.e. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), tha àireamhan air an comharrachadh gu coitcheann mar `TokenKind::Number`.

### Slat-roinneadh leabhar-cainnt is ghearradh feabhasan

Tha cuideasan modal air an sgaradh a rèir "cànan × meud" gu 6 crate dàta `#![no_std]` gun dhìlseachdan, air an tarraing a rèir feumaidh tro `dep:` smachd teann; nuair a nì thu ùrachadh air crate algorithm a-mhàin, chan fheum thu dàilichean-cainnt ath-luchdachadh. Nuair a tha feabhas mòr/beag a' cèid chànain a' fuasgladh aig an aon àm (m.e. `--all-features` no measgachadh ioma-dhìlseachd), thèid an leabhar-cainnt mhòr a thaghadh le prìomhachd cur-ris agus bith-chothromachadh le ceanglach a ghearradh an leabhar-cainnt bheag:

| Feabhas / pacad leabhar-cainnt | Meud leabhar-cainnt / slocan | Meud tùsail | Luchdachadh compresaid (`gz`) | `word_F1` deuchainn a chaidh a chumail |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, àbhaisteach） | 158,000 facal / 328,032 slot | 4.15 MiB | 2.12 MiB | Sìmpleat `0.9804`（crìoch `0.9930`）· Traidiseanta `0.9591` |
| `mcut_ja`（`ja`, àbhaisteach） | 60,000 facal / 161,960 slot | 2.09 MiB | 1.03 MiB | Seapanais `0.9843`（crìoch `0.9943`） |
| `mcut_th`（`th`, àbhaisteach） | 35,000 facal / 158,360 slot | 1.99 MiB | 1.00 MiB | Taidheach `0.9214`（crìoch `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48,000 facal / 101,360 slot | 1.35 MiB | 0.68 MiB | Sìmpleat `0.9162`（crìoch `0.9695`）· Traidiseanta `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25,000 facal / 60,328 slot | 0.82 MiB | 0.39 MiB | Seapanais `0.9816`（crìoch `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24,000 facal / 108,576 slot | 1.37 MiB | 0.68 MiB | Taidheach `0.9015`（crìoch `0.9629`） |

- Feartan àbhaisteach: `default = ["global", "lg"]` (a' cur an gnìomh `MCUT` glòbalach is faclairean mòra `zh`/`ja`/`th`, suim na trì cànain `8.23 MiB` tùsach / `4.15 MiB` `gz` airson luchdachadh sìos).
- Togail oir shoile: `default-features = false, features = ["global", "sm"]` (leabhraichean-cainnt bheaga iolair `3.54 MiB` tùsail / `1.76 MiB` luchdachadh `gz`).
- Gearradh is measgachadh a rèir chànan: taic ri `zh` gu singilte, no measgachadh mar `["global", "zh", "ja-sm"]`.
- Gnèidh a-muigh copachas niallach: `default-features = false` gun mhodal no `MCUT` a-steach gu tur, còmhla ri `Model::from_slice` / `UserDict::from_slice` gus sliseagan `mmap` ùine-runn a mhapadh gu copachas niallach; nuair a chaidh cànan sònraichte a chòmhdach tro `Cutter::builder().with_model(model)`, chan eil duilleag `.rodata` a-staigh a' cur a-steach gu tur.

## Buaidh sgeadachaidh air abhainnean cumanta Sionais

Seo a' bhiadh `MCUT` fìor `mcut_bench -- --sample` air abhainnean dà-rèidh cumanta Sionais, abhainnean traidiseanta is abhainnean ioma-chànanach measgaichte:

| Tùs | Modh Precise | Modh Search |
|---|---|---|
| An Drochaid Mhòir Yangtze ann an Nèan Ciang | Nèan Ciang / Drochaid Mhòir Yangtze | Nèan / Nèan Ciang / an Yangtze / drochaid mhòr / Drochaid Mhòir Yangtze |
| an fheadhainn a tha pòsta is an fheadhainn nach eil fhathast pòsta | pòsta / a' / is / fhathast / pòsta / a' | pòsta / a' / is / fhathast / pòsta / a' |
| rannsachadh tùs na beatha | rannsachadh / beatha / a' / tùs | rannsachadh / beatha / a' / tùs |
| chaidh an ball-buaidh a sgaoileadh gu crìochnaichte | ball-buaidh / sgaoileadh / crìochnaichte | ball / ball-buaidh / sgaoileadh / crìochnaichte |
| Latha-ùdarn, càraid an neach-ùrach, latha, càraid an duine, no càraid? | latha-ùdarn / càradh / neach-ùrach / latha / càradh duine / gun chàradh | ùdarn / latha-ùdarn / latha-ùdarn / càradh / neach-ùrach / latha / càradh duine / gun chàradh |
| Feumaidh an oifigear boinne de roinn nan obaireachd is fiosrachaidh, gach mìos, a dhol tro na raonnan fo-staigs agus aithris gu pearsanta obair stàlaidh 24 switch agus pìosan teicnigeach | obair / fiosrachadh / bhoine / oifigear / gach mìos / a dhol tro / fo-staigs / raonnan / a h-uile / feumaidh / gu pearsanta / aithris / 24 / t-àireamh / switch / msaa / teicnigeach / pìosan / a' / stàladh / obair | obair / fiosrachadh / bhoine / oifigear / gach mìos / a dhol tro / fo-staigs / raonnan / a h-uile / feumaidh / gu pearsanta / aithris / 24 / t-àireamh / còmhras / switch / msaa / teicneòlas / teicnigeach / pìosan / a' / stàladh / obair |
| Chaidh Bank a' Phobail Sìona an ìre parainn tasgaidh a lùghdachadh | Bank a' Phobail Sìona / fios a thoirt / lùghdachadh / tasgadh / parann / ìre | Sìona / daoine / an t-seòlaidhean / bank / daoine Sìona / Bank a' Phobail Sìona / fios a thoirt / lùghdachadh / tasgadh / parann / parann / ìre |
| Rust 1.85 a' taic ri UTF-8, GPT-4o is v1.20.3 lorg teacsa slàn àrd-choileanadh | Rust / 1.85 / a' taic ri / UTF-8 / GPT-4o / is / v1.20.3 / àrd-choileanadh / teacsa slàn / lorg | Rust / 1.85 / a' taic ri / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / is / v1.20.3 / v1 / 20 / 3 / choileanadh / àrd-choileanadh / teacsa slàn / lorg |
| Tha mi a' cleachdadh C++ is Rust gus innealan lorg a leasachadh | mi / a' cleachdadh / C++ / is / Rust / cànan / leasachadh / inneal lorg | mi / a' cleachdadh / C++ / is / Rust / cànan / leasachadh / lorg / innleag / inneal / inneal lorg |
| A dhol an-diugh gu Drochaid Mhòir Yangtze ann an Nèan Ciang. Deuchainn a dhèanamh ann an Tokyo a-màireach. | an-diugh / a dhol / Nèan Ciang / Drochaid Mhòir Yangtze / a-màireach / Tokyo / deuchainn / a dhèanamh | an-diugh / a dhol / Nèan / Nèan Ciang / an Yangtze / drochaid mhòr / Drochaid Mhòir Yangtze / a-màireach / Tokyo / deuchainn / a dhèanamh |
| Inneal lorg Cèin Tradiseanta agus siostam bàsag-dàta inntinn naidheanta | Cèin Tradiseanta / inneal lorg / is / inntinn naidheanta / bàsag-dàta / siostam | Cèin / Cèin Tradiseanta / lorg / inneal lorg / is / inntinn / naidheanta / inntinn naidheanta / dàta / bàsag-dàta / siostam |
| A' toinn riaghaltas bhaile Taipei air rèil geat is teicneòlas pròiseas cànain nàdarra | Bhaile Taipei / riaghaltas / a' toinn / rèil geat / is / cànann nàdarra / pròiseas / teicneòlas | Taipei / Bhaile Taipei / riaghaltas / a' toinn / geat / rèil / rèil geat / is / nàdarra / cànann / cànann nàdarra / pròiseas / teicneòlas |
| Cèana Traidiseanta is Seapanais テスト is Rust 1.85 einnear lorg measadh | Cèana / Traidiseanta / is / Seapanais / cànan / テスト / is / Rust / 1.85 / measadh / lorg / einnear | Cèana / Traidiseanta / is / Seapanais / cànan / テス / スト / テスト / is / Rust / 1.85 / measadh / lorg / einnear |

Tha faclan ùra is facalan theàrna eòlas-sòisealta anamach ga chèarradh gu nàdarra gun riaghailtean làimhe (m.e. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Airson facalan sònraichte eadar-sgrìobhaidh mar `C++`, `Rust语言`, `GPT-4o模型`, faodar facalan slàn a ghluasad sa bhad tro fh'haclairean a' chleachdaiche ro-thogla `.mdict` (faic ceum 4 den earràidh roimhe).

## Algorithm is Dealbhadh

- Sònrachadh loidhneach puinge bloca-vectarach (PLC): A' gabhail le [Vaporetto](https://arxiv.org/abs/2406.17185), tha eadar-dhealachadh-facal air a mhodaladh mar sgòradh loidhneach aig gach beinn caractar, a' toirt air falbh gu tur an ghrìd Viterbi is na h-ùirean dinimigeach stac. Tha an slighe àbhaisteach a' cleachdadh bafad stac leanainn le 128 slot stèidhichte is [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` gus crìochan baidse a dhearbhadh le trèimhean ro-rèiteach; tha seantansan gearr ainmire BMP glan a' tighinn a-steach gu slighe luath stac mionaiche, a' dhiodeagadh ann an ceum de 3 bhiot gu dìreach, a' ruigeachadh ro-ghluasad `HAN4` seòrsa-bhàsair, agus a' cleachdadh cumail aon-àithne `wrapping_add` fo dhearbhadh matamataigeach nach eil sèan `i16`, le cuimhne-obrach a bharrachd seasmhach $O(1)$. Tha mod `Search` a' gabhail a-rithist toraidhean buaidh facal-chàirde 2/3-facal a chaidh a chur ann am masg bhiot `u64`/`u128` sa chuibhlach-sgòr, a' seachnadh dàrna sgrùdadh clàra airson facalan fada.
- Craobh ro-rèiteach fhuaingte SWAR SwissTable le 8 slot (`FusedTrie`): tha cuairtean facal aonainn, cuairtean 2/3-gram, is co-fhreagarrachd ro-rèiteach facal-chàirde dà-shreath air an fuaing sa structar stèidhichte gun chòipeanadh, le dearbhadh gearradh buidhnean stèidhichte aig ùine luchdachaidh, a' seachnadh sgairt is cosgais roinneadh air an slighe teth. Tha ainmire BMP ann an raon teth air an màpachd gu ID caractar compact 14-bit aon-cheum tro àireamhaidh dìreach; tha clàr cuairtean facal aonainn 4 bhiot a' fuireach ann an cait-s L1; tha slot gluaiseadh do dhaimh ≥ 2 a' cleachdadh coimeas co-thuiteamach label 7-bit SWAR gun bharrachd `u64` airson 8 slot gach buidheann, far a bheil mu 95% de cheistean gun bhuaidh a' crìochachd às deidh an t-seannal smachd facal aonainn a luchdachadh gun an prìomh-chlàr slot a bhuain; tha na nodan a-staigh cuideachd a' toirt le filter Bloom 20-bit nodan-mic is bit 2-bit sreath làidir/laigh clàra-fhacal, còmhla ri ro-luchdadh bogsa 4-facal air adhart gus dàil cuimhne a chòmhnag.
- Sganadh crìochan-fiosach SIMD is riaghladh tar-eis-sgrìobhaidh: tha doocumaid gun fhìr a' leum thar ghearraidh slighe le `fearless_simd` `u8x16` sgrùdadh luath slighearach, CJK punct is sionalan fìor-laidir a' seachnadh Unicode slaodach; tha doocumaid le fhìr a' cothlamadh fhìr is 515 caran Sionais-Iapanais (`O(1)` compile-time `[u64; 328]` bitmap lookup) a' tomhas gu fèin-ghluasadach sionais, iapanais no measgachd a-staigh an abhainn.
- Aon-ghnèitheachd trait gun chosgais: `Cut` a' cur an sàs `MCUT`, `Cutter`, `PlcSegmenter` ionnsaigh, `LangCut` is `LangPack` a' leudachadh cànan ùr tro phrìomh-sreath compile-time `LangChain<L, E>` (no sliseag/`Vec`), `NoLang::IS_EMPTY` àite-gnèidh gun mheud a' toirt air falbh sgatailean a bharrachd aig ùine compile.
- Crìochan binary `.mcut` is `.mdict`: `.mcut` (cinn-faidhle 80 baidh le 30 baidh cuideasan dàilichean dà-shlat + taobhlaid tìpe + `FusedTrie`) is `.mdict` (cinn-faidhle 32 baidh + comharran sgrìobhaidh measgaichte + FST gun-chruaill as lugha Daciuk) uile le mock, dealbhaidh thar-mhìneachad aig ùine luchdachd is cunntadh `ihash::hash32`, nuair a dh'fhuiricheas sgrùdadh, faodar iad a chleachdadh gu copachas niallach.

## Trèanadh as-èirigh is Dàilichean-ro-thogte

Tha faclairean ro-thogla a' leantainn aca le eadar-obrachadh leantainneach; tha an corfas nas ùire na faclairean stèidhichte stèidheach traidiseanta: a bharrachd air `Ultra-FineWeb-zh`, `FineWeb-2` is corfas bunait Universal Dependencies, thathar a' ceangal facalan theàrna fìor-ùine bho lìonra eòlas-sòisealta fìor [Bluesky](https://bsky.network/), gus am bi `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` is faclan ùra anamach eile air an càradh gu mionaideach sa bhad.

Tha an t-urram gu lèir, creapairean is uisgeantan trèanaidh air an ùidheadh gu diofar ann an [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Cruinneachadh corfas eòlas-sòisealta stèidhichte air PageRank (`mcut_train crawl`): a' dèanamh graf dàimh lean ioma-chànanach le sreathan beò is sìolain cuspair, a' taghadh cunntasan gnìomhach le Personalized PageRank cuspair-fhiosrach (àbhaisteach `min_follower = 10`, gun uachdar air Cìnis sìmplidh/traidiseanta – gabh cho mòr 's a ghabhas), a' sìoladh cunntasan post ìsean is brùthadh-leanaidh, an uair sin stòradh ann an fo-chnàraidean cànain `data/{zh,zh-TW,ja,th}` le aon fhaidhle [NestedText](https://nestedtext.org/) (`.nt`) airson gach neach; ro shgrìobhadh, nì dùmhlachd SimHash agus postan tùsail a-staigh ùghdar singilte gu fèin-ghluasadach, a' cur taic ri ùrachadh còrdach le briseadh-puing a rèir `last_rkey`.
- Sgathadh semantic hash (`mcut_train dedup`): a' cleachdadh 64-bit Charikar SimHash is 5-ròin LSH (astar Hamming ≤ 4 = coltas) gus sgathadh eadar-phost agus sgaradh abhainnean neo-eisimeileach, a' toirt a-mach sruth stòrais le aithneichear ùghair aig an aon àm airson meudachadh eadar-ùghar.
- Cluaighe fhaclan ùra gun mhodhail dà-sruth (`mcut_train mine`): a' cur an cois stòras lèintean ioma-shard is stòras ioma-ùghar sòisealach, a' measadh Min-Split mutual information (PMI), entropy clachain chlì/deas ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), àireamh mheasgachadh ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) is C-value fo-fhacal absorption correction gus faclan ùra a lorg, a' sgathadh le `filter/*.txt` is sgrùdadh làimh leabhar-cainnt gus bristeachan is sgainimh a ghluasad.
- Crìochan POS AutoPhrase + MDL EM auto-distillation facal (`mcut_train em-segment`): a' togail air [AutoPhrase](https://arxiv.org/abs/1702.04457) is Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), chan eil ach faclan ùra le co-chruinneachadh àrd a gheibh co-dhùnadh le gainle MDL compression aig crìochan POS is facal a chur a-steach don leabhar-cainnt, a' cur an sàs 3 cùrsa EM Viterbi ath-sgeadachd is a' cruthachadh leabhraichean-cainnt dà-shlat cridhe/lèirichte tro mheasgachadh OpenCC (`s2twp`/`s2hk`) is facal-tuiteam traidiseanta sòisealach fìor.
- L1-L2 linear SVM is gearradh buaidh (`mcut_train train`): fuasgladh co-chòmhraidhe air L1-regularized L2-loss linear SVM, a' taghadh n-gram àrd-ganainne le $\sum |w| \cdot \sqrt{f}$ cuideasaichte le tricead is a' cuantachadh + a' pacadh gu `.mcut`.

Nuair a tha feum air stòras sòisealach as ùire a ghabhail gu cunbailteach is an dàilichean-cainnt a thrèanadh is ùrachadh, lean na ceumannan gu h-ìosal:

```bash
# 1. Clòin seòrsa is stòr trèanaidh neo-eisimeileach
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Air a bhun PageRank, ghearr gu àrdachadh stòras Bluesky as ùire gu data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Sgathadh semantic hash, cluaighe fhaclan ùra dà-sruth, ath-sgeadachd EM is a' thrèanadh 6 modal gu mcut_dict
./script/train_all.sh

# 4. Sgrùdadh leabhar-cainnt OOV ùr is coimeas sgeadachaidh modal ùr/seann (cuir facal-sgainimh ris filter/zh.txt is a' ruith a-rithist gu leòr)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Co-dhiùir dàilichean-cainnt teacsa gu dàilichean .mdict binary copachas niallach, no seall dàta staitistigeil modal/dàilichean-cainnt
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Mion-fhiosrachadh deuchainnsan frithealachd

${ ./bench/detail.md }
