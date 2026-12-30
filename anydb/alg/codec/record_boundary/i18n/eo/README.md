# Skanado de registroj trans blokoj

El ajne dividita bajtofluo trovi kompletajn registrojn. La skanilo konservas la komencon de la kampoj, la citadon kaj la eskapstatuson, sen stoki la enigaĵon aŭ asigni memoron. Ĝi taŭgas por bloke legi apartigitan tekston aŭ sendi koditajn registrojn linio post linio.

## Uzo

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

`Scanner::csv` akceptas sinsekve la apartigilon, la citilon kaj la eskapilon. Nur citilo ĉe la komenco de kampo aktivigas citadon. Se la citilo kaj la eskapilo samas, du sinsekvaj citiloj signifas unu literan citilon. Tio estas ĝuste detektata eĉ se tiuj du bajtoj apartenas al malsamaj datumblokoj. `Scanner::text` preterlasas unu bajton post eskapilo.

`feed` akceptas nur la parton, kiu ankoraŭ ne estis skanita. La revenigita longo estas kalkulata ekde la komenco de la nuna tranĉaĵo, inkluzive de la fina novlinio. Kiam atingiĝas limo, la stato aŭtomate resetiĝas, kaj la restanta tranĉaĵo povas esti plu transdonita. `None` indikas, ke la nuna bloko jam estas eluzita; la stato restas konservita por la sekva bloko. Por rezigni pri la nuna registro, nomu `reset`.

`split` rekte pruntedemas registrojn el la kompleta bufero, konservante la linifinon kaj la lastan segmenton sen novlinio. Ĝi nur dividas la limojn. Ĉu nekompletaj citiloj estas akceptataj ĉe la fino de la enigaĵo kaj kiel kampaj eraroj estas raportataj, tion decidas la supera analizilo.
