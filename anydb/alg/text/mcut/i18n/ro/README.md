# mcut

Bibliotecă de segmentare cu copiere zero, memorie redusă și debit ridicat, cu suport pentru amestec multilingv (chineză simplificată, chineză tradițională, japoneză, thailandeză etc.), destinată căutării full-text, evidențierii și localizării, precum și scenariilor cu resurse limitate.

Cuvintele noi și termenii la modă din social media contemporană pot fi segmentați în mod natural fără reguli manuale (de ex. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Pentru termeni de domeniu trans-script precum `C++`, `Rust语言`, `GPT-4o模型`, se poate bloca întregul cuvânt direct printr-un dicționar de utilizator preconstruit `.mdict`.

Expune doar o interfață unificată de recunoaștere automată multilimbă: instanța globală gata de utilizare `MCUT` și constructorul configurabil `Cutter::builder()` implementează ambele trăsătura cu distribuire statică cu cost zero `Cut`. Crate-ul de logică centrală `mcut` este complet decuplat de pachetele de modele opționale împărțite pe limbi (implicit se încorporează vocabularul mare, se poate alege și vocabularul mic sau eliminarea completă cu montare externă); toate modelele se mapază prin felii de octeți `&'static [u8]` doar pentru citire cu mapare de pagini la cerere, pornire rece cu zero alocări de stivă, inferența folosește calea rapidă pe stivă pentru caractere chineze pure + determinarea vectorizată a granițelor prin `fearless_simd`, `cut_each` în regim staționar cu zero alocări de stivă, întreaga bibliotecă are `#![forbid(unsafe_code)]`.

## Evaluare performanță

${ ./bench.md }

## Utilizare și moduri de tokenizare

Exemplul de mai jos are aceeași logică ca [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Instanța globală MCUT gata de utilizare demonstrează modurile preciz, tokenizare completă și căutare
  let text = "Podul Yangtze din orașul Nanjing";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Recunoaștere automată a limbilor amestecate, chineză tradițională și identifiatori englezi/numere/versiuni
  let mixed = "Test unitar cu codul Qdrant, Rust 1.85 suportă UTF-8 și GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Motor de căutare mixt în chineză tradițională, japoneză și Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Ieșire în flux cu zero alocări de stivă, păstrând deplasările de octeți ale spațiilor și punctuației
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, Lumea 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Suprascriere a dicționarului de utilizator .mdict preconstruit, zero-copiere (suportă termeni specializați trans-script precum limbaj Rust / model GPT-4o)
  let owned = OwnedUserDict::from_word_li(["limba Rust", "modelul GPT-4o"]).expect("lexicon de utilizator valid");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Îmi place să folosesc limba Rust pentru a apela modelul GPT-4o", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Integrare limbă nouă prin LangCut, menținând rutarea încorporată a limbilor amestecate
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ orașul Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Vizualizarea statisticilor modelului gol cu zero-copy
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Moduri de tokenizare

- `CutMode::Precise`: tokenizare optimă într-o singură trecere pe baza scorurilor de graniță punctuale, cu protejarea grămidelor silabice TCC pentru thai și granițele rigide ale lexiconului de utilizator.
- `CutMode::Search`: pe lângă cuvintele precise, completează subcuvinte de 2/3 caractere din corespondențele lexiconului pentru cuvinte cu lungime mai mare de 2 caractere; cuvintele lungi neînregistrate care nu au subcuvinte din lexicon se descompun pe granițe slabe prin prag negativ și se emit cuvintele originale, îmbunătățind recuperarea inversă a motorului de căutare.
- `CutMode::Full`: enumeră toate potrivirile de prefix din lexicon (inclusiv lexiconul de utilizator transcripț), potrivit pentru analiza corespondențelor din lexicon; caractele chineze fără corespondență în lexicon se retrag pe caractere individuale, japoneza pe segmente de script fin, thai pe grămadă TCC.

Familile de limbi fără separare prin spații (coreeană, engleză, rusă, arabă, greacă, ebraică, devanagari etc.) păstrează automat în modurile preciz și căutare cratima, linia de pauză, linia de subliniere și conectoarele de mii/zecimale din interiorul cuvintelor (ex. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), numerele fiind marcate uniform ca `TokenKind::Number`.

### Împărțire ierarhică a pachetelor de vocabular și decupare trăsături

Greutățile modelelor sunt împărțite pe „limbă × scară" în 6 crate de date `#![no_std]` fără dependențe, extrase la cerere prin control strict `dep:`; la viitoarele upgrade-uri ale crate-ului de algoritm nu se descarcă din nou datele de lexicon. Când trăsăturile mare/mic pentru aceeași limbă sunt activate simultan (de ex. `--all-features` sau amestecul mai multor dependențe), vocabularul mare este prioritar aditiv iar vocabularul mic este eliminat prin eliminarea codului mort de legătură:

| Trăsătură / pachet de vocabular | Vocabular / dimensiune sloturi | Dimensiune originală | Descărcare comprimată (`gz`) | `word_F1` evaluat reținut |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, implicit） | 158.000 de cuvinte / 328.032 de sloturi | 4,15 MiB | 2,12 MiB | simplificat `0.9804` (granițe `0.9930`) · tradițional `0.9591` |
| `mcut_ja`（`ja`, implicit） | 60.000 de cuvinte / 161.960 de sloturi | 2,09 MiB | 1,03 MiB | japoneză `0.9843` (granițe `0.9943`) |
| `mcut_th`（`th`, implicit） | 35.000 de cuvinte / 158.360 de sloturi | 1,99 MiB | 1,00 MiB | thai `0.9214` (granițe `0.9703`) |
| `mcut_zh_sm`（`zh-sm`） | 48.000 de cuvinte / 101.360 de sloturi | 1,35 MiB | 0,68 MiB | simplificat `0.9162` (granițe `0.9695`) · tradițional `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25.000 de cuvinte / 60.328 de sloturi | 0,82 MiB | 0,39 MiB | japoneză `0.9816` (granițe `0.9933`) |
| `mcut_th_sm`（`th-sm`） | 24.000 de cuvinte / 108.576 de sloturi | 1,37 MiB | 0,68 MiB | thai `0.9015` (granițe `0.9629`) |

- Trăsătură implicită: `default = ["global", "lg"]` (activează `MCUT` global și listele mari de cuvinte `zh`/`ja`/`th`; cele trei limbi însumate: `8,23 MiB` brut / `4,15 MiB` descărcare `gz`).
- Build edge ușor: `default-features = false, features = ["global", "sm"]` (vocabularele mici pentru cele trei limbi totalizează `3.54 MiB` brut / `1.76 MiB` descărcare `gz`).
- Reducere și amestecare pe limbă: suportă activarea individuală `zh` sau amestecuri de tipul `["global", "zh", "ja-sm"]`.
- Zero încorporare externă: `default-features = false` nu încorporează deloc modele și `MCUT`, combinat cu `Model::from_slice` / `UserDict::from_slice` pentru mapare directă zero-copy a felii `mmap` la timpul de rulare; la suprascrierea unei limbi prin `Cutter::builder().with_model(model)`, pagina de `.rodata` încorporată corespunzătoare nu este accesată deloc.

## Rezultate de tokenizare pentru propoziții chineze obișnuite

Următoarele sunt ieșirile măsurate cu `mcut_bench -- --sample` pentru `MCUT` pe propoziții chineze ambigue obișnuite, propoziții tradiționale și propoziții cu mai multe limbi alternate:

| Original | Mod Precise | Mod Search |
|---|---|---|
| Podul Yangtze din orașul Nanjing | orașul_Nanjing / Podul_Yangtze | Nanjing / orașul_Nanjing / Yangtze / pod_mare / Podul_Yangtze |
| căsătoritul și încă necăsătoritul | căsătorit / de / și / încă / necăsătorit / de | căsătorit / de / și / încă / necăsătorit / de |
| Studiul originii vieții | studiu / viață / al / origine | studiu / viață / al / origine |
| Licitația de mingi de ping-pong s-a încheiat | ping_pong / licitație / încheiat | ping / ping_pong / licitație / încheiat |
| Zi ploios, ține oaspeții? Ziua ține oamenii? Nu ține? | zi_ploios / ține / oaspete / zi / ține_om / nu_ține | ploaie / zi_ploios / zi_ploios / ține / oaspete / zi / ține_om / nu_ține |
| Oficialul MIIT vizitează lunar secțiile subordonate și dictează personal lucrarea de instalare a 24 de commutatoare și alte componente tehnice | MIIT / ofițer / șef / lunar / trece_prin / subordonat / secție / toate / trebuie / personal / dictează / 24 / unitate / commutator / etc / tehnic / component / al / instalare / lucrare | MIIT / ofițer / șef / lunar / trece_prin / subordonat / secție / toate / trebuie / personal / dictează / 24 / unitate / comută / commutator / etc / tehnic / tehnic / component / al / instalare / lucrare |
| Bancă Populară a Chinei anunță reducerea ratei de rezerve obligatorii | Bancă Populară a Chinei / anunță / reduce / depozite / rezerve / rată | Chină / chinez / popor / bancă / chinez / Bancă Populară a Chinei / anunță / reduce / depozite / pregătire / rezerve / rată |
| Rust 1.85 suportă UTF-8, GPT-4o și v1.20.3 pentru căutare full-text de performanță ridicată | Rust / 1.85 / suportă / UTF-8 / GPT-4o / și / v1.20.3 / performanță ridicată / full-text / căutare | Rust / 1.85 / suportă / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / și / v1.20.3 / v1 / 20 / 3 / performanță / performanță ridicată / full-text / căutare |
| Dezvolt un motor de căutare în C++ și Rust | eu / folosesc / C / și / Rust / limbă / dezvoltare / motor_căutare | eu / folosesc / C / și / Rust / limbă / dezvoltare / căutare / index / motor / motor_căutare |
| Astăzi merg la Podul Yangtze din Nanjing. Mâine voi testa la Tokyo. | astăzi / merg / orașul_Nanjing / Podul_Yangtze / mâine / part / Tokyo / part / test / face / part_polit | astăzi / merg / Nanjing / orașul_Nanjing / Yangtze / pod_mare / Podul_Yangtze / mâine / part / Tokyo / part / tes / to / test / face / part_polit |
| Motor de căutare în chineză tradițională și sistem de bază de date cu inteligență artificială | chineză_tradițională / motor_căutare / inteligență_artificială / bază_date / sistem | chineză_tradițională / motor_căutare / inteligență / artificială / inteligență_artificială / date / bază_date / sistem |
| Guvernul orașului Taipei promovează calea ferată de mare viteză și tehnologia de procesare a limbajului natural | Taipei / guvern / promovează / calea_ferată_MV / și / limbaj_natural / procesare / tehnologie | Taipei / Taipei / guvern / promovează / mare_viteză / căi_ferate / calea_ferată_MV / și / natural / limbaj / limbaj_natural / procesare / tehnologie |
| Căutare hibridă chineză tradițională, test japonez și Rust 1.85 | tradițională / chineză / și / japonez / ă / テスト / și / Rust / 1.85 / hibrid / căutare / motor | tradițională / chineză / și / japonez / ă / テス / スト / テスト / și / Rust / 1.85 / hibrid / căutare / motor |

Cuvintele noi și termenii virați din rețelele sociale de azi se segmentează tot fără reguli manuale (ex.: `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草ai班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Pentru termenii de specialitate interscripționali precum `C++`, `Rust语言`, `GPT-4o模型`, fixarea pe cuvântul întreg se poate face direct prin dicționarul de utilizator `.mdict` preconstruit (a se vedea pasul 4 din secțiunea anterioară).

## Algoritm și design

- Clasificare liniară punctuală bloc-vectorealizată (PLC): inspirat din [Vaporetto](https://arxiv.org/abs/2406.17185), modelizează tokenizarea ca scorare liniară la fiecare gap între caractere, eliminând complet graful Viterbi și array-urile dinamice de heap. Calea normală utilizează un buffer de stivă continuu cu 128 de sloturi fixe și [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` pentru determinarea în lot a granițelor prin tăiere de prefix; frazele scurte doar cu caractere CJK din BMP intră într-o cale rapidă de stivă minimală, cu decodare directă pe pași de 3 octeți, pliere preliminară a bias-ului de tip `HAN4` și acumulare printr-o singură instrucțiune `wrapping_add`, sub premissa demonstrată matematic că nu apare overflow la `i16`, cu memorie de lucru suplimentară constantă $O(1)$. Modul `Search` reutilizează rezultatele de potrivire din dicționar pentru 2/3 grafieme, înregistrate în măști de biți `u64`/`u128` în faza de scorare, eliminând a doua căutare în tabel pentru cuvintele lungi.
- Punct de preîntâlnire cu prefix pe 8 sloturi SWAR SwissTable (`FusedTrie`): fuzionează ponderile pentru un caracter, ponderile 2/3-gram și potrivirea cu prefix din dicționarul pe două niveluri într-o structură statică unică de zero-copy, cu validare prin felii pe grupuri de sloturi fixe în perioada de încărcare, evitând costurile de segmentare și diviziune pe calea fierbinte. Caracterele CJK BMP din zona fierbinte sunt mapate într-un pas prin array direct pe un ID compact de 14 biți; tabela de ponderi pentru un caracter de 4 octeți rezidă permanent în cache-ul L1; sloturile de tranziție de adâncime ≥ 2 utilizează comparare concurentă de etichete SWAR de 7 biți fără carry pe `u64`, cu 8 sloturi pe grup, iar aproximativ 95% din interogările nepotrivite se termină după încărcarea octetului de control al caracterului unic, fără a atinge tabela principală de sloturi; nodurile interne conțin, de asemenea, un filtru Bloom de 20 biți pentru copacii copii și un câmp de 2 biți pentru nivelul de putere al lexemelor, combinate cu prefetch software cu 4 caractere în avans pentru a masca latența de acces în memorie.
- Scanare vectorizată a granițelor de propoziție și rutare transcripțională: documentele fără kana sunt determinate rapid pe segment complet prin `fearless_simd` `u8x16`, ocolind segmentarea pe propoziții; punctuația CJK și simbolurile fullwidth ocolesc căutarea în tabelele lente Unicode prin calea rapidă de intervale; documentele cu kana combină kana cu 515 caractere chineze mutu-exclusiviste CN-JP (tabel de biți la compilare `[u64; 328]` cu complexitate `O(1)`) pentru a determina automat rutarea segmentelor de tokenizare mixtă în propoziție pentru chineză, japoneză sau amestec.
- Abstracție unificată de trăsătură cu cost zero: `Cut` unifică intrările `MCUT`, `Cutter`, `PlcSegmenter`, iar `LangCut` și `LangPack` extind limbi noi prin lanțul generic de compilare `LangChain<L, E>` (sau feliu/`Vec`), iar placeholder-ul de mărime zero `NoLang::IS_EMPTY` elimină ramurile redundante la compilare.
- Formate binare `.mcut` și `.mdict`: `.mcut` (antet de fișier de 80 de octeți cu 30 de octeți de greutăți de lexicon pe doi niveluri + tabel de tipuri + `FusedTrie`) și `.mdict` (antet de fișier de 32 de octeți + marcator de script amestecat + FST minim aciclic Daciuk) au ambele magic number, validare de depășire la încărcare și sumă de control `ihash::hash32`, la validare reușită se poate referența cu zero-copy.

## Antrenare off-line și lexicon preconstruit

Dicționarele preconstruite se iterează continuu, iar corpora se actualizează mai repede decât listele statice tradiționale: pe lângă corpora de bază `Ultra-FineWeb-zh`, `FineWeb-2` și Universal Dependencies, se integrează și termenii virali în timp real din rețelele sociale reale de pe [Bluesky](https://bsky.network/), astfel încât cuvintele noi de epocă precum `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` să fie segmentate corect din cutie.

Corpusurile complete, crawlerele și instrumentele de antrenare sunt găzduite independent în [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Culegerea de corporuri sociale bazată pe PageRank (`mcut_train crawl`): combină fluxurile de streaming live cu semințe tematice pentru a construi grafuri multilingve de relații de urmărire; prin Personalized PageRank sensibil la subiect, se filtrează conturile active (implicit `min_follower = 10`; pentru chineză simplificată și tradițională nu există plafon, se colectează tot ce se poate); după eliminarea conturilor cu puține postări și a celor de urmărire artificială, datele se stochează în directoare pe limbă `data/{zh,zh-TW,ja,th}`, câte un fișier [NestedText](https://nestedtext.org/) (`.nt`) per persoană; înainte de scriere se efectuează automat deduplicarea internă pe autor a postărilor originale și SimHash, iar actualizarea incrementală pe punct de reținere se face pe baza `last_rkey`.
- Deduplicare prin hash semantic (`mcut_train dedup`): utilizează Charikar SimHash pe 64 de biți și LSH cu 5 benzi (distanța Hamming de cel mult 4 pentru a decide similaritatea) pentru deduplicare între postări și împărțire în propoziții independente, producând simultan un flux de corpus cu identificator de autor pentru a măsura distribuția între autori.
- Minerit nesupravegheat de cuvinte noi din două fluxuri (`mcut_train mine`): combină corpusuri web cu mai multe shard-uri și fluxuri sociale de corpus cu mai mulți autori, descoperă cuvinte noi combinând informația mutuală Min-Split (PMI), entropia ramurilor stânga/dreapta ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), numărul de tipuri de vecinătate ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) și corecția de absorbție a subșirurilor C-value, iar după auditarea cu `filter/*.txt` și lexicoane manuale filtrează fragmentele și zgomotul.
- Graniță POS AutoPhrase + autodistilare EM cu MDL la nivel de cuvânt (`mcut_train em-segment`): inspirat de [AutoPhrase](https://arxiv.org/abs/1702.04457) și Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), numai cuvintele noi cu coeziune ridicată care trec de testul graniței POS și al câștigului de compresie MDL la nivel de cuvânt sunt incluse în vocabular, se execută 3 runde de resegmentare EM Viterbi și, prin fuziunea cu OpenCC (`s2twp`/`s2hk`) și cu termeni noi reali din social media în chineză tradițională, se generează vocabulare de bază/extinse pe două niveluri.
- SVM liniar L1-L2 și pruning pe baza influenței (`mcut_train train`): rezolvă prin coborâre pe coordonate un SVM liniar cu regularizare L1 și pierdere L2, selectează n-grame cu beneficiu ridicat după influența ponderată cu frecvența $\sum |w| \cdot \sqrt{f}$ și le cuantifică și împachetează ca `.mcut`.

Când este necesar să colectați periodic cele mai recente corpusuri sociale și să reantrenați pentru a actualiza dicționarele, urmați pașii de mai jos:

```bash
# 1. Clonează depozitul independent de corpusuri și de antrenare
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Colectează incremental cele mai recente corpusuri Bluesky pe baza PageRank în data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Deduplicare prin hash semantic, minerit de cuvinte noi din două fluxuri, resegmentare EM și reantrenarea a 6 variante de model în mcut_dict
./script/train_all.sh

# 4. Auditează lista OOV nouă și comparația de segmentare între modelele vechi și noi (adăugați cuvintele zgomotoase în filter/zh.txt și rulați din nou)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Compilează dicționarele text în dicționare binare zero-copy .mdict, sau vizualizează statisticile modelului/dicționarului
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Detalii evaluare performanță

${ ./bench/detail.md }
