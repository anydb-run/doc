# Rendezett kulcsú hisztogram

`ord_histogram` rendezhető kulcsok feldolgozására szolgál. Egyetlen rendezéssel meghatározza az egyes kulcsok gyakoriságát, eredeti pozícióját és a kulcsrendezéssel való korrelációs együtthatóját, továbbá különböző számú dobozra állítható hisztogram létrehozását is támogatja. Bájtkarakter-láncokhoz, egész számokhoz és összetett kulcsokhoz egyaránt alkalmas.

## Használat

Az azonos kulcsok mindig ugyanabba a dobozba kerülnek. Még akkor is teljes egészében megőrzi a gyakoriságukat, ha egy népszerű kulcs a cél szerinti dobozhatárt átlépve helyezkedik el.

```rust
use std::{
  num::NonZeroUsize,
  ops::Bound::{Included, Unbounded},
};

use ord_histogram::Ranked;

fn main() {
  let data = Ranked::new(vec![3, 1, 2, 2, 2]);
  let hist = data.histogram(NonZeroUsize::new(2).unwrap());
  assert_eq!(hist.selectivity_eq(&2), 0.6);
  assert_eq!(hist.selectivity_range(Included(&2), Unbounded), 0.8);
  assert_eq!(data.into_counts(), [(1, 1), (2, 3), (3, 1)]);
}
```

## Becslési módszerek

- `Ranked::new` a kulcsok szerint rendez, az egyenlő kulcsok esetében az átlagos rangot veszi figyelembe. Ugyanabban a pufferben összezsugorítja a gyakoriságokat, majd csoportonként összegzi a kovarianciát. Az üres minták és az állandók korrelációs együtthatóját a megállapodás értelmében egységnyinek állítja be.
- `histogram` a fennmaradó sorszám és a dobozok száma alapján módosítja a célt, úgy hogy minden dobozban legalább egy különböző kulcs maradjon. Minden doboz rögzíti a két végpontján lévő kulcsokat és gyakoriságukat, valamint a felhalmozott sorszámot és a dobozon belüli különböző értékek számát.
- `selectivity_eq` bináris kereséssel határozza meg a dobozokat. A dobozok végpontjainak gyakorisága pontos, a dobozok közötti résekre nullát ad vissza. A dobozon belüli többi kulcsra a két végpontot kizáró átlagos gyakoriságot alkalmazza, ami miatt a nem létező kulcsok gyakoriságát túlértékelheti.
- `selectivity_range` a `Bound` segítségével különbözteti meg a nyitott és zárt intervallumokat, így két bináris kereséssel megoldható. A teljes dobozok és az ismert végpontok esetében a tényleges sorszám alapján számít. Ha a kulcsok csak sorrendet adnak meg, a dobozon belüli távolságok nem következtethetők ki; egyetlen ismeretlen határ esetén a belső közép-rangot, két különböző határ esetén pedig, ha azok ugyanabba a dobozba kerülnek, az egyenletes eloszlás szerinti várható terjedelmet veszi figyelembe. Ferde vagy szűk intervallumok esetén érdemes növelni a dobozok számát, illetve megőrizni a pontos számlálást.

## Memóriaigény és összetettség

A minta rendezése O(n log n) időt vesz igénybe, ezt követően a különböző kulcsok száma szerint lineárisan történik a dobozolás. A hisztogram csak a határkulcsokat másolja, így a lekérdezés O(log b) időt igényel, ahol b a dobozok száma. Az `into_counts` átadja a rendezési pufferet. A `retain_frequent` előbb kiválaszt, majd rendez: a gyakoriság csökkenő, az azonos gyakoriságú kulcsok pedig növekvő sorrendjében őrzi meg a prefixet. Mindkettő megőrzi az eredeti kapacitást; ha kis méretű eredményt kell hosszabb ideig megtartani, szükség szerint csökkenthető a méret.

## Összegzett gyakoriságok

Ha már rendelkezésre állnak a kulcsok szerint szigorúan növekvő egész számú gyakoriságok, a hisztogram közvetlenül az `Histogram::from_counts` segítségével hozható létre. A futásideje a különböző kulcsok számával lineárisan nő, és nem bontja ki a gyakoriságokat a súlyuk szerint. Rendezetlen, ismétlődő kulcsok, nulla súly vagy a teljes összeg túlcsordulása esetén `None` értéket ad vissza.

`compact_counts` helyben egyesíti a szomszédos kulcsok súlyait a csoport legnagyobb kulcsára, így jól alkalmazható a korlátozott tartományú statisztikák tárolásakor. Ha a kapacitás nagyobb egynél, a legkisebb és legnagyobb kulcsot megőrzi, miközben a teljes súly változatlan marad. A visszatérési érték az adott egyesítési lépés által bevezetett felhalmozott sorszám legnagyobb hibája. Többszöri tömörítés esetén a hiba felső határát össze kell adni. A tömörítés után kapott súlyok nem használhatók egyetlen kulcs pontos gyakoriságaként.
