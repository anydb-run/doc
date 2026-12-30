# tier_codec

Eine hierarchische Komprimierungs- und Dekomprimierungsbibliothek für Single-Core-Speicher-Engines. Je nach Eingabemerkmalen und Speicherschicht wird unveränderte Speicherung, LZ4- oder Zstd-Komprimierung gewählt.

## Kerneigenschaften

- `LocalTierCodec` darf nur in dem Thread verwendet werden, in dem es erstellt wurde. Beim ersten Ausleihen durch `with_local_tier_codec` wird ein ausgerichteter Codec auf dem Heap erstellt, im selben Thread anschließend wiederverwendet und beim Beenden des Threads freigegeben. Verschachteltes Ausleihen gibt `CodecBusy` zurück. Die Dekodierung roher Frames erfordert keine Initialisierung des Codecs.
- Magic-Numbers und schneller Hochentropie-Filter: Erkennt automatisch bereits komprimierte Magic-Numbers wie JPEG, PNG, WebP, MP4, HEIC, GZIP und ZSTD und umgeht diese direkt. Bei großen Eingaben werden Stichproben mittels FearlessSIMD zur Verteilungsanalyse verwendet; inherited_high_entropy kann transparent weitergegeben werden, um wiederholte Erkennungen zu vermeiden.
- Nutzen und Sicherheitsvorkehrungen: Bei einer Kompressionsrate von unter etwa 3,125 % oder bei zu kleinen Eingaben wird automatisch auf Raw zurückgegriffen; Dekompressionsgrenzen und Dekodierungsfenster werden streng geprüft, um Decompression-Bombs zu verhindern.

## Anwendungsbeispiel

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
