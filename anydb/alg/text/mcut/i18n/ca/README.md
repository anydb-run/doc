# mcut

Sense còpia, memòria mínima, alt rendiment i suport per a barreja multilingüe (xinès simplificat, xinès tradicional, japonès, tailandès, etc.) en el lèxic de tokenització, orientat a la recuperació de text complet, la localització de ressaltat i els escenaris amb recursos limitats.

Paraules noves i termes de moda actuals a xarxes socials es segmenten naturalment sense necessitat de regles manuals (p. ex. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Per a termes tècnics transscript com `C++`, `Rust语言`, `GPT-4o模型`, es pot bloquejar la paraula sencera mitjançant un lèxic d'usuari `.mdict` preconstruït.

Només s'exposa una interfície unificada de reconeixement automàtic de múltiples idiomes: la instància global llesta per a l'ús `MCUT` i el constructor configurable `Cutter::builder()` implementen tots dos el trait de distribució estàtica amb cost zero `Cut`. El crate de lògica nuclear `mcut` està completament desacoblat dels paquets de model opcionals dividits per llengua (incrusta el lèxic gran per defecte, amb l'opció de lèxic petit o eliminació total amb muntatge extern); tots els models s'aparen mitjançant solapes de pàgines sota demanda com a solapes de lectura només `&'static [u8]`, amb assignació de pila zero en l'arrefredament, inferència amb camí ràpid de pila per a caràcters xinesos purs + determinació de froneres vectoritzada amb `fearless_simd`, assignació de pila zero en l'estat estacionari de `cut_each`, i tot el llibre marcat amb `#![forbid(unsafe_code)]`.

## Avaluació de rendiment

${ ./bench.md }

## Ús i modes de segmentació

L’exemple següent segueix la mateixa lògica que [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Demonstració de la instància global llesta per a l'ús MCUT amb els modes precís, segmentació completa i cerca
  let text = "Gran Pont del Iangtze a Nanjing";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Reconeixement automàtic d'idiomes barrejats, xinès tradicional i identificadors en anglès/números/versions
  let mixed = "Proves unitàries amb el codi de Qdrant, Rust 1.85 admet UTF-8 i GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Xinès tradicional, proves de japonès i motor de cerca mixt amb Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Sortida en flux amb assignació de pila zero, conservant les desviacions de bytes d'espais i puntuació
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, món 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Preconstrucció de .mdict amb cobertura de diccionari d'usuari de còpia zero (admet paraules tècniques transidiomàtiques com Rust / GPT-4o, etc.)
  let owned = OwnedUserDict::from_word_li(["llenguatge Rust", "model GPT-4o"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("M'agrada utilitzar el llenguatge Rust per invocar el model GPT-4o", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Connexió de noves llengües mitjançant LangCut, mantenint la ruta interna de barreja multilingüe
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Consulta de les estadístiques del model buit sense còpia
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Modes de segmentació

- `CutMode::Precise`: segmentació òptima en un sol pas segons la puntuació de frontera per punt, amb protecció de clústers sílàbics TCC en tailandès i froneres dures del lèxic d'usuari.
- `CutMode::Search`: a partir de paraules precises, afegeix subparaules de 2/3 caràcters que coincideixen amb el lèxic per a paraules de longitud superior a 2 caràcters; les paraules desconegudes llargues sense coincidència al lèxic es divideixen per froneres febles segons un llindar negatiu i es retorna la paraula original, millorant la recuperació invertida del motor de cerca.
- `CutMode::Full`: enumera totes les coincidències de prefix del lèxic (inclòs el lèxic d'usuari transscript), adequat per a l'anàlisi de coincidències del lèxic; els caràcters xinesos sense coincidència es retrocedeixen a caràcter únic, el japonès a segments de script fi i el tailandès a clústers TCC.

Les famílies d'idiomes sense separació per espais (coreà, anglès, rus, àrab, grec, hebreu, devanagari, etc.) automàticament conserven en els modes precís i cerca els apòstrofs, guions, subrallats i connectors de milers/desimal dins de paraula (p. ex. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), i els números es marquen uniformement com a `TokenKind::Number`.

### Distribució per nivells dels lèxics i retall de característiques

Les pesades del model es divideixen per «llengua × escala» en 6 crades de dades `#![no_std]` sense dependències, controlades estrictament per `dep:` per a l'extracció sota demanda; quan només s'actualitza el crate d'algoritme no cal tornar a descarregar les dades del lèxic. Quan les característiques gran/petit de la mateixa llengua s'activen simultàniament (p. ex. `--all-features` o barreja de dependències de múltiples parts), s'aplica prioritat additiva per al lèxic gran i l'enllaçador elimina el lèxic petit per a codi mort:

| Característica / paquet de lèxic | Escala del lèxic / llocs | Mida original | Descàrrega comprimida (`gz`) | `word_F1` de l'avaluació |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, per defecte) | 158,000 paraules / 328,032 eslotes | 4,15 MiB | 2,12 MiB | Xinès simpl. `0.9804` (frontera `0.9930`) · Xinès trad. `0.9591` |
| `mcut_ja` (`ja`, per defecte) | 60,000 paraules / 161,960 eslotes | 2,09 MiB | 1,03 MiB | Japonès `0.9843` (frontera `0.9943`) |
| `mcut_th` (`th`, per defecte) | 35,000 paraules / 158,360 eslotes | 1,99 MiB | 1,00 MiB | Tailandès `0.9214` (frontera `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48,000 paraules / 101,360 eslotes | 1,35 MiB | 0,68 MiB | Xinès simpl. `0.9162` (frontera `0.9695`) · Xinès trad. `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25,000 paraules / 60,328 eslotes | 0,82 MiB | 0,39 MiB | Japonès `0.9816` (frontera `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24,000 paraules / 108,576 eslotes | 1,37 MiB | 0,68 MiB | Tailandès `0.9015` (frontera `0.9629`) |

- Característiques per defecte: `default = ["global", "lg"]` (activa el `MCUT` global i els lèxicx grans de `zh`/`ja`/`th`; total de les tres llengües: `8,23 MiB` crú / `4,15 MiB` descàrrega `gz`).
- Construcció lligera per a entorns d'extrem: `default-features = false, features = ["global", "sm"]` (total de lèxics petits de les tres llengües `3.54 MiB` originals / `1.76 MiB` descàrrega `gz`).
- Retall i barreja per llengua: s'admet activar només `zh` o barrejar com `["global", "zh", "ja-sm"]`.
- Incrustació externa zero: `default-features = false` no incrusta cap model ni `MCUT`; combinat amb `Model::from_slice` / `UserDict::from_slice` es mapeja directament sense còpia solapes de `mmap` en temps d'execució; quan es substitueix una llengua mitjançant `Cutter::builder().with_model(model)`, les pàgines internes `.rodata` corresponents no s'accedeixen en absolut.

## Resultats de segmentació de frases habituals en xinès

A continuació s'amostran les sortides reals de `mcut_bench -- --sample` per a `MCUT` en frases xineses amb ambigüitat, frases tradicionals i frases amb barreja multilingüe:

| Original | Mode Precise | Mode Search |
|---|---|---|
| Pont de Nansing sobre el Iangtzé | Nansing / Pont del Iangtzé | Nansing / Nansing / Iangtzé / pont / Pont del Iangtzé |
| Els casats i els que encara no ho són | casar-se / de / i / encara no / casar-se / de | casar-se / de / i / encara no / casar-se / de |
| Recerca de l'origen de la vida | recerca / vida / de / origen | recerca / vida / de / origen |
| La subhasta de pilotes de ping-pong ha acabat | pilota de ping-pong / subhasta / acabada | ping / pilota de ping-pong / subhasta / acabada |
| Dia de pluja retenir visitants el temps retenir o no | dia de pluja / retenir / visitant / temps / retenir-la / no retenir | pluja / dia de pluja / dia de pluja retenir / retenir / visitant / temps / retenir-la / no retenir |
La funcionària de la Comissió d'Indústria i Tecnologia de la Informació ha d'explicar personalment cada mes, en visitar els departaments subordinats, la instal·lació de dispositius tècnics com ara commutadors de 24 ports.
Banc Popular de la Xina anuncia la reducció del coeficient de reserves obligatòries.
Rust 1.85 admet UTF-8, GPT-4o i v1.20.3 per a una recuperació de text complet d'alt rendiment.
He desenvolupat un motor de cerca utilitzant els llenguatges C++ i Rust.
Aujourd'hui, anem al pont del riu Iang-Tsé de Nanjing. Demà faré una prova a Tòquio.
Motor de cerca en xinès tradicional i sistema de base de dades d'intel·ligència artificial.
L'ajuntament de Taipei impulsa el ferrocarril d'alta velocitat i la tecnologia de processament del llenguatge natural.
| Motor de cerca mixta de xinès tradicional, japonès テスト i Rust 1.85 | tradicional / xinès / i / japonès / llengua / テスト / i / Rust / 1.85 / mixta / cerca / motor | tradicional / xinès / i / japonès / llengua / テス / スト / テスト / i / Rust / 1.85 / mixta / cerca / motor |

Les paraules noves i els termes en tendència de les xarxes socials contemporànies es segmenten naturalment sense necessitat de regles manuals (com per exemple `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Per als termes de domini interscriptura com `C++`, `Rust语言`, `GPT-4o模型`, es pot bloquejar la paraula sencera directament mitjançant un diccionari d'usuari `.mdict` preconstruït (vegeu el pas 4 de la secció anterior).

## Algoritme i disseny

- Classificació lineal puntual vectoritzada per blocs (PLC): s'inspira en [Vaporetto](https://arxiv.org/abs/2406.17185) per modelitzar la tokenització com a puntuació lineal en cada buida intercaràcters, eliminant de manera definitiva la graella de Viterbi i els arrays dinàmics de pila. La ruta habitual utilitza un búfer de pila contínua de 128 slots fixos i el tall per prefix amb `i16x8` de [fearless_simd](https://crates.io/crates/fearless_simd) per al judici de límits per lots; les frases curtes de kanjis purament BMP cauen a més en la via ràpida mínima de pila, decodificant directament amb pas de 3 bytes, amb biaixs de tipus `HAN4` plegats prèviament, i, sota la premissa matemàticament demostrada d'absence de desbordament de `i16`, acumulant amb `wrapping_add` d'una sola instrucció, amb memòria de treball addicional constant $O(1)$. El mode `Search` reutilitza els resultats de coincidències del diccionari de 2/3 caràcters registrats en màscares de bits `u64`/`u128` durant l'etapa de puntuació, evitant la segona consulta de taula per a paraules llargues.
- Arbre de prefixos fusionat SwissTable SWAR de 8 slots (`FusedTrie`): fusiona els pesos de caràcter únic, els pesos de 2/3-grams i la coincidència de prefixos del diccionari de doble nivell en una mateixa estructura estàtica de còpia zero, validant per taques de grups de slots fixos durant l'etapa de càrrega per evitar la sobrecostos de segmentació i divisió a la ruta calenta. Els kanjis de la zona calenta BMP es mapegen en un sol pas a un ID de caràcter compacte de 14 bits mitjançant un array d'accés directe; la taula de pesos de caràcter únic de 4 bytes resideix permanentment a la memòria L1; els slots de transició de profunditat ≥ 2 utilitzen comparació concurrent d'etiquetes SWAR de 7 bits sense aduït en `u64` per grups de 8 slots, de manera que aproximadament el 95 % de les consultes sense coincidència es terminen després de carregar el byte de control de caràcter únic sense tocar la taula principal de slots; els nodes interns inclouen addicionalment un filtre de Bloom de 20 bits per a nodes fills i bits de nivell fort/dèbil del lèxic de 2 bits, combinats amb una precarrega de programari 4 paraules per davant per amagar la latència d'accés a memòria.
- Escaneig de froneres de frase SIMD i enrutament transscript: els documents sense kana es decideixen ràpidament per blocs amb `fearless_simd` `u8x16` i s'ometeix directament la segmentació per frases; la puntuació CJK i els symbols d'ample complet eviten les cerques lentes de Unicode mitjançant el camí ràpid per intervals; els documents amb kana, combinant kana amb 515 caràcters xinesos mutu exclusius entre xinès i japonès (taula de bits `[u64; 328]` en temps de compilació amb complexitat `O(1)`), determinen automàticament l'enrutament de segmentació en xinès, japonès o barrejat dins de la frase.
- Abstracció unificada de trait amb cost zero: `Cut` unifica les entrades de `MCUT`, `Cutter` i `PlcSegmenter`; `LangCut` i `LangPack` amplien noves llengües mitjançant la cadena genèrica de temps de compilació `LangChain<L, E>` (o solapa/`Vec`), i el substitut de mida zero `NoLang::IS_EMPTY` elimina les branques exceses en temps de compilació.
- Formats binaris `.mcut` i `.mdict`: `.mcut` (capçalera de 80 bytes amb 30 bytes de pesos del lèxic de doble nivell + taula de tipus + `FusedTrie`) i `.mdict` (capçalera de 32 bytes + marcatge de script mixt + FST acíclica mínima de Daciuk) inclouen tots dos màgics, validació de límits en temps de càrrega i suma de comprovació `ihash::hash32`; un cop superada la validació es pot fer referència sense còpia.

## Entrenament fora línia i lèxics preconstruïts

Els diccionaris preconstruïts es mantenen en iteració contínua, amb una actualització del corpus més àgil que la de les bases lexicals estàtiques tradicionals: a part del corpus bàsic de `Ultra-FineWeb-zh`, `FineWeb-2` i Universal Dependencies, s'incorpora també [Bluesky](https://bsky.network/) per a paraules en tendència en temps real de xarxes socials reals, de manera que paraules contemporànies com `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` es segmenten correctament des del primer moment.

El cos complet, el rastrejador i les eines d'entrenament s'allotgen de manera independent a [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Recollida de corpus social basada en PageRank (`mcut_train crawl`): combina fluxos en directe i llavors temàtiques per construir un grafo de relacions de seguiment multilingüe; mitjançant un Personalized PageRank sensibilitzat per tema, es filtren comptes actius (per defecte `min_follower = 10`; per al xinès simplificat i tradicional no hi ha límit superior, es recull tant quant n'hi hagi). Després de filtrar comptes amb poca publicació i de seguiment inflat, s'emmagatzemen en directoris de llengua a `data/{zh,zh-TW,ja,th}`, amb un fitxer [NestedText](https://nestedtext.org/) (`.nt`) per persona. Abans de l'escritura, es realitza automàticament una deduplicació de publicacions originals dins de cada autor mitjançant SimHash, i es recolza l'actualització incremental a partir de `last_rkey`.
- Deduplicació amb hash semàntic (`mcut_train dedup`): utilitza Charikar SimHash de 64 bits i LSH de 5 segments (distància de Hamming ≤ 4 per a similitud) per deduplicar entre publicacions i separar frases independents; emet simultàniament un flux de cos amb identificador d'autor per mesurar la distribució entre autors.
- Extracció sense supervisió de paraules noves en doble flux (`mcut_train mine`): fusiona cos web multi-shard amb flux social multi-autor; combina MI de Min-Split (PMI), entropia de ramificació esquerra/dreta ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), nombre de tipus d'adjacència ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) i correcció d'absorció de subcadena C-value per descobrir paraules noves, i es filtren fragments i soroll mitjançant `filter/*.txt` i auditoria manual de llistes.
- AutoPhrase fronteres de categoria gramatical + MDL per paraula EM autodistil·lació (`mcut_train em-segment`): inspirat en [AutoPhrase](https://arxiv.org/abs/1702.04457) i LM Unigram ([Kudo 2018](https://arxiv.org/abs/1804.10959)), només s'incorporen al lèxic paraules noves altament cohesives que superen la comprovació de guany de compressió MDL per paraula i les fronteres de categoria gramatical; s'executen 3 rondes de resegmentació Viterbi EM i es fusiona amb paraules noves de xarxes socials en xinès tradicional real mitjançant OpenCC (`s2twp`/`s2hk`) per generar llistes de lèxic de doble nivell (nucli/extensió).
- SVM lineal L1-L2 i retall per a impacte (`mcut_train train`): resol amb descens de coordenades un SVM lineal L2-loss regularitzat L1; filtra n-grams d'alt rendiment mitjançant impacte ponderat per freqüència $\sum |w| \cdot \sqrt{f}$ i se quantitzen i empaqueten com a `.mcut`.

Quan cal recollir periòdicament el cos social més recent i reentrenar per actualitzar el lèxic, executeu els següents passos:

```bash
# 1. Cloneu el repositori de cos i entrenament independent
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Recollida incremental de l'últim cos de Bluesky basat en PageRank a data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Deduplicació amb hash semàntic, extracció de paraules noves en doble flux, resegmentació EM i reentrenament de 6 nivells de model a mcut_dict
./script/train_all.sh

# 4. Auditoria de la nova llista OOV i comparació de segmentació entre models antics i nous (afegeix paraules sorolloses a filter/zh.txt i torneu a executar)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Compileu el lèxic de text a un lèxic binari `.mdict` sense còpia, o consulteu les estadístiques de model/lèxic
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Detall de l'avaluació de rendiment

${ ./bench/detail.md }
