# Baitu glob atbilstība

Tieši atbilst jebkurai baitu virknei, tostarp nullei baitu un nederīgiem UTF-8, bez rakstzīmju dekodēšanas. Piemērota atslēgu filtrēšanai, hosta noteikumiem un SQL `LIKE` pārbaudēm. Atbilstība aptver visu ievadi, un visā darbības laikā netiek piešķirta atmiņa.

## Baitu glob

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` atšķir lielos un mazos burtus. `*` atbilst jebkuram garumam, `?` atbilst vienam baitam. `[a-z]` un `[z-a]` apzīmē to pašu diapazonu; sākumā izvietots `^` apgriež kopu. Atgriezes zīme ekscipē nākamo baitu; neaizvērts kreisais iekavējums tiek interpretēts burtiski.

## SQL `LIKE`

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % atbilst jebkuram rakstzīmju skaitam, bet _ atbilst vienai rakstzīmei, nevis vienam baitam.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Apvieno tikai angļu alfabēta lielos un mazos burtus.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' pārvērš tūlīt nākošo procenta zīmi par burtisku simbolu.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Modelis nevar beigties ar ekscipēšanas rakstzīmi.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: atšķir lielos un mazos burtus, pēc noklusējuma izmanto atgriezes zīmi ekscipēšanai.
- `like_match_ci`: neatšķir angļu alfabēta lielos un mazos burtus, pēc noklusējuma izmanto atgriezes zīmi ekscipēšanai.
- `like_match_with`: ļauj norādīt savu ekscipēšanas rakstzīmi; pārdodot `None`, ekscipēšana tiek atspējota, bet, izmantojot `Fold::Ascii`, apvieno angļu alfabēta lielos un mazos burtus.

`_` tiek skaitīts pēc Unicode kodpunktiem — viens ķīniešu rakstzīme vai emocijzīme aizņem vienu `_`. Ekscipēšanas pārbaude notiek pirms glob pārbaudes, tāpēc `ESCAPE '%'` var atbilst burtiskai procenta zīmei. Ja nepieciešama pilnīga Unicode lielo un mazo burtu apvienošana, vispirms pārvērtiet abus galus mazajos burtos, pēc tam izmantojiet `like_match`.

## Kompromisi

`LIKE` saglabā tikai pēdējā `%` atpakaļgaitas pozīciju, un atpakaļgaita virzās tikai uz priekšu. Ja modelis ir nemainīgs, izpildlaiks lineāri palielinās līdz ar teksta garumu; sliktākajā gadījumā tas nepārsniedz teksta garumu, reizinātu ar modeļa garumu. Sākuma burtiskais fragments tiek salīdzināts ar vienu šķēluma operāciju, bet pēc `%` nākošie reģistra jutīgie nepārtrauktie burtiskie fragmenti tiek lokalizēti ar vienu rakstzīmju meklēšanu.

Baitu glob arī reģistrē tikai pēdējās mainīga garuma glob pozīciju, taču atpakaļgaita var atkārtoti salīdzināt modeļa beigas; garš modelis un atkārtota ievade palielina izpildlaiku.

Abi risinājumi ir paredzēti īsiem modeļiem un īsam tekstam. Ja vienu un to pašu modeli nepieciešams atkārtoti pielietot ļoti garā tekstā, ieteicams izmantot apgriezto rādītāju vai iepriekš kompilētu regulāro izteiksmi.
