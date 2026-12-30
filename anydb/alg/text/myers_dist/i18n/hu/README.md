# myers_dist

`no_std`-t támogató, bitparalel Myers-féle szerkesztési távolság- és Ukkonen-féle sávos, súlyozott Levenshtein-távolság-könyvtár, beépített, [fearless_simd](https://crates.io/crates/fearless_simd) alapú közös prefix- és szuffixleválasztással.

Egységköltségű esetekben a bitparalel Myers-útvonal, nemnegatív egyéni súlyok és küszöbérték-alapú csonkolás esetén pedig az Ukkonen-féle aszimmetrikus sávos dinamikus programozás kerül alkalmazásra; a szemantika megegyezik a PostgreSQL `levenshtein` és `levenshtein_less_equal` függvényeivel.

## Teljesítményértékelés

Az értékelés Apple M2 Max gépen, a `bench` konfigurációs profil használatával történt (teljes linkelés bekapcsolásakor optimalizálva); valamennyi útvonal ellenőrzési lenyomata megegyezett.

- 16 karakteres ASCII: Myers 63,12 ns, skaláris dinamikus programozás 250,68 ns (3,97-szeres gyorsulás)
- 64 karakteres ASCII: Myers 277,41 ns, skaláris dinamikus programozás 3581,13 ns (12,91-szeres gyorsulás)
- 128 karakteres ASCII: Myers 857,79 ns, skaláris dinamikus programozás 18604,90 ns (21,69-szeres gyorsulás)
- 255 karakteres ASCII: Myers 2176,60 ns, skaláris dinamikus programozás 69448,55 ns (31,91-szeres gyorsulás)
- 16 karakteres Unicode: karakterszelet 80,02 ns, karakterlánc 122,71 ns, skaláris dinamikus programozás 337,07 ns (4,21-szeres gyorsulás)
- 64 karakteres Unicode: karakterszelet 369,12 ns, karakterlánc 650,58 ns, skaláris dinamikus programozás 4393,22 ns (11,90-szeres gyorsulás)
- 128 karakteres Unicode: karakterszelet 1620,96 ns, karakterlánc 1163,87 ns, skaláris dinamikus programozás 18795,30 ns (11,60-szeres gyorsulás)
- 255 karakteres Unicode: karakterszelet 3309,11 ns, karakterlánc 4949,59 ns, skaláris dinamikus programozás 72872,69 ns (22,02-szeres gyorsulás)
- 256 bájtos közös prefix (hiba a 240. pozícióban): vektoros útvonal 6,69 ns, skaláris útvonal 95,93 ns (14,33-szeres gyorsulás)

## Jellemzők

- A közös prefixet és szuffixet először SIMD segítségével választják le; az UTF-8 karakterláncokat karakterhatárok mentén konvergálva dolgozzák fel, csökkentve a mag számítási hosszát.
- Egységköltség esetén a bitparalel Myers-algoritmus kerül alkalmazásra: rövid bemeneteknél egyszavas útvonal, közepes bemeneteknél veremben kezelhető többszavas blokkok, rendkívül hosszú bemeneteknél pedig `alloc` engedélyezése esetén verralapú allokációra történik visszalépés.
- Támogatja a tetszőleges nemnegatív beillesztési, törlési és helyettesítési súlyokat, valamint a küszöbérték-alapú csonkolást; a sávszélességet a tényleges átlóeltolódás alapján korlátozza, és helyesen kezeli a nullaköltségű, illetve az aszimmetrikus súlyokat.
- Tiszta, biztonságos Rust-megvalósítás, `unsafe` használata nélkül; `alloc` letiltása esetén is allokáció nélkül, a verem kapacitásán belül futtatható.

## Használati példa

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Egységköltségű bájtos szerkesztési távolság (bitparalel Myers).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD-alapú közös prefix- és szuffixhossz.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 karakterlánc Unicode-szerkesztési távolsága.
  let d_uni = try_edit_str("Kínai teszt prefix_甲乙丙_szuffix", "Kínai teszt prefix_甲丁丙戊_szuffix").expect("érvényes");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL-szemantikának megfelelő súlyozott Levenshtein-távolság.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // A negatív súlyok elutasítva.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Interfészismertető

- `Cost`: nemnegatív műveleti súlyokat tartalmazó struktúra, `ins`, `del` és `sub` mezőkkel, valamint `UNIT`, `new`, `try_new` és `is_unit` tagokkal.
- `Error`: hibaenum, amely a `NegativeCost`, `InputTooLong` és `Overflow` eseteket foglalja magában, és megvalósítja a `Display` valamint a `core::error::Error` traitet.
- `edit_bytes`: egységköltségű bájtszeletelési szerkesztési távolság (az `alloc` funkció engedélyezése szükséges).
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: hibát visszaadó egységköltségű szerkesztési távolságok, amelyek allokáció nélküli `no_std`-hívásokat is támogatnak.
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: pontos súlyozott szerkesztési távolság tetszőleges nemnegatív súlyok mellett.
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: küszöbérték-alapú csonkolással számított súlyozott szerkesztési távolság, amely a `min(distance, max_d + 1)` értéket adja vissza.
- `common_prefix_len`, `common_suffix_len`: vektorutasításokkal kiszámított leghosszabb közös bájtos prefix- és szuffixhossz.
