# mcut

Nullikope, madala mälukasutusega, suure läbilaskevõimega mitmekeelsete segude (lihtsustatud hiina, traditsiooniline hiina, jaapani, thai jt) toetanud sõnakasandik, suunatud täistekstihingele, esiletõstmisele ja ressurssidepiiranguga stsenaariumidele.

Uued sõnad ja kaasaegsed sotsiaalmeedia levinud sõnad jagatakse loomulikult ilma käsitsi loodud reegliteta (nt `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Kirjavahemiste spetsiifiliste valdkondlike terminide nagu `C++`, `Rust语言`, `GPT-4o模型` puhul on võimalik ettevalmistatud `.mdict` kasutajasõnaraamatu abil tervikuna fikseerida.

Avaldatakse ainult ühtne mitmekeelne automaatne tuvastusliides: valmis kasutamiseks globaalne eksemplar `MCUT` ja kuvõimendatav `Cutter::builder()` teostavad mullikuludusega staatilise dispatchi trait `Cut`. Tuumaloogika crate `mcut` on täielikult lahutatud keeltele jagatud valikulike mudelipakkidega (vaikimisi sisseehitatud suur sõnaraamat, võimalik ka väike sõnaraamat või täielik väljaskottimine); kõik mudelid kasutavad `&'static [u8]` ainult-lugemis lõikeid vajadusel lehepuuduse kaardistamisega, külm käivitamine nulli kopaalokatsiooni, jumestamine kasutab puhtalt hiina tähtede pilas kiiret teed + `fearless_simd` vektoriseeritud piiride määramist, staatilises režiimis `cut_each` nulli kopaalokatsiooni, kogu koodibaasis `#![forbid(unsafe_code)]`.

## Sooritusehindamine

${ ./bench.md }

## Kasutamine ja sõnakasandiku režiimid

Järgnev näide järgib sama logikat kui [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Valmis kasutamiseks globaalne eksemplar MCUT demonstreerib täpse, täieliku jagamise ja otsingu režiimi
  let text = "Nanjingi Jangtze sild";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Automaatne tuvastus segatud keeli, traditsioonilist hiina ning inglise/digitaalsete/versiooninumbrite identifikaatoreid
  let mixed = "Qdrant koodi ühikute testimine, Rust 1.85 toetab UTF-8 ja GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Traditsiooniline hiina keel ja jaapani keele test ning Rust 1.85 hübriidsõnaotsingumootor";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Nulli kopaalokatsiooni voolav väljund, säilitades samaaegsult tühimärgi ja punktide baasnihke
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, maailm 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Ettevalmistatud .mdict nullikope kasutajasõnaraamatu katte (toetab kirjavahemisi spetsiifilisi termineid nagu Rust keel / GPT-4o mudel)
  let owned = OwnedUserDict::from_word_li(["Rust keel", "GPT-4o mudel"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Ma meeldin kasutada Rust keelt GPT-4o mudeli kutsumiseks", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Uue keeli lisamine LangCut kaudu, säilitades sisseehitatud mitmekeelset segarootimist
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nanjingi linn!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Nullikope tühja mudeli statistika vaatamine
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Sõnakasandiku režiimid

- `CutMode::Precise`: punktide piiride hinnangu põhjal ühe läbimise optimaalne jagamine, võttes arvesse thai TCC silbeklusteri kaitset ja kasutajasõnaraamatu kõva piire.
- `CutMode::Search`: täpsete sõnade alusel lisatakse sõnadele pikkusega üle 2 tähte sõnaraamatusse tabavate 2/3-tähe alamõnad; sõnaraamatusse mitte tabavate pikkade registreerimata sõnade puhul jagatakse negatiivse lävendiga nõrkade piiridega ja väljastatakse algne sõna, parandades otsimootori pöördindeksi leidevust.
- `CutMode::Full`: loetleb kõik sõnaraamatu esiosa sobitused (sh kirjavahelised kasutajasõnaraamatud), sobib sõnaraamatu tabamiste analüüsiks; sõnaraamatusse mitte tabavate hiina tähtede puhul kasutatakse ühe tähemärki, jaapani puhul peenemaid kirjavahemaid, thai puhul TCC klasteri tagasilangemist.

Tühemärgiga eraldamatute keelekogude (korea, inglise, vene, araabia, kreeka, heebrea, devanagari jt) puhul säilitatakse täpse ja otsingu režiimis automaatselt sõna sees olevad apostroovid, sidumismärgid, alamkriipsud ja tuhandekohad/decimalpunktid (nt `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`); numbrid märgistatakse ühtsed `TokenKind::Number`-ga.

### Sõnaraamatu hierarhia jaotamine ja omaduste kärpimine

Mudeli kaalud on jagatud 6 nullsõltuvusega `#![no_std]` andmekrate'ks vastavalt põhimõttele «keel × suurus»; `dep:` kaudu rangelt uksestatud ja vajadusel sissehaaretab. Edaspidi ainult algoritmi crate'i uuendamisel ei pea sõnaraamatu andmeid uuesti alla laadima. Kui sama keele suur/väike omadus on samal ajal sisse lülitatud (nt `--all-features` või mitme sõltuvuse segamine), eelistatakse liidetavusena suurt sõnaraamatut ja lingija eemaldab surnud koodi abil väikese sõnaraamatu:

| Omadus / sõnaraamatu pakk | Sõnaraamat / sloti suurus | Algne maht | Tihendatud allalaadimine (`gz`) | Säilitatud hindamine `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, vaikimisi） | 158 000 sõna / 328 032 sloti | 4,15 MiB | 2,12 MiB | Lihtsustatud `0.9804` (piir `0.9930`) · Traditsiooniline `0.9591` |
| `mcut_ja`（`ja`, vaikimisi） | 60 000 sõna / 161 960 sloti | 2,09 MiB | 1,03 MiB | Jaapani `0.9843` (piir `0.9943`) |
| `mcut_th`（`th`, vaikimisi） | 35 000 sõna / 158 360 sloti | 1,99 MiB | 1,00 MiB | Thai `0.9214` (piir `0.9703`) |
| `mcut_zh_sm`（`zh-sm`） | 48 000 sõna / 101 360 sloti | 1,35 MiB | 0,68 MiB | Lihtsustatud `0.9162` (piir `0.9695`) · Traditsiooniline `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25 000 sõna / 60 328 sloti | 0,82 MiB | 0,39 MiB | Jaapani `0.9816` (piir `0.9933`) |
| `mcut_th_sm`（`th-sm`） | 24 000 sõna / 108 576 sloti | 1,37 MiB | 0,68 MiB | Thai `0.9015` (piir `0.9629`) |

- Vaikesed omadused: `default = ["global", "lg"]` (aktiveerib globaalse `MCUT`-i ning `zh`/`ja`/`th` suured sõnastikud; kolme keele kokku `8,23 MiB` originaal / `4,15 MiB` `gz` allalaadimine).
- Kerge äärmine kuvalu: `default-features = false, features = ["global", "sm"]` (kolme keele väike sõnaraamat kokku `3.54 MiB` originaal / `1.76 MiB` `gz` allalaadimine).
- Keeltele kärpimine ja segamine: toetab üksikult `zh` lubamist või segamist nagu `["global", "zh", "ja-sm"]`.
- Väline null sisseehitus: `default-features = false` ei sisseehita ühtegi mudelit ega `MCUT`-i, koos `Model::from_slice` / `UserDict::from_slice`-ga otse nullikope kaardistamisega ajajooksul `mmap` lõike; `Cutter::builder().with_model(model)` kaudu mingi keele katmisel ei juurdepääseta vastavat sisseehitatud `.rodata` lehte.

## Tüüpiliste hiina lausete sõnakasandiku mõju

Järgnev on `mcut_bench -- --sample` mõõdetud `MCUT` tüüpiliste hiina ambivalentsete lausete, traditsiooniliste lausete ja mitmekeelsete segalausete väljund:

| Algne | Precise režiim | Search režiim |
|---|---|---|
| Nanjingi Jangtze sild | Nanjingi linn / Jangtze sild | Nanjing / Nanjingi linn / Jangtze / sild / Jangtze sild |
| Abielus ja abielutud | Abielus / -d / ja / veel mitte / abielus / -d | Abielus / -d / ja / veel mitte / abielus / -d |
| Elu alguse uuring | Uuring / elu / -d / algus | Uuring / elu / -d / algus |
| Lauapesa oksjon on lõpule saanud | Lauapesa / oksjon / lõpule / saanud | Ping / lauapesa / oksjon / lõpule / saanud |
| Vihmased päevad hoiavad külalisi, päev hoiab inimesi või ei | Vihmased päevad / hoiab / külalisi / päev / hoiab inimesi / ei hoia | Vihm / vihma / vihmased päevad / hoiab / külalisi / päev / hoiab inimesi / ei hoia |
| Tööstuse ja IT ministeeriumi naiskandja iga kuu alluvates osakondades isiklikult 24 lülitit ning muid tehnilisi komponente paigaldamise korraldab | tööstus / IT / naine / kandja / iga kuu / läbib / alluv / osakond / kõik / peab / isiklikult / käib läbi / 24 / lülitit / jms / tehniline / komponent / -d / paigaldamine / töö | tööstus / IT / naine / kandja / iga kuu / läbib / alluv / osakond / kõik / peab / isiklikult / käib läbi / 24 / lülitid / lülitus / jms / tehnika / tehniline / komponent / -d / paigaldamine / töö |
| Hiina Rahva Pank teatab depositoreservimäära alandamisest | Hiina Rahva Pank / teatab / alandab / depoti / reserv / määr | Hiina / hiinlane / rahvas / pank / hiinlane / Hiina Rahva Pank / teatab / alandab / depoti / reserv / reserv / määr |
| Rust 1.85 toetab UTF-8, GPT-4o ja v1.20.3 kõrge jõudlusega täistekst otsingut | Rust / 1.85 / toetab / UTF-8 / GPT-4o / ja / v1.20.3 / kõrge jõudlusega / täistekst / otsing | Rust / 1.85 / toetab / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / ja / v1.20.3 / v1 / 20 / 3 / jõudlus / kõrge jõudlusega / täistekst / otsing |
| Ma arendan C++ ja Rust keeles otsingumootorit | Ma / kasutan / C / ja / Rust / keel / arendan / otsingumootorit | Ma / kasutan / C / ja / Rust / keel / arendan / otsing / indeksi / mootor / otsingumootor |
| Täna lähen Nanjinge Yangtse jõe silda. Home teeme Tokyos testi. | Täna / lähen / Nanjinge / Yangtse / jõe / silda / Home / teeme / Tokyos / testi | Tä / na / lä / hen / Nan / jing / e / Yang / tse / joe / sild / a / Ho / me / te / eme / Toku / yos / test / i |
| Traditsioonilise hiina keele otsingumootor ja tehisintellekti andmebaasisüsteem | Traditsiooniline / hiina keel / otsing / mootor / ja / tehisintellekt / andmebaas / süsteem | Traditsiooniline / hiina keel / otsing / mootor / ja / tehis / intellekt / tehisintellekt / andme / andmebaas / süsteem |
| Taipei linnavalitsus arendab kiirraudteed ja loomuliku keele töötlemise tehnoloogia | Taipei / Taipei linn / valitsus / arendab / kiirraudtee / ja / loomulik keel / töötlemine / tehnoloogia | Taipei / Taipei linn / valitsus / arendab / kiir / raudtee / kiirraudtee / ja / loomulik / keel / loomulik keel / töötlemine / tehnoloogia |
| Traditsioonilise kiina keele, jaapanikeelse testi ja Rust 1.85 segaotsingumootor | traditsiooniline / kiina / ja / Jaapani / keel / test / ning / Rust / 1.85 / sega- / otsing / mootor | traditsiooniline / kiina / ja / Jaapani / keel / tes / to / test / ning / Rust / 1.85 / sega- / otsing / mootor |

Uued sõnad ja kaasaegsed sotsiaalmeedia levinud sõnad jagunevad samamoodi loomulikult ilma käsitsi loodud reegliteta (nt `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Valdkonna spetsiifiliste mitmiskeelsete sõnade nagu `C++`, `Rust语言`, `GPT-4o模型` korral võimaldab eelnevalt koostatud `.mdict` kasutajasõnastik täissõnu otse kindlaks määrata (vt eelmise jaotise 4. samm).

## Algoritm ja disain

- Blokkvektoriseeritud punktvise lineaarne klassifikaator (PLC): [Vaporetto](https://arxiv.org/abs/2406.17185)lt on laenatud tokeniseerimise modelleerimine lineaarse punktkskorina iga märgi vahel, kaotades täielikult Viterbi võrgu ja dünaamilised pilaarrendi massiivid. Tava tee kasutab fikseeritud 128 sloti järjestikust pilaarpuhvrit ja [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` prefiksikärpimist massilise piiride määramiseks; puhtad BMP hiina märkide lühilausead langevad veelgi lihtsamale pilaarkiiresse, dekodeeritakse otse 3-baidise sammuga, eelnevalt kokku pandud `HAN4` tüübi nihkega ning matemaatiliselt tõestatud `i16` ületuse puudumisel kasutatakse ühekorralist `wrapping_add` akkumuleerimist, lisatöömälu on konstantne $O(1)$. `Search` režiim taaskasutab skoorimise faasis `u64`/`u128` bitimaskidesse salvestatud 2/3 tähedikuusari täpseid kohtumisi, vältides pikaste sõnade teist korda tabelipäringut.
- 8 sloti SWAR SwissTable sulandatud prefikspuu (`FusedTrie`): ühendab üksikmärke kaalud, 2/3-grammi kaalud ja kahe taseme diksionäär prefiksi sobitamise sama statiilse nullikopeerimise struktuuri, kontrollides laadimisperioodil fikseeritud slotgruppide lõikudega, vältides kuumtõe segmenteerimist ja jagamise kulusid. Kuumtõe BMP hiina märgid kaardistatakse otseindikaatorimassiiviga ühe sammuga 14-biitse kompaktsete märgi ID-ni; 4-baidised üksikmärke kaalutabelid elavad püsivalt L1-mälu; sügavuse ≥ 2 ülemineku-jaotised kasutavad igas 8 slotti grupis `u64` kandeta SWAR 7-biitsed sildid paralleelse võrdluseks, ligikaudu 95% mittetäpsetest päritlustest lõpetatakse ühe märki juhtbaidi laadimisel, puudutamata pea-slot-tabeli; sisemised sõlmed sisaldavad lisaks 20-biitset alamsõlme Bloomi filtrit ja 2-biitset diksionäär'i tugevuse taseme biti, koos 4-sõnalise etteantud tarkvaraprefetcheerimisega, maskeerides mälupäringute latentsust.
- SIMD lausepiiride skannimine ja kirjavaheline rootimine: kana-ta dokumentide puhul `fearless_simd` `u8x16` kogu lõigu kiire määramine suunab otse lausepika jagamise ümber; CJK punktiräbid ja täistähemärgid liiguvad intervallide kiirteel Unicode aeglase laua otsingule ümber; kana-sisaldavad dokumendid kasutavad kana koos 515 omavahel välistava hiina-japani tähemärgiga (`O(1)` kompileerimisaeg `[u64; 328]` bitimapide laud) automaatseks hiina, jaapani või lausepika segajagamise rootimiseks.
- Ühtne mullikuludusega trait abstraktsioon: `Cut` ühendab `MCUT`, `Cutter`, `PlcSegmenter` sisendid; `LangCut` ja `LangPack` laiendavad uued keeli kompileerimisaegse genootilise ahela `LangChain<L, E>` (või lõik/`Vec`) kaudu, null suurusega tühisemav `NoLang::IS_EMPTY` eemaldab kompileerimisaegsel üleliigsed harud.
- ``.mcut`` ja ``.mdict`` binäärvormingud: ``.mcut`` (80-baasiline failipea sisaldab 30-baasilist kahetasandilist sõnaraamatu kaalu + tüübitabelit + ``FusedTrie``) ja ``.mdict`` (32-baasiline failipea + segakirjame märgistused + Daciuk minimaalne tsükliline FST) kannavad mõlemad maagiaruude, laadimisperioodi piiriületuse kontrolli ja ``ihash::hash32`` kontrollsumma; kontrolli läbimisel on võimalik nullikope viidete.

## Offline koolitamine ja ettevalmistatud sõnaraamatud

Eelnevalt koostatud sõnastik uuendatakse pidevalt – korpus on traditsioonilistest staatilistest sõnaraamatutest oluliselt värskem: peale `Ultra-FineWeb-zh`, `FineWeb-2` ja Universal Dependencies baaskorpusi on lisatud ka [Bluesky](https://bsky.network/) sotsiaalvõrgustiku reaajaliste levinud sõnade voog, mis võimaldab kaasaegseid uusi sõnu nagu `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` valmisolekus täpselt jagada.

Korrekt korpus, crawler' ja koolitustööriistad on sõltumatult majutatud [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- PageRank-ile põhinev sotsiaalne korpuskogu (`mcut_train crawl`): otsepõhiste voogude ja teemaliseeminate ühendusel ehitatakse mitmiskeelne jälgimise graaf, mille kaudu valitakse teemasõbraliku Personalized PageRank abil aktiivsed kontod (vaikimisi `min_follower = 10`; lihtsustatud ja traditsioonilise hiina keele puhul on jälgijate hulgale üleminek piiramatu – kogutakse nii palju, kui võimalik). Madala postitusaktiivsusega ja jälgijate kunstlikult kogujate kontode filtreerimise järel salvestatakse keele kaupa `data/{zh,zh-TW,ja,th}` kaustades iga kasutaja kohta eraldi [NestedText](https://nestedtext.org/) (`.nt`) failina. Kirjutamise ajal teostatakse automaatselt ühe autori postituste ja SimHash kaudu dubleerimise kõrvaldamine ning toetatakse `last_rkey` alusel katkestuspunktist jätkuvat järkjärgulist uuendamist.
- Semaatiline ritsumine duplikaatide eemaldamine (`mcut_train dedup`): 64-bitine Charikar SimHash ja 5-segmendi LSH (Hammingi kaugus ≤ 4 määrab sarnasuse) postituste vaheline duplikaatide eemaldamine ja iseseisvate lausekakkude eraldamine, samaaegselt autori märgistusega korpusvoo väljund autoritevahelise jaotuse mõõtmiseks.
- Kahevoolu järelevalveta uute sõnade kaevandamine (`mcut_train mine`): mitme shardi veebikorpus ja sotsiaalne mitme-autori korpusvoo sulatamine, Min-Split vastastikune informatsioon (PMI), vasak-ja paremharu entropia ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), naabrite liigi arv ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) ja C-value alamjõngu neelamise parandamine uute sõnade avamiseks, filtreerimine tükeldiste ja müra jaoks `filter/*.txt` ja käsitsi sõnaraamatu auditi kaudu.
- AutoPhrase sõnaliigi piir + sõnatase MDL EM ise destillatsioon (`mcut_train em-segment`): [AutoPhrase](https://arxiv.org/abs/1702.04457) ja Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)) näidisel lisatakse sõnaraamatu ainult kõrge kooseluvõimega uued sõnad, kes läbivad sõnaliigi piiride ja sõnatase MDL kompressiooni kasu testimise; teostatakse 3 vooru EM Viterbi uuesti jagamist ja integreeritakse reaalse traditsioonilise hiina sotsiaalmeedia uute sõnadega OpenCC (`s2twp`/`s2hk`) kaudu, genereerides kahetasandilise tuum/laienes sõnaraamatu.
- L1-L2 lineaarne SVM ja mõju kärpimine (`mcut_train train`): koordinaatide langusega L1-regulariseeritud L2-kadu lineaarse SVM lahendamine, sagedusekaalutlusega mõju $\sum |w| \cdot \sqrt{f}$ kaudu kõrge kasu n-grammide sõelumine ja kvantseerimine/pakkimine `.mcut`-iks.

Kui on vaja perioodiliselt viimaseid sotsiaalkorpusuid krapida ja sõnaraamatut uuesti koolitada, järgige alloolevat järjekorda:

```bash
# 1. Klooneerige sõltumatu korpus ja koolituse repoo
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. PageRank põhine inkrementaalne viimase Bluesky korpusu krapimine asukohta data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semaatiline ritsumine duplikaatide eemaldamine, kahevoolu uute sõnade kaevandamine, EM uuesti jagamine ja 6-taseme mudelite uuesti koolitamine mcut_dict'isse
./script/train_all.sh

# 4. Auditeerige uued OOV sõnaraamatud ja võrdlege vana/uue mudeli jagamist (lihtsalt lisage müra sõnad filter/zh.txt-ile ja jooksutage uuesti)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Kompileerige tekstisõnaraamat nullikope .mdict binäärsõnaraamatuks või vaadake mudeli/sõnaraamatu statistikat
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Sooritusehindamise üksikasjad

${ ./bench/detail.md }
