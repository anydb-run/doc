# xor_filter

Statischer Binary-Fuse-Filter für die SST-Partitionsebene von LSM.

Beim Schreiben werden die Schlüssel als `u64` gehasht und die Tabelle aufgebaut; beim Lesen wird nur „definitiv nicht vorhanden" oder „evtl. vorhanden" geantwortet – es gibt keine falsch-negativen Ergebnisse. 8-Bit-Fingerprints bei 1 Mio. Schlüsseln entsprechen ca. 9 bits/Schlüssel, Falschpositivrate ca. 0,4 %, 3 Speicherzugriffe pro Abfrage.

Keine Abhängigkeit von `std`, nur `alloc` wird verwendet. Der Filter ist nicht selbstbeschreibend: Descriptor, Schlüsselanzahl und Fingerprint-Array bilden den gesamten Inhalt; magische Zahlen, Header, Byte-Reihenfolge und Prüfsummen werden von der äußeren SST-Seitenslot-Ebene übernommen. Die Leseseite kann die Fingerprints direkt aus dem Caching-Block entlehnen, ohne den gesamten Filter zu dekodieren.

## Leistung

1 Mio. Schlüssel, 100 k Abfragen, Apple M2 Max, Release-Build. Die Geschwindigkeitstabelle zeigt den Durchsatz in Mio. Operationen pro Sekunde – höher ist besser; bei der Speichertabelle gilt: niedriger ist besser. Der Pre-Hashing-Pfad erhält einen von der aufrufenden Ebene bereits berechneten `u64`-Wert; der ihash-key-Pfad beginnt das Hashing mit dem Rohtschlüssel.

<!-- BENCH:BEGIN -->

