# Kongruo de bajtaj ĝeneraligiloj

Rekte kongruas ajnan bajtserion, inkluzive de nula bajto kaj nevalida UTF-8, sen bezono de znakdekodigo. Taŭgas por ŝlosilaj filtriloj, gastkomputilaj reguloj kaj SQL-aj `LIKE`-judoj. La kongruo ampleksas la tutan enigaĵon kaj dum la tuta procezo ne lokas memoron.

## Bajtaj ĝeneraligiloj

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` distingas majusklon kaj minusklon. `*` kongruas ajnan longon, `?` kongruas unu bajton. `[a-z]` kaj `[z-a]` indikas la saman intervalon, dum komenca `^` negas la aron. Oblikva streko eskapas la sekvan bajton; malfermita kvadrata krampo sen fermilo kongruas laŭvorte.

## SQL-aj LIKE

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % kongruas ajnan nombron da signoj, dum `_` kongruas unu signon, ne unu bajton.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Nur literoj de la angla alfabeto estas kunmetataj laŭ ĉefecoj.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // `ESCAPE '%'` transformas la sekvan procentsignon en laŭvorton.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // La modelo ne povas finiĝi per eskapa signo.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: distingas majusklon kaj minusklon, defaŭlte uzas oblikvan strekon por eskapado.
- `like_match_ci`: ne distingas ĉefecojn de la angla alfabeto, defaŭlte uzas oblikvan strekon por eskapado.
- `like_match_with`: permesas propran eskapan signon; pasigu `None` por malŝalti eskapadon aŭ `Fold::Ascii` por kunmeti literojn de la angla alfabeto.

`_` kalkulas laŭ Unicode-kodpunktoj: unu ĉina karaktero aŭ unu emojio ambaŭ okupas unu `_`. Eskapado estas kontrolata antaŭ ĝeneraligiloj, do `ESCAPE '%'` kongruas laŭvortan procentsignon. Por plena Unicode-kasedekapado, unue transformu ambaŭ flankojn en minusklojn kaj poste uzu `like_match`.

## Kompromisoj

`LIKE` konservas nur la retroiran pozicion de la lasta `%` kaj retroiras nur antaŭen. Kiam la modelo estas fiksa, la tempokosto kreskas lineare kun la teksto-longo kaj en la plej malbona okazo ne superas la teksto-longon multiplikitan per la modelo-longo. La komencaj laŭvortaj partoj estas komparataj per unu tranĉo, kaj post `%` la sinsekvaj laŭvortaj partoj, kiuj distingas ĉefecojn, estas lokalizataj per unu serĉo de signoj.

Bajtaj ĝeneraligiloj ankaŭ memoras nur la pozicion de la lasta variablonga ĝeneraligilo, sed retroiro povas kaŭzi ripetan komparadon de la modelo-fino; longaj modeloj kaj ripetaj enigaĵoj pliigas la tempokoston.

Ambaŭ metodoj celas mallongajn modelojn kaj mallongajn tekstojn. Se la sama modelo devas esti plurfoje kongruigata kun tre longa teksto, oni uzu inversan indicon aŭ antaŭkompilitan regulan esprimon.
