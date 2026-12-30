# lexf

In der Volltextsuche soll die Eingabe `cut` auch `cutting` treffe, `数据库` auch `數據庫` und `1000.5` auch `1,000.50`.

`lexf` erweitert jedes tokenisierte Wort in mehrere Suchformen: zuerst die normalisierte Grundform, dann Wortstamm und Varianten.

Indizierung und Abfrage nutzen dieselben Expansionsregeln, sodass beide Seiten automatisch abgestimmt sind und Treffer über Flexion, traditionelle/vereinfachte Schrift und Schreibform hinweg erzielt werden.

Alle Regeln basieren auf Algorithmen und eingebetteten Code-Tafeln; es werden keine Wörterbücher oder Modelle geladen, es gibt keine externen Abhängigkeiten und kein `unsafe`.

Das Design ist so konzipiert, dass es mit den Segmentierungsergebnissen von [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) im Modus `CutMode::Search` verwendet werden kann; die Ausgabe lässt sich direkt in einen PostgreSQL-kompatiblen Volltextindex schreiben.

## Verwendung

```rust
//! Suchbegriffe in normalisierte Formen und Wortstämme expandieren

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Indexseite: Jedes Wort erhält Grundform sowie Wortstamm und Varianten
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("Datenbank", cfg), ["Datenbank", "Datenbank"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Abfrageseite: Präfixabfragen und exakte Phrasen extrahieren keinen Wortstamm
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Mit mcut: Sprache für den gesamten Text einmal erkennen, alle Wörter teilen sich dieselben Puffer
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

Ausgabe:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Expansionsregeln

Alle Wörter durchlaufen zunächst eine allgemeine Normalisierung: Kleinschreibung, Vollbreiten-Zeichen in Halbbreite umwandeln, Dezimalzahlen aller Schriftsysteme in ASCII-Ziffern, geschwungene Anführungszeichen, verschiedene Bindestriche und Leerzeichen vereinheitlichen, Kombinationsdiakritika entfernen.

Anschließend wird anhand der Schriftzeichen im Wort sortiert:

| Schrift | Normalisierung | Wortstamm |
|---|---|---|
| Lateinische Schrift | Diakritika entfernen (`café` → `cafe`); deutsche Doppelkonsonanten (`häuser` → `haeuser`); Bindestrichwörter zusammenführen (`e-mail` → `email`) | Englisch: Snowball Porter2 mit Wortformenreduktion (`studies` → `study`); Deutsch, Französisch, Spanisch, Portugiesisch, Italienisch, Niederländisch, Schwedisch, Türkisch: vereinfachte Snowball-Regeln |
| Chinesische Schrift | Traditionelle in vereinfachte Schrift (OpenCC-Tabelle) | Keine |
| Japanische Kana | Halbbreites Katakana in Vollbreites, Katakana in Hiragana | Höflichkeitsformen und Konjugationsendungen entfernen (`ます`, `ました` usw.) |
| Koreanische Schrift | Keine | Partikel und Suffixe entfernen (`를`, `에서` usw.) |
| Kyrillische Schrift | `ё` → `е` | Snowball Russisch |
| Arabische Schrift | Vokalzeichen entfernen, Varianten von Alef, Tāʾ marbūṭa usw. vereinheitlichen | Light10 Präfix-/Suffixentfernung |
| Griechische Schrift | Akzente entfernen, `ς` → `σ` | Gebräuchliche Flexionssuffixe |

Reine Zahlen und alphanumerische Wörter werden separat behandelt:

- Reine Zahlen: Tausendertrennkommata entfernen (nur wenn nach dem Komma jeweils Dreiergruppen folgen; `3,14` bleibt unverändert), überflüssige Nullen am Ende des Dezimalteils entfernen.
- Alphanumerische (`gpt-4o`, `v1.2.0`): nur normalisieren, keinen Wortstamm extrahieren.

Lateinische Wörter mit Bindestrich werden nicht auf den Wortstamm reduziert.

## Schnittstelle

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Ein Wort expandieren; für jede erhaltene Form wird `emit` einmal aufgerufen.

Die Ausgabeordnung ist festgelegt: zuerst die normalisierte Grundform, dann die normalisierten Varianten, zuletzt der Wortstamm.

Die Ausgabe ist dedupliziert, leere Formen werden nicht ausgegeben, maximal `cfg.max_form` Formen.

Leerzeichen am Anfang und Ende werden ignoriert; ein reines Leerzeichen liefert keine Formen.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Bequeme Variante von `expand_each`, die Ergebnisse in `Vec<String>` sammelt.

Jeder Aufruf erzeugt einen neuen Puffer; für Stapelverarbeitung `expand_each` verwenden.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: Sprachhinweis, Standardwert `LangHint::Auto`. Chinesische Schrift, Kana, Koreanisch usw. bestimmen die Behandlung anhand des Schriftzeichens selbst; dieses Feld beeinflusst hauptsächlich, welche Stammausregeln für lateinische Wörter gewählt werden.
- `max_form`: Maximale Anzahl der pro Wort ausgegebenen Formen, Standardwert `DEFAULT_MAX_FORM` (6). Bei 0 wird nichts ausgegeben.
- `mode`: Expansionsstiefe, Standardwert `Mode::NormAndStem`.

Bei `lang` = `Auto` wird die Sprache lateinischer Wörter anhand ihrer Diakritika wortweise ermittelt; ohne Diakritika wird englisch behandelt.

Wenn `lang` auf eine nicht-lateinische Sprache wie Chinesisch, Japanisch usw. gesetzt ist, werden enthaltene lateinische Wörter als englisch behandelt.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: nur Normalisierung. Für Präfixabfragen (z. B. `'cutin':*`) und exakte Phrasen, um zu verhindern, dass der Wortstamm das Präfix verändert.
- `NormAndStem`: Normalisierung plus Wortstamm, für Indizierung und reguläre Abfragen.

### Scratch

```rust
pub struct Scratch
```

Wiederverwendbarer Arbeitspuffer.

Im Loop denselben `Scratch` wiederverwenden; beim Verarbeiten jedes Wortes wird kein zusätzlicher Heap-Speicher reserviert.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Sprachhinweis.

`LangHint::from_code` akzeptiert ISO-Codes oder PostgreSQL-Volltextsuch-Konfigurationsnamen, case-insensitiv, z. B. `"de"`, `"German"`; bei Nichtererkennung wird `None` zurückgegeben.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Ermittelt die Hauptsprache eines Textabschnitts; geeignet, ein gesamtes Dokument einmal zu detektieren und das Ergebnis in `LexConfig::lang` einzutragen.

Nicht-lateinische Schriften werden nach den Unicode-Blöcken ihrer Zeichen gezählt; der häufigste gewinnt. Reicht der Kana-Anteil, werden Chinesische Zeichen im selben Abschnitt dem Japanischen zugerechnet.

Lateinische Schriften werden anhand sprachspezifischer Diakritika und eindeutiger Funktionswörter aus der Snowball-Stopwortliste bewertet.

Enthält der Text keine Buchstaben der unterstützten Schriften, wird `LangHint::Other` zurückgegeben; ist die lateinische Schrift nicht eindeutig bestimmbar, wird `LangHint::En` zurückgegeben.
