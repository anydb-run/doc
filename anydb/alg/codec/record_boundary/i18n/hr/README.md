# Skeniranje granica zapisa između blokova

Pronalaženje cjelovitih zapisa u bilo kojem razdijeljenom toku bajtova. Skener zadržava početke polja, stanje navođenja i eskapiranja, ne sprema ulaz niti dodjeljuje memoriju. Pogodno za čitanje odvojenog teksta po blokovima ili slanje kodiranih zapisa po redovima.

## Upotreba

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

`Scanner::csv` redom prima separator, znak navođenja i eskapni znak. Samo znak navođenja na početku polja aktivira navođenje. Ako su znak navođenja i eskapni znak isti, dva uzastopna znaka navođenja predstavljaju doslovni znak navođenja. To se ispravno prepoznaje čak i kada ti bajtovi pripadaju različitim blokovima podataka. `Scanner::text` preskače jedan bajt nakon eskapnog znaka.

`feed` prima samo dio koji još nije skeniran. Vraćena duljina računa se od početka trenutačnog presjeka i uključuje završni prelom retka. Kada se dosegne granica, stanje se automatski resetira, a preostali presjek može se nastaviti predavati. Vraćanje `None` znači da je trenutačni blok potrošen; stanje se zadržava za sljedeći blok. Za odustajanje od trenutačnog zapisa pozovite `reset`.

`split` izravno posuđuje zapise iz potpunog međuspremnika, zadržavajući završetak redaka i posljednji dio bez preloma. On samo razdvaja granice. Hoće li se na kraju ulaza prihvatiti nepotpuni navodi i kako će se prijaviti pogreške u poljima određuje parser višeg sloja.
