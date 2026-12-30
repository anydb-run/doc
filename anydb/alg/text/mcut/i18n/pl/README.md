# mcut

Zero-copy, niska pamięć, wysoka przepustowość, obsługa mieszanych języków (chiński uproszczony, chiński tradycyjny, japoński, tajski itd.) w słownikach segmentacji; zaprojektowany do przeszukiwania pełnotekstowego, podświetlania i lokalizacji oraz scenariuszy o ograniczonych zasobach.

Nowe wyrazy i neologizmy z mediów społecznościowych są naturalnie segmentowane bez ręcznych reguł (np. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). W przypadku terminów międzykulturowych, takich jak `C++`, `Rust语言`, `GPT-4o模型`, można je zablokować jako całość za pomocą wstępnie zbudowanego słownika użytkownika `.mdict`.

Eksponuje jedynie zjednoczony interfejs automatycznego rozpoznawania wielu języków: gotowa do użycia globalna instancja `MCUT` oraz konfigurowalny `Cutter::builder()` implementują zero-kosztowy trait statycznej dystrybucji `Cut`. Crate z logiką rdzeniową `mcut` jest całkowicie odseparowany od opcjonalnych pakietów modeli podzielonych wg języka (domyślnie osadza duży słownik, alternatywnie mały słownik lub całkowite usunięcie z montowaniem zewnętrznym); wszystkie modele używają tylko-do-odczytu `&'static [u8]` z mapowaniem na żądanie przez page fault, zero przydziału z kopca przy zimnym starcie, inferencja stosuje czysto stosową szybką ścieżkę dla znaków kanji + wektorowe wykrywanie granic przez `fearless_simd`, stan ustalony `cut_each` z zerowym przydziałem z kopca, cała biblioteka `#![forbid(unsafe_code)]`.

## Testy wydajności

${ ./bench.md }

## Użycie i tryby segmentacji

