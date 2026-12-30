# nt_bench

Bei der Bewertung von Parsern und Serialisierungsbibliotheken kann die ausschließliche Messung der Laufzeit den durch Heap-Allokationen verursachten Speicherdruck nicht abbilden.

`nt_bench` dient als Vergleichsbenchmark für [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) und [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Mit [`nested-text`](https://docs.rs/nested-text) als Baseline werden sowohl die durchschnittliche Laufzeit als auch die Anzahl der Heap-Allokationen pro Operation gemessen.

Vor Abschluss des Benchmarks werden die Deserialisierungsergebnisse und die Ergebnisse des Serialisierungs-Roundtrips gegengeprüft, um sicherzustellen, dass beide Vergleichsseiten semantisch konsistent sind.

## Verwendung

```bash
cargo run --profile bench -p nt_bench
```

Die Samples werden im Speicher erzeugt: 200 verschachtelte Dictionaries, wobei jedes Element zwei Strings, eine dreielementige Liste und ein Unter-Dictionary mit zwei Schlüsseln enthält (wobei `desc` ein dreizeiliger Mehrzeilenwert ist).

Jede Operation wird zunächst 10-mal vorgewärmt und dann über 200 Runden gemessen; ausgegeben werden die durchschnittliche Laufzeit und die Anzahl der Allokationen pro Operation.

## Leistungsvergleich

Gemessen auf `aarch64` mit `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operation                   | Aktuelle Implementierung      | [`nested-text`](https://docs.rs/nested-text) | Allokationen    |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Syntaxvalidierung           | 78 µs (`nt_syntax::validate`) | 317 µs (`loads`)                             | 5 vs 13.849     |
| Parsing in Wertbaum         | 92 µs (`nt_syntax::parse`)    | 317 µs (`loads`)                             | 812 vs 13.849   |
| Deserialisierung (owned)    | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 2.438 vs 17.682 |
| Deserialisierung (borrowed) | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 638 vs 17.682   |
| Serialisierung              | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                         | 2 vs 10.415     |

Die absolute Laufzeit variiert mit Hardware und Kompilierparametern; aussagekräftiger ist der Vergleich der Faktoren.

## Beschreibung

- Als Baseline dienen `loads`, `from_str` und `to_string` von `nested-text`, das mit diesem Repository dieselbe optimierte Build-Konfiguration verwendet.
- Die Anzahl der Allokationen wird über einen `GlobalAlloc`-Wrapper erfasst, wobei `alloc` und `realloc` jeweils einmal gezählt werden.
- Die Samples werden im Speicher erzeugt, ohne auf die Festplatte zuzugreifen, wodurch Störungen durch Datei-I/O ausgeschlossen werden.
- Vor Abschluss wird geprüft, dass die Deserialisierungsergebnisse beider Implementierungen übereinstimmen, die Borrowed- und Owned-Versionen feldweise identisch sind und die Serialisierungsausgabe per Roundtrip geparst werden kann.
