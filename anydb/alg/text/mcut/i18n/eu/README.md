# mcut

Zero-kopia, memoria baxua, fluxu handia; hizkuntza anitz nahasketak (txinat arrautsi, txinat tradizionala, japonera, thai eta abar) onartzen dituen hitz-segmentazio liburutegia, testu-osoko bilaketarako, nabarmen-puntuak kokatzeko eta baliabide mugatutako eszenatokietarako.

Hitz berriei eta hedabide sozialetako hitz unibertsalei ez diezaieke erregela eskuskoik gabe modu naturala zatitu (adib. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). `C++`, `Rust语言`, `GPT-4o模型` bezalako eskriptu-arteko termino teknikoetarako, aurretik eraikitako `.mdict` erabiltzaile-hitztegia erabiliz zuzenean hitz-osoa blokea dezakezu.

Hizkuntza anitz auto-detekzio interfaze bakarra erakusten du: `MCUT` globalka erabili lehenetsita `Cutter::builder()` konfiguragarriarekin batera, guztiek `Cut` zerukostu estatika trait-a inplementatzen dute. Logika nuklearra crate `mcut` hizkuntzaz banatutako aukerako modelo-paketeetan guztiz deskonektatuta (lehenetsita hitz-tegela handia barnean, baina hitz-tegela txikia aukera edo kanpoko muntaia guztia baztertu daiteke); modelo guztiak `&'static [u8]` irakurmen-eko iragurmen-tarteetan beharrezko orrialde-zenbatketa erabiltzen dute, hotz-abioetan zero pila-esleipena, inferentzia hots-zaharrezko stack-ean bide azkarra + `fearless_simd` bektoreizazio-muga determinazioa, egonkortasun-egoeran `cut_each` zero pila-esleipena, liburutegi osoan `#![forbid(unsafe_code)]`.

## Prestazio-ebaluazioa

${ ./bench.md }

## Erabilerak eta segmentazio-moduak

