# mcut

Nul-kopie, lae-geheue, hoë-dreining; ondersteun gemengde multitally (vereenvoudigde Chinese, tradisionele Chinese, Japanees, Thaise, ens.)-segmentasieleksikone, gerig op volledige-tekssoektog, opknapping en hulpbronne-beperkte omgewings.

Nuwe woorde en hedendaagse sosiale hiteterme word natuurlik gesegmenteer sonder handmatige reëls (bv. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Vir dwarskripta-domein-spesifieke terme soos `C++`, `Rust语言`, `GPT-4o模型`, kan hele-woordvergrendeling bereik word via voorafopgestelde `.mdict`-gebruikerswoordeboeke.

Enkies word 'n verenigde multi-taal outomatiese herkenning-interfaces uitgestel: die out-of-the-box globale instansie `MCUT` en die konfigureerbare `Cutter::builder()` implementeer albei die null-koste statiese verspreiding trait `Cut`. Die kernlogika crate `mcut` is heeltemal ontkoppel van die per-taal-opskeie modelpakke (verstortend ingebedde groot woordeboek, met ook keuses vir klein woordeboek of volledige uitsluiting buite-aansluiting); alle modelle word via `&'static [u8]` slegs-gelees snitte op-vraag-skyf-kartyd gemap, koud start-up null-heap-toewysing, inferensie gebruik suiwer Han-karakters stak-vinnige paaie + `fearless_simd` vektor-gebaseerde grens-bepaling, stabiele `cut_each` null-heap-toewysing, hele biblioteek `#![forbid(unsafe_code)]`.

## Prestasie-evaluasie

${ ./bench.md }

## Gebruik en segmentasie-modusse

Die onderstaande voorbeeld stem logies ooreen met [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Out-of-the-box globale instansie MCUT demonstreer presiese, volle-segmentasie en soekmodusse
  let text = "Nankingse Jangtsese Grootbrug";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Outomatiese herkenning van gemengde tale, Tradisionele Sjinese en Engels/Getalle/Weergawe-ID's
  let mixed = "Eenheidsteste in Qdrant-kode, Rust 1.85 ondersteun UTF-8 en GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Tradisionele Chineese en Japannese toets en Rust 1.85 gemengde soekmasien";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Null-heap-toewysing stroom-uitvoer, behou spasies en leestekens bytverskuiwings
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hallo, wêreld 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Voorafgeboude .mdict null-kopie-gebruikerswoordeboek-oorskakeling (ondersteun Rust-taal / GPT-4o-model ens. kript-oorlopende fregterme)
  let owned = OwnedUserDict::from_word_li(["Rust-taal", "GPT-4o-model"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Ek hou daarvan om die Rust-taal te gebruik om GPT-4o-model aan te roep", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Koppel nuwe tale aan via LangCut, behou ingeboude multi-taal gemengde roete
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hallo ສະບາຍດີ Nanking!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Beskou null-kopie-lege-model statistieke
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Segmentasie-modusse

- `CutMode::Precise`: Eenpase optimale segmentasie volgens puntsgrens-punte, met beskerming van Taaise TCC-sillabe-kluisters en harde woordeboekgrense.
- `CutMode::Search`: Op die presiese woorde, voeg vir woorde langer as 2 karakters by 2/3-karakter subwoorde wat die woordeboek tref; lang onbekende woorde wat nie woordeboek-subwoorde tref nie, word volgens negatiewe drempelwaardes aan swak grense opgeskeur en die oorspronklike woord word uitgestuur, wat omgekeerde indekseer-ontploffing in soekengins verbeter.
- `CutMode::Full`: Nooi alle woordeboek-prefix-oonkennings op (insluitende kript-oorlopende gebruikerswoordeboek), geskik vir woordeboek-tref-analise; Han-karakters sonder woordeboektref val terug na enkelkarakters, Japanees na fyn-kriptsegmente, Taaise na TCC-kluisters.

Tale wat nie spasie-gebaseer is nie (Koreaans, Engels, Russies, Arabies, Grieks, Hebbrews, Devanagari ens.) behou outomaties binne-woord-opsies, koppeltekens, onderstrep en duisend-skeiding/decimale-punt-koppeling (bv. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`) in presiese en soekmodusse; getalle word verenig as `TokenKind::Number` gemerk.

### Woordeboek-laag-opskakeling en kenmerk-uitsny

Modelwegte word volgens "taal × skaal" opgeskei in 6 null-afhanklike `#![no_std]` data-crates, streng beheer met `dep:` opvraag-kartyd; by later slegs die algoritma crate opdateer word, hoef woordeboekdata nie weer gedlaai te word nie. As dieselfde taal se groot/klein kenmerke gelyktyds geaktiveer word (bv. `--all-features` of multi-part dependensie-mengsel), word die groter woordeboek additief verprioriteer en die kleiner woordeboek word deur die koppelprogram se dod-kode-uitskakeling geëlimineer:

| Kenmerk / Woordeboekpak | Woordeboek / Slot-skaal | Oorspronklike grootte | Gekompresseerde aflaai (`gz`) | Behoue-evaluasie `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, standaard) | 158,000 woorde / 328,032 splete | 4.15 MiB | 2.12 MiB | Vereenvoudig `0.9804` (grens `0.9930`) · Tradisioneel `0.9591` |
| `mcut_ja` (`ja`, standaard) | 60,000 woorde / 161,960 splete | 2.09 MiB | 1.03 MiB | Japannees `0.9843` (grens `0.9943`) |
| `mcut_th` (`th`, standaard) | 35,000 woorde / 158,360 splete | 1.99 MiB | 1.00 MiB | Thai `0.9214` (grens `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48,000 woorde / 101,360 splete | 1.35 MiB | 0.68 MiB | Vereenvoudig `0.9162` (grens `0.9695`) · Tradisioneel `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25,000 woorde / 60,328 splete | 0.82 MiB | 0.39 MiB | Japannees `0.9816` (grens `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24,000 woorde / 108,576 splete | 1.37 MiB | 0.68 MiB | Thai `0.9015` (grens `0.9629`) |

- Standaardkenmerke: `default = ["global", "lg"]` (aktiveer globale `MCUT` en `zh`/`ja`/`th` groot woordeboekies; drie tale in totaal `8.23 MiB` oorspronklik / `4.15 MiB` `gz` laai).
- Ligte randopbou: `default-features = false, features = ["global", "sm"]` (drie-taal klein-leksikone totaal `3.54 MiB` ru / `1.76 MiB` `gz`-aflaai).
- Per-taal uitsny en mengsel: ondersteun enkel `zh` aktiveer, of mengsel soos `["global", "zh", "ja-sm"]`.
- Buitelike null-embed: `default-features = false` bedel heeltemal geen model of `MCUT` in nie, saam met `Model::from_slice` / `UserDict::from_slice` direk null-kopie-map tydlopende `mmap` snitte; wanneer `Cutter::builder().with_model(model)` 'n taal oorskryf, word die ooreenstemmende ingeboude `.rodata` bladsye heeltemal nie toegank nie.

## Segmentasie-effek op algemene Sjinese sinne

Die volgende is `mcut_bench -- --sample` werklike `MCUT`-uitvoer vir algemene Sjinese dwelsins, Tradisionele sinne en multi-taal gemengde sinne:

| Oorsprong | Precise-modus | Search-modus |
|---|---|---|
| Nankingse Jangtsese Grootbrug | Nanking / Jangtsese Grootbrug | Nanking / Nanking / Jangtze / Grootbrug / Jangtsese Grootbrug |
| Die getroudes en nog nie getroudes | getroud / se / en / nog-nie / getroud / se | getroud / se / en / nog-nie / getroud / se |
| Navorsing oor die oorsprong van lewe | navorsing / lewe / se / oorsprong | navorsing / lewe / se / oorsprong |
| Pingpongveilinging is klaar | pingpong / veiling / klaar | ping / pingpong / veiling / klaar |
| Reëndag bly gasse dag bly mense bly nie | reëndag / bly / gas / dag / bly mense / bly nie | reën / reëndag / reëndag / bly / gas / dag / bly mense / bly nie |
| Die ongeskore hooftekniese amptenares van Informatiese Tegnologie moet maandeliks die installasiewerk van tegnologiese komponente soos 24-kanaalkommutators aan ondergeskikte afdelings persoonlik instrueer | werk / inligting / ongeskore / amptenares / maandeliks / deur / ondergeskikte / afdeling / almal / moet / persoonlik / instrueer / 24 / kanaal / kommutator / ens. / tegnies / komponent / se / installasie / werk | werk / inligting / ongeskore / amptenares / maandeliks / deur / ondergeskikte / afdeling / almal / moet / persoonlik / instrueer / 24 / kanaal / uitruil / kommutator / ens. / tegnologie / tegnies / komponent / se / installasie / werk |
| Die Sentrale Volksbank van China kondig 'n verlagging van die depositoreservekoers aan | Sentrale Volksbank van China / kondig aan / verlaag / deposito / reserve / koers | China / nasion / volk / bank / Chinees / Sentrale Volksbank van China / kondig aan / verlaag / deposito / voorbereiding / reserve / koers |
| Rust 1.85 ondersteun UTF-8, GPT-4o en v1.20.3 hoëprestasie-teksoeks | Rust / 1.85 / ondersteun / UTF-8 / GPT-4o / en / v1.20.3 / hoëprestasie / volle-teksoek / soektog | Rust / 1.85 / ondersteun / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / en / v1.20.3 / v1 / 20 / 3 / prestasie / hoëprestasie / volle-teksoek / soektog |
| Ek gebruik C++ en Rust-taal om soekmasienes te ontwikkel | ek / gebruik / C / en / Rust / taal / ontwikkel / soekmasien | ek / gebruik / C / en / Rust / taal / ontwikkel / soek / indeks / enjin / soekmasien |
| Vandag gaan ek na die Nankingse Jangtsese Grootbrug. Môre toets ek in Toki. | vandag / gaan / Nanking / Jangtsese Grootbrug / môre / as / Toki / in / toets / doen / | vandag / gaan / Nanking / Nanking / Jangtze / Grootbrug / Jangtsese Grootbrug / môre / as / Toki / in / tes / to / toets / doen / |
| Tradisionele Chineese soekmasien en kunslike intelligentie-databasisstelsel | tradisioneel / Chinees / soek / enjin / en / kunslike intelligentie / databasis / stelsel | tradisioneel / Chinees / soek / enjin / en / kunsmatig / intelligentie / kunslike intelligentie / data / databasis / stelsel |
| Die Taipei-stadswen stuur hoëspoed-spoorweg en natuurlike taalverwerking-tegnologie aan | Taipei-stad / regeringsgenootskap / bevorder / hoëspoed-spoorweg / en / natuurlike taal / verwerking / tegnologie | Taipei / Taipei-stad / regeringsgenootskap / bevorder / hoëspoed / spoorweg / hoëspoed-spoorweg / en / natuurlik / taal / natuurlike taal / verwerking / tegnologie |
| Tradisionele Chinese en Japannees テスト en Rust 1.85 gemengde soekenjin | Tradisioneel / Chinees / en / Japannees / taal / テスト / en / Rust / 1.85 / gemengde / soek / enjin | Tradisioneel / Chinees / en / Japannees / taal / テス / スト / テスト / en / Rust / 1.85 / gemengde / soek / enjin |

Nuwe woorde en hedendaagse sosiale media-stert word ook sonder handmatige reëls natuurlik ontleed (bv. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Vir `C++`, `Rust-taal`, `GPT-4o-model` en ander krys-skript veldtermes kan dit deur voorafgeboude `.mdict` gebruikerswoordeboekies direk as volledige woorde vasgestel word (sien stap 4 in die vorige afdeling).

## Algoritme en ontwerp

- Blok-gevektoreerde puntproduklineêre klassifikasie (PLC): Geïnspireer deur [Vaporetto](https://arxiv.org/abs/2406.17185), word tokenisering gemodelleer as lineêre skoring by elke karakter-afstand, en die Viterbi-rooster sowel as hoop-dinamiese arrays word volledig geëlimineer. Die gewone pad gebruik 'n vaste 128-strook ononderbroke stappiebuffer met [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8`-vooraftersnyde batch-grensbeslissings; suiwer BMP-Hanse kortfrases val verder in 'n minimalistiese stappievinnigepad, waar direk per 3-bite-koers onkode, `HAN4`-tipesprel voorgevou word, en – onder wiskundig bewysde afwesigheid van `i16`-oorloop – 'n enkelsintruk `wrapping_add`-opsomming gebruik word, met bykomende werkgeheue konstant $O(1)$. Die `Search`-modus hergebruik 2/3-gram-woordeboek-trefuitslae wat tydens die skoringstadium in `u64`/`u128`-bitmaske opgeteken word, en vermik sekondêre lang-woord-opslae.
- 8-strook SWAR SwissTable-gefuseerde prefiksboom (`FusedTrie`): Enkelkarakter-gewigte, 2/3-gram-gewigte en tweevlak-woordeboek-prefikswerskutting word in dieselfde statiese nul-kopie-struktuur gefuseer, en geverifieer op laaityd deur vaste strookgroep-snykontroles, om warm-paadsegmentasie en deling-oorkop te vermy. Warmstreek-BMP-Hanse word per direkte-tekenarray in een stap na 'n 14-bite kompakte karakter-ID gekaart; die 4-bite enkelkarakter-gewigte-tabel bly resident in L1-cache; oorgangsstroke met diepte ≥ 2 gebruik per 8-strook `u64`-sonder-oorlopie SWAR 7-bite-etiket-parallele vergelykings, en sowat 95% van mis-trefqueries eindig na die laai van die enkelkarakter-beheerbyte sonder dat die hoofstrook-tabel aangespreek word; interne knoppies dra addisioneel 'n 20-bite kind-Bloom-filter en 2-bite woordeboeksterk/swak-vlakbits, saam met 4-woorde-voor sagteware-voorhaal om geheue-toegangsvertraag te verberg.
- SIMD-sinjie-skandering en skriptoorskrydende roeteplanning: dokumente sonder kana word met `fearless_simd` se `u8x16`-metode vinnig oor die hele segment bepaal en oorgeslaan sonder sinjie-opsplitsing; CJK-leestekens en volwydtekens word deur ’n vinnige intervalroete om Unicode se stadige tabelleursoek heen gelei; dokumente met kana bepaal outomaties Chinese, Japannese of gemengde sinjie-afbakening en -roeteplanning deur kana en 515 wedersyds uitsluitende Chinese en Japannese karakters te kombineer (’n `O(1)`-kompilertyd `[u64; 328]`-bitkaart-tabelleursoek).
- Verenigde null-koste trait-abstraksie: `Cut` verenig `MCUT`, `Cutter`, `PlcSegmenter` inslae, `LangCut` en `LangPack` brei nuwe tale uit via kompiltiid-generieke ketting `LangChain<L, E>` (of snitte/`Vec`), nul-grootte pleeg `NoLang::IS_EMPTY` elimineer oorblywende takke by kompiltiid.
- `.mcut` en `.mdict` binêre formate: `.mcut` (80-byt lêerkop bevat 30-byt dubbel-vlak woordeboekwegte + tipes-tabel + `FusedTrie`) en `.mdict` (32-byt lêerkop + gemengde skript-merkers + Daciuk minimum-sieloopvrye FST) bevat albei toverslae, laai-tyd oorbreek-verifikasie en `ihash::hash32` kontrolesom; nadat verifikasie geslaag het, kan null-kopie-verwysing gebruik word.

## Aflyn-opleiding en voorafgeboude woordeboeke

Voorafgeboude woordeboekies word voortdurend opgedateer; korpora word vinniger opgedateer as tradisionele statiese woordeboekies: behalwe `Ultra-FineWeb-zh`, `FineWeb-2` en Universal Dependencies-basis-korpora, word ook regstreekse sosiale netwerk-stert vanaf [Bluesky](https://bsky.network/) ingekry, sodat `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` en ander hedendaagse nuwe woorde out-of-the-box akkuraat ontleed word.

Volledige korpusse, ontgiere en opleidingswerkkuile is onafhanklik gehuisges op [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Sosiale korpusopname gebaseer op PageRank (`mcut_train crawl`): Bou multilinguïstiese volg-verhoudingsgrafieke deur live strome en tema-saad te kombineer; aktiewe rekeninge word deur temasensitiewe Personalized PageRank geverifieer (standaard `min_follower = 10`, vereenvoudigde en tradisionele Chinese sonder limiet – soveel moontlik word opgevat); na gefiltreerde lae-verstuur- en opgepompte-aandag-rekeninge word data per taal in `data/{zh,zh-TW,ja,th}`-gidses gestoor as een [NestedText](https://nestedtext.org/) (`.nt`) per persoon; voor skryf word outomaties SimHash-dupliseeruitskakeling binne een outeur se oorspronklike plasings gedoen, met brokbreek-inkrementele opdatering volgens `last_rkey`.
- Semantiese hash-deduplikasie (`mcut_train dedup`): gebruik 64-bits Charikar SimHash en 5-segment LSH (Hamming-afstand ≤ 4 vir similariteit) vir kruis-plas-deduplikasie en onafhanklike sin-opsplitsing, en verskaf gelyktydig 'n outeur-getagde korpusstroom om kruis-auteur-verspreiding te meet.
- Tweekanaal ongesuperviseerde nuwe-woord-mynwerk (`mcut_train mine`): integreer multi-shard web-korpusse met sosiale multi-auteur korpusstrome, ontdek nuwe woorde via omvattende Min-Split-geassosieerde inligting (PMI), links/regtak-entropie ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), nabuurskapsoorte-tel ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) en C-waarde subteks-opname-korrigerings, en filter fragmente en geraas deur `filter/*.txt` en handmatige leksikon-oudit.
- AutoPhrase POS-grens + woord-vlak MDL EM outo-distillasie (`mcut_train em-segment`): gebaseer op [AutoPhrase](https://arxiv.org/abs/1702.04457) en Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), word slegs hoë-kohesie nuwe woorde wat POS-grens- en woord-vlak MDL-kompressiewedderleg-toetse verbygaan in die leksikon geïntegreer, 3 runde EM Viterbi-hersegmentasie word uitgevoer, en meng met werklike tradisionele Chinese sosiale nuwe woorde via OpenCC (`s2twp`/`s2hk`) om tweevoudige kern/gebreide leksikone te genereer.
- L1-L2 lineêre SVM met impaktgraad-afsnit (`mcut_train train`): los L1-gereweelde L2-verlies lineêre SVM via koördinaat-afstap op, kies hoë-oes n-gramme uit met frekwensie-gewogte impaktgraad $\sum |w| \cdot \sqrt{f}$ en kwantiseer/pak in `.mcut`.

Wanneer periodieke skrap van die nuutste sosiale korpusse en heropleiding van opgedateerde leksikone nodig is, volg die stappe hieronder:

```bash
# 1. Kloon die onafhanklike korpus- en opleidings-repository
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. PageRank-gebaseerde inkrementele skrap van nuutste Bluesky-korpusse na data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semantiese hash-deduplikasie, tweekanaal nuwe-woord-mynwerk, EM-hersegmentasie en heropleiding van 6 modeltiers na mcut_dict
./script/train_all.sh

# 4. Oudite die nuwe OOV-leksikon en vergelyk segmentasie tussen ou en nuwe modelle (voeg geraaswoorde by filter/zh.txt en herloop)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Kompileer teksleksikone na nul-kopie .mdict binêre leksikone, of beskou model/leksikon-statistiek
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Prestasie-evaluasie-fynte

${ ./bench/detail.md }
