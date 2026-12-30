# Byte-akordeen orokorren parekatzea

Byte-kate edozein zuzenean parekatzen du, baita byte zeroak eta UTF-8 baliogabeak ere; ez du karaktereen deskodeatzerik behar. Gakoak iragazteko, ostalari-arauetarako eta SQLko `LIKE` baldintzetarako egokia da. Parekatzeak sarrera osoa hartzen du, eta ez du memoria esleitzen prozesu osoan.

## Byte-akordeen orokorrak

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` funtzioak maiuskulak eta minuskulak bereizten ditu. `*`-ek edozein luzerako byte-kate bat parekatzen du, eta `?`-k byte bat. `[a-z]` eta `[z-a]` tarteen baliokideak dira; hasierako `^`-k multzoa alderantzikatzen du. Atzaparrak hurrengo bytea ihes-ikur gisa interpretatzen du, eta itxi gabeko ezkerraldeko parentesiak karaktere gisa parekatzen dira.

## SQLko LIKE

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // `%`-ek edozein kopiatan karaktere parekatzen ditu, eta `_`-k karaktere bat, ez byte bat.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Letra ingelesezek soilik aldatzen dute maiuskulaz eta minuskulaz.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' karakterearen ondoren datorren ehuneko-marka literal bihurtzen du.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Eredua ezin da ihes-karaktere batekin amaitu.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: Maiuskulak eta minuskulak bereizten ditu; lehenespena barratxola erabiltzea da ihes-karaktere gisa.
- `like_match_ci`: Letra ingelesezek ez dute maiuskula-minuskula bereizten; lehenespena barratxola erabiltzea da ihes-karaktere gisa.
- `like_match_with`: Ihes-karaktere pertsonalizagarria; `None` igorrita, ihesa desgaitzen da, eta `Fold::Ascii` erabiliz letra ingelesezak txikitzen dira.

`_` Unicode-ren kode-puntuaren arabera zenbatzen da: txinatar karaktere bakoitzak edo emoji bakoitzak `_` bat hartzen du. Ihesaren egiaztapena ordezko-karakterearen aurretik egiten da; beraz, `ESCAPE '%'`-k ehuneko-marka literal bat aurki dezake. Unicode-ren maiuskula-minuskula osoa txikitu behar denean, bi muturrak minuskulara bihurtu eta gero erabili `like_match`.

## Hautuak

`LIKE`-k azken `%`-aren atzeraegiteko kokalekua baino ez du gordetzen, eta atzeraegitea aurrera baino ez da egiten. Eredua finkoa denean, denbora testuaren luzerarekin linealki handitzen da; kasu txarrenean, testuaren luzerak ereduaren luzera biderkatzea baino ez du gainditzen. Hasierako testu-literalak behin konparatzen dira zatiketa bidez; `%`-ren ondorengo testu-literal jarraitu eta maiuskula-minuskula bereizten direnak, berriz, behin bilatzen dira karaktere bidez.

Byte-ak erabiltzen dituzten ordezko-karaktereek ere luzera aldakorreko azken ordezko-karakterearen kokalekua baino ez dute gordetzen; baina atzeraegitean ereduaren amaiera behin eta berriz konparatu daiteke, eta eredu luzeek edo sarrera errepikakunek denbora handitu dezakete.

Biak ere eredu eta testu laburretarako dira. Eredu bera testu oso luze batean behin eta berriz parekatu behar bada, indize alderantzikatu bat edo adierazpen erregular aurrekonpilatu bat erabili behar da.
