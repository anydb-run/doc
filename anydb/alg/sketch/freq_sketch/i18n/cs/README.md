# Odhad frekvence v datovém toku

`freq_sketch` pomocí pevně daného prostoru odhaduje počet výskytů klíčů v bajtech. Není třeba ukládat původní klíče; podporuje jednorázový zápis počtu opakování a také slučování různých fragmentů se stejnou konfigurací.

## Použití

Příklad počítání výskytů stejného zboží ve dvou fragmentech.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Volba parametrů

- `Sketch<W, D>` se skládá z D řádků, z nichž každý obsahuje W bez znaménka čítačů, a zabírá 4 × W × D bajtů úložného prostoru pro čítače. Šířka řádku musí být druhou mocninou čísla většího než jedna a počet řádků musí být kladný. Součet indexů všech řádků smí zabírat nejvýše 64 bitů; rozměry se kontrolují při kompilaci.
- `add` a `estimate` vypočítávají hash klíče pouze jednou. Každý řádek používá k výběru slotů navzájem se nepřekrývající bitové segmenty a dotaz vrací minimální hodnotu ze všech řádků. Kolize hashování mohou vést k nadhodnocení výsledku. Při pevném počtu řádků zvýšení šířky řádku obvykle snižuje počet kolizí.
- `add_hash` a `estimate_hash` využívají již existujícího rovnoměrného hashování. Pořadová čísla nelze přímo použít jako hash. Všechny fragmenty, dotazy i aktualizace musí používat stejné kódování, hashovací algoritmus a seed.
- `merge` sčítá hodnoty podle slotů, takže váhy stejného klíče v jednotlivých fragmentech se sečtou. Opakované slučování vede k dvojímu započítání. Jakmile jeden slot dosáhne hodnoty `u32::MAX`, přestane růst a frekvence přesahující tuto hodnotu mohou být podhodnoceny. `total` nezávisle hromadí celkovou váhu a po dosažení hodnoty `u64::MAX` přestane růst.

Aktualizace i dotazy navštíví D slotů, zatímco slučování projde celou tabulkou čítačů.

## Ukládání a obnovení

`write` přidává do bajtového vyrovnávacího bufferu celkovou váhu, šířku čítačů a počet skupin. Každých osm slotů označuje jeden bajt, který uvádí polohy nenulových hodnot; zapisují se pouze nenulové hodnoty a celá tabulka se v závislosti na maximální hodnotě zakóduje v little-endianovém formátu o délce jednoho až čtyř bajtů.

`read` přečte úplný snímek a ověří jeho délku i váhy jednotlivých řádků. Po nasycení čítačů může být součet řádků nižší než celková váha. Volající je zodpovědný za zaznamenání hranic snímků a zachování shodného počtu řádků, šířky řádků, kódování klíčů a hashovacího algoritmu. Po obnovení lze pokračovat v aktualizacích a slučování.
