# ec_simd

Systematische Reed-Solomon-Erasure-Codierung für objektbasierten Speicher. Beim Schreiben werden die ursprünglichen Datenfragmente beibehalten und Paritätsfragmente erzeugt. Bei Leseanfragen mit offline geschalteter Festplatte kann nur der benötigte Bytebereich wiederhergestellt werden. Die Hintergrundreparatur kann alle fehlenden Fragmente auf einmal ergänzen.

## Verwendung

Die Fragmente in der Reihenfolge Datenfragmente zuerst, Paritätsfragmente danach übergeben. Im Beispiel sind das Datenfragment `b` und das Paritätsfragment `q` nicht verfügbar.

```rust
use ec_simd::{Codec, Result};

fn main() -> Result<()> {
  let codec = Codec::new(3, 2)?;
  let mut a = [0x11; 4096];
  let b = [0x22; 4096];
  let mut c = [0x44; 4096];
  let mut p = [0; 4096];
  let mut q = [0; 4096];
  codec.encode(&[&a, &b, &c], &mut [&mut p, &mut q])?;

  // Degradiertes Lesen stellt nur den angeforderten Bereich wieder her und überspringt fehlende Paritätsfragmente.
  let mut out = [0; 512];
  let present = [true, false, true, true, false];
  codec.reconstruct_data(
    &mut [
      &mut a[512..1024],
      &mut out,
      &mut c[512..1024],
      &mut p[512..1024],
      &mut [],
    ],
    &present,
  )?;
  assert_eq!(out, b[512..1024]);

  // Die Hintergrundreparatur ergänzt zwei Fragmente.
  let mut data = [0; 4096];
  let mut parity = [0; 4096];
  codec.reconstruct(
    &mut [&mut a, &mut data, &mut c, &mut p, &mut parity],
    &present,
  )?;
  assert_eq!(data, b);
  assert_eq!(parity, q);
  Ok(())
}
```

## Schreiben und Lesen

- `Codec::new(k, p)` legt die Anzahl der Datenfragmente und der Paritätsfragmente fest; beide sind positiv und ihre Summe beträgt höchstens 255. Eine Instanz kann über mehrere Stripes hinweg wiederverwendet werden.
- `encode` setzt voraus, dass alle Fragmente gleich lang sind. Wenn am Ende weniger als ein Stripe verbleibt, füllt der Aufrufer auf und speichert die ursprüngliche Länge.
- `reconstruct_data` dient dem degradierten Lesen. Alle verfügbaren Fragmente und Zielpuffer müssen denselben Bereich innerhalb des Fragments abdecken. Fragmente, die nicht gelesen wurden oder deren Prüfsummenprüfung fehlgeschlagen ist, werden als `false` markiert. Für fehlende Fragmente, die nicht wiederhergestellt werden müssen, wird ein leerer Slice übergeben; Paritätsfragmente bleiben unverändert.
- `reconstruct` dient der Reparatur; für alle fehlenden Fragmente müssen gleich lange beschreibbare Puffer bereitgestellt werden. Übersteigt die Gesamtzahl der fehlenden Fragmente `p`, geben beide Wiederherstellungsschnittstellen `TooManyMissing` zurück.

Die Erasure-Codierung kann fehlerhafte Fragmente nicht erkennen, die fälschlicherweise als verfügbar markiert sind. Beim Lesen wird zuerst die Fragmentprüfsumme verifiziert; ein Bereichslesevorgang muss die entsprechende Prüfsummeneinheit abdecken.

## Speicherformat

Es wird GF(2⁸) mit dem primitiven Polynom `0x11d` verwendet. Die Koordinate der Datenspalte `j` ist `z = p + j`, der Koeffizient der Paritätszeile `i` ist `z / (i XOR z)`; die Division erfolgt im endlichen Körper, Zeilen und Spalten sind nullbasiert.

Das erste Paritätsfragment ist das XOR aller Datenfragmente. Dieses Format ist mit unnormalisierten alten Paritätsfragmenten nicht kompatibel. In den Objektmetadaten sollten Codierungsformat, Fragmentlayout und Stripe-Größe aufgezeichnet werden. Bei der Migration müssen die Paritätsfragmente aus den vollständigen Daten neu erzeugt werden.

## Rechenaufwand

Konstruktion, Codierung und Wiederherstellung kommen ohne Heap-Allokationen aus. Der allgemeine Wiederherstellungspfad verwendet Stack-Arrays fester Größe zur Speicherung von Koordinaten und Gewichten und berechnet die Wiederherstellungskoeffizienten direkt anhand der Positionen fehlender Fragmente.

Jedes Fragment verarbeitet `L` Bytes; es fehlen `d` Datenfragmente, und es werden `r` Fragmente ausgegeben.

- Die Codierungszeit beträgt O(k + p + kpL).
- Die Wiederherstellungszeit beträgt O(k + p + kd + krL). Wenn nur ein Datenfragment fehlt und das erste Paritätsfragment verfügbar ist, erfordert die Wiederherstellung dieses Fragments lediglich ein XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) bietet Vektoroperationen. Die Low-Level-Schnittstellen `mul_slice`, `mul_add_slice` und `xor_slice` verarbeiten nur den Präfix im Bereich der Überlappungslänge von Ein- und Ausgabe.