Poniższy przykład jest zgodny logicznie z [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Globalna instancja MCUT gotowa do użycia — demonstracja trybu precyzyjnego, pełnej segmentacji i wyszukiwania
  let text = "Most Yangtze w Nankinie";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Automatyczne rozpoznawanie mieszanych języków, chińskiego tradycyjnego oraz identyfikatorów angielskich/numerycznych/wersyjnych
  let mixed = "Qdrantのコードで単体テスト, Rust 1.85 obsługuje UTF-8 i GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Hybrydowy silnik wyszukiwania: chiński tradycyjny, 日本語テスト i Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Strumieniowe wyjście bez przydziału z kopca, z zachowaniem przesunięć bajtowych białych i interpunkcji
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Cześć, świecie 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Wstępnie zbudowane nadpisanie słownika użytkownika .mdict bez kopiowania danych (obsługuje specjalistyczne terminy z różnych skryptów, np. język Rust / model GPT-4o)
  let owned = OwnedUserDict::from_word_li(["język Rust", "model GPT-4o"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Lubię wywoływać model GPT-4o w języku Rust", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Podłączanie nowych języków przez LangCut z zachowaniem wbudowanego mieszania wielojęzycznego
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nankin!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Wyświetlanie statystyk pustego modelu (zero-copy)
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Tryby segmentacji

- `CutMode::Precise`: jednoprzebiegowy optymalny podział na podstawie punktowych ocen granic, z uwzględnieniem ochrony klastrów sylabicznych TCC w tajskim oraz sztywnych granic słownika użytkownika.
- `CutMode::Search`: na bazie precyzyjnych wyrazów, dla słów dłuższych niż 2 znaki dodaje podwyrazy 2/3-znakowe zgodne ze słownikiem; długie wyrazy niezarejestrowane, których podwyrazy nie trafiły do słownika, są rozdzielone na słabe granice według ujemnego progu i wyemitowane jako wyraz pierwotny, co zwiększa recall indeksu odwróconego silnika wyszukiwania.
- `CutMode::Full`: enumeruje wszystkie dopasowania prefiksowe słowników (w tym międzykulturowe słowniki użytkownika), odpowiedni do analizy trafień słownikowych; kanji bez trafienia słownikowego są traktowane pojedynczo, japońskie jako drobne odcinki skryptu, tajskie jako klastry TCC.

Rodziny języków nieoddzielanych spacjami (koreański, angielski, rosyjski, arabski, grecki, hebrajski, devanagari itd.) w trybach precyzyjnym i wyszukiwania automatycznie zachowują apostrofy, myślniki, podkreślenia oraz spójniki tysięcy/dziesiętne wewnątrz wyrazu (np. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`); liczby są jednolicie oznaczane jako `TokenKind::Number`.

### Hierarchiczny podział słowników i przycinanie funkcji

Wagi modeli są podzielone wg «język × skala» na 6 zero-zależnościowych `#![no_std]` crate'ów z danymi, ściśle bramkowane przez `dep:` i pobierane na żądanie; w przyszłości aktualizacja wyłącznie crate'a algorytmicznego nie wymaga ponownego pobierania danych słowników. Gdy dla tego samego języka włączone są jednocześnie duże i małe funkcje (np. `--all-features` lub mieszane zależności wielostronne), addytywnie priorytetowo wybierany jest duży słownik, a mały jest eliminowany przez linker (dead code elimination):

| Funkcja / pakiet słownika | Skala słownika / slotów | Rozmiar surowy | Rozmiar po kompresji (`gz`) | Zachowany `word_F1` z oceny |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, domyślna) | 158 000 słów / 328 032 sloty | 4,15 MiB | 2,12 MiB | uproszczony `0.9804` (granica `0.9930`) · tradycyjny `0.9591` |
| `mcut_ja` (`ja`, domyślna) | 60 000 słów / 161 960 sloty | 2,09 MiB | 1,03 MiB | japoński `0.9843` (granica `0.9943`) |
| `mcut_th` (`th`, domyślna) | 35 000 słów / 158 360 sloty | 1,99 MiB | 1,00 MiB | tajski `0.9214` (granica `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48 000 słów / 101 360 sloty | 1,35 MiB | 0,68 MiB | uproszczony `0.9162` (granica `0.9695`) · tradycyjny `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25 000 słów / 60 328 sloty | 0,82 MiB | 0,39 MiB | japoński `0.9816` (granica `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24 000 słów / 108 576 sloty | 1,37 MiB | 0,68 MiB | tajski `0.9015` (granica `0.9629`) |

- Domyślne cechy: `default = ["global", "lg"]` (włącza globalny `MCUT` oraz duże słowniki `zh`/`ja`/`th`; łącznie dla trzech języków `8.23 MiB` surowe / `4.15 MiB` do pobrania w formacie `gz`).
- Lekka budowa brzegowa: `default-features = false, features = ["global", "sm"]` (łącznie małe słowniki 3 języków `3.54 MiB` surowo / `1.76 MiB` po `gz` dla pobrania).
- Redukcja i mieszanie wg języka: obsługuje samodzielne włączenie `zh` lub mieszankę, np. `["global", "zh", "ja-sm"]`.
- Zewnętrzne zero-osadzanie: `default-features = false` całkowicie pomija osadzanie modeli i `MCUT`; w połączeniu z `Model::from_slice` / `UserDict::from_slice` umożliwia bezpośrednie mapowanie zero-copy operacyjnych przekrojów `mmap`; przy nadpisaniu danego języka przez `Cutter::builder().with_model(model)`, odpowiadające wbudowane strony `.rodata` nie są w ogóle odwiedzane.

## Efekty segmentacji typowych zdań chińskich

Poniżej przedstawiono wyniki rzeczywiste z `mcut_bench -- --sample` — wyjście `MCUT` dla typowych zdań chińskich z ambiguo, zdań w chińskim tradycyjnym oraz zdań wielojęzycznych:

| Oryginał | Tryb Precise | Tryb Search |
|---|---|---|
| Most Yangtze w Nankinie | Nankin / Most Yangtze | Nankin / Nankin / Yangtze / most / Most Yangtze |
| Żonaci i jeszcze nieżonaci | żonaty / − / i / jeszcze / nie / żonaty | żonaty / − / i / jeszcze / nie / żonaty |
| Badanie pochodzenia życia | badanie / życie / − / pochodzenie | badanie / życie / − / pochodzenie |
| Aukcja z ping-pongiem zakończona | ping-pong / aukcja / zakończona | ping / pong / ping-pong / aukcja / zakończona |
| Deszczowy dzień – zatrzymać gościa, zatrzymać czy nie | deszczowy dzień / zatrzymać / gość / dzień / zatrzymać / nie | deszcz / deszczowy dzień / zatrzymać / gość / dzień / zatrzymać / nie |
| Kierowniczka wydziału MIIT co miesiąc, przechodząc przez podległe działy, osobiście informuje o zadaniach instalacji 24 przełączników i innych komponentów technicznych | przemysł / telekomunikacja / kierowniczka / urzędnik / co miesiąc / przechodzi / podległy / wydział / zawsze / musi / osobiście / informuje / 24 / szt. / przełącznik / itp. / techniczny / komponent / − / instalacja / praca | przemysł / telekomunikacja / kierowniczka / urzędnik / co miesiąc / przechodzi / podległy / wydział / zawsze / musi / osobiście / informuje / 24 / szt. / przełącznik / przełącznik / itp. / technika / techniczny / komponent / − / instalacja / praca |
| Ludowy Bank Chin ogłasza obniżenie stopy rezerwy obowiązkowej | Ludowy Bank Chin / ogłasza / obniża / depozyt / rezerwa / stopa | Chiny / obywatele / lud / bank / Chińczycy / Ludowy Bank Chin / ogłasza / obniża / depozyt / fundusz / rezerwa / stopa |
| Rust 1.85 obsługuje UTF-8, GPT-4o i v1.20.3 – wysokowydajne wyszukiwanie pełnotekstowe | Rust / 1.85 / obsługuje / UTF-8 / GPT-4o / i / v1.20.3 / wysokowydajny / pełny / wyszukiwanie | Rust / 1.85 / obsługuje / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / i / v1.20.3 / v1 / 20 / 3 / wydajność / wysokowydajny / pełny / wyszukiwanie |
| Rozwijam silnik wyszukiwania w C++ i Rust | ja / używam / C / i / Rust / język / rozwijam / silnik wyszukiwania | ja / używam / C / i / Rust / język / rozwijam / wyszukiwanie / indeks / silnik / silnik wyszukiwania |
| Dzisiaj jadę na most nad rzeką Jangcy w Nankinie. Jutro będę robić test w Tokio. | dzisiaj / jechać / Nankin / most nad rzeką Jangcy / jutro / は / Tokio / w / test / robić / będę | dzisiaj / jechać / Nankin / Nankin / Jangcy / most / most nad rzeką Jangcy / jutro / は / Tokio / w / Tes / to / test / robić / będę |
| Silnik wyszukiwania w chińskim tradycyjnym i system bazy danych sztucznej inteligencji | chiński / tradycyjny / wyszukiwanie / silnik / i / sztuczna inteligencja / baza danych / system | chiński / tradycyjny / wyszukiwanie / silnik / i / sztuczna / inteligencja / sztuczna inteligencja / dane / baza danych / system |
| Administracja Tajpeju promuje kolej dużych prędkości i technologię przetwarzania języka naturalnego | Tajpej / administracja / promuje / kolej dużych prędkości / i / język naturalny / przetwarzanie / technologia | Tajpej / Tajpej / administracja / promuje / szybka / kolej / kolej dużych prędkości / i / naturalny / język / język naturalny / przetwarzanie / technologia |
| Silnik wyszukiwania mieszany z chińskim tradycyjnym, japońskim testem oraz Rust 1.85 | tradycyjny / chiński / z / japoński / język / test / oraz / Rust / 1.85 / mieszany / wyszukiwanie / silnik | tradycyjny / chiński / z / japoński / język / Tes / to / test / oraz / Rust / 1.85 / mieszany / wyszukiwanie / silnik |

Nowe słowa oraz współczesne popularne terminy z mediów społecznościowych mogą być naturalnie tokenizowane bez ręcznych reguł (np. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). W przypadku specjalistycznych terminów międzykryptograficznych, takich jak `C++`, `Rust语言`, `GPT-4o模型`, można je bezpośrednio zablokować jako całe wyrazy za pomocą prezbudowanego słownika użytkownika `.mdict` (patrz pkt 4 poprzedniej sekcji).

## Algorytm i projekt

- Kategoryzacja liniowa punktowa z wektorowaniem blokowym (PLC): wzorując się na [Vaporetto](https://arxiv.org/abs/2406.17185), modelujemy tokenizację jako liniowe punktowanie każdego interwału między znakami, w pełni eliminując siatkę Viterbiego oraz dynamiczne tablice alokowane w obszarze heap. Standardowa ścieżka stosuje stały, ciągły bufor stosowy o 128 slotach oraz masowe wyznaczanie granic przez przycięcie prefiksów za pomocą `i16x8` z [fearless_simd](https://crates.io/crates/fearless_simd); czyste krótkie zdania składające się wyłącznie z znaków BMP przechodzą dodatkowo do ultralekkiej szybkiej ścieżki stosowej, dekodując bezpośrednio krokami po 3 bajty, z uprzednio złożonymi biasami typu `HAN4`, a w warunkach, w których matematycznie udowodniono brak przepełnienia `i16`, akumulacja odbywa się pojedynczą instrukcją `wrapping_add`, z dodatkową pamięcią roboczą stałą $O(1)$. Tryb `Search` ponownie wykorzystuje wyniki trafień w słowniku 2/3-znakowym zapisane w fazie punktowania do masek bitowych `u64`/`u128`, eliminując powtórną konsultację tablicy dla długich słów.
- 8-slotowe SWAR SwissTable scalone drzewo prefiksowe (`FusedTrie`): wagi pojedynczych znaków, wagi ngramów 2/3 oraz dopasowanie prefiksów słowników dwupoziomowych łączy się w jednej statycznej strukturze bez kopiowania, z weryfikacją po stałych grupach slotów w fazie ładowania, eliminując koszty segmentacji i dzielenia w gorącej ścieżce. Znaki BMP w strefie gorącej mapuje się bezpośrednio tablicą do kompaktowego 14-bitowego ID znaku w jednym kroku; 4-bajtowa tabela wag pojedynczych znaków stale mieści się w pamięci podręcznej L1; sloty przejść o głębokości ≥ 2 stosują równoległe porównanie 7-bitowych etykiet SWAR bez przeniesienia w grupach po 8 slotów `u64`; około 95% nieudanych zapytań kończy się natychmiast po załadowaniu bajtu kontrolnego pojedynczego znaku, nie dotykając głównej tabeli slotów; węzły wewnętrzne dodatkowo zawierają 20-bitowy filtr Bloom dla węzłów podrzędnych oraz 2-bitowy wskaźnik poziomu silności słownika, w połączeniu z wyprzedzającym wczytywaniem programowym o 4 znaki do przodu, maskującym opóźnienia dostępu do
- SIMD skanowanie granic zdań i routing międzykulturowy: dokumenty bez furigany są przez `fearless_simd` `u8x16` szybko identyfikowane całościowo, pomijając segmentację zdań; interpunkcja CJK i pełnoliterowe symbole omijają powolne tablice Unicode przez szybką ścieżkę przedziałową; dokumenty z furigana łączą kana z 515 wzajemnie wykluczającymi się znakami kanji/japońskimi (bitmapa `[u64; 328]` o stałym rozmiarze w czasie kompilacji `O(1)`) do automatycznego wyznaczania routingu segmentacji chińskiej, japońskiej lub mieszanej wewnątrz zdania.
- Złączona abstrakcja zero-kosztowego traitu: `Cut` łączy wejścia `MCUT`, `Cutter`, `PlcSegmenter`; `LangCut` i `LangPack` rozszerzają nowy język przez generyczny łańcuch kompilacji `LangChain<L, E>` (lub przekrój/`Vec`), zerorozmiarowy placeholder `NoLang::IS_EMPTY` eliminuje zbędne gałęzie w czasie kompilacji.
- Formaty binarne `.mcut` i `.mdict`: `.mcut` (80-bajtowy nagłówek pliku zawierający 30 bajtów dwupoziomowych wag słownika + tablicę typów + `FusedTrie`) i `.mdict` (32-bajtowy nagłówek + znaczniki mieszanych skryptów + minimalny DAG FST Daciuka) mają magic bytes, walidację przekroczenia granic przy załadowaniu oraz sumę kontrolną `ihash::hash32`; po pomyślnej walidacji można odnosić się do nich zero-copy.

## Trening offline i wstępnie zbudowane słowniki

Prezbudowane słowniki są stale iterowane, a korpus aktualizowany szybciej niż w przypadku tradycyjnych statycznych baz słów: oprócz podstawowych korpusów `Ultra-FineWeb-zh`, `FineWeb-2` i Universal Dependencies, system łączy się z rzeczywistymi popularnymi terminami w czasie rzeczywistym z [Bluesky](https://bsky.network/), dzięki czemu współczesne nowe słowa, takie jak `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥`, są precyzyjnie tokenizowane od razu po wyjęciu z pudełka.

Pełne korpuses, crawlery i narzędzia trenujące są niezależnie hostowane w [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Zbieranie korpusu społecznościowego oparte na PageRank (`mcut_train crawl`): łączenie strumieni na żywo z tematycznymi ziarnami w celu budowania wielojęzycznego grafu relacji obserwacji; przesiewanie aktywnych kont za pomocą tematu-czułliwego Personalized PageRank (domyślnie `min_follower = 10`, dla uproszczonego i tradycyjnego chińskiego bez limitu — zapisz wszystko, co jest dostępne); po wyłączeniu kont o niskiej liczbie postów i kont z fałszywą obserwacją, dane są przechowywane w katalogach językowych `data/{zh,zh-TW,ja,th}` w jednym pliku [NestedText](https://nestedtext.org/)(`.nt`) na osobę; przed zapisem wykonywana jest automatyczna deduplikacja oryginalnych postów i SimHash w ramach pojedynczego autora oraz obsługa inkrementalnych aktualizacji od `last_rkey`.
- Semantyczne hashowanie deduplikacji (`mcut_train dedup`): 64-bitowy Charikar SimHash i 5-segmentowe LSH (odległość Hamminga ≤ 4 jako podobieństwo) do deduplikacji między postami i dzielenia na niezależne zdania, z jednoczesnym wygenerowaniem strumienia korpusu z identyfikacją autora do pomiaru rozkładu między autorami.
- Dwustrumieniowe bezwzorcowe wykrywanie nowych wyrazów (`mcut_train mine`): fuzja korpusu wieloshardowego z sieci i strumienia społecznego wielu autorów, łącznie z PMI (wzajemna informacja Min-Split), entropią gałęzi lewej/prawej ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), liczbą rodzajów sąsiedztwa ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) i korekcją absorpcji podwyrazów C-value do wykrywania nowych słów, z filtrowaniem fragmentów i szumu przez `filter/*.txt` i audyt słownika.
- Granice kategorii leksykalnych AutoPhrase + słownictwowy MDL EM autodystylacja (`mcut_train em-segment`): czerpiąc z [AutoPhrase](https://arxiv.org/abs/1702.04457) i Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), jedynie nowo wykryte wyrazy o wysokiej spójności, które przeszły weryfikację granic kategorii i zysku kompresji słownictwowego MDL, są włączane do słownika; wykonywane są 3 rundy EM Viterbi re-segmentacji i fuzja z rzeczywistymi neologizmami chińskimi tradycyjnymi przez OpenCC (`s2twp`/`s2hk`), generując dwupoziomowy słownik rdzeniowy/rozszerzony.
- Liniowy SVM L1-L2 i przycinanie wpływu (`mcut_train train`): rozwiązywanie L1-regularizowanego L2-loss liniowego SVM metodą spadku współrzędnych, selekcja n-gramów o wysokiej stopie zwrotu wg wagowanego wpływu $\sum |w| \cdot \sqrt{f}$ i kwantyzacja pakietowa do `.mcut`.

Gdy konieczne jest okresowe pobieranie najnowszych korpusów społecznych i ponowny trening/słownik, wykonaj poniższe kroki:

```bash
# 1. Sklonuj niezależne korpuses i repozytorium treningowe
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Przyrostowe pobieranie najnowszych korpusów Bluesky (PageRank) do data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semantyczna deduplikacja, dwustrumieniowe wykrywanie nowych wyrazów, EM re-segmentacja i ponowny trening 6 modeli do mcut_dict
./script/train_all.sh

# 4. Audyt nowych słów OOV i porównanie segmentacji starych/nowych modeli (dodaj szumowe wyrazy do filter/zh.txt i uruchom ponownie)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Skompiluj słownik tekstowy do zero-copy binarnego .mdict lub wyświetl statystyki modelu/słownika
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Szczegóły testów wydajności

${ ./bench/detail.md }
