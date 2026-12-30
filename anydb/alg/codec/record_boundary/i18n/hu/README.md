# Határokon átívelő rekordhatár-keresés

Bármilyen felosztású bájtfolyamból megkeresi a teljes rekordokat. A szkenner megőrzi a mezőindító, az idézési és az escape-állapotot, de nem tárolja a bemenetet, és nem foglal memóriát. Alkalmas az elválasztójeles szöveg blokkonkénti beolvasásához vagy a kódolt rekordok soronkénti továbbításához.

## Használat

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

A `Scanner::csv` sorrendben fogadja el az elválasztót, az idézőjelet és az escape-karaktert. Csak a mező elején álló idézőjel nyitja meg az idézést. Ha az idézőjel és az escape-karakter megegyezik, két egymást követő idézőjel szó szerinti idézőjelet jelent. Ez akkor is helyesen felismerhető, ha a két bájtszimbólum különböző adatkockákhoz tartozik. A `Scanner::text` kihagyja az escape-karaktert követő egyetlen bájtszimbólumot.

A `feed` csak az addig be nem dolgozott részt fogadja el. A visszaadott hossz a jelenlegi szelet kezdettől számítandó, és tartalmazza a záró sortörést. Határ elérésekor az állapot automatikusan visszaáll, a fennmaradó szelet továbbadható. A `None` visszatérési érték azt jelzi, hogy a jelenlegi blokk teljesen feldolgozásra került; az állapot megőrzése után a következő blokk továbbadható. A jelenlegi rekord elvetéséhez hívja meg a `reset` függvényt.

A `split` közvetlenül hivatkozik a teljes pufferben lévő rekordokra, megőrizve a sorvégjelet és a sortörés nélküli utolsó szakaszt. Kizárólag a határokat határozza meg. A bemenet végén a hiányos idézőjelek elfogadása, illetve a mezőhibák jelzésének módja a felsőbb szintű elemző feladata.
