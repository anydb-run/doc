# mcut

Zero-copy, lavt minneforbruk, høy gjennomstrømning og støtte for flerspråklig blanding (forenklet kinesisk, tradisjonell kinesisk, japansk, thai osv.) – et segmenteringsbibliotek for fulltekstsøk, utheving og posisjonering samt ressursbegrensede scenarier.

Nye ord og moderne sosiale moteord kan segmenteres naturlig uten manuelle regler (f.eks. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). For domenespesifikke ord på tvers av skriftsystemer som `C++`, `Rust语言`, `GPT-4o模型`, kan hele ord låses direkte via en forhåndsbygd `.mdict`-brukerordbok.

Eksponerer kun et enhetlig flerspråklig autodeteksjonsgrensesnitt: både den klare-til-bruk globale instansen `MCUT` og den konfigurerbare `Cutter::builder()` implementerer det nullkostnad statisk dispatchede trait `Cut`. Kjernelogikk-crate `mcut` er fullstendig adskilt fra valgfrie modellpakker delt per språk (standard innebygger stort ordforråd, alternativt lite ordforråd eller fullstendig fjernet/ekstern montering); alle moduler mappes on-demand via `&'static [u8]` skrivebeskyttede slices med side-feil-mapping, null heap-allokering ved kald start, inferanse bruker ren hanzi-stakk raske sti + `fearless_simd` vektorisert grenseavgjørelse, `cut_each` i stabil drift med null heap-allokering, hele biblioteket `#![forbid(unsafe_code)]`.

## Ytelsesvurdering

${ ./bench.md }

## Bruk og tokeniseringsmoduser

