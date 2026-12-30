# myers_dist

Bibliothek für die Myers-Bitparallele Editierdistanz und die Ukkonen-bandeformte gewichtete Levenshtein-Distanz mit `no_std`-Unterstützung; integriertes Strippen gemeinsamer Prä- und Suffixe auf Basis von [fearless_simd](https://crates.io/crates/fearless_simd).

Einheitenkostenszenarien folgen dem Myers-Bitparallelpfad; Szenarien mit nicht negativen benutzerdefinierten Gewichten und Schwellenwert-Truncation folgen der Ukkonen-asymmetrischen bandeden dynamischen Programmierung. Die Semantik ist mit `levenshtein` und `levenshtein_less_equal` in PostgreSQL konsistent.

## Leistungsbewertung

Testumgebung: Apple M2 Max, gemessen mit dem `bench`-Profil (optimiert für vollständige Linkung). Alle Pfade lieferten identische Prüfsummen.

- ASCII-Länge 16: Myers 63,12 ns, skalare DP 250,68 ns (3,97× schneller)
- ASCII-Länge 64: Myers 277,41 ns, skalare DP 3581,13 ns (12,91× schneller)
- ASCII-Länge 128: Myers 857,79 ns, skalare DP 18604,90 ns (21,69× schneller)
- ASCII-Länge 255: Myers 2176,60 ns, skalare DP 69448,55 ns (31,91× schneller)
- Unicode-Länge 16: Char-Slice 80,02 ns, String 122,71 ns, skalare DP 337,07 ns (4,21× schneller)
- Unicode-Länge 64: Char-Slice 369,12 ns, String 650,58 ns, skalare DP 4393,22 ns (11,90× schneller)
- Unicode-Länge 128: Char-Slice 1620,96 ns, String 1163,87 ns, skalare DP 18795,30 ns (11,60× schneller)
- Unicode-Länge 255: Char-Slice 3309,11 ns, String 4949,59 ns, skalare DP 72872,69 ns (22,02× schneller)
- Gemeinsames Präfix, 256 Bytes (Mismatch bei Position 240): Vektorpfad 6,69 ns, skalare Pfad 95,93 ns (14,33× schneller)

## Merkmale

- Gemeinsame Prä- und Suffixe werden zuerst per SIMD gestrippt; UTF-8-Strings konvergieren an Zeichengrenzen, wodurch die Kernberechnungslänge verkürzt wird.
- Einheitenkosten verwenden den Myers-Bitparallelalgorithmus: kurze Eingaben folgen dem Single-Word-Pfad, mittlere Eingaben dem Stack-Multi-Word-Block; übermäßig lange Eingaben fallen bei aktiviertem `alloc` auf Heap-Allokation zurück.
- Unterstützt beliebige nicht negative Insertions-, Deletions- und Substitutionsgewichte sowie Schwellenwert-Truncation; die Bandbreite wird anhand der tatsächlichen Diagonalverschiebung begrenzt; Nullkosten und asymmetrische Gewichte werden korrekt behandelt.
- Komplett sichere Rust-Implementierung, null `unsafe`; läuft auch ohne Allokation innerhalb der Stack-Kapazität, wenn `alloc` deaktiviert ist.

## Verwendungsdemo

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Byte-Editierdistanz bei Einheitenkosten (Myers-Bitparallel).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD-Länge des gemeinsamen Präfixes und des gemeinsamen Suffixes.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Unicode-Editierdistanz für UTF-8-Strings.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("gültig");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Gewichtete Levenshtein-Distanz, semantisch mit PostgreSQL abgeglichen.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Negative Gewichte werden abgelehnt.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Schnittstellenbeschreibung

- `Cost`: Struktur für nicht negative Operationengewichte mit den Feldern `ins`, `del`, `sub` sowie `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: Fehler-Enumeration mit `NegativeCost`, `InputTooLong`, `Overflow`; implementiert `Display` und `core::error::Error`
- `edit_bytes`: Byte-Slice-Editierdistanz bei Einheitenkosten (erfordert die `alloc`-Feature)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: Einheitenkosten-Editierdistanz mit Fehlerrückgabe; unterstützt allokationsfreie `no_std`-Aufrufe
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: exakte gewichtete Editierdistanz bei beliebigen nicht negativen Gewichten
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: gewichtete Editierdistanz mit Schwellenwert-Truncation; gibt `min(distance, max_d + 1)` zurück
- `common_prefix_len`, `common_suffix_len`: Berechnung der Länge des längsten gemeinsamen Byte-Präfixes bzw. Suffixes auf Basis von Vektoranweisungen
