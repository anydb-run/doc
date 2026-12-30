# Sganio ffiniau cofnodion ar draws blociau

Lleoleiddio cofnodion cyflawn o lif bytiau wedi'u rannu yn unigol. Mae'r sganiwr yn cadw cyflwr dechrau maes, cyfeirio a hymddangosio, heb storio'r mewnbwn na neilltuo cof. Addas ar gyfer darllen testun wedi'i wahanu bloc wrth bloc neu anfon cofnodion wedi'u codio llinell wrth linell.

## Defnydd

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

Mae `Scanner::csv` yn derbyn y gwahanwr, y dyfynnod a'r nod ymddangosyn yn dilynol. Dim ond dyfynnod ar ddechrau maes sy'n agor cyfeirio. Pan fo'r dyfynnod a'r nod ymddangosyn yr un peth, mae dau ddyfynnod yn olynol yn cynrychioli dyfynnod llythrennol. Gellir eu hadnabod yn gywir hyd yn oed os yw'r ddau fyt yn perthyn i wahanol flociau data. Mae `Scanner::text` yn neidio dros un byt ar ôl nod ymddangosyn.

Mae `feed` yn derbyn dim ond y rhan heb ei sganio eto. Cyfrifir yr hyd a ddychwelir o ddechrau'r darn presennol, gan gynnwys y llinell newydd derfynol. Pan fydd ffin yn cael ei chyrraedd, ailosodir y cyflwr yn awtomatig; gellir pasio'r darn sy'n weddill yn barhau. Mae dychwelyd `None` yn golygu bod y bloc presennol wedi'i ddefnydu'n llawn; cadwch y cyflwr a phaswch y bloc nesaf. Galwch `reset` i fagu'r cofnod presennol.

Mae `split` yn cymryd gollwng uniongyrchol o gofnodion y byffer cyflawn, gan gadw diweddau llinell a'r segment diweddol heb linell newydd. Dim ond ffiniau y mae'n eu rhannu. Pan fydd y mewnbwn yn dod i ben, penderfynir gan y dehonglydd uwch a yw dyfynnod anghyflawn yn cael ei dderbyn a sut i adrodd camgymeriadau maes.
