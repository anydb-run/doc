# mcut

Zero-copy, niska potrošnja memorije, visok throughput, višejezična miješana (jednostavni kineski, tradicionalni kineski, japanski, tajlandski itd.) tokenizacijska rječna rječnika, namijenjena potpunoj pretrazi, pozicioniranju istaknutih fragmenata i scenarijima s ograničenim resursima.

Nove riječi i suvremene društvene žargonske riječi prirodnost se segментiraju bez ručnih pravila (npr. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Za međupismene specijalizirane terminologije poput `C++`, `Rust语言`, `GPT-4o模型`, moguće ih je izravno zaključati kao cjelovite riječi pomoću pregrađivanih `.mdict` korisničkih rječnika.

Izloženo je jedinstveno sučelje za automatsko prepoznavanje višejezičnog sadržaja: gotova za korištenje globalna instanca `MCUT` i konfigurabilni `Cutter::builder()` oba implementiraju trait `Cut` s nulom troška statičke distribucije. Središnji crate `mcut` s jezgrom logike potpuno je odvojen od opcionalnih modela podijeljenih po jezicima (zadano se ugrađuju veliki rječnici, a mogu se odabrati i manji rječnici ili potpuno ukloniti uz vanjsko povezivanje); svi se modeli prema potrebi mapsiraju kroz `&'static [u8]` samo-zapisne sekcije s mapiranjem stranica po zahtjevu, s nulom alokacija na hrpi pri hladnom pokretanju; inferencija koristi čistu kinesku brzu putnju na stacku uz vektorsko određivanje granica putem `fearless_simd`, stabilni `cut_each` ima nulu alokacija na hrpi, a cijela je knjižnica s `#![forbid(unsafe_code)]`.

## Ocjenjivanje performansi

${ ./bench.md }

## Korištenje i režimi segmentacije

Sljedeći je primjer logički usklađen s [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Globalna instanca MCUT, spremna za korištenje, demonstrira preciznu, punu i pretraž
  let text = "Nanjinski most preko Jangceja";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Automatski prepoznavanje mješovitih jezika, tradicionalnog kineskog i engleskih/brojčanih/identifikatora verzija
  let mixed = "Jedinično testiranje Qdrant koda, Rust 1.85 podržava UTF-8 i GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Tradicionalni kineski i japanski test te Rust 1.85 hibridni pretraživač";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Strujni izlaz s nulom alokacija na hrpi, uz zadržavanje bajtnih pomaka praznina i interpunkcije
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, svijet 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Pregrađeni .mdict rječnik korisnika s nulom kopiranja (podržava međuspojive specijalne izraze poput Rust jezik / GPT-4o model)
  let owned = OwnedUserDict::from_word_li(["Rust jezik", "GPT-4o model"]).expect("ispravan korisnički rječnik");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Volim koristiti Rust jezik za pozivanje GPT-4o modela", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Povezivanje novog jezika putem LangCut, uz zadržavanje ugrađenog mješovitog višejezičnog usmjeravanja
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Pregled statistike praznog modela s nulom kopiranja
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Režimi segmentacije

- `CutMode::Precise`: jedno-prolazno optimalno segmentiranje prema točkovnim granicama, uz zaštitu tajlandskih TCC slogovnih klastera i tvrde granice rječnika korisnika.
- `CutMode::Search`: na temelju preciznih riječi, za riječi dulje od 2 znaka dodaju se podriječnici od 2/3 znaka s podudaranjem u rječniku; duga nepoznata riječ bez podudaranja podriječnika po negativnom pragu raspodijeli slabe granice te izloži izvornu riječ, čime se poboljšava povrat invertnog indeksa pretraživača.
- `CutMode::Full`: navodi sva prefiksna podudaranja rječnika (uključujući međuspojive rječnike korisnika), prikladno za analizu podudaranja rječnika; kineski znakovi bez podudaranja se segmentiraju po pojedinom znaku, japanski po sitnim skriptnim segmentima, tajlandski po TCC klasterima.

Jezici koji se ne razdvajaju razmakom (korejski, engleski, ruski, arapski, grčki, hebrejski, devanagari itd.) u preciznom i pretraga režimu automatski zadržavaju unutarriječne apostrofe, crte, donje crtice i odvojke tisućica/desetinku (npr. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`); brojevi se jednolike označavaju kao `TokenKind::Number`.

### Slojeviti raspored rječnika i rezanje značajki

Težine modela po dimenziji „jezik × veličina" razdvojene su u 6 podatkovnih crate-ova s nulom ovisnosti `#![no_std]`, strogo usmjeravanih putem `dep:` po potrebi; pri kasnijoj nadogradnji samo algoritamskog crate-a nije potrebno ponovno preuzimati podatke rječnika. Kada za isti jezik istodobno budu uključene velika i mala značajka (npr. `--all-features` ili miješane ovisnosti više strana), aditivno se prioritetno bira veći rječnik, a linker mrtvim kodom uklanja manji rječnik:

| Značajka / paket rječnika | Rječnik / veličina slotova | Izvorna veličina | Kompresirano preuzimanje (`gz`) | Zadržano `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, zadano） | 158.000 riječi / 328.032 slotova | 4.15 MiB | 2.12 MiB | pojednostavljeni `0.9804`（granica `0.9930`）· tradicionalni `0.9591` |
| `mcut_ja`（`ja`, zadano） | 60.000 riječi / 161.960 slotova | 2.09 MiB | 1.03 MiB | japanski `0.9843`（granica `0.9943`） |
| `mcut_th`（`th`, zadano） | 35.000 riječi / 158.360 slotova | 1.99 MiB | 1.00 MiB | tajski `0.9214`（granica `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48.000 riječi / 101.360 slotova | 1.35 MiB | 0.68 MiB | pojednostavljeni `0.9162`（granica `0.9695`）· tradicionalni `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25.000 riječi / 60.328 slotova | 0.82 MiB | 0.39 MiB | japanski `0.9816`（granica `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24.000 riječi / 108.576 slotova | 1.37 MiB | 0.68 MiB | tajski `0.9015`（granica `0.9629`） |

- Zadane značajke: `default = ["global", "lg"]` (uključuje globalni `MCUT` i velike leksike `zh`/`ja`/`th`, ukupno za tri jezika `8.23 MiB` originalno / `4.15 MiB` za `gz` preuzimanje).
- Lagani rubni build: `default-features = false, features = ["global", "sm"]` (tri jezika mali rječnici ukupno `3.54 MiB` sirovo / `1.76 MiB` `gz` preuzimanje).
- Sjećenje i miješanje po jeziku: podržava pojedinačno uključivanje `zh` ili miješanje poput `["global", "zh", "ja-sm"]`.
- Vanjsko nultoplo umećivanje: `default-features = false` potpuno ne umeće model ni `MCUT`, uz `Model::from_slice` / `UserDict::from_slice` izravno mapira runtime `mmap` sekcije s nulom kopiranja; pri prekrivanju jezika putem `Cutter::builder().with_model(model)`, odgovarajuće ugrađene `.rodata` stranice potpuno se ne pristupaju.

## Rezultati segmentacije uobičajenih kineskih rečenica

Sljedeće su stvarno izmjerene izlaze `MCUT` (preko `mcut_bench -- --sample`) za uobičajene dvosmislene kineske rečenice, tradicionalne kineske rečenice i višestrukojezične mješovite rečenice:

| Izvorni tekst | Precise režim | Search režim |
|---|---|---|
| Nanjinski most preko Jangceja | Nanjing / most Jangce | Nanjing / most / Jangce / most / most Jangce |
| Oženjeni i neoženjeni | oženjen / -i / i / još nije / oženjen / -i | oženjen / -i / i / još nije / oženjen / -i |
| Istraživanje nastanka života | istraživanje / život / nastanak | istraživanje / život / nastanak |
| Stoni tenis je rasprodan | stoni tenis / aukcija / rasprodan | stoni / stoni tenis / aukcija / rasprodan |
| Kiša zadržava goste, kiša otišla goste ne zadržava | padavine / zadržavati / gost / dan / zadržavati / ne zadržavati | kiša / kišan dan / padavine / zadržavati / gost / dan / zadržavati / ne zadržavati |
| Rukovoditeljica informatičkog odjela mjesečno posjeti podređene odjele i osobno uputi ugradnju tehničkih uređaja poput 24-portnih komutatora | ru / in / ču / šta / mjesec / proći / podređeni / odjel / svi / morati / osobno / uputiti / 24 / port / komutator / itd. / tehnički / uređaj / ugradnja / rad | ru / in / ču / šta / mjesec / proći / podređeni / odjel / svi / morati / osobno / uputiti / 24 / port / komu / komutator / itd. / tehnika / tehnički / uređaj / ugradnja / rad |
| Narodna banka Kine objavila je smanjenje stope obveznih rezervi | Narodna banka Kine / objavila je / smanjenje / stope / obveznih / rezervi | Kina / Kinezi / narod / banka / Kinezi / Narodna banka Kine / objavila je / smanjenje / depozita / priprema / obvezne rezerve / stopa |
| Rust 1.85 podržava UTF-8, GPT-4o i v1.20.3 za visokoučinkovito cjelovito pretraživanje | Rust / 1.85 / podržava / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / i / v1.20.3 / v1 / 20 / 3 / visoke / visoke performanse / cjelovito / pretraživanje |
| Koristim C++ i Rust za razvoj pretraživača | ja / koristiti / C / i / Rust / jezik / razvoj / pretraživač | ja / koristiti / C / i / Rust / jezik / razvoj / pretraživanje / indeks / pogon / pretraživač |
| Danas idem na Nanjinski most preko Jangceja. Sutra ću testirati u Tokyu. | danas / ići / Nanjing / most Jangce / sutra / (kas.) / Tokyo / (loc.) / test / (glagol) / (glagol) | danas / ići / Nanjing / Nanjing / Jangce / most / most Jangce / sutra / (kas.) / Tokyo / (loc.) / te / sto / test / (glagol) / (glagol) |
| Pretraživač za tradicionalni kineski i sustav baze podataka umjetne inteligencije | tradicionalni / kineski / pretraživanje / pogon / i / umjetna inteligencija / baza podataka / sustav | tradicionalni / kineski / pretraživanje / pogon / i / umjetna / inteligencija / umjetna inteligencija / podatak / baza podataka / sustav |
| Gradsko uprava Taipéja podržava brzu željeznicu i tehnologiju obrade prirodnog jezika | Taipei / uprava / poticati / brza željeznica / i / prirodni jezik / obrada / tehnologija | Taipei / Taipei / uprava / poticati / brza / željeznica / brza željeznica / i / prirodni / jezik / prirodni jezik / obrada / tehnologija |
| Tradicionalni kineski i japanski test te Rust 1.85 hibridni pretraživač | Tradicionalni / kineski / i / japanski / test / te / Rust / 1.85 / hibridni / pretraživač | Tradicionalni / kineski / i / japanski / test / te / Rust / 1.85 / hibridni / pretraživač |

Nove riječi i suvremeni popularni termini društvenih medija također se mogu prirodno segmentirati bez ručnih pravila (npr. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Za specijalizirane termine poput `C++`, `Rust语言`, `GPT-4o模型` koji se protežu kroz pisma, mogu se cjelovito zaključati putem unaprijed izgrađenih `.mdict` korisničkih leksika (vidi korak 4 u prethodnom odjeljku).

## Algoritam i dizajn

- Blokno vektorizirana točkasta linearna klasifikacija (PLC): inspiriran [Vaporetto](https://arxiv.org/abs/2406.17185), tokenizacija se modelira kao linearno ocjenjivanje na svakom međuslovnom prostoru, potpuno eliminirajući Viterbijevu rešetku i dinamičke nizove na hrpu. Redoviti put koristi fiksni kontinuirani stogovni bufer od 128 slotova i [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` masovnu procjenu granica s rezanjem prefiksa; kratke rečenice od čisto BMP kineskih znakova dodatno ulaze u minimalističku stogovu brzu stazu, s ravnim dekodiranjem po koraku od 3 bajta, unaprijed naboranom `HAN4` tipkom pristranošću te, pod matematički dokazano odsustvo `i16` prelijevanja, jednonamjenskim `wrapping_add` za akumulaciju, uz dodatnu radnu memoriju konstantnu $O(1)$. Režim `Search` ponovno koristi rezultate pogađanja rječnika za 2/3 znaka zapisane u `u64`/`u128` bitnim maskama tijekom faze ocjenjivanja, izbjegavajući sekundarni pristup tablici za duže riječi.
- 8-slotna SWAR SwissTable fuzirano prefiksno stablo (`FusedTrie`): fuzira jednoznakovne težine, 2/3-gram težine i dvoslojno prefiksno podudaranje rječnika u istu statičku strukturu bez kopiranja, te tijekom učitavanja provjerava rezanje po fiksnoj grupi slotova, izbjegavajući trošak segmentacije i dijeljenja na toplom putu. BMP kineski znaci u toploj zoni mapiraju se jednim korakom putem izravnog niza na 14-bitni kompaktan ID simbola; 4-bajtne jednoznakovne tablice težina stalno borave u L1 predmemoriji; prijelazni slotovi dubine ≥ 2 koriste paralelno uspoređenje 7-bitnih SWAR oznaka bez prenosa u `u64` po 8 slotova po grupi, otprilike 95 % promašaja prekida se nakon učitavanja kontrolnog bajta jednog znaka bez pristupa glavnoj tablici slotova; interna čvorova dodatno nose 20-bitni Bloomov filter podčvorova i 2-bitnu oznaku razine rječnika (jaka/slabija), uz softversko unaprijed učitavanje 4 znaka radi maskiranja latencije pristupa memoriji.
- SIMD skeniranje granica rečenica i međuskriptno usmjeravanje: dokumenti bez hiragane koriste `fearless_simd` `u8x16` brzo grupno određivanje za izravno zaobilazanje segmentacije po rečenicama, CJK interpunkcija i puni simboli kroz intervalnu brzu putanju zaobilaze Unicode sporu tablicu; dokumenti s hiragane kombiniraju hiragane s 515 isključivih kinesko-japanskih znakova (`O(1)` kompilerska `[u64; 328]` bitmapa) za automatsko određivanje kineskog, japanskog ili mješovitog segmentnog usmjeravanja unutar rečenice.
- Jedinstvena nultrošak trait apstrakcija: `Cut` unificira ulaze `MCUT`, `Cutter`, `PlcSegmenter`, `LangCut` i `LangPack` šire nove jezike putem kompilerske generičke lanca `LangChain<L, E>` (ili sekcija/`Vec`), nultoplo placeholder `NoLang::IS_EMPTY` kompilerski eliminira suvišne grane.
- Binarni formati `.mcut` i `.mdict`: `.mcut` (80-bajtne zaglavlje datoteke uključuje 30-bajtne dvostruke rječničke težine + tablica tipova + `FusedTrie`) i `.mdict` (32-bajtne zaglavlje datoteke + mješoviti skriptni markir + Daciuk minimalna aciklična FST) imaju magic bytes, provjere granica pri učitavanju i `ihash::hash32` kontrolnu sumu; nakon uspješne provjere može se referencirati s nulom kopiranja.

## Offline trening i pregrađeni rječnici

Unaprijed izgrađene leksike nastavljaju se kontinuirano iterirati; korpus se brže osvježava u odnosu na tradicionalne statičke leksike: osim osnovnih korpusa `Ultra-FineWeb-zh`, `FineWeb-2` i Universal Dependencies, istovremeno se uključuju i stvarni popularni termini iz društvenih mreža na [Bluesky](https://bsky.network/), čime se suvremene nove riječi poput `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` točno segmentiraju odmah pri prvom korištenju.

Puni korpus, crawleri i alati za treniranje samostalno su hostani na [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Prikupljanje društvenog korpusa temeljeno na PageRanku (`mcut_train crawl`): kombiniranjem livestreamova i temenskih sjemenki gradi se višjezični graf odnosa praćenja; aktivni računi selektiraju se putem teme-osjetljivog Personalized PageRanka (zadano `min_follower = 10`, za pojednostavljeni i tradicionalni kineski bez gornjeg ograničenja – koliko god ima, sve se prikuplja), nakon filtriranja računa s malo objava i botova za štetno praćenje, podaci se pohranjuju u jezične direktorije `data/{zh,zh-TW,ja,th}` s jednim [NestedText](https://nestedtext.org/) (`.nt`) datotekom po osobi; prije upisa automatski se izvodi de-duplikacija izvornih objava istog autora i SimHash de-duplikacija te podržava se inkrementalno ažuriranje od točke prekida po `last_rkey`.
- Deduplikacija semantičkim hešom (`mcut_train dedup`): koristi 64-bitni Charikar SimHash i 5-pojasni LSH (Hammingova udaljenost ≤ 4 za sličnost) za međupostavnu deduplikaciju i razdvajanje samostalih rečenica, istovremeno izlazi korpusni tok s oznakom autora za mjerenje međiautorske distribucije.
- Dvolučni nadzorstveni rudarenje novih riječi (`mcut_train mine`): spaja višeshardni web-korpus i društveni višeautorski korpusni tok, kombinira Min-Split PMI, lijevog/desnog grananja entropiju ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), broj susjednih vrsta ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) i C-value podnizapsorpcijsku korekciju za otkrivanje novih riječi, zatim filtrira fragmente i šum putem `filter/*.txt` i ručnog rječničkog auditiranja.
- AutoPhrase POS granica + riječni MDL EM samodestilacija (`mcut_train em-segment`): inspirirano [AutoPhrase](https://arxiv.org/abs/1702.04457) i Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), samo visoko kohezivne nove riječi koje prođu provjeru POS granice i riječnog MDL kompresijskog dobitka spajaju se u rječnik; izvršava se 3 kruga EM Viterbi presegmentacije i OpenCC (`s2twp`/`s2hk`) spaja s stvarnim tradicionalno kineskim društvenim neologizmima za generiranje dvoslojnog jezgre/širenog rječnika.
- L1-L2 linearna SVM i utjecajno šišanje (`mcut_train train`): koordinatni spust rješava L1-regulariziranu L2-gubitak linearnu SVM; visoko dobitne n-grame selektiraju se utjecajem ponderiranim frekvencijom $\sum |w| \cdot \sqrt{f}$ te kvantiziraju u `.mcut`.

Kada je potrebno redovito preuzimati najnovije društvene korpusne podatke i ponovno trenirati rječnik, slijedite sljedeće korake:

```bash
# 1. Kloniraj samostalni korpusni i trenirajući repozitorij
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Inkrementalno preuzmi najnovije Bluesky korpusne podatke putem PageRanka u data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semantička heš deduplikacija, dvovoljučno rudarenje novih riječi, EM presegmentacija i ponovno treniranje 6 razina modela u mcut_dict
./script/train_all.sh

# 4. Auditiraj novi OOV rječnik i usporedi segmentaciju starih i novih modela (šumske riječi dodaj u filter/zh.txt i ponovno pokreni)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Kompajliraj tekstualne rječnike u zero-copy .mdict binarne rječnike ili pregledaj statistike modela/rječnika
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Detalji ocjenjivanja performansi

${ ./bench/detail.md }
