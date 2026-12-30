# Histogramm gleicher Tiefe

`equi_depth` komprimiert numerische Stichproben in geordnete Buckets zur Schätzung der Punktdichte, des Intervallanteils und der Partition-Zusammenführungsstatistik. Jeder Bucket speichert Obergrenze und Zählung, während das Histogramm den Minimalwert gesondert ablegt.

## Zusammenführung von Partitionen

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## Verfügbare Schnittstellen

- `build` nimmt unsortierte Stichproben entgegen, entfernt nichtendliche Werte und sortiert die verbleibenden in-place. `from_sorted` übernimmt bereits aufsteigend sortierte, endliche Stichproben. Buckets mit gleicher Obergrenze werden zusammengefasst; die tatsächliche Bucket-Anzahl kann unter der Obergrenze liegen.
- `merge` bewegt zwei Zeiger schrittweise anhand der Obergrenzen vor. Innerhalb der Buckets wird die kumulierte Zählung unter Annahme einer Gleichverteilung geschätzt, woraufhin die Differenzen benachbarter Werte berechnet werden. Die Laufzeit der Zusammenführung wächst linear mit der Anzahl der Eingabebuckets; es wird lediglich Speicher für das Ergebnis allokiert. Die Gesamtzahl bleibt unverändert, eine Neuaufteilung der Buckets führt zu Präzisionsverlusten, und die Zusammenführungsreihenfolge kann die Verteilung beeinflussen.
- `selectivity_eq` lokalisert per binärer Suche den Bucket, in dem der numerische Wert liegt. Ein Punkt-Bucket entspricht ausschließlich diesem Punkt; außerhalb des Wertebereichs wird die Dichte des Rand-Buckets übernommen. `selectivity_range` schätzt den Abdeckungsgrad eines abgeschlossenen Intervalls, wobei ein fehlendes Ende einen unbeschränkten Bereich anzeigt.
- Mit `lower()` und `bucket_li()` werden der Minimalwert und die Buckets ausgelesen. Ein leeres Histogramm wird mit `Histogram::default()` erstellt. Bei der Wiederherstellung eines nichtleeren Histogramms prüft `restore`, ob die Obergrenzen aufsteigend sind, die Zählungen positiv sind und die Gesamtmenge nicht überläuft.
