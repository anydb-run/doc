# Rekordsgrensskandeering oor blokke

Lokaliseer volledige rekords in 'n willekeurig verdeelde greepstroom. Die skandeerder behou die veldebeginposisie, aanhalingstoestand en ontsnappingstoestand; dit stoor nie die invoer nie en ken geen geheue toe nie. Geskik om afgeskeide teks bloksgewys te lees of gekodeerde rekords reeks per reeks te stuur.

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

`Scanner::csv` ontvang onderskeidelik die skeier, aanhalingsteken en ontsnappingsteken. Slegs 'n aanhalingsteken aan die begin van 'n veld aktiveer aanhaling. As die aanhalingsteken en ontsnappingsteken dieselfde is, dui twee opeenvolgende aanhalingstekens 'n letterlike aanhalingsteken aan. Selfs as hierdie twee grepe in verskillende datablokke val, word dit korrek herken. `Scanner::text` slaan een greep ná 'n ontsnappingsteken oor.

`feed` ontvang slegs die nog nie-geskandeerde gedeelte. Die teruggegee lengte word vanaf die beginpunt van die huidige snit bereken, insluitende die afsluitende nuwereël. Wanneer 'n grens bereik word, word die toestand outomaties teruggestel; die oorblywende snit kan voortgesit word. `None` dui aan dat die huidige blok uitgeput is; die toestand bly behoue vir die volgende blok. Roep `reset` aan om die huidige rekord te laat vaar.

`split` leen direk rekords uit die volledige buffervoorraad en behou die reëleinde en die laaste segment sonder nuwereël. Dit verdeel slegs die grense. Of onvolledige aanhalingstekens aan die einde van die invoer aanvaar word, en hoe veldfoute aangemeld word, word deur die oorkoepelende ontleder bepaal.
