# mcut

Zero-copy, lítil minni, há þrot, stuðningur við blandaða fleirmálasetta orðskipting (einfalt kínverskt, hefðbundið kínverskt, japanska, thailenska o.s.frv.), fyrir heildartextaleit, hápunka staðsetningu og takmarkaðar auðlindastíma.

Nýorð og samtímans félagsleg heitaorð skipta náttúrulega án handvirkra reglanna (t.d. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Fyrir fagsérhlutabrot á milli skrifta eins og `C++`, `Rust语言`, `GPT-4o模型`, má loka þeim sem heilar orð beint með undirbúnum `.mdict` notandalýsingum.

Aðeins er samstillt sjálfvirkt fjölmenninga greiningarskipti sýnt: tilbúið heildaratriði `MCUT` og stillanlegt `Cutter::builder()` bæði framkvæma núllkostnað statíska skiptingu í trait `Cut`. Kjarlægja crate `mcut` er alveg fráskilin frá frávillanlegum modellapökkum skiptum eftir tungumáli (stór orðalistar innbyggðir sjálfkrafa, eða lítil orðalistar eða engin með ytri tengingu); allir modellar sem `&'static [u8]` slitóttir keppir með síðugagnvirkri síðumunni, núll höfuðafritun við kalda ræsingu, rannsókn með hreinu kínversku stacka hraðskipti og `fearless_simd` vektoruðri mörksgreiningu, stöðug `cut_each` með núlli höfuðafritun, allt bókasafn með `#![forbid(unsafe_code)]`.

## Aflprófun

${ ./bench.md }

## Notkun og skiptingarmynstur

Eftirfarandi dæmi samræmist rökréttu aðferðarfræði [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Tilbúið heildaratriði MCUT sýnir nákvæmt, fullskiptingu og leitarmynstur
  let text = "Jangtze-árbrúin í Nanjing-borg";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Sjálfvirk greining blandaðra tungumála, farskrifakínversku og ensku/tölulegra/útgáfunúmera táknanna
  let mixed = "Einingarpróf í Qdrant-kóða, Rust 1.85 styður UTF-8 og GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Stórtungukínverska og japanska próf og Rust 1.85 blandað leitarvél";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Streymistækni án höfuðafritunar, með vistun bils og stafsetningar byltöfuna
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, heimur 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Forframbyggð .mdict núlskrift yfirskrift notanda-órðastafils (styður fagorð milli rita svo o.s.frv. Rusttungan / GPT-4o-líkan)
  let owned = OwnedUserDict::from_word_li(["Rust语言", "GPT-4o模型"]).expect("gild notendalóðaskrá");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Ég held af að nota Rust til að kalla GPT-4o líkanið", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Nýtt tungumál tengt í gegnum LangCut, með innbyggðum fjölmenninga blöndunar skiptingu
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nanjing-borg!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Skoða tölfræði án afritunar tóma modelles
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Skiptingarmynstur

- `CutMode::Precise`: Einvönd besta skipting samkvæmt punktamerkja skorði, með vistun thailandsku TCC hljóðtækjabóla og harðum mörkum notendalóðaskrár.
- `CutMode::Search`: Á grundvelli nákvæmra orða bætir orðum með lengd yfir 2 stafir við 2/3 stafa undiorð úr lóðaskrá; langir óskráðir orð sem ekki passa í undiorð eru skiptir við neikvæðan skorðamörk og upprunalega stærðin er gefin út, til að auka leitarvél snúningsskrá ákvarðanir.
- `CutMode::Full`: Greinir alla lóðaskrá undiorðasamsvörun (með tölustafaflokksfræðilegri notendalóðaskrá), hagnýtt fyrir lóðaskrá ákvarðanagreiningu; óskráðir kínverskir stafir skiptir einum staf í einni, japönskur í fínum tölustafaflokkum, thailandskt í TCC hópum.

Stafir utan bils (kóreskt, enskt, rússneskt, arábískt, grískt, hebraískt, devanagari o.s.frv.) vista sjálfkrafa innri orðstrik, mótstrik, undirstrik og þúsundastafa/stærku punkta tengingar í nákvæms og leitarmynstri (t.d. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), tölur merkjaðar sem `TokenKind::Number`.

### Orðalista flokkun og eiginleikaúrgreining

Modellalæsisir skiptir í „tungumál × stærð" í 6 núllháðar `#![no_std]` gögn crate, með striktri `dep:` gátun til að hlaða eftir þörfum; þegar einungis algoritma crate er hækkað er ekki nauðsynlegt að endurhlaða lóðaskrágögn. Þegar stór/lítill eiginleiki sama tungumáls er opur samtímis (t.d. `--all-features` eða blönduð háðin), er stór orðalistar valin í fyrsta lagi og hleðslitill eyðir lítil orðalistar:

| Eiginleiki / orðalistapakkur | Orðalistar / slóðastærð | Frumstærð | Þrýstingur hlöðun (`gz`) | Vistun `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, sjálfgefið） | 158,000 orð / 328,032 slóðir | 4.15 MiB | 2.12 MiB | Einfeldskt `0.9804` (markamörk `0.9930`) · Tverboðin `0.9591` |
| `mcut_ja`（`ja`, sjálfgefið） | 60,000 orð / 161,960 slóðir | 2.09 MiB | 1.03 MiB | Japanska `0.9843` (markamörk `0.9943`) |
| `mcut_th`（`th`, sjálfgefið） | 35,000 orð / 158,360 slóðir | 1.99 MiB | 1.00 MiB | Talska `0.9214` (markamörk `0.9703`) |
| `mcut_zh_sm`（`zh-sm`） | 48,000 orð / 101,360 slóðir | 1.35 MiB | 0.68 MiB | Einfeldskt `0.9162` (markamörk `0.9695`) · Tverboðin `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25,000 orð / 60,328 slóðir | 0.82 MiB | 0.39 MiB | Japanska `0.9816` (markamörk `0.9933`) |
| `mcut_th_sm`（`th-sm`） | 24,000 orð / 108,576 slóðir | 1.37 MiB | 0.68 MiB | Talska `0.9015` (markamörk `0.9629`) |

- Sjálfgefin eiginleiki: `default = ["global", "lg"]` (veldur heildar `MCUT` og stórum orðalista fyrir `zh`/`ja`/`th`, samtals `8.23 MiB` upphafsstærð / `4.15 MiB` `gz` niðurhals).
- Léttur jaðarsamsettur: `default-features = false, features = ["global", "sm"]` (þrjú tungumál lítið orðafæri samtals `3.54 MiB` hrátt / `1.76 MiB` `gz` niðurhal).
- Skurð og blanda eftir tungumáli: stuðlað við eina `zh`, eða blöndun eins og `["global", "zh", "ja-sm"]`.
- Ytri núll innbygging: `default-features = false` með engri innbyggðri modell eða `MCUT`, með `Model::from_slice` / `UserDict::from_slice` beint án afritunar ræsibarátt `mmap` keppir; þegar `Cutter::builder().with_model(model)` yfirskrifar á tiltekið tungumál, er samsvarandi innbyggð `.rodata` síða alveg ónotuð.

## Skiptinguáhrif á algengar kínversku setningar

Hér fyrir neðan er raunveruleg mæling `MCUT` frá `mcut_bench -- --sample` á algengum kínverskum tvírætta setningum, farskrifasetningum og fjölmenninga blönduðum setningum:

| Upprunahettexti | Nákvæmt mynstur | Leitarmynstur |
|---|---|---|
| Nanjing-borg Jangtze-árbrú | Nanjing-borg / Jangtze-árbrú | Nanjing / Nanjing-borg / Jangtze / stórbrú / Jangtze-árbrú |
| `结婚的和尚未结婚的` | `结婚 / 的 / 和 / 尚未 / 结婚 / 的` | `结婚 / 的 / 和 / 尚未 / 结婚 / 的` |
| Rannsókn á uppruna lífs | rannsókn / líf / -s / uppruni | rannsókn / líf / -s / uppruni |
| Borðtennis auksölu lokið | borðtennis / auksölu / lokið | pingpong / borðtennis / auksölu / lokið |
| Regndagar halda gestum dag halda fólki halda ekki | regndagar / halda / gestur / dagur / halda fólki / halda ekki | rignir / regn / regndagar / halda / gestur / dagur / halda fólki / halda ekki |
| Ungfrú starfsmaður í iðnaðar- og upplýsingastofnun fer í hverjum mánuði í gegnum undirlýstar deildir og segir með eigin muni frá uppsetningarvinnu tæknilegra tækja á borð við 24-gíra skiptistöflur | iðn / upplýsingar / ungfrú / starfsmaður / í hverjum mánuði / fer í gegnum / undirlýst / deild / alltaf / þurfa / með eigin muni / segja frá / 24 / gíra / skiptistöfla / á borð við / tæknilegur / tæki / -s / uppsetning / vinnu | iðn / upplýsingar / ungfrú / starfsmaður / í hverjum mánuði / fer í gegnum / undirlýst / deild / alltaf / þurfa / með eigin muni / segja frá / 24 / gíra / skipta / skiptistöfla / á borð við / tækni / tæknilegur / tæki / -s / uppsetning / vinnu |
| `中国人民银行宣布下调存款准备金率` | `中国人民银行 / 宣布 / 下调 / 存款 / 准备金 / 率` | `中国 / 国人 / 人民 / 银行 / 中国人 / 中国人民银行 / 宣布 / 下调 / 存款 / 准备 / 准备金 / 率` |
| `Rust 1.85支持UTF-8、GPT-4o与v1.20.3高性能全文检索` | `Rust / 1.85 / 支持 / UTF-8 / GPT-4o / 与 / v1.20.3 / 高性能 / 全文 / 检索` | `Rust / 1.85 / 支持 / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / 与 / v1.20.3 / v1 / 20 / 3 / 性能 / 高性能 / 全文 / 检索` |
| Ég nota C++ og Rust til að þróa leitarvél | ég / nota / C / og / Rust / tungumál / þróa / leitarvél | ég / nota / C / og / Rust / tungumál / þróa / leit / vísun / véla / leitarvél |
| Í dag fer í Nanjing-borg Jangtze-árbrú. Morgundaginn er í Tóquio テスト. | í dag / fer / Nanjing-borg / Jangtze-árbrú / morgundaginn / は / Tóquio / で / テスト / し / ます | í dag / fer / Nanjing / Nanjing-borg / Jangtze / stórbrú / Jangtze-árbrú / morgundaginn / は / Tóquio / で / テス / スト / テスト / し / ます |
| Stórtungukínversk leitarvél og gervigreind gagskjakerfi | stórtungu / kínversk / leit / véla / og / gervigreind / gagskjá / kerfi | stórtungu / kínversk / leit / véla / og / gervi / greind / gervigreind / gögn / gagskjá / kerfi |
| Taibei-borg stjórnvöld knýja á hraðbrautir og náttúrulegt tungumál meðhöndlunartækni | Taibei-borg / stjórnvöld / knýja á / hraðbrautir / og / náttúrulegt tungumál / meðhöndlun / tækni | Taibei / Taibei-borg / stjórnvöld / knýja á / hraði / braut / hraðbrautir / og / náttúrulegt / tungumál / náttúrulegt tungumál / meðhöndlun / tækni |
| Blandað leitarræsi fyrir trunnalegt kínverskt, japónsku prófan og Rust 1.85 | trunnalegt / kínverskt / og / japónska / mál / prófan / og / Rust / 1.85 / blandað / leit / ræsi | trunnalegt / kínverskt / og / japónska / mál / próf- / -an / prófan / og / Rust / 1.85 / blandað / leit / ræsi |

Ný orð og samtímaleg samfélagsnet-varkrönur þurfa ekki neina handvirkar reglur til að vera náttúrulega skipt (t.d. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Fyrir fræðiheiti á milli stafaheita eins og `C++`, `Rust语言`, `GPT-4o模型` er hægt að nota forsköpuð `.mdict` notendalísku til að festa heildarorð beint (sjá 4. skrefið í efri kaflanum).

## Algoritmar og hönnun

- Blökuvirkjuð véltuð punktalínuleg flokkun (PLC): Ljónar að [Vaporetto](https://arxiv.org/abs/2406.17185) er orðskurður línulega stigaður á hverju stafabili, sem eyðir alveg Viterbi-hleðsluneti og gófu-dýnamískum raðum. Venjulega leiðin notar fastan 128-slíðar samfelldan stakabuffara og [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` forsniðri bulkamörkunarákvörðun; hreinar BMP kínverskar stuttar setningar falla frekar í lágmarks stak-hraðaleið, þar sem stafir eru skjalaðir beint með 3-býta skrefum, `HAN4` tegundarskvött er fyrirfaldaður, og ein `wrapping_add` skipun er notuð til samsetningar ef `i16` yfirburðar eru reiknafræðilega sannar, viðbótarvinnu minni fasti $O(1)$. `Search` hamur endurnýtir 2/3-stafa orðabókaráfinn sem skráðar eru sem `u64`/`u128` bitamasmur í stigarás, og forðast þar með aðra leita fyrir lengi orð.
- 8-slíðna SWAR SwissTable sameindað forristartré (`FusedTrie`): Einstakrarætur, 2/3-litnings rætur og tvíastig orðabókaforsniðingar eru sameindar í sömu stöðugu núllafritunarbyggingu, og staðfestar með fastum slíðahópskjönnum viðhleðslu, sem forðar heitarleiðar segmentun og deilingarkostnað. Heitar svæðis BMP kínversk stafir eru beint einni stigi skilgreindir í 14-bita þétta staf ID með beinni vísun í rað; 4-býta einstakraræturtafla er stöðug í L1 vistum; dýpi ≥ 2 framhaldslíðar nota 8-slíðar `u64` genguslaðra SWAR 7-bita merkja samhliða samanburð á hverjum hópi, um það bil 95% ótrafa leita stöðvast eftir að lesa einræðingsstýringarbýta án þess að hafa samband við aðal slíðutöflu; innri hnútar beru auk 20-bita Búlómsín fyrir barnhnúta og 2-bita orðatala sterkt/mjúkt stigbita, ásamt 4-stafa framundan hugbúnaðarprefetch til að hulra minnisskiptingartíma.
- SIMD setningarmarka skoðun og tölustafaflokksfræðileg skiptun: Skjöl án japónsku notar `fearless_simd` `u8x16` heildarskjaldagreiðingu til að hlaupa yfir setningaskiptingu, CJK stafsetning og fullbreidd stafir með bilfaðra hraðskipti til að forðast Unicode hæga borðsskiptun; skjöl með japónsku með japónsku og 515 háðir kínversk/japónsk stafir (`O(1)` safnslu `[u64; 328]` bitamynstri) sjálfvirkur ákvörðun um kínverskt, japónskt eða blandað setningarskiptun.
- Samstillt núllkostnað trait hugtaka: `Cut` samstillir `MCUT`, `Cutter`, `PlcSegmenter` inngang, `LangCut` og `LangPack` í gegnum safnslu almennu keðju `LangChain<L, E>` (eða keppir/`Vec`) víðar ný tungumál, núllstærð staðsetning `NoLang::IS_EMPTY` eyðir óþarflega greiningu við safnsleðu.
- `.mcut` og `.mdict` tvíundarkerfi: `.mcut` (80 bæna skráarhaus með 30 bæna tvöflokk lóðaskrá leysi + tegundaborð + `FusedTrie`) og `.mdict` (32 bæna skráarhaus + blandað tölustafaflokkur merki + Daciuk lágmark hringlaust FST) með öllum með boðunum, hlöðunar tímamarka gátun og `ihash::hash32` skilmála, eftir skilmála getur beint án afritunar vísun.

## Afrumskráning og fyrirframbyggðar lóðaskrár

Forsköpuðu lýskurnar halda áfram að endurnýjast og eru nýjarra en hefðbundin stöðug orðabók: fyrir `Ultra-FineWeb-zh`, `FineWeb-2` og Universal Dependencies grunnútgáfu er einnig tengt [Bluesky](https://bsky.network/) raunverulegum samfélaganetum með rauntíma varkrönunum, þannig að samtímis ný orð eins og `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` skiptist nákvæmlega strax frá upphafi.

Fullt safn, vefskafar og þjálfunarverkfæri eru sjálfstæðlega geymd á [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- PageRank-hunsað safn samfélagsútgáfa (`mcut_train crawl`): Samanlagt beinstraumur og efni-grundvöllur byggir fjölmenninga fylgslugraf, síðan eru virkir aðilar valdir með efni-skynsamri Personalized PageRank (sjálfgefið `min_follower = 10`, einfeldsk og tverboðin kínverskt án hámarks – allt er safnað), sígaðir lágmarkið og fylgslugerðir, síðan skráð eftir `data/{zh,zh-TW,ja,th}` tungumálaskilum með einn [NestedText](https://nestedtext.org/) (`.nt`) skrá per aðila; áður en skráð er er sjálfkraft þröskuldar úr upprunalegum færslum og SimHash á einum höfund, og styður stöðugri innlöguppfæringu samkvæmt `last_rkey`.
- Skilgreiningartjald endurtekninga sía (`mcut_train dedup`): notar 64 stafa Charikar SimHash og 5 hluta LSH (Haming fjarlægð ekki yfir 4 greint sem líkt) milli færsla endurtekninga sía og skilgreining sjálfstæða setna, samhliða útgáfa safnsstraums með höfundamerkum til að mæla milli-höfunda dreifingu.
- Tvístreymi óeftirlitsgagns nýorðar vinnsla (`mcut_train mine`): sameinar fjölshard vefsafn og félagslegt fjölrithöfunda safnsstraum, notar Min-Split samtengingarupplýsingar (PMI), vinstri-hægri greinirópplýsing ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), nálægni fjölda ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) og C-value undirstreytanlegt hlutfall endurgerð til að finna nýorð, og síað í gegnum `filter/*.txt` og handvirk orðabók athugun til að fjarlægja brot og hávaða.
- AutoPhrase orðflokkur mörk + orðstigi MDL EM sjálfsvistun (`mcut_train em-segment`): byggir á [AutoPhrase](https://arxiv.org/abs/1702.04457) og Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), felur aðeins háþróunar samhengs nýorð sem líkja undir orðflokk mörk og orðstigi MDL þjöppunarávinnsu próf inn í orðabók, framkvæmir 3 umferðir EM Viterbi endurskilbreyting og samsetning við raunveruleg hefðbundið kínverskt félagslegt nýorð með OpenCC (`s2twp`/`s2hk`) til að myna tveggja stiga kjarna/utstækka orðabók.
- L1-L2 línuleg SVM og áhrifa klipping (`mcut_train train`): hornfallshraði lausn L1 reglugerð L2-tap línuleg SVM, tíðniþungið áhrifa $\sum |w| \cdot \sqrt{f}$ velur há ávinns n-stafir og skvarðar sem `.mcut`.

Þegar nauðsynlegt er að endurtekjast nýjasta félagslegt safn og endurþjálfa til að uppfæra orðabækur, framkvæmið eftirfarandi skref:

```bash
# 1. Klóna sjálfstætt safn og þjálfunarvæðir
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. PageRank vaxt inn söfnun nýjasta Bluesky safn á data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Skilgreiningartjald endurtekninga sía, tvístreymi nýorðar vinnsla, EM endurskilbreyting og endurþjálfun 6 stiga mæla á mcut_dict
./script/train_all.sh

# 4. Athuga ný OOV orðabók og gamlal/nýjar skilbreytingu samanburður (bæta hávaðaorð við filter/zh.txt og keyra aftur)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Framkvæma texta orðabók sem zero-copy .mdict tvíteignar orðabók, eða skoða mæla/orðabók tölfræði
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Aflprófunartímar

${ ./bench/detail.md }
