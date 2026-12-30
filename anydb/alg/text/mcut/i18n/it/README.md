# mcut

Libreria di segmentazione a copia zero, basso consumo di memoria e alto throughput, con supporto per testi multilingue misti (cinese semplificato, cinese tradizionale, giapponese, thai, ecc.), pensata per ricerca full-text, evidenziazione e localizzazione e scenari con risorse limitate.

Nuove parole e termini di tendenza dei social contemporanei possono essere segmentati naturalmente senza regole manuali (ad es. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Per termini di dominio cross-script come `C++`, `Rust语言`, `GPT-4o模型`, è possibile bloccare l'intera parola direttamente tramite un dizionario utente `.mdict` precompilato.

Espone solo un'interfaccia unificata per il riconoscimento automatico multilingue: l'istanza globale pronta all'uso `MCUT` e il configurabile `Cutter::builder()` implementano entrambi il trait a dispatch statico senza costi `Cut`. Il crate della logica centrale `mcut` è completamente disaccoppiato dai pacchetti modello opzionali suddivisi per lingua (per impostazione predefinita incorpora il vocabolario grande, oppure si può scegliere il vocabolario piccolo o rimuoverli del tutto con montaggio esterno); tutti i modelli vengono mappati su richiesta tramite slice di sola lettura `&'static [u8]` con page fault, avvio a freddo senza allocazioni heap, inferenza con percorso rapido stack-only per caratteri Han + decisione dei confini vettorizzata con `fearless_simd`, `cut_each` a regime senza allocazioni heap, intera libreria `#![forbid(unsafe_code)]`.

## Valutazione delle prestazioni

${ ./bench.md }

## Utilizzo e modalità di segmentazione

L'esempio seguente ha la stessa logica di [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. L'istanza globale pronta all'uso MCUT dimostra le modalità precisa, full e search
  let text = "Ponte sul fiume Yangtze di Nanchino";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Riconosce automaticamente lingue miste, cinese tradizionale e identificatori inglesi/numerici/di versione
  let mixed = "Qdrantのコードで単体テスト，Rust 1.85 supporta UTF-8 e GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Motore di ricerca misto per cinese tradizionale, test giapponese e Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Output in streaming senza allocazioni heap, preservando gli offset in byte di spazi e punteggiatura
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, mondo 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Sovrascrittura del dizionario utente .mdict pre-costruito a copia zero (supporta termini specifici per linguaggi cross-script come Rust e modelli come GPT-4o)
  let owned = OwnedUserDict::from_word_li(["linguaggio Rust", "modello GPT-4o"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Mi piace usare il linguaggio Rust per chiamare il modello GPT-4o", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Integra una nuova lingua tramite LangCut, mantenendo il routing multilingue misto integrato
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nanchino!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Visualizza le statistiche del modello vuoto a copia zero
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Modalità di segmentazione

- `CutMode::Precise`: esegue una segmentazione ottimale in un solo passaggio in base ai punteggi di confine puntuali, preservando i cluster sillabici TCC thai e i confini rigidi del dizionario utente.
- `CutMode::Search`: sulla base delle parole precise, per le parole di lunghezza superiore a 2 caratteri aggiunge le sottoparole di 2/3 caratteri presenti nel dizionario; le parole lunghe non registrate che non corrispondono a sottoparole del dizionario vengono divise sui confini deboli secondo una soglia negativa e poi emesse come parola originale, migliorando il recall dell'indice inverso nei motori di ricerca.
- `CutMode::Full`: enumera tutte le corrispondenze di prefisso nel dizionario (incluso il dizionario utente cross-script), adatta all'analisi delle corrispondenze del dizionario; i caratteri Han senza corrispondenza nel dizionario ricadono sui singoli caratteri, il giapponese sui segmenti di script fini, il thai sui cluster TCC.

Le lingue non separate da spazi (coreano, inglese, russo, arabo, greco, ebraico, devanagari, ecc.) nelle modalità precisa e search mantengono automaticamente apostrofi, trattini, underscore e connettori di separatore delle migliaia/decimale all'interno delle parole (ad es. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), mentre i numeri sono contrassegnati uniformemente come `TokenKind::Number`.

### Suddivisione gerarchica del vocabolario e ritaglio delle feature

I pesi del modello sono suddivisi per «lingua × dimensione» in 6 crate di dati `#![no_std]` a dipendenza zero, recuperati su richiesta tramite il rigoroso gating `dep:`; in futuro, aggiornando solo il crate dell'algoritmo non sarà necessario riscaricare i dati del dizionario. Quando le feature grande/piccola della stessa lingua sono attive contemporaneamente (ad es. `--all-features` o dipendenze miste da più parti), l'additività dà priorità al vocabolario grande e il linker elimina il vocabolario piccolo come dead code:

| Feature / pacchetto vocabolario | Vocabolario / dimensione slot | Dimensione originale | Download compresso (`gz`) | `word_F1` di valutazione conservato |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, predefinito) | 158.000 parole / 328.032 slot | 4,15 MiB | 2,12 MiB | cinese semplificato `0,9804` (confine `0,9930`) · cinese tradizionale `0,9591` |
| `mcut_ja` (`ja`, predefinito) | 60.000 parole / 161.960 slot | 2,09 MiB | 1,03 MiB | giapponese `0,9843` (confine `0,9943`) |
| `mcut_th` (`th`, predefinito) | 35.000 parole / 158.360 slot | 1,99 MiB | 1,00 MiB | thailandese `0,9214` (confine `0,9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48.000 parole / 101.360 slot | 1,35 MiB | 0,68 MiB | cinese semplificato `0,9162` (confine `0,9695`) · cinese tradizionale `0,8863` |
| `mcut_ja_sm` (`ja-sm`) | 25.000 parole / 60.328 slot | 0,82 MiB | 0,39 MiB | giapponese `0,9816` (confine `0,9933`) |
| `mcut_th_sm` (`th-sm`) | 24.000 parole / 108.576 slot | 1,37 MiB | 0,68 MiB | thailandese `0,9015` (confine `0,9629`) |

- Funzionalità predefinite: `default = ["global", "lg"]` (abilita `MCUT` globale e dizionari estesi per `zh`/`ja`/`th`, totale su tre lingue `8,23 MiB` grezzo / `4,15 MiB` download `gz`).
- Build leggera per edge: `default-features = false, features = ["global", "sm"]` (vocabolari piccoli delle tre lingue per un totale di `3.54 MiB` originali / `1.76 MiB` di download `gz`).
- Riduzione e combinazione per lingua: supporta l'attivazione singola di `zh` o combinazioni come `["global", "zh", "ja-sm"]`.
- Zero incorporamento esterno: `default-features = false` non incorpora affatto modelli e `MCUT`, e con `Model::from_slice` / `UserDict::from_slice` mappa direttamente a copia zero le slice `mmap` a runtime; quando si sovrascrive una lingua tramite `Cutter::builder().with_model(model)`, la pagina `.rodata` incorporata corrispondente non viene affatto accessa.

## Effetto di segmentazione su frasi cinesi comuni

Di seguito sono riportati gli output misurati con `mcut_bench -- --sample` di `MCUT` su comuni frasi cinesi ambigue, frasi in cinese tradizionale e frasi miste multilingue:

| Originale | Modalità Precise | Modalità Search |
|---|---|---|
| Ponte sul fiume Yangtze di Nanchino | Nanchino / Ponte sul fiume Yangtze | Nanchino / Nanchino / Fiume Yangtze / Ponte / Ponte sul fiume Yangtze |
| Sposati e non ancora sposati | sposarsi / che / e / non ancora / sposarsi / che | sposarsi / che / e / non ancora / sposarsi / che |
| Studiare l'origine della vita | studiare / vita / di / origine | studiare / vita / di / origine |
| Ping pong vendita all'asta finito | ping pong / vendita all'asta / finito | ping / ping pong / vendita all'asta / finito |
| Giorno di pioggia, trattieni l'ospite: il cielo trattiene le persone o no? | giorno di pioggia / trattenere / ospite / cielo / trattenere persone / non trattenere | pioggia / giorno piovoso / giorno di pioggia / trattenere / ospite / cielo / trattenere persone / non trattenere |
| La stagista del Ministero dell'Industria e dell'Informazione ogni mese, passando per i dipartimenti subordinati, deve personalmente spiegare il lavoro di installazione di 24 switch e altri componenti tecnici | Industria / Informazione / stagista / funzionario / ogni mese / passare / subordinato / dipartimento / tutti / deve / personalmente / spiegare / 24 / (classificatore) / switch / ecc. / tecnico / componente / di / installazione / lavoro | Industria / Informazione / stagista / funzionario / ogni mese / passare / subordinato / dipartimento / tutti / deve / personalmente / spiegare / 24 / (classificatore) / scambio / switch / ecc. / tecnico / tecnico / componente / di / installazione / lavoro |
| La Banca Popolare Cinese annuncia il taglio del coefficiente di riserva sui depositi | Banca Popolare Cinese / annunciare / tagliare / deposito / riserva / tasso | Cina / cittadino cinese / popolo / banca / cinese / Banca Popolare Cinese / annunciare / tagliare / deposito / preparare / riserva / tasso |
| Rust 1.85 supporta UTF-8, GPT-4o e v1.20.3 per la ricerca full-text ad alte prestazioni | Rust / 1.85 / supporta / UTF-8 / GPT-4o / e / v1.20.3 / alte prestazioni / testo completo / ricerca | Rust / 1.85 / supporta / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / e / v1.20.3 / v1 / 20 / 3 / prestazioni / alte prestazioni / testo completo / ricerca |
| Sviluppo un motore di ricerca con C++ e linguaggio Rust | io / con / C / e / Rust / linguaggio / sviluppare / motore di ricerca | io / con / C / e / Rust / linguaggio / sviluppare / ricerca / indice / motore / motore di ricerca |
| Oggi vado al Ponte dello Yangtze di Nanjing. Domani farò un test a Tokyo. | Oggi / andare / Nanjing / Ponte dello Yangtze / domani / [arg] / Tokyo / [loc] / test / fare / [pol] | Oggi / andare / Nanjing / Nanjing / Yangtze / grande ponte / Ponte dello Yangtze / domani / [arg] / Tokyo / [loc] / tes / to / test / fare / [pol] |
| Motore di ricerca in cinese tradizionale e sistema di database di intelligenza artificiale | tradizionale / cinese / ricerca / motore / e / intelligenza artificiale / database / sistema | tradizionale / cinese / ricerca / motore / e / artificiale / intelligenza / intelligenza artificiale / dati / database / sistema |
| Il governo della città di Taipei promuove la ferrovia ad alta velocità e la tecnologia di elaborazione del linguaggio naturale | Taipei / governo / promuovere / ferrovia ad alta velocità / e / linguaggio naturale / elaborazione / tecnologia | Taipei / città di Taipei / governo / promuovere / alta / velocità / ferrovia ad alta velocità / e / naturale / linguaggio / linguaggio naturale / elaborazione / tecnologia |
| Motore di ricerca misto per cinese tradizionale, test giapponese e Rust 1.85 | cinese / tradizionale / e / test / giapponese / e / Rust / 1.85 / motore / di / ricerca / misto | cinese / tradizionale / e / te / st / test / e / Rust / 1.85 / motore / di / ricerca / misto |

Nuove parole e termini di tendenza sociale contemporanea vengono segmentati naturalmente senza regole manuali (es. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Per termini tecnici inter-script come `C++`, `Rust语言`, `GPT-4o模型`, è possibile bloccare l'intera parola tramite un dizionario utente `.mdict` precompilato (vedere passo 4 della sezione precedente).

## Algoritmo e progettazione

- Classificazione lineare per punti a blocchi vettorializzati (PLC): attingendo a [Vaporetto](https://arxiv.org/abs/2406.17185), la tokenizzazione è modellata come scoring lineare per ogni interstizio tra caratteri, eliminando del tutto il grafo di Viterbi e gli array dinamici sul mucchio. Il percorso standard impiega un buffer di pila continuo a 128 slot fissi, con [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` per il potamento del prefisso e la determinazione batch dei confini; le frasi brevi in soli caratteri CJK BMP cadono ulteriormente in un percorso rapido di pila minimale, con decodifica a passo di 3 byte, bias del tipo `HAN4` pre-ripiegato e, in regime di assenza di overflow `i16` matematicamente dimostrata, accumulo mediante singola istruzione `wrapping_add`, con memoria di lavoro aggiuntiva costante $O(1)$. La modalità `Search` riusa le corrispondenze del dizionario a 2/3 caratteri registrate nella fase di scoring nei bitmask `u64`/`u128`, evitando il secondario lookup per le parole lunghe.
- Trie di prefisso fusa a 8 slot SWAR SwissTable (`FusedTrie`): fonde i pesi dei singoli caratteri, i pesi dei 2/3-gram e l'abbinamento di prefisso del dizionario a doppio livello in una medesima struttura statica zero-copy, con validazione in fase di caricamento tramite slicing a gruppi di slot fissi per evitare i costi di segmentazione e divisione sul percorso caldo. I caratteri CJK BMP della zona calda vengono mappati in un solo passo da un array a indirizzamento diretto verso ID di carattere compatti a 14 bit; la tabella di pesi dei singoli caratteri da 4 byte risiede stabilmente in cache L1; gli slot di transizione di profondità ≥ 2 adottano confronti concorrenti di etichette SWAR a 7 bit senza riporto su `u64` a gruppi di 8 slot: circa il 95% delle query con mancato riscontro si arresta dopo il caricamento del byte di controllo del singolo carattere, senza toccare la tabella principale degli slot; i nodi interni sono inoltre dotati di un filtro di Bloom a 20 bit per i figli e di 2 bit per il livello di forza del lessico, in abbinamento con un prelievo software anticipato di 4 caratteri per mascherare la latenza di accesso alla memoria.
- Scansione dei confini di frase SIMD e routing cross-script: i documenti senza kana vengono rapidamente valutati nel loro complesso con `fearless_simd` `u8x16` e saltano direttamente la segmentazione per frase; la punteggiatura CJK e i simboli a larghezza piena evitano la ricerca lenta nelle tabelle Unicode tramite un percorso rapido a intervalli; i documenti con kana combinano kana e 515 caratteri Han mutualmente esclusivi tra cinese e giapponese (tabella bitmap `[u64; 328]` in compile-time `O(1)`) per determinare automaticamente il routing verso cinese, giapponese o segmenti misti all'interno della frase.
- Astrazione trait unificata a costo zero: `Cut` unifica gli ingressi `MCUT`, `Cutter`, `PlcSegmenter`, mentre `LangCut` e `LangPack` estendono nuove lingue tramite la catena generica compile-time `LangChain<L, E>` (o slice/`Vec`); il segnaposto zero-sized `NoLang::IS_EMPTY` elimina i rami superflui in compile-time.
- Formati binari `.mcut` e `.mdict`: `.mcut` (header di file da 80 byte con 30 byte di pesi del dizionario a doppio livello + tabella dei tipi + `FusedTrie`) e `.mdict` (header di file da 32 byte + marker di script misto + FST aciclico minimale di Daciuk) hanno entrambi magic number, validazione dei limiti al caricamento e checksum `ihash::hash32`; superata la validazione, è possibile referenziarli a copia zero.

## Addestramento offline e dizionari precompilati

I dizionari precompilati continuano a essere aggiornati con cadenza continua e il corpus viene rinnovato più tempestivamente rispetto ai lessici statici tradizionali: oltre al corpus di base `Ultra-FineWeb-zh`, `FineWeb-2` e Universal Dependencies, vengono integrati i termini in tempo reale della rete sociale [Bluesky](https://bsky.network/), consentendo la segmentazione accurata out-of-the-box di nuove parole contemporanee come `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥`.

Corpus completi, crawler e strumenti di addestramento sono ospitati in modo indipendente su [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Raccolta di corpus sociali basata su PageRank (`mcut_train crawl`): combinazione di flussi live e semi tematici per costruire un grafico di relazioni di follow multilingua; gli account attivi vengono filtrati tramite Personalized PageRank sensibile al tema (predefinito `min_follower = 10`, per cinese semplificato e tradizionale senza limite superiore: si raccoglie tutto il disponibile). Dopo il filtraggio di account con pochi post e follower fittizi, i dati vengono archiviati per directory linguistiche `data/{zh,zh-TW,ja,th}` con un file [NestedText](https://nestedtext.org/) (`.nt`) per persona; prima della scrittura viene eseguita automaticamente la deduplicazione SimHash dei post originali all'interno dello stesso autore ed è supportato l'aggiornamento incrementale per checkpoint tramite `last_rkey`.
- Deduplicazione con hash semantico (`mcut_train dedup`): utilizza Charikar SimHash a 64 bit e LSH a 5 segmenti (distanza di Hamming non superiore a 4 indica similarità) per deduplicare tra post e dividere in frasi indipendenti, emettendo contemporaneamente un flusso di corpus con identificativo dell'autore per misurare la distribuzione tra autori.
- Estrazione non supervisionata di nuove parole a doppio flusso (`mcut_train mine`): fonde corpus web multi-shard e flussi di corpus social multi-autore, combinando mutua informazione Min-Split (PMI), entropia dei rami sinistro e destro ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), numero di tipi adiacenti ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) e correzione per assorbimento di sottostringhe C-value per scoprire nuove parole, filtrando frammenti e rumore tramite `filter/*.txt` e revisione manuale del vocabolario.
- Confini POS di AutoPhrase + auto-distillazione EM MDL a livello di parola (`mcut_train em-segment`): ispirandosi a [AutoPhrase](https://arxiv.org/abs/1702.04457) e Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), incorpora nel vocabolario solo nuove parole ad alta coesione che superano i test di confine POS e di guadagno di compressione MDL a livello di parola, esegue 3 round di risegmentazione EM Viterbi e genera vocabolari core/estensione a doppio livello fondendo con OpenCC (`s2twp`/`s2hk`) e nuove parole reali del social in cinese tradizionale.
- SVM lineare L1-L2 e ritaglio per influenza (`mcut_train train`): risolve tramite coordinate descent una SVM lineare con regolarizzazione L1 e perdita L2, seleziona gli n-gram ad alto rendimento in base all'influenza pesata per frequenza $\sum |w| \cdot \sqrt{f}$ e li impacchetta quantizzati in `.mcut`.

Quando è necessario raccogliere periodicamente gli ultimi corpus social e riaddestrare per aggiornare i dizionari, eseguire i seguenti passaggi:

```bash
# 1. Clona il repository indipendente di corpus e addestramento
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Raccoglie incrementalmente gli ultimi corpus Bluesky in data/{zh,zh-TW,ja,th} basandosi su PageRank
./script/crawl.sh

# 3. Deduplicazione con hash semantico, estrazione di nuove parole a doppio flusso, risegmentazione EM e riaddestramento dei 6 modelli in mcut_dict
./script/train_all.sh

# 4. Verifica il nuovo vocabolario OOV e confronta la segmentazione tra vecchio e nuovo modello (basta aggiungere le parole di rumore a filter/zh.txt e rieseguire)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Compila il dizionario testuale in un dizionario binario `.mdict` a copia zero, oppure visualizza le statistiche di modello/dizionario
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Dettagli della valutazione delle prestazioni

${ ./bench/detail.md }
