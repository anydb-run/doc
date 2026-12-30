# Skoðun á mörkum skráa yfir blokkir

Staðsetur heilar skrár í hvaða skiptu bítaflæði sem er. Skoðarinn geymir ástand upphafs reita, tilvitana og flýtímenna en geymir ekki inntakið og úthlutar engum minni. Hentar til að lesa aðskilinn texta blokk fyrir blokk eða senda kóðuðar skrár línu fyrir línu.

## Notkun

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

`Scanner::csv` tekur aðskiljara, tilvitunareinkenni og flýtieinkenni í þessari röð. Aðeins tilvitunareinkenni í upphafi reits virkja tilvitun. Ef tilvitunareinkennið og flýtieinkennið eru eins tákna tvö tilvitunareinkenni á eftir hvoru öðru bókstaflegt tilvitunareinkenni. Þetta er greint rétt jafnvel þótt báðir bátarnir séu í mismunandi gagnablokkum. `Scanner::text` sleppir einum báta eftir flýtieinkenni.

`feed` tekur aðeins þann hluta sem enn hefur ekki verið skoðaður. Skild lengd er reiknuð frá upphafi núverandi útsniðs og inniheldur línulok í enda. Þegar mörk skráar eru náð er ástandinu sjálfkrafa endurstillt og hægt er að senda áfram eftirstandandi útsnið. `None` skilað þýðir að núverandi blokk sé tekin upp en ástandi er haldið til að senda næsta blokk. Til að hætta við núverandi skrá skal kalla `reset`.

`split` aðlénir skrár beint úr heildarminnibúðinni og varðveitir línulok ásamt síðasta kafla án línuloks. Hún skiptir aðeins við mörkin. Þegar inntakið lýkur ákveður greinirinn ofar í keðjunni hvort ófullkomnum tilvitunareinkennum sé tekið til greina og hvernig villur í reitum skuli tilkynna.
