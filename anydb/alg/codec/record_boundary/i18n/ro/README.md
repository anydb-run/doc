# Scanare a granițelor de înregistrare între blocuri

Localizează înregistrări complete dintr-un flux de octeți divizat arbitrar. Scannerul păstrează starea de început de câmp, de citare și de escapare, fără a stoca intrarea și fără a aloca memorie. Potrivit pentru citirea pe blocuri a textului delimitat sau pentru transmiterea pe rânduri a înregistrărilor codificate.

## Utilizare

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

`Scanner::csv` primește succesiv separatorul, ghilimelele și caracterul de escapare. Doar ghilimelele de la începutul unui câmp activează citarea. Când ghilimelele și caracterul de escapare sunt identice, două ghilimele consecutive reprezintă o ghilimeală literală. Detectarea este corectă chiar dacă cei doi octeți se află în blocuri de date diferite. `Scanner::text` sare peste un octet care urmează unui caracter de escapare.

`feed` primește doar porțiunea nescanată. Lungimea returnată se calculează de la începutul secțiunii curente și include noul rând final. La atingerea unei granițe, starea se resetează automat, iar secțiunea rămasă poate fi transmisă în continuare. `None` indică faptul că blocul curent a fost epuizat; starea se păstrează pentru transmiterea blocului următor. Apelați `reset` pentru a abandona înregistrarea curentă.

`split` împrumută direct înregistrările dintr-un buffer complet, păstrând terminațiile de linie și ultimul segment fără noul rând. Acesta delimitează doar granițele. La sfârșitul intrării, acceptarea sau nu a ghilimelelor incomplete și modul de raportare a erorilor de câmp sunt decise de parserul de nivel superior.
