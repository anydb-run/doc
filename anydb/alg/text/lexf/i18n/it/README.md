# lexf

Nella ricerca full-text, un utente che cerca `cut` vuole corrispondere `cutting`, chi cerca `数据库` vuole corrispondere `數據庫`, chi cerca `1000.5` vuole corrispondere `1,000.50`.

`lexf` espande ogni parola dopo il tokenization in diverse forme di ricerca: prima la forma base normalizzata, poi il lemmatema e le varianti.

L'indicizzazione e la query usano la stessa serie di regole di espansione, così le due estremità si allineano naturalmente, consentendo il richiamo al di là di flessione, tradizione/semplicificazione e formati di scrittura.

Tutte le regole si basano su algoritmi e tabelle codici integrate; non vengono caricati dizionari né modelli, nessuna dipendenza esterna, niente `unsafe`.

Progettato per essere utilizzato in abbinamento ai risultati di tokenizzazione di `CutMode::Search` di [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md), l'output può essere scritto direttamente in un indice full-text compatibile con PostgreSQL.

## Uso

```rust
//! Espande i termini di ricerca in forme normalizzate e lemmatemi

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Lato indice: ogni parola restituisce la forma base oltre a lemmatemi e varianti
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("database", cfg), ["database", "database"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Lato query: le ricerche per prefisso e le frasi esatte non estraggono lemmatemi
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Insieme a mcut: rileva la lingua una sola volta per l'intero testo, tutte le parole riutilizzano la stessa serie di buffer
  let doc = "Die Häuser und der Wald";
  let cfg = LexConfig {
    lang: detect_lang(doc),
    ..cfg
  };
  assert_eq!(cfg.lang, LangHint::De);
  let mut scratch = Scratch::new();
  for tok in MCUT.cut(doc, CutMode::Search) {
    let mut form_li = Vec::new();
    expand_each(tok.text, cfg, &mut scratch, |form| form_li.push(form.to_owned()));
    println!("{} -> {form_li:?}", tok.text);
  }
}
```

```bash
cargo run -p lexf --example basic
```

Output:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Regole di espansione

Tutte le parole subiscono prima una normalizzazione generale: conversione in minuscolo, caratteri a piena larghezza in mezza larghezza, cifre decimali di ogni script in cifre ASCII, unificazione di virgolette curve, vari tipi di trattino e spazi, rimozione di segni diacritici combinanti.

Poi il trattamento viene instradato in base al sistema di scrittura presente nella parola:

| Scrittura | Normalizzazione | Lemmate |
|---|---|---|
| Latino | Rimozione dei diacritici (`café` → `cafe`); dittonghi tedeschi (`häuser` → `haeuser`); parole biparte con trattino unite (`e-mail` → `email`) | Inglese con Snowball Porter2 più lemmatizzazione (`studies` → `study`); tedesco, francese, spagnolo, portoghese, italiano, olandese, svedese, turco con regole Snowball semplificate |
| Caratteri cinesi | Da tradizionali a semplificati (tabelle OpenCC) | Nessuno |
| Kana giapponesi | Katakana a larghezza ridotta in a larghezza completa, katakana in hiragana | Rimozione
| Coreano | Nessuna | Rimozione di particelle e finali di parola (`를`, `에서`, ecc.) |
| Cirillico | `ё` → `е` | Snowball russo |
| Arabico | Rimozione dei segni vocalici, unificazione delle varianti di alef, taa marbuta, ecc. | Stripping Light10 di prefissi e suffissi |
| Greco | Rimozione dei toni, `ς` → `σ` | Suffissi flessivi comuni |

Le parole numeriche e alfanumeriche sono trattate separatamente:

- Numeri puri: rimozione delle virgole di migliaia (solo se dopo ogni virgola seguono gruppi di tre cifre, `3,14` non è influenzato), rimozione degli zeri decimali finali.
- Alfanumerici (`gpt-4o`, `v1.2.0`): solo normalizzazione, nessuna estrazione del lemmatema.

Le parole latine con trattino non subiscono estrazione del lemmatema.

## Interfaccia

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Espande una parola, richiamando `emit` una volta per ogni forma ottenuta.

L'ordine di output è fisso: prima la forma base normalizzata, poi le varianti normalizzate, infine il lemmatema.

L'output è deduplicato, le forme vuote non vengono emesse, massimo `cfg.max_form` forme.

Lo spazio iniziale e finale viene ignorato, una parola vuota non produce alcuna forma.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Versione comoda di `expand_each`, i risultati vengono raccolti in `Vec<String>`.

Ogni chiamata alloca nuovi buffer; per l'elaborazione in batch usare `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: suggerimento di lingua, predefinito `LangHint::Auto`. Per caratteri cinesi, kana, coreano ecc. il modo di trattamento è determinato dallo script stesso; questo campo influisce principalmente sulla scelta delle regole di lemmatizzazione per le parole latine.
- `max_form`: numero massimo di forme emesse per parola, predefinito `DEFAULT_MAX_FORM` (6). Se è 0 non viene emesso nulla.
- `mode`: profondità di espansione, predefinito `Mode::NormAndStem`.

Con `lang` impostato a `Auto`, le parole latine vengono individuate per lingua in base ai propri diacritici parola per parola; in assenza di diacritici si usa l'inglese.

Quando `lang` è specificato come cinese, giapponese o altra lingua non latina, le parole latine al suo interno vengono trattate come inglese.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: solo normalizzazione. Usato per ricerche per prefisso (es. `'cutin':*`) e frasi esatte, per evitare che il lemmatema alteri il prefisso.
- `NormAndStem`: normalizzazione più lemmatizzazione, per indicizzazione e query ordinarie.

### Scratch

```rust
pub struct Scratch
```

Buffer di lavoro riutilizzabile.

In un ciclo, si passa ripetutamente lo stesso `Scratch`; al momento dell'elaborazione di ciascuna parola non viene più allocata memoria heap.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Suggerimento di lingua.

`LangHint::from_code` accetta codici ISO o nomi di configurazione full-text di PostgreSQL, senza distinzione tra maiuscole e minuscole, ad esempio `"de"`, `"German"`; se non è possibile riconoscerlo, restituisce `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Rileva la lingua principale di un testo; è adatto per effettuare il rilevamento una sola volta sull'intero documento e quindi inserire il risultato in `LexConfig::lang`.

Gli script non latini vengono conteggiati per blocco Unicode di appartenenza del carattere; si adotta quello con il conteggio più alto. Se la quota di kana è sufficiente, i caratteri cinesi nello stesso paragrafo vengono conteggiati come giapponese.

Per gli script latini, il punteggio combina i diacritici specifici di ciascuna lingua e le parole funzionali uniche presenti nelle liste di parole stop Snowball per ogni lingua.

Se non contiene lettere di script supportati, restituisce `LangHint::Other`; se non è possibile distinguere tra script latini, restituisce `LangHint::En`.