Beheko adibidearen logika [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs) fitxategiarenaren bera da:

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
  // 1. MCUT globalka erabili lehenetsita, modu zehatza, guztizko zatiketa eta bilaketa moduak erakusten
  let text = "Nanjingeko Chang Jiang zubi";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Hizkuntza nahasketak, txinat tradizionala eta ingelesezko/zenbaki/bertsio-zenbaki identifikatzaileak auto-detektatu
  let mixed = "Qdrant-en kodean proba unitarioak, Rust 1.85-ek UTF-8 eta GPT-4o eusten die";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Txinatar tradizionala, japonierako testua eta Rust 1.85 nahastutako bilakaeta motorra";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Zero pila-esleipeneko fluxu-irteera, zuriuneak eta puntuazio bytes-deserriturak gordeta
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, Mundua 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Aurrekonstruitutako .mdict zero-kopiatuko erabiltzaile-dizionarioaren gainidaztea (Rust hizkuntza / GPT-4o modeloa eta bestelako eskuizribu arteko termino espezifikoak onartzen ditu)
  let owned = OwnedUserDict::from_word_li(["Rust hizkuntza", "GPT-4o modeloa"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Gustatzen zait Rust hizkuntza erabiliz GPT-4o modeloa deitzea", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. LangCut bidez hizkuntza berriak konektatu, barneko hizkuntza anitz nahasketako bidea gordeta
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Zero-kopia huts modelo estatistikak ikusi
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Segmentazio-moduak

- `CutMode::Precise`: puntu-muga puntuazioaren arabera pasada bakarreko optimo zatiketa, thai TCC silaba-taldeen babesa eta erabiltzaile-hitztegi muga gogorrak kontuan hartuta.
- `CutMode::Search`: hitz zehatzak oinarritzat hartuta, 2 karaktere baino luzeagoak diren hitzei hitztegi-patroiak dituzten 2/3 karaktereko azpi-hitzak gehitzen zaizkie; hitztegi-patroirik ez duen luzeko unregistered hitzak muga ahulak negatibo-izozta bidez zatita jatorrizko hitza irteera egiten du, bilaketa-motorren inverted index recall hobetzeko.
- `CutMode::Full`: hitztegi guztien aurre-patroia zenbatu (eskriptu-arteko erabiltzaile-hitztegiak barne), hitztegi-patroi analisia egokienez; hitztegi-patroirik ez duen kanadarrak karaktere bakarrean, japonera eskriptu-atal finetan, thai TCC taldetan fallback.

Espazioez bereiz gabeko hizkuntza-familia (koreera, ingelesa, errusiera, arabiera, grezierazko, hebreera, devanagari eta ab.) zehaztasun eta bilaketa modutan modu automaticoan gorde hitz-barneko apostrofoak, jarrabideak, azpikoak eta mila-unitate/puntu-dezial loturak (adib. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), zenbakiak guztiz `TokenKind::Number` moduan markatzen dira.

### Hitz-tegela mailaketa, paketa banaketa eta funtzio-tailaketa

Modelo-pisuen «hizkuntza × tamaina» ardatzera 6 zero-mega `#![no_std]` datu-crateetan banatzen dira, `dep:` zuzenean kontrolatuta behar izan orduan eramateko; gero algoritmo-cratea soilik bertsioa egiterakoan ez du hitztegi-datuak berriro deskargatu behar. Hizkuntza baten handia/txikia funtzioak aldi berean piztuta (adib. `--all-features` edo dependency misturak) gertatzen denean, gehiketa-prioritatea hitz-tegela handiari ematen zaio eta lotzailak kode hilak ezabatzen ditu hitz-tegela txikia:

| Funtzioa / Hitz-tegela paketa | Hitz-tegela / slot tamaina | Jatorrizko tamaina | Konprimatutako deskarga (`gz`) | Gorde ebaluazio `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`，lehenetsia） | 158,000 hitz / 328,032 toku | 4.15 MiB | 2.12 MiB | Sinplizatua `0.9804`（muga `0.9930`）· Tradizionala `0.9591` |
| `mcut_ja`（`ja`，lehenetsia） | 60,000 hitz / 161,960 toku | 2.09 MiB | 1.03 MiB | Japonera `0.9843`（muga `0.9943`） |
| `mcut_th`（`th`，lehenetsia） | 35,000 hitz / 158,360 toku | 1.99 MiB | 1.00 MiB | Thai hizkuntza `0.9214`（muga `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48,000 hitz / 101,360 toku | 1.35 MiB | 0.68 MiB | Sinplizatua `0.9162`（muga `0.9695`）· Tradizionala `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25,000 hitz / 60,328 toku | 0.82 MiB | 0.39 MiB | Japonera `0.9816`（muga `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24,000 hitz / 108,576 toku | 1.37 MiB | 0.68 MiB | Thai hizkuntza `0.9015`（muga `0.9629`） |

- Lehenetsi funtsezkoak: `default = ["global", "lg"]`（globala `MCUT` eta `zh`/`ja`/`th` hitz-zerrenda handiak gaituta, hiru hizkuntza guztira `8.23 MiB` jatorrizkoa / `4.15 MiB` `gz` deskargatzea）.
- Margo-ekoizpen arina: `default-features = false, features = ["global", "sm"]` (hiru hizkuntzako hitz-tegela txikiak guztira `3.54 MiB` jatorrizkoa / `1.76 MiB` `gz` deskarga).
- Hizkuntza bidezko tailaketa eta nahasketak: `zh` bakarrik piztea onartzen da, edo nahasteak adib. `["global", "zh", "ja-sm"]`.
- Kanpoko zero-barne: `default-features = false` guztiz ez du modeloa eta `MCUT` barnean, `Model::from_slice` / `UserDict::from_slice` konbinatuta zuzenean zero-kopia runtime `mmap` tarteak irudikatzen ditu; `Cutter::builder().with_model(model)` bidez hizkuntza bat gainditzen denean, dagokion barneko `.rodata` orrialdea guztiz ez da atsititzen.

## Txinat ohiko esaldien segmentazio-efektuak

Hona `mcut_bench -- --sample` neurgaraiko `MCUT` irteera txinat ohiko ezzegean, tradizional esaldietan eta hizkuntza anitz nahasletan:

| Jatorrizkoa | Precise modua | Search modua |
|---|---|---|
| Nanjingeko Chang Jiang zubi | Nanjing hiria / Chang Jiang zubi | Nanjing / Nanjing hiria / Chang Jiang / zubi / Chang Jiang zubi |
| Ezkonduak eta oraindik ez ezkonduak | ezkontza / ren / eta / oraindik ez / ezkontza / ren | ezkontza / ren / eta / oraindik ez / ezkontza / ren |
| Bizitzaren jatorria ikertu | ikerketa / bizitza / ren / jatorria | ikerketa / bizitza / ren / jatorria |
| Ping-pong enkantsua amaitu da | ping-pong / enkantsua / amaitu da | ping / ping-pong / enkantsua / amaitu da |
| Euri-egunetan bezeroa mantendu, eguna gizona mantentzen du, mantendu ala ez | euri-egun / mantendu / bezeroa / eguna / mantentzen du / ez | euri / euri-egun / euri-egunetan / mantendu / bezeroa / eguna / mantentzen du / ez |
| Industria eta informazio bulegoko emakumezko kargudunak hilero menpeko saokoak igarotzen dituenean bere ahotzaz 24 portuko switcha etab. osagai teknikoak nola instalatuko diren adierazten du | industria / informazioa / bulegoa / karguduna / hilero / igarotzen / menpeko / sakoa / beti / behar du / bere ahotzaz / adierazi / 24 / portu / switcha / etab. / teknikoa / osagaia / ren / instalazioa / lana | industria / informazioa / bulegoa / karguduna / hilero / igarotzen / menpeko / sakoa / beti / behar du / bere ahotzaz / adierazi / 24 / portu / switch / switcha / etab. / teknologia / teknikoa / osagaia / ren / instalazioa / lana |
| Txinako Erreserba Zentroko Bankuak depositu erreserba tasa jaisteari iragarri dio | Txinako Erreserba Zentroko Bankua / iragarri du / jaitsi / depositua / erreserba / tasa | Txina / txindarrak / herria / bankua / txindarra / Txinako Erreserba Zentroko Bankua / iragarri du / jaitsi / depositua / prestaketa / erreserba / tasa |
| Rust 1.85-ek UTF-8, GPT-4o eta v1.20.3 orain arteko errendagarri den testu-osoko bilaketa eusten die | Rust / 1.85 / eusten die / UTF-8 / GPT-4o / eta / v1.20.3 / orain arteko errendagarria / testu-osoa / bilaketa | Rust / 1.85 / eusten die / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / eta / v1.20.3 / v1 / 20 / 3 / errendagarria / orain arteko errendagarria / testu-osoa / bilaketa |
| C++ eta Rust hizkuntzekin bilakaeta motorrak garatzen ditut | ni / erabiliz / C / eta / Rust / hizkuntza / garatzen dut / bilakaeta motorra | ni / erabiliz / C / eta / Rust / hizkuntza / garatzen dut / bilaketa / indexa / motorra / bilakaeta motorra |
| Gaur Nanjingeko Chang Jiang zubira joan naiz. Bihar Tokio-n probak egin ditut. | gaur / joan naiz / Nanjing hiria / Chang Jiang zubi / bihar / -n / Tokio / -n / proba / egin / ditu | gaur / joan naiz / Nanjing / Nanjing hiria / Chang Jiang / zubi / Chang Jiang zubi / bihar / -n / Tokio / -n / prob / a / proba / egin / ditu |
| Txinatar tradizionalen bilakaeta motorra eta artelarien adimenaren datu-base sistema | txinatar tradizionala / bilaketa / motorra / eta / artelarien admena / datu-basea / sistema | txinatar tradizionala / bilaketa / motorra / eta / artelatua / admena / artelarien admena / datua / datu-basea / sistema |
| Taipei hiriko gobernuak altu-bidetasuneko trenbideak eta hizkuntza naturalen kudeaketa teknikoa sustatzen ditu | Taipei hiria / gobernu / sustatzen du / altu-bidetasuneko trenbidea / eta / hizkuntza naturala / kudeaketa / teknikoa | Taipei / Taipei hiria / gobernu / sustatzen du / altu-bidetasuna / trenbidea / altu-bidetasuneko trenbidea / eta / naturala / hizkuntza / hizkuntza naturala / kudeaketa / teknikoa |
| Txinera tradizionala eta japonierako testua eta Rust 1.85 bilaketa motor hibridoa | Txinera / tradizionala / eta / japonierako / testua / eta / Rust / 1.85 / bilaketa / motor / hibridoa | Txinera / tradi / ziona / lara / tradizionala / eta / japonierako / testua / eta / Rust / 1.85 / bilaketa / motor / hibridoa |

Hitz berriak eta gaurko sare sozial hitz hotzak ere erregela askeak gabe modu naturala zatitu ahal dira（adib. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`）. `C++`, `Rust语言`, `GPT-4o模型` bezalako scripten arteko termino espezifikoetarako, aurretik eraikitako `.mdict` erabiltzaile-hitztegia zuzenean hitz osoa blokeatzeko erabil daiteke（goiko ataleko 4. urratsa ikus）.

## Algoritmoak eta diseinua

- Bloke-bektoreiztutako puntu-lineal klasifikazioa (PLC): [Vaporetto](https://arxiv.org/abs/2406.17185) lanetik abiatuta, tokenizazioa karaktere-baber bakoitzeko puntuazio lineal gisa modelatzen da, Viterbi sareta eta pilareko datu-zerrenda dinamikoak guztiz ezabatuz. Bide arruntean, 128 kokapen finkoko stack-zenit jarraitu erabiltzen da, eta [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` aurrera-moalketa bulk-mugak zehazteko; BMP kanjizen laburpenek, stack-minimo bide azkarrean ere, zuzenean 3 byte urratsez deskodatzen dira, aurretik tolestutako `HAN4` mota-ebakera erabiliz, eta `i16` gainbeherik ez dagoela matematikoki frogatuta, aginte bakarreko `wrapping_add` akumuluazioa erabiliz, lan-memoria gehigarria konstantea $O(1)$ izanik. `Search` moduan, puntuazio-fasean `u64`/`u128` bit-maztetan erregistratutako 2/3 karaktereko hiztegi-tokapenak berrerabiltzen dira, hitz luzeen bigarren taula-bilaketa saihestuz.
- 8 kokapeneko SWAR SwissTable fusio aurreoina zuhaitza (`FusedTrie`): karaktere bakarreko pisuak, 2/3-gram pisuak eta bi mailako hiztegiaren aurreoina batzea estatiko zero-kopia egitura berean fusio egiten dira, kargatze-fasean kokapen-talde finkoen zatiekin egiaztatzen delarik, bide beroan segmentazioa eta zatiketa gastua saihestuz. Eremu beroan dauden BMP kanjiak zuzeneko aurkiketa errensua bidez urrats bakarrean 14-bit karaktere-ID kompaktoetara mapatzen dira; 4 byteko karaktere bakarreko pisu-taulak L1 cache-n beti mantentzen dira; sakonera ≥ 2 trantsizio-kokapenek talde bakoitzean 8 kokapeneko `u64` karriturarik gabeko SWAR 7-bit etiketen paralelo konparazioa erabiltzen dute, %95 inguruko inongo emaitzarik ez duten bilaketek karaktere bakarreko kontrol bytea kargatu ostean amaitzen delarik, kokapen-taula nagusia ukitu gabe; nodo barneek, gainera, 20-bit albokodo Bloom iragazia eta 2-bit hiztegi-maila bitak dituzte, aurreko 4 karakterearen software aurreratua bidez memoria-sarrera atzerpena estaltzen delarik.
- SIMD esaldi-muga eskanua eta eskriptu-arteko bidea: kana gabeak dokumentuak `fearless_simd` `u8x16` segmentu osoa azkar determinazioz esaldi-bidezko zatiketa zuzenean saltzen du, CJK puntuazioa eta sinbolo osokoak tartemako bide azkarrak Unicode taula motela buztatzeko; kana dokumentuak kana eta 515 kanada-japonia elkarbaztertuko kanadarrak (`O(1)` konpilazioan `[u64; 328]` bit-map look-up) konbinatuta kanada, japonera edo esaldi-barneko nahaslo bidezko zatiketa bidea auto-determinatzen du.
- Zeru-kostu trait abstrakzioa: `Cut` `MCUT`, `Cutter`, `PlcSegmenter` sarreraak bakartzen ditu, `LangCut` eta `LangPack` konpilazio-aldizteko jeneriko kate `LangChain<L, E>` (edo tarte/`Vec`) bidez hizkuntza berriak hedatzen ditu, zero-tamaina `NoLang::IS_EMPTY` konpilazio-aldizteko gehiegun adar-branchak ezabatzen ditu.
- `.mcut` eta `.mdict` bitar formatuak: `.mcut` (80 bytes fitxategi-burua 30 bytes bilaka-hitztegi pisuak + taula tipuak + `FusedTrie` barne) eta `.mdict` (32 bytes fitxategi-burua + nahaslo sinboloak + Daciuk minimu ziklorik FST) guztiak dute zenbaki magikoa, kargatze-aldiko atze-muga balioztapena eta `ihash::hash32` balioztapen-batura, balioztapenak zehazten denean zero-kopia erreferentzia egon daiteke.

## Offline entrenamendua eta aurretik eraikitako hiztegiak

Aurretik eraikitako hiztegiak jarraian iteratzen du; testuingurua estati hitz-zerrenda tradizionaletan baino azkarrago eguneratzen da: `Ultra-FineWeb-zh`, `FineWeb-2` eta Universal Dependencies oinarrizko testuinguruen gainaz, [Bluesky](https://bsky.network/) sare sozial errealetako hitz hotz erreal-uneak ere konektatuta daude, `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` bezalako gaurko hitz berriak kaxatik ateratakoan zuzen zatitzen direlarik.

Testuinguru osoa, crawler-ak eta entrenamendu tresnak bereizki mantentzen dira [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- PageRank oinarritutako sare sozial testuinguru biltzea（`mcut_train crawl`）: live-isorak eta gaia-haziak konbinatuta, hizkuntza anitzeko jarraipen-erlazio grafia eraikitzen da; gaia-sentsitibo Personalized PageRank bidez kontu aktiboak hautatzen dira（lehenetsia `min_follower = 10`, sinplifiatutako eta tradizional txinazera mugarik gabe, zenbat aurkitzen den hainbat hartzen da）, argitalpen baxuak eta jarraipen-irrintziak iragazi eta gero `data/{zh,zh-TW,ja,th}` hizkuntza-zerrendetan banatuta, pertsona bakoitzeko [NestedText](https://nestedtext.org/)（`.nt`）fitxategi batean gordetzen da; idaztean automatikoki egile bakoitzaren barruan jatorrizko mezuak eta SimHash desberdintzea egiten da eta `last_rkey` ardatzean inkrementalki eguneratzea laguntzen da.
- Semantiko hash bikoizketaren ezabatzea (`mcut_train dedup`): 64 bit Charikar SimHash eta 5 atal LSH (Hamming distantzia 4 baino ez lortzen antzekotasuna) eduki arteko bikoizketaren ezabatzeak eta esaldi independenteen banaketa, autore-identifikazioa duen testuinguru-fluxua sinkronizaz irteera eginez autore arteko banaketa neurtzeko.
- Bi-fluxu euskariko hitz berrien mekatzea (`mcut_train mine`): shard anitz web testuingurua eta hedabide sozioal autore anitz testuinguru-fluxua konbinatuta, Min-Split informazio elkarrekina (PMI), ezker-eskuin atal entropia ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), hurbilketa mota kopurua ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) eta C-balio azpi-kate xurgatze zuzenketa hitz berriak aurkitzeko, `filter/*.txt` eta eskuzko hitz-tegela auditoriaz zutako zatiak eta zarata iragazten.
- AutoPhrase hitz-oinarri muga + hitz-mailako MDL EM auto-zehazmena (`mcut_train em-segment`): [AutoPhrase](https://arxiv.org/abs/1702.04457) eta Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)) inspiratuta, hitz-oinarri muga eta hitz-mailako MDL konpresio irabazi balioztapena gainditzen duten koherentzia handiko hitz berriak soilik hitz-tegelara sartzen dira, 3 bira EM Viterbi berrizatiketa eginez OpenCC (`s2twp`/`s2hk`) eta benetako txinat tradizional hedabide sozioal hitz berriei fusionatuta bilaka-maila nuklekoa/ekstendutako hitz-tegela sortzen.
- L1-L2 lineal SVM eta eragin-mailako tailaketa (`mcut_train train`): koordinatuen jaitsieraren bidez L1 erregulatu L2-galera lineal SVM ebazten da, maiztasun-pisuatu eragin-mailako $\sum |w| \cdot \sqrt{f}$ bidez irabazi handiko n-gramak hautatzen dira eta kuantitatua `.mcut` paketoan biltegiratzen.

Hedabide sozioal testuinguru berrizena ariketa periodikoak eta hiztegi berritzea behar badira, beheko pausoak jarraitu:

```bash
# 1. Testuinguru eta entrenamendu biltegi independentea klonatu
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. PageRank oinarritutako Bluesky testuinguru berrizena handitzean data/{zh,zh-TW,ja,th} bideratu
./script/crawl.sh

# 3. Semantiko hash bikoizketaren ezabatzea, bi-fluxu hitz berrien mekatzea, EM berrizatiketa eta mcut_dict-ra 6 mailako modeloak berritrenatzea
./script/train_all.sh

# 4. OOV hitz-tegela berrien auditoria eta modelo zahar/berritik segmentazio konparaketa (zarata hitzak filter/zh.txt-ra gehitu eta berrabiarazi)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Teksto hiztegi zero-kopia .mdict bitar hiztegi bihurtu, edo modelo/hiztegi estatistikak ikusi
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Prestazio-ebaluazio xehetasunak

${ ./bench/detail.md }