Eksempelet nedenfor følger samme logikk som [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Global MCUT-instans klar til bruk demonstrerer presis-, full- og søkemode
  let text = "Nanjing-byens Yangtze-bro";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Automatisk gjenkjenning av blandede språk, tradisjonell kinesisk og engelsk/tall/versjonsidentifikatorer
  let mixed = "Enhetstest av Qdrant-kode, Rust 1.85 støtter UTF-8 og GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Tradisjonell kinesisk, japansk test og Rust 1.85 blanda søkemotor";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Strømflytende utdata med null heap-allokering, med bevarte byte-forskyvninger for hvitte rom og interpunkter
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hei, verda 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Forhåndsbygd .mdict nullkopi-brukerleksikonoverskriving (støtter kryss-skript spesialord som Rust-språket / GPT-4o-modellen)
  let owned = OwnedUserDict::from_word_li(["Rust-språk", "GPT-4o-modell"]).expect("gyldig brukerordbok");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Jeg liker å bruke Rust-språk til å kalle GPT-4o-modell", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Tilføyer nytt språk via LangCut, beholder innebygd flerspråklig blandingrute
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hei ສະບາຍດີ Nanjing-byen!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Viser zerokopiering tommodell statistikk
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Tokeniseringsmoduser

- `CutMode::Precise`: En-pass optimal segmentering basert på punktvis grensepoeng, med hensyn til thai TCC sylable-klusterbeskyttelse og brukerordbok faste grenser.
- `CutMode::Search`: I tillegg til presise ord, tilføyer 2/3-tegns underord for ord lengre enn 2 tegn som treffes i ordboken; lange ukjente ord som ikke treffes som underord i ordboken splittes ved svake grenser basert på negativ terskelverdi og gis som originalt, for å forbedre invertert indeksgjenfinning i søkemotorer.
- `CutMode::Full`: Enumerer alle ordbok prefikssammenfall (inkludert korskript-brukerordbøker), egnet for ordbok-treffanalyse; hanzi uten ordboktreff segmenteres per enkelt tegn, japansk per fine skript-segment, thai per TCC-kluster som fallback.

Ikke-mellomrom-separerte språkfamilier (koreansk, engelsk, russisk, arabisk, gresk, hebraisk, devanagari osv.) bevarer automatisk intern-ord apostrofer, bindestreker, understreker og tusentalls-/desimalpunkt-forbindelser (f.eks. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`) i presis og søkemode; tall markeres enhetlig som `TokenKind::Number`.

### Ordforråds-lagdeling og funksjonstrimming

Modellvekter er delt i 6 nullavhengige `#![no_std]` data-crate per «språk × størrelse», streng gate-controllert via `dep:` for on-demand hentning; ved senere oppgradering av kun algoritme-crate trenger man ikke gjenhentne ordbokdata. Når stor/liten funksjon for samme språk er aktivert samtidig (f.eks. `--all-features` eller blanding av flere avhengigheter), velges stort ordforråd prioritert additivt og lenkeren utfører dødkodesletting av lite ordforråd:

| Funksjon / ordforråds-pakke | Ordforråd / slot-størrelse | Originalstørrelse | Kompresjon nedlastning (`gz`) | Beholdt evaluering `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, standard) | 158 000 ord / 328 032 slot | 4,15 MiB | 2,12 MiB | forenklet `0.9804` (grense `0.9930`) · tradisjonell `0.9591` |
| `mcut_ja` (`ja`, standard) | 60 000 ord / 161 960 slot | 2,09 MiB | 1,03 MiB | japansk `0.9843` (grense `0.9943`) |
| `mcut_th` (`th`, standard) | 35 000 ord / 158 360 slot | 1,99 MiB | 1,00 MiB | thai `0.9214` (grense `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48 000 ord / 101 360 slot | 1,35 MiB | 0,68 MiB | forenklet `0.9162` (grense `0.9695`) · tradisjonell `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25 000 ord / 60 328 slot | 0,82 MiB | 0,39 MiB | japansk `0.9816` (grense `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24 000 ord / 108 576 slot | 1,37 MiB | 0,68 MiB | thai `0.9015` (grense `0.9629`) |

- Standardfunksjoner: `default = ["global", "lg"]` (aktiverer global `MCUT` og store ordblagger for `zh`/`ja`/`th`, i alt `8,23 MiB` rå data / `4,15 MiB` ved `gz`-nedlasting).
- Lettvekts edge-bygg: `default-features = false, features = ["global", "sm"]` (små ordlister for tre språk; til sammen `3.54 MiB` rå / `1.76 MiB` `gz`-nedlasting).
- Språkspesifikk trimming og blanding: støtter enkelt `zh`, eller blanding som `["global", "zh", "ja-sm"]`.
- Ekstern null-innleiring: `default-features = false` innebyr ingen modeller eller `MCUT` i det hele, kombinert med `Model::from_slice` / `UserDict::from_slice` for direkte zerokopiering-mapping av kjører-tids `mmap` slices; når et språk overskrives via `Cutter::builder().with_model(model)`, tilsvarende innebygde `.rodata` sider blir aldri tilgangt.

## Tokeniseringsresultater for vanlige kinesiske setninger

Følgende er `mcut_bench -- --sample` målte `MCUT`-utdata for vanlige kinesiske tvetydige setninger, tradisjonelle setninger og flerspråklige blandede setninger:

| Original | Presis-modus | Søk-modus |
|---|---|---|
| Nanjing-byens Yangtze-bro | Nanjing-byen / Yangtze-bro | Nanjing / Nanjing-byen / Yangtze / bro / Yangtze-bro |
| De som er gift og de som ennå ikke er gift | gift / de / og / ennå ikke / gift / de | gift / de / og / ennå ikke / gift / de |
| Forskning på livets opprinnelse | forskning / liv / ets / opprinnelse | forskning / liv / ets / opprinnelse |
| Bordeball-aauksjonen er ferdig | bordeball / auksjon / ferdig | bord / bordeball / auksjon / ferdig |
| Regnvær holder gjester, vær holder folk eller holder ikke | regnvær / holde / gjest / vær / holde folk / holder ikke | regn / regnvær / regnvær / holde / gjest / vær / holde folk / holder ikke |
| Informasjons- og kommunikasjonsdirektoratets kontorsjef må hver måned personlig instruere underavdelingene om installering av tekniske enheter som 24-ports byttebrikker | info / komm / kontorsjef / hver / måned / gjennomgå / underavd / avdeling / alle / må / muntlig / instruere / 24 / ports / byttebrikke / etc / teknisk / enheter / sin / installering / arbeid | info / komm / kontorsjef / hver / måned / gjennomgå / underavd / avdeling / alle / må / muntlig / instruere / 24 / ports / bytte / byttebrikke / etc / teknologi / teknisk / enheter / sin / installering / arbeid |
| Kinas folkebank kunngjør senking av reservekravsatsen | Kinas folkebank / kunngjør / senker / innskudd / reservekrav / sats | Kina / kinesere / folk / bank / kinesere / Kinas folkebank / kunngjør / senker / innskudd / forberedelse / reservekrav / sats |
| Rust 1.85 støtter UTF-8, GPT-4o og v1.20.3 høyytelses fulltekstsøk | Rust / 1.85 / støtter / UTF-8 / GPT-4o / og / v1.20.3 / høyytelse / fulltekst / søk | Rust / 1.85 / støtter / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / og / v1.20.3 / v1 / 20 / 3 / ytelse / høyytelse / fulltekst / søk |
| Jeg bruker C++ og Rust-språk til å utvikle søkemotor | jeg / bruker / C / og / Rust / språk / utvikle / søkemotor | jeg / bruker / C / og / Rust / språk / utvikle / søk / indeks / motor / søkemotor |
| I dag går jeg til Nanjing-byens Yangtze-bro. I morgen tester vi i Tokyo. | i dag / gå / Nanjing-byen / Yangtze-bro / i morgen / er / Tokyo / i / test / gjør / formell | i dag / gå / Nanjing / Nanjing-byen / Yangtze / bro / Yangtze-bro / i morgen / er / Tokyo / i / tes / to / test / gjør / formell |
| Tradisjonell kinesisk søkemotor og kunstig intelligens databasystem | tradisjonell / kinesisk / søk / motor / og / kunstig intelligens / database / system | tradisjonell / kinesisk / søk / motor / og / kunstig / intelligens / kunstig intelligens / data / database / system |
| Taipei-byens regjering fremmer høyhastighetsbane og naturlig språkbehandlingsteknologi | Taipei-byen / regjering / fremme / høyhastighetsbane / og / naturlig språk / behandling / teknologi | Taipei / Taipei-byen / regjering / fremme / høyhastighet / bane / høyhastighetsbane / og / naturlig / språk / naturlig språk / behandling / teknologi |
| Tradisjonell kinesisk og japansk språktest samt Rust 1.85 blanda søkemotor | Tradisjonell / kinesisk / og / japansk / språk / test / og / Rust / 1.85 / blanda / søk / motor | Tradisjonell / kinesisk / og / japansk / språk / tes / to / test / og / Rust / 1.85 / blanda / søk / motor |

Nye ord og nåtids sosiale trendord segmenteres også naturlig uten manuelle regler (f.eks. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). For fagord som krysser skriftsystem, f.eks. `C++`, `Rust语言`, `GPT-4o模型`, kan hele ordet låses direkte ved hjelp av en forutbygd `.mdict`-brukerordbok (se steg 4 i foregående avsnitt).

## Algoritme og design

- Block-vectorisert punktvis lineær klassifisering (PLC): Inspirert av [Vaporetto](https://arxiv.org/abs/2406.17185) modelleres tokenisering som lineær scoring ved hvert tegnintervall, noe som fullstendig eliminerer Viterbi-gitter og heap-allocerte dynamiske arrayer. Den konvensjonelle stien benytter en fast 128-plass kontinuerlig stakkbuffer og [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` forgresskutt-parti-grenseavgjørelse; korte setninger med rene BMP-hankarakterer faller ytterligere inn på en minimal stakk-snarpsti med direkte 3-byteskritt-dekoding, for-hellete `HAN4`-typebias, og forutsetter matematisk bevist fravær av `i16`-overflow ved bruk av enkininstruks `wrapping_add`-akkumulasjon, med konstant $O(1)$ ekstra arbeidsminne. `Search`-modus gjenbruker 2/3-tegns ordbok-treffresultater som er registrert i `u64`/`u128`-bitmasker under scoringfasen, og unngår sekundær oppslåging for lange ord.
- 8-plass SWAR SwissTable-fusert prefixetre (`FusedTrie`): Fuserer enkelttegnsvekter, 2/3-gram-vekter og to-nivåers ordbok prefixegjenkjenning i samme statiske nullkopieringsstruktur, med validering per faste plassgrupper under lastning for å unngå segmentering og delingsoverhead på varmsti. Varmsons BMP-hankarakterer mapperes i ett steg til kompakt 14-biters tegn-ID via direkte indeksert array; 4-bytes enkelttegn-vekttabell holderstendig i L1-cache; transisjeplasser med dype ≥ 2 bruker `u64`-båreles SWAR 7-biters etiketter i grupper på 8 plasser for parallell sammenligning, der cirka 95 % av bomspørringene avsluttes umiddelbart etter at kontrollbyte for enkelttegn er lastet, uten å berøre hovedplassetabellen; interne noder inneholder dessuten 20-biters barn-Bloomfilter og 2-biters ordbok styrke/nivå-bit, kombinert med programvarebasert forhenting 4 ord i forveien for å dekke minneaksessforsinkelse.
- SIMD setningsgrense-scanning og korskript-routing: Dokumenter uten kana avgjøres via `fearless_simd` `u8x16` hele-segment raske avgjørelse som hopper direkte over setningsvis segmentering, CJK interpunkter og fullbredde symboler via intervall raske sti unngår Unicode sakte-tabell søking; dokumenter med kana kombinerer kana og 515 gjensidig eksklusive kinesisk-japanske hanzi (`O(1)` kompilertid `[u64; 328]` bit-mappekke) for automatisk avgjørelse kinesisk, japansk eller blanded intra-setnings segmenteringsrute.
- Enhetlig nullkostnad trait-abstraksjon: `Cut` unifierer `MCUT`, `Cutter`, `PlcSegmenter` innganger, `LangCut` og `LangPack` utvider nye språk via kompilertid generisk kjede `LangChain<L, E>` (eller slice/`Vec`), null-størrelse placeholder `NoLang::IS_EMPTY` eliminerer unødvendige grener ved kompilertid.
- `.mcut` og `.mdict` binærformater: `.mcut` (80-bytt filhode inneholder 30-bytt to-nivå ordbok vekter + type-tabell + `FusedTrie`) og `.mdict` (32-bytt filhode + blanded skriptmarkør + Daciuk minimal syklisk FST) har begge magisk tall, lastetid out-of-range validering og `ihash::hash32` kontrollsum, etter validering kan refereres med zerokopiering.

## Avslått trening og forhåndskompilert ordbok

De forutbygde ordbøkene itereres kontinuerlig, og korpuset holder seg oppdatert i forhold til tradisjonelle statiske ordbøker: ut over grunnkorpusene fra `Ultra-FineWeb-zh`, `FineWeb-2` og Universal Dependencies, integreres også sanntidstrendord fra det ekte sosiale nettverket [Bluesky](https://bsky.network/), slik at nåtidsnye ord som `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` segmenteres nøyaktig rett ut av boksen.

Det fullstendige korpuset, crawlerne og treningsverktøyene er hostet separat i [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- PageRank-basert innsamling av sosialt korpus (`mcut_train crawl`): Bygger flerspråklige følger-relasjonsgrafer ved å kombinere live-strømmer og emnefrø, filtrerer aktive kontoer med emnesensitiv Personalized PageRank (standard `min_follower = 10`, ingen øvre grense for forenklet/tradisjonell kinesisk – fanges så mye som tilgjengelig), og etter filtrering av kontoer med lav aktivitet og fake-følgere lagres dataene i språkbaserte mapper i `data/{zh,zh-TW,ja,th}` med én [NestedText](https://nestedtext.org/) (`.nt`)-fil per person; før skriving utføres automatisk SimHash-deduplisering av originale innlegg innenfor hver forfatter, og inkrementell oppdatering fra siste `last_rkey` støttes.
- Semantisk hash-deduplisering (`mcut_train dedup`): bruker 64-biters Charikar SimHash og 5-bånds LSH (Hamming-avstand på høyst 4 regnes som lik) for å deduplisere på tvers av innlegg og dele opp i uavhengige setningsenheter; sender samtidig ut en korpusstrøm med forfatteridentifikator for å måle fordelingen på tvers av forfattere.
- Tostrøms uovervåket nyordutvinning (`mcut_train mine`): kombinerer nettkorpuser fra flere shards med sosiale korpusstrømmer fra flere forfattere; oppdager nye ord ved å kombinere Min-Split punktvis gjensidig informasjon (PMI), venstre/høyre forgreningsentropi ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), antall naboarter ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) og C-value-substrengabsorpsjon med korreksjon; filtrerer bort fragmenter og støy via `filter/*.txt` og manuell ordlisteaudit.
- AutoPhrase-ordklassegrenser + ordnivå MDL EM-selvdestillasjon (`mcut_train em-segment`): inspirert av [AutoPhrase](https://arxiv.org/abs/1702.04457) og Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)); bare nye ord med høy kohesjon som består testen med ordklassegrenser og ordnivå MDL-kompresjonsgevinst, tas med i ordlisten; kjører 3 runder med EM Viterbi-resegmentering og genererer, ved å fusionere med reelle nye sosiale ord på tradisjonell kinesisk via OpenCC (`s2twp`/`s2hk`), to nivåer av kjerne-/utvidelsesordlister.
- L1-L2 lineær SVM og innflytelsesbasert beskjæring (`mcut_train train`): løser L1-regulert L2-loss lineær SVM med koordinatnedstigning; velger ut n-gram med høy avkastning etter frekvensvektet innflytelse $\sum |w| \cdot \sqrt{f}$ og kvantiserer og pakker dem til `.mcut`.

Når du jevnlig må hente inn det nyeste sosiale korpuset og trene på nytt for å oppdatere ordboken, følg trinnene nedenfor:

```bash
# 1. Klon det separate korpus- og treningsrepoet
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Inkrementell PageRank-basert innhenting av nyeste Bluesky-korpus til data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semantisk hash-deduplisering, tostrøms nyordutvinning, EM-resegmentering og trening på nytt av 6 modellnivåer til mcut_dict
./script/train_all.sh

# 4. Revider den nye OOV-ordlisten og sammenlign segmenteringen mellom gammel og ny modell (legg støyord til filter/zh.txt og kjør på nytt)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Kompiler tekstordboken til en zero-copy .mdict binærordbok, eller vis modell-/ordbokstatistikk
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Ytelsesvurdering detaljer

${ ./bench/detail.md }