![Leistungsvergleich](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementierung | Build M Keys/s | Treffer M Query/s | Fehlgriff M Query/s |
| --- | ---: | ---: | ---: |
| xor_filter (Pre-Hashing) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (Cache-Ansicht) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementierung | bits/Schlüssel | Falschpositivrate | Speicher |
| --- | ---: | ---: | ---: |
| xor_filter (Pre-Hashing) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Vergleich der plattformübergreifenden Vektorbeschleunigung

Mit `cargo +nightly bench -p xor_filter --bench simd` auf einem Apple M2 Max gemessen (262144 Schlüssel, 100.000 Abfragen; alle Vektor- und Skalarpfade liefern identische Ergebnisse):

- `FastLocalBloom` Treffer: Skalar 197,35 M Abfragen/s, Vektor 368,69 M Abfragen/s, Batch 405,07 M Abfragen/s
- `FastLocalBloom` Fehlschlag: Skalar 72,76 M Abfragen/s, Vektor 379,43 M Abfragen/s, Batch 429,46 M Abfragen/s
- `Ribbon` 7-Bit-Treffer: Skalar 22.09 M Abfragen/s, Vektor 93.79 M Abfragen/s, Batch 110.89 M Abfragen/s
- `Ribbon` 7-Bit-Fehlgriff: Skalar 22.57 M Abfragen/s, Vektor 93.92 M Abfragen/s, Batch 112.53 M Abfragen/s
- `Ribbon` 8-Bit-Treffer: Skalar 26.56 M Abfragen/s, Vektor 175.78 M Abfragen/s, Batch 247.82 M Abfragen/s
- `Ribbon` 8-Bit-Fehlgriff: Skalar 26.70 M Abfragen/s, Vektor 175.50 M Abfragen/s, Batch 253.93 M Abfragen/s
- `Bf8` Batch-Abfrage: Treffer 1046.87 M Abfragen/s, Fehlgriff 982.24 M Abfragen/s

„Pre-Hashing" bedeutet, dass die Eingabe bereits ein `u64`-Wert von `ihash::hash64` ist; der Filter führt nur eine Bitrotation gemäß Seed durch und berechnet keinen vollständigen Hash mehr. Beim Vergleich mit `xorf` und `xorfilter-rs` ist diese Zeile maßgeblich – alle drei messen nur den Filter selbst. „ihash key" enthält die Hashkosten pro Schlüssel und steht für die End-to-End-Laufzeit vom Rohtschlüssel bis zum Filter.

Der Abfragepfad führt pro Schlüssel genau 3 Fingerprint-Lesezugriffe, 3 XOR-Operationen und 1 Vergleich durch – ohne Verzweigungen. Die 4-Wege-Batch-Abfrage verschränkt 12 Lesezugriffe; bei kleinen Partitionen im L1-Cache ist sie ca. 10 % schneller als die schließweise Abfrage.

Beim Build wird das Fingerprint-Array nullinitialisiert; unzugeteilte Slots bleiben 0, was einen kompletten Array-Fill erspart. Bei Fehlschlagen des Builds wird maximal 1000 Mal neu versucht; jeder Durchgang setzt nur das Zähl-Array, die Slot-Besetzungs-Flags und das Fingerprint-Array zurück – ohne erneute Allokation.

Beim Partition-Setup: 4K Schlüssel ≈ 11 bits/Schlüssel, 32K ≈ 9,75 bits/Schlüssel, 64K ≈ 9,5 bits/Schlüssel, 1 Mio. ≈ 9,0 bits/Schlüssel; der Abfrage-Durchsatz bleibt von 4K bis 64K weitgehend konstant. Bei sequenzieller Speicherung sind 64K Schlüssel möglich; bei 4-KiB-Slot-Speicherung sind 32K Schlüssel möglich, wobei das 3-KiB-Abfragfenster maximal 2 Slots überschreiten kann, 64K überschreiten stets 2 Slots.

Als Vergleichsobjekte dienen [xorf 0.13](https://crates.io/crates/xorf) und [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 und `xorfilter-rs` verwenden denselben Crate-Namen; `fusefilter` 0.1.0 lässt sich mit dem aktuellen Nightly nicht kompilieren – beider wurden von den automatisierten Benchmarks ausgenommen.

`./bench.sh` führt Criterion aus, liest `target/criterion`, generiert ein SVG und ersetzt die obige Tabelle und das Bild. Bei Upload-Fehlschlag bleibt die lokale Datei `i18n/zh/bench.svg` erhalten.

## Verwendung

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

Derselbe Schlüssel muss beim Schreiben und beim Abfragen denselben Hash-Algorithmus verwenden. Die Schlüssel-Schnittstelle verwendet fest `ihash::hash64`. Falls die aufrufende Ebene diesen Hash bereits berechnet hat, wird der Pre-Hashing-Pfad genutzt, um eine zweite Hash-Berechnung zu vermeiden.

## Schnittstelle

### Build

- `Bf8::from_keys(&keys)`: Akzeptiert Rohtschlüssel; intern werden sie mit `ihash::hash64` gehasht, sortiert und dedupliziert.
- `Bf8::try_from_hashes(&hash_li)`: Akzeptiert Hashes in beliebiger Reihenfolge; intern werden sie sortiert und dedupliziert – geeignet, wenn die aufrufende Ebene die Hashes bereits berechnet hat.
- `Bf8::from_sorted_hashes(&hashes)`: Erwartet streng aufsteigende Reihenfolge; spart Sortierung und Kopie – geeignet für im SST-Build bereits sortierte Hashes.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: Rekonstruiert einen owned-Filter aus vom Aufrufer gehaltenen Descriptor und Fingerprint. Der Aufrufer muss zuvor die äußere CRC32 und die Länge überprüfen.
- `Scratch::with_capacity(key_n)`: Reserviert wiederverwendbaren Zwischenspeicher. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` nutzen denselben Zwischenspeicher, um die wiederholte Allokation der Peeling-Arrays pro Partition zu vermeiden. Der Zwischenspeicher wird nicht serialisiert; die reinen Build-Arrays betragen ca. 26 B/Schlüssel, mit Hash-Puffer ca. 34 B/Schlüssel.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (oder `with_key_count_and_bits`): Ein 64-Byte-ausgerichteter, blockbasierter Bloom-Filter-Buildern für den sequentiellen Ein-Pass-Bau; `push_hash` setzt Bits direkt, ohne das vollständige Hash-Array zu zwischenspeichern, `finish()` gibt bei leerer Eingabe `None` zurück; mit `byte_len_for_keys` lässt sich die zu reservierende Byteanzahl im Voraus abschätzen.

### Abfrage

- `contains(hash)`: Fragt einen bereits gehashten `u64`-Wert ab; es erfolgt keine erneute Hash-Berechnung.
- `contains_key(key)`: Fragt den Rohtschlüssel ab; intern wird mit `ihash::hash64` gehasht.
- `contains_keys(keys, out)`: Batch-Abfrage von Rohtschlüsseln; jeder Schlüssel wird nur einmal gehasht, 4-Wege-Verschränkung.
- `contains_batch(hashes, out)`: Batch-Abfrage von Pre-Hashed-Werten; Ergebnisse werden in `out` geschrieben.
- `contains_batch_vec(hashes)`: Batch-Abfrage von Pre-Hashed-Werten; gibt ein neu allokiertes `Vec<bool>` zurück.

Batch-Schnittstellen bearbeiten nur den gemeinsamen Präfixbereich von `keys` und `out`; überschüssige Einträge behalten ihren ursprünglichen Wert.

### Borrowen und Rekonstruktion

- `as_ref()`: Borrowt den Filter ohne Kopie.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: Rekonstruiert eine View aus Descriptor und Fingerprint-Slice im Caching-Block; es wird nur Layout und Länge validiert.
- `Filter::from_parts` nimmt einen `Vec` entgegen, `Ref::from_parts` eine Slice; Erstere besitzt die Fingerprints, Letztere borrowed sie.
- `desc()` gibt `Desc` zurück, `fingerprint_li()` das ursprüngliche Fingerprint-Array.

`Bf8`, `Bf16`, `Bf32`, `Bf64` sind Aliase für vier Fingerprint-Breiten. Standardmäßig wird `Bf8` verwendet; für eine niedrigere Falschpositivrate `Bf16`, ca. 18 bits/Schlüssel, Falschpositivrate ca. 0,0015 %.

### Slotbasierte Abfrage

Das Fingerprint-Array einer SST kann in nicht zusammenhängenden 4-KiB-Rohslots abgelegt werden. In diesem Fall wird kein `Ref` konstruiert; stattdessen wird direkt mit `Desc` abgefragt:

- `Desc::probe::<T>(hash)` gibt `Probe { fingerprint, index_li }` zurück; die drei Indizes liegen in drei aufeinanderfolgenden Segmenten, das Fenster beträgt `3 * seg_len`.
- Die Speicherebene berechnet mit `index * size_of::<T>()` den Byte-Offset, teilt durch `slot_bytes` und erhält Slot-Nummer und Slot-Innenoffset. Nur die Slots, die das Fenster abdecken, werden geladen (32K: typischerweise 1–2, 64K: max. 3); nach CRC-Prüfung der Slots werden die drei Fingerprints gelesen und per XOR gebildet.
- `Desc::fingerprint_len()` gibt die Gesamtzahl der Fingerprints zurück und dient der Validierung des Slot-Abdeckungsbereichs.

Bei Bf8 beträgt `seg_len` einer 32K-Schlüssel-Partition 1024, das Fenster 3 KiB, maximal 2 4-KiB-Slots; bei einer 64K-Partition beträgt das Fenster 6 KiB und überschreitet stets 2 Slots (Bf16: Fenster 12 KiB, 3 Slots).

### Metadaten

- `len()`: Anzahl der insertierten Hashes.
- `is_empty()`: Ob der Filter leer ist.
- `bits_per_key()`: Fingerprint-Bits pro Schlüssel.
- `bytes()`: Byte-Größe des Fingerprint-Arrays, ohne äußeren Header und Prüfsumme.

## Offenes Format

Der Filter schreibt weder Header noch magische Zahlen. Die äußere SST-Seitenslot-Ebene ist für Kind, Partitionsnummer, Länge und CRC32 zuständig; dieselben Fingerprints können daher in SST-Seiten, Cache oder mmap abgelegt werden, ohne erneut dekodiert zu werden.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: Anzahl der insertierten Hashes
- Fingerprint-Array: `seg_count_len + 2 * seg_len` Elemente, Breite 8, 16, 32 oder 64 Bit
- Byte-Reihenfolge und Integrität: Wird von der äußeren Ebene festgelegt; Schreiben und Lesen müssen konsistent sein

Die Länge des Fingerprint-Arrays ist durch den Descriptor eindeutig bestimmt. `seg_len` ist eine 2-Potenz ≥ 4, maximal 1048576; `seg_count_len` ist ein ganzzahliges Vielfaches von `seg_len`.

Ein leerer Filter hat `n` = 0 und ein leeres Fingerprint-Array; Abfragen bleiben trotzdem möglich.

## Build-Fehler und Korruption

Der Binary-Fuse-Build kann bei extremen Eingaben fehlschlagen und `Error::BuildFailed` zurückgeben; es wird nicht gepancht. Bei Fehlschlag des Partition-Builds wird die Partition halbiert und erneut aufgebaut; schlägt das ebenfalls fehl, wird für diese Partition kein Filter erstellt, und der Lesepfad greift direkt auf die Daten-Seiten zu. Kein Fallback auf Bloom.

Eine Korruption des Fingerprint-Inhalts lässt sich nicht über die Layout-Validierung feststellen. Die Leseseite muss zuerst die äußere CRC32 überprüfen und dann `Ref::from_parts` aufrufen; das Überspringen der Validierung kann dazu führen, dass vorhandene Schlüssel als nicht vorhanden erkannt werden. Inkonsistentes Layout ergibt `Error::InvalidLayout` oder `Error::LengthMismatch`.

Die Implementierung hängt von [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) und [ihash](https://crates.io/crates/ihash) ab, die alle unter `no_std` verwendet werden können. Bei aktiviertem `std`-Feature aktivieren `FastLocalBloom`, `FastBloom` und `Ribbon` über `fearless_simd` automatisch plattformübergreifende Vektorbeschleunigung; andernfalls wird auf die Skalarimplementierung zurückgegriffen.
