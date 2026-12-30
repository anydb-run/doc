# burr_map

Implementierung von Bumped Ribbon Retrieval (BuRR) für statische, schreibgeschützte Schlüssel-Wert-Mappings, die die Speicherung von Werten beliebiger Bitbreite (1 bis 64 Bit), einen Speicherbedarf nahe der informationstheoretischen Untergrenze, ausrichtungsunabhängige Zero-Copy-Ansichten sowie bandbasierte GF(2)-Vektor-Punktprodukt-Abfragen mittels `fearless_simd` unterstützt.

${ ./bench.md }

## Funktionen

- Reine `no_std` + `alloc`-Implementierung ohne `unsafe`-Code
- Einsatz eines mehrschichtigen bandbasierten linearen Systems mit Bucket-Overflow-Schwellenwert (bump threshold); Nachfolgeelemente landen in einem geordneten, präzisen Fallback-Bereich, wodurch der erfolgreiche Aufbau einer eindeutigen Schlüsselmenge sichergestellt wird
- Geschriebene Werte werden automatisch per Bitbreiten-Maske gekürzt; bei Abfragen nicht vorhandener Schlüssel wird ein beliebiger Wert gleicher Bitbreite zurückgegeben
- Streng versioniertes Serialisierungsformat, das beim Dekodieren Magic Number, Version, Bitbreite, Layout, Füllbits und Endredundanz vollständig validiert und Zero-Copy-Leihen beliebiger Byte-Slices ohne Ausrichtungsanforderung ermöglicht
- Für gängige, an Byte-Grenzen ausgerichtete Bitbreiten (8, 16, 32, 64 Bit) werden branchenfreie SIMD-Punktprodukte und vierfach verschachtelte Stapelabfragen bereitgestellt; in `no_std`-Umgebungen wird auf eine kompilierte Referenz-Vektorimplementierung zurückgegriffen

## Anwendungsbeispiel

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Statisches, schreibgeschütztes Mapping mit einer Wertbreite von 8 Bit erstellen
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Nach der Serialisierung die Ansicht per Zero-Copy leihen und direkt abfragen
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Schnittstellenbeschreibung

### BurrMap

- `from_pairs`: Erstellt ein Mapping aus vor-gehashten `(hash, val)`-Paaren und lehnt doppelte Hashes sowie Bitbreiten außerhalb des zulässigen Bereichs ab
- `from_key_vals`: Erstellt ein Mapping, indem Byte-Schlüssel mit `ihash::hash64` gehasht werden
- `get_hash` / `get_key`: Einzelne Schlüsselabfrage
- `get_batch`: Stapelweise Hash-Abfrage; schreibt das gemeinsame Präfix der Eingabe- und Ausgabeslices
- `len` / `is_empty` / `bits`: Gibt die Anzahl der Schlüssel, ob das Mapping leer ist, sowie die Wertbreite in Bit zurück
- `bytes` / `overhead_ratio`: Gibt die Gesamtzahl der serialisierten Bytes sowie den zusätzlichen Speicheranteil im Verhältnis zur idealen Untergrenze zurück
- `to_bytes` / `from_bytes`: Kodierung und Dekodierung eines binären Formats mit strenger Validierung
- `as_ref`: Leihen als Zero-Copy-Ansicht vom Typ `BurrMapRef`

### BurrMapRef

- `from_bytes`: Validiert und leiht eine Byte-Slice ohne Heap-Allokation und ohne Ausrichtungsanforderungen
- `get_hash` / `get_key` / `get_batch`: Abfrageschnittstellen, die denen von `BurrMap` entsprechen
- `len` / `is_empty` / `bits`: Gibt die Anzahl der Schlüssel, ob das Mapping leer ist, sowie die Wertbreite in Bit zurück

### Error

- `DuplicateKey`: Im Input existiert ein doppelter Schlüsselhash
- `InvalidBits`: Die Wertbreite liegt nicht im Bereich `1..=64`
- `InvalidFormat`: Magic Number, Version, reservierte Flags, Füllbits oder Endbytes sind ungültig
- `Truncated`: Der Eingabepuffer endet vorzeitig
- `InvalidLayout`: Die Einschränkungen für Kopf, Schichtparameter oder Fallback-Bereich wurden verletzt

## Abhängigkeiten

- [ihash](https://crates.io/crates/ihash): Deterministischer, schneller, nicht-kryptografischer 64-Bit-Hash
- [fearless_simd](https://crates.io/crates/fearless_simd): Plattformübergreifende SIMD-Abstraktion ohne `unsafe`
