# Scannen van recordgrenzen over blokken heen

Localiseer volledige records in een willekeurig opgedeelde byte-stroom. De scanner onthoudt de startpositie van velden, de aanhalingstatus en de escapestatus, maar bewaart geen invoer en reserveert geen geheugen. Geschikt voor het bloksgewijs lezen van gescheiden tekst of het per regel verzenden van gecodeerde records.

## Gebruik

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

`Scanner::csv` accepteert achtereenvolgens een scheidingsteken, aanhalingstekens en een escape-teken. Alleen een aanhalingsteken aan het begin van een veld activeert de aanhalingstatus. Wanneer het aanhalingsteken en het escape-teken overeenkomen, staan twee opeenvolgende aanhalingstekens voor een letterlijk aanhalingsteken. Dit wordt correct herkend, zelfs als de twee bytes in verschillende datablokken liggen. `Scanner::text` slaat één byte na een escape-teken over.

`feed` accepteert alleen het nog niet gescande deel. De geretourneerde lengte wordt berekend vanaf het begin van de huidige slice en omvat de afsluitende nieuwe regel. Bij het bereiken van een grens wordt de status automatisch gereset; de resterende slice kan verder worden doorgegeven. Een terugkeerwaarde van `None` geeft aan dat het huidige blok is uitgeput; de status wordt behouden voor het volgende blok. Roep `reset` aan om het huidige record te verwerpen.

`split` leent records direct uit de volledige buffer en behoudt de regelafsluiting alsook het laatste segment zonder nieuwe regel. Het splitst uitsluitend op grenzen. Of onvolledige aanhalingstekens aan het einde van de invoer worden geaccepteerd en hoe veldfouten worden gemeld, is aan de bovenliggende parser.
