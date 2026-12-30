# Skeniranje meja zapisov med bloki

V poljubno razdeljenem toku bajtov poišči popolne zapise. Skenirnik ohranja stanje začetka polja, navajanja in pobega, ne shranjuje vnosa in ne prireja pomnilnika. Primeren je za branje ločenega besedila po blokih ali pošiljanje kodiranih zapisov po vrsticah.

## Uporaba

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

`Scanner::csv` zaporedoma sprejme ločilo, narekovaje in pobeg. Navajanje vklopijo samo narekovaji na začetku polja. Če sta narekovaj in pobeg enaka, dva zaporedna narekovaja pomenita literalni narekovaj. Pravilno se presodi tudi, če ta dva bajta pripadata različnima podatkovnima blokoma. `Scanner::text` preskoči en bajt za pobegom.

`feed` sprejme le še neskenerirani del. Vrnjena dolžina se izračuna od začetka trenutnega reza in vključuje končno novo vrstico. Ob dosegu meje se stanje samodejno ponastavi, preostanek reza pa se lahko posreduje naprej. `None` pomeni, da je trenutni blok porabljen; stanje se ohrani za naslednji blok. Za opustitev trenutnega zapisa pokličite `reset`.

`split` neposredno izposodi zapise iz celotnega medpomnilnika, ohrani konce vrstic in zadnji del brez nove vrstice. Določi samo meje. Ali se ob koncu vnosa sprejmejo nepopolni narekovaji in kako se poroča o napakah v poljih, odloči razčlenjevalnik višje ravni.
