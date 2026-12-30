# Scanning af postgrænser på tværs af blokke

Find komplette poster i en vilkårligt opdelt bytestrøm. Scanneren sporer feltstart, citatstatus og escape-status, men gemmer ikke inddata og allokerer ikke hukommelse. Velegnet til blokvis læsning af adskilt tekst eller linjevis afsendelse af kodede poster.

## Brug

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` modtager separatoren, citattegnet og eskapetegnet i rækkefølge. Kun et citattegn i begyndelsen af et felt aktiverer citatstatus. Hvis citattegn og eskapetegn er identisk, betegner to på hinanden følgende citattegn et bogstavligt citattegn. Det kan afgøres korrekt, selv når de to bytes befinder sig i forskellige datablokke. `Scanner::text` springer én byte over efter et eskapetegn.

`feed` modtager kun den del, der endnu ikke er scannet. Den returnerede længde beregnes fra startpunktet i det aktuelle udsnit og inkluderer det afsluttende linjeskift. Når en grænse nås, nulstilles status automatisk, og det resterende udsnit kan fortsat sendes ind. `None` returneres, når den aktuelle blok er udtømt; status bevares, mens den næste blok sendes. Når den aktuelle post opgives, kaldes `reset`.

`split` låner direkte poster fra den fulde buffer og bevarer linjeafslutning samt det sidste afsnit uden linjeskift. Den opdeler kun grænser. Om ufuldstændige citater accepteres ved indataslutning og hvordan feltfejl rapporteres, afgøres af den overordnede parser.
