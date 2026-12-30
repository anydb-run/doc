# Geordnete Schlüssel-Histogramme

`ord_histogram` verarbeitet sortierbare Schlüssel. Durch eine einzige Sortierung werden die Häufigkeit, die ursprüngliche Position und der Korrelationskoeffizient zwischen Schlüsselreihenfolge und Position für jeden Schlüssel ermittelt. Zudem können Histogramme mit unterschiedlicher Bucket-Anzahl erstellt werden. Das Verfahren eignet sich für Byte-Strings, ganze Zahlen und zusammengesetzte Schlüssel.

## Verwendung

Gleiche Schlüssel landen stets im selben Bucket. Selbst wenn ein Hotspot über die Zielgrenze eines Buckets hinausragt, bleibt seine Häufigkeit vollständig erhalten.

```rust
use std::{
  num::NonZeroUsize,
  ops::Bound::{Included, Unbounded},
};

use ord_histogram::Ranked;

fn main() {
  let data = Ranked::new(vec![3, 1, 2, 2, 2]);
  let hist = data.histogram(NonZeroUsize::new(2).unwrap());
  assert_eq!(hist.selectivity_eq(&2), 0.6);
  assert_eq!(hist.selectivity_range(Included(&2), Unbounded), 0.8);
  assert_eq!(data.into_counts(), [(1, 1), (2, 3), (3, 1)]);
}
```

## Schätzverfahren

- `Ranked::new` sortiert die Schlüssel und ermittelt für gleichwertige Schlüssel den mittleren Rang. Innerhalb desselben Puffers werden die Häufigkeiten komprimiert und die Kovarianz gruppenweise kumuliert. Bei leeren Stichproben oder Konstanten wird der Korrelationskoeffizient konventionell auf eins gesetzt.
- `histogram` passt das Ziel anhand der verbleibenden Zeilenanzahl und der Bucket-Anzahl an, wobei jeder Bucket mindestens einen eindeutigen Schlüssel enthalten muss. Für jeden Bucket werden die Schlüssel an beiden Enden samt ihrer Häufigkeiten, die kumulierte Zeilenanzahl sowie die Anzahl der unterschiedlichen Werte im Bucket erfasst.
- `selectivity_eq` lokalisiert die Buckets mittels binärer Suche. Die Häufigkeiten an den Bucket-Grenzen werden exakt ermittelt, während für die Lücken zwischen den Buckets null zurückgegeben wird. Für andere Schlüssel innerhalb eines Buckets wird die mittlere Häufigkeit nach Abzug der beiden Grenzwerte verwendet, was zu einer möglichen Überschätzung nicht vorhandener Schlüssel führen kann.
- `selectivity_range` unterscheidet mithilfe von `Bound` offene und geschlossene Intervalle und lässt sich mit zwei binären Suchen ermitteln. Vollständige Buckets sowie bereits bekannte Grenzwerte werden anhand der tatsächlichen Zeilenanzahl berechnet. Wenn die Schlüssel lediglich eine Reihenfolge aufweisen, lassen sich die Abstände innerhalb eines Buckets nicht ableiten. Bei einer unbekannten Grenze wird der mittlere Rang im Inneren des Buckets angenommen; befinden sich zwei unterschiedliche Grenzen im selben Bucket, wird die erwartete Spannweite bei gleichmäßiger Verteilung geschätzt. Bei schiefer Verteilung oder schmalen Intervallen sollte die Bucket-Anzahl erhöht oder eine exakte Zählung beibehalten werden.

## Speicherbedarf und Komplexität

Die Sortierung der Stichprobe benötigt O(n log n) Zeit; danach erfolgt die Bucket-Einteilung linear in Abhängigkeit von der Anzahl der unterschiedlichen Schlüssel. Das Histogramm kopiert lediglich die Grenzwertschlüssel, sodass Abfragen O(log b) benötigen, wobei b die Anzahl der Buckets ist. `into_counts` übergibt den Sortierpuffer. `retain_frequent` wählt zunächst aus und sortiert anschließend; die Präfixe werden in absteigender Häufigkeitsreihenfolge und bei gleicher Häufigkeit in aufsteigender Schlüsselreihenfolge beibehalten. Beide Verfahren behalten die ursprüngliche Kapazität bei; bei langfristiger Speicherung kleiner Ergebnisse kann die Kapazität bei Bedarf reduziert werden.

## Bereits aggregierte Häufigkeiten

Wenn bereits Häufigkeiten als streng ansteigende positive ganze Zahlen pro Schlüssel vorliegen, kann das Histogramm direkt mit `Histogram::from_counts` erstellt werden. Der Zeitaufwand wächst linear mit der Anzahl der unterschiedlichen Schlüssel, ohne dass eine Aufteilung nach Gewichten erfolgt. Unsortierte oder doppelte Schlüssel, Gewichte von null oder ein Überlauf der Gesamtsumme führen zu `None`.

`compact_counts` führt die Gewichte benachbarter Schlüssel vor Ort zum maximalen Schlüssel der jeweiligen Gruppe zusammen, was sich für die Speicherung von Statistiken mit begrenztem Bereich eignet. Bei einer Kapazität größer eins werden der kleinste und der größte Schlüssel beibehalten, während das Gesamtgewicht unverändert bleibt. Der Rückgabewert gibt den maximalen Fehler in der kumulierten Zeilenanzahl an, der durch diese Kompaktierung entsteht. Bei mehrfacher Kompaktierung muss die Obergrenze des Fehlers kumuliert werden. Die komprimierten Gewichte dürfen nicht als exakte Häufigkeiten einzelner Schlüssel verwendet werden.
